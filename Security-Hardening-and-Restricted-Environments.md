# Security, TLS & Restricted Environments 🔒

`fluffy-sniffle` is specifically engineered to be safe to clone and run inside **restricted corporate workstations, bastion hosts, and regulated enterprise networks**.

---

## 1. Restricted-Environment Push & Write Safeguard (`allowGitPush = false`)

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

## 2. Enterprise TLS & Custom CA Integration

In corporate environments that intercept outbound HTTPS traffic via SSL/TLS inspection proxies (such as Zscaler, Netskope, or internal PKI gateways), requests to `api.github.com` may fail with:
```text
Error: self-signed certificate in certificate chain
```

`fluffy-sniffle` applies TLS settings across **both** the Node `https.Agent` and the global `fetch`/Undici transport used by `@octokit/rest` and GraphQL:

### Option A: Custom CA Certificate Bundle (Recommended for Enterprise)
Point `GITHUB_CA_CERT_PATH` in `.env` to your corporate root/intermediate CA `.pem` bundle:
```env
GITHUB_CA_CERT_PATH=C:/certs/corporate-root-ca.pem
```
This loads the bundle into `https.Agent` and sets `NODE_EXTRA_CA_CERTS` while keeping strict TLS certificate verification active.

### Option B: Diagnostic Insecure TLS Mode (Local Troubleshooting Only)
For temporary local connectivity diagnosis in a sandbox environment:
```env
GITHUB_ALLOW_INSECURE_TLS=true
```
> **Warning:** This sets `rejectUnauthorized: false` (`NODE_TLS_REJECT_UNAUTHORIZED='0'`) and emits a prominent startup warning. Never enable `GITHUB_ALLOW_INSECURE_TLS=true` in production or on untrusted networks.

---

## 3. Data Leak Prevention & Network Isolation

| Protection Layer | Implementation |
| :--- | :--- |
| **Zero External Telemetry** | Communicates exclusively with `api.github.com`. Generated HTML dashboards (`src/htmlReporter.js`) contain zero external scripts, CDNs, or tracking pixels. |
| **Loopback Server Binding (`127.0.0.1`)** | `src/server.js`, `docker-compose.yml`, and `npm run docker:run` bind to `127.0.0.1:3000` by default so other devices on the same LAN/Wi-Fi cannot access `/api/data` or probe repositories via `/api/repos`. |
| **Optional Read-Only API Lock (`DASHBOARD_READONLY=true`)** | Disables `POST /api/repos` and `DELETE /api/repos/:owner/:repo` (`403 Forbidden`) when hosting a read-only dashboard. |
| **Full Token Secret Redaction** | `maskToken()` in `src/github.js` outputs only the non-secret prefix (`ghp_****...****`, `github_pat_****...****`, or `<PLACEHOLDER>`). Zero secret suffix characters are ever logged to stdout or CI/CD logs. |
| **Hardened Process Execution** | `openInBrowser()` in `src/index.js` and `src/server.js` uses `execFile` with argument arrays rather than shell string interpolation (`exec`). |
| **Git & Docker Ignore Rules** | `.gitignore` and `.dockerignore` exclude `.env`, `.env.*`, `*.pem`, `*.crt`, `*.cer`, `*.key`, and `reports/`. |
