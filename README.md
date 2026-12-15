#Explainable Multi-Task Deep Learning for Integrated Flood–Landslide Susceptibility Mapping in a Tropical Urban Catchment: The Langat Basin, Malaysia
# Langat Multi-Hazard R Workflow

This workflow predicts flood and landslide susceptibility using 12 already-classified 10 m conditioning factors. Random Forest, XGBoost, single-task CNN, and multi-task CNN models are compared using a spatial holdout design.

This repository supports the manuscript **“Explainable Multi-Task Deep Learning for Integrated Flood–Landslide Susceptibility Mapping in a Tropical Urban Catchment: The Langat Basin, Malaysia.”** It is organised as an inspectable source-code repository for submission to *Computers & Geosciences*. The numbered R scripts remain separate and are executed in order by `scripts/run_all.R`; the project does not rely on a single combined script archive.

## Repository and data links

- Public code repository: https://doi.org/10.5281/zenodo.25227998
- Archived software DOI: https://doi.org/10.5281/zenodo.25227998
- Supporting dataset DOI: https://doi.org/10.5281/zenodo.25227998

## Quick start

1. Download and extract the repository ZIP, or clone the repository.
2. Copy the 12 classified predictor rasters into `data/predictors/`.
3. Copy the binary flood and landslide target rasters into `data/targets/`.
4. Open `Langat_MultiHazard.Rproj` in RStudio.
5. Install the packages and Keras backend described below.
6. Restart R.
7. Check the software environment and repository structure:

```r
source("scripts/check_environment.R")
source("tests/validate_repository.R")
```

The environment check writes `docs/sessionInfo.txt`, which should be retained with the archived reproducibility materials.

8. Run the complete workflow:

```r
source("scripts/run_all.R")
```

The workflow stops at the first error. Correct that error before continuing; later messages such as `object 'fold_id' not found` are normally secondary errors.

## Important corrections in this version

- The 84 one-hot channels are written as disk-backed INT1U GeoTIFFs; `rast(list)` and large in-memory layer lists are no longer used.
- All elements of `EXPECTED_CLASSES` are converted to numeric vectors before raster comparison.
- The 12 predictors produce exactly 84 one-hot channels.
- Aspect codes and labels now use the same 1–9 scheme.
- Spatial folds are balanced using the four joint flood–landslide classes.
- The `balance` argument is supplied only when the installed `blockCV` version supports it.
- `fold_id` is validated before any later script can use it.
- Old patch caches are rejected if the samples, patch size, raster dimensions, or channel names change.
- XGBoost uses the current `evals` argument and unambiguous AUC early stopping.
- Keras is configured through `keras3`; the separate R package `tensorflow` is not required by these scripts.
- MCC calculations convert confusion-matrix counts to double precision before multiplication, preventing integer overflow.
- Full-catchment mapping uses checked, partial GeoTIFF outputs and promotes them only after geometry, valid-cell and 0–1 range validation.
- Area calculations use `cellSize()` instead of assuming every cell is exactly 100 m².

## 1. Required R packages

Use 64-bit R 4.5.x. RStudio Desktop is recommended but is not required; R is the software that executes the analysis. Windows users should also install Rtools45 when a package must be compiled from source.

The complete 10 m workflow is memory- and storage-intensive. A practical configuration is 32–64 GB RAM, an SSD with substantial free space and, optionally, a compatible NVIDIA GPU for faster CNN training.

Install the R packages once:

```r
install.packages(
  c(
    "terra", "sf", "dplyr", "tibble", "blockCV",
    "ranger", "xgboost", "yardstick", "keras3"
  ),
  dependencies = TRUE
)
```

Install the Keras TensorFlow backend once:

```r
keras3::install_keras(backend = "tensorflow")
```

Restart R after installing the backend. Do not put installation commands inside the normal analysis run.

Alternatively, run the supplied installer once:

```r
source("scripts/install_packages.R")
```

## 2. Project directory

The shared version detects the project root automatically. Normally, open `Langat_MultiHazard.Rproj` or set the R working directory to the repository root before running the workflow.

If the data are stored elsewhere, define `LANGAT_PROJECT_DIR` before running:

```r
Sys.setenv(LANGAT_PROJECT_DIR = "D:/Langat_MultiHazard")
source("scripts/run_all.R")
```

The expected structure is:

```text
D:/Langat_MultiHazard/
├── README.md
├── LICENSE
├── CITATION.cff
├── Langat_MultiHazard.Rproj
├── data/
│   ├── predictors/
│   └── targets/
├── example_data/
├── scripts/
│   ├── run_all.R
│   ├── install_packages.R
│   ├── check_environment.R
│   ├── 00_setup.R
│   ├── ...
│   └── 11_multihazard_and_urban_analysis.R
├── outputs/
├── tests/
└── docs/
```

The setup accepts both short filenames such as `slope.tif` and common alternatives such as `slope_class.tif`. Classified filenames are preferred when both classified and continuous files exist. If neither exists, the script reports the missing path.

Do not upload the generated `outputs/cache/`, `outputs/terra_temp/`, patch arrays or incomplete GeoTIFF files to GitHub.

## 3. Predictor classification scheme

| Factor | Codes | Channels |
|---|---:|---:|
| Slope | 1–8 | 8 |
| Curvature | 1–3 | 3 |
| Aspect | 1–9 | 9 |
| Elevation | 1–9 | 9 |
| Distance to road | 1–7 | 7 |
| Distance to river | 1–6 | 6 |
| Distance to lineament | 1–7 | 7 |
| Soil | 1–4 | 4 |
| Geology | 1–8 | 8 |
| Land use | 1–13 | 13 |
| Rainfall | 1–5 | 5 |
| TWI | 1–5 | 5 |
| Total |  | 84 |

All factors are treated as categorical. No normalization is applied to the one-hot channels.

## 4. Target coding

Both target rasters must use:

- `0` = no occurrence
- `1` = occurrence
- `NA` = outside the study area or unknown

The joint sampling class is:

- `0` = no flood and no landslide
- `1` = landslide only
- `2` = flood only
- `3` = flood and landslide

All four joint classes must be present.

## 5. Run order

The recommended method from the repository root is:

```r
source("scripts/run_all.R")
```

`run_all.R` stops at the first error, preventing secondary errors such as `object 'fold_id' not found`.

Alternatively, run the scripts in a fresh R session and in this exact order:

```r
source("scripts/00_setup.R", echo = TRUE)
source("scripts/01_prepare_classified_rasters.R", echo = TRUE)
source("scripts/02_sampling_spatial_split.R", echo = TRUE)
source("scripts/03_patches_and_categorical_association.R", echo = TRUE)
source("scripts/04_random_forest.R", echo = TRUE)
source("scripts/05_xgboost.R", echo = TRUE)
source("scripts/06_single_task_cnn.R", echo = TRUE)
source("scripts/07_multitask_cnn.R", echo = TRUE)
source("scripts/08_evaluation_and_xai.R", echo = TRUE)
source("scripts/09_optional_full_spatial_cv.R", echo = TRUE)
source("scripts/10_full_catchment_mapping.R", echo = TRUE)
source("scripts/11_multihazard_and_urban_analysis.R", echo = TRUE)
```

Do not run the next script unless the current script prints its `completed successfully` message.

## 6. Checks before model training

Script 01 should report:

```text
Original factors: 12
Expected one-hot channels: 84
Actual one-hot channels: 84
```

Script 02 should report a valid sample count and the requested number of folds. If `cv_spatial()` fails, first inspect `BLOCK_SIZE_M`. A block size that is too large for the catchment can produce too few spatial blocks.

Script 03 checks that training, validation, and testing sets each contain both classes for both hazards. It stops early if ROC AUC and model training would be invalid.

## 7. Patch size and memory

Begin with:

```r
PATCH_SIZE <- 5L
```

At 10 m resolution:

- `5 × 5` represents 50 m × 50 m.
- `7 × 7` represents 70 m × 70 m.
- `11 × 11` represents 110 m × 110 m.

Choose patch size using validation or spatial cross-validation, not the final test fold. Changing the patch size automatically invalidates the old patch cache.

## 8. Optional full spatial cross-validation

The default is:

```r
RUN_FULL_SPATIAL_CV <- FALSE
```

Only change it to `TRUE` after Scripts 00–08 run successfully. The optional script retrains every model repeatedly and can take a long time.

## 9. Urban/built-environment classes

The default urban classes are:

- 3: Industry
- 4: Infrastructure and utilities
- 5: Institutional and public facilities
- 6: Commercial
- 8: Mixed development
- 9: Transportation
- 11: Residential

Review `URBAN_LANDUSE_CODES` in `00_setup.R` if your land-use coding differs.

## 10. Common errors

### `object 'fold_id' not found`

Script 02 did not finish. Find and correct the first preceding `cv_spatial()` error. Do not continue to Script 03.

### `Not compatible with requested type: [type=list; target=logical]`

This originated from building a raster with `rast(list)`. The revised workflow writes one-hot channels to GeoTIFF files and opens the completed channel paths directly as one `SpatRaster`.

### `there is no package called ...`

Install the missing R packages using the command in Section 1, restart R, and rerun from Script 00.

### Keras or TensorFlow backend error

Run this once:

```r
keras3::install_keras(backend = "tensorflow")
```

Then restart R. `keras3::use_backend("tensorflow")` must be called after loading `keras3` and before model construction.

### Old cache causes a dimension mismatch

The revised Script 03 validates the cache signature. If necessary, manually delete the relevant `.rds` file from `outputs/cache` and rerun Script 03.

### `elevation has unexpected codes: 1462`

The selected file contains continuous elevation rather than classified codes 1–9. Use `elevation_class.tif`, or reclassify elevation using the class intervals in `scripts/00_setup.R`.

### `spatSample() output is missing: cell, x, y, joint_class`

Script 02 converts matrix or data-frame results to a standard table, reconstructs missing location fields and calculates the joint class from the two target rasters. Use the supplied Script 02 rather than an older copy.

### `TIFFAppendToStrip: Write error`

Close ArcMap and QGIS, ensure adequate free space on both the output and temporary drives, delete incomplete `.partial.tif` files, and rerun Script 10. The supplied Script 10 validates the output before it replaces the final GeoTIFF.

## 11. Data sharing

The public GitHub repository contains the separate scripts, documentation, licence, small tables, selected figures and instructions for a demonstration dataset. Large input rasters, trained models and full-resolution outputs should normally be deposited in Zenodo or another research-data repository. Add the permanent DOI or download link to `data/README.md`.

Before making the repository public, confirm that every input dataset permits redistribution. Do not upload passwords, tokens, confidential information, local `.RData` workspaces or restricted third-party data.

## 12. Reproducibility information

Before starting a full analysis on a new computer, run:

```r
source("scripts/check_environment.R")
source("tests/validate_repository.R")
```

The first command records the active R and package environment in `docs/sessionInfo.txt`. The second checks that all required scripts and documentation files are present.

When reporting a problem, provide:

- the first complete error message;
- the script number where execution stopped;
- `sessionInfo()` output;
- the relevant raster filenames and class codes; and
- enough information to reproduce the issue without restricted data.

## 13. Citation and licence

Replace the placeholders in `CITATION.cff` after the article and dataset receive their final bibliographic details and DOIs. The R source code is supplied under the MIT License. This licence applies only to the repository's code and documentation; it does not automatically permit redistribution of the source geospatial datasets.

## 14. Code and data availability statement

```text
The complete R workflow is publicly available from [GITHUB URL] and is
archived in Zenodo at [SOFTWARE DOI]. The classified geospatial inputs,
binary hazard targets, selected trained models, full-resolution susceptibility
maps and supporting result tables are available from [DATASET DOI]. The
repository provides installation instructions, dependency information, a user
guide, an input/output guide and a tutorial. Where original geospatial inputs
are subject to third-party licensing restrictions, their sources and
acquisition procedures are documented and an openly shareable demonstration
dataset should be supplied for testing the computational workflow.
```

## 15. Before journal submission

- Make the GitHub repository public.
- Replace all GitHub and Zenodo placeholders.
- Add a small demonstration or synthetic raster dataset to `example_data/` when the complete source data cannot be public.
- Run the workflow from a fresh clone.
- Save `sessionInfo()` output in `docs/sessionInfo.txt`.
- Verify that the Zenodo dataset ZIP opens correctly and contains its own README and file manifest.
- Confirm that every redistributed dataset permits the intended form of sharing.

## Methodological note

This workflow intentionally treats the classified conditioning-factor codes as categorical labels. If the original continuous rasters are available for slope, elevation, rainfall, TWI, curvature, and distance variables, a separate continuous-predictor experiment may retain more information and should be considered as a sensitivity analysis.
