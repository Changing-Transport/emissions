Here is the updated `README.md`. I have grouped the visualizers under a new **Step 8**, detailing Visualizer I based on the notebook notes and adding placeholders for Visualizer II and Visualizer III (noting that III is still a work in progress as you mentioned).

---

# EDGAR GHG Emissions Processing Pipeline

This repository processes country-level and gridded (raster) greenhouse gas emissions data from the **EDGAR** dataset, combines it with official **UN geometries**, and produces a consolidated time-series table (1970–2024) of national and transport-sector emissions, including high-precision pixel-level extraction for countries that are merged or missing in the standard EDGAR country table (e.g., Spain/Andorra, Switzerland/Liechtenstein, Sudan/South Sudan, Israel/Palestine).

The final output is a wide-format table with one row per country and one block of columns per year, plus a set of time-series visualizations.

---

## ⚠️ Important: Local vs. Shared Drive Paths

This project reads large raster (`.nc`) and CSV source files and must **only ever read input data from a local folder**, never directly from the shared company drive (OneDrive/SharePoint-synced GIZ folder).

**Why:** Paths inside the synced GIZ OneDrive folder are very long (well over 200 characters once the full folder name, subfolders, and filename are combined) and contain special characters (e.g., `ü`, emoji). GDAL/rasterio's underlying NetCDF/HDF5 libraries on Windows are not reliably long-path/Unicode-safe. When `.nc` files are read directly from that location, `rasterio` may silently fail to parse the geotransform and CRS metadata, returning an identity matrix instead of the real georeference (`NotGeoreferencedWarning: Dataset has no geotransform, gcps, or rpcs`), even though the file itself downloads/copies correctly. This corrupts the fractional-extraction results without raising a hard error.

**Workaround / required setup:**

| Data type | Location |
| --- | --- |
| **Input data** (raw EDGAR CSVs, raw `.nc` raster files) | Local disk only, e.g. `C:\Users\<user>\Emissions\edgar\Data\...` |
| **Output data** (processed CSVs, Excel tables, final merged datasets, charts) | Can be written directly to the shared GIZ OneDrive folder, e.g. `...\EDGAR_emissions\output\...` |

In short: **download and unzip all raw source data locally before running any script**, and only point `output_dir` / `OUTPUT` variables at the shared drive. Every script in this repo already follows this convention — look for the `MODIFY THIS PATH` comments next to input-folder variables and update them to your local machine's path before running.

---

## Data Sources

* **EDGAR emissions data (country-level and gridded/sector `.nc` files):**
* The download-ready country/year dataset that was downloaded from [https://edgar.jrc.ec.europa.eu/report_2025](https://edgar.jrc.ec.europa.eu/report_2025) (! Important, split the sheets as .csv to use them with the script)
* Pixel-level data was extracted from: [https://edgar.jrc.ec.europa.eu/gallery?release=v2025ghg&substance=GWP_100_AR5_GHG&sector=TOTALS](https://www.google.com/search?q=https://edgar.jrc.ec.europa.eu/gallery%3Frelease%3Dv2025ghg%26substance%3DGWP_100_AR5_GHG%26sector%3DTOTALS)
* Pixel-level data for the transport sector was extracted from: [https://edgar.jrc.ec.europa.eu/report_2025](https://edgar.jrc.ec.europa.eu/report_2025) (under Annual sector-specific gridmaps (1970-2024)) and used the datasets:
1. **Road Transport:** 1A3b: Road transportation.
2. **Aviation:** 1A3a_LTO: Aviation landing and takeoff (emissions closest to the ground). 1A3a_CDS: Aviation climbing and descent. 1A3a_CRS: Aviation cruise (high-altitude emissions). 1A3a_SPS: Aviation supersonic (a very small category, but technically separate).
3. **Shipping:** 1A3d: Shipping (Covers both domestic navigation and international marine bunkers).
4. **Rail and Other Transport:** 1A3c+1A3e: Railways, pipelines, and off-road transport (This includes diesel trains, compressor stations for gas pipelines, and certain off-road vehicles not accounted for in agriculture/industry).




* **UN administrative boundaries (country geometries):**
* Extracted from the official UN statistical portal.



---

## Pipeline Overview

The notebook is organized into sequential steps. Run the cells in order — later steps depend on the CSV outputs of earlier ones.

### Step 1 — Country-level EDGAR summary table

Reads the three raw EDGAR country-level CSVs (totals, by sector, per capita) and builds a single wide summary table with one row per country and yearly columns for total emissions, transport emissions, transport share (national and global), population (back-calculated), per-capita emissions, and top-3 emitting sectors[cite: 1]. Two aggregate rows (EU and GLOBAL) are dropped to avoid double-counting later[cite: 1].

### Step 2 — Country geometries from UN data

Fetches official national boundaries from the UN ArcGIS REST service and exports the attribute table to Excel[cite: 1]. Used to identify countries missing from the standard EDGAR country table[cite: 1].

### Step 3 — Fractional pixel extraction (totals)

For countries that are merged or absent in the EDGAR country table, uses `exactextract` to fractionally extract total emissions directly from the yearly gridded `.nc` raster files, weighted by the exact geometry overlap of each pixel[cite: 1].

### Step 4 — Fractional pixel extraction (transport sectors)

Same approach as Step 3, but aggregates all transport sub-sector rasters (road, aviation LTO/CDS/CRS/SPS, shipping, rail/other — IPCC category 1A3) to match the transport definition used in the EDGAR country-level table[cite: 1].

### Step 5 — Merge totals and transport pixel data

Joins the Step 3 and Step 4 outputs on ISO3 code, aggregates any multi-polygon duplicates, and recalculates the transport share of national emissions[cite: 1].

### Step 6 — Integration with the EDGAR summary table

Patches the pixel-derived rows into the Step 1 summary table, replacing the merged country rows with their disaggregated pixel-level equivalents, while preserving columns that cannot be derived from pixel data alone (population, per-capita values, top-sector rankings)[cite: 1]. New countries are left blank for these fields[cite: 1]. Recalculates the global transport emissions share across the full table[cite: 1]. Output is timestamped (`GHG_DDMMYYYY.csv` / `.xlsx`)[cite: 1].

### Step 7 — Disaggregating by Transportation Type (Pixel-level)

Reads the most recent file from the final output directory[cite: 1]. It extracts emissions by four specific transport categories (Road Transportation, Aviation, Shipping, and Rail/Other Transport) for 55 years across the target countries using pixel-level data[cite: 1]. The script then consolidates these results, merges them into the master table, and overwrites the newest CSV and Excel files to include the transport breakdown[cite: 1].

### Step 8 — Visualizers

This step generates a series of visual outputs based on the fully processed EDGAR dataset.

* **Visualizer I:** Reads the `EDGAR_transport_summary.csv` and generates a set of time-series charts for a user-defined selection of countries and years[cite: 1]. The output PNGs are saved automatically to the defined output directory[cite: 1].
* **Visualizer II:** Generates secondary visualizations to further contextualize the processed emissions and transport data.
* **Visualizer III:** *(Currently a work in progress)*.

---

## Requirements

* Python 3.12
* `pandas`, `numpy`, `geopandas`, `rasterio`, `exactextract`, `matplotlib`, `openpyxl`, `requests`

## Setup

1. Download the raw EDGAR CSVs and `.nc` raster files (see **Data Sources** above) into a local folder, e.g. `C:\Users\<user>\Emissions\edgar\Data\`.
2. Update the `DATA_DIR` / `edgar_folder` / `base_path` variables at the top of each relevant cell to point to your local data folder.
3. Update `output_dir` / `OUTPUT` variables to point to the shared GIZ OneDrive output folder if you want results synced with the team.
4. Run the notebook cells in order (Step 1 → Step 8).

## Known Issues

* **`NotGeoreferencedWarning` / missing CRS on `.nc` files:** caused by reading raster input directly from the long, Unicode-containing OneDrive path. Fixed by always keeping raw `.nc` inputs on a short local path (see the table above).