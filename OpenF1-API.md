# OpenF1 API Guide

The **OpenF1** API client provides access to high-frequency Formula 1 telemetry, timing data, car physics, weather readings, and race events sourced from Formula 1 live timing.

> [!IMPORTANT]
> **Official Documentation Reference**:
> For the comprehensive, real-time payload specifications, column definitions, and response schemas, refer directly to the [OpenF1 Official Documentation](https://openf1.org/).

---

## Overview

- **Default Provider**: In PitStat, `api="openf1"` is the default provider for `pitstat.get_data(...)`.
- **Client Class**: `pitstat.api.OpenF1API`
- **Base Endpoint URL**: `https://api.openf1.org/v1/`
- **Data Format**: Flat and nested JSON converted into structured `pandas.DataFrame`.

---

## Available Endpoints

| Endpoint | Description | Primary Identifiers & Filters |
| :--- | :--- | :--- |
| `sessions` | Session metadata (FP1, FP2, FP3, Qualy, Sprint, Race). | `session_key`, `meeting_key`, `year`, `country_name` |
| `meetings` | Grand Prix and testing weekend metadata. | `meeting_key`, `year`, `country_code`, `circuit_key` |
| `drivers` | Driver metadata for a specific session (numbers, teams, colors). | `driver_number`, `session_key`, `meeting_key` |
| `car_data` | High-frequency telemetry (speed, RPM, gear, throttle, brake, DRS). | `driver_number`, `session_key`, `date` |
| `location` | 3D track positions (X, Y, Z coordinates) over time. | `driver_number`, `session_key`, `date` |
| `laps` | Lap times, sector times (1, 2, 3), speed traps, pit-out flags. | `driver_number`, `session_key`, `lap_number` |
| `intervals` | Gap to leader and interval to car ahead during sessions. | `driver_number`, `session_key`, `date` |
| `pit` | Pit stop records, lane transit durations, and stop times. | `driver_number`, `session_key`, `lap_number` |
| `position` | Driver track position progression during a session. | `driver_number`, `session_key`, `date` |
| `stints` | Tyre stint breakdown (compound, tyre age, start/end lap). | `driver_number`, `session_key`, `stint_number` |
| `team_radio` | Broadcast team radio clips (audio URLs and timestamps). | `driver_number`, `session_key`, `date` |
| `weather` | Ambient/track temperature, humidity, wind, and rainfall. | `session_key`, `date` |
| `race_control` | Flag status, safety car deployments, investigations. | `session_key`, `flag`, `driver_number`, `category` |

---

## Parameters & Filtering Syntax

OpenF1 allows standard equality matching as well as inequality filters (`>`, `>=`, `<`, `<=`).

### 1. Equality Matching via Dictionary

When filtering by fixed values (e.g. `session_key`, `driver_number`, `year`), pass a Python dictionary:

```python
params = {
    "session_key": 9158,
    "driver_number": 1
}
```

### 2. Comparison Operators via Raw Query String

OpenF1 supports filtering parameters with comparison operators (e.g., `date>=2024-03-02T15:00:00`, `speed>=310`, `lap_number<=10`). Since standard dictionary keys cannot include operator symbols, pass them as a query string:

```python
# Query telemetry when speed exceeds 315 km/h
params = "session_key=9158&driver_number=1&speed>=315"
```

---

## Usage Examples

### Example 1: Finding Session Keys for a Grand Prix

`session_key` is the fundamental foreign key for most telemetry queries in OpenF1. Find the sessions for a given year and country:

```python
import pitstat

# Fetch all 2024 Italian Grand Prix sessions (Monza)
sessions_df = pitstat.get_data(
    "sessions",
    params={"year": 2024, "country_name": "Italy"},
    api="openf1"
)

# Inspect available sessions
print(sessions_df[["session_key", "session_name", "date_start", "circuit_short_name"]])
```

### Example 2: Analyzing Driver Lap Times and Sectors

Fetch lap-by-lap timing and sector breakdown for a driver in a specific race session:

```python
import pitstat

# Query laps for Charles Leclerc (driver 16) in Monza 2024 (session_key 9590)
laps_df = pitstat.get_data(
    "laps",
    params={"session_key": 9590, "driver_number": 16},
    api="openf1"
)

# Filter out pit in/out laps for valid lap time analysis
clean_laps = laps_df[laps_df["is_pit_out_lap"] == False]

print(clean_laps[[
    "lap_number",
    "lap_duration",
    "duration_sector_1",
    "duration_sector_2",
    "duration_sector_3",
    "st_speed"
]].head(10))
```

### Example 3: Extracting High-Frequency Telemetry (`car_data`)

Fetch car sensor data (RPM, gear, throttle, brake, DRS) sampled at up to 3.7 Hz:

```python
import pitstat

# Telemetry for Max Verstappen (driver 1) during a specific timestamp window
telemetry_df = pitstat.get_data(
    "car_data",
    params="session_key=9590&driver_number=1&speed>=300",
    api="openf1"
)

print(telemetry_df[["date", "speed", "rpm", "n_gear", "throttle", "brake", "drs"]].head())
```

### Example 4: Tyre Stints & Pit Stop Strategy

Analyze tyre degradation and compound strategies across the grid:

```python
import pitstat

stints_df = pitstat.get_data(
    "stints",
    params={"session_key": 9590},
    api="openf1"
)

print(stints_df[["driver_number", "stint_number", "compound", "tyre_age_at_start", "lap_start", "lap_end"]].head(15))
```

### Example 5: Track Weather Monitoring

Monitor track surface temperature and rainfall evolution throughout the race:

```python
import pitstat

weather_df = pitstat.get_data(
    "weather",
    params={"session_key": 9590},
    api="openf1"
)

print(weather_df[["date", "track_temperature", "air_temperature", "humidity", "rainfall", "wind_speed"]].tail(10))
```

---

## Detailed Payload Reference

For exhaustive details on unit measurements (e.g. temperatures in Celsius, speed in km/h, track coordinates in tenths of millimeters), consult the [OpenF1 API Documentation](https://openf1.org/).
