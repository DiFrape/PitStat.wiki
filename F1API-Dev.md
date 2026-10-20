# F1API.dev Guide

The **F1API.dev** client provides lightweight and fast REST endpoints for driver, team, and circuit search, current season race schedules, and live Constructors' Championship standings.

> [!IMPORTANT]
> **Official Documentation Reference**:
> For the complete API reference and response schemas, refer directly to [F1API.dev](https://f1api.dev/).

---

## Overview

- **Provider Selector**: `api="f1api"` (automatically routed) or explicitly `api="f1apidev"`
- **Client Class**: `pitstat.api.F1APIDev`
- **Base Endpoint URL**: `https://f1api.dev/api/`
- **Prefix Handling**: The client automatically strips leading `api/` if passed in the endpoint string (e.g. `api/current/next` and `current/next` both work seamlessly).

---

## Available Endpoints & Rules

| Endpoint Pattern | Description | Required / Optional Parameters |
| :--- | :--- | :--- |
| `drivers/search` | Search active or historical drivers by name. | `params={"q": "Hamilton"}` |
| `teams/search` | Search constructors and teams by keyword. | `params={"q": "Ferrari"}` |
| `circuits/search` | Search circuits by circuit name or city. | `params={"q": "Monza"}` |
| `current/last` | Quick details of the most recently concluded Grand Prix. | None |
| `current/next` | Details, dates, and schedule of the next upcoming race. | None |
| `current/constructors-championship` | Current season Constructors' Championship standings. | None |
| `current/teams` | Roster of registered teams in the current season. | None |
| `{season}/{round}` | Specific race information by year and round index (e.g., `2024/1`). | None |

---

## Automatic Extraction & Normalization

F1API.dev wraps response data inside top-level keys like `"drivers"`, `"teams"`, `"circuits"`, `"race"`, or `"constructors_championship"`. 

PitStat inspects the endpoint and response structure to automatically extract the relevant data entity, returning a normalized `pandas.DataFrame` directly.

---

## Usage Examples

### Example 1: Searching for Drivers by Name

Perform an instant search for drivers matching a query:

```python
import pitstat

df_drivers = pitstat.get_data(
    "drivers/search",
    params={"q": "Hamilton"},
    api="f1api"
)

print(df_drivers[["driverId", "name", "surname", "nationality", "birthday"]])
```

### Example 2: Tracking the Next and Last Race

Quickly inspect the next race on the calendar or the last concluded round:

```python
import pitstat

# Next upcoming Grand Prix
df_next = pitstat.get_data("current/next", api="f1api")
print("Next Race:")
print(df_next[["raceName", "circuit.circuitName", "schedule.race.date", "round"]])

# Last completed Grand Prix
df_last = pitstat.get_data("current/last", api="f1api")
print("\nLast Race:")
print(df_last[["raceName", "circuit.circuitName", "schedule.race.date", "round"]])
```

### Example 3: Searching Circuits

Look up circuit metadata by country or name:

```python
import pitstat

df_circuits = pitstat.get_data(
    "circuits/search",
    params={"q": "Spa"},
    api="f1api"
)

print(df_circuits[["circuitId", "circuitName", "country", "city"]])
```

### Example 4: Current Constructors' Championship Standings

Retrieve team points and rankings for the active season:

```python
import pitstat

df_standings = pitstat.get_data("current/constructors-championship", api="f1api")

print(df_standings[["position", "team.teamName", "points", "wins"]])
```

---

## Detailed Payload Reference

For full details on response structures and server rate limits, consult the [F1API.dev Official Documentation](https://f1api.dev/).
