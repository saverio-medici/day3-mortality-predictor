# Day-3 Mortality Predictor

**Disclaimer:** This is an educational/portfolio project. See [A note of caution](#a-note-of-caution) below.

Predicting **in-hospital mortality** for seriously ill patients from clinical data measured on **day 3** of the hospital stay, using the [SUPPORT2](https://archive.ics.uci.edu/dataset/880/support2) dataset (9,105 patients, UCI Machine Learning Repository).

The model is meant as a **screening tool**: it should flag patients at high risk of dying so they get earlier attention. In this setting a missed death is much worse than a false alarm, and this idea drives most of the choices in the notebook.

---

## Result

Logistic Regression (`C = 0.1`), evaluated over **25 independent stratified 80/20 splits**:

| Metric | Mean | Range (min–max) |
|---|---|---|
| ROC-AUC | **0.857** | 0.841 – 0.877 |
| Recall (deceased) | **0.856** | 0.820 – 0.875 |
| Precision (deceased) | 0.490 | 0.477 – 0.506 |
| F1 (deceased) | 0.623 | 0.605 – 0.637 |

at a decision threshold of **0.38**, chosen on the training set as the highest-precision threshold that still reaches ≥85% recall.

Two things worth highlighting:

- **A single split is not enough.** The `random_state=42` split gives ROC-AUC 0.877, which turns out to be the *highest* of the 25 splits. Reporting only that number would be too optimistic; the honest summary is the mean and range above.
- **The three models tie.** Logistic Regression (0.8481), Random Forest (0.8480) and a tuned RBF SVM (0.8462) are within one cross-fold standard deviation of each other on ROC-AUC. Logistic Regression is chosen for its F1 on the deceased class and its readable coefficients, not because it discriminates better.

---

## What is in the notebook

[`notebooks/mortality_prediction.ipynb`](notebooks/mortality_prediction.ipynb) contains the whole project:

1. **Data cleaning** — name normalisation, `"unknown"` sex recoded as missing, physiologically impossible vital signs (e.g. heart rate ≤ 0) recoded as missing, and a check showing that `scoma` is a $[0, 100]$ coma-severity index, not the $[3, 15]$ Glasgow score the description suggests.
2. **Visualization** — mortality by disease class, by sex and cancer status, and age across education and sex.
3. **Data quality** — class imbalance and the choice of metrics, removal of leakage columns, and a missing-value analysis.
4. **Data analysis** — feature engineering, train/test split, redundancy check (Pearson, Spearman, Cramér's V), imputation strategy, the preprocessing pipeline, hyperparameter tuning, three checks on the design choices, and threshold selection.
5. **Test evaluation** — a single pass on the held-out set, then 25 repeated splits to measure how stable the result is.
6. **Conclusions** — including a list of limitations.

### Avoiding data leakage

Every statistic learned from data (imputation values, scaling, category lists) lives **inside** a scikit-learn `Pipeline`, so during cross-validation it is computed on the training fold only and never sees the validation/test fold. The skewness rule that chooses mean vs median imputation is also computed on the training set only. The engineered features are all row-wise (they depend only on the same patient's other values), so they cannot carry information across the split.

### Negative results, kept in

Three design choices are checked, and none of them turns out to be important — the notebook reports this honestly:

| Question | Answer |
|---|---|
| Does SMOTE or undersampling beat `class_weight='balanced'`? | No — same ROC-AUC. |
| Does `IterativeImputer` beat mode imputation for `edu`? | No — identical. |
| Do the engineered features help? | Only very slightly, within the noise. |

The clearest case is the unweighted baseline: it ranks patients just as well (ROC-AUC 0.848) but catches only 47% of the deaths at threshold 0.5, which is exactly why accuracy is not used to judge the models.

---

## Running it

Requires Python ≥ 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/saverio-medici/day3-mortality-predictor.git
cd day3-mortality-predictor

uv sync                                   # create .venv and install dependencies
uv run jupyter lab notebooks/mortality_prediction.ipynb
```

To re-run the whole notebook and overwrite its outputs:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=3600 notebooks/mortality_prediction.ipynb
```

Full execution takes a few minutes. Every result is reproducible (`random_state=42` throughout).

---

## Project structure

```
day3-mortality-predictor/
├── data/
│   └── support2.csv                  # SUPPORT2 day-3 extract, 9,105 x 25
├── docs/
│   └── dataset.md                    # column-by-column schema and notes
├── notebooks/
│   └── mortality_prediction.ipynb    # the analysis, end to end
├── pyproject.toml                    # dependencies (managed with uv)
├── uv.lock                           # pinned versions for reproducibility
├── LICENSE
└── README.md
```

## Stack

`pandas` · `numpy` · `scikit-learn` · `imbalanced-learn` · `scipy` · `plotnine` · `seaborn` · `matplotlib`

---

## A note of caution

This is a **learning project, not a clinical tool**. The model is trained on a 1990s cohort of critically ill US inpatients and would need to be revalidated before any real use. Its largest coefficient, `sps`, is a severity score the original study built using survival outcomes from this same cohort, so it may not transfer to new data. These points are discussed in section 6.4 of the notebook.

## Data

SUPPORT2, UCI Machine Learning Repository (id 880), created by Frank Harrell (Vanderbilt University Department of Biostatistics). DOI [10.3886/ICPSR02957.v2](https://doi.org/10.3886/ICPSR02957.v2). See [`docs/dataset.md`](docs/dataset.md) for the schema of the extract used here.

<sub><strong>Preprocessing exercise.</strong> I used a 25-column extract to keep the project focused, and deliberately made preprocessing harder by replacing some recorded sex values with <code>unknown</code> and masking some bilirubin and pH measurements. Missing values in this extract therefore include both original gaps and changes made for this exercise.</sub>

## License

[MIT](LICENSE)
