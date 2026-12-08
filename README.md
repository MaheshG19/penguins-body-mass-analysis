# Penguins Species & Body Mass Analysis

Which measured physical characteristics are associated with heavier penguins? This project compares average body mass across species and islands and finds the measurement most strongly correlated with body mass. It reports associations only and makes no causal claims.

## Dataset source

Palmer Penguins, loaded with `sns.load_dataset('penguins')`.
Fallback mirror: https://raw.githubusercontent.com/mwaskom/seaborn-data/master/penguins.csv

Columns used: `species`, `island`, `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`.

## Dependencies

Python 3.9+ with `pandas`, `numpy`, `seaborn`, `matplotlib`, and `jupyter` (see `requirements.txt`).

## Run instructions

```bash
pip install -r requirements.txt
jupyter notebook penguins_analysis.ipynb   # then Kernel > Restart & Run All
```

Or open the notebook in Google Colab and choose Runtime > Run all.

## What the notebook does

1. Loads the data and reports the original row count.
2. Reports missing counts per required column and drops rows missing any of them; reports the cleaned row count.
3. Shows mean, median and sample standard deviation (ddof=1) for the four numeric measurements.
4. Plots a Pearson correlation heatmap for those four columns.
5. Identifies the measurement with the largest absolute correlation with `body_mass_g` (excluding itself) and reports the signed coefficient.
6. Plots two labeled bar charts: mean body mass by species and by island.
7. Prints findings and runs acceptance checks (coefficients within [-1, 1], identified measurement matches the matrix, group means match the chart data).

## Results

| Item | Value |
|---|---|
| Original rows | 344 |
| Cleaned rows | 342 |
| Strongest measurement | flipper_length_mm (r = +0.871) |
| Signed coefficient | +0.871 |
| Species gap in mean body mass | Gentoo average 5,076.0 g vs Adelie 3,700.7 g, a difference of 1,375.3 g. |
| Island gap in mean body mass | Biscoe average 4,716.0 g vs Torgersen 3,706.4 g, a difference of 1,009.6 g. |

## Limitations

- Correlation is not causation. A body measurement correlated with body mass does not mean it causes body mass; both can reflect overall body size.
- Species and island are entangled, so island differences should not be read as an island effect.
- The correlation is pooled across species and linear (Pearson); within-species relationships can differ.
- No regression, causal modelling or dashboard (out of scope).

## Incomplete or unverified checks

None. All acceptance checks in the final notebook cell printed PASS when the notebook was executed on Google Colab on 2026-12-08. The notebook was not tested on other environments.


