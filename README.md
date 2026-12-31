# Kottayam Rubber Plantation Mapping
# Kottayam Rubber Plantation Mapping & Latex Yield Synthesis

## Overview

This repository provides a Google Earth Engine (GEE) and Python workflow for **multi-sensor rubber plantation mapping** and **biophysical latex yield synthesis** across Kottayam and surrounding districts in Kerala, India. Using 2023 optical, SAR, topographic, and climate datasets, the pipeline classifies land use / land cover (LULC) into six classes—distinguishing **Mature Rubber** from **Young Rubber** via seasonal phenology—and estimates commercial natural rubber latex yield (`kg/ha/yr`) for mature plantations.

## Study Area

- **Primary Focus:** Kottayam District, Kerala, India (the heartland of India's natural rubber cultivation).
- **Regional Extent:** Multi-district Kerala region derived from `FAO/GAUL/2015/level2` (`ADM1_NAME == "Kerala"`), encompassing Kottayam along with neighboring active districts (Ernakulam, Thrissur, Alappuzha, Idukki, etc.).

## Datasets & Sensors

All Earth observation datasets are accessed via Google Earth Engine for the **2023** study period (`2023-01-01` to `2023-12-31`):

| Dataset / Sensor | GEE Collection ID | Purpose |
| :--- | :--- | :--- |
| **Sentinel-2 SR Harmonized** | `COPERNICUS/S2_SR_HARMONIZED` | Optical multispectral bands (`B2`, `B3`, `B4`, `B8`, `B11`, `B12`) with `SCL` cloud/shadow/cirrus/snow masking (`< 60%` cloud cover) |
| **Sentinel-1 GRD (SAR)** | `COPERNICUS/S1_GRD` | Interferometric Wide (IW) swath `VV` and `VH` backscatter median composites |
| **Copernicus DEM (30m)** | `COPERNICUS/DEM/GLO30_2024_1` | Elevation (`DEM`) and terrain `Slope` |
| **MODIS Land Surface Temperature** | `MODIS/061/MOD11A1` | Mean daytime Land Surface Temperature (`LST_Day_1km` converted to °C) |
| **CHIRPS Daily Precipitation** | `UCSB-CHG/CHIRPS/DAILY` | Annual cumulative rainfall (`mm/yr`) |
| **Administrative Boundaries** | `FAO/GAUL/2015/level2` | District-level Kerala region of interest (ROI) |
| **Ground Truth Samples** | `Master_Ground_Truth_Points.csv` | Labeled reference points for training the supervised classifier |

## Features & Spectral Indices

The multi-sensor feature stack combines annual optical reflectance, seasonal phenological metrics, radar backscatter, and topography:

- **Annual Optical Composites:** Median reflectance of `B2`, `B3`, `B4`, `B8`, `B11`, `B12`, plus annual **NDVI** and **NDWI**.
- **Phenological Metrics (Deciduous Rubber Leaf-Fall & Refoliation):**
  - `ndvi_feb` — Peak wintering / defoliation phase (February)
  - `ndvi_may` — Refoliation / canopy recovery phase (May)
  - `ndvi_oct` — Peak monsoon / post-monsoon canopy vigor (October)
  - `NDVI_Amplitude` (`ndvi_oct - ndvi_feb`) — Seasonal greenness amplitude
  - `NDVI_Refol_Delta` (`ndvi_may - ndvi_feb`) — Refoliation rate
- **SAR Polarimetric Features:** Median `VV`, `VH`, and `VH_minus_VV_dB` (`VH - VV` cross-polarization difference) to capture canopy volume scattering.
- **Topographic Features:** `DEM` elevation and `Slope` (via `ee.Terrain.slope`).

## Methodology / Pipeline

The notebook (`Kottayam_rubber_github.ipynb`) executes a 7-stage pipeline:

1. **Data Preparation & Earth Engine Initialization:** Authenticates/initializes `ee`, loads `Master_Ground_Truth_Points.csv` as an `ee.FeatureCollection`, and constructs the Kerala regional ROI.
2. **Multi-Sensor Feature Stack Assembly (2023):** Applies Sentinel-2 Scene Classification Layer (`SCL`) masking (excluding classes 3, 8, 9, 10, 11), computes seasonal NDVI composites and phenological deltas, and stacks optical, Sentinel-1 SAR, and Copernicus DEM/Slope bands.
3. **Random Forest Classification:** Trains `ee.Classifier.smileRandomForest(numberOfTrees=300, seed=42)` on the multi-sensor stack to classify 6 LULC classes:
   - `0`: Mature Rubber
   - `1`: Young Rubber
   - `2`: Forest
   - `3`: Bareland
   - `4`: Built-up
   - `5`: Water
4. **Area Distribution Analysis:** Computes class-wise area (`km²`) and percentage share across the regional ROI, exporting summary statistics to `unified_outputs/workspace_area_distribution.csv`.
5. **Biophysical Commercial Yield Synthesis:** Estimates annual dry rubber yield (`yield_kg_ha_yr`, bounded `0–2400 kg/ha/yr`) masked to **Mature Rubber** (`class == 0`), combining an EVI proxy (from `ndvi_oct`), a Gaussian thermal response centered at `28 °C` (`σ = 5.5 °C` using MODIS LST), and a logistic moisture response driven by CHIRPS annual rainfall.
6. **Geographic Data Export:** Exports the 30m classification raster (`Kerala_Regional_LULC_30m`) to Google Drive (`GEE_Exports` folder).
7. **Interactive Visualization:** Renders an interactive `geemap.Map` over a `SATELLITE` basemap displaying both the **Kerala Regional LULC Map (30m)** (with legend) and **Latex Yield Prediction (kg/ha/yr)** (`300–1800` scale with colorbar).

### Regional LULC Area Summary (Notebook Output)

| Class ID | Land Cover Class | Area (km²) | Share (%) |
| :---: | :--- | ---: | ---: |
| 0 | Mature Rubber | 1,794.59 | 16.47% |
| 1 | Young Rubber | 1,550.54 | 14.23% |
| 2 | Forest | 6,698.38 | 61.47% |
| 3 | Bareland | 260.33 | 2.39% |
| 4 | Built-up | 380.89 | 3.50% |
| 5 | Water | ~211.4 | ~1.94% |

## Repository Structure

```text
rubber-plantation-mapping-kottayam/
├── Kottayam_rubber_github.ipynb   # Main Google Colab / GEE workflow notebook
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```

## How to Run / Prerequisites

1. **Environment:** Google Colab (recommended) or a local Python 3.8+ Jupyter environment.
2. **Google Earth Engine Account:** An active GEE account and Cloud Project ID for `ee.Initialize(project=...)`.
3. **Required Python Packages:**
   - `earthengine-api` (`ee`)
   - `geemap`
   - `numpy`
   - `pandas`
   - `matplotlib`
   - `seaborn`
4. **Input Data:** Ensure `Master_Ground_Truth_Points.csv` is available in your working directory (or Google Drive) before running the notebook, and update the GEE project ID in `ee.Initialize(...)` to your own project.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
