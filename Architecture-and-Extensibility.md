# Architecture & Extensibility

PitStat is engineered according to the **Open/Closed Principle**: the library is open for extension with new motorsport data providers, but closed for modification of existing client cores.

---

## Object-Oriented Design

```
                     ┌──────────────────┐
                     │     BaseAPI      │  (Abstract Base Class)
                     │ - _build_url()   │
                     │ - _fetch_json()  │
                     │ - get_data() [A] │
                     └────────┬─────────┘
                              │
          ┌───────────────────┼───────────────────┬───────────────────┐
          │                   │                   │                   │
┌─────────▼────────┐ ┌────────▼────────┐ ┌────────▼────────┐ ┌────────▼────────┐
│    OpenF1API     │ │   JolpicaAPI    │ │    F1APIDev     │ │  F1ConnectAPI   │
│  (api.openf1.org)│ │ (api.jolpi.ca)  │ │  (f1api.dev)    │ │(f1connectapi...)│
└──────────────────┘ └─────────────────┘ └─────────────────┘ └─────────────────┘
```

### 1. `BaseAPI` (`pitstat.api.BaseAPI`)

The abstract base class centralizes:
- **HTTP Transport**: Standardized GET requests using Python standard library `urllib.request`.
- **Integrated SQLite Caching**: Transparent response caching in `.cache/pitstat.sqlite` via `CacheManager` inside `_fetch_json`, supporting `refresh`, `cache`, `ttl`, and `permanent` options.
- **Headers & Identity**: Standard `User-Agent: Formula1-Data-Client/1.0` header to prevent request throttling.
- **Configurable Timeout**: Default 15 seconds, customizable per client instance.
- **URL Construction**: Handles slash stripping and query string formatting (`urlencode`).
- **Standardized Exceptions**:
  - `F1RequestError`: Network errors, DNS resolution failures, and HTTP status errors.
  - `F1DataParseError`: JSON decoding errors or malformed payloads.
- **Automated Schema Normalization**: Standardized `get_data` contract supporting `convert_dtypes=True`, `downcast=True`, and `parse_timedeltas=True`.

### 2. `F1APIManager` (`pitstat.api.F1APIManager`)

Acts as a Facade coordinating client instances:
- Provides a unified `get_data(endpoint, params=None, api="openf1", convert_dtypes=True, downcast=True, parse_timedeltas=True, refresh=False, cache=True, ttl=None, permanent=None)` signature.
- Initializes and manages a shared singleton `CacheManager` instance across all registered child clients.
- Exposes `clear_cache(season=None, provider=None)` for selective or global cache eviction.
- Maintains a registry of active concrete providers (`openf1`, `jolpica`, `f1apidev`, `f1connect`), accessible via `get_client(name)`.
- Implements an intelligent routing mechanism for `api="f1api"`: endpoints matching search or current round status are dispatched to `F1APIDev`, while detailed session queries (`fp1`, `qualy`, `race`) are automatically delegated to `F1ConnectAPI`.

---

## Extending PitStat with Custom Providers

You can integrate any custom or internal API (e.g. Ergast local mirrors, telemetry servers, or custom analytics backends) by subclassing `BaseAPI` and registering the new client.

### Step-by-Step Tutorial

#### 1. Subclass `BaseAPI` and Implement `get_data`

```python
from typing import Any, Dict, Optional, Union
import pandas as pd
from pitstat.api import BaseAPI

class FastF1CustomAPI(BaseAPI):
    """Custom API client for an internal F1 telemetry server."""

    def __init__(self, base_url: str = "https://my-custom-f1.internal/api/"):
        super().__init__(base_url=base_url, timeout=20)

    def get_data(
        self,
        endpoint: str,
        params: Optional[Union[Dict[str, Any], str]] = None,
    ) -> pd.DataFrame:
        url = self._build_url(endpoint, params)
        raw_json = self._fetch_json(url)

        # Custom normalization logic
        if not raw_json:
            return pd.DataFrame()
        return pd.json_normalize(raw_json.get("data", raw_json))
```

#### 2. Register Client with the Manager

Register the client instance with `pitstat.default_manager`:

```python
import pitstat

custom_client = FastF1CustomAPI()
pitstat.default_manager.register_client("myf1", custom_client)
```

#### 3. Query via the Unified Facade

```python
# The custom provider is now accessible via the standard get_data interface
df = pitstat.get_data("telemetry/summary", params={"session": 123}, api="myf1")
print(df)
```

---

## Direct Client Instantiation vs Unified Facade

| Approach | When to Use |
| :--- | :--- |
| **`pitstat.get_data(...)`** | Quick scripts, Jupyter notebooks, general data exploration where switching between providers with a single keyword argument is convenient. |
| **`Concrete Client Classes`** (`OpenF1API(...)`, `JolpicaAPI(...)`) | Production pipelines requiring custom timeouts, custom headers, or strict dependency decoupling. |
