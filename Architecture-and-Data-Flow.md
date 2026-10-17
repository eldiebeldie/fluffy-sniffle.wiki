# Architecture & Data Flow 🏛️

`fluffy-sniffle` is architected as a modular, dual-engine repository inspection pipeline. It connects to GitHub via authenticated GraphQL or unauthenticated REST v3, analyzes branch and Pull Request lifecycles against configurable staleness thresholds, aggregates contributor metrics across repositories, and serves results through an Express server, self-contained HTML dashboard, and terminal CLI.

---

## 📐 High-Level Architectural Flow

```mermaid
flowchart TD
    subgraph DataSources["GitHub API Sources"]
        GH_GQL["GitHub GraphQL API (Authenticated, Fast)"]
        GH_REST["GitHub REST API v3 (Public Fallback)"]
    end

    subgraph CoreEngine["Core Analysis & Ingestion Engine"]
        GH_CLIENT["GitHub Client & Guards (src/github.js)"]
        ANALYZER["Health Analyzer (src/analyzer.js)"]
        AGGREGATOR["Contributor Aggregator (src/analyzer.js)"]
        LOGGER["Activity Logger (src/logger.js)"]
    end

    subgraph StorageConfig["Configuration & Persistence"]
        CONFIG["config.json (Tracked Repos, Thresholds & Push Lock)"]
        CACHE["In-Memory & Disk Cache (reports/.cache.json)"]
        REPORTS["reports/ (HTML & Markdown Archives)"]
    end

    subgraph Delivery["Delivery & Presentation Layer"]
        SERVER["Express Server (src/server.js)"]
        CLI["CLI Runner (src/index.js)"]
        HTML_DASH["Interactive HTML Dashboard (src/htmlReporter.js)"]
        TERM_VIEW["Colorized Terminal Tables (src/reporter.js)"]
        MD_EXPORT["Markdown Health Reports (src/reporter.js)"]
    end

    GH_CLIENT -->|Fetch Trees & PRs| GH_GQL
    GH_CLIENT -->|Fallback Request| GH_REST
    CONFIG -->|Repo List, Thresholds & allowGitPush| GH_CLIENT
    GH_CLIENT --> ANALYZER
    ANALYZER -->|Repo Metrics| AGGREGATOR
    ANALYZER -.->|Logs Activities| LOGGER
    AGGREGATOR --> CACHE
    CACHE --> SERVER
    CACHE --> CLI
    SERVER -->|Serves on 127.0.0.1:3000| HTML_DASH
    SERVER -->|On-demand API Triggers| GH_CLIENT
    CLI --> TERM_VIEW
    CLI --> MD_EXPORT
    HTML_DASH --> REPORTS
```

---

## 🔄 In-Page On-Demand Scan Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Developer / Lead
    participant UI as HTML Dashboard (Browser)
    participant Server as Express Server (127.0.0.1:3000)
    participant Client as GitHub Client (src/github.js)
    participant Analyzer as Health Analyzer (src/analyzer.js)
    participant Store as Reports Storage

    User->>UI: Clicks "Run Report Now" (or Adds Repo)
    UI->>Server: POST /api/scan (or POST /api/repos)
    Note over Server: Validates non-collision lock (isScanning = true) & read-only guard
    Server->>Client: getRepositoryHealthData(owner, repo)
    loop For each tracked repository
        Client->>Client: Verify Push/Write Guard & TLS Agent
        Client->>Client: Select GraphQL (if valid token) or REST Fallback
        Client-->>Server: Raw branches, commits & PR payloads
        Server->>Analyzer: analyzeRepository(repoData, thresholds)
        Analyzer-->>Server: Stale branches, age metrics, draft status
    end
    Server->>Analyzer: aggregateUserActivities(allResults)
    Analyzer-->>Server: Multi-repo contributor rankings & review items
    Server->>Store: saveHtmlReport() & saveCache()
    Server-->>UI: 200 OK + SSE Live Reload Event
    UI->>UI: Renders updated tables, contributor cards & search index
```

---

## 📦 Module Breakdown

| File | Responsibility |
| :--- | :--- |
| `src/github.js` | Configures `@octokit/rest`, custom CA / TLS agents (`https.Agent` + Undici `fetch`), token resolution & full secret redaction (`maskToken`), placeholder detection, and the runtime `before('request')` write/mutation guard (`isGitPushAllowed`). |
| `src/analyzer.js` | Computes branch inactivity days, matches branches against open PRs, categorizes stale vs. critical-stale items, and aggregates contributor metrics across all scanned repositories. |
| `src/server.js` | Express 5 web server bound to `127.0.0.1:3000` by default. Provides REST endpoints (`/api/scan`, `/api/data`, `/api/repos`), SSE live auto-reload (`/api/live-reload`), disk cache management, and `DASHBOARD_READONLY` enforcement. |
| `src/htmlReporter.js` | Generates the 100% self-contained interactive HTML dashboard with 4 Section 508 / WCAG compliant themes, instant client-side search, and contributor activity filters. |
| `src/reporter.js` | Renders colorized terminal tables (`cli-table3`) and exports timestamped Markdown reports (`reports/repo-health-*.md`). |
| `src/index.js` | CLI entrypoint supporting ad-hoc repository arguments, `--html`, `--markdown`, `--open`, and `--all-time` flags. |
| `src/logger.js` | Timestamped, color-coded console logger with millisecond precision and HTTP request duration logging. |
| `.githooks/pre-push.js` | Enforces the default `allowGitPush = false` / `ALLOW_GIT_PUSH=false` safeguard before any `git push` can proceed. |
