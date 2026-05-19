# 15. Logging and observability

Where logs go, what they contain, and how logs reach the Sprinklr client.

---

## Log file locations

From `Paths.cs`:

| File | Typical content |
|------|-----------------|
| `C:\Sprinklr\logs\core_logs.txt` | ScreenRecorderCore |
| `C:\Sprinklr\logs\recording_logs.txt` | ScreenRecorderAgent / FFmpeg |
| `C:\Sprinklr\logs\init_logs.txt` | Startup / installation |
| `C:\Sprinklr\logs\install_logs.txt` | Installer |

---

## Windows Event Log

Both Core and Agent configure:

```csharp
builder.Logging.AddEventLog(... SourceName = "Application");
```

Event ID: **20015** (`ApplicationMeta.ServiceEventId`).  
Source name: **Sprinklr Screen Recording Service**.

View in **Event Viewer** → Windows Logs → Application.

---

## CoreLogger vs ServiceLogger

| Logger | Project | Notes |
|--------|---------|-------|
| `CoreLogger` | Core | Wraps `ILogger<CoreLogger>`; can fan out to SignalR |
| `ServiceLogger` | Agent | Recording-scoped messages with `identifier` |

**Timed** services (`TimedCoreLoggerService`, `TimedLoggerService`) flush or batch periodically.

---

## Pre-initialization logging

`PreInitializationLogger` writes before DI is ready—e.g. license file read failures in `ServiceConfigurationProvider` static constructor.

---

## LOGS SignalR event

Agent/Core can emit IPC / hub messages of type **`LOGS`** with structured payload (`LogsPayload` in Commons). Clients may show live diagnostics in support tools.

---

## FFmpeg stderr

`FFmpegRecorder` logs child stderr asynchronously—first place to look for gdigrab failures.

---

## Console output (agent)

`IPCConnectionClientService` and handlers use `Console.WriteLine` for pipe debugging—visible if agent is run manually from cmd; normally background.

---

## Connection-scoped logging

Many Core log lines include **hashed username** and **connectionId** for correlating one Sprinklr session with pipe and agent PID.

---

## What to collect for support tickets

1. `core_logs.txt` and `recording_logs.txt` (time range of incident)  
2. Service version from `TRIGGER_VALIDATION` or assembly  
3. Windows version, single vs multi monitor, RDP or local console  
4. Whether `spr-recorder.sprinklr.com` resolves to 127.0.0.1 (`ping`, `nslookup`)  
5. Event Viewer errors for source Application / ID 20015  

---

## Next

→ [FAQ and troubleshooting](./21-faq-troubleshooting.md)
