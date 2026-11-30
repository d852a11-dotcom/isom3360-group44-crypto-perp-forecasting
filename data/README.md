# Data

The raw dataset is **not included** in this repository.

## Expected file

The notebook looks for a CSV named:

```text
coinglass_panel_1h.csv
```

It searches two locations, relative to `ISOM3360_DATA_DIR` (default: the current working directory when the notebook runs):

1. `<DATA_DIR>/coinglass_panel_1h.csv`
2. `<DATA_DIR>/input/coinglass_panel_1h.csv`

You can also set the environment variable `ISOM3360_DATA_DIR` to the folder that contains the file, or to the folder that contains an `input/` subdirectory with the file inside.

An optional coverage file, `coinglass_coverage.csv`, may sit next to the panel CSV. The notebook still runs if that file is absent.

## Required columns

The notebook checks that the panel CSV contains these columns (`required` in the data-loading cell):

| Column | Role |
| --- | --- |
| `time` | Hourly timestamp (parsed as UTC) |
| `symbol` | Coin identifier |
| `price_close` | Close price |
| `funding_close` | Funding rate |
| `oi_close` | Open interest |
| `ls_global_account_long_short_ratio` | Global account long/short ratio |
| `liq_long_liquidation_usd` | Long liquidations (USD) |
| `liq_short_liquidation_usd` | Short liquidations (USD) |
| `taker_taker_buy_volume_usd` | Taker buy volume (USD) |
| `taker_taker_sell_volume_usd` | Taker sell volume (USD) |

The eight model features and the two forward-return targets are built from these columns inside the notebook. They are not expected as raw CSV fields.

Place the CSV in one of the locations above before running the notebook. Generated results are written to `output/` (or to the path in `ISOM3360_OUTPUT_DIR`).
