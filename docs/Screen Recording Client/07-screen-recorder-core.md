# 7. ScreenRecorderCore (Windows service)

**ScreenRecorderCore** is the entry-point executable installed as the **Sprinklr Screen Recording Service**. It exposes SignalR and manages agent processes.

---

## Startup sequence (`Program.cs`)

1. **`TrustedDllLoader.LoadDlls()`** — load native dependencies from install dir.
2. **`RSAUtils.Initialize(licenseKey)`** — crypto for JWT and payloads.
3. **`BuildWebApp()`** — configure DI, Kestrel, SignalR, CORS, hosted services.
4. **`StartupValidator.Validate`** — signature check (non-dev), hosts file check.
5. **`app.Run(SERVER_ADDRESS)`** — block on `https://127.0.0.1:25256`.

---

## Dependency injection registrations

| Service | Type | Purpose |
|---------|------|---------|
| `CoreLogger` | Singleton | Logging + optional hub log fanout |
| `TokenService` | Singleton | JWT validation |
| `IInterProcessChannel<QueueIPCMessage>` | `CoreIPCChannel` | Agent → Core message queue |
| `AgentConnectionRegistry` | Singleton | Connection/user/agent map |
| `AgentIPCIngressService` | Hosted | Pipe read tasks |
| `AgentIPCProcessorService` | Hosted | Forward to SignalR |
| `TimedCoreLoggerService` | Hosted | Periodic log maintenance |
| `HttpClient` | Singleton | Outbound HTTP if needed |

---

## RecorderActionsHub

Public contract for Sprinklr clients. See [SignalR API reference](./19-signalr-api-reference.md).

**On connect:**

- Requires `storageService` query parameter to launch agent.
- Skips relaunch if `HasActiveConnection` thinks user already has a session.

**On disconnect:**

- `CloseAgentForConnection` → IPC `OnDisconnectedAsync` → delayed kill.

---

## AgentConnectionRegistry

Central registry in `IPC/Registry/AgentConnectionRegistry.cs`.

### Data structures

| Dictionary | Key → Value |
|------------|-------------|
| `_userNameToConnectionIds` | Windows user → list of SignalR connection IDs |
| `_connectionIdToLaunchConfigs` | Connection → `ILaunchParams` (storage provider) |
| `_connectionIdToController` | Connection → `AgentController` (pipe) |

### Launch agent (`LaunchAgentForConnection`)

1. Resolve username for `connectionId`.
2. Compute pipe name: `PipeUtils.GetName(userName, connectionId)`.
3. `UserProcessLauncher.LaunchProcessForUser` → `ScreenRecorderAgent.exe` with args:  
   `{userName} {pipeName} {licenseKey}`
4. `CreatePipeForConnection` → new `AgentController`.
5. `ConnectAsync` → wait for agent to connect as pipe client.
6. Start **`AgentLivenessMonitor`** (expects agent `HEARTBEAT` every 5s + 2s grace).
7. Fire `AgentAdded` event → ingress starts read loop.

### Send to agent

`SendMessageToConnectionId` serializes `IPCMessage` as JSON line on the pipe.

### Close agent

1. IPC `OnDisconnectedAsync` to agent.
2. Stop liveness monitor; `AgentRemoved` event.
3. After **5 seconds**: dispose pipe, `KillAgent`.

---

## AgentController (pipe server)

- Creates `NamedPipeServerStream` with ACL for **target user** + **SYSTEM**.
- `SendAsync` — write `TransitIPCMessage` JSON + newline.
- `ReadLineAsync` — read agent responses for ingress loop.

---

## AgentIPCIngressService

Subscribes to `AgentAdded` / `AgentRemoved`:

- **Added:** background loop `ReadLineAsync` until cancel or disconnect.
- Each line → `QueueIPCMessage` on `CoreIPCChannel`.

---

## AgentIPCProcessorService

`await foreach` on channel reader; `switch (message.Type)`:

| IPC type | SignalR event |
|----------|---------------|
| `EVENT_NOTIFICATION` | `EVENT_NOTIFICATION` |
| `GET_UPLOAD_URLS` | `GET_UPLOAD_URLS` |
| `INITIATE_UPLOAD` | `INITIATE_UPLOAD` |
| `FINISH_UPLOAD` | `FINISH_UPLOAD` |
| `TRIGGER_VALIDATION` | `TRIGGER_VALIDATION` |
| `REGISTER_DEVICE` | `REGISTER_DEVICE` |
| `LOGS` | `LOGS` |
| `GET_LAUNCH_PARAMS` | Reply on pipe (not SignalR) |
| `HEARTBEAT` | Mark liveness; `HEARTBEAT_ACK` on pipe |

Uses `GetConnectionIds(senderUserName)?[0]` for target connection.

---

## User resolution

`GetInvokingUserFromConnectionInfo`:

1. Read local/remote IP and ports from `ConnectionInfo`.
2. `UserProcessQueries.GetProcessId` — map TCP 4-tuple to PID.
3. `GetProcessInfo` — executable path and username.

This ties **who connected to SignalR** to **who gets the agent process**.

---

## CoreLogger

Wraps `ILogger` and can push log lines to connected clients via `IHubContext` (`LOGS` events). Uses hashed usernames in messages for privacy in some paths.

---

## Security at startup

`StartupValidator`:

- **`ExecutableSignatureVerifier`** — all EXEs/DLLs in install dir signed with expected thumbprint (skipped in dev).
- **`HostsFileValidator`** — block suspicious `*.sprinklr.com` hosts entries.

---

## Configuration compile-time attributes

`ServiceConfigurationAttribute` injected at build:

- Version, cert thumbprints, local PFX password placeholder.

License read from `Resources/license` at runtime (exit if missing).

---

## Key files

| File | Topic |
|------|--------|
| `Program.cs` | Bootstrap |
| `Hubs/RecorderActionsHub.cs` | SignalR API |
| `IPC/Registry/AgentConnectionRegistry.cs` | Agent lifecycle |
| `IPC/AgentController.cs` | Pipe server |
| `IPC/AgentIPCIngressService.cs` | Read loop |
| `IPC/AgentIPCProcessorService.cs` | SignalR bridge |
| `Infra/Tokens/TokenService.cs` | JWT |
| `Server/Filters/*` | Hub filters |
| `UserUtils/UserProcessLauncher.cs` | Agent launch |
| `ProcessUtils/ProcessLauncher.cs` | CreateProcessAsUser |

---

## Next

→ [ScreenRecorderAgent](./08-screen-recorder-agent.md)  
→ [IPC protocol](./11-ipc-protocol.md)
