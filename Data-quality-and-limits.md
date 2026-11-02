[Home](Home) / Data quality and limits

# Data quality and limits

> What the data is, and what it is not.

## Things to keep in mind

- **Derived fields are estimates.** Diameters come from absolute magnitude and an assumed albedo range. Treat them as ranges, not measurements.
- **Not an impact risk assessment.** Proximity and size classes are convenience calculations. For official assessments use the original authorities.
- **Solar values are grid-cell values.** Irradiance is for a 0.5 degree cell, not your exact roof.
- **Specific yield is a screening number.** It is a rough estimate and not a replacement for professional yield simulation.
- **Data is not real-time.** Sources publish on their own schedule and we refresh on ours. Upstream sources sometimes revise values after publishing.
- **Gaps happen.** Missing days are flagged. Averages report how many days were missing.

## How we keep quality up

- Documented formulas for every derived field.
- Automated tests on the cleaning logic.
- Quality flags on solar days.
- The source named in every response.

## Reporting a problem

If something looks wrong, open an issue with the request you made and what you expected.

## Disclaimer

> [!WARNING]
> Tycho Data is not endorsed by or affiliated with NASA. Derived fields are not an official impact risk assessment. The service is provided as is.
