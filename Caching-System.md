# SQLite Caching System

PitStat includes an embedded, high-performance SQLite caching layer designed to eliminate redundant network roundtrips to public API providers, avoid rate-limiting throttling (HTTP 429), and accelerate repeated data retrieval by up to **~400x**.

---

## Architecture Overview

```
                      ┌────────────────────────────┐
                      │    pitstat.get_data(...)   │
                      │ (refresh, cache, ttl, perm)│
                      └─────────────┬──────────────┘
                                    │
                      ┌─────────────▼──────────────┐
                      │        F1APIManager        │
                      │  (Shared CacheManager)     │
                      └─────────────┬──────────────┘
                                    │
                      ┌─────────────▼──────────────┐
                      │    Concrete API Client     │
                      │   (OpenF1, Jolpica, ...)   │
                      └─────────────┬──────────────┘
                                    │
                                    │  _fetch_json(url)
                                    ▼
                      ┌────────────────────────────┐
                      │     BaseAPI._fetch_json    │
                      └──────┬──────────────┬──────┘
                             │              │
           Cache HIT         │              │ Cache MISS / Refresh
     ┌───────────────────────┘              └───────────────────────┐
     │                                                              │
┌────▼──────────────────────┐                            ┌──────────▼──────────┐
│ SQLite Database           │                            │ Public API Provider │
│ (.cache/pitstat.sqlite)   │                            │ (HTTP GET Request)  │
│ - Instant JSON lookup     │                            └──────────┬──────────┘
│ - Fast B-Tree index       │                                       │
└────▲──────────────────────┘                            ┌──────────▼──────────┐
     │                                                   │ CacheManager.set()  │
     └────────────────── Write parsed payload ───────────┤ - Compute TTL       │
                                                         │ - Atomic DB write   │
                                                         └─────────────────────┘
```

The caching system operates transparently inside `BaseAPI._fetch_json` before response parsing and DataFrame normalization:
1. **Raw Payload Preservation**: Raw JSON responses are cached before being normalized into pandas DataFrames, preserving the original data structure and avoiding redundant network transfers.
2. **Deterministic Keys**: Cache keys are computed via SHA-256 over `f"{provider}::{canonical_url}"`, ensuring that different queries, endpoints, and query parameters receive distinct cache entries.
3. **Thread Safety**: Uses Python's standard `sqlite3` library with a threading lock (`threading.Lock`) to guarantee safe concurrent reads and writes across multiple threads.

---

## Database Storage & Schema

The cache database is stored at `.cache/pitstat.sqlite` relative to the current working directory (automatically ignored in `.gitignore`).

### Table: `api_cache`

```sql
CREATE TABLE IF NOT EXISTS api_cache (
    cache_key     TEXT PRIMARY KEY,  -- SHA256(provider + '::' + canonical_url)
    provider      TEXT NOT NULL,      -- e.g. 'openf1', 'jolpica', 'f1apidev', 'f1connect'
    endpoint      TEXT NOT NULL,      -- Full canonical request URL
    season        INTEGER,           -- Extracted season year, NULL if unversioned
    response_json TEXT NOT NULL,      -- Raw JSON response payload
    created_at    REAL NOT NULL,      -- Unix epoch timestamp when cached
    expires_at    REAL               -- Unix epoch timestamp (NULL for permanent cache)
);

CREATE INDEX IF NOT EXISTS idx_cache_provider   ON api_cache(provider);
CREATE INDEX IF NOT EXISTS idx_cache_season     ON api_cache(season);
CREATE INDEX IF NOT EXISTS idx_cache_expires_at ON api_cache(expires_at);
```

---

## Caching Policies

PitStat balances data freshness with rate-limit protection using a three-tiered expiration policy:

| Data Category | Season Detection | Expiration (`expires_at`) | Rationale |
|---|---|---|---|
| **Past Seasons** | `season < current_year` (e.g. 2021, 2023) | **Permanent** (`NULL`) | Historical race results, lap times, and telemetry from completed seasons are immutable. |
| **Current Season & Unversioned** | Current year or no year detected in URL | **7 days** (`now + 604,800s`) | Balances freshness with rate-limit conservation for active seasons. |
| **Explicit Permanent Override** | `permanent=True` | **Permanent** (`NULL`) | Perfect for retired drivers (e.g. Senna, Alonso in future), historic tracks, or past session IDs. |
| **Custom TTL** | `ttl=<seconds>` | `now + ttl` | Allows fine-grained control for live session telemetry or short-lived data. |

---

## Query Parameters & Usage

All caching controls are available directly on `pitstat.get_data(...)` and individual client `get_data(...)` methods:

```python
get_data(
    endpoint: str,
    params: Optional[Union[Dict[str, Any], str]] = None,
    api: str = "openf1",
    refresh: bool = False,
    cache: bool = True,
    ttl: Optional[int] = None,
    permanent: Optional[bool] = None,
) -> pd.DataFrame
```

### Parameter Reference

| Parameter | Type | Default | Description |
|---|---|---|---|
| `refresh` | `bool` | `False` | When `True`, bypasses cache lookup on read, re-fetches fresh data from the network, and updates the cache. |
| `cache` | `bool` | `True` | When `False`, completely bypasses the caching system (neither reads from nor writes to SQLite). |
| `ttl` | `Optional[int]` | `None` | Custom time-to-live in seconds (e.g., `ttl=300` for 5 minutes). Overrides the 7-day default. |
| `permanent` | `Optional[bool]` | `None` | `True` forces permanent storage (`expires_at = NULL`). `False` forces TTL expiration. `None` uses automatic season detection. |

---

## Code Examples

### 1. Default Behavior (Past Seasons vs Current Season)

```python
import pitstat

# Past season (2023) is automatically detected and cached PERMANENTLY:
df_2023 = pitstat.get_data("2023/results", api="jolpica")

# Current season standings are cached with a 7-day default TTL:
df_current = pitstat.get_data("current/driverStandings", api="jolpica")
```

### 2. Forcing Permanent Caching (`permanent=True`)

Useful when querying entities that are immutable but do not contain a 4-digit season year in the endpoint URL:

```python
# Career results of a retired driver or historical profile:
df_senna = pitstat.get_data("drivers/senna", api="jolpica", permanent=True)

# Historical session identified only by session_key (e.g. from 2023):
df_laps = pitstat.get_data("laps", params={"session_key": 9158}, api="openf1", permanent=True)
```

### 3. Custom Short TTL for Live Telemetry (`ttl=...`)

During a race weekend, live data changes frequently:

```python
# Cache live car telemetry for only 5 minutes (300 seconds):
df_live = pitstat.get_data("car_data", params={"session_key": 9500}, api="openf1", ttl=300)
```

### 4. Forcing Cache Refresh (`refresh=True`)

When you want to guarantee fresh data immediately (e.g. right after a Grand Prix finishes):

```python
# Force network retrieval and update stored cache entry:
df_updated = pitstat.get_data("current/driverStandings", api="jolpica", refresh=True)
```

### 5. Bypassing the Cache Entirely (`cache=False`)

For one-off scratch scripts or diagnostic queries without writing to the local database:

```python
# Neither reads from nor writes to SQLite:
df_test = pitstat.get_data("sessions", api="openf1", cache=False)
```

---

## Cache Invalidation & Management

You can selectively invalidate cache records using `pitstat.clear_cache`:

```python
import pitstat

# Clear only entries belonging to season 2023
pitstat.clear_cache(season=2023)

# Clear only entries fetched from OpenF1
pitstat.clear_cache(provider="openf1")

# Clear only entries for a specific season and provider
pitstat.clear_cache(season=2024, provider="jolpica")

# Clear the entire cache database
pitstat.clear_cache()
```

### Automatic Purge

Stale entries whose `expires_at` timestamp has passed are automatically purged from the database on every `CacheManager` initialization (lazy cleanup at library startup), preventing database file bloat over time.

---

## Custom Manager Configuration

If you need a non-standard database path or a custom default TTL across all queries, instantiate `F1APIManager` explicitly:

```python
from pitstat import F1APIManager

# Custom database location and default 24-hour TTL instead of 7 days:
f1 = F1APIManager(
    cache_db_path="/tmp/f1_test_cache.sqlite",
    default_ttl=86_400,
)

# Disable caching completely for this manager instance:
f1_nocache = F1APIManager(cache_enabled=False)
```
