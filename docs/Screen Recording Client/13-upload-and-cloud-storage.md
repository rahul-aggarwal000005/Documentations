# 13. Upload and cloud storage

Upload is **cooperative**: the local stack captures bytes and PUTs to URLs; **your Sprinklr backend** creates multipart uploads and issues credentials.

---

## Storage providers

Enum `StorageProvider` (`ScreenRecorderCommons`):

| Value | Upload manager class |
|-------|----------------------|
| `S3` | `S3UploadManager` |
| `AZURE` | `AzureUploadManager` |
| `GCP` | `GcpUploadManager` |

Selected at connect via `?storageService=` and sent to agent in `SetRecorderLaunchParams`.

---

## UploadStateParams

Client sends upload initialization data in hub **`UploadInitiated`**. Common fields (`UploadStateParams`):

| Field | Typical use |
|-------|-------------|
| `uploadUrl` | Base URL or endpoint |
| `uploadKey` | Object key |
| `uploadId` | Multipart upload ID (S3) |
| `recordingUrl` | Final playback URL placeholder |
| `sasContainerUri` | Azure |
| `container` | Container/bucket |
| `uploadPath` | Path prefix |
| `sasToken` | Azure SAS |
| `blockSize` | Chunk size hint |

`UploadPayloadProcessor` normalizes client JSON per provider before agent stores on `RecordingState`.

---

## S3 flow (detailed)

### 1. INITIATE_UPLOAD (agent → client)

After FFmpeg starts, agent sends payload with `identifier` and display count. Client should call backend to **create multipart upload** per display.

### 2. UploadInitiated (client → hub → agent)

Client calls hub with processed upload states. Agent:

- `recordingState.SetUploadStates(uploadStates)`
- `UploadManager.UploadInitiated` per display

### 3. GET_UPLOAD_URLS (agent → client)

`S3UploadManager.RequestForUploadUrls`:

- Computes part numbers from current part index (`UploaderUtils.GetSignPartNumbers`).
- IPC payload: `GetUploadUrlsPayload` (identifier, displayId, partNumbers, uploadState).

Client backend returns presigned URLs.

### 4. UploadUrls (client → hub → agent)

`UploadUrlsProcessor` extracts URL array. Agent uploads chunk via **`HttpClient` PUT**.

Retries: `MAX_RETRIES = 10` in S3 manager; `RetryUploadHandle` utilities.

### 5. During recording

Chunks produced every **512 KB** from FFmpeg may trigger additional part uploads before stop.

### 6. FINISH_UPLOAD (agent → client)

`RecordingManager` / upload completion builds **`JObject` recording data** per provider (`GetRecordingData` on display states) — includes moments, parts, durations.

Client completes multipart on backend and stores case metadata.

### 7. RecordingUploaded (client → hub)

Acknowledgment logged on agent; session cleanup as needed.

---

## Azure flow (summary)

- Uses **`AzureUploadManager`** and block blob patterns.
- `UploadQueueManager` may queue block uploads.
- Client provides SAS-related fields in `UploadStateParams`.
- Init components in `ui/.../AzureInitiateUpload.tsx` show test harness shape (dev only).

---

## GCP flow (summary)

- **`GcpUploadManager`** + `GcpUploadHandle`.
- Resumable upload style with HTTP client.
- `GcpDisplayState` for metadata assembly.

---

## UploadQueueManager

Serializes / queues upload work to avoid overwhelming network or duplicating concurrent PUTs for same display.

---

## HttpClient

Agent uses injected **`HttpClient`** singleton for PUT requests to presigned URLs. No Sprinklr cloud API calls hardcoded in agent for presign—only client-provided URLs.

---

## Security note

Presigned URLs are **time-limited** and **scoped**. The agent machine never needs long-term AWS keys if integration is correct.

JWT on `UploadInitiated` and `UploadUrls` ensures random local processes cannot trigger uploads without Sprinklr-issued tokens.

---

## Sequence diagram (S3)

```mermaid
sequenceDiagram
    participant Agent
    participant Core
    participant Client
    participant API as Sprinklr API
    participant S3

    Agent->>Core: INITIATE_UPLOAD
    Core->>Client: INITIATE_UPLOAD
    Client->>API: create multipart
    API-->>Client: uploadId, keys
    Client->>Core: UploadInitiated
    Core->>Agent: IPC UploadInitiated
    Agent->>Core: GET_UPLOAD_URLS
    Core->>Client: GET_UPLOAD_URLS
    Client->>API: presign parts
    API-->>Client: URLs
    Client->>Core: UploadUrls
    Core->>Agent: IPC UploadUrls
    Agent->>S3: PUT chunk
```

---

## Next

→ [Security](./14-security.md)  
→ [External client integration](./20-external-client-integration.md)
