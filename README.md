# Project 3 — Is the survival disadvantage of hormone-treated patients real?

A decision-framed analysis of 2,982 breast cancer patients: how much of the apparent five-year survival gap between hormone-treated and untreated patients survives once nodal stage is held constant.

**Short answer:** none of it. The naive gap is +13.7 percentage points; adjusted for nodal stage it is −3.0 (95% CI −8.5 to +3.4), and ten specifications all land between −2.0 and −8.5.

## Files

| File | What it is |
|---|---|
| REPORT.md | The eight-section write-up. **Start here.** |
| project3_analysis.ipynb | The analysis. Runs top to bottom on a fresh kernel. |

## The data

2,982 women who had primary surgery for breast cancer at the Erasmus MC / Daniel den Hoed Cancer Center, Rotterdam, between 1978 and 1993, followed to a mid-1990s cut-off. One row is one patient at surgery plus her later follow-up.

**Grouping variable:** hormon (adjuvant hormonal therapy, 0/1). **Numeric outcome:** five-year mortality, derived from death and dtime. **Confounders examined:** nodes, grade, size, year of surgery, age, menopausal status, chemotherapy.

**Source.** Published as a reference dataset for survival modelling by:

> Royston, P. and Altman, D.G. (2013). External validation of a Cox prognostic model: principles and methods. *BMC Medical Research Methodology*, 13:33. https://doi.org/10.1186/1471-2288-13-33

Distributed as the rotterdam dataset in the R survival package (Therneau), read here from the Rdatasets mirror:

    https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/survival/rotterdam.csv

**Licence.** The R survival package is LGPL (>= 2); the Rdatasets mirror is GPL-3. Both permit reuse with attribution, given above.

**Privacy.** De-identified. No name, date of birth or address — patients are identified only by a surrogate pid.

## Known data quality problems

Carried over from a prior audit of this cohort (week 1), and stated here because two of them bear directly on the analysis:

- **pgr and er record 981 un-run receptor assays as the value 0.** They are not usable as measured quantities and are not used. This matters: receptor status is the actual clinical basis for prescribing hormonal therapy, so the one variable that would most improve this analysis is the one the file cannot supply.
- **grade takes only the values 2 and 3.** The dataset records no finer scale.
- **size is pre-binned** into three text bands, so tumour diameter is unrecoverable.
- **Zero missing cells**, which for a 1978–93 hospital register means a prepared extract with unknown exclusions.

None of these affect hormon, nodes, death or dtime.

## How to run

Python 3.9+ and network access (the notebook reads the CSV from the URL above).

    pip install numpy pandas matplotlib jupyter
    jupyter notebook project3_analysis.ipynb

Then Kernel → Restart & Run All. About 90 seconds, most of it the bootstrap over ten specifications in the sensitivity section.

Verified on Python 3.13.9, numpy 2.3.5, pandas 3.0.5, matplotlib 3.11.0. The first cell prints the versions in use.

## Reproducibility

Runs clean top to bottom on a fresh kernel; no cell depends on anything defined later. SEED = 42 is set in the setup cell and passed to every bootstrap, all of which use the same replicate count, so a quantity reported in two places gives the same interval in both. Data loads from a documented URL; there are no local or absolute paths.

## A note on common support

1,361 untreated node-negative patients have no comparable treated patient anywhere in the cohort — not one treated patient is node-negative. The adjusted estimate is therefore standardised over the 52% of patients in strata containing both groups, and says nothing about node-negative women. This is a property of the data, not a choice: the stratified estimator skips those strata rather than extrapolating into them, which a regression coefficient would do silently.

## A note on language

This is an observational cohort. Nothing in the analysis estimates whether hormonal therapy works — patients were not randomised, and the adjusted figure is not a treatment effect. The report avoids causal verbs throughout and states this limit explicitly in sections 5 and 7.
