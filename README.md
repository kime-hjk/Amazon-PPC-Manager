# PPC Manager — Amazon Ads Dayparting & Performance Platform

> An internal web app that schedules Amazon Sponsored Ads campaigns hour by hour, decides those hours from real order demand, and measures whether each schedule change paid off.

![Campaign Manager](assets/screenshots/campaign-manager.png)

> **About this repository:** The source code is private. I built this app in-house for an Amazon brand's advertising team. This repo covers the problem, the architecture, the main engineering decisions and the UI. **Every screenshot uses synthetic data.** No real campaigns, products or spend figures appear here.

---

## The problem

Amazon Ads has no built-in hour-by-hour scheduling for Sponsored Products, Sponsored Brands and Sponsored Display. Before this tool, the team:

- paused and enabled campaigns by hand, or not at all, so budget was spent in hours that rarely converted;
- picked schedules by gut feeling because hourly order data sat in a separate 13M-row orders table;
- couldn't tell whether a schedule change helped, because performance reports and schedule history were never joined.

## What it does

| | Feature | What it means for the user |
|---|---|---|
| 🗓 | **Campaign Manager** | One grid for every SP / SB / SD campaign: status, type and a 7 × 24 schedule. Users can filter, search and select many campaigns at once. |
| ⏱ | **Dayparting editor** | Drag across a 7 × 24 heatmap to set the hours a campaign runs. Batch mode applies one schedule to many campaigns. |
| 📈 | **Demand overlay** | Shades each hour cell by the average weekly orders of the products the campaign advertises, so users can schedule around real demand. |
| 🔁 | **Automatic execution** | An hourly executor turns campaigns on and off through the Amazon Ads API (SP v3, SB v4 and SD) and logs every change. |
| 📊 | **Performance view** | Combines SP, SB and SD performance using each type's attribution window. Shows ROAS, ACOS, CPA and CTR KPIs, a period-over-period comparison, a ROAS trend with schedule-change markers and the hours each campaign actually ran. Rows drill down to targeting level. |
| 🧪 | **Schedule Change Impact** | Compares results under each schedule with results under the next one, so every change is measured. |

![Dayparting editor with demand overlay](assets/screenshots/dayparting-modal.png)

![Performance view](assets/screenshots/performance.png)

![ROAS trend vs. scheduled and actual runtime, with Schedule Change Impact](assets/screenshots/roas-runtime.png)

---

## Architecture

```mermaid
flowchart LR
    subgraph Amazon["Amazon"]
        ADS[Amazon Ads API<br/>SP v3 · SB v4 · SD]
        ORD[Order data]
    end

    subgraph Batch["Scheduled batch jobs (Windows Task Scheduler)"]
        ING[Report ingestion<br/>SP / SB / SD performance]
        OL[Order loader]
        RU[Order-demand rollup<br/>daily]
        EX[Dayparting executor<br/>hourly]
    end

    DB[(SQLite<br/>~6.5 GB, WAL)]

    subgraph App["Web app"]
        API[FastAPI<br/>routers → services → data access]
        UI[Vue 3 + TypeScript SPA<br/>Pinia · AG Grid · Chart.js]
    end

    ADS --> ING --> DB
    ORD --> OL --> DB
    DB --> RU --> DB
    DB --> EX -- enable / pause --> ADS
    DB <--> API
    API -- status sync<br/>background task --> ADS
    UI -- "/api (Bearer token)" --> API
```

**How it is deployed:** the SPA is served from a static host that proxies `/api/*` through a fixed-domain tunnel to the FastAPI process on a Windows workstation. A PowerShell bootstrap started by Task Scheduler brings up the backend and the tunnel, health-checks the full public path and posts a status message to the team chat.

More detail: [docs/architecture.md](docs/architecture.md) · [docs/data-pipeline.md](docs/data-pipeline.md)

---

## Engineering highlights

### 1. Making a 13M-row aggregation interactive
The demand heatmap needs order counts by *campaign × date × hour*. Running that against the raw `Orders` table took **~8.8 s** because the only index was `(order_id, sku)`.

- A daily job writes a **pre-aggregated rollup table**. Its primary key is `(campaign_id, order_date, hour, asin)` and it is declared `WITHOUT ROWID`. The serving query becomes one contiguous range scan, which now takes **a few milliseconds**.
- The job reads through a **read-only connection** and writes in **one transaction per date**. One large transaction would hold a write lock on the 6.5 GB database for tens of seconds and block the hourly executor.
- The whole window is **recomputed every run instead of updated incrementally**. Upstream order rows change status after the fact (Pending → Shipped or Cancelled), and incremental updates would leave old totals in place.

### 2. Getting the statistics right, not just fast
- **No double counting.** One order can contain several ASINs from the same campaign. Each campaign therefore also gets a `'*'` sentinel row computed with `COUNT(DISTINCT order_id)`, which removes an over-count measured at up to **+3.3%**.
- **Weekday normalisation.** A 30-day window is 4 weeks plus 2 days, so two weekdays appear five times and would look 25% busier on raw totals. Cells are shaded by *weekly average*, which is each total divided by how often that weekday occurs in the window.
- **Freshness-anchored windows.** Order data lands about three days late. The window ends at the latest *complete* day of data instead of today, and a day that stops before 22:00 is treated as incomplete. Otherwise the most recent weekdays would wrongly read as "no demand".
- **Low-sample warnings** appear in the UI when a pattern rests on too few orders to trust.

### 3. Reconstructing the hours a campaign actually ran
How long a campaign "ran" depends on three separate state fields (`state`, `status`, `campaign`). The service:
- replays the change log as an event stream and counts a campaign as running **only when all three fields say so**;
- inserts **reconciliation events** where a log row's `changed_from` doesn't match the state tracked so far, for example a budget reset that was never logged;
- splits each running interval across calendar days, so the ROAS chart can plot *scheduled hours* against *hours actually run*.

### 4. Measuring each schedule change
- Every schedule edit, single or batch, writes a snapshot to `Dayparting_History`. When a campaign has no history yet, the **previous schedule is saved first as a baseline row**, so the first edit doesn't erase the "before" state.
- **Schedule Change Impact** cuts the date range at each change and compares ROAS, ACOS, CPA, CTR, spend and sales between each pair of neighbouring periods. Metrics where lower is better (ACOS, CPA) have their colour direction reversed.

### 5. One API client for three ad types
SP, SB and SD expect different endpoints, media types, request shapes (wrapped or bare array) and state casing (`ENABLED` or `enabled`), and report success differently. A per-type configuration table holds all of this, so one code path updates every ad type. The client also refreshes the OAuth token on demand, retries once on connection errors and handles report-API rate limits and duplicate reports.

### 6. Hardening a backend that runs on a workstation
- The backend is reachable through a tunnel, so **authentication is enforced in backend middleware** for every `/api` route, not only in the UI. Tokens are HMAC-signed and expire, comparisons run in constant time and failed logins are delayed.
- **`Cache-Control: no-store` on all API responses.** I added it after a real incident: a cached HTML response was reused in place of API data for weeks.
- **Unknown `/api/*` paths return 404**, so the SPA fallback can't hide a missing route behind a `200 text/html` response.
- Dynamic `UPDATE` statements accept only **whitelisted column names**.
- The startup script records the PIDs it launches and stops only **its own processes**. It never kills every Python or Node process on the machine. Orphaned processes are found by port as a fallback.

---

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Vue 3 (Composition API), TypeScript, Vite, Pinia, Vue Router, AG Grid, Chart.js + annotation plugin, Tailwind CSS, date-fns-tz |
| Backend | Python 3.12, FastAPI, Pydantic v2 / pydantic-settings, Uvicorn, Pendulum, Requests |
| Data | SQLite (WAL mode), SQL CTEs, pre-aggregated rollup tables |
| Integrations | Amazon Ads API (Sponsored Products v3, Sponsored Brands v4, Sponsored Display, Reporting API) |
| Ops | Windows Task Scheduler, PowerShell, tunnel to a fixed domain, static frontend hosting, Google Chat webhooks |

## Impact

<!-- TODO: replace with real, approved figures — percentages or time saved, not absolute spend. -->
- **Campaigns managed:** _N_ SP / SB / SD campaigns from one screen
- **Manual work removed:** hourly enable and pause now runs automatically (_X hours per week saved_)
- **Efficiency:** _e.g. ACOS −X% on dayparted campaigns over the N weeks after rollout_
- **Query latency:** demand heatmap reduced from ~8.8 s to a few milliseconds

## My role

I designed and built the whole system: data model, batch pipeline, API, frontend and deployment. I also worked with the advertising team to turn their scheduling workflow into the product.

---

<sub>Screenshots use synthetic data. Amazon and Amazon Ads are trademarks of Amazon.com, Inc. This project is not affiliated with or endorsed by Amazon.</sub>
