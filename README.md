# CLUE - Coordinate-Level Understanding of Embeddings

Code for *Coordinate-Level Understanding of Geospatial Embeddings* (ACM SIGSPATIAL 2026).

CLUE fits bootstrap-stabilised LASSO probes from a geospatial embedding to interpretable
geographic variables, and reads the resulting coefficient vectors as target-specific
**coordinate signatures**: how concentrated the signal is, which coordinates carry it, and
how much two targets overlap. The experiments cover PDFM, GeoCLIP and SatCLIP over U.S.
ZIP Code Tabulation Areas (ZCTA5).

## Pipeline

Run the notebooks in order. Every notebook resolves its paths from the repository root and
chdirs there itself if it is started from `notebooks/`, so it does not matter whether you
launch Jupyter at the root or inside `notebooks/`.

| Notebook | Does | Writes |
|---|---|---|
| `01_census_targets` | ACS 5-year 2022 profiles per ZCTA from the Census API | `data/census_acs5_2022.csv` |
| `02_health_targets` | CDC PLACES measures, pivoted and merged with the census targets | `data/targets_census_health.csv`, `data/places_measure_dictionary.csv` |
| `03_fetch_era5` | 2022 daily ERA5 temperature, dew point and precipitation at the ZCTA centroids | `data/era5_daily_2022_points.parquet` |
| `04_climate_metrics` | annual climate summaries, joined to the PDFM embeddings | `data/pdfm_with_climate.csv` |
| `05_build_analysis_table` | single table of embeddings + all targets | `data/analysis_table.csv` |
| `06_probe_pdfm` | penalty search + 3000 bootstrap LASSO refits per target | `results/pdfm_bootstrap_coefs.parquet`, `results/pdfm_lasso_alpha_search.csv` |
| `07_probe_geoclip` | same, on GeoCLIP location embeddings | `results/geoclip_bootstrap_coefs.parquet`, `results/geoclip_lasso_alpha_search.csv` |
| `08_probe_satclip` | same, on SatCLIP ViT16-L40 embeddings | `results/satclip_bootstrap_coefs.parquet`, `results/satclip_lasso_alpha_search.csv` |
| `09_figure1_pdfm_similarity` | Figure 1 | `figures/PDFM_high_res_heatmap_cats_alt.pdf` |
| `10_figure2_pdfm_source_groups` | Figure 2 | `figures/PDFM_feature_bin_contribution.pdf` |
| `11_figure3_geoclip` | Figure 3 | `figures/GeoClip_similarity_and_means_grid.pdf` |
| `12_figures_satclip` | SatCLIP heatmaps (omitted from the paper for space) | `figures/satclip_similarity.png`, `figures/satclip_coefficients.png` |
| `13_intrinsic_dimension` | intrinsic-dimension and PCA estimates for the three families | - |

Notebook 13 prints the table of intrinsic-dimension estimates directly; `TLE` and `CorrInt`
raise on data of this size and are reported as failures, which is why the paper's table lists
the other nine estimators.

## Inputs you have to obtain yourself

No data is included in this repository.

- **PDFM embeddings** (`data/pdfm_zcta_embeddings.csv`). Released by Google under their own
  terms and not redistributable here: request access at
  <https://github.com/google-research/population-dynamics>. The notebooks expect one row per
  ZCTA with columns `ZCTA5`, `latitude`, `longitude`, `AREALAND` and the embedding
  coordinates `feature0 ... feature329`; the coordinates and land area come from the Census
  ZCTA gazetteer file. Every notebook picks up whatever `feature*` columns are present, so a
  file with a coordinate missing still runs - see the note on `feature158` below.
- **CDC PLACES** (`data/places_zcta_2025.csv`). *PLACES: Local Data for Better Health, ZCTA
  Data, 2025 release* - 40 measures modelled from 2023 BRFSS data (2022 for the five measures
  collected biennially). Free, no account needed:
  <https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-ZCTA-Data-2025/qnzd-25i4>
  (direct CSV: `https://data.cdc.gov/api/views/qnzd-25i4/rows.csv?accessType=DOWNLOAD`).
  Notebook 02 expects the long format, one row per location and measure.
- **Census API key**. Free from <https://api.census.gov/data/key_signup.html>. Notebook 01
  reads it from the `CENSUS_API_KEY` environment variable. The API rejects keyless requests.
- **ERA5**. Pulled anonymously from the public ARCO-ERA5 Zarr store on Google Cloud; no
  account needed. The extraction reads a year of hourly global fields and takes roughly an
  hour on a fast connection.
- **SatCLIP**. Notebooks 08 and 13 import `load.py` from the Microsoft repository; clone it
  into the repository root: `git clone https://github.com/microsoft/satclip`. That module
  pulls in the SatCLIP training stack, so `lightning`, `torchgeo`, `timm`, `einops` and
  `albumentations` are in `requirements.txt` for it. The checkpoint downloads itself from the
  Hugging Face Hub.
- **GeoCLIP**. Installed from PyPI with the other requirements.

## Setup

```
pip install -r requirements.txt
git clone https://github.com/microsoft/satclip
export CENSUS_API_KEY=...
jupyter lab
```

The probe notebooks fit 3000 bootstrap LASSO models per target across all cores; expect hours
on a laptop. The embedding steps run on CPU but are much faster on a GPU.

Two environment variables shrink the expensive steps when you only want to check that the
pipeline runs. Neither changes anything when unset - the defaults are the settings used in the
paper.

```
CLUE_BOOTSTRAP_K=50     # notebooks 06-08: bootstrap refits per target, default 3000
CLUE_ID_SAMPLE=3000     # notebook 13: rows used per estimator, default all ~31k ZCTAs
```

With both set, notebooks 06, 07, 08 and 13 finish in about 45 minutes instead of most of a
day. The penalty search runs in full either way, so the selected penalties and the set of
retained targets are unchanged; only the bootstrap means get noisier.

## Notes

- The notebooks are committed with their outputs so the pipeline can be read without running
  it. Notebooks 01-05 and 09-12 were executed in full. Notebooks 06-08 and 13 carry the
  outputs of a reduced run (`CLUE_BOOTSTRAP_K=50`, `CLUE_ID_SAMPLE=3000`), which is noted at
  the top of each; the figure notebooks read the full `K = 3000` coefficient parquets, so
  Figures 1-3 are the published ones.
- A target enters the penalty search when a least-squares probe on the full embedding reaches
  R2 > 0.5 (> 0.6 for PDFM and SatCLIP). The penalty is then searched so that 80-82.5% of
  coefficients are zero (85-87.5% for SatCLIP), and that penalty is used for every bootstrap
  refit. A target is only bootstrapped if the probe at the selected penalty still reaches
  R2 > 0.5; for PDFM this drops `BINGE` and `CASTHMA`, leaving the 54 targets in Figures 1
  and 2.
- `AREALAND` and the climate summaries are treated as target variables alongside the census
  and health measures. `AREALAND` does not clear the R2 gate for any of the three embeddings.
- A few PLACES measures are excluded in notebook 06 (`LACKTRPT`, `HOUSINSECU`, `SELFCARE`,
  `SHUTUTILITY`, `INDEPLIVE`, `GHLTH`, `PHLTH`, `FOODSTAMP`) along with `avg_heat_index`.
- The PDFM release carries 330 coordinates per location, split into 128 aggregated search
  trends, 128 maps-and-busyness features and 74 weather-and-air-quality features. The ZCTA
  join published by the data source is missing `feature158`, so the results use 329 of the 330
  coordinates and the blocks hold 128, 127 and 74. Notebook 10 reads the surviving coordinate
  numbers off the embedding file header and maps coefficient position to PDFM coordinate
  before binning, so a missing coordinate does not shift the block boundaries.
- Figure 2 reports each block's **mean absolute coefficient per coordinate**, normalised so the
  three blocks sum to one, not each block's raw sum. The blocks are different sizes, so the raw
  sums are not comparable across blocks. Earlier revisions of notebook 10 scaled each block by
  its size before normalising, which amplified the two 128-coordinate blocks and understated
  weather and air quality by roughly a factor of 1.7; that is fixed.
- Notebooks 09 and 10 order targets within each domain by Ward clustering on the mean
  coefficient vectors. Several targets are close enough that the ordering of a pair is a
  tie-break; a handful of adjacent pairs sit in the opposite order from the archived PDFs of
  Figures 1 and 2. The similarity values, the domain grouping and every other element of the
  figures are unaffected.
- The penalty search stops at the first bisection step whose sparsity lands inside the band.
  For PDFM and GeoCLIP it selects the same penalty on every machine we have tried. For SatCLIP
  it does not: the SatCLIP coordinates are strongly correlated with each other - which is the
  point notebook 13 makes, and why 9 principal components carry 95% of their variance - so the
  LASSO path is ill-conditioned and the step at which the search stops moves with small
  numerical differences between environments. 3 of the 9 SatCLIP targets reproduce the
  published penalty exactly and the rest land within about 15% of it. The retained targets, the
  sparsity band and the R2 values are the same either way, so notebook 08 is left as published.
