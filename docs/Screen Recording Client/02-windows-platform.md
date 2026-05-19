# 2. Windows platform fundamentals

This article explains Windows concepts used throughout the screen recorder. No prior Windows internals knowledge required.

---

## User accounts and sessions

### User account

Every process runs as a **Windows user** (e.g. `CORP\jane.doe`). Permissions (files, registry, network) depend on that identity.

### Session

When someone **logs in** interactively, Windows creates a **session** with a **desktop** (the GUI you see: taskbar, windows).

| Session | Typical use |
|---------|-------------|
| **Session 0** | Services; no interactive desktop for normal users |
| **Session 1+** | Logged-in users (RDP and console logons get their own session IDs) |

**Key rule for screen recording:** capture code must run in the **same session as the user's desktop**. The Windows service in Session 0 **cannot** use normal APIs to record Jane's monitors.

That is why **ScreenRecorderCore** (service) launches **ScreenRecorderAgent** (user process).

---

## Processes

A **process** is one running instance of a program (`ScreenRecorderAgent.exe`, `ffmpeg.exe`).

| Process | Runs as | Session |
|---------|---------|---------|
| ScreenRecorderCore (service) | SYSTEM or service account | 0 |
| ScreenRecorderAgent | Logged-in user | User's session |
| ffmpeg.exe | Same user as agent | User's session |
| DisplayTracker.exe | Same user as agent | User's session |

Core discovers **which user** opened the SignalR connection by inspecting the **TCP connection** (local/remote IP and port) and resolving the owning process → user name. See `UserProcessQueries` in ScreenRecorderCore.

---

## Windows services

A **service** is managed by the Service Control Manager (SCM):

- Can start at **boot** without anyone logging in.
- Runs in the **background** (no window).
- Often runs as **LOCAL SYSTEM** or a dedicated service account.

**ScreenRecorderCore** registers with:

```csharp
builder.Services.AddWindowsService();
```

After MSI install, you see **"Sprinklr Screen Recording Service"** in `services.msc`.

### Why a service for Core?

- Sprinklr app can always connect to `localhost:25256` while the machine is on.
- Core can **elevate** and launch processes **as the logged-in user** (`CreateProcessAsUser`) without the Sprinklr app having admin rights.

---

## Session 0 isolation (historical context)

Older Windows ran services on the same desktop as users (security risk). Modern Windows **isolates** services in Session 0. Interactive users never share a desktop with services.

**Practical effect:** never try to run FFmpeg inside the service process for user screen capture—it will not see the user's displays correctly.

---

## Named pipes (IPC on one machine)

A **named pipe** is a kernel object for **byte streams** between processes on the same machine—like a socket, but local.

In this repo:

- **Server:** ScreenRecorderCore (`NamedPipeServerStream`)
- **Client:** ScreenRecorderAgent (`NamedPipeClientStream`)
- **Name pattern:** `CORE_AGENT_{hashedUserName}_{connectionId}`

Messages are **UTF-8 JSON**, one object per line. See [IPC protocol](./11-ipc-protocol.md).

---

## Hosts file and `spr-recorder.sprinklr.com`

The file `C:\Windows\System32\drivers\etc\hosts` maps hostnames to IPs **before** DNS.

The installer adds (conceptually):

```text
127.0.0.1    spr-recorder.sprinklr.com
```

So HTTPS clients use a **real-looking Sprinklr hostname** while traffic stays on **loopback**. The TLS certificate is issued for that CN (see [Build pipeline](./17-build-pipeline-installer.md)).

**Security:** `HostsFileValidator` refuses to start if other `*.sprinklr.com` entries point to non-local IPs (possible MITM / phishing).

---

## Win32 APIs used heavily

| API area | Used for |
|----------|----------|
| `CreateProcessAsUser` | Launch agent in user's session from service |
| `CreatePipe` / handle inheritance | FFmpeg stdin/stdout; DisplayTracker output |
| `OpenProcessToken` / `DuplicateTokenEx` | User impersonation for launch |
| TCP table / process ID | Map SignalR connection → user |

Details: [Native libraries and Win32](./16-native-libraries-win32.md).

---

## File system layout on an installed machine

| Path | Purpose |
|------|---------|
| Install dir (under Program Files) | `ScreenRecorderCore.exe`, `ScreenRecorderAgent.exe`, `ffmpeg.exe`, certs |
| `C:\Sprinklr\recording-data` | Temporary recording buffers |
| `C:\Sprinklr\logs` | `core_logs.txt`, `recording_logs.txt`, `init_logs.txt` |
| `Resources/license` | RSA public key material for JWT validation |

Constants: `ScreenRecorderCommons/Constants/Paths.cs`.

---

## Next

→ [.NET and C# stack](./03-dotnet-stack.md)
