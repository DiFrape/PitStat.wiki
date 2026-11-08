# PitStat Wiki

Welcome to the **PitStat** documentation! 

**PitStat** is a modular, extensible, and open-source Python library and analysis framework designed for motorsport enthusiasts, data analysts, and researchers to fetch and analyze Formula 1 historical race results, standings, and real-time telemetry from free, public APIs.

---

## Table of Contents

- [Overview & Architecture](#overview--architecture)
- [Quick Start](#quick-start)
- [SQLite Caching System](#sqlite-caching-system)
- [Automated Schema Typing & Memory Optimization](#automated-schema-typing--memory-optimization)
- [Supported API Providers](#supported-api-providers)
- [API Parameter & Query Handling](#api-parameter--query-handling)
- [Error Handling](#error-handling)
- [Wiki Pages & Dedicated Guides](#wiki-pages--dedicated-guides)

---

## Overview & Architecture

PitStat is built around a clean Object-Oriented Architecture (OOP) compliant with the Open/Closed Principle:

```
                            ┌────────────────────────┐
                            │    pitstat.get_data()  │
                            └───────────┬────────────┘
                                        │
                            ┌───────────▼────────────┐
                            │      F1APIManager      │
                            │    (Unified Facade)    │
                            └───────────┬────────────┘
         ┌──────────────────┬───────────┴───────────┬──────────────────┐
         │                  │                       │                  │
┌────────▼────────┐ ┌───────▼───────┐       ┌───────▼───────┐  ┌───────▼───────┐
│    OpenF1API    │ │   JolpicaAPI  │       │   F1APIDev    │  │ F1ConnectAPI  │
│ (Telemetry/Laps)│ │ (Ergast Succ.)│       │(Search/Status)│  │(Session Data) │
└────────┬────────┘ └───────┬───────┘       └───────┬───────┘  └───────┬───────┘
         │                  │                       │                  │
         └──────────────────┴───────────┬───────────┴──────────────────┘
                                        │
                            ┌───────────▼────────────┐
                            │        BaseAPI         │
                            │(HTTP, Retry, Normalize)│
                            └────────────────────────┘
```

- **`BaseAPI`**: Abstract foundation handling HTTP GET dispatching via Python standard library `urllib`, integrated SQLite response caching (`CacheManager`), standard headers (`User-Agent`), configurable timeouts, query string serialization, and response JSON decoding.
- **Dedicated Provider Classes**: Specialized concrete clients (`OpenF1API`, `JolpicaAPI`, `F1APIDev`, `F1ConnectAPI`) that encapsulate provider-specific URL patterns, response unpackers, and normalization rules into structured `pandas.DataFrame` objects.
- **`F1APIManager` / `pitstat.get_data`**: A unified coordinator and facade that routes requests to the appropriate client based on the `api` parameter (`"openf1"`, `"jolpica"`, `"f1api"`, `"f1connect"`), manages a shared `CacheManager` singleton, and exposes cache controls (`refresh`, `cache`, `ttl`, `permanent`, and `clear_cache`).

---

## Quick Start

### Installation

You can install PitStat directly in your Python environment (Python 3.9+) via `pip`:

```bash
# Direct installation from GitHub
pip install git+https://github.com/DiFrape/PitStat.git

# Editable install for local development (from cloned repository)
pip install -e .

# Or with optional Jupyter notebook dependencies
pip install ".[notebook]"
```

Alternatively, install dependencies via `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Basic Usage

You can use the high-level `get_data` interface directly:

```python
import pitstat

# 1. Fetch telemetry / session info from OpenF1 (default provider)
df_sessions = pitstat.get_data("sessions", params={"year": 2024, "country_name": "Italy"})
print(df_sessions[["session_key", "session_name", "date_start"]])

# 2. Fetch historical results from Jolpica (Ergast successor)
df_results = pitstat.get_data("2024/1/results", api="jolpica")
print(df_results[["position", "Driver.familyName", "Constructor.name", "points"]])

# 3. Query current status from F1API.dev / F1Connect
df_next = pitstat.get_data("current/next", api="f1api")
print(df_next)

# 4. Fetch detailed qualifying session breakdown from F1Connect
df_qualy = pitstat.get_data("2024/1/qualy", api="f1connect")
print(df_qualy.head())
```

---

## SQLite Caching System

PitStat integrates an embedded SQLite cache (`.cache/pitstat.sqlite`) that accelerates repeat queries by up to ~400x and protects against rate limits:

```python
from pitstat import get_data, clear_cache

# Past seasons are permanently cached:
df_past = get_data("2023/results", api="jolpica")

# Current season and career queries are cached with a 7-day default TTL:
df_current = get_data("current/driverStandings", api="jolpica")

# Force permanent caching (e.g. for retired drivers without year in URL):
df_senna = get_data("drivers/senna", api="jolpica", permanent=True)

# Custom TTL (e.g. 5 minutes for live weekend telemetry):
df_live = get_data("car_data", params={"session_key": 9500}, api="openf1", ttl=300)

# Force refresh from network and update cache:
df_fresh = get_data("current/driverStandings", api="jolpica", refresh=True)

# Selectively clear cached entries:
clear_cache(season=2023)
clear_cache(provider="openf1")
```

For detailed specifications, see the dedicated [**SQLite Caching System Guide**](Caching-System).

---

## Automated Schema Typing & Memory Optimization

PitStat automatically infers and normalizes returned data into canonical, high-performance pandas data types (`convert_dtypes=True` by default):

- **UTC Datetimes**: `date`, `date_start`, `date_end`, and `dateOfBirth` are parsed to `datetime64[ns, UTC]`.
- **Native `pd.Timedelta`**: Lap times (`1:24.123`), race durations (`1:31:44.742`), and sector intervals are converted directly into `pd.Timedelta`, enabling direct mathematical delta operations:
  ```python
  # Direct lap delta arithmetic
  delta = p2_lap_time - pole_lap_time
  print(f"Gap: +{delta.total_seconds():.3f}s")
  ```
- **Nullable Integers**: `round`, `position`, `grid`, and `driver_number` use pandas nullable `Int32`/`Int64`, safely converting DNF/pit sentinels (`"R"`, `"pit"`) to `pd.NA`.
- **Half-Points Integrity**: `points` is strictly cast to float (`float32`/`float64`), protecting historical races with half points (Monaco 1984, Spa 2021).
- **RAM Reduction Downcasting**: Telemetry numbers are downcast to `float32` and repetitive strings (`compound`, `team_name`) are cast to `category`, reducing memory usage by **up to 93%**.
- **Full Control**: Opt-out anytime with `convert_dtypes=False` or disable downcasting with `downcast=False`.

For in-depth details, see the dedicated [**Automated Schema Typing Guide**](Automated-Schema-Typing).

### Direct Class Instantiation

For specialized workflows or standalone pipelines, instantiate concrete API clients directly:

```python
from pitstat.api import OpenF1API, JolpicaAPI

# Custom timeout of 30 seconds
openf1 = OpenF1API(timeout=30)
df_laps = openf1.get_data("laps", params={"session_key": 9158, "driver_number": 16})

jolpica = JolpicaAPI()
df_standings = jolpica.get_data("current/driverStandings")
```

---

## Supported API Providers

| Provider Selector (`api=`) | Concrete Class | Base URL | Primary Focus | Official API Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **`openf1`** *(default)* | `OpenF1API` | `https://api.openf1.org/v1/` | High-frequency telemetry, car data, lap times, intervals, tyre stints, team radio, track weather. | [OpenF1 Official Documentation](https://openf1.org/) |
| **`jolpica`** | `JolpicaAPI` | `https://api.jolpi.ca/ergast/f1/` | Ergast successor. Comprehensive historical records (1950–present), championships, standings, circuits, drivers, pagination. | [Jolpica F1 API Documentation](https://api.jolpi.ca/ergast/f1/) & [GitHub](https://github.com/jolpica/jolpica-f1) |
| **`f1api`** | `F1APIDev` / `F1ConnectAPI` | Auto-routed | Intelligent router: matches search/current status with F1API.dev; delegates session details to F1Connect. | [F1API.dev Docs](https://f1api.dev/) & [F1Connect Docs](https://f1connectapi.vercel.app/) |
| **`f1connect`** | `F1ConnectAPI` | `https://f1connectapi.vercel.app/api/` | Granular weekend sessions (`fp1`, `fp2`, `fp3`, `qualy`, `race`, `sprint`), team rosters, driver profiles. | [F1Connect Official Documentation](https://f1connectapi.vercel.app/) |

> [!NOTE]
> For in-depth descriptions of the raw JSON schemas and response fields provided by each backend, please refer to the respective official documentation links above.

---

## API Parameter & Query Handling

In PitStat, query parameters can be passed in two formats:

1. **Dictionary (Recommended for standard queries)**:
   ```python
   params = {"session_key": 9158, "driver_number": 1}
   df = pitstat.get_data("laps", params=params, api="openf1")
   ```
   PitStat automatically URL-encodes dictionary keys and values.

2. **String (Essential for OpenF1 comparison filters)**:
   ```python
   # OpenF1 supports comparison operators like >= and <=
   df = pitstat.get_data("car_data", params="session_key=9158&driver_number=1&speed>=300", api="openf1")
   ```

---

## Error Handling

All PitStat network exceptions inherit from `F1APIError`:

```python
from pitstat.api import F1APIError, F1RequestError, F1DataParseError

try:
    df = pitstat.get_data("invalid_endpoint", api="openf1")
except F1RequestError as e:
    print(f"Network / HTTP connection failure: {e}")
except F1DataParseError as e:
    print(f"Data normalization failure: {e}")
except F1APIError as e:
    print(f"General PitStat error: {e}")
```

---

## Wiki Pages & Dedicated Guides

Explore dedicated guides for each provider and architectural feature:

- [**SQLite Caching System**](Caching-System) — Response caching, TTL configuration, granular query parameters, and database management.
- [**Automated Schema Typing**](Automated-Schema-Typing) — Dtype inference, native pd.Timedelta lap times, nullable integers, and telemetry memory optimization.
- [**OpenF1 API Guide**](OpenF1-API) — High-frequency car telemetry, lap timing, weather, intervals, and radio.
- [**Jolpica API Guide**](Jolpica-API) — Historical races, championships, Ergast migration, and pagination.
- [**F1API.dev Guide**](F1API-Dev) — Fast search (drivers, teams, circuits) and next/last race tracking.
- [**F1Connect API Guide**](F1Connect-API) — Session results (FP1-3, Qualy, Sprint, Race) and driver career data.
- [**Architecture & Extensibility**](Architecture-and-Extensibility) — Custom client registration and OOP design.
