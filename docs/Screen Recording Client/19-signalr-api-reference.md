# 19. SignalR API reference

Contract between **Sprinklr clients** and **RecorderActionsHub**.

**Hub path:** `/hubs/recorder`  
**Base URL:** `https://spr-recorder.sprinklr.com` or `https://127.0.0.1:25256`

**Connect query:** `storageService=S3` | `AZURE` | `GCP` (required to launch agent)

**Protocol:** Newtonsoft JSON recommended on clients.

---

## Client → server (invoke)

### `StartRecording`

```csharp
Task StartRecording(
    string identifier,
    JObject metadata,
    JObject videoConfigurationObject,
    string token)
```

| Parameter | Description |
|-----------|-------------|
| `identifier` | Unique recording id (client-generated) |
| `metadata` | See `StartRecordingParams` below |
| `videoConfigurationObject` | `{ width?, height?, fps? }` defaults 1280×720 @ 5fps |
| `token` | JWT (required) |

**Rate limit:** 5 calls / 60 seconds per connection.  
**Schema:** `metadata` validated as `StartRecordingParams`.

---

### `StopRecording`

```csharp
Task StopRecording()
```

No token. Rate limiting disabled.

---

### `PauseRecording`

```csharp
Task PauseRecording(int priority, string pauseMessage)
```

No token. Rate limiting disabled.

---

### `ResumeRecording`

```csharp
Task ResumeRecording(int priority, string token)
```

**Rate limit:** 5 / 60 seconds. Token required.

---

### `Heartbeat`

```csharp
void Heartbeat(string caseId, string interactionId)
```

Forwards to agent as `RecordingHeartbeat`. Must match active recording metadata or agent logs error.

---

### `UploadInitiated`

```csharp
void UploadInitiated(JArray payload, string token)
```

`payload`: array of upload state objects per display (provider-specific; processed by agent).

Token required. Schema validation on payload type `List<UploadStateParams>`.

---

### `UploadUrls`

```csharp
void UploadUrls(
    string displayId,
    int[] partNumbers,
    JObject uploadUrlsPayload,
    string token)
```

Agent extracts `uploadUrls` array after `UploadUrlsProcessor`.

Token required.

---

### `RecordingUploaded`

```csharp
void RecordingUploaded(string identifier)
```

Acknowledgment after backend finalized upload.

---

### `SendMessage` (debug)

```csharp
Task SendMessage(string message)
```

Sends test IPC heartbeat—development only.

---

## Server → client (on)

Register with `connection.On("<name>", handler)`.

| Event | Payload type | When |
|-------|--------------|------|
| `TRIGGER_VALIDATION` | `string` version | Connect; validation handshake |
| `REGISTER_DEVICE` | `string` fingerprint | Device registration (`computerPrint_agentPrint`) |
| `INITIATE_UPLOAD` | `JObject` | Recording started; client must init backend upload |
| `GET_UPLOAD_URLS` | `JObject` | Agent needs presigned URLs |
| `FINISH_UPLOAD` | `JObject` | Recording metadata after stop |
| `EVENT_NOTIFICATION` | `JObject` | Start/stop/pause success or failure |
| `LOGS` | `JObject` | Diagnostic logs |

Constants: `ScreenRecorderCore/Constants/RecorderHubClientActions.cs`.

---

## StartRecordingParams (metadata)

```json
{
  "platformTime": 1716123456789,
  "params": {
    "caseId": "string",
    "interactionId": "string"
  }
}
```

C# type: `ScreenRecorderCommons/Models/StartRecordingParams.cs`.

---

## VideoConfiguration

```json
{
  "width": 1280,
  "height": 720,
  "fps": 5
}
```

---

## EVENT_NOTIFICATION payload

Includes `eventNotificationType` such as:

- `StartSuccess`, `StartFailed`
- `StopSuccess`, `StopFailed`
- `PauseSuccess`, `PauseFailed`
- `ResumeSuccess`, `ResumeFailed`
- `RecorderProcessExited`

See `EventNotificationTypes` in agent.

---

## Connection lifecycle events

Not separate events—behavior in hub overrides:

- **OnConnectedAsync** → validation + agent launch  
- **OnDisconnectedAsync** → agent shutdown  

---

## Errors

| Failure | Client experience |
|---------|-------------------|
| Invalid token | Hub filter exception on invoke |
| Rate limit | Return object with rate limit message |
| Schema validation | Invocation fails validation |
| No agent / pipe | Send to agent may log error; no-op |

---

## Next

→ [External client integration](./20-external-client-integration.md)
