# Next-Day Heatwave Prediction in Western Türkiye

Machine-learning models for predicting next-day heatwaves over Western Türkiye from 46 years (1979–2024) of ERA5 reanalysis, developed during an Erasmus+ internship at Bingöl University.

**Authors:** Erza Osmani, Devlete Hasani
**Supervisor:** Asst. Prof. Dr. Enes Algül, Bingöl University

## Overview

- **Region:** Western Türkiye, 36–42° N, 26–33° E; 0.25° grid (25 × 29 cells, 500 land cells).
- **Data:** ERA5 hourly 2 m temperature (Copernicus Climate Data Store), converted to daily maximum temperature (Tmax) in local time (UTC+3).
- **Heatwave definition:** at least three consecutive days with Tmax above the calendar-day 90th percentile (±7-day window, reference period 1991–2020), May–September, land cells only.
- **Task:** predict whether each land cell is in a heatwave on day *t+1*, using the Tmax anomalies (Tmax − P90) of days *t−6* to *t*.
- **Split (chronological):** train 1979–2012, validation 2013–2017, test 2018–2024.
- **Metrics:** PR-AUC (primary) and F1; decision threshold selected by maximum F1 on validation.

## Main results (test period 2018–2024)

| Rank | Model | F1 | PR-AUC |
|---|---|---|---|
| 1 | U-Net (3 seeds) | 0.662 ± 0.010 | 0.716 ± 0.015 |
| 2 | GIN | 0.635 | 0.653 |
| 3 | GAT | 0.636 | 0.651 |
| 4 | DGCNN | 0.630 | 0.643 |
| 5 | Graph U-Net | 0.627 | 0.643 |
| 6 | LSTM | 0.627 | 0.641 |
| 7 | CNN-LSTM | 0.634 | 0.640 |
| 8 | STGNN | 0.628 | 0.636 |
| 9 | Logistic regression | 0.632 | 0.634 |
| 10 | XGBoost | 0.626 | 0.624 |
| – | Persistence (reference) | 0.507 | – |

**U-Net with atmospheric predictors** (3 seeds): adding 500 hPa geopotential and 850 hPa temperature raises PR-AUC from 0.711 ± 0.006 to 0.728 ± 0.007; soil moisture and sea-surface temperature bring no further gain.

**Global AI weather models** (public forecasts, same days): GraphCast and GenCast outperform the U-Net (PR-AUC up to 0.92); FourCastNet ranks heatwave days only slightly better than the U-Net over 2021–2024 (PR-AUC 0.775 vs 0.763) with a lower F1 (0.654 vs 0.700).

## Notebooks

All notebooks were run on Kaggle (GPU T4 where needed). They are numbered in the order of the workflow; each notebook uses the outputs of earlier ones as Kaggle inputs.

| Notebook | Purpose |
|---|---|
| `01_download_era5_*` | Download ERA5 hourly 2 m temperature and static fields (land–sea mask, orography) |
| `02_preprocessing` | Convert to local time; daily Tmax, Tmin and mean temperature |
| `03_statistics_charts` | Climatology, trends and descriptive figures |
| `04_heatwave_labeling` | P90 thresholds and heatwave labels |
| `05_logistic_regression` | Logistic regression and persistence baseline |
| `06_lstm` | LSTM |
| `07_xgboost` | XGBoost |
| `08_tabnet` | TabNet |
| `09_cnn_lstm` | CNN-LSTM |
| `10_model_comparison` | Comparison of the point-wise models |
| `11_graph_data` | Graph construction (500 land nodes, 8-neighbour edges) |
| `12_unet` | U-Net (initial version) |
| `13_gat`, `14_gin`, `15_dgcnn`, `16_stgnn` | Graph neural networks |
| `18_unet_developing` | Developed U-Net (3 seeds, dropout ablation) |
| `19_unet_figures` | Figures for the U-Net |
| `20_feasibility_wb2` | WeatherBench 2 feasibility check; GraphCast 2020; four-hour P90 |
| `25_wb2_other_models` | GraphCast, GenCast and Aurora versus the U-Net |
| `29_download_era5_pressure_levels` | ERA5 z500 and T850 download |
| `31_fourcastnet_evaluation` | FourCastNet versus the U-Net (2021–2024) |
| `34_prepare_era5_single_levels` | ERA5 soil moisture and SST download |
| `36_graph_unet` | Graph U-Net |
| `37_era5_soil_moisture_sst_preprocessing` | Soil moisture and SST preprocessing |
| `38_unet_extra_vars_dataset` | Standardized anomalies of the additional predictors |
| `39_unet_extended` | U-Net with atmospheric predictors (3 configurations × 3 seeds) |

## Data availability

The data are not stored in this repository because of their size. ERA5 is freely available from the [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/) (`reanalysis-era5-single-levels`, `reanalysis-era5-pressure-levels`). Global-model forecasts were taken from [WeatherBench 2](https://weatherbench2.readthedocs.io/) and the NOAA/CIRA AI Weather Prediction reforecast archive. The download notebooks read the CDS API key from a Kaggle Secret; no credentials are stored in the code.

## Report

The full report is in [`report/`](report/).

## Acknowledgements

This work was carried out within the Erasmus+ programme at Bingöl University, in cooperation with the University of Mitrovica "Isa Boletini".
