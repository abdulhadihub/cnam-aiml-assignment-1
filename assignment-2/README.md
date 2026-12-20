# Assignment 2 — Time-Series Forecasting with RNNs (Bus and Rail Ridership)

CNAM · USEEN6 · Group 4 — Abdul Hadi Farooq, Fahad Waseem, Ali Raza

## Files

| File | Content |
|---|---|
| `notebook.ipynb` | Executed notebook: preprocessing, EDA, baseline, 26 experiments, multivariate and multi-step forecasting, final test evaluation. |
| `technical_report.tex` | Report source, based on the template in `templates/`. |
| `technical_report.pdf` | Compiled report (10 pages). |
| `experiment_results.csv` | All 26 runs with configuration and metrics (MAE, MAPE, RMSE, training and inference time). |
| `figures/` | Notebook figures; `figures/report/` holds the charts used in the PDF. |

## Run

Open `notebook.ipynb` in Google Colab and choose *Runtime → Run all*. The dataset is downloaded
automatically. No GPU is needed; the 26 training runs take about 9 minutes on a CPU.

To rebuild the report: `pdflatex technical_report.tex` (run twice).

## Results

- Baseline (sequence-to-vector, 1 × 32, tanh, Adam 10⁻³): validation MAE 33,978 passengers,
  against 41,274 for the naive seven-day lag on the same validation targets.
- Best configuration (multivariate: rail, bus, next-day type): MAE 24,828, MAPE 5.30 %,
  RMSE 34,808.
- Test set (evaluated once): MAE 29,770, MAPE 6.08 %, RMSE 48,460.
- 14-day forecasts: recursive MAE 52,799, sequence-to-sequence 56,915, direct 61,066.
