# Automated Schema Typing & Memory Optimization

PitStat includes a built-in, automated schema typing and memory optimization engine (`pitstat.api.schema`).

Instead of returning unparsed string (`object`) columns that require tedious manual conversions in Jupyter notebooks (e.g. repeated calls to `pd.to_datetime` and `.astype()`), PitStat automatically infers and normalizes returned data into canonical, high-performance pandas data types.

---

## Overview & Benefits

```
┌────────────────────────┐
│  Raw API JSON Payload  │
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│   pd.json_normalize    │  -> All columns as string/object
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│   apply_schema(...)    │  (Enabled by default: convert_dtypes=True)
└───────────┬────────────┘
            │
            ├──> Datetimes    -> datetime64[ns, UTC]
            ├──> Lap Times    -> pd.Timedelta (timedelta64[ns])
            ├──> Integers     -> Nullable Int32 / Int64 (pd.NA for DNF/pit starts)
            ├──> Points       -> float32 / float64 (preserves historical half-points)
            └──> Downcasting  -> float32, Int16/Int32, category (up to 90%+ RAM reduction)
```

### Key Advantages:
1. **Zero Boilerplate**: Date filtering, numerical aggregations (`.mean()`, `.sum()`, `.max()`), and sorting work out of the box without manual casting.
2. **Native Lap Delta Arithmetic**: Lap times and sector durations are parsed directly into `pd.Timedelta`, enabling direct mathematical subtractions between drivers or laps (`lap_ver - lap_lec`).
3. **Resilient to Missing / DNF Sentinels**: Missing grid positions or non-numeric race results (`"R"`, `"DNF"`, `"pit"`) are automatically mapped to pandas' native nullable integer sentinel (`pd.NA`) without throwing `ValueError`.
4. **Half-Points Integrity**: Historical Formula 1 races stopped before completion awarded half-points (e.g. Monaco 1984, Spa 2021). PitStat strictly casts `points` to floating-point numbers, preventing truncation to integer.
5. **Up to 90%+ RAM Footprint Reduction**: Session telemetry DataFrames with hundreds of thousands of rows (`car_data`, `location`) are downcast from 64-bit to 32-bit floats and low-cardinality strings to `category` dtypes.

---

## Canonical Data Types Specification

| Data Category | Target Pandas Dtype | Target Columns | Upstream Examples & Handling |
| :--- | :--- | :--- | :--- |
| **Datetimes** | `datetime64[ns, UTC]` | `date`, `date_start`, `date_end`, `dateOfBirth` | `"2024-03-02T15:00:00+00:00"`, `"2024-03-02"` parsed to UTC |
| **Lap & Sector Times** | `timedelta64[ns]` (`pd.Timedelta`) | `lap_duration`, `duration_sector_1/2/3`, `Q1`, `Q2`, `Q3`, `FastestLap.Time.time`, `Time.time` | `"1:24.123"`, `"1:31:44.742"`, `84.123` parsed to durations; `"DNF"` -> `pd.NaT` |
| **Championship Points** | `float32` (downcast) / `float64` | `points` | Always preserved as float to support `0.5`, `12.5`, `25.0` |
| **Nullable Integers** | `Int32` (downcast) / `Int64` | `position`, `grid`, `driver_number`, `session_key`, `year`, `season`, `laps`, `lap_number`, `stint_number`, `rank`, `Time.millis` | Text sentinels (`"R"`, `"pit"`, `""`, `None`) coerced to `pd.NA` |
| **Physical Floats** | `float32` (downcast) / `float64` | `speed`, `rpm`, `throttle`, `brake`, `drs`, `x`, `y`, `z`, `air_temperature`, `track_temperature`, `humidity`, `interval`, `gap_to_leader` | Strings with leading `"+"` (e.g. `"+1.234"`) cleaned; `"+1 LAP"` -> `NaN` |
| **Categoricals** | `category` (downcast only) | `compound`, `team_name`, `country_name`, `status`, `country_code` | Repetitive strings compressed into dictionary categories |

---

## Lap Time Arithmetic with `pd.Timedelta`

Prior to automated typing, lap times from Ergast/Jolpica were string objects (`"1:24.500"`). Subtracting two strings raised a `TypeError`.

With PitStat's native `pd.Timedelta` support:

```python
import pitstat

# Fetch qualifying lap times for Monaco 2024
qualy_df = pitstat.get_data("2024/8/qualifying", api="jolpica")

# Direct lap delta calculation between pole and P2
pole_time = qualy_df.loc[qualy_df["position"] == 1, "Q3"].iloc[0]
p2_time = qualy_df.loc[qualy_df["position"] == 2, "Q3"].iloc[0]

delta = p2_time - pole_time
print(f"Gap to Pole: +{delta.total_seconds():.3f}s")
# Output: Gap to Pole: +0.154s
```

### Supported Lap Time Formats:
- Standard lap time (`M:SS.mmm`): `"1:24.123"` $\rightarrow$ `0 days 00:01:24.123000`
- Full race duration (`H:MM:SS.mmm`): `"1:31:44.742"` $\rightarrow$ `0 days 01:31:44.742000`
- Raw float or string seconds: `84.123` / `"84.123"` $\rightarrow$ `0 days 00:01:24.123000`
- Pit stop durations: `"22.450"` $\rightarrow$ `0 days 00:00:22.450000`
- Non-time sentinels: `"DNF"`, `"DNS"`, `"DSQ"`, `""`, `None` $\rightarrow$ `pd.NaT`

---

## Memory Footprint Downcasting Benchmark

High-frequency telemetry from OpenF1 (`car_data`, `location`) produces hundreds of thousands of rows per session. Default 64-bit string/numeric columns consume substantial amounts of RAM.

PitStat's default downcasting (`downcast=True`) optimizes numeric widths and converts low-cardinality strings to `category` dtypes:

```python
import pitstat

# Fetch full-session telemetry
telemetry_df = pitstat.get_data(
    "car_data",
    params={"session_key": 9158, "driver_number": 1},
    api="openf1"
)

# Benchmark memory consumption
print(telemetry_df.info(memory_usage="deep"))
```

### Benchmark Comparison (100,000 telemetry rows):
- **Raw Object DataFrame**: `~63.3 MB`
- **PitStat Typed & Downcast DataFrame**: `~4.3 MB`
- **RAM Savings**: **93.2% reduction**

---

## Configuration & Control Parameters

Schema normalization is configured via keyword arguments in `get_data`:

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `convert_dtypes` | `bool` | `True` | Master toggle. If `True`, infers and applies canonical dtypes. If `False`, returns raw uncast strings. |
| `downcast` | `bool` | `True` | When `True`, downcasts numbers (`float32`, `Int32`) and enables `category` dtypes for RAM reduction. |
| `parse_timedeltas` | `bool` | `True` | When `True`, converts lap and sector duration columns into `pd.Timedelta`. |

### Example 1: Opt-Out for Raw Inspection

If you need verbatim wire-format string representations:

```python
# Returns raw uncast object DataFrame
raw_df = pitstat.get_data("2024/1/results", api="jolpica", convert_dtypes=False)
```

### Example 2: Retaining 64-Bit Full Precision

If your statistical model requires standard 64-bit floats without downcasting:

```python
# Preserves float64 and Int64 precision
full_precision_df = pitstat.get_data("car_data", params={"session_key": 9158}, downcast=False)
```

---

## Standalone Usage (`pitstat.apply_schema`)

You can also use PitStat's schema engine to normalize your own custom or cached DataFrames:

```python
from pitstat import apply_schema

# Apply canonical F1 dtypes to an existing DataFrame
typed_df = apply_schema(my_custom_df, downcast=True)
```
