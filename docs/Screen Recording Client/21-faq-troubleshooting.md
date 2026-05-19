# 21. FAQ and troubleshooting

---

## General

### What is this repo?

Windows installer + service that records agent desktops and uploads to S3/Azure/GCP with Sprinklr app orchestration via SignalR.

### Does the agent use SignalR?

No. Only **ScreenRecorderCore** uses SignalR. The agent uses **named pipes**.

### Why two executables?

Windows services cannot capture the interactive user desktop. The agent runs in the user session.

---

## Connection

### Certificate / SSL errors

- Install **root CA** from build/installer.
- Confirm URL hostname matches cert CN (`spr-recorder.sprinklr.com`).
- For dev, copy `cert.pfx` per root README.

### Cannot connect to hub

- Service running? (`services.msc` → Sprinklr Screen Recording Service)
- Port **25256** listening? `netstat -an | findstr 25256`
- Hosts file contains `127.0.0.1 spr-recorder.sprinklr.com`

### Agent not starting

- Was `storageService` query param provided on connect?
- Check `core_logs.txt` for launch errors.
- User must be logged in interactively (not only RDP disconnected session edge cases).

### CORS errors (browser only)

- Page origin must match `https://*.sprinklr.com`.
- Use credentials mode consistent with server `AllowCredentials`.

---

## Recording

### StartFailed notification

- Check `recording_logs.txt` for FFmpeg or display errors.
- Storage provider null → connect with valid `storageService`.
- Invalid metadata schema → match `StartRecordingParams`.

### Black or wrong monitor video

- Display ID parse failed → FFmpeg fell back to full desktop.
- Verify multi-monitor layout and DPI settings.

### Recording stops alone

- Client **Heartbeat** not sent during recording (~35s timeout).
- Sprinklr app crashed or tab suspended.

### FFmpeg high CPU

- Lower `fps` or resolution in `videoConfigurationObject`.
- Fewer displays = fewer FFmpeg processes.

---

## Upload

### Stuck waiting for URLs

- Client must handle **`GET_UPLOAD_URLS`** and call **`UploadUrls`**.
- Check JWT still valid on upload methods.

### UploadInitiated fails schema

- Payload must match `UploadStateParams` fields for provider.
- Use `UploadPayloadProcessor` rules as reference in agent tests.

### FINISH_UPLOAD never arrives

- StopRecording not called?
- FFmpeg hung → check stderr in logs; may need force stop path.

---

## Security / enterprise

### Service won't start after hosts change

`HostsFileValidator` detected non-local `*.sprinklr.com` mapping. Remove unauthorized entries.

### Signature verification failed

Release binaries tampered or wrong build. Reinstall signed MSI.

### Invalid token

- Clock skew > 5 seconds between machines.
- Wrong license/public key pairing on machine.

---

## Development

### Visual Studio won't start Core

- Open `.sln`, not folder.
- .NET 8 SDK installed.
- Certificate in `StaticAssets/certificates`.

### How to test SignalR quickly

Run Core debug + `ui/` with `npm run dev` (see `ui/README.md`).

---

## Logs to attach for bugs

1. `C:\Sprinklr\logs\core_logs.txt`
2. `C:\Sprinklr\logs\recording_logs.txt`
3. Event Viewer Application log around time of issue
4. Hub connection ID if available
5. Storage provider and Sprinklr version

---

## Next

→ [Glossary](./22-glossary.md)
