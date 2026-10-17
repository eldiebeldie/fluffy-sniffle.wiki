# Welcome to the `fluffy-sniffle` Wiki 🔍⚡

**`fluffy-sniffle`** is an enterprise-grade, real-time **GitHub Repository Health & Contributor Analytics Engine**. It tracks stale branches, audits open and draft pull requests, benchmarks cross-repository contributor activity, and surfaces actionable engineering intelligence via an interactive web dashboard, terminal CLI, and Markdown reports.

---

## 📚 Wiki Navigation

| Wiki Page | Description |
| :--- | :--- |
| **[🏠 Home](Home)** | Project overview, core capabilities, and quickstart summary |
| **[🏛️ Architecture & Data Flow](Architecture-and-Data-Flow)** | System architecture, Mermaid diagrams, GraphQL/REST dual-engine pipeline, and staleness lifecycle |
| **[⚙️ Configuration & Usage](Configuration-and-Usage)** | Complete `.env` and `config.json` reference, CLI flags, Web Server, Docker setup, and REST API |
| **[🔒 Security, TLS & Restricted Environments](Security-Hardening-and-Restricted-Environments)** | Restricted-environment push safeguard (`allowGitPush=false`), Enterprise Custom CA TLS support, loopback isolation, and zero-leak guarantees |

---

## ✨ Core Capabilities at a Glance

- **⚡ Multi-Repository Health Auditing:** Simultaneously inspect dozens of repositories without cloning them locally.
- **📡 Dual GitHub API Engine:**
  - **Authenticated GraphQL API (Primary):** High-speed, single-query branch and PR tree fetching (5,000 req/hr limit).
  - **Public REST API v3 (Fallback):** Automatic unauthenticated fallback when `GITHUB_TOKEN` is omitted or set to a placeholder.
- **👤 Cross-Repository Contributor Analytics:**
  - Toggle between **All-Time History** (`--all-time`) and **Needs Attention Only**.
  - Track open PRs, merged PRs, acceptance rates, active branches, and stale branches per contributor.
- **🎨 Interactive Web Dashboard & 4 Accessible Themes (Section 508 / WCAG AAA):**
  - 100% self-contained HTML dashboard with instant client-side search, filter chips, and live SSE auto-reload (`npm run dev`).
  - Includes **Dark**, **Light**, **Midnight**, and **High Contrast** themes.
- **🛡️ Hardened for Restricted & Corporate Environments:**
  - **Default Push & Write Safeguard (`ALLOW_GIT_PUSH=false` / `"allowGitPush": false`):** Prevents accidental upstream Git pushes or mutating GitHub API calls when cloned into restricted corporate environments unless explicitly opted into by the user.
  - **Enterprise Custom CA & TLS Support (`GITHUB_CA_CERT_PATH`):** Native support for corporate SSL inspection proxies across both Node `https.Agent` and `fetch`/Undici.
  - **Loopback Network Binding (`127.0.0.1`) & Full Secret Redaction (`ghp_****...****`).**

---

## 🚀 Quickstart

```bash
# 1. Clone the repository and install dependencies (automatically sets up .githooks/pre-push safeguard)
git clone https://github.com/eldiebeldie/fluffy-sniffle.git
cd fluffy-sniffle
npm install

# 2. Configure your environment
cp .env.example .env

# 3. Run a CLI scan or launch the interactive web dashboard
npm run cli
npm start
```

> **Note for Restricted Environments:** By default, outbound Git pushes and write actions are locked (`ALLOW_GIT_PUSH=false` in `.env` and `"allowGitPush": false` in `config.json`). See **[Security, TLS & Restricted Environments](Security-Hardening-and-Restricted-Environments)** for instructions on intentionally authorizing pushes when needed.
