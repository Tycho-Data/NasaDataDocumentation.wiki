[Home](Home) / Examples

# Examples

> Copy-ready requests and responses.

Sample values are for illustration.

## Close approaches within 0.05 AU in November 2026

```
GET /v1/neo/approaches?date_from=2026-11-01&date_to=2026-11-30&max_distance_au=0.05&limit=1
```

```json
{
  "count": 1,
  "data": [
    {
      "designation": "2024 AB",
      "approach_time": "2026-11-05T12:00Z",
      "distance_au": 0.01,
      "distance_km": 1495978.7,
      "distance_lunar": 3.892,
      "velocity_kms": 7.5,
      "closer_than_moon": false,
      "proximity_class": "within_10_ld",
      "diameter_km_min": 0.1011,
      "diameter_km_max": 0.226,
      "size_class": "medium"
    }
  ],
  "source": "NASA/JPL SBDB Close-Approach Data API"
}
```

## Only approaches closer than the Moon

```
GET /v1/neo/approaches?closer_than_moon=true
```

## Monthly solar summary for a location

```
GET /v1/solar/monthly?lat=52.52&lon=13.40
```

Returns monthly mean irradiance, missing days, a rough specific yield and the difference from the long-term climatology, plus the grid cell used.

## Daily solar data

```
GET /v1/solar/daily?lat=52.52&lon=13.40&date_from=2026-10-01&date_to=2026-10-31
```

Days with no upstream data come back with `null` values and a `missing` quality flag.

## Create an alert

```
POST /v1/alerts
```

See [Alerts and webhooks](Alerts-and-webhooks) for the payload and how to verify deliveries.
