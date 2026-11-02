[Home](Home) / What cleaned means

# What cleaned means

> What we change in raw data, and why.

Raw public APIs are accurate but inconvenient. This is what we do to make them pleasant.

| Problem in the raw data | What Tycho Data does |
| --- | --- |
| Distances in a single unit | Returns AU, kilometres and lunar distances together |
| Mixed or unclear time formats | ISO 8601, UTC, everywhere |
| Duplicate records and untidy designations | Trims designations and de-duplicates approaches |
| Fill values such as `-999` for missing data | Converts them to `null` and flags the day as `missing` |
| Arbitrary coordinates | Snaps to the 0.5 degree grid cell and returns the cell with the data |
| Inconsistent paging | Opaque cursors that work the same on every list endpoint |
| Slow or unavailable upstream | Caching and scheduled ingestion |
| Values you have to calculate yourself | Documented, repeatable derived fields |

## Derived fields

### Proximity class
Classifies an approach by distance, from "closer than the Moon" to "within 10 lunar distances" and beyond.

### Size class and diameter range
Estimated from absolute magnitude H using

`D = 1329 / sqrt(albedo) * 10^(-H/5)` kilometres

with albedo 0.25 for the minimum and 0.05 for the maximum. These are convenience estimates, not measurements.

### Specific yield
A rough monthly estimate of kWh per kWp from irradiance. It is a screening number, not a design calculation.

### Difference from climatology
Compares a month's mean irradiance to the long-term average for the same grid cell.

## Quality flag

Each solar day carries a flag so you can decide how much to trust it, and monthly values report how many days were missing.
