# Configuration & Usage ⚙️

This page documents all environment variables (`.env`), repository settings (`config.json`), API key generation, CLI flags, Web Server modes, Docker deployment commands, and REST API endpoints.

---

## 1. Environment Variables (`.env`)

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | `<TOKEN>` | GitHub Personal Access Token (Fine-Grained with Read-only `Contents` & `Pull requests`, or Classic with `repo` scope). Supports `${ENV_VAR}` expansion. |
| `ALLOW_GIT_PUSH` | `false` | **Restricted-Environment Push Safeguard.** Blocks `git push` and outbound GitHub write/mutation API requests unless explicitly set to `true`. |
| `HOST` | `127.0.0.1` | Network interface bind address for the Express server (`127.0.0.1` restricts access to localhost). |
| `PORT` | `3000` | HTTP port for the Express web server. |
| `DASHBOARD_API_KEY` | `<API_KEY>` | **API Key Authentication.** Required secret key to access `/api/*` endpoints (`/api/data`, `/api/scan`, `/api/repos`, `/api/live-reload`). If unset or left as a placeholder, an ephemeral key is generated at startup so `/api` routes remain protected (`401 Unauthorized`). |
| `DASHBOARD_REQUIRE_AUTH` | `false` | **Optional Root Dashboard Auth.** When `true`, `GET /` also requires a valid API key via `X-API-Key` or `Authorization: Bearer <API_KEY>`. |
| `DASHBOARD_READONLY` | `false` | When `true`, locks `POST /api/repos` and `DELETE /api/repos/:owner/:repo` (`403 Forbidden`) so tracked repositories cannot be modified via the web API. |
| `ENABLE_DISK_CACHE` | `false` | **No-Disk Cache by Default.** Set to `true` only if you want `reports/.cache.json` written to and loaded from disk. |
| `ENABLE_DISK_REPORTS` | `false` | **No-Disk Reports by Default.** Set to `true` only if you want HTML (`reports/index.html`, `reports/repo-health-*.html`) and Markdown (`reports/repo-health-*.md`) reports saved to disk. |
| `ENABLE_DISK_PERSISTENCE` | `false` | Convenience flag that enables both `ENABLE_DISK_CACHE=true` and `ENABLE_DISK_REPORTS=true`. |
| `ENABLE_EMBEDDED_REPORT_DATA` | `false` | When `false` (default), `DASHBOARD_DATA` is never embedded directly into HTML/JS responses and is fetched dynamically from `/api/data`. |
| `GITHUB_CA_CERT_PATH` | *(Unset)* | Path (`<CERT_PATH>`) to a custom `.pem` CA certificate bundle for corporate proxies / SSL inspection gateways (applied to both `https.Agent` and `fetch`/Undici). |
| `GITHUB_ALLOW_INSECURE_TLS` | `false` | Local diagnostic mode only. When `true`, disables TLS certificate verification (`NODE_TLS_REJECT_UNAUTHORIZED='0'`). Never enable in production. |

### Generating a `DASHBOARD_API_KEY`
You can generate a strong 64-character local secret key in your terminal:
```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```
Set `DASHBOARD_API_KEY=<your_generated_key>` in `.env`. When opening `http://127.0.0.1:3000` in your browser, click **🔑 API Key** in the top toolbar and enter the key to load scan data from `/api/data`.

---

## 2. Repository Configuration (`config.json`)

```json
{
  "allowGitPush": false,
  "defaultStaleDays": 30,
  "warnStaleDays": 60,
  "repositories": [
    { "owner": "eldiebeldie", "repo": "fluffy-sniffle" },
    { "owner": "expressjs", "repo": "express" },
    { "owner": "fastify", "repo": "fastify" },
    { "owner": "octokit", "repo": "octokit.js" }
  ]
}
```

- **`allowGitPush`** (`boolean`, default `false`): Prevents `git push` and write operations unless intentionally changed to `true`.
- **`defaultStaleDays`** (`number`, default `30`): Days of inactivity before a branch or open PR is marked **Stale**.
- **`warnStaleDays`** (`number`, default `60`): Days of inactivity before a branch is marked **Very Stale / Critical**.
- **`repositories`** (`array`): List of `{ "owner": "...", "repo": "..." }` targets to audit.

---

## 3. CLI Usage (`src/index.js`)

By default, CLI scans print colorized tables to the terminal without writing files to disk (`ENABLE_DISK_REPORTS=false`).

```bash
# Scan all repositories configured in config.json (in-memory only by default)
npm run cli

# Scan specific ad-hoc repositories without modifying config.json
node src/index.js facebook/react vercel/next.js

# Display all-time contributor metrics in terminal table
npm run cli -- --all-time

# Explicitly enable disk report output to save HTML/Markdown reports in reports/
ENABLE_DISK_REPORTS=true npm run report:html
ENABLE_DISK_REPORTS=true npm run report:markdown
```

---

## 4. Web Dashboard & Live Dev Server (`src/server.js`)

```bash
# Start production server on http://127.0.0.1:3000 and open browser
npm start

# Start server without auto-opening browser
npm run server

# Start Live Auto-Reload Development Server (watches src/ and config.json)
npm run dev
```

---

## 5. Docker & Docker Compose

Both `docker-compose.yml` and `npm run docker:run` bind the host port strictly to `127.0.0.1:3000:3000` so the dashboard is not exposed to external LAN interfaces:

```bash
# Start with Docker Compose
docker compose up -d

# View container logs
docker compose logs -f

# Stop container
docker compose down
```

---

## 6. REST API Endpoints (Protected by `DASHBOARD_API_KEY`)

All `/api/*` routes require authentication via `X-API-Key: <API_KEY>` or `Authorization: Bearer <API_KEY>` (or `?apiKey=<API_KEY>` for SSE streams). Unauthenticated requests are rejected with `401 Unauthorized`.

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Optional (`DASHBOARD_REQUIRE_AUTH`) | Renders the dashboard UI shell (unauthenticated responses do not embed scan datasets; data hydrates via `/api/data`) |
| `GET` | `/api/data` | **Yes (`DASHBOARD_API_KEY`)** | Returns current scan results, contributor metrics, failed repos, and `lastScanTime` |
| `POST` | `/api/scan` | **Yes (`DASHBOARD_API_KEY`)** | Triggers an immediate fresh scan across all configured repositories |
| `GET` | `/api/repos` | **Yes (`DASHBOARD_API_KEY`)** | Returns the configured repository list from `config.json` |
| `POST` | `/api/repos` | **Yes (`DASHBOARD_API_KEY`)** | Validates `{ owner, repo }` on GitHub, adds it to `config.json`, and scans (blocked with `403` if `DASHBOARD_READONLY=true`) |
| `DELETE` | `/api/repos/:owner/:repo` | **Yes (`DASHBOARD_API_KEY`)** | Removes a repository from `config.json` and refreshes results (blocked with `403` if `DASHBOARD_READONLY=true`) |
| `GET` | `/api/live-reload` | **Yes (`DASHBOARD_API_KEY`)** | Server-Sent Events (SSE) stream for instant browser reload on scan completion or code changes |
