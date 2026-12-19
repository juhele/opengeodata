# CzechRad Simple Viewer #

Použití aplikace CzechRad Simple Viewer není v rozporu s podmínkami zápůjčky přístrojů CzechRad od SÚRO v.v.i, protože soubory nejsou sdíleny online, k jejich zobrazení dochází pouze lokálně na počítači uživatele.

<img src="czechrad_simple_viewer.jpg" alt="CzechRad Simple Viewer">

**Download:** [czechrad_simple_viewer.zip, 18.3 KiB](https://github.com/juhele/CzechRad/blob/main/Simple_Viewer/czechrad_simple_viewer.zip)

**Česky**: CzechRad Simple Viewer je lehká přenosná webová aplikace bez nutnosti instalace, určená pro rychlé lokální prohlížení záznamů radiačních měření (*.LOG) z přístrojů CzechRad a Safecast bGeigie na Windows i Linuxu.

**English**: CzechRad Simple Viewer is a lightweight, zero-install portable web application designed for quick local inspection of radiation measurement logs (*.LOG) recorded by CzechRad and Safecast bGeigie devices on Windows and Linux.

# ERS 2.0 Radiometric & Spectrometry Player

A lightweight, client-side web viewer and timeline player for **ERS 2.0** (*European Radiometric and Spectrometry format*, PSI Report No. 18-04) airborne and mobile gamma-spectrometry datasets.

No build step or backend required — open it directly in a browser or serve it as static files, and load any `.ers` file via the file picker or drag-and-drop.

## Features

- **Interactive Flight-Path Map (Leaflet):** Visualizes measurement points colored with the official **PSI Bericht Nr. 18-04 (Table 26)** color ramp across selectable basemaps (OpenStreetMap, OpenTopoMap, Esri World Street, Esri Satellite).
- **Selectable Radiometric Metrics:** Switch map coloring and timeline sparkline between `DHSR` (µSv/h), `AA_Cs-137` (Bq/m²), `AD_K-40`, `AD_U-238`, `AD_Th-232` (Bq/kg), total spectrum counts (`Σ Spectrum` / `#SC`), and flight altitude (`PH` / `PZ`).
- **Live Gamma Spectrum Viewer:** Renders inline ERS 2.0 channel spectra (`#S`) with:
  - Logarithmic / linear Y-axis toggle
  - Energy window overlays parsed from the ERS header (`ISWE*`) plus a Cs-137 (662 keV) marker
  - Rolling spectrum summation (1 s, 5 s, 15 s)
  - Hover crosshair showing channel index, approximate energy (keV), and counts
- **Synchronized Timeline Player:** Play/pause at 1×–50× points/s, loop, scrub along the metric sparkline, follow the active point on the map, and highlight a configurable trailing path (1–30 points).
- **Keyboard Shortcuts:** `Space` (Play/Pause), `←` / `→` (step ±1 point, hold `Shift` for ±10), `Home` / `End` (jump to start/end).
- **ERS 2.0 Format Support:** Parses semicolon-delimited `PA` records, unquoted headers, inline `#S` spectra & `#SC` checksums, `CD`/`CT`/`CDT` timestamps, `MND` no-data values, `<limit` values, and files with or without spectra or `DHSR`.

## Quick Start

1. Serve the folder locally (recommended so OpenStreetMap tiles receive a valid HTTP `Referer`):
   ```bash
   python3 -m http.server 8000
   ```
2. Open `http://localhost:8000` in your browser.
3. A demo ERS 2.0 dataset (Vulcano Island, Italy) loads automatically. Click **Load .ERS** or drag and drop any ERS 2.0 `.ers` file onto the window to inspect your own data.

*(Opening `index.html` directly via `file://` also works offline using the preloaded dataset in `ers-data.js`; switch to Esri basemaps if OSM tiles are blocked without a `Referer` header.)*

## Demo Data & Credits

- Includes fictionalized ERS 2.0 demo datasets (Italy & Peru, with and without 256-channel spectra) in `data/`, sourced from [SÚRO / opengeodata](https://github.com/juhele/opengeodata).
- ERS 2.0 format specification: Butterweck et al., *PSI-Report No. 18-04* (Paul Scherrer Institut, 2018).
