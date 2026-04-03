# PropGlue DVR/Camera Integration Design

## Overview

This document outlines the schema and adapter architecture for integrating DVR/NVR systems into PropGlue. The design:

- **Connects to DVRs** (not cameras directly)
- **Pulls clips on demand** (not bulk storage)
- **Indexes metadata** for search and incident linking
- **Supports both cloud and on-prem** systems

---

## Database Schema

### `packages/db/src/schema/dvr.ts`

```typescript
import { pgTable, uuid, varchar, integer, timestamp, text, boolean, jsonb, pgEnum, index, unique } from "drizzle-orm/pg-core";
import { organizations } from "./organizations.js";
import { buildings } from "./buildings.js";
import { users } from "./users.js";

// ── DVR Provider Enum ──────────────────────────────────────────

export const dvrProviderEnum = pgEnum("dvr_provider", [
  "verkada",
  "eagle_eye",
  "rhombus",
  "milestone",
  "genetec",
  "hikvision",
  "dahua",
  "unifi_protect",
  "synology",
  "onvif_generic",
]);

export const dvrStatusEnum = pgEnum("dvr_status", ["online", "offline", "error", "syncing"]);

// ── DVR Systems ────────────────────────────────────────────────

export const dvrSystems = pgTable(
  "dvr_systems",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    tenantId: uuid("tenant_id").references(() => organizations.id).notNull(),
    buildingId: uuid("building_id").references(() => buildings.id, { onDelete: "cascade" }).notNull(),
    name: varchar("name", { length: 255 }).notNull(),
    provider: dvrProviderEnum("provider").notNull(),
    
    // Connection details (encrypted in app layer or use vault)
    host: varchar("host", { length: 255 }),           // For on-prem (Hikvision, Dahua, ONVIF)
    port: integer("port"),
    apiBaseUrl: varchar("api_base_url", { length: 500 }), // For cloud (Verkada, Eagle Eye)
    apiKeyEnc: text("api_key_enc"),                   // Encrypted API key/token
    credentialsEnc: jsonb("credentials_enc"),         // Encrypted username/password for on-prem
    
    // Cloud provider specifics
    orgId: varchar("org_id", { length: 255 }),        // Verkada org_id, Eagle Eye account_id
    region: varchar("region", { length: 50 }),        // API region (e.g., us.verkada.com)
    
    status: dvrStatusEnum("status").default("offline").notNull(),
    lastSyncAt: timestamp("last_sync_at", { withTimezone: true }),
    lastErrorMessage: text("last_error_message"),
    cameraCount: integer("camera_count").default(0),
    
    metadata: jsonb("metadata").default("{}"),
    createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [
    index("dvr_systems_tenant_building_idx").on(table.tenantId, table.buildingId),
  ],
);

// ── Cameras (synced from DVR) ──────────────────────────────────

export const dvrCameras = pgTable(
  "dvr_cameras",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    tenantId: uuid("tenant_id").references(() => organizations.id).notNull(),
    dvrId: uuid("dvr_id").references(() => dvrSystems.id, { onDelete: "cascade" }).notNull(),
    buildingId: uuid("building_id").references(() => buildings.id, { onDelete: "cascade" }).notNull(),
    
    externalId: varchar("external_id", { length: 255 }).notNull(), // Camera ID from DVR
    channelNumber: integer("channel_number"),          // For NVRs with channel-based access
    name: varchar("name", { length: 255 }).notNull(),
    location: varchar("location", { length: 255 }),    // "Lobby", "Loading Dock", etc.
    model: varchar("model", { length: 100 }),
    serialNumber: varchar("serial_number", { length: 100 }),
    
    isOnline: boolean("is_online").default(false).notNull(),
    lastSeenAt: timestamp("last_seen_at", { withTimezone: true }),
    retentionDays: integer("retention_days"),
    
    // For quick access
    streamUrl: varchar("stream_url", { length: 1000 }), // RTSP or HLS URL if available
    thumbnailUrl: varchar("thumbnail_url", { length: 1000 }),
    
    metadata: jsonb("metadata").default("{}"),        // Provider-specific data
    createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [
    unique("dvr_cameras_dvr_external_unique").on(table.dvrId, table.externalId),
    index("dvr_cameras_building_idx").on(table.buildingId),
  ],
);

// ── Video Clips (pulled on demand, cached temporarily) ─────────

export const clipStatusEnum = pgEnum("clip_status", ["pending", "downloading", "ready", "expired", "error"]);

export const videoClips = pgTable(
  "video_clips",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    tenantId: uuid("tenant_id").references(() => organizations.id).notNull(),
    buildingId: uuid("building_id").references(() => buildings.id, { onDelete: "cascade" }).notNull(),
    dvrId: uuid("dvr_id").references(() => dvrSystems.id, { onDelete: "cascade" }).notNull(),
    cameraId: uuid("camera_id").references(() => dvrCameras.id, { onDelete: "cascade" }).notNull(),
    
    startTime: timestamp("start_time", { withTimezone: true }).notNull(),
    endTime: timestamp("end_time", { withTimezone: true }).notNull(),
    durationSec: integer("duration_sec").notNull(),
    
    status: clipStatusEnum("status").default("pending").notNull(),
    externalRef: varchar("external_ref", { length: 255 }), // DVR's clip/archive ID if applicable
    
    // Local storage (temporary)
    storagePath: varchar("storage_path", { length: 1000 }),
    storageUrl: varchar("storage_url", { length: 1000 }), // Signed URL for download
    fileSizeBytes: integer("file_size_bytes"),
    expiresAt: timestamp("expires_at", { withTimezone: true }),
    
    // Linking
    incidentId: uuid("incident_id").references(() => incidents.id, { onDelete: "set null" }),
    
    requestedBy: uuid("requested_by").references(() => users.id),
    requestedAt: timestamp("requested_at", { withTimezone: true }).defaultNow().notNull(),
    
    metadata: jsonb("metadata").default("{}"),
    createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [
    index("video_clips_building_time_idx").on(table.buildingId, table.startTime),
    index("video_clips_incident_idx").on(table.incidentId),
  ],
);

// ── Incidents ──────────────────────────────────────────────────

export const incidentTypeEnum = pgEnum("incident_type", [
  "slip_fall",
  "break_in",
  "vandalism",
  "unauthorized_access",
  "package_theft",
  "altercation",
  "fire_alarm",
  "water_leak",
  "elevator_entrapment",
  "contractor_verification",
  "violation_defense",
  "insurance_claim",
  "other",
]);

export const incidentStatusEnum = pgEnum("incident_status", ["open", "investigating", "resolved", "archived"]);

export const incidents = pgTable(
  "incidents",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    tenantId: uuid("tenant_id").references(() => organizations.id).notNull(),
    buildingId: uuid("building_id").references(() => buildings.id, { onDelete: "cascade" }).notNull(),
    
    type: incidentTypeEnum("type").notNull(),
    title: varchar("title", { length: 255 }).notNull(),
    description: text("description"),
    
    occurredAt: timestamp("occurred_at", { withTimezone: true }).notNull(),
    location: varchar("location", { length: 255 }),    // "Lobby", "3rd Floor Hallway", etc.
    
    status: incidentStatusEnum("status").default("open").notNull(),
    resolution: text("resolution"),
    resolvedAt: timestamp("resolved_at", { withTimezone: true }),
    resolvedBy: uuid("resolved_by").references(() => users.id),
    
    // For legal hold
    isLegalHold: boolean("is_legal_hold").default(false).notNull(),
    legalHoldReason: text("legal_hold_reason"),
    
    reportedBy: uuid("reported_by").references(() => users.id),
    
    metadata: jsonb("metadata").default("{}"),
    createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [
    index("incidents_tenant_building_idx").on(table.tenantId, table.buildingId),
    index("incidents_occurred_at_idx").on(table.occurredAt),
  ],
);
```

---

## Adapter Interface

### `apps/api/src/dvr-adapters/adapter.interface.ts`

```typescript
export interface DvrCamera {
  externalId: string;
  channelNumber?: number;
  name: string;
  location?: string;
  model?: string;
  serialNumber?: string;
  isOnline: boolean;
  lastSeenAt?: Date;
  retentionDays?: number;
  streamUrl?: string;
  thumbnailUrl?: string;
  metadata?: Record<string, any>;
}

export interface ClipRequest {
  cameraExternalId: string;
  startTime: Date;
  endTime: Date;
  resolution?: "low" | "high";
}

export interface ClipResult {
  externalRef?: string;
  streamUrl?: string;       // HLS or direct download URL
  downloadUrl?: string;     // For export
  expiresAt?: Date;
  durationSec: number;
  fileSizeBytes?: number;
}

export interface StreamToken {
  token: string;
  expiresAt: Date;
}

export interface DvrAdapterConfig {
  apiBaseUrl?: string;
  apiKey?: string;
  host?: string;
  port?: number;
  username?: string;
  password?: string;
  orgId?: string;
  region?: string;
}

export interface DvrAdapter {
  readonly provider: string;
  
  // Test connection / auth
  testConnection(): Promise<{ ok: boolean; error?: string }>;
  
  // Sync camera list from DVR
  listCameras(): Promise<DvrCamera[]>;
  
  // Get streaming token (for providers that require it)
  getStreamToken?(cameraExternalId: string): Promise<StreamToken>;
  
  // Get live stream URL
  getLiveStreamUrl(cameraExternalId: string, resolution?: "low" | "high"): Promise<string>;
  
  // Get historical footage URL
  getHistoricalStreamUrl(request: ClipRequest): Promise<string>;
  
  // Request clip export (download)
  requestClipExport(request: ClipRequest): Promise<ClipResult>;
  
  // Get thumbnail/snapshot
  getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string>;
  
  // Get motion/event timeline (if supported)
  getMotionEvents?(cameraExternalId: string, startTime: Date, endTime: Date): Promise<{
    timestamp: Date;
    durationSec: number;
    type: string;
  }[]>;
}
```

---

## Cloud Adapters

### Verkada Adapter (`apps/api/src/dvr-adapters/verkada/verkada.adapter.ts`)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult, StreamToken } from "../adapter.interface.js";

export class VerkadaAdapter implements DvrAdapter {
  readonly provider = "verkada";
  
  private apiKey: string;
  private orgId: string;
  private region: string;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.apiKey) throw new Error("Verkada API key required");
    if (!config.orgId) throw new Error("Verkada org_id required");
    
    this.apiKey = config.apiKey;
    this.orgId = config.orgId;
    this.region = config.region || "api";
  }
  
  private get baseUrl() {
    return `https://${this.region}.verkada.com`;
  }
  
  private async request<T>(path: string, options: RequestInit = {}): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`, {
      ...options,
      headers: {
        "x-api-key": this.apiKey,
        "Content-Type": "application/json",
        ...options.headers,
      },
    });
    
    if (!response.ok) {
      throw new Error(`Verkada API error: ${response.status} ${response.statusText}`);
    }
    
    return response.json();
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.request(`/cameras/v1/devices?org_id=${this.orgId}`);
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    const data = await this.request<{ cameras: any[] }>(
      `/cameras/v1/devices?org_id=${this.orgId}`
    );
    
    return data.cameras.map((cam) => ({
      externalId: cam.camera_id,
      name: cam.name || cam.camera_id,
      location: cam.location || cam.site,
      model: cam.model,
      serialNumber: cam.serial,
      isOnline: cam.status === "online",
      lastSeenAt: cam.last_online ? new Date(cam.last_online * 1000) : undefined,
      retentionDays: cam.device_retention,
      metadata: {
        site: cam.site,
        mac: cam.mac,
        localIp: cam.local_ip,
        firmware: cam.firmware,
        cloudRetention: cam.cloud_retention,
      },
    }));
  }
  
  async getStreamToken(cameraExternalId: string): Promise<StreamToken> {
    const data = await this.request<{ jwt: string; expiration: number }>(
      `/cameras/v1/footage/token?org_id=${this.orgId}&camera_id=${cameraExternalId}`,
      { method: "POST" }
    );
    
    return {
      token: data.jwt,
      expiresAt: new Date(data.expiration * 1000),
    };
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    const { token } = await this.getStreamToken(cameraExternalId);
    const res = resolution === "high" ? "high_res" : "low_res";
    
    return `${this.baseUrl}/stream/cameras/v1/footage/stream/stream.m3u8?org_id=${this.orgId}&camera_id=${cameraExternalId}&resolution=${res}&jwt=${token}`;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    const { token } = await this.getStreamToken(request.cameraExternalId);
    const res = request.resolution === "low" ? "low_res" : "high_res";
    const startTs = Math.floor(request.startTime.getTime() / 1000);
    const endTs = Math.floor(request.endTime.getTime() / 1000);
    
    return `${this.baseUrl}/stream/cameras/v1/footage/stream/stream.m3u8?org_id=${this.orgId}&camera_id=${request.cameraExternalId}&resolution=${res}&start_time=${startTs}&end_time=${endTs}&jwt=${token}`;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    // Verkada uses HLS for export too — client downloads segments
    const streamUrl = await this.getHistoricalStreamUrl(request);
    const durationSec = Math.floor((request.endTime.getTime() - request.startTime.getTime()) / 1000);
    
    return {
      streamUrl,
      durationSec,
      // Verkada doesn't give direct MP4 download via API — would need to transcode HLS
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const { token } = await this.getStreamToken(cameraExternalId);
    const ts = timestamp ? Math.floor(timestamp.getTime() / 1000) : "";
    
    return `${this.baseUrl}/cameras/v1/footage/thumbnail/jpeg?org_id=${this.orgId}&camera_id=${cameraExternalId}&timestamp=${ts}&jwt=${token}`;
  }
}
```

### Eagle Eye Networks Adapter (`apps/api/src/dvr-adapters/eagleeye/eagleeye.adapter.ts`)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

export class EagleEyeAdapter implements DvrAdapter {
  readonly provider = "eagle_eye";
  
  private accessToken: string;
  private baseUrl: string;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.apiKey) throw new Error("Eagle Eye access token required");
    if (!config.apiBaseUrl) throw new Error("Eagle Eye base URL required (e.g., https://api.c001.eagleeyenetworks.com)");
    
    this.accessToken = config.apiKey;
    this.baseUrl = config.apiBaseUrl;
  }
  
  private async request<T>(path: string, options: RequestInit = {}): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`, {
      ...options,
      headers: {
        "Authorization": `Bearer ${this.accessToken}`,
        "Content-Type": "application/json",
        ...options.headers,
      },
    });
    
    if (!response.ok) {
      throw new Error(`Eagle Eye API error: ${response.status} ${response.statusText}`);
    }
    
    return response.json();
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.request("/api/v3.0/cameras?pageSize=1");
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    const data = await this.request<{ results: any[] }>("/api/v3.0/cameras?include=status");
    
    return data.results.map((cam) => ({
      externalId: cam.id,
      name: cam.name || cam.id,
      location: cam.locationName,
      model: cam.model,
      serialNumber: cam.serial,
      isOnline: cam.status?.connectionStatus === "online",
      lastSeenAt: cam.status?.lastSeen ? new Date(cam.status.lastSeen) : undefined,
      retentionDays: cam.retentionDays,
      metadata: {
        bridgeId: cam.bridgeId,
        accountId: cam.accountId,
        timezone: cam.timezone,
        tags: cam.tags,
      },
    }));
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    // Eagle Eye uses signed URLs for media access
    const quality = resolution === "high" ? "high" : "low";
    const data = await this.request<{ url: string }>(
      `/api/v3.0/media/liveStream?deviceId=${cameraExternalId}&type=${quality}`
    );
    return data.url;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    const start = request.startTime.toISOString();
    const end = request.endTime.toISOString();
    
    const data = await this.request<{ url: string }>(
      `/api/v3.0/media/recordedStream?deviceId=${request.cameraExternalId}&startTime=${start}&endTime=${end}`
    );
    return data.url;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    const start = request.startTime.toISOString();
    const end = request.endTime.toISOString();
    const durationSec = Math.floor((request.endTime.getTime() - request.startTime.getTime()) / 1000);
    
    // Eagle Eye supports direct video export
    const data = await this.request<{ url: string; expiresAt: string }>(
      `/api/v3.0/media/archiveDownload?deviceId=${request.cameraExternalId}&startTime=${start}&endTime=${end}`,
      { method: "POST" }
    );
    
    return {
      downloadUrl: data.url,
      expiresAt: new Date(data.expiresAt),
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const ts = timestamp ? `&timestamp=${timestamp.toISOString()}` : "";
    const data = await this.request<{ url: string }>(
      `/api/v3.0/media/image?deviceId=${cameraExternalId}${ts}`
    );
    return data.url;
  }
  
  async getMotionEvents(cameraExternalId: string, startTime: Date, endTime: Date) {
    const data = await this.request<{ results: any[] }>(
      `/api/v3.0/events?deviceId=${cameraExternalId}&startTime=${startTime.toISOString()}&endTime=${endTime.toISOString()}&type=motion`
    );
    
    return data.results.map((evt) => ({
      timestamp: new Date(evt.timestamp),
      durationSec: evt.duration || 1,
      type: evt.type,
    }));
  }
}
```

---

## On-Prem Adapters

### Hikvision ISAPI Adapter (`apps/api/src/dvr-adapters/hikvision/hikvision.adapter.ts`)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

/**
 * Hikvision ISAPI Adapter
 * 
 * Works with Hikvision NVRs and DVRs via their ISAPI protocol.
 * Requires digest authentication.
 * 
 * Common ports:
 * - HTTP: 80 or 8080
 * - HTTPS: 443
 * - RTSP: 554
 * 
 * ISAPI Documentation: https://www.hikvision.com/en/support/download/sdk/
 */
export class HikvisionAdapter implements DvrAdapter {
  readonly provider = "hikvision";
  
  private host: string;
  private port: number;
  private username: string;
  private password: string;
  private useHttps: boolean;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.host) throw new Error("Hikvision host required");
    if (!config.username || !config.password) throw new Error("Hikvision credentials required");
    
    this.host = config.host;
    this.port = config.port || 80;
    this.username = config.username;
    this.password = config.password;
    this.useHttps = this.port === 443;
  }
  
  private get baseUrl() {
    const protocol = this.useHttps ? "https" : "http";
    return `${protocol}://${this.host}:${this.port}`;
  }
  
  /**
   * Hikvision uses Digest Authentication
   * For production, use a proper digest auth library
   */
  private async request<T>(path: string, options: RequestInit = {}): Promise<T> {
    // Note: This is simplified. Real implementation needs digest auth handling.
    // Consider using 'digest-fetch' or similar library.
    const response = await fetch(`${this.baseUrl}${path}`, {
      ...options,
      headers: {
        "Authorization": `Basic ${Buffer.from(`${this.username}:${this.password}`).toString("base64")}`,
        ...options.headers,
      },
    });
    
    if (!response.ok) {
      throw new Error(`Hikvision API error: ${response.status} ${response.statusText}`);
    }
    
    const text = await response.text();
    // Hikvision returns XML — parse it
    return this.parseXml(text) as T;
  }
  
  private parseXml(xml: string): any {
    // Simplified XML parsing — use a proper XML parser in production
    // e.g., fast-xml-parser
    const result: any = {};
    
    // Extract key values from common Hikvision XML responses
    const channelMatch = xml.match(/<VideoInputChannel>([\s\S]*?)<\/VideoInputChannel>/g);
    if (channelMatch) {
      result.channels = channelMatch.map((ch, i) => {
        const idMatch = ch.match(/<id>(\d+)<\/id>/);
        const nameMatch = ch.match(/<videoInputChannelName>([^<]+)<\/videoInputChannelName>/);
        return {
          id: idMatch ? idMatch[1] : String(i + 1),
          name: nameMatch ? nameMatch[1] : `Channel ${i + 1}`,
        };
      });
    }
    
    return result;
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.request("/ISAPI/System/deviceInfo");
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    // Get channel list from NVR
    const channelsData = await this.request<any>("/ISAPI/ContentMgmt/InputProxy/channels");
    const statusData = await this.request<any>("/ISAPI/ContentMgmt/InputProxy/channels/status");
    
    const channels = channelsData.channels || [];
    
    return channels.map((ch: any, i: number) => {
      const channelNum = parseInt(ch.id) || i + 1;
      
      return {
        externalId: ch.id || String(channelNum),
        channelNumber: channelNum,
        name: ch.name || `Channel ${channelNum}`,
        location: ch.name,
        isOnline: true, // Would check statusData for actual status
        metadata: {
          sourceInputPortDescriptor: ch.sourceInputPortDescriptor,
        },
      };
    });
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    // Hikvision RTSP URL format
    // Channel format: channel/streamtype (101 = ch1 main, 102 = ch1 sub, 201 = ch2 main, etc.)
    const channel = parseInt(cameraExternalId) || 1;
    const streamType = resolution === "high" ? "01" : "02"; // 01 = main stream, 02 = sub stream
    
    return `rtsp://${this.username}:${this.password}@${this.host}:554/Streaming/Channels/${channel}${streamType}`;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    // Hikvision playback RTSP URL
    const channel = parseInt(request.cameraExternalId) || 1;
    const startTime = this.formatHikvisionTime(request.startTime);
    const endTime = this.formatHikvisionTime(request.endTime);
    
    return `rtsp://${this.username}:${this.password}@${this.host}:554/Streaming/tracks/${channel}01?starttime=${startTime}&endtime=${endTime}`;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    const channel = parseInt(request.cameraExternalId) || 1;
    const startTime = this.formatHikvisionTime(request.startTime);
    const endTime = this.formatHikvisionTime(request.endTime);
    const durationSec = Math.floor((request.endTime.getTime() - request.startTime.getTime()) / 1000);
    
    // Request video export via ISAPI
    // This returns a download URL or starts an async export job
    const exportUrl = `${this.baseUrl}/ISAPI/ContentMgmt/download?channel=${channel}&starttime=${startTime}&endtime=${endTime}`;
    
    return {
      downloadUrl: exportUrl,
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const channel = parseInt(cameraExternalId) || 1;
    
    if (timestamp) {
      const time = this.formatHikvisionTime(timestamp);
      return `${this.baseUrl}/ISAPI/Streaming/channels/${channel}01/picture?snaptime=${time}`;
    }
    
    // Live snapshot
    return `${this.baseUrl}/ISAPI/Streaming/channels/${channel}01/picture`;
  }
  
  private formatHikvisionTime(date: Date): string {
    // Hikvision format: YYYYMMDDTHHmmssZ
    return date.toISOString().replace(/[-:]/g, "").replace(/\.\d{3}/, "");
  }
}
```

### Dahua Adapter (`apps/api/src/dvr-adapters/dahua/dahua.adapter.ts`)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

/**
 * Dahua NVR/DVR Adapter
 * 
 * Works with Dahua NVRs and DVRs via their HTTP API.
 * Similar to Hikvision but different endpoint structure.
 * 
 * Common ports:
 * - HTTP: 80 or 37777
 * - RTSP: 554
 */
export class DahuaAdapter implements DvrAdapter {
  readonly provider = "dahua";
  
  private host: string;
  private port: number;
  private username: string;
  private password: string;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.host) throw new Error("Dahua host required");
    if (!config.username || !config.password) throw new Error("Dahua credentials required");
    
    this.host = config.host;
    this.port = config.port || 80;
    this.username = config.username;
    this.password = config.password;
  }
  
  private get baseUrl() {
    return `http://${this.host}:${this.port}`;
  }
  
  private async request<T>(path: string): Promise<T> {
    // Dahua also uses digest auth
    const response = await fetch(`${this.baseUrl}${path}`, {
      headers: {
        "Authorization": `Basic ${Buffer.from(`${this.username}:${this.password}`).toString("base64")}`,
      },
    });
    
    if (!response.ok) {
      throw new Error(`Dahua API error: ${response.status} ${response.statusText}`);
    }
    
    const text = await response.text();
    return this.parseResponse(text) as T;
  }
  
  private parseResponse(text: string): any {
    // Dahua returns key=value format or JSON depending on endpoint
    if (text.startsWith("{")) {
      return JSON.parse(text);
    }
    
    const result: any = {};
    text.split("\r\n").forEach((line) => {
      const [key, value] = line.split("=");
      if (key && value) {
        result[key.trim()] = value.trim();
      }
    });
    return result;
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.request("/cgi-bin/magicBox.cgi?action=getSystemInfo");
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    // Get channel info
    const info = await this.request<any>("/cgi-bin/configManager.cgi?action=getConfig&name=ChannelTitle");
    
    const cameras: DvrCamera[] = [];
    
    // Parse channel titles from response
    // Format: table.ChannelTitle[0].Name=Camera 1
    for (let i = 0; i < 32; i++) {
      const nameKey = `table.ChannelTitle[${i}].Name`;
      if (info[nameKey]) {
        cameras.push({
          externalId: String(i + 1),
          channelNumber: i + 1,
          name: info[nameKey],
          isOnline: true,
        });
      }
    }
    
    return cameras;
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    const channel = parseInt(cameraExternalId) || 1;
    const subtype = resolution === "high" ? 0 : 1; // 0 = main, 1 = sub
    
    return `rtsp://${this.username}:${this.password}@${this.host}:554/cam/realmonitor?channel=${channel}&subtype=${subtype}`;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    const channel = parseInt(request.cameraExternalId) || 1;
    const startTime = this.formatDahuaTime(request.startTime);
    const endTime = this.formatDahuaTime(request.endTime);
    
    return `rtsp://${this.username}:${this.password}@${this.host}:554/cam/playback?channel=${channel}&starttime=${startTime}&endtime=${endTime}`;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    const channel = parseInt(request.cameraExternalId) || 1;
    const startTime = this.formatDahuaTime(request.startTime);
    const endTime = this.formatDahuaTime(request.endTime);
    const durationSec = Math.floor((request.endTime.getTime() - request.startTime.getTime()) / 1000);
    
    // Dahua download endpoint
    const downloadUrl = `${this.baseUrl}/cgi-bin/loadfile.cgi?action=startLoad&channel=${channel}&startTime=${startTime}&endTime=${endTime}`;
    
    return {
      downloadUrl,
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const channel = parseInt(cameraExternalId) || 1;
    
    // Live snapshot
    return `${this.baseUrl}/cgi-bin/snapshot.cgi?channel=${channel}`;
  }
  
  private formatDahuaTime(date: Date): string {
    // Dahua format: YYYY-MM-DD HH:mm:ss
    return date.toISOString().replace("T", " ").replace(/\.\d{3}Z$/, "");
  }
}
```

### ONVIF Generic Adapter (`apps/api/src/dvr-adapters/onvif/onvif.adapter.ts`)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

/**
 * ONVIF Generic Adapter
 * 
 * Works with any ONVIF-compliant NVR/camera.
 * Uses ONVIF Profile S (streaming) and Profile G (recording).
 * 
 * For production, use the 'onvif' npm package for proper SOAP handling.
 */
export class OnvifAdapter implements DvrAdapter {
  readonly provider = "onvif_generic";
  
  private host: string;
  private port: number;
  private username: string;
  private password: string;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.host) throw new Error("ONVIF host required");
    if (!config.username || !config.password) throw new Error("ONVIF credentials required");
    
    this.host = config.host;
    this.port = config.port || 80;
    this.username = config.username;
    this.password = config.password;
  }
  
  private get baseUrl() {
    return `http://${this.host}:${this.port}`;
  }
  
  /**
   * ONVIF uses SOAP/XML. This is a simplified implementation.
   * For production, use the 'onvif' npm package which handles:
   * - WS-Security authentication
   * - SOAP envelope generation
   * - Response parsing
   */
  private async soapRequest(service: string, action: string, body: string): Promise<string> {
    const envelope = `
      <?xml version="1.0" encoding="utf-8"?>
      <soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
        <soap:Header>
          <Security xmlns="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">
            <UsernameToken>
              <Username>${this.username}</Username>
              <Password>${this.password}</Password>
            </UsernameToken>
          </Security>
        </soap:Header>
        <soap:Body>${body}</soap:Body>
      </soap:Envelope>
    `;
    
    const response = await fetch(`${this.baseUrl}/onvif/${service}`, {
      method: "POST",
      headers: {
        "Content-Type": "application/soap+xml; charset=utf-8",
        "SOAPAction": action,
      },
      body: envelope,
    });
    
    if (!response.ok) {
      throw new Error(`ONVIF error: ${response.status} ${response.statusText}`);
    }
    
    return response.text();
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.soapRequest(
        "device_service",
        "http://www.onvif.org/ver10/device/wsdl/GetDeviceInformation",
        `<GetDeviceInformation xmlns="http://www.onvif.org/ver10/device/wsdl"/>`
      );
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    // Get media profiles
    const response = await this.soapRequest(
      "media_service",
      "http://www.onvif.org/ver10/media/wsdl/GetProfiles",
      `<GetProfiles xmlns="http://www.onvif.org/ver10/media/wsdl"/>`
    );
    
    // Parse profiles from SOAP response
    // This is simplified — real implementation would use proper XML parsing
    const profileMatches = response.match(/<trt:Profiles[^>]*token="([^"]+)"[^>]*>/g) || [];
    
    return profileMatches.map((match, i) => {
      const tokenMatch = match.match(/token="([^"]+)"/);
      const token = tokenMatch ? tokenMatch[1] : `profile_${i}`;
      
      return {
        externalId: token,
        channelNumber: i + 1,
        name: `Profile ${i + 1}`,
        isOnline: true,
      };
    });
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    const response = await this.soapRequest(
      "media_service",
      "http://www.onvif.org/ver10/media/wsdl/GetStreamUri",
      `
        <GetStreamUri xmlns="http://www.onvif.org/ver10/media/wsdl">
          <StreamSetup>
            <Stream xmlns="http://www.onvif.org/ver10/schema">RTP-Unicast</Stream>
            <Transport xmlns="http://www.onvif.org/ver10/schema">
              <Protocol>RTSP</Protocol>
            </Transport>
          </StreamSetup>
          <ProfileToken>${cameraExternalId}</ProfileToken>
        </GetStreamUri>
      `
    );
    
    // Extract URI from response
    const uriMatch = response.match(/<tt:Uri>([^<]+)<\/tt:Uri>/);
    if (!uriMatch) {
      throw new Error("Failed to get stream URI from ONVIF response");
    }
    
    // Add credentials to URI
    const uri = new URL(uriMatch[1]);
    uri.username = this.username;
    uri.password = this.password;
    
    return uri.toString();
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    // ONVIF Profile G for recording playback
    const startTime = request.startTime.toISOString();
    const endTime = request.endTime.toISOString();
    
    const response = await this.soapRequest(
      "replay_service",
      "http://www.onvif.org/ver10/replay/wsdl/GetReplayUri",
      `
        <GetReplayUri xmlns="http://www.onvif.org/ver10/replay/wsdl">
          <StreamSetup>
            <Stream xmlns="http://www.onvif.org/ver10/schema">RTP-Unicast</Stream>
            <Transport xmlns="http://www.onvif.org/ver10/schema">
              <Protocol>RTSP</Protocol>
            </Transport>
          </StreamSetup>
          <RecordingToken>${request.cameraExternalId}</RecordingToken>
        </GetReplayUri>
      `
    );
    
    const uriMatch = response.match(/<tt:Uri>([^<]+)<\/tt:Uri>/);
    if (!uriMatch) {
      throw new Error("Failed to get replay URI from ONVIF response");
    }
    
    const uri = new URL(uriMatch[1]);
    uri.username = this.username;
    uri.password = this.password;
    uri.searchParams.set("starttime", startTime);
    uri.searchParams.set("endtime", endTime);
    
    return uri.toString();
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    // ONVIF doesn't have a standard export API
    // Return the replay URL for client-side download/transcode
    const streamUrl = await this.getHistoricalStreamUrl(request);
    const durationSec = Math.floor((request.endTime.getTime() - request.startTime.getTime()) / 1000);
    
    return {
      streamUrl,
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const response = await this.soapRequest(
      "media_service",
      "http://www.onvif.org/ver10/media/wsdl/GetSnapshotUri",
      `
        <GetSnapshotUri xmlns="http://www.onvif.org/ver10/media/wsdl">
          <ProfileToken>${cameraExternalId}</ProfileToken>
        </GetSnapshotUri>
      `
    );
    
    const uriMatch = response.match(/<tt:Uri>([^<]+)<\/tt:Uri>/);
    if (!uriMatch) {
      throw new Error("Failed to get snapshot URI from ONVIF response");
    }
    
    const uri = new URL(uriMatch[1]);
    uri.username = this.username;
    uri.password = this.password;
    
    return uri.toString();
  }
}
```

---

## Adapter Factory

### `apps/api/src/dvr-adapters/index.ts`

```typescript
import type { DvrAdapter, DvrAdapterConfig } from "./adapter.interface.js";
import { VerkadaAdapter } from "./verkada/verkada.adapter.js";
import { EagleEyeAdapter } from "./eagleeye/eagleeye.adapter.js";
import { HikvisionAdapter } from "./hikvision/hikvision.adapter.js";
import { DahuaAdapter } from "./dahua/dahua.adapter.js";
import { OnvifAdapter } from "./onvif/onvif.adapter.js";

export type DvrProvider = 
  | "verkada" 
  | "eagle_eye" 
  | "rhombus" 
  | "hikvision" 
  | "dahua" 
  | "unifi_protect" 
  | "synology"
  | "onvif_generic";

export function createDvrAdapter(provider: DvrProvider, config: DvrAdapterConfig): DvrAdapter {
  switch (provider) {
    case "verkada":
      return new VerkadaAdapter(config);
    case "eagle_eye":
      return new EagleEyeAdapter(config);
    case "hikvision":
      return new HikvisionAdapter(config);
    case "dahua":
      return new DahuaAdapter(config);
    case "onvif_generic":
      return new OnvifAdapter(config);
    // TODO: Add more adapters (rhombus, unifi_protect, synology)
    default:
      throw new Error(`Unsupported DVR provider: ${provider}`);
  }
}

export * from "./adapter.interface.js";
```

---

## Summary

| Component | Description |
|-----------|-------------|
| **Schema** | `dvr_systems`, `dvr_cameras`, `video_clips`, `incidents` |
| **Cloud Adapters** | Verkada (HLS/JWT), Eagle Eye (OAuth/REST) |
| **On-Prem Adapters** | Hikvision (ISAPI), Dahua (HTTP API), ONVIF (SOAP) |
| **Factory** | `createDvrAdapter(provider, config)` |

### Key Design Decisions

1. **DVR-centric, not camera-centric** — Connect to the NVR/DVR, let it manage cameras
2. **On-demand clips** — Don't store footage, pull it when needed
3. **Temporary caching** — Downloaded clips expire after TTL
4. **Incident linking** — Clips tie to incidents for legal/insurance use
5. **Legal hold** — Prevent auto-deletion of evidence
6. **Provider abstraction** — Uniform interface regardless of DVR brand

---

## Additional Adapters

### UniFi Protect Adapter (`apps/api/src/dvr-adapters/unifi/unifi.adapter.ts`)

UniFi Protect has no official API, but the community has reverse-engineered it thoroughly.
Key resources:
- npm: `unifi-protect` (hjdhjd/unifi-protect)
- Python: `uiprotect` (uiprotect.readthedocs.io)

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

/**
 * UniFi Protect Adapter
 * 
 * Works with UniFi Dream Machine Pro, Cloud Key Gen2+, and NVR.
 * Uses the unofficial API (reverse-engineered from the web UI).
 * 
 * Authentication: Local user credentials, returns JWT + CSRF token.
 * 
 * For production, consider using the 'unifi-protect' npm package
 * which handles the binary websocket protocol for realtime events.
 */
export class UnifiProtectAdapter implements DvrAdapter {
  readonly provider = "unifi_protect";
  
  private host: string;
  private username: string;
  private password: string;
  private accessToken?: string;
  private csrfToken?: string;
  
  constructor(config: DvrAdapterConfig) {
    if (!config.host) throw new Error("UniFi Protect host required");
    if (!config.username || !config.password) throw new Error("UniFi Protect credentials required");
    
    this.host = config.host;
    this.username = config.username;
    this.password = config.password;
  }
  
  private get baseUrl() {
    return `https://${this.host}`;
  }
  
  /**
   * Authenticate and get access token
   */
  private async authenticate(): Promise<void> {
    const response = await fetch(`${this.baseUrl}/api/auth/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        username: this.username,
        password: this.password,
        rememberMe: false,
      }),
    });
    
    if (!response.ok) {
      throw new Error(`UniFi Protect auth failed: ${response.status}`);
    }
    
    // Token comes in Set-Cookie header
    const cookies = response.headers.get("set-cookie") || "";
    const tokenMatch = cookies.match(/TOKEN=([^;]+)/);
    if (tokenMatch) {
      this.accessToken = tokenMatch[1];
    }
    
    // CSRF token from response headers
    this.csrfToken = response.headers.get("x-csrf-token") || undefined;
  }
  
  private async request<T>(path: string, options: RequestInit = {}): Promise<T> {
    if (!this.accessToken) {
      await this.authenticate();
    }
    
    const response = await fetch(`${this.baseUrl}${path}`, {
      ...options,
      headers: {
        "Cookie": `TOKEN=${this.accessToken}`,
        "X-CSRF-Token": this.csrfToken || "",
        "Content-Type": "application/json",
        ...options.headers,
      },
    });
    
    if (response.status === 401) {
      // Token expired, re-auth
      await this.authenticate();
      return this.request(path, options);
    }
    
    if (!response.ok) {
      throw new Error(`UniFi Protect API error: ${response.status} ${response.statusText}`);
    }
    
    return response.json();
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.authenticate();
      await this.request("/proxy/protect/api/bootstrap");
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    const bootstrap = await this.request<any>("/proxy/protect/api/bootstrap");
    
    return (bootstrap.cameras || []).map((cam: any) => ({
      externalId: cam.id,
      name: cam.name || cam.id,
      location: cam.name,
      model: cam.type,
      serialNumber: cam.mac,
      isOnline: cam.state === "CONNECTED",
      lastSeenAt: cam.lastSeen ? new Date(cam.lastSeen) : undefined,
      retentionDays: Math.floor((cam.recordingSettings?.retentionDurationMs || 0) / 86400000),
      streamUrl: cam.channels?.[0]?.rtspAlias 
        ? `rtsp://${this.host}:7447/${cam.channels[0].rtspAlias}`
        : undefined,
      metadata: {
        firmwareVersion: cam.firmwareVersion,
        featureFlags: cam.featureFlags,
        recordingMode: cam.recordingSettings?.mode,
      },
    }));
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    const bootstrap = await this.request<any>("/proxy/protect/api/bootstrap");
    const camera = bootstrap.cameras?.find((c: any) => c.id === cameraExternalId);
    
    if (!camera) {
      throw new Error(`Camera not found: ${cameraExternalId}`);
    }
    
    // UniFi Protect provides RTSP streams per channel
    // Channel 0 = high res, Channel 1 = medium, Channel 2 = low
    const channelIndex = resolution === "high" ? 0 : 2;
    const channel = camera.channels?.[channelIndex];
    
    if (!channel?.rtspAlias) {
      throw new Error("RTSP stream not available for this camera");
    }
    
    return `rtsp://${this.host}:7447/${channel.rtspAlias}`;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    // UniFi Protect doesn't have a direct historical RTSP URL
    // You need to use the video export endpoint
    const startTs = request.startTime.getTime();
    const endTs = request.endTime.getTime();
    
    // This returns an HLS playlist for the time range
    return `${this.baseUrl}/proxy/protect/api/video/export?camera=${request.cameraExternalId}&start=${startTs}&end=${endTs}`;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    const startTs = request.startTime.getTime();
    const endTs = request.endTime.getTime();
    const durationSec = Math.floor((endTs - startTs) / 1000);
    
    // UniFi Protect video export endpoint
    // Returns MP4 directly
    const downloadUrl = `${this.baseUrl}/proxy/protect/api/video/export?camera=${request.cameraExternalId}&start=${startTs}&end=${endTs}`;
    
    return {
      downloadUrl,
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    const ts = timestamp ? timestamp.getTime() : Date.now();
    
    return `${this.baseUrl}/proxy/protect/api/thumbnails/${cameraExternalId}?ts=${ts}`;
  }
  
  /**
   * UniFi Protect supports realtime motion events via websocket
   * The 'unifi-protect' npm package handles the binary protocol
   */
  async getMotionEvents(cameraExternalId: string, startTime: Date, endTime: Date) {
    const start = startTime.getTime();
    const end = endTime.getTime();
    
    const events = await this.request<any[]>(
      `/proxy/protect/api/events?cameras=${cameraExternalId}&start=${start}&end=${end}&types=motion`
    );
    
    return events.map((evt) => ({
      timestamp: new Date(evt.start),
      durationSec: Math.floor((evt.end - evt.start) / 1000),
      type: evt.type,
    }));
  }
}
```

---

### Synology Surveillance Station Adapter (`apps/api/src/dvr-adapters/synology/synology.adapter.ts`)

Synology has an official, well-documented API.
API Docs: https://global.download.synology.com/download/Document/Software/DeveloperGuide/Package/SurveillanceStation/All/enu/Surveillance_Station_Web_API.pdf

```typescript
import type { DvrAdapter, DvrAdapterConfig, DvrCamera, ClipRequest, ClipResult } from "../adapter.interface.js";

/**
 * Synology Surveillance Station Adapter
 * 
 * Works with any Synology NAS running Surveillance Station.
 * Uses the official Synology Web API.
 * 
 * Default ports:
 * - HTTP: 5000
 * - HTTPS: 5001
 * 
 * API Documentation:
 * https://global.download.synology.com/download/Document/Software/DeveloperGuide/Package/SurveillanceStation/All/enu/Surveillance_Station_Web_API.pdf
 */
export class SynologyAdapter implements DvrAdapter {
  readonly provider = "synology";
  
  private host: string;
  private port: number;
  private username: string;
  private password: string;
  private useHttps: boolean;
  private sid?: string; // Session ID
  
  constructor(config: DvrAdapterConfig) {
    if (!config.host) throw new Error("Synology host required");
    if (!config.username || !config.password) throw new Error("Synology credentials required");
    
    this.host = config.host;
    this.port = config.port || 5001;
    this.username = config.username;
    this.password = config.password;
    this.useHttps = this.port === 5001;
  }
  
  private get baseUrl() {
    const protocol = this.useHttps ? "https" : "http";
    return `${protocol}://${this.host}:${this.port}`;
  }
  
  /**
   * Authenticate and get session ID
   */
  private async authenticate(): Promise<void> {
    const params = new URLSearchParams({
      api: "SYNO.API.Auth",
      version: "6",
      method: "login",
      account: this.username,
      passwd: this.password,
      session: "SurveillanceStation",
      format: "sid",
    });
    
    const response = await fetch(`${this.baseUrl}/webapi/auth.cgi?${params}`);
    const data = await response.json();
    
    if (!data.success) {
      throw new Error(`Synology auth failed: ${JSON.stringify(data.error)}`);
    }
    
    this.sid = data.data.sid;
  }
  
  private async request<T>(api: string, method: string, version: number, extraParams: Record<string, string> = {}): Promise<T> {
    if (!this.sid) {
      await this.authenticate();
    }
    
    const params = new URLSearchParams({
      api,
      version: String(version),
      method,
      _sid: this.sid!,
      ...extraParams,
    });
    
    const response = await fetch(`${this.baseUrl}/webapi/entry.cgi?${params}`);
    const data = await response.json();
    
    if (!data.success) {
      if (data.error?.code === 105) {
        // Session expired
        await this.authenticate();
        return this.request(api, method, version, extraParams);
      }
      throw new Error(`Synology API error: ${JSON.stringify(data.error)}`);
    }
    
    return data.data as T;
  }
  
  async testConnection(): Promise<{ ok: boolean; error?: string }> {
    try {
      await this.authenticate();
      await this.request("SYNO.SurveillanceStation.Info", "GetInfo", 1);
      return { ok: true };
    } catch (e) {
      return { ok: false, error: e instanceof Error ? e.message : "Unknown error" };
    }
  }
  
  async listCameras(): Promise<DvrCamera[]> {
    const data = await this.request<{ cameras: any[] }>(
      "SYNO.SurveillanceStation.Camera",
      "List",
      9,
      { basic: "true", streamInfo: "true", privCamType: "3" }
    );
    
    return (data.cameras || []).map((cam) => ({
      externalId: String(cam.id),
      channelNumber: cam.id,
      name: cam.name || cam.newName || `Camera ${cam.id}`,
      location: cam.name,
      model: cam.model,
      serialNumber: cam.deviceType,
      isOnline: cam.status === 1, // 1 = normal/recording
      retentionDays: cam.recording?.retentionDays,
      streamUrl: cam.streamPath 
        ? `rtsp://${this.host}:${cam.rtspPort || 554}${cam.streamPath}`
        : undefined,
      metadata: {
        vendor: cam.vendor,
        resolution: cam.resolution,
        fps: cam.fps,
        status: cam.status,
        recordStatus: cam.recStatus,
      },
    }));
  }
  
  async getLiveStreamUrl(cameraExternalId: string, resolution: "low" | "high" = "high"): Promise<string> {
    // Synology provides live stream via GetLiveViewPath
    const data = await this.request<{ paths: any[] }>(
      "SYNO.SurveillanceStation.Camera",
      "GetLiveViewPath",
      9,
      { idList: cameraExternalId }
    );
    
    const cam = data.paths?.[0];
    if (!cam) {
      throw new Error(`Camera not found: ${cameraExternalId}`);
    }
    
    // Use RTSP or MJPEG path
    const streamPath = resolution === "high" 
      ? (cam.rtspPath || cam.mjpegHttpPath)
      : (cam.mxpegHttpPath || cam.mjpegHttpPath);
    
    if (streamPath?.startsWith("rtsp://")) {
      return streamPath;
    }
    
    return `${this.baseUrl}${streamPath}`;
  }
  
  async getHistoricalStreamUrl(request: ClipRequest): Promise<string> {
    // Synology playback via Recording.Stream
    const startTime = Math.floor(request.startTime.getTime() / 1000);
    const endTime = Math.floor(request.endTime.getTime() / 1000);
    
    const params = new URLSearchParams({
      api: "SYNO.SurveillanceStation.Recording.Stream",
      version: "1",
      method: "Stream",
      cameraId: request.cameraExternalId,
      fromTime: String(startTime),
      toTime: String(endTime),
      _sid: this.sid!,
    });
    
    return `${this.baseUrl}/webapi/entry.cgi?${params}`;
  }
  
  async requestClipExport(request: ClipRequest): Promise<ClipResult> {
    const startTime = Math.floor(request.startTime.getTime() / 1000);
    const endTime = Math.floor(request.endTime.getTime() / 1000);
    const durationSec = endTime - startTime;
    
    // Start export task
    const exportData = await this.request<{ taskId: string }>(
      "SYNO.SurveillanceStation.Recording.Export",
      "Save",
      1,
      {
        cameraId: request.cameraExternalId,
        fromTime: String(startTime),
        toTime: String(endTime),
        format: "mp4",
      }
    );
    
    // Build download URL
    const downloadParams = new URLSearchParams({
      api: "SYNO.SurveillanceStation.Recording.Export",
      version: "1",
      method: "Download",
      taskId: exportData.taskId,
      _sid: this.sid!,
    });
    
    return {
      externalRef: exportData.taskId,
      downloadUrl: `${this.baseUrl}/webapi/entry.cgi?${downloadParams}`,
      durationSec,
    };
  }
  
  async getThumbnail(cameraExternalId: string, timestamp?: Date): Promise<string> {
    if (timestamp) {
      // Historical snapshot
      const ts = Math.floor(timestamp.getTime() / 1000);
      const params = new URLSearchParams({
        api: "SYNO.SurveillanceStation.Recording",
        version: "5",
        method: "GetSnapshot",
        cameraId: cameraExternalId,
        timestamp: String(ts),
        _sid: this.sid!,
      });
      return `${this.baseUrl}/webapi/entry.cgi?${params}`;
    }
    
    // Live snapshot
    const params = new URLSearchParams({
      api: "SYNO.SurveillanceStation.Camera",
      version: "9",
      method: "GetSnapshot",
      cameraId: cameraExternalId,
      preview: "true",
      _sid: this.sid!,
    });
    
    return `${this.baseUrl}/webapi/entry.cgi?${params}`;
  }
  
  async getMotionEvents(cameraExternalId: string, startTime: Date, endTime: Date) {
    const start = Math.floor(startTime.getTime() / 1000);
    const end = Math.floor(endTime.getTime() / 1000);
    
    const data = await this.request<{ events: any[] }>(
      "SYNO.SurveillanceStation.Recording",
      "List",
      5,
      {
        cameraIds: cameraExternalId,
        fromTime: String(start),
        toTime: String(end),
        limit: "1000",
      }
    );
    
    return (data.events || []).map((evt) => ({
      timestamp: new Date(evt.startTime * 1000),
      durationSec: evt.stopTime - evt.startTime,
      type: "recording", // Synology records on motion by default
    }));
  }
  
  /**
   * Logout and cleanup session
   */
  async disconnect(): Promise<void> {
    if (this.sid) {
      await this.request("SYNO.API.Auth", "logout", 1, { session: "SurveillanceStation" });
      this.sid = undefined;
    }
  }
}
```

---

## Updated Adapter Factory

### `apps/api/src/dvr-adapters/index.ts`

```typescript
import type { DvrAdapter, DvrAdapterConfig } from "./adapter.interface.js";
import { VerkadaAdapter } from "./verkada/verkada.adapter.js";
import { EagleEyeAdapter } from "./eagleeye/eagleeye.adapter.js";
import { HikvisionAdapter } from "./hikvision/hikvision.adapter.js";
import { DahuaAdapter } from "./dahua/dahua.adapter.js";
import { OnvifAdapter } from "./onvif/onvif.adapter.js";
import { UnifiProtectAdapter } from "./unifi/unifi.adapter.js";
import { SynologyAdapter } from "./synology/synology.adapter.js";

export type DvrProvider = 
  | "verkada" 
  | "eagle_eye" 
  | "rhombus" 
  | "hikvision" 
  | "dahua" 
  | "unifi_protect" 
  | "synology"
  | "onvif_generic";

export function createDvrAdapter(provider: DvrProvider, config: DvrAdapterConfig): DvrAdapter {
  switch (provider) {
    case "verkada":
      return new VerkadaAdapter(config);
    case "eagle_eye":
      return new EagleEyeAdapter(config);
    case "hikvision":
      return new HikvisionAdapter(config);
    case "dahua":
      return new DahuaAdapter(config);
    case "onvif_generic":
      return new OnvifAdapter(config);
    case "unifi_protect":
      return new UnifiProtectAdapter(config);
    case "synology":
      return new SynologyAdapter(config);
    // TODO: Add Rhombus adapter (cloud, similar to Verkada)
    default:
      throw new Error(`Unsupported DVR provider: ${provider}`);
  }
}

export * from "./adapter.interface.js";
```

---

## Summary of All Adapters

| Provider | Type | Auth | Streams | Notes |
|----------|------|------|---------|-------|
| **Verkada** | Cloud | API Key + JWT | HLS | Per-camera licensing |
| **Eagle Eye** | Cloud | OAuth2 | HLS/Direct | Good API docs |
| **Hikvision** | On-prem | Digest Auth | RTSP | ISAPI protocol |
| **Dahua** | On-prem | Digest Auth | RTSP | HTTP API |
| **ONVIF** | On-prem | WS-Security | RTSP | Generic, works with most |
| **UniFi Protect** | On-prem | Local Auth + JWT | RTSP/HLS | Unofficial API, very common in SMB |
| **Synology** | On-prem | Session Auth | RTSP/MJPEG | Official API, well-documented |

### Next Steps

1. Add Rhombus adapter (cloud, similar to Verkada)
2. Build API routes for DVR management
3. Build web UI for camera list, clip requests, incident management
