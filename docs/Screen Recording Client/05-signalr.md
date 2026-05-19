# 5. SignalR

**SignalR** is how the Sprinklr application talks to **ScreenRecorderCore** in real time. This article explains SignalR concepts and how this repo uses them.

---

## What is SignalR?

SignalR is a Microsoft library for **persistent, bidirectional** communication:

- Client and server keep a **connection** open.
- Either side can **invoke methods** on the other.
- Supports **automatic reconnect** on network blips.

Under the hood it may use **WebSockets**, **Server-Sent Events**, or **long polling**—the client library negotiates the best transport.

---

## Server vs client in this product

| Role | Component | Package |
|------|-----------|---------|
| **Server** | ScreenRecorderCore / `RecorderActionsHub` | `Microsoft.AspNetCore.SignalR` |
| **Client** | Sprinklr app (outside repo) or `ui/` test harness | `@microsoft/signalr` (JS) or `Microsoft.AspNetCore.SignalR.Client` (.NET) |

The **ScreenRecorderAgent does not use SignalR**. It only uses **named pipes** to Core.

---

## Hub

A **hub** is a class whose **public methods** are callable from clients.

This repo: `RecorderActionsHub` in `ScreenRecorderCore/Hubs/RecorderActionsHub.cs`.

Example server method:

```csharp
public async Task StartRecording(string identifier, JObject metadata, JObject videoConfigurationObject, string token)
```

Client invokes (JavaScript style):

```javascript
connection.invoke("StartRecording", identifier, metadata, videoConfig, token);
```

---

## Client-side handlers (server → client)

The server pushes with:

```csharp
await Clients.Client(connectionId).SendAsync("GET_UPLOAD_URLS", payload);
```

The client registers:

```javascript
connection.on("GET_UPLOAD_URLS", (payload) => { ... });
```

Event names are defined in `RecorderHubClientActions` and mirrored in `AgentIPCProcessorService`.

---

## Connection lifecycle

### `OnConnectedAsync`

1. Log connection.
2. Send **`TRIGGER_VALIDATION`** to caller (version string).
3. Read query string **`storageService`**.
4. Map TCP connection → **Windows username**.
5. Register connection; store launch params (storage provider).
6. **Launch ScreenRecorderAgent** for that user; connect named pipe.

### `OnDisconnectedAsync`

1. Send disconnect IPC to agent.
2. Stop liveness monitoring; unregister connection.
3. After delay, kill agent process and remove pipe.

---

## Connection identity

Each SignalR connection gets a **`ConnectionId`** (opaque string). Core maps:

- `ConnectionId` → Windows user
- `ConnectionId` → `AgentController` (pipe)
- `ConnectionId` → launch params (`storageService`)

When forwarding agent events, processor uses **first connection id for that username**—important if one user opens multiple clients.

---

## Protocol: Newtonsoft JSON

Server registers:

```csharp
.AddNewtonsoftJsonProtocol();
```

**.NET clients** should call:

```csharp
.WithUrl(...)
.AddNewtonsoftJsonProtocol()
```

Payloads use `JObject` for flexible metadata. Mismatched serializers cause subtle deserialization bugs.

---

## Rate limiting

`RateLimitingFilter` applies **sliding window** limits per connection and method:

- Default: 20 calls / 5 seconds
- `StartRecording`, `ResumeRecording`: **5 / 60 seconds** (`[CustomRateLimiting]`)
- `StopRecording`, `PauseRecording`: **unlimited** (`[DisableRateLimiting]`)

Exceeded limits return `{ message: "Rate limit exceeded..." }` without throwing.

---

## Token validation filter

Methods with `[ValidateToken]` require a final `string token` argument. `TokenValidator` hub filter validates JWT via `TokenService` before the method body runs.

---

## Schema validation filter

`[SchemaValidation(typeof(StartRecordingParams), "metadata")]` validates JSON shape on hub arguments before execution. Tests live in `ScreenRecorderTests/SchemaValidatorTests.cs`.

---

## Relationship to IPC

```text
Client ──invoke──► Hub method ──► AgentConnectionRegistry.SendMessageToConnectionId
                                      │
                                      ▼
                                 Named pipe ──► Agent

Agent ──PublishAsync──► Core channel ──► AgentIPCProcessorService
                                              │
                                              ▼
                                         Clients.Client(id).SendAsync(...)
```

SignalR is only the **outer** boundary; agent logic is always **IPC**.

---

## Test UI (`ui/` folder)

`ui/components/recorder/hooks/useConnection.ts` builds:

```typescript
.withUrl(`https://spr-recorder.sprinklr.com/hubs/recorder?storageService=${STORAGE_SERVICE}`)
```

Useful for local integration testing—not the production Sprinklr shell.

---

## Next

→ [System architecture](./06-system-architecture.md)  
→ [SignalR API reference](./19-signalr-api-reference.md) (method tables)
