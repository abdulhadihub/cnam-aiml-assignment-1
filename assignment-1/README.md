# Assignment 1 — MLP Hyperparameter Study (California Housing)

CNAM · USEEN6 · Group 4 — Abdul Hadi Farooq, Fahad Waseem, Ali Raza

## Files

| File | Content |
|---|---|
| `workbook.ipynb` | Executed notebook: report, seven comparison figures, summary tables, final test result. |
| `report.tex` | Report source, based on the template in `templates/`. |
| `report.pdf` | Compiled report (9 pages): Introduction, Methodology, Results, Conclusion. |
| `figures/` | Seven figures; `figures/report/` holds the untitled copies used in the PDF. |
| `results/` | `runs.csv` (all 23 runs) and `summary.csv` (best setting per parameter). |

## Run

Open `workbook.ipynb` in Google Colab and choose *Runtime → Run all*. No GPU is needed; runtime is
about 15 minutes on a CPU.

To rebuild the report: `pdflatex report.tex` (run twice for the table references).

## Result

Best configuration: 3 hidden layers × 50 neurons, ReLU, Glorot initialisation, Adam with learning
rate 10⁻², batch size 32, retrained with early stopping.

Test set (evaluated once): RMSE 0.527, MAE 0.358, R² 0.789 — about 52 700 USD average error.
