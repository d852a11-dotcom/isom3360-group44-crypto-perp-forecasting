# ISOM3360 Group 44 — Forecasting Crypto Perpetual Futures Returns

HKUST ISOM3360 · Group 44

This repository is the executable notebook for our group project. The task is to predict each coin's 24-hour forward simple return from eight historical price and derivatives features, using a pooled panel regression. The same frozen 24-hour settings are then repeated at a 4-hour horizon as a robustness check. The work follows a purged chronological holdout: data checks, feature construction, baselines, model fitting, validation-only selection, and a final test evaluation.

This code accompanies the report submitted for the course. The report is the official written submission; this repository is provided so the notebook can be read and rerun.

## View the code

- [Open the notebook on GitHub](https://github.com/d852a11-dotcom/isom3360-group44-crypto-perp-forecasting/blob/main/notebooks/ISOM3360_Group44_Crypto_Perp_Forecasting.ipynb)
- [View a rendered version on nbviewer](https://nbviewer.org/github/d852a11-dotcom/isom3360-group44-crypto-perp-forecasting/blob/main/notebooks/ISOM3360_Group44_Crypto_Perp_Forecasting.ipynb)

The notebook in this repository has no saved cell outputs. Tables and figures appear after the notebook is run with the course dataset.

## Project pipeline

```mermaid
flowchart LR
  A[Data] --> B[Features]
  B --> C[Chronological split with purging]
  C --> D[Baselines / OLS / Tree / RF / XGBoost]
  D --> E[Frozen selection]
  E --> F[Test evaluation]
  F --> G[Conclusions]
```

1. Load the supplied hourly panel and check the schema, timestamps, and prices.
2. Build eight lagged features and two forward-return targets.
3. Split unique timestamps 70% / 15% / 15% and purge labels that overlap the next period.
4. Fit baselines, simple and multiple OLS, decision trees, random forests, and XGBoost on the training sample.
5. Select configurations on 24-hour validation RMSE only, then freeze the choice.
6. Refit on eligible pre-test data and evaluate the holdout (and the 4-hour robustness run).
7. Summarise results and state limitations.

## Notebook contents

| Section | Content |
| --- | --- |
| 1. Data understanding and preparation | Hourly panel checks, eight features and two targets, alignment checks |
| 2. Experimental design | Chronological 70/15/15 split with label purging, training-only exploration, shared preprocessing and metrics |
| 3. Model building and validation-only selection | Zero/mean baselines, simple OLS, multiple OLS, decision trees, random forests, XGBoost |
| 4. Performance evaluation | Freeze settings on validation RMSE, refit on pre-test data, evaluate the holdout, comparison figures |
| 5. Conclusions and limitations | Run summary and limits of the study |

## Features and targets

Predictors use source observations no later than time *t*−1. Targets are simple forward returns, *P(t+h)/P(t)*−1.

**Features**

| Feature | Construction |
| --- | --- |
| `mom_4h` | 4-hour return of lagged close |
| `mom_24h` | 24-hour return of lagged close |
| `vol_24h` | 24-hour rolling standard deviation of lagged log returns (`min_periods=12`) |
| `funding` | Lagged funding rate |
| `oi_chg_24h` | 24-hour change in lagged open interest |
| `ls_ratio` | Lagged global account long/short ratio |
| `liq_log_24h` | `log1p` of the 24-hour sum of lagged long and short liquidations (all 24 hours required) |
| `taker_imb_24h` | 24-hour taker buy–sell imbalance (all 24 hours required) |

**Targets**

| Target | Horizon | Role |
| --- | --- | --- |
| `target_24h` | 24 hours | Primary prediction task |
| `target_4h` | 4 hours | Robustness check with the frozen 24-hour configurations |

## Models compared

All listed candidates are fitted on the training sample and scored on the validation sample. Selection uses 24-hour validation RMSE, including the two baselines.

- **Baselines:** a constant-zero forecast and a training-mean forecast
- **Simple OLS:** one feature at a time (raw `mom_24h`, and each of the eight features with 1st/99th-percentile clipping)
- **Multiple OLS:** all eight features, with and without clipping
- **Decision trees:** the library default, plus a small grid over `max_depth` in {3, 6, 10} and `min_samples_leaf` in {50, 200}
- **Random forests:** three specified configurations (varying `n_estimators`, `max_depth`, `min_samples_leaf`, and `max_features`)
- **XGBoost:** a small grid over `max_depth` in {2, 4} and `n_estimators` in {100, 250}, with the other boosting parameters held fixed

Optional clipping, when used, is fitted inside each pipeline on its fitting sample only. Linear models use standardised inputs. Tree models keep native feature scales. The 4-hour run transfers the frozen 24-hour settings and does not retune them.

## Evaluation design

- Split by **unique timestamps**, not by panel rows or individual coins, at **70% / 15% / 15%** (train / validation / test).
- **Purging:** drop training labels that end at or after validation starts, and validation labels that end at or after test starts. A 24-hour target needs 24 hours to mature, so training labels must be fully observable before the next period begins.
- **Selection is validation-only.** Configurations and the overall primary model are chosen on 24-hour validation RMSE before any test prediction is made.
- After freezing, models are refit on the concatenated purged training and validation rows, then scored on the holdout. No test labels are used to update the fitted models.
- Reported regression metrics are **RMSE**, **MAE**, and **R²**. The notebook also records direction accuracy and a descriptive long–short spread; those are not the selection criterion.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── data/
│   └── README.md          # expected CSV columns; the data file is not included
└── notebooks/
    └── ISOM3360_Group44_Crypto_Perp_Forecasting.ipynb
```

## How to run

The notebook was written for **Python 3.11**. A nearby Python 3 version should also work.

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Place the course data file `coinglass_panel_1h.csv` where the notebook can find it:

- beside the notebook, in `notebooks/`, or
- in `notebooks/input/`, or
- in any folder you point to with `ISOM3360_DATA_DIR` (the notebook also looks in `<DATA_DIR>/input/`).

Then open `notebooks/ISOM3360_Group44_Crypto_Perp_Forecasting.ipynb` and run all cells from top to bottom in a fresh kernel. No API key or new market-data download is required.

Generated files are written to `output/` (or to the path in `ISOM3360_OUTPUT_DIR`).

## Data and outputs

The dataset is not included in this repository. It is the course-provided hourly panel; see `data/README.md` for the expected file name and columns.

This copy of the notebook has no pre-computed outputs. Tables, figures, and files such as `validation_results_24h.csv` and `test_results.csv` are produced when the notebook is run.
