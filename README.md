
# Terrain Assessment Suite (App + Desktop UI)

A complete toolkit to evaluate **terrain usability(renewable energy projects)** for an Area of Interest (AOI) by combining:
- **Slope analysis** from OpenTopography COP30 DEM
- **Environmental constraints overlays** (WFS / ArcGIS layers)
- Export to **KMZ** (Google Earth), **GeoPackage (GPKG)**, **CSV summaries**, and **HTML report**
- A **Desktop UI** (PySide6) that runs the pipeline and presents a donut chart + summary table

The suite has two components:
- **Engine (app)** — `eva001.py`: headless processor for DEM, slope classification, environmental layers, and exports.
- **Desktop UI** — `ui.py`: user-friendly interface that wraps the engine, lets you pick a KMZ/KML AOI, set slope threshold, run, and view results.

> **Note:** The engine auto-buffers lines/points if AOI has no polygon, detects GDAL tools on Windows (OSGeo/QGIS layouts), and reads OpenTopography API key from either an environment variable or a local file.

---

## Key Features

- 🔷 **AOI ingestion** from `.kmz`/`.kml` (unions polygons via FastKML; buffers lines/points if needed)
- 🗺️ **OpenTopography COP30 DEM** download for the AOI bounding box (with configurable pad)
- 🧭 **Slope analysis** (%): polygonizes areas `≤ threshold` and `> threshold`; computes areas (hectares) in UTM
- 🌿 **Environmental overlays** via **WFS** and **ArcGIS REST** (configurable endpoints + filters)
- 📦 **Exports**:
  - **KMZ** with styled folders (ENV categories + slope classes)
  - **GPKG** layers (AOI, ENV categories, slope ≤ / > threshold)
  - **CSVs**: `slope_summary.csv`, `env_summary.csv`, `final_usable_summary.csv`
  - **HTML** summary with tables + endpoint audit (`endpoints_check.html`)
- 🖥️ **Desktop UI**:
  - Folder picker, KMZ/KML selector
  - Slope threshold selector (5, 10, 15, 20, 25)
  - Live execution log + progress bar
  - Donut chart of **Slope restricted**, **Environmental hard**, and **Final usable** areas
  - Results table (CSV → Table)

---
**Engine (eva001.py)**:
- Reads AOI from KMZ/KML (FastKML; OGR as fallback)
- Computes bbox with pad → calls OpenTopography API → downloads COP30 DEM
- Clips DEM by AOI → reprojects to UTM (EPSG by centroid) → computes slope (%)
- Fetches ENV layers (WFS/ArcGIS), intersects with AOI, unions by **category**
- For each threshold:
  - Polygonizes slope `≤ threshold` and `> threshold`
  - Computes areas in hectares
  - Combines **hard environmental union** with **steep slope union** to get total restricted
  - Outputs CSVs, KML/KMZ styling, GPKG layers

**UI (ui.py)**:
- Lets you pick a folder, choose a KMZ/KML, set **one slope threshold**, then runs `eva001.main()` programmatically
- Displays logs and results (donut chart + table)

---

## Prerequisites

### Python
- Python **3.9+** recommended

### Python packages
Install these:
```bash
pip install requests numpy tqdm fastkml simplekml rasterio shapely pyproj pandas plotly PySide6

