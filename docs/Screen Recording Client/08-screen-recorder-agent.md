# 8. ScreenRecorderAgent (user-session worker)

**ScreenRecorderAgent** runs in the **logged-in user's Windows session**. It performs screen capture, encoding, and upload. It never opens a SignalR connection.

---

## How it starts

Core launches:

```text
ScreenRecorderAgent.exe {userName} {pipeName} {licenseKey}
```

Parsed in `ParsedRuntimeOptions` / `RuntimeOptions`:

| Arg | Field |
|-----|-------|
| 0 | `AgentName` (username) |
| 1 | `PipeName` |
| 2 | `LicenseKey` |

Then `RSAUtils.Initialize(licenseKey)` and generic host starts.

---

## Hosted and singleton services

From `ScreenRecorderAgent/Program.cs`:

| Registration | Role |
|--------------|------|
| `IPCConnectionClientService` | Named pipe client + reader (also `IConnectionClient`) |
| `AgentConnectionActionHandlers` | Dispatches IPC commands |
| `LivenessService` | Periodic `HEARTBEAT` to Core |
| `TimedLoggerService` | Log flushing |
| `RecordingManager` | Recording orchestration |
| `RecordingController` | Public operations from handlers |
| `RecordingStateManager` | Current `RecordingState` |
| `UploadManager` / `UploadQueueManager` | Cloud uploads |
| `DisplayTrackerProcess` | DisplayTracker lifecycle |
| `HeartbeatService` | Sprinklr client heartbeat watchdog |
| `EventNotificationService` | `EVENT_NOTIFICATION` IPC |
| `StorageService` | Current `StorageProvider` |

---

## IPCConnectionClientService

1. `ConnectAsync` to pipe name from args.
2. `ExecuteAsync` loop: read lines → deserialize `TransitIPCMessage` → write to `AgentIPCChannel` with sender `"CORE"`.
3. `PublishAsync` — write agent-originated messages to Core.

If pipe disconnects, channel writer completes and handlers shut down.

---

## AgentConnectionActionHandlers

Switch on `message.Type` from Core:

| IPC type | Action |
|----------|--------|
| `SetRecorderLaunchParams` | Parse `storageProviderString` → `StorageService` + `RecordingController` |
| `RecordingHeartbeat` | Validate caseId/interactionId → `HeartbeatService.MarkHeartbeatReceived` |
| `StartRecording` | Start monitoring + `RecordingController.StartRecording` |
| `PauseRecording` | Pause FFmpeg instances |
| `ResumeRecording` | Resume |
| `StopRecording` | Stop monitoring + stop recording |
| `UploadInitiated` | Process payload → `UploadInitiated` on state |
| `UploadUrls` | Pass presigned URLs to upload manager |
| `RecordingUploaded` | Log acknowledgment |
| `OnDisconnectedAsync` | Stop recording; `Environment.Exit(0)` |

---

## RecordingController

Facade over:

- `RecordingManager` — start/stop/pause/resume logic
- `UploadManager` — provider uploads
- `RecordingStateManager` — active state

`DirectlyStopRecording` — emergency stop used when heartbeats fail.

---

## RecordingState and DisplayState

**`RecordingState`** — one active recording:

- `identifier`, `metadata` (`StartRecordingParams`)
- Collection of **`DisplayState`** (one per monitor)
- Platform time delta for sync
- Upload states per display (provider-specific)

**`DisplayState`** (abstract) — per monitor:

- Owns **`FFmpegRecorder`**
- Tracks moments (pause, resume, active monitor markers)
- Provider subclasses: `S3DisplayState`, `AzureDisplayState`, `GcpDisplayState`

Factory: `DisplayState.CreateDisplayState(storageProvider, ...)`.

---

## HeartbeatService (client-driven)

When recording starts, `StartMonitoring(DirectlyStopRecording)`:

- Expects hub-forwarded **`RecordingHeartbeat`** with matching `caseId` / `interactionId`.
- Interval: **30s** expected, **5s** grace → auto-stop if client silent.

This protects against Sprinklr app crashes while recording continues.

---

## LivenessService (agent → Core)

Every **`LivenessConstants.HEARTBEAT_INTERVAL`** (5 seconds):

- Sends IPC `HEARTBEAT` with `beatTime`.
- On start, sends `GET_LAUNCH_PARAMS` once.

Core's `AgentLivenessMonitor` restarts agent if heartbeats stop (~7s).

---

## EventNotificationService

Builds `EventNotificationPayload` and sends IPC `EVENT_NOTIFICATION`:

- `StartSuccess` / `StartFailed`
- `StopSuccess` / `StopFailed`
- Pause/resume variants
- `RecorderProcessExited`

Types in `ScreenRecorderAgent/Constants/EventNotificationTypes.cs`.

---

## StorageService

Holds current **`StorageProvider`** enum (`S3`, `AZURE`, `GCP`). Set from launch params before recording.

`UploadManager.UpdateStorageProvider` constructs the correct `BaseUploadManager` implementation.

---

## Paths and binaries (agent view)

From `Paths.cs` (relative to agent install directory):

| Path constant | File |
|---------------|------|
| `FFMPEG_RECORDER_PATH` | `bin\ffmpeg.exe` |
| `MULTI_DISPLAY_TRACKER_PATH` | `DisplayTracker.exe` |
| `RECORDING_DATA_FOLDER` | `C:\Sprinklr\recording-data` |

---

## Process exit

Normal: `OnDisconnectedAsync` → stop → `Environment.Exit(0)`.

Abnormal: pipe broken, unhandled exception in hosted services (logged to `recording_logs.txt`).

---

## Next

→ [FFmpeg](./09-ffmpeg.md)  
→ [DisplayTracker](./10-display-tracker.md)  
→ [Recording lifecycle](./12-recording-lifecycle.md)
