# Is the survival disadvantage of hormone-treated patients real?

Rotterdam breast cancer cohort, 1978–1993. Notebook: project3_analysis.ipynb. Source and licence: README.md.

## 1. The question

Do patients who received adjuvant hormonal therapy have worse five-year survival by enough to justify treating hormone therapy as a risk marker in a prognostic model — or is the gap explained by the fact that sicker patients were the ones given it?

The decision clause sets the threshold. A prognostic model should carry a variable only if it adds something beyond what is already known. If the gap is entirely nodal burden, the treatment flag is a degraded copy of the node count and including it would mislead.

## 2. The answer

**13.7 percentage points of apparent excess mortality, and all of it is nodal burden.**

Hormone-treated patients died within five years 38.7% of the time against 25.1% for untreated — a gap of +13.7 points (95% CI +7.9 to +19.4). Holding nodal stage constant, the difference is **−3.0 points** (95% CI −8.5 to +3.4): reversed in sign and indistinguishable from nothing. Nine further specifications land between −2.0 and −8.5 points, every one of them below zero.

Hormone therapy should **not** be carried as a risk marker. It is a proxy for nodal stage, and a worse one than nodal stage itself.

## 3. The data

2,982 women who underwent primary surgery for breast cancer at the Erasmus MC / Daniel den Hoed Cancer Center, Rotterdam, between 1978 and 1993, with follow-up to a mid-1990s cut-off. One row is one patient, described at surgery, plus her later follow-up. Published by Royston & Altman (2013) and distributed in the R `survival` package.

The outcome is **five-year mortality** on the 2,837 patients whose five-year status is knowable; 145 (4.9%) censored before five years are excluded. The grouping variable is `hormon` (302 treated, 2,535 not).

What is wrong with it, carried over from an earlier audit of this cohort: `pgr` and `er` record **981 un-run receptor assays as the value 0** and are unusable; `grade` has only two levels; tumour size arrives pre-binned into three text bands; and the file has zero missing cells, which for a 1978–93 hospital register means a prepared extract with unknown exclusions. None of these touch `hormon`, `nodes` or the survival fields.

## 4. The analysis

The naive comparison gives 38.7% against 25.1%, a difference of **+13.7 percentage points** (95% CI +7.9 to +19.4), or **+54% relative** to the untreated baseline.

The obvious objection is that adjuvant therapy was offered on the basis of prognosis. The treated group differs on every characteristic checked: **5.7 mean positive nodes against 2.4**, eight years older (62.3 against 54.2), **+34.5 points more often post-menopausal** (86.8% against 52.3%), **+10.6 points more often grade 3** (82.8% against 72.2%), and **−11.5 points less likely to have received chemotherapy** (9.3% against 20.8%).

The nodal distribution shows something stronger than a shift in averages. **Not one treated patient in this cohort is node-negative**, against 53.7% of the untreated group — and node-negative patients have by far the best survival (13.8% five-year mortality). The naive figure compares a group that is more than half node-negative against one containing none.

Controlling by stratification — nodal bands N0 / N1 (1–3) / N2 (4–9) / N3 (10+), gap measured within each and recombined weighted by stratum size — gives **−3.0 percentage points** (95% CI −8.5 to +3.4). The estimate moves 16.6 points and changes sign.

Within strata, treated patients do slightly *better* in the two best-populated bands: −5.5 points in N1 and −4.9 in N2, with +7.7 in N3 on only 66 treated patients. The aggregate points one way while the two largest subgroups point the other — a Simpson-style reversal, though not a textbook one, since N3 does not reverse.

## 5. Alternatives ruled out

**Chance.** The naive interval, +7.9 to +19.4 points, is well clear of zero at n = 2,837. The groups genuinely differ. That establishes nothing about whether the difference measures hormonal therapy.

**Confounding.** This is the whole story. Nodal stage alone accounts for the entire gap and then some, and every other measured characteristic — age, menopausal status, grade — moves in the same direction.

A structural point deserves its own line: **1,361 untreated node-negative patients have no comparable treated patient anywhere in the data.** This is a failure of common support, not a modelling difficulty. No adjustment can compare those patients to anything; they leave the analysis, and the adjusted estimate is standardised over the remaining 52% of the cohort. Any method that silently produced a number for them — a regression with a `hormon` coefficient, for instance — would be extrapolating into a region with no data.

**Artefact.** Two checks, one of which found something.

Hormonal therapy use rose six-fold over the study period, from 4.2% of patients operated in 1978–83 to 25.1% in 1991–93, so treated patients are concentrated in later years and are partly compared against an earlier standard of care. The fixed five-year horizon defends against the worst of this — an earlier audit showed raw `death` in this cohort is badly confounded with surgery year through differing follow-up length — and restricting to surgery from 1984 onward gives −2.3 points, so the conclusion survives.

The **145 exclusions are differential**: 10.9% of treated patients are dropped against 4.1% of untreated, and 114 of the 145 were operated in 1991–93, where follow-up is shortest and treatment most common. This one cuts *against* the naive finding rather than for it — the excluded patients were alive when last seen, so dropping proportionally more of them from the treated arm makes treated survival look worse than it is.

What cannot be checked: why each patient was or was not treated, beyond the visible nodal indication; dose, duration and adherence, since `hormon` is a bare yes/no; and — most seriously — **receptor status, the actual clinical basis for prescribing this therapy, which this file cannot supply** because its zeros are un-run assays.

## 6. Sensitivity

Ten specifications, all reported. None approaches the naive +13.7, and every one lies below zero.

*Insensitive to arbitrary choices.* How the nodal bands are drawn barely matters — −2.0, −3.0, −2.8 and −2.9 across three, four, five and fine schemes. The era restriction gives −2.3.

*Sensitive to controlling more, always in the same direction.* Adding a second stratification axis pushes the estimate further below zero: grade −4.0, tumour size −2.9, menopausal status −7.0, chemotherapy −8.5. Excluding N3 — the thinnest stratum and the only one where treated patients fared worse — gives −5.2.

That pattern is itself a finding. Every remaining measurable confounder runs the same way as nodal stage, so each one added pulls the adjusted gap further negative. **−3.0 is a conservative estimate**, not a midpoint: the naive gap is not merely explained away, it is over-explained, and nothing here suggests a hidden confounder pointing the other way that could restore +13.7.

**One specification does not span zero, and it should be stated plainly.** Stratifying by nodal stage *and* chemotherapy gives −8.5 points with a 95% interval of −14.3 to −1.3, excluding zero: among patients matched on both nodes and chemotherapy, treated patients did better, not merely no worse. I do not lean on it. It is one of ten specifications, it is the most heavily stratified and so the thinnest-celled, and chemotherapy is a co-treatment decided alongside hormonal therapy rather than a pre-existing patient characteristic, so conditioning on it is not obviously correct. It is reported because it is there.

## 7. Limits

This is an observational cohort and nothing here estimates whether hormonal therapy works. Patients were not randomised; the adjusted −3.0 points must not be read as a treatment effect. The analysis answers only whether the crude gap is informative.

The deepest limit is **confounding by indication that cannot be removed**. Nodal stage is the visible part of why a patient was treated. Receptor status is the main invisible part, and it is unavailable here for a data-quality reason rather than because it was never collected. Clinician judgement and comorbidity are not recorded at all. Adjusting for nodes removes the measurable component and leaves the rest.

**Half the cohort cannot participate in the comparison.** The adjusted figure describes the 52% of patients in strata where both treated and untreated patients exist. It says nothing about node-negative women, who are the majority of the untreated group and the best-prognosis patients in the data.

Other limits: one centre, one era, treatment protocols that predate current practice; `hormon` carries no dose or duration; the N3 stratum rests on 66 treated patients; and five-year mortality is a coarse outcome that ignores *when* within those five years a death occurred.

## 8. What would change my conclusion

- **Usable receptor status.** If the un-run assays were recovered and the adjusted gap moved substantially once receptor status was held constant, the finding that nodal stage explains everything would be wrong — nodes would merely have been standing in for receptors.
- **A treated node-negative group.** The entire N0 stratum is missing from the treated arm, and it covers half the untreated cohort. Data containing node-negative treated patients could show a gap in either direction there.
- **An adjustment that restores the naive estimate.** Every specification tried lands between −2.0 and −8.5. A plausible one landing near +13.7 would overturn the argument.
- **A time-to-event analysis disagreeing with the fixed horizon.** Five-year mortality ignores timing. If treated patients died earlier within those five years, that matters clinically and this outcome would not show it.
- **Evidence on dose or adherence.** If a large share of the treated group did not complete therapy, `hormon` measures intention rather than exposure, and the comparison means something different again.

## The one number

**13.7 percentage points** — the apparent excess five-year mortality among hormone-treated patients, every point of which is accounted for by nodal burden. Percentage points of mortality is the unit the decision is made in: how many more women out of a hundred died.
