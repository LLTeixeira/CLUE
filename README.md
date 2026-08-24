# CLUE - Coordinate-Level Understanding of Embeddings

Code for *Coordinate-Level Understanding of Geospatial Embeddings* (ACM SIGSPATIAL 2026).

CLUE fits bootstrap-stabilised LASSO probes from a geospatial embedding to interpretable
geographic variables, and reads the resulting coefficient vectors as target-specific
**coordinate signatures**: how concentrated the signal is, which coordinates carry it, and
how much two targets overlap. The experiments cover PDFM, GeoCLIP and SatCLIP over U.S.
ZIP Code Tabulation Areas (ZCTA5).

## Pipeline

Run the notebooks in order, from the repository root.

| Notebook | Does | Writes |
|---|---|---|
| `01_census_targets` | ACS 5-year 2022 profiles per ZCTA from the Census API | `data/census_acs5_2022.csv` |
| `02_health_targets` | CDC PLACES measures, pivoted and merged with the census targets | `data/targets_census_health.csv` |
| `03_fetch_era5` | 2022 daily ERA5 temperature, dew point and precipitation at the ZCTA centroids | `data/era5_daily_2022_points.parquet` |
| `04_climate_metrics` | annual climate summaries, joined to the PDFM embeddings | `data/pdfm_with_climate.csv` |
| `05_build_analysis_table` | single table of embeddings + all targets | `data/analysis_table.csv` |
| `06_probe_pdfm` | penalty search + 3000 bootstrap LASSO refits per target | `results/pdfm_bootstrap_coefs.parquet` |
| `07_probe_geoclip` | same, on GeoCLIP location embeddings | `results/geoclip_bootstrap_coefs.parquet` |
| `08_probe_satclip` | same, on SatCLIP ViT16-L40 embeddings | `results/satclip_bootstrap_coefs.parquet` |
| `09_figure1_pdfm_similarity` | Figure 1 | `figures/` |
| `10_figure2_pdfm_source_groups` | Figure 2 | `figures/` |
| `11_figure3_geoclip` | Figure 3 | `figures/` |
| `12_figures_satclip` | SatCLIP heatmaps (omitted from the paper for space) | `figures/` |
| `13_intrinsic_dimension` | intrinsic-dimension and PCA estimates for the three families | - |

## Inputs you have to obtain yourself

No data is included in this repository.

- **PDFM embeddings** (`data/pdfm_zcta_embeddings.csv`). Released by Google under their own
  terms and not redistributable here: request access at
  <https://github.com/google-research/population-dynamics>. The notebooks expect one row per
  ZCTA with columns `ZCTA5`, `latitude`, `longitude`, `AREALAND` and `feature0 ... feature329`;
  the coordinates and land area come from the Census ZCTA gazetteer file.
- **CDC PLACES** (`data/places_zcta_2025.csv`). *PLACES: Local Data for Better Health, ZCTA
  Data, 2025 release* - 40 measures modelled from 2023 BRFSS data (2022 for the five measures
  collected biennially). Free, no account needed:
  <https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-ZCTA-Data-2025/qnzd-25i4>
  (direct CSV: `https://data.cdc.gov/api/views/qnzd-25i4/rows.csv?accessType=DOWNLOAD`).
  Notebook 02 expects the long format, one row per location and measure.
- **Census API key**. Free from <https://api.census.gov/data/key_signup.html>. Notebook 01
  reads it from the `CENSUS_API_KEY` environment variable.
- **ERA5**. Pulled anonymously from the public ARCO-ERA5 Zarr store on Google Cloud; no
  account needed.
- **SatCLIP**. Notebook 08 imports `load.py` from the Microsoft repository; clone it into the
  repository root: `git clone https://github.com/microsoft/satclip`. The checkpoint downloads
  itself from the Hugging Face Hub.
- **GeoCLIP**. Installed from PyPI with the other requirements.

## Setup

```
pip install -r requirements.txt
export CENSUS_API_KEY=...
```

The probe notebooks fit 3000 bootstrap LASSO models per target across all cores; expect hours
on a laptop. The embedding steps run on CPU but are much faster on a GPU.

## Notes

- Targets are kept when a least-squares probe reaches R2 > 0.5 (> 0.6 for PDFM); the penalty
  is then searched so that 80-82.5% of coefficients are zero, and that penalty is used for
  every bootstrap refit.
- `AREALAND` and the climate summaries are treated as target variables alongside the census
  and health measures.
- A few PLACES measures are excluded in notebook 06 (`LACKTRPT`, `HOUSINSECU`, `SELFCARE`,
  `SHUTUTILITY`, `INDEPLIVE`, `GHLTH`, `PHLTH`, `FOODSTAMP`) along with `avg_heat_index`.
