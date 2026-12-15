# Tutorial

## 1. Obtain the repository

Clone the public GitHub repository or download a release, then open `Langat_MultiHazard.Rproj` in RStudio.

## 2. Install dependencies

Run once:

```r
source("scripts/install_packages.R")
keras3::install_keras(backend = "tensorflow")
```

Restart RStudio after installing the backend.

## 3. Add the data

Download the Zenodo dataset and place the classified predictors in `data/predictors/` and targets in `data/targets/`. Retain the documented filenames.

For a lightweight test, copy the public demonstration files from `example_data/` into the corresponding data directories in a separate working copy.

## 4. Check the environment

```r
source("scripts/check_environment.R")
```

This reports package availability and records `sessionInfo()` in `docs/sessionInfo.txt`.

## 5. Run the main holdout workflow

```r
source("scripts/run_all.R")
```

The runner prints the current script name and stops immediately if an error occurs. Correct the first error and restart from Script 00.

## 6. Confirm the main checkpoints

Script 01 should report 12 original factors and 84 one-hot channels. Script 02 should report five valid folds. Script 03 should report non-empty training, validation and testing splits containing both outcome classes.

## 7. Review model evaluation

Open the model-performance tables under `outputs/tables/`. Thresholds are selected using Fold 4; final metrics are calculated using Fold 5.

## 8. Review full-catchment outputs

Open the probability GeoTIFFs under `outputs/maps/` and confirm that valid values range from 0 to 1. Build GIS pyramids or overviews for efficient display at small map scales.

## 9. Optional full spatial cross-validation

After verifying the main holdout workflow, edit:

```r
RUN_FULL_SPATIAL_CV <- TRUE
```

Then rerun the workflow. This option is computationally expensive.

