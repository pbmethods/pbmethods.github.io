# How much of an interviewer's looks rating is grooming and personality? (Add Health MTMM)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-29.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/looks-halo/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `looks_halo_decomposition.py`

```text
How much of an interviewer's "physical attractiveness" rating is really grooming and personality? Add Health.

Data: Add Health (ICPSR 21600) public-use in-home interviews, Waves I (1994-95), II (1996), III (2001-02) and IV
(2008-09). After each interview the interviewer rated the respondent on three 1-5 scales: physical attractiveness
(H{k}IR1), personality attractiveness (H{k}IR2), grooming (H{k}IR3). Codes outside 1-5 are missing. Sex = BIO_SEX.
Each wave was rated by a different interviewer (Waves I and II, a year apart, may sometimes share one; the public
files do not say).

Design: 3 traits x 4 raters is a multitrait-multimethod (MTMM) layout (Campbell & Fiske 1959). Correlations
(Pearson, unweighted, pairwise-complete) fall into three kinds:
  same rater, different trait     e.g. looks W3 with grooming W3: shared trait + the rater's halo
  different rater, same trait     e.g. looks W3 with looks W4: the stable trait only (plus real change over time)
  different rater, different trait e.g. looks W3 with grooming W4: overlap of the stable traits only
How much grooming and personality explain looks, as a Shapley (LMG) decomposition of R-squared from a linear
regression of looks on grooming and personality. With two predictors: unique_G = R2 - R2(P only),
unique_P = R2 - R2(G only), shared = R2 - unique_G - unique_P; Shapley share of G = unique_G + shared / 2. (A SHAP
analysis of a linear model with these inputs gives the same split.) Three versions:
  1 Same rater       looks, grooming and personality all from one visit; averaged over the four waves.
                     Includes the rater's halo.
  2 Other rater      looks at wave t explained by grooming and personality rated at a different wave s (another
                     interviewer); computed from the average cross-wave correlations over all ordered pairs s != t.
                     No shared halo, but each rating's own noise caps R2.
  3 Stable traits    latent correlations between the person-level traits, from version 2's correlations corrected for
                     each trait's cross-rater reliability: r(L,G) = mean r(L_s, G_t) / sqrt(mean r(L_s, L_t) *
                     mean r(G_s, G_t)), over pairs s != t. This removes halo and rater noise, leaving what persists
                     about a person across interviewers and years. The decomposition then uses the 3x3 latent
                     correlation matrix.
Sensitivity: version 3 using only the adult waves (III-IV pair), and excluding the possibly-same-rater I-II pair.
95% intervals: bootstrap over respondents (400 draws). Run separately for men and women and pooled.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/looks_gaps/looks_halo_decomposition.py [--chart]
Writes looks_halo_mtmm.csv and looks_halo_decomposition.csv next to this script; with --chart, the chart's _wm copy
to ~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in Unwatermarked graphs/Gender differences/).
```

### `looks_turnaround.py`

```text
If a sloppy, irritable person cleaned up and was pleasant, what looks rating would they get? Add Health.

Data: Add Health (ICPSR 21600) public-use in-home interviews, Waves I-IV (1994-2009). After each interview the
interviewer rated the respondent 1-5 on physical attractiveness (H{k}IR1), personality attractiveness (H{k}IR2) and
grooming (H{k}IR3); codes outside 1-5 are missing. A different interviewer usually rated each wave, and most people
were rated at 3-4 waves, so the same person is seen by several strangers on different days.

Design: same-person comparisons across visits.
  "Off" visit   the interviewer rated grooming 1-2 (poorly groomed) or personality 1-2 (unattractive), or both.
                Requiring both is rare (274 visits), so the main version uses either; the both-low version is in the
                CSV.
  Starting rating  the looks rating given at that off visit (1-5).
  Other visit   every other wave in which the same person was rated, classified by that visit's grooming (G) and
                personality (P): still off (G<=2 and P<=2), average (G=3, P=3), good (G>=4 and P>=4), maxed (G=5, P=5).
Statistic: the mean looks rating at the other visit, by starting rating and other-visit type. Each (off, other) pair
of visits counts once; 95% intervals come from a person-level bootstrap (resampling respondents, 1,000 draws). The
comparison groups double as the control for regression to the mean: "still off" and "average" visits show where the
same people land without the turnaround.
Cross-check: a person fixed-effects regression of the looks rating on grooming and personality (dummies for each
level, 3 = reference) plus wave dummies, on everyone rated at 2+ waves. The predicted within-person gain from G=P=2 to
G=P=5 is reported.
What this measures: the looks rating a stranger gives you, which by construction includes the halo of how you come
across that day. It does not say faces change. Grooming and personality are also rated by the same stranger, so
"good" visits partly mean "this interviewer liked you".

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/looks_gaps/looks_turnaround.py [--chart]
Writes looks_turnaround.csv next to this script; with --chart, the chart's _wm copy to
~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in Unwatermarked graphs/Gender differences/).
```

## Results

### `looks_halo_mtmm.csv`

|  | L1 | G1 | P1 | L2 | G2 | P2 | L3 | G3 | P3 | L4 | G4 | P4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| L1 | 1.000 | 0.521 | 0.579 | 0.302 | 0.241 | 0.201 | 0.183 | 0.137 | 0.130 | 0.130 | 0.141 | 0.082 |
| G1 | 0.521 | 1.000 | 0.476 | 0.278 | 0.337 | 0.237 | 0.156 | 0.172 | 0.114 | 0.105 | 0.180 | 0.096 |
| P1 | 0.579 | 0.476 | 1.000 | 0.205 | 0.207 | 0.262 | 0.115 | 0.123 | 0.145 | 0.079 | 0.104 | 0.084 |
| L2 | 0.302 | 0.278 | 0.205 | 1.000 | 0.515 | 0.561 | 0.213 | 0.174 | 0.138 | 0.132 | 0.139 | 0.065 |
| G2 | 0.241 | 0.337 | 0.207 | 0.515 | 1.000 | 0.490 | 0.151 | 0.171 | 0.090 | 0.089 | 0.168 | 0.065 |
| P2 | 0.201 | 0.237 | 0.262 | 0.561 | 0.490 | 1.000 | 0.131 | 0.120 | 0.135 | 0.074 | 0.111 | 0.076 |
| L3 | 0.183 | 0.156 | 0.115 | 0.213 | 0.151 | 0.131 | 1.000 | 0.499 | 0.564 | 0.160 | 0.193 | 0.081 |
| G3 | 0.137 | 0.172 | 0.123 | 0.174 | 0.171 | 0.120 | 0.499 | 1.000 | 0.420 | 0.138 | 0.236 | 0.118 |
| P3 | 0.130 | 0.114 | 0.145 | 0.138 | 0.090 | 0.135 | 0.564 | 0.420 | 1.000 | 0.102 | 0.154 | 0.115 |
| L4 | 0.130 | 0.105 | 0.079 | 0.132 | 0.089 | 0.074 | 0.160 | 0.138 | 0.102 | 1.000 | 0.370 | 0.574 |
| G4 | 0.141 | 0.180 | 0.104 | 0.139 | 0.168 | 0.111 | 0.193 | 0.236 | 0.154 | 0.370 | 1.000 | 0.325 |
| P4 | 0.082 | 0.096 | 0.084 | 0.065 | 0.065 | 0.076 | 0.081 | 0.118 | 0.115 | 0.574 | 0.325 | 1.000 |

### `looks_halo_decomposition.csv`

| sex | spec | version | stat | est | lo95 | hi95 |
|---|---|---|---|---|---|---|
| men | all pairs | same rater | R2 | 0.371 | 0.351 | 0.392 |
| men | all pairs | same rater | shap_G | 0.132 | 0.117 | 0.147 |
| men | all pairs | same rater | r_GP | 0.418 | 0.392 | 0.438 |
| men | all pairs | other rater | shared | 0.009 | 0.007 | 0.012 |
| men | all pairs | other rater | r_LP | 0.111 | 0.092 | 0.129 |
| men | all pairs | stable traits | unique_P | 0.079 | 0.017 | 0.168 |
| men | all pairs | stable traits | r_LG | 0.746 | 0.682 | 0.807 |
| men | all pairs | stable traits | rel_G | 0.194 | 0.172 | 0.217 |
| men | adult waves III-IV | stable traits | unique_P | 1.863 | 0.002 | 55.676 |
| men | adult waves III-IV | stable traits | r_LG | 0.778 | 0.616 | 0.922 |
| men | adult waves III-IV | stable traits | rel_G | 0.205 | 0.168 | 0.248 |
| men | excl. I-II pair | stable traits | unique_P | 0.097 | 0.013 | 0.232 |
| men | excl. I-II pair | stable traits | r_LG | 0.740 | 0.665 | 0.820 |
| men | excl. I-II pair | stable traits | rel_G | 0.167 | 0.141 | 0.190 |
| women | all pairs | same rater | unique_P | 0.162 | 0.144 | 0.180 |
| women | all pairs | same rater | r_LG | 0.484 | 0.463 | 0.503 |
| women | all pairs | other rater | unique_G | 0.017 | 0.014 | 0.022 |
| women | all pairs | other rater | shap_P | 0.006 | 0.004 | 0.009 |
| women | all pairs | stable traits | R2 | 0.731 | 0.670 | 0.826 |
| women | all pairs | stable traits | shap_G | 0.485 | 0.414 | 0.575 |
| women | all pairs | stable traits | r_GP | 0.712 | 0.648 | 0.774 |
| women | adult waves III-IV | stable traits | R2 | 0.825 | 0.657 | 1.256 |
| women | adult waves III-IV | stable traits | shap_G | 0.655 | 0.468 | 0.977 |
| women | adult waves III-IV | stable traits | r_GP | 0.724 | 0.617 | 0.868 |
| women | excl. I-II pair | stable traits | R2 | 0.735 | 0.639 | 0.802 |
| women | excl. I-II pair | stable traits | shap_G | 0.489 | 0.395 | 0.581 |
| women | excl. I-II pair | stable traits | r_GP | 0.719 | 0.646 | 0.788 |
| all | all pairs | same rater | R2 | 0.391 | 0.375 | 0.406 |
| all | all pairs | same rater | shap_G | 0.146 | 0.136 | 0.156 |
| all | all pairs | same rater | r_GP | 0.428 | 0.413 | 0.442 |
| all | all pairs | other rater | shared | 0.011 | 0.009 | 0.013 |
| all | all pairs | other rater | r_LP | 0.117 | 0.104 | 0.129 |
| all | all pairs | stable traits | unique_P | 0.031 | 0.009 | 0.065 |
| all | all pairs | stable traits | r_LG | 0.817 | 0.778 | 0.849 |
| all | all pairs | stable traits | rel_G | 0.211 | 0.196 | 0.227 |
| all | adult waves III-IV | stable traits | unique_P | 0.003 | 0.000 | 0.157 |
| all | adult waves III-IV | stable traits | r_LG | 0.853 | 0.748 | 0.953 |
| all | adult waves III-IV | stable traits | rel_G | 0.236 | 0.208 | 0.260 |
| all | excl. I-II pair | stable traits | unique_P | 0.032 | 0.007 | 0.080 |
| all | excl. I-II pair | stable traits | r_LG | 0.818 | 0.779 | 0.853 |
| all | excl. I-II pair | stable traits | rel_G | 0.185 | 0.169 | 0.205 |

_Every 4th row of 162 shown; full file: [looks_halo_decomposition.csv](looks_halo_decomposition.csv)._

### `looks_turnaround.csv`

| start | other | n_pairs | n_people | mean | pct45 | pct5 | lo95 | hi95 | off_definition |
|---|---|---|---|---|---|---|---|---|---|
| 1 | average | 149 | 112 | 3.040 | 14.765 | 0.671 | 2.949 | 3.138 | either low |
| 1 | good | 302 | 176 | 4.169 | 86.093 | 35.762 | 4.074 | 4.260 | either low |
| 1 | maxed | 74 | 57 | 4.527 | 93.243 | 70.270 | 4.262 | 4.765 | either low |
| 1 | still off | 16 | 15 | 2.188 | 18.750 | 6.250 | 1.647 | 2.857 | either low |
| 2 | average | 456 | 279 | 2.969 | 8.333 | 0.219 | 2.923 | 3.016 | either low |
| 2 | good | 189 | 146 | 3.857 | 71.429 | 17.460 | 3.739 | 3.975 | either low |
| 2 | maxed | 31 | 26 | 4.323 | 90.323 | 51.613 | 3.975 | 4.640 | either low |
| 2 | still off | 51 | 35 | 1.902 | 0.000 | 0.000 | 1.690 | 2.167 | either low |
| 3 | average | 763 | 483 | 3.092 | 13.499 | 0.786 | 3.054 | 3.126 | either low |
| 3 | good | 420 | 298 | 4.000 | 80.238 | 22.143 | 3.929 | 4.077 | either low |
| 3 | maxed | 50 | 42 | 4.640 | 96.000 | 68.000 | 4.463 | 4.795 | either low |
| 3 | still off | 72 | 57 | 2.375 | 5.556 | 0.000 | 2.151 | 2.578 | either low |
| 4 | average | 172 | 118 | 3.227 | 26.163 | 2.907 | 3.128 | 3.326 | either low |
| 4 | good | 156 | 114 | 4.186 | 87.179 | 33.974 | 4.080 | 4.295 | either low |
| 4 | maxed | 26 | 22 | 4.654 | 92.308 | 80.769 | 4.333 | 4.913 | either low |
| 4 | still off | 21 | 21 | 2.048 | 9.524 | 0.000 | 1.750 | 2.412 | either low |
| 5 | average | 20 | 15 | 3.600 | 45.000 | 15.000 | 3.304 | 4.000 | either low |
| 5 | good | 34 | 22 | 4.176 | 82.353 | 41.176 | 3.773 | 4.520 | either low |
| 5 | maxed | 13 | 9 | 4.769 | 100.000 | 76.923 | 4.375 | 5.000 | either low |
| 5 | still off | 2 | 2 | 3.500 | 50.000 | 0.000 | 3.000 | 4.000 | either low |
| 1 | average | 38 | 28 | 2.816 | 2.632 | 0.000 | 2.667 | 2.971 | both low |
| 1 | good | 30 | 22 | 4.033 | 83.333 | 20.000 | 3.809 | 4.250 | both low |
| 1 | maxed | 6 | 4 | 4.333 | 100.000 | 33.333 | 4.000 | 5.000 | both low |
| 1 | still off | 8 | 7 | 1.750 | 0.000 | 0.000 | 1.333 | 2.000 | both low |
| 2 | average | 134 | 86 | 3.000 | 9.701 | 0.000 | 2.917 | 3.079 | both low |
| 2 | good | 37 | 31 | 3.784 | 67.568 | 21.622 | 3.459 | 4.111 | both low |
| 2 | maxed | 6 | 6 | 3.667 | 66.667 | 33.333 | 2.250 | 4.750 | both low |
| 2 | still off | 11 | 9 | 1.545 | 0.000 | 0.000 | 1.000 | 2.000 | both low |
| 3 | average | 68 | 47 | 3.074 | 11.765 | 0.000 | 2.981 | 3.171 | both low |
| 3 | good | 26 | 22 | 4.077 | 80.769 | 30.769 | 3.750 | 4.379 | both low |
| 3 | maxed | 3 | 3 | 4.667 | 100.000 | 66.667 | 4.000 | 5.000 | both low |
| 3 | still off | 11 | 6 | 2.909 | 0.000 | 0.000 | 2.598 | 3.000 | both low |
| 4 | average | 11 | 9 | 3.364 | 36.364 | 9.091 | 2.875 | 3.875 | both low |
| 4 | good | 9 | 7 | 4.000 | 77.778 | 22.222 | 3.555 | 4.571 | both low |
| 4 | maxed | 1 | 1 | 5.000 | 100.000 | 100.000 | 5.000 | 5.000 | both low |
| 5 | average | 1 | 1 | 4.000 | 100.000 | 0.000 | 4.000 | 4.000 | both low |
| 5 | good | 3 | 3 | 4.667 | 100.000 | 66.667 | 4.000 | 5.000 | both low |
| 5 | maxed | 1 | 1 | 5.000 | 100.000 | 100.000 | 5.000 | 5.000 | both low |

## Notes and caveats

# Caveats: looks vs grooming vs personality (Add Health interviewer ratings)

- **The "stable traits" estimates rest on small numbers.** Different interviewers barely agree. The average
  cross-wave correlation for the same trait is 0.19 for looks, 0.21 for grooming and 0.14 for personality. Dividing
  by numbers that small amplifies sampling noise, which is why the bootstrap 95% interval for "looks alone" is wide
  (men 28-43%, women 17-33%).
- **The split between "grooming only" and "personality only" is not robust.** In the stable-traits version, men split
  about evenly while women load on grooming. Within the intervals, either could be anywhere from near 0 to about 25%.
  The robust findings are the combined share (about 70%) and the large part that can't be split between grooming and
  personality.
- **Restricting to the adult waves is unidentified for men.** Using only the Wave III-IV pair, men's stable
  personality reliability is 0.08 and the corrected correlation matrix is not positive definite (R² > 1). For women
  and pooled, it gives about 73-83% explained, close to the main result.
- **Real change adds noise.** Cross-wave correlations also reflect people changing between ages 12 and 32. The
  correction assumes looks, grooming and personality change at similar rates. If looks are more stable than grooming,
  the shared share is overstated.
- **The method is not a full factor model.** The correction is Campbell-Fiske style, built from average correlations,
  not a fitted trait-method model, and it treats each wave's interviewer as a separate method. Waves I and II were a
  year apart and may sometimes share an interviewer. Dropping that pair changes nothing (R² 0.70 vs 0.70 pooled).
- **"Looks alone" is looks as a stranger sees it in a home visit:** face, build and the person in front of them. It
  is not a photo rating.
- **Shapley shares are for a linear model.** SHAP values of the same linear model give the same split. A nonlinear
  model would split things somewhat differently.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `looks_halo_decomposition.py`

```python
"""How much of an interviewer's "physical attractiveness" rating is really grooming and personality? Add Health.

Data: Add Health (ICPSR 21600) public-use in-home interviews, Waves I (1994-95), II (1996), III (2001-02) and IV
(2008-09). After each interview the interviewer rated the respondent on three 1-5 scales: physical attractiveness
(H{k}IR1), personality attractiveness (H{k}IR2), grooming (H{k}IR3). Codes outside 1-5 are missing. Sex = BIO_SEX.
Each wave was rated by a different interviewer (Waves I and II, a year apart, may sometimes share one; the public
files do not say).

Design: 3 traits x 4 raters is a multitrait-multimethod (MTMM) layout (Campbell & Fiske 1959). Correlations
(Pearson, unweighted, pairwise-complete) fall into three kinds:
  same rater, different trait     e.g. looks W3 with grooming W3: shared trait + the rater's halo
  different rater, same trait     e.g. looks W3 with looks W4: the stable trait only (plus real change over time)
  different rater, different trait e.g. looks W3 with grooming W4: overlap of the stable traits only
How much grooming and personality explain looks, as a Shapley (LMG) decomposition of R-squared from a linear
regression of looks on grooming and personality. With two predictors: unique_G = R2 - R2(P only),
unique_P = R2 - R2(G only), shared = R2 - unique_G - unique_P; Shapley share of G = unique_G + shared / 2. (A SHAP
analysis of a linear model with these inputs gives the same split.) Three versions:
  1 Same rater       looks, grooming and personality all from one visit; averaged over the four waves.
                     Includes the rater's halo.
  2 Other rater      looks at wave t explained by grooming and personality rated at a different wave s (another
                     interviewer); computed from the average cross-wave correlations over all ordered pairs s != t.
                     No shared halo, but each rating's own noise caps R2.
  3 Stable traits    latent correlations between the person-level traits, from version 2's correlations corrected for
                     each trait's cross-rater reliability: r(L,G) = mean r(L_s, G_t) / sqrt(mean r(L_s, L_t) *
                     mean r(G_s, G_t)), over pairs s != t. This removes halo and rater noise, leaving what persists
                     about a person across interviewers and years. The decomposition then uses the 3x3 latent
                     correlation matrix.
Sensitivity: version 3 using only the adult waves (III-IV pair), and excluding the possibly-same-rater I-II pair.
95% intervals: bootstrap over respondents (400 draws). Run separately for men and women and pooled.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/looks_gaps/looks_halo_decomposition.py [--chart]
Writes looks_halo_mtmm.csv and looks_halo_decomposition.csv next to this script; with --chart, the chart's _wm copy
to ~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in Unwatermarked graphs/Gender differences/).
"""
import itertools
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
AH = HERE.parent / "us_public_data" / "Add Health - ICPSR_21600"
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = "Gender differences"
NAME = "looks_halo_decomposition"
TRAITS = {1: "L", 2: "P", 3: "G"}  # looks, personality, grooming
FULL = {"L": "Looks", "P": "Personality", "G": "Grooming"}
WAVES = {1: "DS0001", 2: "DS0005", 3: "DS0008", 4: "DS0022"}
B = 400
RNG = np.random.default_rng(5)


def load():
    d = pd.read_stata(next((AH / "DS0001").glob("*.dta")), columns=["AID", "BIO_SEX"], convert_categoricals=False)
    d = d[d.BIO_SEX.isin([1, 2])]
    for k, ds in WAVES.items():
        cols = [f"H{k}IR{i}" for i in TRAITS]
        w = pd.read_stata(next((AH / ds).glob("*.dta")), columns=["AID"] + cols, convert_categoricals=False)
        w = w.rename(columns={f"H{k}IR{i}": f"{t}{k}" for i, t in TRAITS.items()})
        d = d.merge(w, on="AID", how="left")
    for c in d.columns[2:]:
        d[c] = d[c].where(d[c].between(1, 5))
    return d


def r2(R, y, xs):
    """R-squared of y on xs from a correlation matrix (dict-like R[a][b])."""
    if not xs:
        return 0.0
    Rxx = np.array([[R[a][b] for b in xs] for a in xs])
    rxy = np.array([R[a][y] for a in xs])
    return float(rxy @ np.linalg.solve(Rxx, rxy))


def shapley(R):
    full, g, p = r2(R, "L", ["G", "P"]), r2(R, "L", ["G"]), r2(R, "L", ["P"])
    ug, up = full - p, full - g
    return dict(R2=full, unique_G=ug, unique_P=up, shared=full - ug - up, shap_G=ug + (full - ug - up) / 2,
                shap_P=up + (full - ug - up) / 2, r_LG=R["L"]["G"], r_LP=R["L"]["P"], r_GP=R["G"]["P"])


def versions(d, pairs=None):
    C = d.iloc[:, 2:].corr()
    waves = [1, 2, 3, 4]
    pairs = pairs or [(s, t) for s in waves for t in waves if s != t]
    out = {}
    # 1 same rater: average same-wave correlations
    same = {a: {b: (1.0 if a == b else np.nanmean([C.loc[f"{a}{k}", f"{b}{k}"] for k in waves])) for b in "LGP"}
            for a in "LGP"}
    out["same rater"] = shapley(same)
    # 2 other rater: average cross-wave correlations (predictors share a wave s, outcome at t)
    def xw(a, b):
        return np.nanmean([C.loc[f"{a}{s}", f"{b}{t}"] for s, t in pairs])
    other = {a: {b: 1.0 if a == b else None for b in "LGP"} for a in "LGP"}
    gp_same = np.nanmean([C.loc[f"G{s}", f"P{s}"] for s in waves])  # predictors come from one visit
    other["L"]["G"] = other["G"]["L"] = xw("L", "G")
    other["L"]["P"] = other["P"]["L"] = xw("L", "P")
    other["G"]["P"] = other["P"]["G"] = gp_same
    out["other rater"] = shapley(other)
    # 3 stable traits: disattenuate cross-rater correlations by cross-rater reliabilities
    rel = {a: xw(a, a) for a in "LGP"}
    lat = {a: {b: 1.0 if a == b else min(0.999, xw(a, b) / np.sqrt(rel[a] * rel[b])) for b in "LGP"} for a in "LGP"}
    for a in "LGP":
        for b in "LGP":
            if a != b:
                lat[a][b] = lat[b][a] = (lat[a][b] + lat[b][a]) / 2  # symmetrize s->t vs t->s
    o = shapley(lat)
    o.update({f"rel_{a}": rel[a] for a in "LGP"})
    out["stable traits"] = o
    return out


def run(d):
    rows = []
    specs = {"all pairs": None, "adult waves III-IV": [(3, 4), (4, 3)],
             "excl. I-II pair": [(s, t) for s in range(1, 5) for t in range(1, 5) if s != t and {s, t} != {1, 2}]}
    for sex, g in (("men", d[d.BIO_SEX == 1]), ("women", d[d.BIO_SEX == 2]), ("all", d)):
        for spec, pairs in specs.items():
            est = versions(g, pairs)
            boots = [versions(g.iloc[RNG.integers(0, len(g), len(g))], pairs) for _ in range(B if spec == "all pairs"
                                                                                               else 100)]
            for v, e in est.items():
                if spec != "all pairs" and v != "stable traits":
                    continue
                for k, val in e.items():
                    bs = np.array([b[v][k] for b in boots])
                    rows.append(dict(sex=sex, spec=spec, version=v, stat=k, est=val,
                                     lo95=np.nanpercentile(bs, 2.5), hi95=np.nanpercentile(bs, 97.5)))
    return pd.DataFrame(rows)


def chart(d, res):
    pb.apply()
    fig = plt.figure(figsize=(13, 6.6))
    axA = fig.add_axes([0.05, 0.17, 0.36, 0.60])
    axB = fig.add_axes([0.52, 0.17, 0.45, 0.60])

    # A: MTMM matrix, ordered by wave (rater) then trait
    order = [f"{t}{k}" for k in range(1, 5) for t in "LGP"]
    C = d[order].corr().values
    from matplotlib.colors import LinearSegmentedColormap
    cmap = LinearSegmentedColormap.from_list("navy", ["#fcfcfb", "#8fa9cf", "#4a6ea3", "#1a3263"])
    M = np.where(np.eye(12, dtype=bool), np.nan, C)
    axA.imshow(M, cmap=cmap, vmin=0, vmax=0.65)
    for i, j in itertools.product(range(12), range(12)):
        if i != j:
            v = C[i, j]
            axA.text(j, i, f"{v:.2f}"[1:] if v >= 0 else f"{v:.2f}", ha="center", va="center", fontsize=6.3,
                     color="white" if v > 0.4 else pb.INK)
    for k in range(4):
        axA.add_patch(plt.Rectangle((3 * k - 0.5, 3 * k - 0.5), 3, 3, fill=False, ec=pb.RED, lw=1.6))
    axA.set_xticks(range(12))
    axA.set_xticklabels([o[0] for o in order], fontsize=8.5)
    axA.set_yticks(range(12))
    axA.set_yticklabels([o[0] for o in order], fontsize=8.5)
    for k, lab in enumerate(["Wave I", "Wave II", "Wave III", "Wave IV"]):
        axA.text(3 * k + 1, -0.75, lab, ha="center", va="bottom", fontsize=8.5, color=pb.INK2)
        axA.text(-1.6, 3 * k + 1, lab, ha="right", va="center", fontsize=8.5, color=pb.INK2, rotation=90)
    for s_ in axA.spines.values():
        s_.set_visible(False)
    axA.tick_params(length=0, colors=pb.INK2)
    axA.set_title("A  Same interviewer (red boxes) vs different interviewers", loc="left", fontsize=12,
                  fontweight="bold", color=pb.INK, pad=30)
    axA.grid(False)

    # B: Shapley decomposition of looks variance
    lab = {"same rater": "Same interviewer\nrates all three", "other rater": "Another interviewer\nrates groom. & pers.",
           "stable traits": "What different\ninterviewers agree on\n(halo & noise removed)"}
    parts = [("unique_G", "Grooming only", pb.GRAYS[0]), ("unique_P", "Personality only", pb.GRAYS[1]),
             ("shared", "Grooming + personality\n(can't be split)", pb.GRAYS[2])]
    ys, yt = [], []
    y = 0
    for v in ("same rater", "stable traits"):
        y += 0.55  # room for the group header
        for sex in ("men", "women"):
            ys.append((v, sex, y))
            y += 0.85
        y += 0.55
    r = res[res.spec == "all pairs"].set_index(["sex", "version", "stat"])
    for v, sex, yy in ys:
        left = 0
        for key, nm, c in parts:
            val = max(0, 100 * r.loc[(sex, v, key), "est"])
            axB.barh(yy, val, left=left, height=0.68, color=c, ec=pb.SURFACE, lw=1)
            left += val
        rest = 100 - left
        axB.barh(yy, rest, left=left, height=0.68, color=pb.RED if v == "stable traits" else pb.MUTE,
                 ec=pb.SURFACE, lw=1)
        lo, hi = 100 * (1 - r.loc[(sex, v, "R2"), "hi95"]), 100 * (1 - r.loc[(sex, v, "R2"), "lo95"])
        axB.text(left + 1.2, yy, f"{rest:.0f}%  ({lo:.0f}-{hi:.0f})", va="center", fontsize=9.5, fontweight="bold",
                 color="white" if v == "stable traits" else pb.INK)
        axB.text(-1.5, yy, sex.capitalize(), va="center", ha="right", fontsize=9.5, color=pb.INK)
    for v in ("same rater", "stable traits"):
        yy = np.mean([q for vv, _, q in ys if vv == v])
        yy = min(q for vv, _, q in ys if vv == v) - 0.55
        axB.text(0, yy, lab[v].replace("\n", " "), va="center", ha="left", fontsize=10.5, color=pb.INK,
                 fontweight="bold")
    axB.set_xlim(0, 100)
    axB.set_ylim(y - 0.3, -1.0)
    axB.set_yticks([])
    axB.set_xlabel("Share of the variation in the looks rating (%)", color=pb.INK2)
    axB.xaxis.grid(True, color=pb.GRID, lw=0.8)
    axB.set_axisbelow(True)
    for s_ in axB.spines.values():
        s_.set_visible(False)
    axB.tick_params(colors=pb.INK2)
    hx = 0
    for key, nm, c in parts + [("rest", "Looks alone (red: stable)\n95% CI in brackets", pb.MUTE)]:
        axB.add_patch(plt.Rectangle((hx, -0.85), 2.2, 0.32, color=c, clip_on=False))
        axB.text(hx + 3, -0.69, nm, va="center", fontsize=8, color=pb.INK2, linespacing=1.1)
        hx += 25
    axB.set_title("B  How much of the looks rating grooming and personality account for", loc="left", fontsize=12,
                  fontweight="bold", color=pb.INK, pad=34)

    s = r.loc[("all", "stable traits")]
    fig.text(0.015, 0.95, "The looks that different interviewers agree on are mostly grooming and personality. "
             "Only about 30% is looks alone",
             fontsize=14, fontweight="bold", color=pb.INK, ha="left")
    fig.text(0.015, 0.875, "Add Health interviewers rated each respondent's physical attractiveness, personality and "
             "grooming (1-5) after the interview, at four waves, 1994-2009,\nwith a new interviewer each wave. "
             "Panel B splits the looks rating with a Shapley R² decomposition of a linear model "
             "(the same split SHAP gives).", fontsize=10.5, color=pb.INK2, ha="left", va="bottom",
             linespacing=1.4)
    fig.text(0.015, 0.025, "A: L = looks, G = grooming, P = personality; Pearson correlations, both sexes. "
             "Stable traits: correlations between different interviewers' ratings, divided by how well interviewers "
             "agree on each trait\n(Campbell-Fiske correction). Pooled, stable looks correlate "
             f"{s.loc['r_LG', 'est']:.2f} with stable grooming and {s.loc['r_LP', 'est']:.2f} with stable "
             "personality. Respondents ages 12-32, N = 6,500. Source: Add Health public-use Waves I-IV.",
             fontsize=8, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)
    raw = SN / "Unwatermarked graphs" / SUB / f"{NAME}.png"
    wm = SN / SUB / f"{NAME}_wm.png"
    raw.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
                   check=True)
    print("wrote", raw, "\n     ", wm)


if __name__ == "__main__":
    d = load()
    order = [f"{t}{k}" for k in range(1, 5) for t in "LGP"]
    C = d[order].corr()
    C.round(3).to_csv(HERE / "looks_halo_mtmm.csv")
    res = run(d)
    res.round(4).to_csv(HERE / "looks_halo_decomposition.csv", index=False)
    pd.set_option("display.width", 220)
    print(C.round(2))
    show = res[res.stat.isin(["R2", "unique_G", "unique_P", "shared", "shap_G", "shap_P", "r_LG", "r_LP", "r_GP",
                              "rel_L", "rel_G", "rel_P"])]
    print(show.pivot_table(index=["spec", "version", "stat"], columns="sex", values="est", sort=False).round(3)
          .to_string())
    print(res[(res.spec == "all pairs") & (res.stat == "R2")].round(3).to_string())
    if "--chart" in sys.argv:
        chart(d, res)
```

### `looks_turnaround.py`

```python
"""If a sloppy, irritable person cleaned up and was pleasant, what looks rating would they get? Add Health.

Data: Add Health (ICPSR 21600) public-use in-home interviews, Waves I-IV (1994-2009). After each interview the
interviewer rated the respondent 1-5 on physical attractiveness (H{k}IR1), personality attractiveness (H{k}IR2) and
grooming (H{k}IR3); codes outside 1-5 are missing. A different interviewer usually rated each wave, and most people
were rated at 3-4 waves, so the same person is seen by several strangers on different days.

Design: same-person comparisons across visits.
  "Off" visit   the interviewer rated grooming 1-2 (poorly groomed) or personality 1-2 (unattractive), or both.
                Requiring both is rare (274 visits), so the main version uses either; the both-low version is in the
                CSV.
  Starting rating  the looks rating given at that off visit (1-5).
  Other visit   every other wave in which the same person was rated, classified by that visit's grooming (G) and
                personality (P): still off (G<=2 and P<=2), average (G=3, P=3), good (G>=4 and P>=4), maxed (G=5, P=5).
Statistic: the mean looks rating at the other visit, by starting rating and other-visit type. Each (off, other) pair
of visits counts once; 95% intervals come from a person-level bootstrap (resampling respondents, 1,000 draws). The
comparison groups double as the control for regression to the mean: "still off" and "average" visits show where the
same people land without the turnaround.
Cross-check: a person fixed-effects regression of the looks rating on grooming and personality (dummies for each
level, 3 = reference) plus wave dummies, on everyone rated at 2+ waves. The predicted within-person gain from G=P=2 to
G=P=5 is reported.
What this measures: the looks rating a stranger gives you, which by construction includes the halo of how you come
across that day. It does not say faces change. Grooming and personality are also rated by the same stranger, so
"good" visits partly mean "this interviewer liked you".

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/looks_gaps/looks_turnaround.py [--chart]
Writes looks_turnaround.csv next to this script; with --chart, the chart's _wm copy to
~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in Unwatermarked graphs/Gender differences/).
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.api as sm

sys.path.insert(0, str(Path.home() / "_watermark"))
sys.path.insert(0, str(Path(__file__).resolve().parent))
import pb_style as pb  # noqa: E402
from looks_halo_decomposition import load  # noqa: E402

HERE = Path(__file__).resolve().parent
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = "Gender differences"
NAME = "looks_turnaround"
B = 1000
RNG = np.random.default_rng(3)
TYPES = ["still off", "average", "good", "maxed"]


def long():
    d = load()
    x = pd.concat([d[["AID", "BIO_SEX", f"L{k}", f"G{k}", f"P{k}"]].set_axis(["AID", "sex", "L", "G", "P"], axis=1)
                   .assign(w=k) for k in range(1, 5)]).dropna()
    x["typ"] = np.select([(x.G == 5) & (x.P == 5), (x.G >= 4) & (x.P >= 4), (x.G == 3) & (x.P == 3),
                          (x.G <= 2) & (x.P <= 2)], ["maxed", "good", "average", "still off"], "other")
    return x


def pairs(x, off):
    a = x[off(x)]
    p = a.merge(x, on=["AID", "sex"], suffixes=("_a", "_b"))
    p = p[p.w_a != p.w_b]
    # "good" includes "maxed" visits
    good = p[p.typ_b.isin(["good", "maxed"])].assign(typ_b="good")
    return pd.concat([p[p.typ_b.isin(["still off", "average", "maxed"])], good])


def table(p):
    out = []
    for (r, t), g in p.groupby(["L_a", "typ_b"]):
        out.append(dict(start=int(r), other=t, n_pairs=len(g), n_people=g.AID.nunique(), mean=g.L_b.mean(),
                        pct45=100 * (g.L_b >= 4).mean(), pct5=100 * (g.L_b == 5).mean()))
    return pd.DataFrame(out)


def boot(p):
    ids = p.AID.unique()
    by = {k: v for k, v in p.groupby("AID")}
    draws = []
    for _ in range(B):
        s = pd.concat([by[i] for i in RNG.choice(ids, len(ids))])
        draws.append(s.groupby(["L_a", "typ_b"]).L_b.mean())
    D = pd.concat(draws, axis=1)
    return D.quantile(0.025, axis=1), D.quantile(0.975, axis=1)


def fe_gain(x):
    y = x[x.groupby("AID").L.transform("size") >= 2]
    X = pd.get_dummies(y[["G", "P"]].astype(int).astype(str), prefix=["G", "P"], dtype=float)
    X = X.drop(columns=["G_3", "P_3"])
    X = pd.concat([X, pd.get_dummies(y.w.astype(str), prefix="w", drop_first=True, dtype=float)], axis=1)
    Z = pd.concat([y[["L"]], X], axis=1)
    Z = Z - Z.groupby(y.AID.values).transform("mean")
    m = sm.OLS(Z.L, Z.drop(columns="L")).fit(cov_type="cluster", cov_kwds={"groups": pd.factorize(y.AID)[0]})
    c = np.zeros(len(m.params))
    names = list(m.params.index)
    for k, v in (("G_5", 1), ("P_5", 1), ("G_2", -1), ("P_2", -1)):
        c[names.index(k)] = v
    t = m.t_test(c)
    return float(t.effect[0]), float(t.sd[0]), len(y)


def chart(t, gain):
    pb.apply()
    fig, ax = plt.subplots(figsize=(10, 6.4))
    style = {"still off": (pb.GRAYS[0], "Still sloppy or irritable"), "average": (pb.GRAYS[2], "Average on both"),
             "good": (pb.NAVY, "Well groomed and pleasant (4-5)"), "maxed": (pb.RED, "Maxed out (5 and 5)")}
    off = {"still off": -0.27, "average": -0.09, "good": 0.09, "maxed": 0.27}
    for r in (1, 2, 3, 4):
        ax.scatter(r, r, marker="_", s=900, color=pb.INK, lw=2.2, zorder=3)
        for typ in TYPES:
            s = t[(t.start == r) & (t.other == typ)]
            if s.empty or s.n_pairs.iloc[0] < 10:
                continue
            s = s.iloc[0]
            xx = r + off[typ]
            c, _ = style[typ]
            ax.plot([xx, xx], [s.lo95, s.hi95], color=c, lw=1.4, alpha=0.7, zorder=2)
            ax.scatter(xx, s["mean"], color=c, s=70, zorder=4, edgecolor=pb.SURFACE, lw=1.2)
            if typ == "maxed":
                ax.annotate("", xy=(xx, s["mean"] - 0.07), xytext=(r + 0.02, r + 0.07),
                            arrowprops=dict(arrowstyle="-|>", color=pb.RED, lw=1.3, alpha=0.55,
                                            connectionstyle="arc3,rad=-0.15"))
                ax.text(xx + 0.07, s["mean"], f"{s['mean']:.1f}", va="center", fontsize=10.5, fontweight="bold",
                        color=pb.INK)
    ax.set_xticks([1, 2, 3, 4])
    ax.set_xticklabels(["1\nvery unattractive", "2\nunattractive", "3\naverage", "4\nattractive"], fontsize=10)
    ax.set_xlabel("Looks rating on a day they were rated sloppy (grooming 1-2) or irritable (personality 1-2)",
                  color=pb.INK2, labelpad=8)
    ax.set_ylabel("Same person's looks rating at another visit", color=pb.INK2)
    ax.set_ylim(0.7, 5.25)
    ax.set_yticks([1, 2, 3, 4, 5])
    ax.set_xlim(0.5, 4.75)
    ax.yaxis.grid(True, color=pb.GRID, lw=0.8)
    ax.set_axisbelow(True)
    for s_ in ax.spines.values():
        s_.set_visible(False)
    ax.tick_params(colors=pb.INK2)
    # key
    ky = 1.55
    ax.scatter(2.75, ky + 0.55, marker="_", s=300, color=pb.INK, lw=2.2)
    ax.text(2.87, ky + 0.55, "Rating on the sloppy/irritable day", va="center", fontsize=9, color=pb.INK2)
    for i, typ in enumerate(TYPES[::-1]):
        c, lab = style[typ]
        yy = ky + 0.35 - 0.2 * i
        ax.scatter(2.75, yy, color=c, s=45)
        ax.text(2.87, yy, f"Another visit: {lab.lower()}", va="center", fontsize=9, color=pb.INK2)

    fig.subplots_adjust(left=0.09, right=0.97, top=0.80, bottom=0.2)
    fig.text(0.02, 0.945, "Clean up and be pleasant, and a stranger rates a \"1\" or \"2\" a 4. "
             "Most of a bad looks rating was the day, not the face", fontsize=13.5, fontweight="bold",
             color=pb.INK, ha="left")
    b, se, n = gain
    fig.text(0.02, 0.85, "Add Health respondents rated by a different interviewer at each of up to four visits, "
             "1994-2009. Starting from a visit where they came across\npoorly groomed or irritable, what the same "
             "person's looks were rated at another visit, by how they came across that time.",
             fontsize=10.5, color=pb.INK2, ha="left", va="bottom", linespacing=1.4)
    fig.text(0.02, 0.025, "Lines: 95% intervals (person bootstrap). Cells with fewer than 10 visit pairs are not "
             "shown. Ratings are 1-5 interviewer scales; grooming and personality are rated by the same stranger, so a "
             "good visit\npartly means the interviewer liked them. Within-person regression check: going from 2 to 5 "
             f"on both grooming and personality raises the looks rating by {b:.1f} points (95% CI {b - 1.96 * se:.1f}-"
             f"{b + 1.96 * se:.1f},\nN = {n:,} person-visits). Respondents aged 12-32. "
             "Source: Add Health public-use Waves I-IV.",
             fontsize=8, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)
    raw = SN / "Unwatermarked graphs" / SUB / f"{NAME}.png"
    wm = SN / SUB / f"{NAME}_wm.png"
    raw.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
                   check=True)
    print("wrote", raw, "\n     ", wm)


if __name__ == "__main__":
    x = long()
    res = []
    for nm, off in (("either low", lambda d: (d.G <= 2) | (d.P <= 2)), ("both low", lambda d: (d.G <= 2) & (d.P <= 2))):
        p = pairs(x, off)
        t = table(p)
        lo, hi = boot(p)
        t = t.merge(lo.rename("lo95").reset_index().rename(columns={"L_a": "start", "typ_b": "other"}),
                    on=["start", "other"]).merge(
            hi.rename("hi95").reset_index().rename(columns={"L_a": "start", "typ_b": "other"}), on=["start", "other"])
        res.append(t.assign(off_definition=nm))
    res = pd.concat(res)
    gain = fe_gain(x)
    res.round(3).to_csv(HERE / "looks_turnaround.csv", index=False)
    pd.set_option("display.width", 200)
    print(res.pivot_table(index=["off_definition", "start"], columns="other", values=["mean", "n_pairs"])
          .round(2).to_string())
    print("FE gain G=P 2->5: %.2f (SE %.2f, n=%d)" % gain)
    if "--chart" in sys.argv:
        chart(res[res.off_definition == "either low"], gain)
```
