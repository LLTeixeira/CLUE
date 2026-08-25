# Data

Everything in this folder is gitignored. Obtain the inputs as described in the top-level
README, put them here under these names, and run the notebooks in order.

| File | Source |
|---|---|
| `pdfm_zcta_embeddings.csv` | PDFM release, joined with ZCTA centroids and land area |
| `places_zcta_2025.csv` | CDC PLACES, ZCTA 2025 release, dataset `qnzd-25i4` ([download](https://data.cdc.gov/api/views/qnzd-25i4/rows.csv?accessType=DOWNLOAD)) |
| `census_acs5_2022.csv` | written by notebook 01 |
| `places_measure_dictionary.csv` | written by notebook 02 |
| `targets_census_health.csv` | written by notebook 02 |
| `era5_daily_2022_points.parquet` | written by notebook 03 |
| `pdfm_with_climate.csv` | written by notebook 04 |
| `analysis_table.csv` | written by notebook 05 |

`pdfm_zcta_embeddings.csv` needs one row per ZCTA5 with `ZCTA5`, `latitude`, `longitude`,
`AREALAND` and the embedding coordinates named `feature0 ... feature329`. Notebook 03 reads
the centroids from it in file order and notebook 04 joins the climate summaries back on that
same order, so do not reorder or filter rows between the two.
