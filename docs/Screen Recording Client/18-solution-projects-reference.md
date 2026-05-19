# 18. Solution projects reference

Every project in `service/SprMonitoringService/SprMonitoringService.sln`.

---

## ScreenRecorderCore

| | |
|--|--|
| **Type** | Executable (Windows service host) |
| **Entry** | `Program.cs` |
| **Target** | `net8.0`, Windows |
| **Key packages** | ASP.NET Core hosting, SignalR, JWT, Windows Services, Newtonsoft SignalR protocol |

**References:** ScreenRecorderCommons, Utils, NativeLibs, Constants.

**Delivers:** SignalR hub, Kestrel, agent registry, IPC server, security filters.

---

## ScreenRecorderAgent

| | |
|--|--|
| **Type** | Executable |
| **Entry** | `Program.cs` |
| **Key packages** | Hosting, HttpClient |

**References:** ScreenRecorderCommons, NativeLibs (transitive usage).

**Delivers:** Recording, FFmpeg control, upload managers, DisplayTracker host, IPC client.

**Subfolders:**

| Folder | Content |
|--------|---------|
| `Recorder/` | State machine, FFmpeg wrapper |
| `Upload/` | S3, Azure, GCP |
| `SprServices/` | IPC handlers, heartbeat, liveness |
| `ProcessUtilities/` | Process launch |
| `RuntimeUtils/` | FFmpegRecorder |
| `Filters/` | Upload payload processors |
| `Logger/` | Service logging |

---

## ScreenRecorderCommons

| | |
|--|--|
| **Type** | Class library |
| **Consumers** | Core, Agent, Tests |

**Contains:** IPC models, `StartRecordingParams`, `Paths`, `StorageProvider`, `RSAUtils`, `SlidingWindowRateLimiter`, logging helpers.

---

## DisplayTracker

| | |
|--|--|
| **Type** | Executable |
| **Entry** | `Program.cs` |

**References:** Utils, NativeLibs, Constants.

**Delivers:** Monitor list + active window events over inherited pipe.

---

## NativeLibs

P/Invoke declarations and structs for pipes and file types.

---

## Utils

`MultiDisplayUtils` and shared display helpers.

---

## Constants

Shared string constants (`DisplayTrackingMessage`, etc.).

---

## CertificateStore

Certificate-related utilities (supporting install/trust scenarios).

---

## ScreenRecorderTests

NUnit (or xUnit) tests:

- `SchemaValidatorTests`
- `SlidingWindowRateLimiterTests`

---

## SetupSprSvc

Visual Studio Installer (**`.vdproj`**) — legacy MSI project. Modern pipeline prefers **NSIS** in `build-scripts`.

---

## Dependency graph (simplified)

```text
ScreenRecorderCore ──► ScreenRecorderCommons
        │                      ▲
        ├──► Utils              │
        ├──► NativeLibs         │
        └──► Constants          │
                                │
ScreenRecorderAgent ────────────┘
        │
        └──► NativeLibs (via FFmpegUtils / launches)

DisplayTracker ──► Utils, NativeLibs, Constants
```

---

## Publish profiles

| Project | Profile file |
|---------|--------------|
| ScreenRecorderCore | `Properties/PublishProfiles/x86profile.pubxml` |
| ScreenRecorderAgent | `Properties/PublishProfiles/Asp.pubxml` |
| DisplayTracker | `FolderProfile` (via build-service) |

---

## Next

→ [SignalR API reference](./19-signalr-api-reference.md)
