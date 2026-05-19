# 12. Recording lifecycle

End-to-end phases from **SignalR connect** through **upload complete**.

---

## Phase 0: Prerequisites

- [ ] MSI installed; service running  
- [ ] Hosts entry for `spr-recorder.sprinklr.com`  
- [ ] User logged into Windows interactively  
- [ ] Sprinklr app can obtain valid JWT for hub calls  

---

## Phase 1: Connect

**Client:** `HubConnection.Start()` with `?storageService=S3|AZURE|GCP`.

**Core:**

1. `TRIGGER_VALIDATION` → client.
2. Register user ↔ connectionId.
3. Launch agent + pipe.
4. Agent → `GET_LAUNCH_PARAMS` → Core → `SetRecorderLaunchParams`.

**Outcome:** Storage provider configured; agent idle.

---

## Phase 2: Start recording

**Client:** `StartRecording(identifier, metadata, videoConfiguration, token)`.

**metadata:**

```json
{
  "platformTime": 1716123456789,
  "params": {
    "caseId": "case-123",
    "interactionId": "int-456"
  }
}
```

**Agent:**

1. `HeartbeatService.StartMonitoring` (client heartbeat watchdog).
2. Create `RecordingState`; compute platform time delta.
3. Launch **DisplayTracker**.
4. For each monitor: create `DisplayState`, start **FFmpeg**.
5. Subscribe to active monitor changes.
6. IPC → `INITIATE_UPLOAD` → client must prepare backend upload.
7. `EVENT_NOTIFICATION` → `StartSuccess` or `StartFailed`.

**Client responsibility:** On `INITIATE_UPLOAD`, call your API and then hub **`UploadInitiated`**.

---

## Phase 3: Recording in progress

Parallel activities:

| Activity | Mechanism |
|----------|-----------|
| Video chunks | FFmpeg stdout → upload buffer / part upload |
| Active monitor | DisplayTracker → moments |
| Client alive | Hub `Heartbeat(caseId, interactionId)` every ~30s |
| Agent alive | IPC `HEARTBEAT` every 5s to Core |

**Pause / resume:** Hub → IPC → FFmpeg `p` / `r` stdin.

---

## Phase 4: Upload orchestration (S3 pattern)

Loop until recording ends:

1. Agent needs URLs → `GET_UPLOAD_URLS` (displayId, part numbers, upload state).
2. Client presigns via backend → `UploadUrls(displayId, partNumbers, payload, token)`.
3. Agent HTTP PUTs chunk data.
4. Repeat for each part / display.

Azure/GCP: similar cooperative pattern with provider-specific payloads (`UploadPayloadProcessor`, `UploadUrlsProcessor`).

---

## Phase 5: Stop recording

**Client:** `StopRecording()` (no token required).

**Agent:**

1. `HeartbeatService.StopMonitoring`.
2. Stop FFmpeg; kill DisplayTracker.
3. Delays (2.5s × 2) for graceful shutdown; optional force stop.
4. Flush uploads; build recording metadata.
5. IPC `FINISH_UPLOAD` → client persists metadata in backend.
6. `EVENT_NOTIFICATION` `StopSuccess` / `StopFailed`.

**Client:** `RecordingUploaded(identifier)` when backend commit done.

---

## Phase 6: Disconnect

SignalR disconnect → Core `CloseAgentForConnection` → agent `OnDisconnectedAsync` → **`Environment.Exit(0)`**.

---

## State machine (simplified)

```text
        ┌──────────┐
        │  Idle    │
        └────┬─────┘
             │ StartRecording
             ▼
        ┌──────────┐     fail    ┌────────────┐
        │ Recording│────────────►│ StartFailed│
        └────┬─────┘             └────────────┘
             │ StopRecording / heartbeat timeout
             ▼
        ┌──────────┐
        │ Stopping │
        └────┬─────┘
             │ FINISH_UPLOAD
             ▼
        ┌──────────┐
        │  Done    │
        └──────────┘
```

---

## Identifiers

| ID | Scope |
|----|--------|
| `identifier` | One recording session (client-chosen string) |
| `caseId` / `interactionId` | Sprinklr business entities in metadata |
| `displayId` | One monitor stream within a recording |
| SignalR `ConnectionId` | One app connection to Core |

---

## Overlapping start requests

`RecordingManager` queues a new start if one is pending; may stop ongoing recording before starting new identifier (see logs "Ignoring previous start recording identifier").

---

## Emergency stop

| Trigger | Action |
|---------|--------|
| Missed client heartbeat | `DirectlyStopRecording` |
| Hub disconnect | Stop + agent exit |
| Upload state error on `UploadInitiated` | Stop recording |

---

## Next

→ [Upload and cloud storage](./13-upload-and-cloud-storage.md)  
→ [SignalR API reference](./19-signalr-api-reference.md)
