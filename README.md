# Formosa Mine Groundwater Monitor

Single-file web viewer for the Formosa Mine (Douglas County, OR) groundwater and mine-pool monitoring network. It reads Geokon vibrating-wire piezometer data from the Geokon cloud API (`data.geokon.com`). You enter your API token once; it is stored only in your browser.

**Version 7.3.0 (2026-11-14)** — phone-first build. It also works on tablets and desktops, where a site map is added.

## Using the charts
- **Phone:** touch a chart and slide sideways to read values; swipe up or down to scroll the page as usual. Pinch to zoom in time, and double-tap or press **Reset zoom** to go back.
- **Mouse:** hover for values, drag to zoom, double-click to reset.
- Charts run to the present, so a gap at the right edge means the logger has not reported.
- The status pill at the top shows the last update time; tap it to refresh. Data also refresh every 10 minutes.

## What it shows
- **Overview:** the mine pool level (MW-8R) and how far it is below the 3,370 ft Silver Butte Adit alert level, each well's latest reading with a 7-day sparkline, and one chart of all wells (elevation, depth to water, or change).
- **Wells:** MW-8R (mine pool), MW-5, MW-2 and MW-4R. Each well shows its full record across every logger it has used since 2022.
- **Archived:** Formosa 1 Adit (2018 – Jun 2026) and MW-24 (Nov 2023 – Jan 2026).
- **LoRa cellular gateway:** status, battery, temperature, and the link to MW-8R.
- **Silver Butte weather station:** daily precipitation and the year-to-date total, as bars or a calendar. Days the station did not report are hatched as "No data" (never shown as zero), and the panel is marked when the last daily total is more than 24 hours old.
- **Cow Creek stream gauge:** USGS 14310000.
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
- **Sensor elevations are anchored to manual water levels** (top of inner casing − depth to water − water above the sensor). The September 2026 cable-tape lengths were not used: they exceed the cable lengths and well depths.
- **Barometric compensation** uses the site barometer on the MW-2/MW-4R logger (channel 3: 2242390 until 2025, 2317984 from 2026).
  - It was calibrated against Roseburg (KRBG) ASOS station pressure; residual ≈ 0.02 ft of water.
  - When no barometer reading is available, a long-term mean is used and the reading is flagged.

## QA flags
| Flag | Meaning |
|---|---|
| `qa` | Inside a documented field-activity window (e.g. sensor removed for zeroing); excluded from charts |
| `out-of-water` | Computed head below −1 ft; excluded |
| `temp-anomaly` | Temperature more than 3 °C from the deployment median (sensor likely in air); excluded |
| `no-baro` | No site barometer reading within 3 h; mean pressure used |
| `over-range` | Load above the sensor's rated pressure (MW-4R carries ~2× its 350 kPa rating) |
| `near-sensor` | Water within ~0.6 ft of the sensor (MW-24, Formosa 1); the elevation is an upper bound |
| `temp-filled` | Temperature missing; the nearest value was used |

## Updating calibration
All well, logger, calibration, manual-reading and QA-window data live in the `WELLS` array near the top of the script in `index.html`. Add a new entry to `calibrations` (with its `from` time) after each field zero, and a new entry to `manual` for each water-level check.

## Desktop build
A separate private desktop build adds a 3D mine view and carries its own token. It uses the same calculation and the same `WELLS` / `BARO` configuration, so a calibration change must be made in both files. In this file `EMBEDDED_API_TOKEN` must stay empty. **Never commit a token to this repository.**

*Provisional data — subject to revision.*
