# 20. External client integration (.NET)

Guide for the **Sprinklr application outside this repo** that connects via SignalR.

---

## Responsibilities split

| Your app + backend | This installer |
|--------------------|----------------|
| UI, case/interaction logic | Screen capture |
| Create multipart upload, presign URLs | PUT bytes to URLs |
| Issue JWT | Validate JWT |
| Store recording metadata after finish | Emit `FINISH_UPLOAD` payload |
| Connect SignalR | Host hub, run agent |

---

## Connection checklist

1. Install **Sprinklr Screen Recording Service** on agent PC.
2. Trust **root CA** from installer (or enterprise policy).
3. Confirm hosts: `spr-recorder.sprinklr.com` → `127.0.0.1`.
4. Use HTTPS hub URL with storage query:

```text
https://spr-recorder.sprinklr.com/hubs/recorder?storageService=S3
```

5. Add **Newtonsoft** protocol to match server.
6. Register all **server → client** handlers before or immediately after `StartAsync`.
7. Obtain **JWT** from your backend for protected methods.

---

## .NET client example (structure)

```csharp
using Microsoft.AspNetCore.SignalR.Client;
using Newtonsoft.Json.Linq;

var connection = new HubConnectionBuilder()
    .WithUrl("https://spr-recorder.sprinklr.com/hubs/recorder?storageService=S3", options =>
    {
        // Configure HttpMessageHandlerFactory to trust local CA certificate
    })
    .AddNewtonsoftJsonProtocol()
    .WithAutomaticReconnect(new[] { TimeSpan.Zero, TimeSpan.FromSeconds(3), TimeSpan.FromSeconds(10) })
    .Build();

connection.On<string>("TRIGGER_VALIDATION", version => { /* check version */ });
connection.On<JObject>("INITIATE_UPLOAD", async payload => { /* call API; then UploadInitiated */ });
connection.On<JObject>("GET_UPLOAD_URLS", async payload => { /* presign; then UploadUrls */ });
connection.On<JObject>("FINISH_UPLOAD", async payload => { /* persist metadata */ });
connection.On<JObject>("EVENT_NOTIFICATION", payload => { /* UI toast */ });

await connection.StartAsync();
```

---

## Starting a recording

```csharp
var metadata = new JObject
{
    ["platformTime"] = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds(),
    ["params"] = new JObject
    {
        ["caseId"] = caseId,
        ["interactionId"] = interactionId
    }
};

var videoConfig = new JObject
{
    ["width"] = 1280,
    ["height"] = 720,
    ["fps"] = 5
};

string token = await yourAuthService.GetRecorderJwtAsync();

await connection.InvokeAsync("StartRecording",
    identifier,
    metadata,
    videoConfig,
    token);
```

---

## Heartbeat during recording

While recording is active, on a timer (~every 25–30 seconds):

```csharp
await connection.InvokeAsync("Heartbeat", caseId, interactionId);
```

If heartbeats stop, the agent **stops recording** automatically.

---

## Upload handshake (S3)

1. On **`INITIATE_UPLOAD`**: backend `CreateMultipartUpload` per display → build `JArray` payload →  
   `InvokeAsync("UploadInitiated", payload, token)`.

2. On **`GET_UPLOAD_URLS`**: backend presign parts →  
   `InvokeAsync("UploadUrls", displayId, partNumbers, urlsPayload, token)`.

3. Repeat until recording ends.

4. On **`FINISH_UPLOAD`**: backend `CompleteMultipartUpload` + save case recording entity.

5. `InvokeAsync("RecordingUploaded", identifier)`.

Payload shapes: mirror `ui/components/recorder/` test components or your existing Sprinklr API contracts.

---

## Stopping

```csharp
await connection.InvokeAsync("StopRecording");
```

Wait for `FINISH_UPLOAD` and `EVENT_NOTIFICATION` with `StopSuccess`.

---

## Disconnect

Closing the hub connection **kills the agent process**. Reconnect will spawn a new agent.

---

## JavaScript / TypeScript client

Same contract; package `@microsoft/signalr` (v7 in `ui/`). Use:

```typescript
connection.invoke('StartRecording', identifier, metadata, videoConfig, token);
connection.on('GET_UPLOAD_URLS', handler);
```

CORS applies for browser clients on Sprinklr domains.

---

## Testing without production app

Use repo **`ui/`** Next.js harness (`useConnection`, `useRecordingActions`) against local Core debug build.

---

## Common integration mistakes

| Mistake | Fix |
|---------|-----|
| Wrong JSON serializer | Use Newtonsoft protocol |
| Missing `storageService` query | Agent never launches |
| No handler for `GET_UPLOAD_URLS` | Upload stalls |
| JWT expired | Refresh token before upload calls |
| Untrusted cert | Install root CA |
| Heartbeat not sent | Recording auto-stops |

---

## Next

→ [FAQ and troubleshooting](./21-faq-troubleshooting.md)
