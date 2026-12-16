# Data pipeline: order-demand rollup

The demand overlay in the schedule editor answers one question: *in which hours of the week do people buy the products this campaign advertises?*

## Why it needs a rollup

| | Raw query | Rollup |
|---|---|---|
| Source | `Orders` (~13.4M rows, only index on `(order_id, sku)`) | `Campaigns_Advertised_Product` |
| Access pattern | Full scan, then join to campaign↔ASIN mapping | One range scan on the clustered primary key |
| Latency | ~8.8 s | a few ms |

## Build flow (daily, ~45 s)

```mermaid
flowchart LR
    SPAP[(SP advertised-product<br/>report)] --> MAP
    SDAP[(SD advertised-product<br/>report)] --> MAP
    MAP["map CTE<br/>campaign ↔ ASIN<br/>last 30 days"]
    ORD[(Orders)] --> O["o CTE<br/>not cancelled · one channel<br/>date + hour buckets"]
    MAP --> J{join on ASIN}
    O --> J
    J --> PER["per-ASIN rows<br/>COUNT DISTINCT order_id"]
    J --> TOT["'*' total row per campaign<br/>COUNT DISTINCT order_id"]
    PER & TOT --> W["write one<br/>transaction per date"]
    W --> RT[(Campaigns_Advertised_Product<br/>PK campaign_id, order_date, hour, asin<br/>WITHOUT ROWID)]
    W --> META[(Meta table<br/>data_through · row_count · refreshed_at)]
```

## Schema

```sql
CREATE TABLE Campaigns_Advertised_Product (
    campaign_id INTEGER NOT NULL,
    order_date  TEXT    NOT NULL,
    hour        INTEGER NOT NULL,
    asin        TEXT    NOT NULL,   -- '*' = all ASINs in the campaign, distinct orders
    orders      INTEGER NOT NULL,
    units       INTEGER NOT NULL,
    revenue     REAL    NOT NULL,
    PRIMARY KEY (campaign_id, order_date, hour, asin)
) WITHOUT ROWID;
```

The primary key order matches the serving query `WHERE campaign_id = ? AND order_date BETWEEN ? AND ?`, so no secondary index is needed.

## Design decisions

| Decision | Reason |
|---|---|
| **Recompute the whole window every run** (120 days of orders) | Upstream rows change status after the fact (Pending → Shipped or Cancelled). Incremental updates would leave old totals in place. |
| **Read-only connection for the aggregation** | Keeps the long read snapshot separate from the writes. |
| **One write transaction per date** | A single transaction would hold a write lock on the ~6.5 GB DB for tens of seconds and stall the hourly executor and the order loader. |
| **Delete and reinsert every date, including dates with no orders** | Leaves no stale rows behind. |
| **`'*'` sentinel row with `COUNT(DISTINCT order_id)`** | Adding up per-ASIN rows counts an order twice when it contains two of the campaign's ASINs. The over-count was measured at up to +3.3%. |
| **Fixed 30-day mapping window for campaign↔ASIN** | Widening the order window then doesn't change *which* products are counted, so periods stay comparable. |
| **Half-open date ranges** (`>= start AND < end`) | Report dates are stored as `YYYY-MM-DD 00:00:00`, and `<= 'YYYY-MM-DD'` would silently drop the last day. |
| **`data_through` = last complete day** | A last day whose latest order hour is before 22:00 counts as incomplete. Using it would make that weekday look low-demand. |

## Serving logic (`/campaigns/{id}/order-demand`)

1. Anchor the window to `data_through`, not to today, because order data lands about three days late.
2. List the campaign's ASINs from the SP and SD advertised-product reports (Sponsored Brands has no such report, and the UI explains this).
3. Read the `'*'` rows. When the user filters by ASIN, add up per-ASIN rows instead and mark the result `is_approx`.
4. Fold dates into a 7 × 24 grid using Python's `date.weekday()` (Mon = 0). This avoids SQLite's Sunday-first `%w` and the off-by-one bugs it causes.
5. **Divide each cell by how often that weekday occurs in the window.** Colour intensity uses this weekly average, scaled to the 95th percentile.
6. Return notes the UI can show: data lag, low sample size, approximate totals.
