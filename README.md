Explainable Multi-Task Deep Learning for Integrated Flood–Landslide Susceptibility Mapping in a Tropical Urban Catchment: The Langat Basin, Malaysia
R Workflow
This workflow predicts flood and landslide susceptibility using 12 already-classified 10 m conditioning factors. Random Forest, XGBoost, single-task CNN, and multi-task CNN models are compared using a spatial holdout design.
Important note in this version
One-hot layers are combined with `do.call(c, ...)`; `rast(list)` is no longer used.
All elements of `EXPECTED_CLASSES` are converted to numeric vectors before raster comparison.
The 12 predictors produce exactly 84 one-hot channels.
Aspect codes and labels now use the same 1–9 scheme.
Spatial folds are balanced using the four joint flood–landslide classes.
The `balance` argument is supplied only when the installed `blockCV` version supports it.
`fold_id` is validated before any later script can use it.
Old patch caches are rejected if the samples, patch size, raster dimensions, or channel names change.
XGBoost uses the current `evals` argument and unambiguous AUC early stopping.
Keras is configured through `keras3`; the separate R package `tensorflow` is not required by these scripts.
Full-catchment raster writing correctly opens and closes the `terra` output files.
Area calculations use `cellSize()` instead of assuming every cell is exactly 100 m².
1. Required R packages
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
2. Project directory
Edit this line in `00_setup.R`:
```r
PROJECT_DIR <- "C:/Main_Folder"
```
The expected structure is:
```text
C:/Main_Folder/
├── data/
│   ├── predictors/
│   └── targets/
├── scripts/
└── outputs/
```
The setup accepts both short filenames such as `slope.tif` and common alternatives such as `slope_class.tif`. If neither exists, the script reports the missing path.
3. Predictor classification scheme
Factor	Codes	Channels
Slope	1–8	8
Curvature	1–3	3
Aspect	1–9	9
Elevation	1–9	9
Distance to road	1–7	7
Distance to river	1–6	6
Distance to lineament	1–7	7
Soil	1–4	4
Geology	1–8	8
Land use	1–13	13
Rainfall	1–5	5
TWI	1–5	5
Total		84
All factors are treated as categorical. No normalization is applied to the one-hot channels.
4. Target coding
Both target rasters must use:
`0` = no occurrence
`1` = occurrence
`NA` = outside the study area or unknown
The joint sampling class is:
`0` = no flood and no landslide
`1` = landslide only
`2` = flood only
`3` = flood and landslide
All four joint classes must be present.
5. Run order
The recommended method is to place all scripts in one folder and run:
```r
source("run_all.R")
```
`run_all.R` stops at the first error, preventing secondary errors such as `object 'fold_id' not found`.
Alternatively, run the scripts in a fresh R session and in this exact order:
```r
source("00_setup.R", echo = TRUE)
source("01_prepare_classified_rasters.R", echo = TRUE)
source("02_sampling_spatial_split.R", echo = TRUE)
source("03_patches_and_categorical_association.R", echo = TRUE)
source("04_random_forest.R", echo = TRUE)
source("05_xgboost.R", echo = TRUE)
source("06_single_task_cnn.R", echo = TRUE)
source("07_multitask_cnn.R", echo = TRUE)
source("08_evaluation_and_xai.R", echo = TRUE)
source("09_optional_full_spatial_cv.R", echo = TRUE)
source("10_full_catchment_mapping.R", echo = TRUE)
source("11_multihazard_and_urban_analysis.R", echo = TRUE)
```
Do not run the next script unless the current script prints its `completed successfully` message.
6. Checks before model training
Script 01 should report:
```text
Original factors: 12
Expected one-hot channels: 84
Actual one-hot channels: 84
```
Script 02 should report a valid sample count and the requested number of folds. If `cv_spatial()` fails, first inspect `BLOCK_SIZE_M`. A block size that is too large for the catchment can produce too few spatial blocks.
Script 03 checks that training, validation, and testing sets each contain both classes for both hazards. It stops early if ROC AUC and model training would be invalid.
7. Patch size and memory
Begin with:
```r
PATCH_SIZE <- 5L
```
At 10 m resolution:
`5 × 5` represents 50 m × 50 m.
`7 × 7` represents 70 m × 70 m.
`11 × 11` represents 110 m × 110 m.
Choose patch size using validation or spatial cross-validation, not the final test fold. Changing the patch size automatically invalidates the old patch cache.
8. Optional full spatial cross-validation
The default is:
```r
RUN_FULL_SPATIAL_CV <- FALSE
```
Only change it to `TRUE` after Scripts 00–08 run successfully. The optional script retrains every model repeatedly and can take a long time.
9. Urban/built-environment classes
The default urban classes are:
3: Industry
4: Infrastructure and utilities
5: Institutional and public facilities
6: Commercial
8: Mixed development
9: Transportation
11: Residential
Review `URBAN_LANDUSE_CODES` in `00_setup.R` if your land-use coding differs.
10. Common errors
`object 'fold_id' not found`
Script 02 did not finish. Find and correct the first preceding `cv_spatial()` error. Do not continue to Script 03.
`Not compatible with requested type: [type=list; target=logical]`
This originated from building a raster with `rast(list)`. The revised `one_hot_raster()` uses `do.call(c, layers)`.
`there is no package called ...`
Install the missing R packages using the command in Section 1, restart R, and rerun from Script 00.
Keras or TensorFlow backend error
Run this once:
```r
keras3::install_keras(backend = "tensorflow")
```
Then restart R. `keras3::use_backend("tensorflow")` must be called after loading `keras3` and before model construction.
Old cache causes a dimension mismatch
The revised Script 03 validates the cache signature. If necessary, manually delete the relevant `.rds` file from `outputs/cache` and rerun Script 03.
Methodological note
This workflow intentionally treats the classified conditioning-factor codes as categorical labels. If the original continuous rasters are available for slope, elevation, rainfall, TWI, curvature, and distance variables, a separate continuous-predictor experiment may retain more information and should be considered as a sensitivity analysis.
