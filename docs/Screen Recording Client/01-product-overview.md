# 1. Product overview

## What problem does this solve?

Sprinklr agents work customer cases on Windows PCs. The business sometimes needs:

1. **A video record** of what appeared on screen (one file per monitor).
2. **Metadata** about which monitor was active and when (moments / timestamps).
3. **Secure upload** to customer-chosen cloud storage (AWS S3, Azure Blob, or Google Cloud).

A normal web page **cannot** reliably do all of this across multiple monitors and enterprise security policies. This repository ships a **local Windows stack** that:

- Runs as an installed **Windows service** (always available on the machine).
- Spawns a **per-user agent** when the Sprinklr application connects.
- Uses **FFmpeg** to capture and encode each display.
- Coordinates **multipart uploads** with your Sprinklr backend through **SignalR**.

## What is *not* in this repo?

| Component | Where it typically lives |
|-----------|---------------------------|
| Sprinklr Care / agent desktop UI | Separate application repo |
| Backend APIs that create S3 multipart uploads, presign URLs | Sprinklr cloud services |
| JWT private key used to sign tokens | Sprinklr backend (public key shipped in license file) |

This repo is the **agent machine installer + local service**, not the full Sprinklr product.

## The three runtime programs you care about

| Program | Role |
|---------|------|
| **ScreenRecorderCore** | Windows service; HTTPS + SignalR; launches agents; bridges to IPC |
| **ScreenRecorderAgent** | Runs as the logged-in user; FFmpeg; uploads; display tracking |
| **DisplayTracker** | Small helper exe; reports which monitor is active |

Supporting binaries: **`ffmpeg.exe`**, native DLLs, certificates, license file.

## How the Sprinklr app fits in

Your Sprinklr application (often .NET with `Microsoft.AspNetCore.SignalR.Client`) is a **SignalR client**. It connects to:

```text
https://spr-recorder.sprinklr.com/hubs/recorder?storageService=S3
```

That hostname resolves to **this PC** via the hosts file (see [Windows platform](./02-windows-platform.md)). The app:

- Calls hub methods: `StartRecording`, `StopRecording`, `UploadInitiated`, …
- Listens for events: `GET_UPLOAD_URLS`, `FINISH_UPLOAD`, `EVENT_NOTIFICATION`, …
- Talks to **your cloud APIs** to obtain upload credentials (the local stack never holds long-lived cloud secrets for production flows).

## End-to-end flow (one sentence per step)

1. IT installs the MSI → Windows service starts.
2. Agent opens Sprinklr → SignalR connects with `storageService`.
3. Core launches **ScreenRecorderAgent** in that user's session.
4. App calls **StartRecording** → FFmpeg records each monitor.
5. App and backend complete **multipart upload** handshakes via hub + IPC.
6. App calls **StopRecording** → agent flushes and sends **FINISH_UPLOAD**.
7. App disconnects → agent process exits.

Detailed sequences: [Recording lifecycle](./12-recording-lifecycle.md), [System architecture](./06-system-architecture.md).

## Repository folders

| Path | Purpose |
|------|---------|
| `service/SprMonitoringService/` | All C# projects and solution |
| `build-scripts/` | Certificate generation, `dotnet publish`, NSIS MSI, code signing |
| `docs/` | This documentation |
| `ui/` | Next.js **test harness** for local SignalR experiments (not production UI) |

## Next

→ [Windows platform](./02-windows-platform.md): users, sessions, and why two processes exist.
