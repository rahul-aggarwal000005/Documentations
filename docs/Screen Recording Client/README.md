# Screen Recorder Client — Technical Documentation

Welcome. This folder is a **self-contained technical guide** to the Sprinklr Screen Recording stack. It assumes **no prior knowledge** of Windows services, .NET, FFmpeg, or SignalR.

Read the articles **in order** the first time through. After that, use this index as a reference.

---

## Reading path (recommended)

| # | Article | What you will learn |
|---|---------|-------------------|
| 1 | [Product overview](./01-product-overview.md) | Why this software exists and what it does |
| 2 | [Windows platform](./02-windows-platform.md) | Users, sessions, processes, services, hosts file |
| 3 | [.NET and C# stack](./03-dotnet-stack.md) | Projects, dependency injection, hosted services |
| 4 | [Kestrel, HTTPS, and CORS](./04-kestrel-https-cors.md) | How the local web server works |
| 5 | [SignalR](./05-signalr.md) | Real-time communication with your Sprinklr app |
| 6 | [System architecture](./06-system-architecture.md) | Core vs Agent vs client — full picture |
| 7 | [ScreenRecorderCore](./07-screen-recorder-core.md) | Windows service, hub, registry, IPC bridge |
| 8 | [ScreenRecorderAgent](./08-screen-recorder-agent.md) | User-session worker, recording controller |
| 9 | [FFmpeg](./09-ffmpeg.md) | Screen capture, encoding, chunks |
| 10 | [DisplayTracker](./10-display-tracker.md) | Multi-monitor and active display tracking |
| 11 | [IPC protocol](./11-ipc-protocol.md) | Named pipes and message types |
| 12 | [Recording lifecycle](./12-recording-lifecycle.md) | Start → record → stop → finish |
| 13 | [Upload and cloud storage](./13-upload-and-cloud-storage.md) | S3, Azure, GCP cooperative upload |
| 14 | [Security](./14-security.md) | JWT, certificates, signing, hosts validation |
| 15 | [Logging and observability](./15-logging-and-observability.md) | Log files, events, LOGS hub messages |
| 16 | [Native libraries and Win32](./16-native-libraries-win32.md) | P/Invoke, pipes, CreateProcessAsUser |
| 17 | [Build pipeline and installer](./17-build-pipeline-installer.md) | Node build-scripts, MSI, certificates |
| 18 | [Solution projects reference](./18-solution-projects-reference.md) | Every project in the `.sln` |
| 19 | [SignalR API reference](./19-signalr-api-reference.md) | Hub methods and client events |
| 20 | [External client integration](./20-external-client-integration.md) | How your .NET app connects |
| 21 | [FAQ and troubleshooting](./21-faq-troubleshooting.md) | Common questions and fixes |
| 22 | [Glossary](./22-glossary.md) | Terms in one place |

---

## Quick reference

| Item | Value |
|------|--------|
| SignalR hub URL | `https://spr-recorder.sprinklr.com/hubs/recorder` |
| Local bind address | `https://127.0.0.1:25256` |
| Query param on connect | `storageService=S3` \| `AZURE` \| `GCP` |
| Recording data folder | `C:\Sprinklr\recording-data` |
| Logs folder | `C:\Sprinklr\logs` |
| Solution file | `service/SprMonitoringService/SprMonitoringService.sln` |

---

## Repo layout (non-UI)

```text
screen-recorder-client/
├── docs/                    ← you are here
├── service/SprMonitoringService/
│   ├── ScreenRecorderCore/  ← Windows service + SignalR
│   ├── ScreenRecorderAgent/ ← Per-user recorder
│   ├── ScreenRecorderCommons/
│   ├── DisplayTracker/
│   ├── NativeLibs/, Utils/, Constants/
│   └── SprMonitoringService.sln
├── build-scripts/           ← certs, MSI, signing (Node.js)
└── ui/                      ← local dev test UI (optional)
```

---

## Who should read what?

| Role | Focus on |
|------|----------|
| New engineer on the team | Articles 1–12, then 19–21 |
| Integrating Sprinklr desktop/web app | 5, 6, 13, 19, 20 |
| Infra / installer / IT | 2, 14, 17, 21 |
| Debugging recording quality | 9, 10, 12 |
| Security review | 14, 11 |

---

*These docs describe the codebase in `screen-recorder-client`. The production Sprinklr application that connects via SignalR lives in a separate repository.*
