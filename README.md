# Project 7 — Hypothesis Testing

## Overview

A hypothesis testing project using Pew Research Center survey data on American parents. The analysis tests whether family size (small: ≤3 children vs. large: >3 children) is associated with differences across eight dimensions of parental experience, using independent samples t-tests at an alpha of 0.01.

## What Was Built

Two notebooks:

- **`parentOpinionsDataPrep.ipynb`** — loads and cleans the Pew `.sav` survey file, outputs `parentOpinions_prepped.csv`
- **`parentOpinionsAnalysis.ipynb`** — runs the full hypothesis testing protocol:
  1. Splits respondents into small-family and large-family groups
  2. Drops rows with missing values or "refused" responses (coded as 9) per variable
  3. Runs `scipy.stats.ttest_ind` for each of eight variables
  4. Reports mean, standard deviation, t-value, p-value, and reject/do-not-reject decision
  5. Plots overlapping histograms showing distributions by family size for each variable

**Variables tested:** Job-Family Balance, Job Satisfaction, Financial Situation, Identity, Social Support, Stress, Weariness, Job Advancement

## Concepts

- Independent samples t-test (`scipy.stats.ttest_ind`)
- Null hypothesis significance testing with α = 0.01
- Cleaning Likert-scale survey data (dropping refusals and NAs)
- Overlapping histogram visualization for group comparisons

## Repository Structure

```
(7) Hypothesis Testing/
├── README.md
└── src/                                     ← Private submodule (code and data)
    ├── parentOpinionsDataPrep.ipynb         ← Data preparation notebook
    ├── parentOpinionsAnalysis.ipynb         ← Hypothesis testing notebook
    ├── parentOpinions.csv                   ← Cleaned survey data
    ├── parentOpinions_prepped.csv           ← Final prepped input
    └── Sep15 data release/                  ← Original Pew Research source files
        ├── Sep15 Parenting_clean.sav
        ├── Sep15 Parenting_methodology.docx
        ├── Sep15 Parenting_questionnaire.docx
        ├── Sep15 Parenting_topline.docx
        └── Sep15 Readme.txt
```
