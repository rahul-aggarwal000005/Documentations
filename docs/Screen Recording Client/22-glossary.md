# 22. Glossary

| Term | Definition |
|------|------------|
| **Agent** | `ScreenRecorderAgent.exe` — user-session recorder process |
| **ASP.NET Core** | Microsoft web framework used for Kestrel + SignalR in Core |
| **Authenticode** | Windows code signing for EXE/DLL integrity |
| **Chunk** | Fixed-size block (~512 KB) of encoded video read from FFmpeg |
| **Core** | `ScreenRecorderCore` — Windows service and SignalR server |
| **CORS** | Cross-Origin Resource Sharing — browser security for web clients |
| **ConnectionId** | SignalR identifier for one client connection |
| **CreateProcessAsUser** | Win32 API to start a process in another user's session |
| **Display ID** | String encoding monitor bounds (`width\|height\|x\|y`) |
| **DisplayTracker** | Helper exe reporting active monitor |
| **FFmpeg** | External program for capture and VP8/WebM encoding |
| **FINISH_UPLOAD** | SignalR event with final recording metadata |
| **gdigrab** | FFmpeg input device for Windows GDI screen capture |
| **GET_UPLOAD_URLS** | SignalR event requesting presigned upload URLs |
| **Hosted service** | .NET background service (`BackgroundService`) |
| **Hosts file** | Local DNS override file (`etc\hosts`) |
| **Hub** | SignalR class exposing callable methods (`RecorderActionsHub`) |
| **INITIATE_UPLOAD** | SignalR event asking client to init backend upload |
| **IPC** | Inter-process communication (here: named pipes) |
| **JWT** | JSON Web Token for authorizing hub methods |
| **Kestrel** | ASP.NET Core web server |
| **License file** | `Resources/license` — RSA public key for JWT/crypto |
| **Moment** | Timestamped marker (pause, active monitor change, etc.) |
| **Multipart upload** | Cloud API to upload large objects in parts (S3) |
| **Named pipe** | Windows kernel object for local byte-stream IPC |
| **Newtonsoft.Json** | JSON library; used for SignalR protocol and IPC |
| **Presigned URL** | Time-limited URL allowing upload without permanent credentials |
| **ScreenRecorderCommons** | Shared C# library between Core and Agent |
| **Session 0** | Non-interactive session where Windows services run |
| **SignalR** | Real-time client-server messaging library |
| **Storage provider** | `S3`, `AZURE`, or `GCP` upload backend |
| **Token** | JWT string passed to protected hub methods |
| **TransitIPCMessage** | JSON wrapper for IPC with sender username |
| **TRIGGER_VALIDATION** | First SignalR event on connect (version check) |
| **WebM** | Video container format output by FFmpeg in this product |

---

[Back to documentation index](./README.md)
