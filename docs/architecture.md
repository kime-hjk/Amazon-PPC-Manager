# Architecture

## Components

| Component | Responsibility |
|---|---|
| **Vue 3 SPA** | Campaign grid, 7 × 24 schedule editor with demand overlay, performance dashboards and login |
| **FastAPI backend** | REST API, authentication middleware, campaign state changes, sync to Amazon Ads in background tasks |
| **SQLite (WAL)** | Campaigns, change logs, schedule history, SP/SB/SD performance reports, orders and the rollup table |
| **Batch jobs** | Report ingestion, order loading, the daily order-demand rollup and the hourly dayparting executor |
| **Bootstrap script** | Starts the backend and tunnel at logon, health-checks the public path and notifies the team chat |

## Backend layering

```mermaid
flowchart TB
    subgraph Routers["Routers (HTTP)"]
        R1["/api/auth"]
        R2["/api/campaigns"]
        R3["/api/performance"]
    end
    subgraph Services["Services (business logic)"]
        S1[campaign_service<br/>state rules]
        S2[advertising_service<br/>Amazon Ads client]
        S3[performance_service<br/>aggregation · running hours · impact]
        S4[order_demand_service<br/>7 × 24 demand grid]
        S5[order_rollup_service<br/>batch entry point]
    end
    subgraph Data["Data access"]
        D1[db_service<br/>connections · whitelisted updates · history]
    end
    R2 --> S1 --> S2
    R2 --> S4
    R3 --> S3
    S1 --> D1
    S2 --> D1
    S3 --> D1
    S4 --> D1
    S5 --> D1
    Settings[[pydantic-settings<br/>env-driven config]] -.-> Routers & Services & Data
```

- **Routers** only check input and turn results into HTTP responses.
- **Services** hold the domain rules. One example: when a user turns dayparting on, the campaign is enabled right away only if the current Pacific-time hour is switched on in its schedule.
- **Data access** opens one connection per request through a context manager. Column-level `UPDATE`s run only against a fixed allow-list.
- **Configuration** is held in one `pydantic-settings` class loaded from the environment. Covered settings include the DB path, API credentials, auth, CORS, timezone and the rollup and lookup windows.

## Dayparting: request to execution

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Vue SPA
    participant API as FastAPI
    participant DB as SQLite
    participant EX as Hourly executor
    participant AMZ as Amazon Ads API

    U->>UI: Drag hours on the 7 × 24 heatmap
    UI->>API: PUT /campaigns/{id}/dayparting
    API->>DB: Save baseline history row if none exists
    API->>DB: Update schedule
    API->>DB: Insert Dayparting_History snapshot
    API-->>UI: 200 OK

    loop every hour
        EX->>DB: Campaigns where dayparting is on
        EX->>AMZ: Enable or pause based on the current slot
        EX->>DB: Write change to Logs
    end

    U->>UI: Toggle "Active" on one campaign
    UI->>API: PATCH /campaigns/{id}/field
    API->>DB: Update state and status
    API--)AMZ: Background task syncs state (type-specific payload)
    API->>DB: Write change to Logs
```

## Campaign state rules

| Action | Result |
|---|---|
| Active **on** | `state=ENABLED`, `status=CAMPAIGN_STATUS_ENABLED`, synced to Amazon |
| Active **off** | `state=PAUSED`, dayparting turned off, synced to Amazon |
| Dayparting **on**, current hour scheduled | Enabled now and synced to Amazon |
| Dayparting **on**, current hour not scheduled | Marked active; the executor enables it at the next scheduled hour |
| Dayparting **off** | Only the dayparting flag changes |
| Batch "Enable dayparting" | Same rules applied per campaign; campaigns already in that state are skipped |

## Amazon Ads client

A configuration table per ad type keeps every Amazon-specific difference in one place:

| | Sponsored Products | Sponsored Brands | Sponsored Display |
|---|---|---|---|
| Endpoint | `/sp/campaigns` | `/sb/v4/campaigns` | `/sd/campaigns` |
| Media type | `spCampaign.v3+json` | `sbcampaignresource.v4+json` | `application/json` |
| Body shape | `{"campaigns": [...]}` | `{"campaigns": [...]}` | `[...]` |
| State casing | `ENABLED` | `ENABLED` | `enabled` |
| Success check | `campaigns.success[]` not empty | `campaigns.success[]` not empty | `[0].code == "SUCCESS"` |

Other behaviour:
- refreshes the OAuth token on demand when the stored token is older than the threshold;
- retries once on connection errors;
- reuses the existing report ID when Amazon flags a report request as a duplicate (HTTP 425);
- backs off on report-API rate limits.

## Security and operations

- **Auth in the backend, not the UI.** The API is reachable through a public tunnel, so middleware rejects any `/api/*` request without a valid HMAC-signed bearer token. The login route is the only exception. Comparisons run in constant time, failed logins wait one second and tokens expire.
- **No caching of API responses.** API responses carry `Cache-Control: no-store`. The SPA entry point uses `no-cache`. Hashed assets are cached normally.
- **No silent fallbacks.** Unknown `/api/*` paths return 404 instead of the SPA's `index.html`.
- **Targeted process control.** The bootstrap script stores the PIDs it starts and later stops only those process trees, children first. If the PID file is missing, it finds leftover processes by the port they hold. It never stops other Python or Node processes on the machine.
- **End-to-end health check.** After start-up the script calls the backend *through the public tunnel* and only then reports success to the team chat.
