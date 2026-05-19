# 11. IPC protocol (named pipes)

Inter-process communication between **ScreenRecorderCore** and **ScreenRecorderAgent** uses **named pipes** and **newline-delimited JSON**.

---

## Pipe naming

```csharp
CORE_AGENT_{HashUtils.HashString(userName)}_{connectionId}
```

- **Hashed username** avoids special characters in pipe names.
- **ConnectionId** isolates multiple SignalR connections (same user, rare).

Server: Core (`AgentController`).  
Client: Agent (`IPCConnectionClientService`).

---

## Wire format

Each message is one line (UTF-8):

```json
{
  "SenderUserName": "DOMAIN\\user",
  "Message": {
    "Type": "StartRecording",
    "Message": "...",
    "Payload": "...",
    "JPayload": { }
  }
}
```

Wrapper: **`TransitIPCMessage`**.  
Payload: **`IPCMessage`**.

Factory: `IPCMessageFactory.Create(...)`.

---

## Direction: Core → Agent

| Type | Trigger | Handler |
|------|---------|---------|
| `SetRecorderLaunchParams` | Agent sent `GET_LAUNCH_PARAMS` | `SetRecorderLaunchParams` |
| `StartRecording` | Hub `StartRecording` | `StartRecording` |
| `PauseRecording` | Hub `PauseRecording` | `PauseRecording` |
| `ResumeRecording` | Hub `ResumeRecording` | `ResumeRecording` |
| `StopRecording` | Hub `StopRecording` | `StopRecording` |
| `UploadInitiated` | Hub `UploadInitiated` | `UploadInitiated` |
| `UploadUrls` | Hub `UploadUrls` | `UploadUrls` |
| `RecordingUploaded` | Hub `RecordingUploaded` | `RecordingUploaded` |
| `RecordingHeartbeat` | Hub `Heartbeat` | `ActiveRecordingHeartbeat` |
| `OnDisconnectedAsync` | Hub disconnect | Stop + exit agent |
| `HEARTBEAT_ACK` | Response to agent heartbeat | (logged) |

---

## Direction: Agent → Core

| Type | Core action |
|------|-------------|
| `GET_LAUNCH_PARAMS` | Reply `SetRecorderLaunchParams` on pipe |
| `HEARTBEAT` | `MarkHeartbeatReceived`; send `HEARTBEAT_ACK` |
| `EVENT_NOTIFICATION` | SignalR `EVENT_NOTIFICATION` |
| `INITIATE_UPLOAD` | SignalR `INITIATE_UPLOAD` |
| `GET_UPLOAD_URLS` | SignalR `GET_UPLOAD_URLS` |
| `FINISH_UPLOAD` | SignalR `FINISH_UPLOAD` |
| `TRIGGER_VALIDATION` | SignalR `TRIGGER_VALIDATION` |
| `REGISTER_DEVICE` | SignalR `REGISTER_DEVICE` (fingerprint) |
| `LOGS` | SignalR `LOGS` |

---

## Internal queues

Both sides use **`IInterProcessChannel<QueueIPCMessage>`**:

| Implementation | Side |
|----------------|------|
| `CoreIPCChannel` | Core |
| `AgentIPCChannel` | Agent |

Pattern:

1. Pipe reader thread → `WriteAsync(QueueIPCMessage)`.
2. Hosted service `await foreach` → handle.

Decouples I/O from business logic.

---

## Pipe security (Core)

`AgentController` sets **PipeSecurity**:

- **Target user:** ReadWrite
- **LOCAL SYSTEM:** FullControl

Ensures another user on the machine cannot attach to the pipe.

---

## Connection lifecycle

```text
Core: CreatePipeServerStream → WaitForConnectionAsync
Agent: NamedPipeClientStream.ConnectAsync
Both: StreamReader.ReadLineAsync loop
Core disconnect: Send OnDisconnectedAsync → delay → Kill process → Dispose pipe
```

---

## Error handling

- Read exceptions: log, short delay, continue (ingress).
- Send when pipe down: log error, drop message.
- Deserialize failure: log warning, skip line.

---

## Why not SignalR to Agent?

- Agent has no HTTP stack requirement.
- Clear trust boundary: only Core faces the network.
- Service ↔ user-session isolation stays explicit.

---

## Next

→ [Recording lifecycle](./12-recording-lifecycle.md)  
→ [Upload and cloud storage](./13-upload-and-cloud-storage.md)
