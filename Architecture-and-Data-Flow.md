# Architecture & Data Flow 🏛️

`fluffy-sniffle` is architected as a modular, dual-engine repository inspection pipeline. It connects to GitHub via authenticated GraphQL or unauthenticated REST v3, analyzes branch and Pull Request lifecycles against configurable staleness thresholds, aggregates contributor metrics across repositories, keeps scan state in memory by default (no-disk mode), and serves results through an authenticated Express server, interactive HTML dashboard, and terminal CLI.

---

## 📐 High-Level Architectural Flow

```mermaid
flowchart TD
    subgraph DataSources["GitHub API Sources"]
        GH_GQL["GitHub GraphQL API (Authenticated, Fast)"]
        GH_REST["GitHub REST API v3 (Public Fallback)"]
    end

    subgraph CoreEngine["Core Analysis & Ingestion Engine"]
        GH_CLIENT["GitHub Client, TLS & Guards (src/github.js)"]
        ANALYZER["Health Analyzer (src/analyzer.js)"]
        AGGREGATOR["Contributor Aggregator (src/analyzer.js)"]
        LOGGER["Activity Logger (src/logger.js)"]
    end

    subgraph StorageConfig["Configuration & Memory/Optional Disk Storage"]
        CONFIG["config.json (Tracked Repos, Thresholds & Push Lock)"]
        MEM_CACHE["In-Memory Scan Store (Default)"]
        DISK_OPT["Optional Disk Cache & Reports (ENABLE_DISK_CACHE / ENABLE_DISK_REPORTS)"]
    end

    subgraph Delivery["Delivery & Presentation Layer"]
        SERVER["Express Server & Auth Middleware (src/server.js)"]
        CLI["CLI Runner (src/index.js)"]
        HTML_DASH["Interactive HTML Dashboard (src/htmlReporter.js)"]
        TERM_VIEW["Colorized Terminal Tables (src/reporter.js)"]
    end

    GH_CLIENT -->|Fetch Trees & PRs| GH_GQL
    GH_CLIENT -->|Fallback Request| GH_REST
    CONFIG -->|Repo List, Thresholds & allowGitPush| GH_CLIENT
    GH_CLIENT --> ANALYZER
    ANALYZER -->|Repo Metrics| AGGREGATOR
    ANALYZER -.->|Logs Activities| LOGGER
    AGGREGATOR --> MEM_CACHE
    MEM_CACHE -.->|Opt-in Only| DISK_OPT
    MEM_CACHE --> SERVER
    MEM_CACHE --> CLI
    SERVER -->|Authenticated /api/data & /| HTML_DASH
    SERVER -->|Authenticated POST /api/scan| GH_CLIENT
    CLI --> TERM_VIEW
```

---

## 🔄 Authenticated Dashboard & On-Demand Scan Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Developer / Lead
    participant UI as HTML Dashboard (Browser)
    participant Server as Express Server (127.0.0.1:3000)
    participant Client as GitHub Client (src/github.js)
    participant Analyzer as Health Analyzer (src/analyzer.js)

    User->>UI: Opens http://127.0.0.1:3000/
    UI->>Server: GET / (Unauthenticated initial load)
    Server-->>UI: Empty HTML shell (DASHBOARD_DATA = { results: [], userActivities: [] })
    User->>UI: Clicks "🔑 API Key" and enters DASHBOARD_API_KEY
    UI->>Server: GET /api/data + GET / (with X-API-Key header)
    Note over Server: requireApiAuth verifies key via crypto.timingSafeEqual
    Server-->>UI: 200 OK (Authenticated JSON + rendered #viewRepos & #viewUsers)
    UI->>UI: Hydrates DASHBOARD_DATA & renders tables in DOM
    User->>UI: Clicks "Run Report Now"
    UI->>Server: POST /api/scan (with X-API-Key header)
    Server->>Client: getRepositoryHealthData(owner, repo)
    loop For each tracked repository
        Client->>Client: Verify Push/Write Guard & TLS Agent (HTTPS + Undici)
        Client-->>Server: Raw branches, commits & PR payloads
        Server->>Analyzer: analyzeRepository(repoData, thresholds)
        Analyzer-->>Server: Stale branches, age metrics, draft status
    end
    Server->>Analyzer: aggregateUserActivities(allResults)
    Server-->>UI: 200 OK + SSE Live Reload Event
```

---

## 📦 Module Breakdown

| File | Responsibility |
| :--- | :--- |
| `src/github.js` | Configures `@octokit/rest`, custom CA / TLS agents (`https.Agent` + Undici `Agent` dispatcher + `fetchViaHttpsAgent`), token resolution & full secret redaction (`maskToken` -> `<TOKEN>`), `<CERT_PATH>` redaction, placeholder detection, and the runtime `before('request')` write/mutation guard (`isGitPushAllowed`). |
| `src/analyzer.js` | Computes branch inactivity days, matches branches against open PRs, categorizes stale vs. critical-stale items, and aggregates contributor metrics across all scanned repositories. |
| `src/server.js` | Express 5 web server bound to `127.0.0.1:3000` by default. Enforces `requireApiAuth` (`DASHBOARD_API_KEY`) on all `/api/*` routes, optional root auth (`DASHBOARD_REQUIRE_AUTH`), no-disk persistence by default (`ENABLE_DISK_CACHE=false`, `ENABLE_DISK_REPORTS=false`), `DASHBOARD_READONLY` enforcement, and query secret redaction in HTTP logs. |
| `src/htmlReporter.js` | Generates the 100% self-contained interactive HTML dashboard with 4 Section 508 / WCAG compliant themes, unauthenticated data isolation (`DASHBOARD_DATA` empty by default), client-side `🔑 API Key` hydration (`loadDashboardDataFromApi`), and `isDiskReportEnabled` guard. |
| `src/reporter.js` | Renders colorized terminal tables (`cli-table3`) and exports timestamped Markdown reports when `ENABLE_DISK_REPORTS=true`. |
| `src/index.js` | CLI entrypoint supporting ad-hoc repository arguments, `--html`, `--markdown`, `--open`, and `--all-time` flags while respecting no-disk-report mode by default. |
| `src/logger.js` | Timestamped, color-coded console logger with millisecond precision and HTTP request duration logging. |
| `.githooks/pre-push.js` | Enforces the default `allowGitPush = false` / `ALLOW_GIT_PUSH=false` safeguard before any `git push` can proceed. |
