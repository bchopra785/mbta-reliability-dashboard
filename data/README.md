# Data

All data comes from the [MBTA Open Data Portal](https://mbta-massdot.opendata.arcgis.com/).
Run the scripts in `scripts/` from the project root to regenerate the prepared files.

## Source files

* `delayData.csv`: [MBTA Heavy Rail Excess Trip Time](https://mbta-massdot.opendata.arcgis.com/datasets/mbta-heavy-rail-excess-trip-time/about),
  one row per service date and route, with estimated passengers and
  passenger-weighted trip, travel (in-train), and wait times, each with a
  benchmark (`bl`) version.
* `mbtaMonthlyRidershipByModeLine.csv`: [MBTA Monthly Ridership By Mode and Line](https://mbta-massdot.opendata.arcgis.com/datasets/2048258a18354256a650d41f8fe4532c_0/about),
  split into weekday, Saturday, and Sunday day types.

## Prepared files

* `monthlyExcessComponents.csv` (View A) is written by
  `scripts/prepare_monthly_excess.py`. It sums `delayData.csv` by subway line
  and month. `date` is the first day of the month, and the other columns are
  sums of estimated passengers and the weighted trip, travel, and wait time
  components. To get a passenger-weighted excess average over any date range,
  sum the actual and benchmark components across the selected months, subtract
  benchmark from actual, and divide by the summed `est_pax`.
* `monthlyExcessTripTime.csv` (View B) is written by the same script. For each
  line and month, `excess_minutes` is
  `(weighted_trip_time - weighted_bl_trip_time) / est_pax`.
* `ridershipRecovery.csv` (View C) is written by
  `scripts/prepare_ridership_recovery.py`. For each line and month, it divides
  total ridership by total service days across all three day types to get
  average daily ridership, then divides by the same calendar month in 2019.