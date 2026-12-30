# Cookie Cats A/B Test: Should the First Gate Move from Level 30 to Level 40?

## Summary

I analyzed an A/B test with **90,189 players** to evaluate whether moving Cookie Cats' first gate from level 30 (`gate_30`) to level 40 (`gate_40`) improves retention and engagement.

**Recommendation: keep the gate at level 30.** Delaying the gate significantly reduced 7-day retention and did not improve total game rounds.

## Key findings

- **7-day retention:** 19.02% for `gate_30` vs. 18.20% for `gate_40`
  - Difference: **0.82 percentage points]**
  - Two-proportion z-test: **p = 0.0016**
  - Bootstrap 95% CI for the `gate_30` advantage: **[0.32, 1.32] percentage points]**
- **1-day retention:** 44.82% vs. 44.23%
  - Difference: 0.59 percentage points
  - **p = 0.074**, not statistically significant at the 5% level
- **Game rounds:** no statistically reliable difference. The conclusion was unchanged under raw data and exclusion thresholds of 5,000, 1,000, and 500 rounds.
- **Experiment sensitivity:** approximately 87% power for an effect of the observed size; the 80%-power minimum detectable effect was about **0.73 percentage points]**.

For every 100,000 new players, the point estimate implies about **820 fewer day-7 retained players** under `gate_40`, with no compensating increase in engagement.

## Methods

- Dataset validation: missing values, duplicated users, distributions, and outliers
- Sample ratio mismatch check using a chi-square test
- Pre-analysis prediction recorded before calculating group retention
- Two-proportion z-tests for 1-day and 7-day retention
- Bootstrap confidence interval with 10,000 resamples
- Welch's t-test and sensitivity analysis for highly skewed game-rounds data
- Power and minimum detectable effect analysis

## Caveats

- The dataset contains no revenue, payer-conversion, or lifetime-value data, so the full monetization impact cannot be evaluated.
- The group split was 49.6/50.4 (SRM p = 0.0086): a mild imbalance that does not meet the stricter p < 0.001 threshold commonly used to discard an experiment, but should still prompt a randomization/logging check.
- One player recorded 49,854 game rounds in 14 days, which is physically implausible and likely reflects a bot or logging error. Sensitivity analysis shows that this record does not change the game-rounds conclusion.
- Outcomes cover only the first 14 days.

## Repository contents

- `cookie_cats_ab_test.ipynb` — full analysis notebook
- `README.md` — project summary and decision recommendation
- `requirements.txt` — Python dependencies

The raw Kaggle CSV is not included in this repository. Download `cookie_cats.csv` from Kaggle and place it in the project root before running the notebook.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook cookie_cats_ab_test.ipynb
```

Then run all cells from top to bottom.
