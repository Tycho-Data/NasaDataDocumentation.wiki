[Home](Home) / What we can do today

# What we can do today

> Everything the API does right now.

## Near-Earth objects

- Close approaches of asteroids and comets, filterable by date, distance, size class and whether they pass closer than the Moon.
- Distances in AU, kilometres and lunar distances, together.
- Derived size estimates (minimum and maximum diameter) and a size class.
- A proximity class that tells you at a glance how close an approach is.
- Cursor paging for large result sets.

## Sun and solar energy

- **Daily:** irradiance and temperature for any location, snapped to a grid cell, with a quality flag per day.
- **Monthly:** mean irradiance, the number of missing days, a rough specific yield (kWh per kWp), and the difference from the long-term climatology.
- Missing days are flagged instead of quietly distorting averages.

## Alerts

- Create webhook alerts for close approaches that match your criteria.
- Signed deliveries so you can verify they come from us.
- List and delete your subscriptions through the API.

See [Alerts and webhooks](Alerts-and-webhooks).

## Documentation

Interactive documentation is served at `/v1/docs`, with three example calls for every endpoint.

## What we do not do (yet)

- We do not provide real-time streams. Data refreshes on a schedule.
- We do not provide an official impact risk assessment. Derived fields are convenience calculations.
- We do not yet cover planetary ephemerides, space weather or exoplanets. See [Future data sources](Future-data-sources).
