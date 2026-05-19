# 6. System architecture

This is the **central architecture** article: how every piece connects.

---

## Layered view

```text
┌──────────────────────────────────────────────────────────────────┐
│ LAYER 1: Sprinklr application (external repo)                     │
│  - Case / interaction UI                                          │
│  - Backend APIs (S3 multipart, presign, complete)                 │
│  - SignalR CLIENT                                                 │
└────────────────────────────┬─────────────────────────────────────┘
                             │ HTTPS + SignalR
                             │ /hubs/recorder
┌────────────────────────────▼─────────────────────────────────────┐
│ LAYER 2: ScreenRecorderCore (Windows Service)                     │
│  - Kestrel :25256                                                 │
│  - RecorderActionsHub                                             │
│  - AgentConnectionRegistry                                        │
│  - AgentIPCIngressService + AgentIPCProcessorService              │
│  - TokenService, filters, startup validation                      │
└────────────────────────────┬─────────────────────────────────────┘
                             │ Named pipe (JSON lines)
┌────────────────────────────▼─────────────────────────────────────┐
│ LAYER 3: ScreenRecorderAgent (user session process)             │
│  - AgentConnectionActionHandlers                                  │
│  - RecordingManager / RecordingController                         │
│  - UploadManager (S3 | Azure | GCP)                               │
│  - EventNotificationService, HeartbeatService, LivenessService    │
└───────┬──────────────────────────────┬───────────────────────────┘
        │                              │
        ▼                              ▼
┌───────────────┐              ┌──────────────────┐
│ ffmpeg.exe    │              │ DisplayTracker   │
│ (per display) │              │ .exe             │
└───────────────┘              └──────────────────┘
        │
        ▼
   Cloud storage (via presigned URLs from YOUR backend)
```

---

## Why three layers?

| Constraint | Design response |
|------------|-----------------|
| Service cannot see user desktop | Agent in user session |
| Untrusted browser/desktop app must not drive FFmpeg directly | Core validates JWT + rate limits |
| Agent crash should not kill service | Separate process; liveness restart |
| Upload credentials belong in cloud backend | Client orchestrates presign; agent only PUTs bytes |

---

## Connection bootstrap sequence

```mermaid
sequenceDiagram
    participant App as Sprinklr client
    participant Core as ScreenRecorderCore
    participant Agent as ScreenRecorderAgent

    App->>Core: Connect SignalR (?storageService=S3)
    Core->>App: TRIGGER_VALIDATION
    Core->>Core: Resolve user from TCP
    Core->>Agent: Launch process + create pipe
    Agent->>Core: Connect pipe
    Agent->>Core: GET_LAUNCH_PARAMS
    Core->>Agent: SetRecorderLaunchParams (S3)
    Note over App,Agent: Ready for StartRecording
```

---

## Recording command path

```mermaid
sequenceDiagram
    participant App as Sprinklr client
    participant Core as Core hub
    participant Agent as Agent

    App->>Core: StartRecording(id, metadata, videoConfig, token)
    Core->>Agent: IPC StartRecording
    Agent->>Agent: Launch DisplayTracker + FFmpeg per display
    Agent->>Core: INITIATE_UPLOAD
    Core->>App: INITIATE_UPLOAD
    Agent->>Core: EVENT_NOTIFICATION StartSuccess
    Core->>App: EVENT_NOTIFICATION
```

---

## Core components (map)

| Component | File / area | Responsibility |
|-----------|-------------|----------------|
| `Program` | `ScreenRecorderCore/Program.cs` | Build host, map hub, run Kestrel |
| `RecorderActionsHub` | `Hubs/RecorderActionsHub.cs` | Public SignalR API |
| `AgentConnectionRegistry` | `IPC/Registry/AgentConnectionRegistry.cs` | Users, pipes, launch/kill agent |
| `AgentController` | `IPC/AgentController.cs` | One named pipe server per connection |
| `AgentIPCIngressService` | `IPC/AgentIPCIngressService.cs` | Read pipe → channel |
| `AgentIPCProcessorService` | `IPC/AgentIPCProcessorService.cs` | Channel → SignalR |
| `TokenService` | `Infra/Tokens/TokenService.cs` | JWT validation |
| Hub filters | `Server/Filters/` | Rate limit, token, schema |

Deep dive: [ScreenRecorderCore](./07-screen-recorder-core.md).

---

## Agent components (map)

| Component | Responsibility |
|-----------|----------------|
| `IPCConnectionClientService` | Pipe client; read Core messages → channel |
| `AgentConnectionActionHandlers` | Channel → recording/upload actions |
| `RecordingManager` | Orchestrate start/stop, displays, moments |
| `RecordingController` | Thin facade over manager + upload |
| `FFmpegRecorder` | One FFmpeg per display |
| `UploadManager` | Provider-specific upload |
| `DisplayTrackerProcess` | Host DisplayTracker.exe |
| `HeartbeatService` | Client recording heartbeat watchdog |
| `LivenessService` | Agent → Core keepalive |
| `EventNotificationService` | Success/failure notifications to client |

Deep dive: [ScreenRecorderAgent](./08-screen-recorder-agent.md).

---

## Shared library

**ScreenRecorderCommons** holds:

- IPC message models (`IPCMessage`, `TransitIPCMessage`, `QueueIPCMessage`)
- `StartRecordingParams`, `UploadStateParams`
- `Paths`, `StorageProvider`, `ApplicationMeta`
- `RSAUtils`, `PipeUtils`, rate limiter

Both Core and Agent reference it. Core has `InternalsVisibleTo` for some internals.

---

## State ownership

| State | Owner |
|-------|--------|
| SignalR connection ↔ user | `AgentConnectionRegistry` |
| Current recording (displays, chunks, upload state) | `RecordingStateManager` (agent) |
| Storage provider enum | `StorageService` (agent), set from launch params |
| JWT validation keys | `TokenService` (core), from license file |

---

## Failure and recovery

| Failure | Behavior |
|---------|----------|
| Agent misses Core heartbeat (~7s) | Core kills and relaunches agent |
| Client misses recording heartbeat (~35s) | Agent stops recording |
| SignalR disconnect | Core stops agent; process exits |
| Invalid token on hub call | Hub filter throws; method not run |
| FFmpeg crash | Logged; notifications; stop/upload paths |

---

## What runs where (checklist)

- [ ] **SignalR server** → Core only  
- [ ] **Named pipe server** → Core  
- [ ] **Named pipe client** → Agent  
- [ ] **FFmpeg** → Agent child process  
- [ ] **Presign / multipart create** → Your Sprinklr backend (via client app)  
- [ ] **HTTP PUT to cloud** → Agent `HttpClient`  

---

## Next

→ [ScreenRecorderCore](./07-screen-recorder-core.md)  
→ [ScreenRecorderAgent](./08-screen-recorder-agent.md)
