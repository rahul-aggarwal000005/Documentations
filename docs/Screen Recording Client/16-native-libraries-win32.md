# 16. Native libraries and Win32

This repo calls **Win32 APIs** from C# via **P/Invoke** (`DllImport`). No C++ code in the hot path—wrappers live in **NativeLibs** and inline classes.

---

## NativeLibs project

| File | Purpose |
|------|---------|
| `Methods.cs` | `CreatePipe`, `GetFileType`, etc. |
| `Structs.cs` | `SECURITY_ATTRIBUTES`, etc. |
| `Constants.cs` | e.g. `FILE_TYPE_PIPE` |

Used by **DisplayTracker** and **FFmpegUtils**.

---

## ProcessLauncher (Core)

`ScreenRecorderCore/ProcessUtils/ProcessLauncher.cs`:

| API | Use |
|-----|-----|
| `OpenProcessToken` | Get token from user session process |
| `DuplicateTokenEx` | Primary token for `CreateProcessAsUser` |
| `CreateEnvironmentBlock` | User environment for child |
| `CreateProcessAsUser` | Launch **ScreenRecorderAgent** as target user |
| `DestroyEnvironmentBlock`, `CloseHandle` | Cleanup |

Desktop: `WinSta0\Default` so the agent interacts with the visible workstation.

---

## UserQueries (Core)

Resolves **user token by name** for `ProcessLauncher.Launch`.

---

## UserProcessQueries (Core)

Maps **TCP connection** to **process ID** using network tables (see `NetTCPConnection`, `ProcessQueries`).

Critical for attributing SignalR connections to Windows users.

---

## FFmpegUtils (Agent)

| API | Use |
|-----|-----|
| `CreatePipe` | stdin/stdout/stderr for FFmpeg |
| `SetHandleInformation` | Control handle inheritance |
| `CloseHandle` | Cleanup |

Comment in code references Microsoft pipe inheritance docs—child FFmpeg inherits only the ends it needs.

---

## DisplayTracker launch

Uses `NativeMethods.CreatePipe` and passes **inheritable write handle** to child as command-line argument.

---

## LaunchProcessForCurrentUser (Agent)

Launches **FFmpeg** and **DisplayTracker** in the **current user session** (agent already runs as user)—simpler than `CreateProcessAsUser`.

Supports `ProcessLaunchOptions`: stdin/stdout/stderr handles, inherit flags.

---

## TrustedDllLoader (Core)

`Program.cs` calls `TrustedDllLoader.LoadDlls()` at startup—loads bundled native DLLs from install directory before other work.

---

## MultiDisplayUtils (Utils project)

Monitor enumeration for display IDs—Win32 display APIs wrapped for C#.

---

## Why P/Invoke instead of pure .NET?

- Launching processes in **another user’s session** requires Win32 tokens.
- **Handle inheritance** for FFmpeg pipes is precise at Win32 level.
- **Active window / monitor** APIs are Win32-based.

---

## Platform support

`[SupportedOSPlatform("windows")]` on entry points. Project will not run meaningfully on Linux/macOS.

---

## Next

→ [Build pipeline](./17-build-pipeline-installer.md)
