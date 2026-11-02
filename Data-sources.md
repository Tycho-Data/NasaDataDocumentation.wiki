[Home](Home) / Data sources

# Data sources

> Exactly which public services we pull from.

Everything Tycho Data serves today is derived from two public NASA services. Nothing is invented: we clean, combine and serve what they publish.

| Source | What we call | What we use it for |
| --- | --- | --- |
| [NASA/JPL Small-Body Database Close-Approach Data API](https://ssd-api.jpl.nasa.gov/doc/cad.html) | `ssd-api.jpl.nasa.gov/cad.api` | Near-Earth object close approaches |
| [NASA POWER](https://power.larc.nasa.gov/), daily point data | `power.larc.nasa.gov/api/temporal/daily/point` | Daily solar irradiance and temperature |
| [NASA POWER](https://power.larc.nasa.gov/), climatology point data | `power.larc.nasa.gov/api/temporal/climatology/point` | Long-term averages used to compare a month against normal |

## How often data refreshes

| Data | Refresh |
| --- | --- |
| Close approaches | Several times a day |
| Daily solar | On request, then cached for a day |
| Climatology | Cached for 30 days, since it rarely changes |

## Attribution

NASA/JPL and NASA POWER are the original sources. Responses include a `source` field naming them. Tycho Data is not endorsed by or affiliated with NASA.

## Source licensing

NASA data is public. We still keep attribution in every response and check each future source's terms before adding it.
