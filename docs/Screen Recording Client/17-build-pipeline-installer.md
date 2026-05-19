# 17. Build pipeline and installer

How this repo is built, signed, and packaged for Windows deployment.

---

## Overview

```text
build-scripts (Node.js)
  ├── build:certificate   → TLS cert + root CA (OpenSSL)
  ├── build:service       → dotnet publish (Core bundle + DisplayTracker)
  ├── build:installer     → NSIS MSI
  └── sign-installer      → Authenticode sign MSI
```

Entry: `build-scripts/src/build-total.ts` runs the full chain.

---

## Prerequisites (from root README)

| Tool | Purpose |
|------|---------|
| Node 20.x | build-scripts |
| OpenSSL 3.x | Certificates |
| NSIS 3.x | Installer |
| Visual Studio 2022 | .NET 8, ASP.NET workload |
| Windows SDK signtool | Optional signing |

---

## build-scripts constants

`build-scripts/src/constants.ts`:

| Constant | Meaning |
|----------|---------|
| `SERVICE_NAME` | Sprinklr Screen Recording Service |
| `CN` | `spr-recorder.sprinklr.com` |
| `SERVICE_INSTALLER_FILE_NAME` | `SprinklrScreenRecordingServiceSetup.msi` |
| `SERVICE_WORKING_DIR` | `service/SprMonitoringService/SprMonitoringService` (publish output) |

Certificate passwords and thumbprints are build-time metadata (see file for sample hashes).

---

## Certificate build (`build-certificate.ts`)

1. Generate root CA + server cert with SAN for `spr-recorder.sprinklr.com`.
2. Export `local_cert.pfx` for Kestrel.
3. Output under `openssl/` and `local_certs/`.

**Dev:** copy `cert.pfx` to  
`SprMonitoringService\bin\Debug\net8.0\StaticAssets\certificates`.

**Install:** root CA may be deployed via `certutil -addstore Root`.

---

## Service build (`build-service.ts`)

Publishes:

| Module | Profile |
|--------|---------|
| DisplayTracker | `FolderProfile` |
| SprMonitoringService | `Asp` profile with version + thumbprint MSBuild properties |

Command pattern: `dotnet publish` per module directory.

MSBuild injects `ServiceConfigurationAttribute` data:

- `SprServiceVersion`
- `SprLocalServerPassword`
- `SprSigningCertificateThumbprint`
- `SprLocalServerCertificateThumbprint`

---

## Installer (`build-installer.ts`, NSIS)

- Bundles published files, FFmpeg, agent, certs, license placeholder.
- **SetupSprSvc** `.vdproj` is legacy Visual Studio Installer project still in solution.
- Output: `exports/release/` or `exports/debug/` MSI artifacts.

---

## Signing (`sign-installer.ts`)

Uses `signtool` + `installer.pfx` from `build-scripts/installation_certificate/` (rename `.sample` files locally).

---

## GitLab CI (root README)

1. Merge request + tag `version-x.y.z`.
2. Pipeline produces **signed installer artifact**.

---

## Local debug without full installer

1. `npm run build:certificate` in `build-scripts`.
2. Place cert in `StaticAssets/certificates`.
3. Optional: `npm run build:electron` and copy Chromium test client as `spr-win32`.
4. Open `SprMonitoringService.sln` → Debug **ScreenRecorderCore**.

---

## Publish outputs (typical)

Single deploy folder containing:

- `ScreenRecorderCore.exe` (or service host name from publish profile)
- `ScreenRecorderAgent.exe`
- `DisplayTracker.exe`
- `bin/ffmpeg.exe`
- `Resources/license`
- Certificates

Exact names depend on publish profile **`Asp`** / **`x86profile`**.

---

## Versioning

Version baked at compile via `SprServiceVersion` → exposed in `TRIGGER_VALIDATION` and configuration.

---

## Next

→ [Solution projects reference](./18-solution-projects-reference.md)
