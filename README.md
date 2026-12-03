# The Hidden Cost of MBTA Delays

Live website: https://bchopra785.github.io/mbta-reliability-dashboard/

Project Team 5 for COSI 116A Fall 2026 (Prof. Dylan Cashman, Brandeis University):
Anjali Amin, Bhoomika Chopra, Briyant Boakye Frimpong, and Jaile Estell.

The dashboard uses three linked D3 views to explore MBTA subway reliability and
ridership recovery on the Red, Orange, and Blue Lines from January 2022 to
August 2026:

* **View A** ranks the lines by passenger-weighted excess trip time and splits
  each bar into in-train and out-of-train (waiting) time.
* **View B** shows monthly excess trip time for each line.
* **View C** shows monthly ridership as a percent of the same month in 2019.

## Running the dashboard locally

1. Clone the repository and open a terminal in the project folder.
1. Start a local web server (the charts load CSV files, so opening
   `index.html` directly from disk won't work):
    * `python3 -m http.server 8000` (or `python -m http.server 8000` / `py -m http.server 8000`)
1. Open http://localhost:8000 in Chrome or Firefox.

If port 8000 is already in use, pick another port, such as 8001.

## Using the dashboard

* **Select a line** with the buttons at the top or by clicking a bar in View A.
  The line is highlighted in every view and the others fade.
* **Select a date range** by dragging across months in View B. View A
  recalculates for those months, dashed outlines show each line's all-months
  total, and View C shades the same months.
* **Hover** over any bar, line, or point for exact values.
* **Reset View** clears the selected line and date range.

## Regenerating the data

The data comes from the MBTA Open Data Portal. Both scripts use only the Python
standard library. Run them from the project root:

```sh
python3 scripts/prepare_monthly_excess.py
python3 scripts/prepare_ridership_recovery.py
```

* `prepare_monthly_excess.py` reads `data/delayData.csv` (MBTA Heavy Rail Excess
  Trip Time) and writes `data/monthlyExcessComponents.csv` (View A) and
  `data/monthlyExcessTripTime.csv` (View B).
* `prepare_ridership_recovery.py` reads
  `data/mbtaMonthlyRidershipByModeLine.csv` (MBTA Monthly Ridership By Mode and
  Line) and writes `data/ridershipRecovery.csv` (View C).

See `data/README.md` for how each file is calculated.

## Repository layout

* `index.html` contains the dashboard and the project write-up.
* `css/style.css` contains shared styles, including the MBTA line colors used by
  every chart. `css/barchart.css`, `css/reliability.css`, and
  `css/ridership.css` style the individual views.
* `js/dashboard.js` holds the shared selection state (line and date range) and
  tells each chart to update. `js/barchart.js`, `js/reliability.js`, and
  `js/ridership.js` draw Views A, B, and C.
* `data` contains the source and prepared CSV files.
* `scripts` contains the data preparation scripts.
* `files` contains the demo video.
* `images` contains the dashboard screenshot and design sketches.
* `lib` contains D3 v7.
* `favicons` contains the course favicons.