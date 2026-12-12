# icils-iccs-triangulation

Reproducible analysis code for a study triangulating digital information
literacy and civic engagement across two international assessments (ICILS and
ICCS). This repository contains the analysis notebooks and generated outputs
only; it does **not** redistribute the source microdata.

> **Anonymity note.** This repository is prepared for anonymous peer review.
> Author names, affiliations, and the target journal are intentionally omitted.
> Please do not add identifying information to any file in this repository.

## Research question

Does the measurement of digital literacy shape its relationship with civic
behaviour? The study distinguishes two constructs that are often conflated —
*assessed* information-literacy achievement (ICILS CIL) and *self-reported*
information-discernment competence (ICCS items) — and shows that they relate to
civic outcomes differently, including a cross-level (ecological) sign reversal.

## Data

The analysis uses restricted-access international datasets distributed by the
assessment agency:

- ICILS 2013, 2018, 2023 (student files)
- ICCS 2009 (grade 8), 2016, 2022 (student files)

The microdata are **not** included. To reproduce the results, obtain the SAS
(`.sas7bdat`) data from the official repository and place each study in its own
folder under `data/`:

```
data/
  ICILS2023/  ICILS2018/  ICILS2013/
  ICCS2022/   ICCS2016/   ICCS2009/
```

Student files are identified by the standard IEA naming convention
(`bsg*i3` for ICILS 2023 students, `isg*c4` for ICCS 2022 students, etc.).
ICCS 2022 regional-module files (`*b4`) are excluded; ICCS 2009 uses the
grade-8 files under `Data_G8/`.

## Repository structure

```
.
├── data/                 # place source microdata here (not tracked)
├── notebooks/            # analysis notebooks, run in order
│   ├── 01_aggregate.ipynb
│   ├── 02_macro_corr.ipynb
│   ├── 03_multilevel.ipynb
│   ├── 04_gap_decomp.ipynb
│   ├── 05_robustness_T1.ipynb
│   ├── 06_multilevel_pv.ipynb
│   ├── 07_icils_sensitivity.ipynb
│   ├── 08_measurement_invariance.ipynb
│   └── 09_confounder_robustness.ipynb
├── results/
│   ├── figures/          # generated figures (PNG + PDF, 600 dpi, grayscale)
│   └── tables/           # generated CSV tables
├── requirements.txt
└── README.md
```

## Pipeline

Run the notebooks in order; each is self-contained in a single cell and reads
from `../data`, writing to `../results`.

| Notebook | Purpose |
| --- | --- |
| `01_aggregate` | ICILS 2023 country aggregation; validates the weighting logic against published CIL benchmarks. |
| `02_macro_corr` | ICCS 2022 aggregation, panel merge, and country-level correlations; correlation heatmap. |
| `03_multilevel` | Individual-level country fixed-effects models with jackknife replicate-weight standard errors; cross-level reversal figure. |
| `04_gap_decomp` | Decomposition of SES, immigrant, and gender gaps into a discernment-explained component and a residual. |
| `05_robustness_T1` | Robustness panel (2013 x 2009) and a common-country composition check. |
| `06_multilevel_pv` | Confirmatory models: plausible-value civic-knowledge outcome by Rubin's rules, a within-between (Mundlak) test of cross-level heterogeneity, and 95% confidence intervals from jackknife. |
| `07_icils_sensitivity` | ICILS individual-level achievement model and sensitivity analyses (item-direction evidence, missing-data handling, CT-subset robustness). |
| `08_measurement_invariance` | Cross-national comparability of the two discernment items: per-country inter-item correlation and two-item reliability, plus a predictive (slope) invariance check across the 17 countries. |
| `09_confounder_robustness` | Robustness of the individual-level models to measured political interest, prior community participation, and political discussion (citizenship self-efficacy excluded as over-control). |

## Methods notes

- **Weighting.** Country means use the total student weight (`TOTWGTS`);
  achievement uses the mean of five plausible values.
- **Variance estimation.** Individual-level models use country fixed effects
  with jackknife standard errors from 75 replicate weights, following the
  assessment's recommended replication approach. A naive mixed-model optimizer
  collapses the small between-country variance to zero and understates standard
  errors; the replicate-weight approach is used instead.
- **Plausible values.** Achievement outcomes use all five plausible values,
  combined by Rubin's rules (within- plus between-imputation variance).
- **Cross-level testing.** A within-between (Mundlak) specification separates
  the individual-level and country-level slopes of information discernment in a
  single model, with a test of their difference.
- **Item direction.** The ICCS discernment items are recoded so that higher
  values denote stronger competence; the direction is verified empirically in
  `07_icils_sensitivity` against an achievement and a school-learning scale.
- **Measurement comparability.** The two discernment items are weakly correlated
  (mean within-country r = 0.14) and of low composite reliability, indicating two
  distinct facets rather than one reflective scale; they are therefore modelled as
  separate predictors. Predictive (slope) invariance holds in practice: freeing
  the item-outcome slopes by country adds delta-R2 <= 0.006 (`08`).
- **Confounder robustness.** Adding political interest, prior community
  participation, and political discussion leaves the electoral-participation and
  trust associations positive but sharply attenuates the digital-media-engagement
  association (`09`). Citizenship self-efficacy is excluded as a control because it
  correlates 0.74 with the perceived-credibility item (over-control).
- **Figures.** All figures are grayscale, caption-free, and saved as PNG and
  PDF at 600 dpi.

## Requirements

See `requirements.txt`. Python 3.10+ with `pyreadstat`, `pandas`, `numpy`,
`scipy`, `statsmodels`, `matplotlib`, `seaborn`, and the Jupyter stack.

## License

Code is released for review and reproduction. The source microdata remain
subject to the terms of the distributing agency.
