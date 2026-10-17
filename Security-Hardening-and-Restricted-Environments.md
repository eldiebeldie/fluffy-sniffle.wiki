# Security, TLS & Restricted Environments 🔒

`fluffy-sniffle` is specifically engineered to be safe to clone and run inside **restricted corporate workstations, bastion hosts, and regulated enterprise networks**.

---

## 1. API Key & Dashboard Authentication (`DASHBOARD_API_KEY` & `DASHBOARD_REQUIRE_AUTH`)

### Mandatory `/api/*` Protection (`requireApiAuth`)
- All `/api` routes (`GET /api/data`, `POST /api/scan`, `GET /api/repos`, `POST /api/repos`, `DELETE /api/repos/:owner/:repo`, and `GET /api/live-reload`) are protected by API key authentication middleware in `src/server.js`.
- Callers must supply a valid key via `X-API-Key: <API_KEY>`, `Authorization: Bearer <API_KEY>`, or `?apiKey=<API_KEY>` (redacted as `<TOKEN>` in HTTP request logs).
- Verification uses constant-time comparison (`crypto.timingSafeEqual`).
- **Fail-Closed Default:** If `DASHBOARD_API_KEY` is omitted or left as a placeholder (`<API_KEY>`) in `.env`, the server generates a cryptographically random ephemeral key at startup so `/api` routes always reject unauthenticated callers with `401 Unauthorized`.

### Optional Root `/` Authentication (`DASHBOARD_REQUIRE_AUTH=true`)
- Setting `DASHBOARD_REQUIRE_AUTH=true` in `.env` requires authentication on `GET /` as well (`401 Unauthorized` if missing).
- When `DASHBOARD_REQUIRE_AUTH=false` (default), `GET /` serves an empty dashboard shell with **zero embedded scan data**. Once you click **🔑 API Key** in the browser toolbar and enter your `DASHBOARD_API_KEY`, the browser fetches `/api/data` and `/` with the `X-API-Key` header and hydrates the dashboard tables and search index dynamically.

---

## 2. Zero Unauthenticated HTML/JS Data Exposure & No-Disk Persistence by Default

### Prevention of Unauthenticated HTML/JS Data Leaks
- `generateHtmlReport()` in `src/htmlReporter.js` no longer embeds the full scanned dataset into `dashboardDataJson` / `DASHBOARD_DATA` by default (`DASHBOARD_DATA` initializes to `{"results":[],"userActivities":[]}`).
- Unauthenticated `GET /` requests in `src/server.js` receive `0` repositories and `0` contributors in the HTML body until authenticated via `DASHBOARD_API_KEY`.

### No-Disk Cache & No-Disk Reports by Default
- To prevent sensitive branch names, PR titles, and contributor handles from persisting on disk, both disk caching (`reports/.cache.json`) and disk report generation (`reports/index.html`, `reports/repo-health-*.html`, `reports/repo-health-*.md`) are **disabled by default** (`ENABLE_DISK_CACHE=false`, `ENABLE_DISK_REPORTS=false`).
- Files are only written to `reports/` when explicitly enabled via `ENABLE_DISK_CACHE=true`, `ENABLE_DISK_REPORTS=true`, or `ENABLE_DISK_PERSISTENCE=true`.

---

## 3. Restricted-Environment Push & Write Safeguard (`allowGitPush = false`)

### Why This Safeguard Exists
When engineers clone auditing tools into restricted or corporate environments, they commonly edit `config.json` to add internal organization repository names or adjust local scripts. Without an explicit outbound push lock, an accidental `git push` or automated script could inadvertently publish internal repository identifiers or local environment modifications to an upstream remote.

### Dual-Layer Enforcement (Default: `false`)
1. **Git `pre-push` Hook (`.githooks/pre-push` & `.githooks/pre-push.js`):**
   - Automatically registered via `git config core.hooksPath .githooks` (and the `prepare` script in `package.json`).
   - Intercepts every `git push` command. If both `ALLOW_GIT_PUSH` (in `.env`) and `allowGitPush` (in `config.json`) are `false`, the push is immediately aborted with a clear instruction banner:
     ```text
     ================================================================================
     🔒 PUSH BLOCKED: Restricted-Environment Push Safeguard Active (allowGitPush = false)
     ================================================================================
     Why: As a preventative security measure for clones operating in restricted or
          corporate environments, outbound pushes are disabled by default to prevent
          accidental upstream publishing of local configurations or changes.

     How to intentionally authorize pushing when needed (choose one):
       • Option 1 (.env):        Set ALLOW_GIT_PUSH=true in your .env file
       • Option 2 (config.json): Set "allowGitPush": true in config.json
       • Option 3 (One-time):    Run with ALLOW_GIT_PUSH=true git push
     ================================================================================
     ```
2. **Runtime Octokit Write Guard (`src/github.js`):**
   - An Octokit `before('request')` hook inspects every outgoing GitHub API request and blocks any non-read HTTP method (`POST`, `PUT`, `PATCH`, `DELETE`) or GraphQL `mutation` while `allowGitPush` is `false`.
3. **Proactive Startup Notice:**
   - Both the CLI (`src/index.js`) and Web Server (`src/server.js`) log the active push-protection status and opt-in instructions on startup.

---

## 4. Enterprise TLS & Custom CA Integration

In corporate environments that intercept outbound HTTPS traffic via SSL/TLS inspection proxies (such as Zscaler, Netskope, or internal PKI gateways), requests to `api.github.com` may fail with:
```text
Error: self-signed certificate in certificate chain
```

`fluffy-sniffle` applies TLS settings across **both** the Node `https.Agent` (`fetchViaHttpsAgent`) and the Undici `Agent` dispatcher (`getUndiciDispatcher`) used by `@octokit/rest` and GraphQL:

### Option A: Custom CA Certificate Bundle (Recommended for Enterprise)
Point `GITHUB_CA_CERT_PATH` in `.env` to your corporate root/intermediate CA `.pem` bundle:
```env
GITHUB_CA_CERT_PATH=<CERT_PATH>
```
This configures `https.Agent`, the Undici `Agent` dispatcher, and `NODE_EXTRA_CA_CERTS` while keeping strict TLS certificate verification active and logging `<CERT_PATH>` without exposing machine-specific filesystem paths.

### Option B: Diagnostic Insecure TLS Mode (Local Troubleshooting Only)
For temporary local connectivity diagnosis in a sandbox environment:
```env
GITHUB_ALLOW_INSECURE_TLS=true
```
> **Warning:** This sets `rejectUnauthorized: false` (`NODE_TLS_REJECT_UNAUTHORIZED='0'`) and emits a prominent startup warning. Never enable `GITHUB_ALLOW_INSECURE_TLS=true` in production or on untrusted networks.

---

## 5. Defense-in-Depth Summary

| Protection Layer | Implementation |
| :--- | :--- |
| **Zero External Telemetry** | Communicates exclusively with `api.github.com`. Generated HTML dashboards (`src/htmlReporter.js`) contain zero external scripts, CDNs, or tracking pixels. |
| **Loopback Server Binding (`127.0.0.1`)** | `src/server.js`, `docker-compose.yml`, and `npm run docker:run` bind to `127.0.0.1:3000` by default so other devices on the same LAN/Wi-Fi cannot reach the server. |
| **Mandatory `/api` Authentication** | `requireApiAuth` protects `/api/data`, `/api/scan`, `/api/repos`, and `/api/live-reload` with `DASHBOARD_API_KEY`. |
| **Zero Unauthenticated Data Embedding** | Unauthenticated HTML/JS responses never embed `results` or `userActivities`; data is loaded via authenticated `/api/data` requests. |
| **No-Disk Persistence by Default** | `ENABLE_DISK_CACHE=false` and `ENABLE_DISK_REPORTS=false` by default prevent writing `.cache.json` or HTML/Markdown reports to disk unless explicitly enabled. |
| **Optional Read-Only API Lock (`DASHBOARD_READONLY=true`)** | Disables `POST /api/repos` and `DELETE /api/repos/:owner/:repo` (`403 Forbidden`) when hosting a read-only dashboard. |
| **Full Token & Path Redaction** | `maskToken()` outputs `<TOKEN>` (e.g., `ghp_<TOKEN>`), `<PLACEHOLDER>`, or `<NONE>`. Certificate paths and query parameters in logs use `<CERT_PATH>` and `<TOKEN>`. |
| **Hardened Process Execution** | `openInBrowser()` in `src/index.js` and `src/server.js` uses `execFile` with argument arrays rather than shell string interpolation (`exec`). |
| **Git & Docker Ignore Rules** | `.gitignore` and `.dockerignore` exclude `.env`, `.env.*`, `*.pem`, `*.crt`, `*.cer`, `*.key`, and `reports/`. |
