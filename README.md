# PropGlue DVR Integration

DVR/NVR integration adapters and schema for PropGlue property management platform.

## Overview

This repo contains:
- **Database schema** (Drizzle ORM) for DVR systems, cameras, video clips, and incidents
- **Adapter interface** for uniform DVR provider handling
- **Cloud adapters**: Verkada, Eagle Eye
- **On-prem adapters**: Hikvision, Dahua, ONVIF, UniFi Protect, Synology

## Design Principles

- **DVR-centric**: Connect to the NVR/DVR, not individual cameras
- **On-demand clips**: Pull footage when needed, don't bulk-store
- **Metadata indexing**: Search and link clips to incidents
- **Provider abstraction**: Uniform interface regardless of DVR brand

## Structure

```
packages/db/src/schema/
  dvr.ts                    # Database schema (Drizzle ORM)

apps/api/src/dvr-adapters/
  adapter.interface.ts      # DVR adapter interface
  index.ts                  # Adapter factory
  verkada/
    verkada.adapter.ts      # Verkada cloud adapter
  eagleeye/
    eagleeye.adapter.ts     # Eagle Eye cloud adapter
  hikvision/
    hikvision.adapter.ts    # Hikvision ISAPI adapter
  dahua/
    dahua.adapter.ts        # Dahua HTTP API adapter
  onvif/
    onvif.adapter.ts        # ONVIF generic adapter
  unifi/
    unifi.adapter.ts        # UniFi Protect adapter
  synology/
    synology.adapter.ts     # Synology Surveillance Station adapter
```

## Supported Providers

| Provider | Type | Auth | Streams | Status |
|----------|------|------|---------|--------|
| **Verkada** | Cloud | API Key + JWT | HLS | ✅ Ready |
| **Eagle Eye** | Cloud | OAuth2 | HLS/Direct | ✅ Ready |
| **Hikvision** | On-prem | Digest Auth | RTSP | ✅ Ready |
| **Dahua** | On-prem | Digest Auth | RTSP | ✅ Ready |
| **ONVIF** | On-prem | WS-Security | RTSP | ✅ Ready |
| **UniFi Protect** | On-prem | Local Auth | RTSP/HLS | ✅ Ready |
| **Synology** | On-prem | Session Auth | RTSP/MJPEG | ✅ Ready |
| **Rhombus** | Cloud | API Key | HLS | 🚧 TODO |
| **Milestone** | On-prem/Cloud | Various | RTSP/HLS | 🚧 TODO |
| **Genetec** | On-prem/Cloud | Various | RTSP | 🚧 TODO |

## Usage

### Create adapter instance

```typescript
import { createDvrAdapter } from './dvr-adapters';

// Cloud example (Verkada)
const verkada = createDvrAdapter('verkada', {
  apiKey: 'your-api-key',
  orgId: 'your-org-id',
  region: 'api' // or 'eu', 'apac'
});

// On-prem example (Hikvision)
const hikvision = createDvrAdapter('hikvision', {
  host: '192.168.1.100',
  port: 80,
  username: 'admin',
  password: 'password123'
});

// Test connection
const { ok, error } = await verkada.testConnection();
if (!ok) {
  console.error('Connection failed:', error);
}

// List cameras
const cameras = await verkada.listCameras();
console.log(`Found ${cameras.length} cameras`);

// Get live stream
const streamUrl = await verkada.getLiveStreamUrl(cameras[0].externalId);

// Request historical clip
const clip = await verkada.requestClipExport({
  cameraExternalId: cameras[0].externalId,
  startTime: new Date('2026-04-01T10:00:00Z'),
  endTime: new Date('2026-04-01T10:05:00Z'),
  resolution: 'high'
});

console.log('Download clip from:', clip.downloadUrl);
```

## Database Schema

See [packages/db/src/schema/dvr.ts](packages/db/src/schema/dvr.ts) for full schema.

**Key tables:**
- `dvr_systems` - DVR/NVR connection details
- `dvr_cameras` - Synced camera list
- `video_clips` - On-demand clip requests
- `incidents` - Security/maintenance incidents linked to clips

## License

MIT

## Author

Greenwire Solutions
