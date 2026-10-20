# F1Connect API Guide

The **F1Connect API** client provides granular session-level results covering every stage of a Grand Prix weekend: Free Practice sessions (FP1, FP2, FP3), Qualifying, Sprint Shootout/Race, and the main Grand Prix, as well as driver profiles and team lineups.

> [!IMPORTANT]
> **Official Documentation Reference**:
> For the complete endpoint reference and underlying JSON structure, visit the [F1Connect Official Documentation](https://f1connectapi.vercel.app/).

---

## Overview

- **Provider Selector**: `api="f1connect"` (or automatically through `api="f1api"`)
- **Client Class**: `pitstat.api.F1ConnectAPI`
- **Base Endpoint URL**: `https://f1connectapi.vercel.app/api/`
- **Prefix Handling**: The client automatically strips leading `api/` if passed in the endpoint path.

---

## Available Endpoints

### 1. Granular Weekend Sessions

Fetch session-by-session classification and lap times by season and round, or for the last concluded Grand Prix:

| Endpoint Pattern | Description |
| :--- | :--- |
| `{season}/{round}/fp1` | Free Practice 1 classification and times. |
| `{season}/{round}/fp2` | Free Practice 2 classification and times. |
| `{season}/{round}/fp3` | Free Practice 3 classification and times. |
| `{season}/{round}/qualy` | Qualifying classification (Q1, Q2, Q3 times and grid positions). |
| `{season}/{round}/sprint/race` | Sprint race final classification and points. |
| `{season}/{round}/sprint/qualy` | Sprint Qualifying / Shootout classification. |
| `{season}/{round}/race` | Main Grand Prix race classification and status. |
| `current/last/{session}` | Equivalent session for the most recent completed Grand Prix (e.g., `current/last/qualy`). |

### 2. Teams & Driver Lineups

| Endpoint Pattern | Description |
| :--- | :--- |
| `current/teams/{teamId}/drivers` | Driver lineup for a specific team in the current season (e.g., `current/teams/ferrari/drivers`). |
| `{season}/teams/{teamId}/drivers` | Historical driver roster for a team in a specific year. |
| `current/drivers` / `{season}/drivers` | All registered drivers for a season. |
| `drivers/{driverId}` | General biographical and career information for a driver. |
| `current/drivers/{driverId}` | Current season performance and results for a driver. |
| `{season}/drivers/{driverId}` | Historical season results for a specific driver. |
| `teams` / `teams/{teamId}` | Master list or specific team metadata. |

### 3. Calendars, Standings & Circuits

| Endpoint Pattern | Description |
| :--- | :--- |
| `current` / `{season}` | Full race calendar and scheduled session timings. |
| `seasons` | Available seasons index in the database. |
| `current/drivers-championship` | Live Drivers' Championship standings. |
| `{season}/drivers-championship` | Final Drivers' Championship standings for a past year. |
| `{season}/constructors-championship` | Constructors' Championship standings for a past year. |
| `circuits` / `circuits/{circuitId}` | List of circuits or specific venue metadata. |

---

## Automated Data Enrichment

When querying session results (FP1-3, Qualy, Sprint, Race), PitStat's `F1ConnectAPI` automatically unpacks nested results and enriches every row with session-level metadata:
- `season`
- `raceId`
- `raceName`
- `round`
- `date`

When querying driver season endpoints, rows are automatically enriched with driver metadata (`driver.driverId`, `driver.name`, `driver.surname`).

---

## Usage Examples

### Example 1: Qualifying Session Breakdown

Fetch qualifying results and times for round 1 of the 2024 season:

```python
import pitstat

df_qualy = pitstat.get_data("2024/1/qualy", api="f1connect")

print(df_qualy[[
    "raceName",
    "gridPosition",
    "driver.name",
    "driver.surname",
    "team.teamName",
    "q1",
    "q2",
    "q3"
]].head(10))
```

### Example 2: Free Practice Lap Times

Inspect classification and fastest laps from Free Practice 2:

```python
import pitstat

df_fp2 = pitstat.get_data("2024/1/fp2", api="f1connect")

print(df_fp2[[
    "raceName",
    "fp2Id",
    "driver.name",
    "driver.surname",
    "team.teamName",
    "time"
]].head(10))
```

### Example 3: Inspecting a Team's Driver Lineup

Retrieve the drivers competing for a specific constructor:

```python
import pitstat

df_ferrari_drivers = pitstat.get_data(
    "current/teams/ferrari/drivers",
    api="f1connect"
)

print(df_ferrari_drivers[["driver.driverId", "driver.name", "driver.surname", "driver.number", "driver.nationality"]])
```

### Example 4: Single Driver Season Performance

Analyze an individual driver's race results throughout a championship season:

```python
import pitstat

df_driver = pitstat.get_data("2024/drivers/norris", api="f1connect")

print(df_driver[[
    "driver.name",
    "driver.surname",
    "race.round",
    "result.finishingPosition",
    "result.pointsObtained",
    "result.retired"
]].head(10))
```

---

## Detailed Payload Reference

For complete request schemas, circuit attributes, and response codes, refer to the [F1Connect Official Documentation](https://f1connectapi.vercel.app/).
