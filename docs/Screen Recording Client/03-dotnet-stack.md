# 3. .NET and C# stack

All service code in this repo is **C#** on **.NET 8** (`net8.0`). This article explains how that maps to the projects you see.

---

## What is .NET?

**.NET** is Microsoft's runtime and SDK for building applications. You compile C# to IL; the **.NET runtime** executes it.

This repo targets **.NET 8** (LTS). Projects declare it in `.csproj`:

```xml
<TargetFramework>net8.0</TargetFramework>
```

**Runtime identifiers** include `win-x86` and `win-x64` for Windows-specific publishing.

---

## Solution and projects

**Solution file:** `service/SprMonitoringService/SprMonitoringService.sln`

A **solution** groups multiple **projects** (separate assemblies). Full list: [Solution projects reference](./18-solution-projects-reference.md).

| Project | Output type | Role |
|---------|-------------|------|
| ScreenRecorderCore | Exe | Service + Kestrel |
| ScreenRecorderAgent | Exe | User agent |
| DisplayTracker | Exe | Monitor helper |
| ScreenRecorderCommons | Library | Shared code |
| NativeLibs, Utils, Constants | Libraries | Helpers |
| ScreenRecorderTests | Test | Unit tests |

---

## C# language features you will see

| Feature | Example in repo |
|---------|-----------------|
| `async` / `await` | SignalR hub methods, pipe read loops |
| `nullable` reference types | `string?`, `Exception?` |
| `record` / classes | DTOs like `StartRecordingParams` |
| `implicit operator` | `JObject` → `StartRecordingParams` conversion |
| Attributes | `[ValidateToken]`, `[SchemaValidation]` |
| `BackgroundService` | Long-running IPC and heartbeat loops |

---

## Generic Host and dependency injection

Both Core and Agent use **Microsoft.Extensions.Hosting**:

```csharp
Host.CreateApplicationBuilder();
builder.Services.AddSingleton<RecordingManager>();
builder.Services.AddHostedService<AgentConnectionActionHandlers>();
var app = builder.Build();
app.Run();
```

### Dependency injection (DI)

The framework **constructs** classes and passes dependencies via constructors:

```csharp
public RecordingManager(
    DisplayTrackerProcess displayTrackerProcess,
    RecordingStateManager recordingStateManager,
    ...
)
```

Registrations in `Program.cs` define lifetimes:

| Lifetime | Meaning |
|----------|---------|
| `Singleton` | One instance per process (most services) |
| `HostedService` | Background task started with the app |

You do not `new RecordingManager()` manually in business code—the container provides it.

---

## Background services (`IHostedService`)

Long-running work uses **`BackgroundService`**:

| Service | Project | Job |
|---------|---------|-----|
| `AgentIPCIngressService` | Core | Read named pipe from agent → channel |
| `AgentIPCProcessorService` | Core | Channel → SignalR client |
| `TimedCoreLoggerService` | Core | Periodic log flush |
| `IPCConnectionClientService` | Agent | Pipe client + read loop |
| `AgentConnectionActionHandlers` | Agent | Handle commands from Core |
| `LivenessService` | Agent | Send HEARTBEAT to Core every 5s |

`ExecuteAsync` runs until cancellation (shutdown).

---

## Newtonsoft.Json vs System.Text.Json

**SignalR** is configured with **Newtonsoft** protocol:

```csharp
builder.Services.AddSignalR(...).AddNewtonsoftJsonProtocol();
```

IPC messages and hub payloads often use **`JObject`**, **`JArray`** from Newtonsoft. Client apps should use compatible JSON serialization.

---

## Channels (`System.Threading.Channels`)

Core and Agent use **channels** for producer/consumer queues:

- `IInterProcessChannel<QueueIPCMessage>` → `CoreIPCChannel` / `AgentIPCChannel`
- Ingress writes; processor reads with `await foreach`

This decouples **fast pipe reads** from **SignalR sends**.

---

## Configuration

Core loads in-memory config from `ServiceConfigurationProvider`:

| Key | Source |
|-----|--------|
| `VERSION` | MSBuild / assembly attribute at compile time |
| `LICENSE_KEY` | File `Resources/license` |
| `LOCAL_CERTIFICATE_THUMBPRINT` | Build attribute |
| `SIGNING_CERTIFICATE_THUMBPRINT` | Expected Authenticode thumbprint |

Agent receives **license key** as a **command-line argument** when launched by Core.

---

## Supported OS

Projects use:

```csharp
[SupportedOSPlatform("windows")]
```

This stack is **Windows-only** (gdigrab, Win32 process APIs, Windows service).

---

## How to open and debug

1. Open `SprMonitoringService.sln` in **Visual Studio 2022** (not “open folder”).
2. Install .NET 8 SDK and ASP.NET workload.
3. Follow root `README.md` for local cert and StaticAssets.
4. Run **ScreenRecorderCore** Debug profile.

---

## Next

→ [Kestrel, HTTPS, and CORS](./04-kestrel-https-cors.md)
