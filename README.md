# Groundwater Monitor

Single-file web viewer for a groundwater and mine-pool monitoring network. It reads Geokon vibrating-wire piezometer data from the Geokon cloud API (`data.geokon.com`). You enter your API token once; it is stored only in your browser.

**Version 7.6.3 (2026-12-24)** — designed for phones; on larger screens a site map is added.

## Using the charts
- **Phone:** touch a chart and slide sideways to read values; swipe up or down to scroll the page as usual. Pinch to zoom in time, and double-tap or press **Reset zoom** to go back.
- **Mouse:** hover for values, drag to zoom, double-click to reset.
- Charts run to the present, so a gap at the right edge means the logger has not reported.
- Water-level charts switch between **Elevation**, **Depth** (below the top of casing) and **Change** (since the start of the range; the default). All charts default to the last 90 days.
- **Rain** adds daily precipitation to the water-level and streamflow charts; days the weather station did not report are hatched.
- The status pill at the top shows the last update time; tap it to refresh. Data also refresh every 10 minutes.

## What it shows
- **Overview:** the mine pool level and how far it is below its alert level, each well's latest reading with a 7-day sparkline, and one chart of all wells (elevation, depth to water, or change).
- **Wells:** the full record for each monitoring well, across every logger it has used, with logger battery and logger temperature charts.
- **Archived:** decommissioned monitoring locations and their historical records.
- **LoRa cellular gateway:** status, battery and temperature, plus a table of the loggers it relays: latest reading, battery level (good, marginal, poor or dead) and logger temperature.
- **Barometer:** station pressure (kPa, mbar or inHg), 24-hour change and temperature from the on-site barometer used to correct every well.
- **Weather station:** daily precipitation and the year-to-date total, as bars or a calendar. Days the station did not report are hatched as "No data" (never shown as zero), and the panel is marked when the last daily total is more than 24 hours old.
- **Stream gauge:** discharge from a nearby USGS gauge.
- **CSV export:** UTC and Pacific timestamps, with QA flags. There is also a separate export of manual readings and their residuals.

## How water levels are calculated
Geokon 4500 manual, Eq. 2 and Eq. 5:

```
P (kPa) = A·(R² − R₀²) + B·(R − R₀) + K·(T − T₀) − (S − S₀)
elevation (ft NAVD88) = sensor elevation + P × 0.334553
```

- R is the reading in digits (Hz²/1000) and T is the sensor thermistor temperature.
- S is the site barometric pressure; S₀ is the pressure when the zero reading R₀ was taken.
- Calibration factors were checked against Geokon's cloud configuration.
- Each zero reading applies until the next one.
- **Sensor elevations are anchored to manual water levels** (top of inner casing − depth to water − water above the sensor).
- **Barometric compensation** uses an on-site barometer, calibrated against a nearby airport weather station's pressure.
  - When no barometer reading is available, a long-term mean is used and the reading is flagged.

## QA flags
| Flag | Meaning |
|---|---|
| `qa` | Inside a documented field-activity window (e.g. sensor removed for zeroing); excluded from charts |
| `out-of-water` | Computed head below −1 ft; excluded |
| `temp-anomaly` | Temperature more than 3 °C from the deployment median (sensor likely in air); excluded |
| `no-baro` | No site barometer reading within 3 h; mean pressure used |
| `over-range` | Load above the sensor's rated pressure |
| `near-sensor` | Water within ~0.6 ft of the sensor; the elevation is an upper bound |
| `temp-filled` | Temperature missing; the nearest value was used |

## Updating calibration
All well, logger, calibration, manual-reading and QA-window data live in the `WELLS` array near the top of the script in `index.html`. Add a new entry to `calibrations` (with its `from` time) after each field zero, and a new entry to `manual` for each water-level check.

## API token
`EMBEDDED_API_TOKEN` in `index.html` must stay empty. **Never commit a token to this repository.**

*Provisional data — subject to revision.*
