# Dataset reference — SUPPORT2 (day-3 extract)

**Source:** UCI Machine Learning Repository — [SUPPORT2](https://archive.ics.uci.edu/dataset/880/support2) (id 880)
**Area:** Health and Medicine
**Study period:** 1989–1991 (phase I) and 1992–1994 (phase II); dataset published 1995
**Creator:** Frank Harrell, Vanderbilt University Department of Biostatistics
**DOI:** 10.3886/ICPSR02957.v2

---

## Overview

SUPPORT2 (*Study to Understand Prognoses Preferences Outcomes and Risks of Treatment*) is a prospective study of **9,105 seriously ill hospitalised adults** across five U.S. medical centres. The original study developed and validated prognostic models for 180-day survival, in order to improve end-of-life decision making.

Patients were enrolled if they had one of nine serious conditions, grouped in this extract into four broad classes (`dzclass`):

| `dzclass` | Underlying conditions |
|---|---|
| `ARF/MOSF` | Acute respiratory failure; multiple organ system failure (with malignancy or with sepsis) |
| `COPD/CHF/Cirrhosis` | Chronic obstructive pulmonary disease; congestive heart failure; liver disease |
| `Cancer` | Colon cancer; lung cancer |
| `Coma` | Coma |

Baseline measurements were recorded at **day 3 of the hospital stay** — the point at which a meaningful prognosis can be made. Data were collected from medical records, personal interviews and the National Death Index.

> **Scope of this file.** This document describes the **25 columns actually present in [`data/support2.csv`](../data/support2.csv)**, which is a subset of the full SUPPORT2 release. Columns of the full dataset that are absent here (`race`, `income`, `dzgroup`, `dnr`, `dnrday`, `wblc`, `pafi`, `alb`, `glucose`, `bun`, `urine`, `aps`, `adls`, `sfdm2`, `charges`, `totcst`, `totmcst`, …) are not documented below.

Column names are normalised to lowercase `snake_case` at the start of the notebook, so `num.co` becomes `num_co`.

---

## Target variable

| Column | Type | Description |
|---|---|---|
| `hospdead` | int | `1` if the patient died **in hospital**, `0` if discharged alive. Positive rate **25.92%**. No missing values. |

---

## Feature schema

### Demographics

| Column | Type | Missing | Description |
|---|---|---|---|
| `age` | float | 0% | Age at enrolment (years) |
| `sex` | str | 5.00% | `"male"` / `"female"`. The literal string `"unknown"` (455 rows) is recoded to missing. |
| `edu` | float | 17.95% | Years of education (discrete) |

### Diagnosis and comorbidities

| Column | Type | Missing | Description |
|---|---|---|---|
| `dzclass` | str | 0% | Broad disease class — see table above |
| `num_co` | int | 0% | Number of comorbid conditions |
| `diabetes` | int | 0% | Diabetes comorbidity flag (0/1) |
| `dementia` | int | 0% | Dementia comorbidity flag (0/1) |
| `ca` | str | 0% | Cancer status: `"no"`, `"yes"` (localised), `"metastatic"` |

### Physiology — measured at day 3

| Column | Type | Missing | Description |
|---|---|---|---|
| `meanbp` | float | 0% | Mean arterial blood pressure (mmHg) |
| `hrt` | float | 0.01% | Heart rate (beats/min) |
| `resp` | float | 0.01% | Respiratory rate (breaths/min) |
| `temp` | float | 0% | Body temperature (°C) |
| `crea` | float | 0.74% | Serum creatinine (mg/dL) — kidney function |
| `sod` | float | 0% | Serum sodium (mEq/L) |
| `bili` | float | 34.99% | Serum bilirubin (mg/dL) — liver function |
| `ph` | float | 29.99% | Arterial blood pH |

### Severity and prognosis scores

| Column | Type | Missing | Description |
|---|---|---|---|
| `scoma` | float | 0.01% | **SUPPORT coma score based on the Glasgow scale, on a $[0, 100]$ scale — higher means deeper impairment.** See the note below. |
| `sps` | float | 0% | SUPPORT Physiology Score — the study's own composite severity index, computed from day-3 physiology |
| `avtisst` | float | 0.90% | Average TISS score over days 3–25 — ICU treatment intensity |
| `hday` | int | 0% | Day in hospital at study entry |
| `adlsc` | float | 0% | Imputed/calibrated ADL score used by the SUPPORT model (higher = more dependent) |
| `adlp` | float | 61.95% | ADL score reported by the **patient** (0–7) |

### Physician and model survival estimates

| Column | Type | Missing | Description |
|---|---|---|---|
| `surv2m` | float | 0% | Estimated 2-month survival probability (0–1) from the SUPPORT prognostic model |
| `surv6m` | float | 0% | Estimated 6-month survival probability (0–1) |

---

## A note on `scoma`

`scoma` is frequently mistaken for a Glasgow Coma Score, which ranges over $[3, 15]$ with **low** values indicating deeper coma. It is not. In SUPPORT2 it is a *derived* severity index on $[0, 100]$ where **high** values indicate deeper impairment.

The data confirm this unambiguously, and the notebook checks all three points in section 1.5.4:

1. The observed support is $[0, 100]$, and 70.3% of patients score exactly `0` — impossible on a scale whose minimum is `3`.
2. The column takes only 11 distinct values, all round numbers — the signature of a look-up table, not of a sum of three sub-scores.
3. Spearman correlation with `hospdead` is **+0.35**. A Glasgow score would correlate *negatively* with mortality.

---

## Modelling caveats

1. **Class imbalance.** `hospdead` is 25.9% positive, a 2.86 : 1 ratio. Accuracy is uninformative: a constant "alive" prediction already scores ~74%.

2. **Leakage candidates.** Four columns are unavailable at day-3 prediction time and are dropped in the notebook:
   - `surv2m`, `surv6m` — outputs of the original SUPPORT prognostic model; they encode the answer by construction.
   - `avtisst` — averaged over days 3–25, i.e. *after* the prediction point.
   - `adlp` — collected from the patient during or after the stay; also 62% missing.

3. **Informative missingness.** `bili` and `ph` are laboratory tests ordered when clinically indicated, so their absence is itself a clinical signal rather than a random omission. The notebook imputes them and flags this as an unmodelled assumption.

4. **Redundancy.** `sps` is a composite of the same day-3 physiology that also appears as raw columns. `ca` and `dzclass` overlap (Cramér's V ≈ 0.61), since `dzclass` contains a `Cancer` level.

5. **Impossible physiological values.** `meanbp`, `hrt` and `resp` contain non-positive readings (0.56%, 0.91% and 0.71% of non-missing values). These are sentinel codes or entry errors — a living patient cannot have a heart rate of zero — and are recoded to missing.

6. **Nominal encoding.** `sex`, `ca` and `dzclass` require one-hot encoding before use in linear or kernel models.
