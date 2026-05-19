# 4. Kestrel, HTTPS, and CORS

**ScreenRecorderCore** embeds a web server. This article explains **Kestrel**, **TLS**, and **CORS** as used in this repo.

---

## What is Kestrel?

**Kestrel** is the cross-platform web server built into ASP.NET Core. Here it:

- Listens on **`https://127.0.0.1:25256`**
- Terminates **HTTPS** with a local certificate
- Hosts the **SignalR** hub at `/hubs/recorder`

Configuration in `ScreenRecorderCore/Program.cs`:

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ConfigureHttpsDefaults(httpsOptions =>
    {
        httpsOptions.ServerCertificate = LocalCertificateLoader.GetLocalServerCertificate(thumbprint);
    });
});

app.Run(ServiceMeta.SERVER_ADDRESS); // https://127.0.0.1:25256
```

Clients often connect via **`https://spr-recorder.sprinklr.com`** (hosts → 127.0.0.1) so the certificate **hostname matches**.

---

## HTTPS and certificates

### Why HTTPS on localhost?

- SignalR and browsers expect **secure contexts** for some features.
- Prevents trivial network sniffing on shared machines (traffic never leaves the PC, but defense in depth).

### Certificate sources

| Environment | Certificate |
|-------------|-------------|
| Production install | Generated at build; installed with product; CN = `spr-recorder.sprinklr.com` |
| Local dev | `build-scripts` → `npm run build:certificate`; copy `cert.pfx` to `StaticAssets/certificates` |

`LocalCertificateLoader` loads by **thumbprint** from Windows certificate store.

### Trust

Clients (browser, .NET `HttpClient`, SignalR) must **trust the issuing CA**. Installer may install **root CA** (`rootCA.crt`). Without trust, connections fail with certificate errors.

---

## SignalR endpoint mapping

```csharp
app.UseHttpsRedirection();
app.UseCors("ClientPermission");
app.MapHub<RecorderActionsHub>("/hubs/recorder");
```

Full hub URL:

```text
https://spr-recorder.sprinklr.com/hubs/recorder?storageService=S3
```

There is **no** separate REST API for recording control in production—the hub is the API.

---

## CORS (Cross-Origin Resource Sharing)

Browsers block web pages on `https://app.sprinklr.com` from calling `https://127.0.0.1` unless the server sends CORS headers.

Core policy **`ClientPermission`**:

```csharp
policy.AllowAnyHeader()
    .AllowAnyMethod()
    .WithOrigins(ServiceMeta.CLIENT_ADDRESS) // https://*.sprinklr.com
    .SetIsOriginAllowedToAllowWildcardSubdomains()
    .AllowCredentials();
```

| Setting | Effect |
|---------|--------|
| `WithOrigins("https://*.sprinklr.com")` | Sprinklr web apps may connect |
| `AllowCredentials` | Cookies / auth headers allowed in browser clients |

**.NET desktop clients** are not browsers; CORS does not apply to them the same way—but they still need TLS trust.

---

## Hub filters (middleware for SignalR)

Registered on SignalR:

```csharp
options.AddFilter<RateLimitingFilter>();
options.AddFilter<TokenValidator>();
options.AddFilter<SchemaValidationFilter>();
```

These run **before** hub methods execute—see [Security](./14-security.md).

---

## Logging to Windows Event Log

```csharp
builder.Logging.AddEventLog(eventLogSettings =>
{
    eventLogSettings.SourceName = "Application";
});
```

Service logs also go to files under `C:\Sprinklr\logs`. Event ID: `ApplicationMeta.ServiceEventId` (20015).

---

## Controllers

`builder.Services.AddControllers()` is registered; the primary surface is still SignalR. Some dev/test routes may exist in other branches—the recorder hub is the integration point.

---

## Network diagram

```text
┌─────────────────────────────────────────┐
│  Kestrel :25256 (ScreenRecorderCore)     │
│  ┌─────────────────────────────────────┐ │
│  │ TLS (local cert)                     │ │
│  │  /hubs/recorder → RecorderActionsHub │ │
│  └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
         ▲
         │ HTTPS + WebSockets / SSE
         │
   Sprinklr client (browser or .NET)
```

---

## Next

→ [SignalR](./05-signalr.md)
