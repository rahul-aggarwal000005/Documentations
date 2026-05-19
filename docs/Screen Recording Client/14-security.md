# 14. Security

How this product reduces tampering, abuse, and credential exposure.

---

## Threat model (practical)

| Threat | Mitigation |
|--------|------------|
| Random local app starts recording | JWT on sensitive hub methods |
| Flooding hub APIs | Rate limiting per connection |
| Tampered binaries | Authenticode verification at startup (release) |
| DNS / hosts hijack of Sprinklr domains | Hosts file validator |
| Stolen cloud credentials on disk | Presigned URLs only; short-lived |
| Wrong user receives agent | TCP → PID → username mapping |
| Pipe snooping by other users | Pipe ACL per user |

---

## TLS (HTTPS)

- Kestrel serves TLS with install-specific certificate.
- CN: `spr-recorder.sprinklr.com`.
- Clients must trust installer CA.

---

## JWT validation (`TokenService`)

- Public key from **`Resources/license`** file (PEM body via `RSAUtils`).
- Validates signature and lifetime (`ClockSkew` 5 seconds).
- No issuer/audience checks (configured off).

Methods with `[ValidateToken]` require `token` parameter last.

**Your backend** must sign JWTs with the paired private key.

---

## Rate limiting

`RateLimitingFilter` + `SlidingWindowRateLimiter` (Commons):

- Per **connectionId** and **method name**.
- Custom limits on expensive calls (`StartRecording`: 5/minute).

`[DisableRateLimiting]` on stop/pause for operational safety.

---

## Schema validation

`SchemaValidationFilter` ensures hub JSON matches expected types (e.g. `StartRecordingParams`) before hub method runs—reduces malformed input crashes.

---

## Executable signature verification

`ExecutableSignatureVerifier` (release builds):

- Scans install directory EXEs/DLLs.
- Compares Authenticode thumbprint to `SIGNING_CERTIFICATE_THUMBPRINT` from build config.

`StartupValidator` fails start if verification fails (logged; code may still run in dev).

---

## Hosts file validation

`HostsFileValidator` blocks service start if **any** `*.sprinklr.com` mapping exists **except** allowed `127.0.0.1 spr-recorder.sprinklr.com`.

Prevents redirecting Sprinklr traffic to attacker IPs while leaving recorder hostname local.

---

## License key file

`ApplicationMeta.LICENSE_KEY_PATH` → `{BaseDirectory}/Resources/license`.

- Missing file → process exit at config load.
- Used for RSA public key material (JWT + possibly encrypted upload URL fields via `RSAUtils` in processors).

---

## RSA utilities (`RSAUtils`)

Shared crypto helpers in **ScreenRecorderCommons**:

- Initialize from license at startup (Core and Agent).
- Used by `TokenService` and upload URL processors (decrypt/normalize client payloads where applicable).

---

## Pipe access control

`AgentController` grants pipe access only to:

- The **target Windows user**
- **LOCAL SYSTEM** (service)

---

## CORS

Restricts browser origins to `https://*.sprinklr.com`. Does not replace JWT for authorization.

---

## Logging and PII

- Usernames may be **hashed** in logs (`HashUtils.HashString`).
- Recording logs under `C:\Sprinklr\logs` — protect disk access on shared machines.

---

## Dev vs production

`EnvironmentUtils.IsDevEnv()` skips signature verification—**never** ship dev builds to agents.

---

## Next

→ [Logging](./15-logging-and-observability.md)  
→ [Build pipeline](./17-build-pipeline-installer.md) (certificates)
