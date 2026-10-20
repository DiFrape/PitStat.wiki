# Jolpica F1 API Guide

The **Jolpica F1 API** client provides access to over 70 years of historical Formula 1 results, World Championship standings, driver career statistics, and circuit records from 1950 to the present day.

Jolpica is the modern, community-maintained successor to the retired **Ergast Developer API**, providing drop-in compatibility with the Ergast specification and ongoing data curation.

> [!IMPORTANT]
> **Official Documentation References**:
> - **Jolpica Root Endpoint**: [https://api.jolpi.ca/ergast/f1/](https://api.jolpi.ca/ergast/f1/)
> - **Jolpica GitHub Repository**: [https://github.com/jolpica/jolpica-f1](https://github.com/jolpica/jolpica-f1)
> - **Ergast Format Specification**: [Ergast MRD Documentation](https://ergast.com/mrd/)

---

## Overview

- **Provider Selector**: `api="jolpica"`
- **Client Class**: `pitstat.api.JolpicaAPI`
- **Base Endpoint URL**: `https://api.jolpi.ca/ergast/f1/`
- **Automatic Extension Handling**: PitStat automatically appends the `.json` extension if omitted, allowing clean endpoints like `"2024/results"` instead of `"2024/results.json"`.

---

## Endpoint Patterns

Jolpica uses hierarchical, resource-based URL routing:

| Endpoint Pattern | Description | Example Target |
| :--- | :--- | :--- |
| `seasons` | List of all Formula 1 World Championship seasons. | `pitstat.get_data("seasons", api="jolpica")` |
| `{season}` / `current` | Race calendar and schedule for a specific season. | `pitstat.get_data("2024", api="jolpica")` |
| `{season}/{round}/results` | Race classification and finish status for a specific round. | `pitstat.get_data("2024/1/results", api="jolpica")` |
| `{season}/results` | All race results across a full season. | `pitstat.get_data("2023/results", params={"limit": 500}, api="jolpica")` |
| `current/last/results` | Results of the most recently completed Grand Prix. | `pitstat.get_data("current/last/results", api="jolpica")` |
| `{season}/{round}/qualifying` | Official qualifying classification (Q1, Q2, Q3 times). | `pitstat.get_data("2024/8/qualifying", api="jolpica")` |
| `{season}/{round}/sprint` | Sprint race classification and points. | `pitstat.get_data("2024/5/sprint", api="jolpica")` |
| `{season}/driverStandings` | Drivers' Championship standings after a round or season. | `pitstat.get_data("2024/driverStandings", api="jolpica")` |
| `{season}/constructorStandings` | Constructors' Championship standings. | `pitstat.get_data("2024/constructorStandings", api="jolpica")` |
| `circuits` / `drivers` / `constructors` | Master lists of circuits, drivers, or constructor entities. | `pitstat.get_data("circuits", api="jolpica")` |
| `circuits/{circuitId}/races` | All historical races held at a specific circuit. | `pitstat.get_data("circuits/monza/races", api="jolpica")` |
| `drivers/{driverId}/results` | Career race results for an individual driver. | `pitstat.get_data("drivers/alonso/results", api="jolpica")` |

---

## Query Parameters & Pagination

Jolpica adheres to standard Ergast pagination:

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `limit` | `int` | `30` | The number of records to return per page (max up to 100 or 1000 depending on entity). |
| `offset` | `int` | `0` | The zero-based index of the first record to return. |

### Pagination Example

```python
import pitstat

# Fetch 100 driver records starting at index 100
df_drivers = pitstat.get_data(
    "drivers",
    params={"limit": 100, "offset": 100},
    api="jolpica"
)
```

---

## Automated Data Normalization

PitStat's `JolpicaAPI` automatically transforms Ergast's deeply nested `MRData` response format into flat, analysis-ready `pandas.DataFrame` tables:
- **Race Results**: Automatically unrolls nested `Results`, `QualifyingResults`, and `SprintResults`, injecting race-level metadata (`season`, `round`, `raceName`, `date`, `circuitId`, `circuitName`, `locality`, `country`) into every row.
- **Standings**: Unrolls `DriverStandings` and `ConstructorStandings`, including driver and team attributes alongside position and points.

---

## Usage Examples

### Example 1: Historical Race Classification

Fetch the official race results for round 1 of the 2024 season (Bahrain GP):

```python
import pitstat

df = pitstat.get_data("2024/1/results", api="jolpica")

# Display top finishers
print(df[[
    "position",
    "number",
    "Driver.givenName",
    "Driver.familyName",
    "Constructor.name",
    "laps",
    "status",
    "points"
]].head(10))
```

### Example 2: Drivers' Championship Standings

Retrieve the championship standings at the conclusion of a season:

```python
import pitstat

df_standings = pitstat.get_data("2023/driverStandings", api="jolpica")

print(df_standings[[
    "position",
    "points",
    "wins",
    "Driver.familyName",
    "Constructors"
]])
```

### Example 3: Qualifying Lap Times Breakdown (Q1, Q2, Q3)

Inspect qualifying elimination times for Monaco 2024:

```python
import pitstat

df_qualy = pitstat.get_data("2024/8/qualifying", api="jolpica")

print(df_qualy[[
    "position",
    "Driver.code",
    "Constructor.name",
    "Q1",
    "Q2",
    "Q3"
]].head(10))
```

### Example 4: Historical Circuit Record Analysis

Analyze historical winners and events held at Silverstone:

```python
import pitstat

df_silverstone = pitstat.get_data(
    "circuits/silverstone/results",
    params={"limit": 100},
    api="jolpica"
)

# Filter for winners only (position 1)
winners = df_silverstone[df_silverstone["position"] == "1"]
print(winners[["season", "raceName", "Driver.familyName", "Constructor.name"]].tail(10))
```

---

## Detailed Payload Reference

For comprehensive field definitions (such as standard `status` codes, `FastestLap` rank, and `time` deltas), visit the [Jolpica Documentation](https://api.jolpi.ca/ergast/f1/) and [Ergast MRD Specification](https://ergast.com/mrd/).
