[Home](Home) / Endpoint reference

# Endpoint reference

> All endpoints under `/v1` at a glance.

All endpoints are under `/v1`. Interactive documentation: `/v1/docs`.

| Endpoint | Purpose | Status |
| --- | --- | --- |
| `GET /v1/health` | Service status. No authentication needed. | Live |
| `GET /v1/neo/approaches` | Near-Earth object close approaches | Live |
| `GET /v1/solar/daily` | Daily irradiance and temperature | Live |
| `GET /v1/solar/monthly` | Monthly irradiance summary and yield | Live |
| `POST /v1/alerts` | Create a webhook alert | Live |
| `GET /v1/alerts` | List your alerts | Live |
| `DELETE /v1/alerts/{id}` | Delete an alert | Live |
| Recurring solar reports | Monthly summaries delivered to you | Next |
| Additional datasets | See [Future data sources](Future-data-sources) | Planned |

## `GET /v1/neo/approaches`

Filter by date range, maximum distance, size class and `closer_than_moon`. Returns `count`, `data`, `next_cursor` and `source`.

Key fields: `designation`, `approach_time`, `distance_au`, `distance_km`, `distance_lunar`, `velocity_kms`, `abs_magnitude`, `closer_than_moon`, `proximity_class`, `diameter_km_min`, `diameter_km_max`, `size_class`.

## `GET /v1/solar/daily`

Takes a latitude, longitude and date range. Returns the grid cell used and, per day, irradiance, temperature and a `quality` flag.

## `GET /v1/solar/monthly`

Takes a latitude and longitude. Returns monthly mean irradiance, missing days, a rough specific yield and the difference from climatology.

## Alerts

See [Alerts and webhooks](Alerts-and-webhooks).

## Conventions

- Times are ISO 8601 in UTC.
- Missing values are `null`.
- Lists use cursor paging: pass `next_cursor` back to get the next page.
- Every response names its data source.
