# TariffCheck — US Import Tariff & HS-Code Checker API

Look up official **US Harmonized Tariff Schedule (HTS/HS) codes**, general & Column 2 duty rates, Chapter 99 special tariff notices, and estimate import duties in USD—backed live by the **US International Trade Commission (USITC)** HTS API.

- **Live API Marketplace:** https://rapidapi.com/ArnavPardeshi/api/tariffcheck-us-import-duties
- **Zero stale spreadsheets:** Queries the official USITC HTS REST API with smart 6-hour caching.

## Key Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/search?query=coffee` | Search HTS codes & duty rates by keyword or code |
| `GET` | `/v1/code/8471.30.01.00` | Look up a specific HTS code + related Chapter 99 notices |
| `GET` | `/v1/estimate?query=8471.30&value_usd=1000` | Estimate US import duty in USD |
| `GET` | `/health` | Health check & cache stats |

## Quickstart (Python)

```python
import requests

resp = requests.get(
    "https://tariffcheck-us-import-duties.p.rapidapi.com/v1/estimate",
    headers={
        "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
        "x-rapidapi-host": "tariffcheck-us-import-duties.p.rapidapi.com",
    },
    params={"query": "8471.30", "value_usd": 1000},
)
print(resp.json())
```

## Pricing

- **BASIC (Free):** 100 checks/month
- **PRO ($19/month):** 5,000 checks/month
- **ULTRA ($49/month):** 25,000 checks/month

## Disclaimer

Data is sourced live from the official USITC HTS API. Estimates exclude Section 301/232 surcharges, merchandise processing fees, and brokerage. Informational only—verify with a licensed customs broker before filing.
