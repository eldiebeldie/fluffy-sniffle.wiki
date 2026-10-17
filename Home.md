# Welcome to the `fluffy-sniffle` Wiki 🔍⚡

**`fluffy-sniffle`** is an enterprise-grade, real-time **GitHub Repository Health & Contributor Analytics Engine**. It tracks stale branches, audits open and draft pull requests, benchmarks cross-repository contributor activity, and surfaces actionable engineering intelligence via an authenticated web dashboard, terminal CLI, and optional HTML/Markdown reports.

---

## 📚 Wiki Navigation

| Wiki Page | Description |
| :--- | :--- |
| **[🏠 Home](Home)** | Project overview, core capabilities, and quickstart summary |
| **[🏛️ Architecture & Data Flow](Architecture-and-Data-Flow)** | System architecture, Mermaid diagrams, GraphQL/REST dual-engine pipeline, and authenticated data hydration |
| **[⚙️ Configuration & Usage](Configuration-and-Usage)** | Complete `.env` and `config.json` reference, API authentication (`DASHBOARD_API_KEY`), no-disk defaults, CLI flags, Web Server, Docker setup, and REST API |
| **[🔒 Security, TLS & Restricted Environments](Security-Hardening-and-Restricted-Environments)** | API & dashboard authentication, zero unauthenticated HTML/JS data exposure, no-disk persistence by default, restricted-environment push safeguard (`allowGitPush=false`), and Enterprise Custom CA TLS support |

---

## ✨ Core Capabilities at a Glance

- **⚡ Multi-Repository Health Auditing:** Simultaneously inspect dozens of `<OWNER/REPO>` repositories without cloning them locally.
- **📡 Dual GitHub API Engine:**
  - **Authenticated GraphQL API (Primary):** High-speed, single-query branch and PR tree fetching (5,000 req/hr limit).
  - **Public REST API v3 (Fallback):** Automatic unauthenticated fallback when `GITHUB_TOKEN` is omitted or set to a placeholder (`<TOKEN>`).
- **👤 Cross-Repository Contributor Analytics:**
  - Toggle between **All-Time History** (`--all-time`) and **Needs Attention Only**.
  - Track open PRs, merged PRs, acceptance rates, active branches, and stale branches per contributor.
- **🎨 Interactive Web Dashboard & 4 Accessible Themes (Section 508 / WCAG AAA):**
  - 100% self-contained HTML dashboard with instant client-side search, filter chips, and live SSE auto-reload (`npm run dev`).
  - Includes **Dark**, **Light**, **Midnight**, and **High Contrast** themes.
- **🛡️ Hardened for Restricted & Corporate Environments:**
  - **Mandatory `/api` Authentication (`DASHBOARD_API_KEY=<API_KEY>`) & Optional `/` Auth (`DASHBOARD_REQUIRE_AUTH`):** Protects `/api/data`, `/api/scan`, `/api/repos`, and `/api/live-reload` with constant-time API key verification and ephemeral fallback keys.
  - **Zero Unauthenticated HTML/JS Data Exposure:** Unauthenticated HTML/JS responses never embed the scanned dataset (`DASHBOARD_DATA` starts empty and hydrates via authenticated `/api/data` once you enter your **🔑 API Key**).
  - **No-Disk Persistence by Default (`ENABLE_DISK_CACHE=false`, `ENABLE_DISK_REPORTS=false`):** Never writes `.cache.json` or HTML/Markdown reports to disk unless explicitly enabled via environment variables.
  - **Default Push & Write Safeguard (`ALLOW_GIT_PUSH=false` / `"allowGitPush": false`):** Prevents accidental upstream Git pushes or mutating GitHub API calls unless explicitly opted into by the user.
  - **Enterprise Custom CA & TLS Support (`GITHUB_CA_CERT_PATH=<CERT_PATH>`):** Native support for corporate SSL inspection proxies across both Node `https.Agent` and `fetch`/Undici.
  - **Loopback Network Binding (`127.0.0.1`) & Full Secret/Path Redaction (`<TOKEN>`, `<CERT_PATH>`).**

---

## 🚀 Quickstart

```bash
# 1. Clone the repository and install dependencies (automatically sets up .githooks/pre-push safeguard)
git clone https://github.com/eldiebeldie/fluffy-sniffle.git
cd fluffy-sniffle
npm install

# 2. Configure your environment (.env) and set DASHBOARD_API_KEY and GITHUB_TOKEN
cp .env.example .env

# 3. Run a CLI scan (no-disk mode by default) or launch the interactive web dashboard
npm run cli
npm start
```

> **Note for Restricted Environments:** By default, `/api/*` endpoints require `DASHBOARD_API_KEY`, disk persistence is disabled (`ENABLE_DISK_CACHE=false`, `ENABLE_DISK_REPORTS=false`), and outbound Git pushes/writes are locked (`ALLOW_GIT_PUSH=false`). See **[Security, TLS & Restricted Environments](Security-Hardening-and-Restricted-Environments)** for complete details.
