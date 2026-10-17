# Configuration & Usage ⚙️

This page documents all environment variables (`.env`), repository settings (`config.json`), CLI flags, Web Server modes, Docker deployment commands, and REST API endpoints.

---

## 1. Environment Variables (`.env`)

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | *(Unset)* | GitHub Personal Access Token (Fine-Grained with Read-only `Contents` & `Pull requests`, or Classic with `repo` scope). Supports `${ENV_VAR}` expansion. |
| `ALLOW_GIT_PUSH` | `false` | **Restricted-Environment Push Safeguard.** Blocks `git push` and outbound GitHub write/mutation API requests unless explicitly set to `true`. |
| `HOST` | `127.0.0.1` | Network interface bind address for the Express server (`127.0.0.1` restricts access to localhost). |
| `PORT` | `3000` | HTTP port for the Express web server. |
| `DASHBOARD_READONLY` | `false` | When `true`, locks `POST /api/repos` and `DELETE /api/repos/:owner/:repo` (`403 Forbidden`) so tracked repositories cannot be modified via the web UI. |
| `GITHUB_CA_CERT_PATH` | *(Unset)* | Path to a custom `.pem` CA certificate bundle for corporate proxies / SSL inspection gateways (also populates `NODE_EXTRA_CA_CERTS`). |
| `GITHUB_ALLOW_INSECURE_TLS` | `false` | Local diagnostic mode only. When `true`, disables TLS certificate verification (`NODE_TLS_REJECT_UNAUTHORIZED='0'`). Never enable in production. |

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

```bash
# Scan all repositories configured in config.json
npm run cli

# Scan specific ad-hoc repositories without modifying config.json
node src/index.js facebook/react vercel/next.js

# Display all-time contributor metrics in terminal table
npm run cli -- --all-time

# Generate and save a Markdown report in reports/
npm run report:markdown

# Generate HTML report and open in default browser
node src/index.js --open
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

## 6. REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Renders the interactive HTML dashboard |
| `GET` | `/api/data` | Returns current scan results, contributor metrics, failed repos, and `lastScanTime` |
| `POST` | `/api/scan` | Triggers an immediate fresh scan across all configured repositories |
| `GET` | `/api/repos` | Returns the configured repository list from `config.json` |
| `POST` | `/api/repos` | Validates `{ owner, repo }` on GitHub, adds it to `config.json`, and scans (blocked if `DASHBOARD_READONLY=true`) |
| `DELETE` | `/api/repos/:owner/:repo` | Removes a repository from `config.json` and refreshes results (blocked if `DASHBOARD_READONLY=true`) |
| `GET` | `/api/live-reload` | Server-Sent Events (SSE) stream for instant browser reload on scan completion or code changes |
