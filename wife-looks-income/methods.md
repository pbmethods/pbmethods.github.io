# Are richer households' wives better-looking? Interviewer looks ratings of married women by household income and stay-at-home status

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-29.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/wife-looks-income/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `wife_looks_income_chart.py`

```text
Are richer households' wives better-looking? Interviewer looks ratings of married women by household income.

Question: among married women, how much more often are those in high-income households rated attractive by a
stranger, and how big is that difference as an effect size?

Data
  GSS     General Social Survey cumulative file 1972-2024 R2 (gss7224_r2.dta), the three years with the interviewer
          item RLOOKS "R physical attractiveness rating" (2016, 2018, 2022): after the interview the interviewer rated
          the respondent 1 very unattractive, 2, 3 about average, 4, 5 very attractive. Sample: female respondents
          (SEX = 2), currently married (MARITAL = 1), ages 22-60, rated, with family income CONINC > 0 (inflation-
          adjusted family income, constant dollars). Weight WTSSPS. N = 904.
          Income groups: weighted percentile of CONINC within this sample, computed separately in each survey year:
          bottom 50%, 50-90th, top 10%.
  Add Health  National Longitudinal Study of Adolescent to Adult Health (ICPSR 21600) public use, one cohort born
          ~1974-83. Interviewer ratings of physical attractiveness on the same 1-5 scale (H1IR1 at Wave I, 1994-95,
          grades 7-12; H4IR1 at Wave IV, 2008-09, ages 24-32), a different interviewer each wave. Income and marital
          status from Wave V (2016-18, ages 33-43): currently married (H5HR1 = 1), total household income last year
          H5EC2 (13 brackets, top bracket $200,000+). Sex BIO_SEX4 = 2. Weight GSW145, the Wave I-IV-V longitudinal
          weight (p5weight, Wave V public-use weights). N = 1,176 married women (1,174 with a Wave I rating).
          Income groups: under $100,000 (the weighted bottom 58%), $100,000-199,999 (next 32%), $200,000+ (top 10%).
          The Wave I rating was made 20+ years before income was measured, when the women were 12-19, so it cannot
          reflect what money later buys (clothes, grooming, cosmetic work).

Measures, per income group (weighted)
  share rated 4-5 ("attractive"), share rated 5 ("very attractive"), mean rating. 95% intervals for shares use the
  Kish effective sample size (no design correction). Top vs lowest group:
    odds ratio for rated 4-5, with a 95% interval from the delta method on the log odds ratio (Kish n);
    Cohen's d (difference in mean rating / pooled SD);
    head-to-head: for a random top-group wife and a random lowest-group wife, the probability that she is rated
      higher, lower, or the same (weighted rating distributions; the 5-point scale makes ties common);
    reliability-corrected d = d / sqrt(0.30). A single interviewer's rating is noisy: two different interviewers'
      ratings of the same Add Health teenager one year apart (Waves I and II) correlate about 0.27-0.30
      (looks_gaps/looks_gaps_reliability.csv), so 0.30 is used as the reliability of one rating. This corrects only
      for rating noise, not for noise in income.
  Robustness (wife_looks_income_results.csv, rows "adj"): linear probability model, rated 4-5 ~ top-income group
  (vs lowest group, middle group dropped) + her age + her education (GSS DEGREE: <HS, HS, junior college, BA,
  graduate; Add Health H5OD11 in 5 groups: <HS, HS/GED, some college, BA, graduate) + her own work/earnings
  (GSS WRKSTAT: full-time, part-time, keeping house, other; Add Health: log of her own earnings H5EC1 at the
  bracket midpoint, $275k for $200k+, with a zero-earnings flag). Weighted least squares, HC1 standard errors.
  This asks how much of the gap remains after removing the part that runs through the wife's own schooling and
  pay (better-looking women earn somewhat more, which raises household income by itself).

Also reported (not charted): share rated 4-5 for college-educated (BA+) stay-at-home wives vs others (GSS
WRKSTAT = 7 keeping house; Add Health H5LM5 = 2 not currently working). Cells are small (n = 54 GSS, 80 Add
Health).

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/wife_looks_income/wife_looks_income_chart.py
Writes wife_looks_income_results.csv next to this script, and the chart to
~/Desktop/Recent Projects/Substack Notes/Rich People/wife_looks_by_income_wm.png (original under
Unwatermarked graphs/Rich People/).
```

### `wife_looks_sahm_chart.py`

```text
Stay-at-home wives' looks by education: interviewer ratings of married women, working vs at home.

Question: among married women, are stay-at-home wives rated better-looking than working wives, and does that depend
on her education?

Data and sample: the same married women as wife_looks_income_chart.py (loaders imported from there).
  GSS     2016, 2018, 2022; female, currently married, ages 22-60, rated, family income > 0; weight WTSSPS; N = 904.
          Rating RLOOKS (interviewer, 1 very unattractive .. 5 very attractive), made at the interview.
          Stay-at-home = WRKSTAT 7 "keeping house"; working = everyone else (full-time, part-time, temporarily not
          working, unemployed, retired, in school, other). Education = her DEGREE: no degree (less than high school,
          high school, junior college), bachelor's (3), graduate (4).
  Add Health  married women at Wave V (2016-18, ages 33-43) with household income, rated at Wave IV (2008-09,
          ages 24-32; H4IR1); weight GSW145; N = 1,176. Stay-at-home = not currently working at Wave V (H5LM5 = 2);
          this also includes the unemployed and disabled. Education = H5OD11 at Wave V: no degree (below 10),
          bachelor's (10-11), graduate (12+: master's, doctorate, professional).
  Neither definition requires children, so "stay-at-home wives", not strictly mothers.

Measure: weighted share rated 4-5 per education x work cell. 95% intervals are Wilson score intervals on the Kish
effective sample size, which behave better than the normal approximation for the small cells (n = 14 for GSS
graduate-degree stay-at-home wives, 27 in Add Health). Cell sizes (unweighted respondents) are printed under each bar.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/wife_looks_income/wife_looks_sahm_chart.py
Writes wife_looks_sahm_results.csv next to this script, and the chart to
~/Desktop/Recent Projects/Substack Notes/Rich People/wife_looks_sahm_wm.png (original under Unwatermarked graphs/).
```

## Results

### `wife_looks_income_results.csv`

| src | grp | n | mean | p45 | p45_lo | p45_hi | p5 | p5_lo | p5_hi | OR | OR_lo | OR_hi | d | d_corrected | win | tie | lose | pp | pp_lo | pp_hi | controls |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| gss | low | 437.000 | 3.374 | 0.383 | 0.323 | 0.443 | 0.073 | 0.041 | 0.105 |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | mid | 350.000 | 3.556 | 0.527 | 0.463 | 0.591 | 0.116 | 0.075 | 0.158 |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | top | 117.000 | 3.586 | 0.561 | 0.450 | 0.672 | 0.150 | 0.071 | 0.230 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | low | 647.000 | 3.416 | 0.443 | 0.395 | 0.491 | 0.099 | 0.070 | 0.128 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | mid | 401.000 | 3.701 | 0.599 | 0.532 | 0.667 | 0.192 | 0.138 | 0.246 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | top | 128.000 | 3.648 | 0.589 | 0.484 | 0.693 | 0.137 | 0.063 | 0.210 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | low | 645.000 | 3.709 | 0.590 | 0.543 | 0.638 | 0.208 | 0.169 | 0.247 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | mid | 401.000 | 3.886 | 0.705 | 0.642 | 0.767 | 0.243 | 0.184 | 0.302 |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | top | 128.000 | 4.006 | 0.731 | 0.637 | 0.826 | 0.311 | 0.212 | 0.409 |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | top_vs_low |  |  |  |  |  |  |  |  | 2.058 | 1.228 | 3.452 | 0.262 | 0.479 | 0.415 | 0.342 | 0.243 |  |  |  |  |
| ah_adult | top_vs_low |  |  |  |  |  |  |  |  | 1.801 | 1.121 | 2.894 | 0.267 | 0.488 | 0.409 | 0.343 | 0.247 |  |  |  |  |
| ah_teen | top_vs_low |  |  |  |  |  |  |  |  | 1.891 | 1.125 | 3.177 | 0.328 | 0.599 | 0.436 | 0.310 | 0.254 |  |  |  |  |
| gss | lpm_raw | 554.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 17.798 | 5.165 | 30.431 |  |
| gss | lpm_adj | 554.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 7.604 | -6.892 | 22.101 | age+educ+work |
| gss | college_sahm | 54.000 |  | 0.694 | 0.553 | 0.835 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | college_working | 315.000 |  | 0.531 | 0.463 | 0.599 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | noncollege_sahm | 129.000 |  | 0.338 | 0.240 | 0.434 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| gss | noncollege_working | 406.000 |  | 0.428 | 0.364 | 0.492 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | lpm_raw | 775.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 14.587 | 2.827 | 26.347 |  |
| ah_adult | lpm_adj | 775.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 7.143 | -7.393 | 21.680 | age+educ+own_ln+own_zero |
| ah_adult | college_sahm | 80.000 |  | 0.667 | 0.474 | 0.860 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | college_working | 557.000 |  | 0.571 | 0.521 | 0.621 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | noncollege_sahm | 129.000 |  | 0.446 | 0.349 | 0.544 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_adult | noncollege_working | 410.000 |  | 0.425 | 0.364 | 0.486 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | lpm_raw | 773.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 14.120 | 4.109 | 24.130 |  |
| ah_teen | lpm_adj | 773.000 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 10.731 | -1.350 | 22.812 | age+educ+own_ln+own_zero |
| ah_teen | college_sahm | 80.000 |  | 0.679 | 0.487 | 0.870 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | college_working | 556.000 |  | 0.684 | 0.636 | 0.731 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | noncollege_sahm | 129.000 |  | 0.587 | 0.490 | 0.684 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ah_teen | noncollege_working | 409.000 |  | 0.603 | 0.543 | 0.664 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### `wife_looks_sahm_results.csv`

| src | ed | sahm | n | p45 | lo | hi |
|---|---|---|---|---|---|---|
| gss | none | False | 406 | 0.428 | 0.366 | 0.493 |
| gss | none | True | 129 | 0.338 | 0.249 | 0.439 |
| gss | ba | False | 177 | 0.511 | 0.423 | 0.599 |
| gss | ba | True | 40 | 0.653 | 0.481 | 0.793 |
| gss | grad | False | 138 | 0.557 | 0.452 | 0.656 |
| gss | grad | True | 14 | 0.815 | 0.492 | 0.952 |
| ah | none | False | 410 | 0.425 | 0.366 | 0.487 |
| ah | none | True | 129 | 0.446 | 0.352 | 0.544 |
| ah | ba | False | 308 | 0.560 | 0.492 | 0.626 |
| ah | ba | True | 53 | 0.650 | 0.391 | 0.843 |
| ah | grad | False | 249 | 0.585 | 0.509 | 0.658 |
| ah | grad | True | 27 | 0.715 | 0.481 | 0.871 |

## Notes and caveats

# Caveats: wives' looks by household income

- **Part of the gap runs through the wife herself.** Better-looking women get somewhat more schooling and earn
  somewhat more, and their own pay is part of household income. Holding her education, age and own work or
  earnings equal roughly halves the top-vs-lowest gap in the share rated 4-5. It falls from 18 to 8 points in GSS,
  from 15 to 7 in Add Health (rated at 24-32), and from 14 to 11 in Add Health (rated as a teenager). The adjusted
  gaps are not significant on their own (95% intervals cross zero; rows `lpm_adj` in
  `wife_looks_income_results.csv`). Education is also one of the ways high earners meet and choose wives, so the
  adjusted figure is a lower bound, not "the true effect".
- **The ratings are noisy, which shrinks the gap.** A single interviewer rates looks on a 1-5 scale after the
  interview. In Add Health, two different interviewers' ratings of the same teenager a year apart correlate only
  about 0.27-0.30. Taking 0.30 as the reliability of one rating, the corrected effect sizes are d of about 0.48-0.60,
  up from the observed 0.26-0.33 (`d_corrected`). That correction is approximate, and noise in reported income
  is not corrected for.
- **"Looks" means how she came across to a stranger.** Interviewer ratings also pick up grooming, weight, dress
  and manner, not just facial features. The Add Health teenage ratings (made 20+ years before income was measured)
  rule out the idea that money later bought the rating, but they still include how a 12-19-year-old presented.
- **Small top groups.** The top-income groups have 117 (GSS) and 128 (Add Health) women, so their 95% intervals
  are about ±11 points. The odds ratios are 1.8-2.1, with intervals from about 1.1 to 3.5.
- **Different income definitions.** GSS uses family income percentiles within the married-women sample in each
  year. Add Health uses fixed household-income brackets for one cohort aged 33-43 in 2016-18. There, "$200k+" is
  the top 10% and "under $100k" is the bottom 58%. In Add Health the middle group ($100-199k) is rated about as
  attractive as the top group when rated at 24-32.
- **Married women only, in a cross-section.** These are women married at the time of the income measure. The
  data say who is married to high-income households, not whether looks caused the match. Some of it could be other
  traits that go with looks (health, family background), and in Add Health, marriages that lasted.
- **Stay-at-home chart: small cells.** Graduate-degree stay-at-home wives number 14 (GSS) and 27 (Add Health).
  Their 95% intervals are 49-95% and 48-87%. Within each degree group, the stay-at-home vs working difference is
  not statistically significant on its own. The pattern is what is consistent: home > working among degree
  holders in both surveys, and no such gap without a degree. With Add Health's teenage ratings instead of adult
  ones, the edge for college-educated stay-at-home wives disappears (68% vs 68%), so part of it may be adult
  grooming and presentation rather than looks fixed early.
- **"Stay-at-home" differs by survey and isn't restricted to mothers.** GSS uses "keeping house". Add Health uses
  "not currently working", which also includes the unemployed and disabled; that probably pulls its stay-at-home
  bars down. Neither requires children. Educated women who stay home are mostly married to high earners, so this
  chart and the income chart describe overlapping groups.
- **One US cohort and three GSS years.** Add Health respondents were born ~1974-83. GSS ratings come from 2016,
  2018 and 2022 only.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `wife_looks_income_chart.py`

```python
"""Are richer households' wives better-looking? Interviewer looks ratings of married women by household income.

Question: among married women, how much more often are those in high-income households rated attractive by a
stranger, and how big is that difference as an effect size?

Data
  GSS     General Social Survey cumulative file 1972-2024 R2 (gss7224_r2.dta), the three years with the interviewer
          item RLOOKS "R physical attractiveness rating" (2016, 2018, 2022): after the interview the interviewer rated
          the respondent 1 very unattractive, 2, 3 about average, 4, 5 very attractive. Sample: female respondents
          (SEX = 2), currently married (MARITAL = 1), ages 22-60, rated, with family income CONINC > 0 (inflation-
          adjusted family income, constant dollars). Weight WTSSPS. N = 904.
          Income groups: weighted percentile of CONINC within this sample, computed separately in each survey year:
          bottom 50%, 50-90th, top 10%.
  Add Health  National Longitudinal Study of Adolescent to Adult Health (ICPSR 21600) public use, one cohort born
          ~1974-83. Interviewer ratings of physical attractiveness on the same 1-5 scale (H1IR1 at Wave I, 1994-95,
          grades 7-12; H4IR1 at Wave IV, 2008-09, ages 24-32), a different interviewer each wave. Income and marital
          status from Wave V (2016-18, ages 33-43): currently married (H5HR1 = 1), total household income last year
          H5EC2 (13 brackets, top bracket $200,000+). Sex BIO_SEX4 = 2. Weight GSW145, the Wave I-IV-V longitudinal
          weight (p5weight, Wave V public-use weights). N = 1,176 married women (1,174 with a Wave I rating).
          Income groups: under $100,000 (the weighted bottom 58%), $100,000-199,999 (next 32%), $200,000+ (top 10%).
          The Wave I rating was made 20+ years before income was measured, when the women were 12-19, so it cannot
          reflect what money later buys (clothes, grooming, cosmetic work).

Measures, per income group (weighted)
  share rated 4-5 ("attractive"), share rated 5 ("very attractive"), mean rating. 95% intervals for shares use the
  Kish effective sample size (no design correction). Top vs lowest group:
    odds ratio for rated 4-5, with a 95% interval from the delta method on the log odds ratio (Kish n);
    Cohen's d (difference in mean rating / pooled SD);
    head-to-head: for a random top-group wife and a random lowest-group wife, the probability that she is rated
      higher, lower, or the same (weighted rating distributions; the 5-point scale makes ties common);
    reliability-corrected d = d / sqrt(0.30). A single interviewer's rating is noisy: two different interviewers'
      ratings of the same Add Health teenager one year apart (Waves I and II) correlate about 0.27-0.30
      (looks_gaps/looks_gaps_reliability.csv), so 0.30 is used as the reliability of one rating. This corrects only
      for rating noise, not for noise in income.
  Robustness (wife_looks_income_results.csv, rows "adj"): linear probability model, rated 4-5 ~ top-income group
  (vs lowest group, middle group dropped) + her age + her education (GSS DEGREE: <HS, HS, junior college, BA,
  graduate; Add Health H5OD11 in 5 groups: <HS, HS/GED, some college, BA, graduate) + her own work/earnings
  (GSS WRKSTAT: full-time, part-time, keeping house, other; Add Health: log of her own earnings H5EC1 at the
  bracket midpoint, $275k for $200k+, with a zero-earnings flag). Weighted least squares, HC1 standard errors.
  This asks how much of the gap remains after removing the part that runs through the wife's own schooling and
  pay (better-looking women earn somewhat more, which raises household income by itself).

Also reported (not charted): share rated 4-5 for college-educated (BA+) stay-at-home wives vs others (GSS
WRKSTAT = 7 keeping house; Add Health H5LM5 = 2 not currently working). Cells are small (n = 54 GSS, 80 Add
Health).

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/wife_looks_income/wife_looks_income_chart.py
Writes wife_looks_income_results.csv next to this script, and the chart to
~/Desktop/Recent Projects/Substack Notes/Rich People/wife_looks_by_income_wm.png (original under
Unwatermarked graphs/Rich People/).
"""
import subprocess
import sys
import warnings
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.api as sm

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

warnings.filterwarnings("ignore")
HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
GSS = DATA / "gss7224_r2.dta"
AH = DATA / "Add Health - ICPSR_21600"
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = "Rich People"
NAME = "wife_looks_by_income"
REL = 0.30  # reliability of one interviewer's looks rating (Add Health W1-W2 inter-interviewer r)
GROUPS = ["low", "mid", "top"]

# H5EC1 / H5EC2 brackets
LO = {1: 0, 2: 5e3, 3: 10e3, 4: 15e3, 5: 20e3, 6: 25e3, 7: 30e3, 8: 40e3, 9: 50e3, 10: 75e3, 11: 100e3,
      12: 150e3, 13: 200e3}
HI = {k: LO.get(k + 1, np.inf) for k in LO}
MID = {k: (LO[k] + HI[k]) / 2 for k in range(1, 13)} | {13: 275e3}


def wpct(x, w):
    """Weighted mid-rank percentile of x."""
    o = np.argsort(x.values, kind="mergesort")
    cw = np.cumsum(w.values[o])
    p = np.empty(len(x))
    p[o] = (cw - w.values[o] / 2) / cw[-1]
    # ties get the same percentile
    s = pd.Series(p, index=x.index)
    return s.groupby(x).transform("mean")


def load_gss():
    d = pd.read_stata(GSS, columns=["year", "sex", "age", "marital", "rlooks", "wtssps", "coninc", "wrkstat",
                                    "degree"], convert_categoricals=False)
    d = d[d.rlooks.between(1, 5) & (d.sex == 2) & (d.marital == 1) & d.age.between(22, 60) & (d.coninc > 0)
          & (d.wtssps > 0)].copy()
    d["pct"] = d.groupby("year", group_keys=False).apply(lambda g: wpct(g.coninc, g.wtssps))
    d["grp"] = pd.cut(d.pct, [0, .5, .9, 1], labels=GROUPS)
    d["rating"], d["w"] = d.rlooks, d.wtssps
    d["educ"] = d.degree.fillna(1).astype(int).astype(str)
    d["work"] = d.wrkstat.map({1: "ft", 2: "pt", 7: "home"}).fillna("other")
    d["sahm"] = d.wrkstat == 7
    d["college"] = d.degree >= 3
    return d


def load_ah():
    rd = lambda ds, c: pd.read_stata(next((AH / ds).glob("*.dta")), columns=c, convert_categoricals=False)
    w5 = rd("DS0032", ["AID", "H5HR1", "H5EC1", "H5EC2", "H5LM5", "H5OD11"])
    w4 = rd("DS0022", ["AID", "BIO_SEX4", "H4IR1", "IYEAR4", "H4OD1Y"])
    w1 = rd("DS0001", ["AID", "H1IR1"])
    wt = pd.read_sas(AH / "DS0043" / "extracted" / "p5weight.sas7bdat", encoding="latin-1")[["AID", "GSW145"]]
    d = w5.merge(w4, on="AID").merge(w1, on="AID", how="left").merge(wt, on="AID")
    d = d[(d.BIO_SEX4 == 2) & (d.H5HR1 == 1) & d.H5EC2.between(1, 13) & (d.GSW145 > 0)].copy()
    d["grp"] = pd.cut(d.H5EC2, [0, 10.5, 12.5, 13.5], labels=GROUPS)
    d["w"] = d.GSW145
    d["age"] = d.IYEAR4 - d.H4OD1Y  # age at Wave IV; only used as a control
    d["educ"] = pd.cut(d.H5OD11, [0, 2.5, 4.5, 9.5, 11.5, 99], labels=["<HS", "HS", "SomeCol", "BA", "Grad"]).astype(str)
    own = d.H5EC1.where(d.H5EC1.between(1, 13))
    d["own_zero"] = (own.isna() | (own == 1)).astype(float)
    d["own_ln"] = np.log(own.map(MID).where(own > 1)).fillna(0)
    d["sahm"] = d.H5LM5 == 2
    d["college"] = d.H5OD11 >= 10
    return d


def kish(w):
    w = np.asarray(w, float)
    return w.sum() ** 2 / (w ** 2).sum()


def share(y, w):
    p = np.average(y, weights=w)
    se = np.sqrt(p * (1 - p) / kish(w))
    return p, se


def compare(d, src):
    rows = []
    for g in GROUPS:
        x = d[d.grp == g]
        p4, s4 = share(x.rating >= 4, x.w)
        p5, s5 = share(x.rating == 5, x.w)
        rows.append(dict(src=src, grp=g, n=len(x), mean=np.average(x.rating, weights=x.w), p45=p4, p45_lo=p4 - 1.96 * s4,
                         p45_hi=p4 + 1.96 * s4, p5=p5, p5_lo=p5 - 1.96 * s5, p5_hi=p5 + 1.96 * s5))
    lo, hi = d[d.grp == "low"], d[d.grp == "top"]
    pa, pb_ = rows[0]["p45"], rows[2]["p45"]
    lor = np.log(pb_ / (1 - pb_)) - np.log(pa / (1 - pa))
    se = np.sqrt(1 / (kish(lo.w) * pa * (1 - pa)) + 1 / (kish(hi.w) * pb_ * (1 - pb_)))

    def wvar(x):
        m = np.average(x.rating, weights=x.w)
        return np.average((x.rating - m) ** 2, weights=x.w)
    sd = np.sqrt((wvar(lo) * len(lo) + wvar(hi) * len(hi)) / (len(lo) + len(hi)))
    dd = (rows[2]["mean"] - rows[0]["mean"]) / sd
    fa = np.array([lo.w[lo.rating == k].sum() for k in range(1, 6)]) / lo.w.sum()
    fb = np.array([hi.w[hi.rating == k].sum() for k in range(1, 6)]) / hi.w.sum()
    win = sum(fb[j] * fa[:j].sum() for j in range(5))
    tie = (fa * fb).sum()
    summ = dict(src=src, grp="top_vs_low", OR=np.exp(lor), OR_lo=np.exp(lor - 1.96 * se), OR_hi=np.exp(lor + 1.96 * se),
                d=dd, d_corrected=dd / np.sqrt(REL), win=win, tie=tie, lose=1 - win - tie)
    return rows, summ


def adjusted(d, src, controls):
    x = d[d.grp.isin(["low", "top"])].copy()
    y = (x.rating >= 4).astype(float)
    X = pd.DataFrame({"top": (x.grp == "top").astype(float)}, index=x.index)
    raw = sm.WLS(y, sm.add_constant(X), weights=x.w).fit(cov_type="HC1")
    for c in controls:
        if x[c].dtype == object:
            X = X.join(pd.get_dummies(x[c], prefix=c, drop_first=True, dtype=float))
        else:
            X[c] = x[c].astype(float)
    adj = sm.WLS(y, sm.add_constant(X), weights=x.w).fit(cov_type="HC1")
    out = []
    for spec, m in [("raw", raw), ("adj", adj)]:
        b, s = m.params["top"], m.bse["top"]
        out.append(dict(src=src, grp=f"lpm_{spec}", pp=100 * b, pp_lo=100 * (b - 1.96 * s), pp_hi=100 * (b + 1.96 * s),
                        n=int(m.nobs), controls="" if spec == "raw" else "+".join(controls)))
    return out


def sahm_rows(d, src):
    out = []
    for lab, m in [("college_sahm", d.college & d.sahm), ("college_working", d.college & ~d.sahm),
                   ("noncollege_sahm", ~d.college & d.sahm), ("noncollege_working", ~d.college & ~d.sahm)]:
        x = d[m]
        p, s = share(x.rating >= 4, x.w)
        out.append(dict(src=src, grp=lab, n=len(x), p45=p, p45_lo=p - 1.96 * s, p45_hi=p + 1.96 * s))
    return out


def chart(res, summ):
    pb.apply()
    panels = [("gss", "A  GSS, 2016-22", "Rated at the interview, ages 22-60",
               ["Bottom\n50%", "50th-\n90th", "Top\n10%"], "Family income"),
              ("ah_adult", "B  Add Health, rated at 24-32", "Household income 9 years later, ages 33-43",
               ["Under\n$100k", "$100k-\n$199k", "$200k+\n(top 10%)"], "Household income"),
              ("ah_teen", "C  Add Health, rated as a teenager", "Rated in 1994-95, ages 12-19, income at 33-43",
               ["Under\n$100k", "$100k-\n$199k", "$200k+\n(top 10%)"], "Household income")]
    cols = [pb.NAVY, pb.GRAYS[0], pb.RED]
    fig, axes = plt.subplots(1, 3, figsize=(13, 6.2), sharey=True)
    for ax, (src, ttl, sub, labs, xl) in zip(axes, panels):
        r = res[res.src == src].set_index("grp").loc[GROUPS]
        s = summ[summ.src == src].iloc[0]
        xs = np.arange(3)
        ax.bar(xs, 100 * r.p45, width=0.66, color=cols, zorder=2)
        ax.errorbar(xs, 100 * r.p45, yerr=[100 * (r.p45 - r.p45_lo), 100 * (r.p45_hi - r.p45)], fmt="none",
                    ecolor=pb.INK2, elinewidth=1, capsize=3, zorder=3)
        for x, v in zip(xs, r.p45):
            ax.text(x, 3, f"{100 * v:.0f}%", ha="center", va="bottom", fontsize=12, fontweight="bold", color="white",
                    zorder=4)
        ax.set_xticks(xs, labs, fontsize=9.5)
        ax.set_xlabel(xl, color=pb.INK2, fontsize=9.5)
        ax.set_title(ttl, loc="left", fontsize=12, fontweight="bold", color=pb.INK, pad=22)
        ax.text(0, 1.02, sub, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="bottom")
        ax.text(1.0, 0.985, f"{s.OR:.1f}x the odds\nof being rated 4-5", transform=ax.transAxes, ha="right",
                va="top", fontsize=10, fontweight="bold", color=pb.INK, linespacing=1.3)
        ax.text(1.0, 0.875, "Rated 5/5: " + " / ".join(f"{100 * v:.0f}%" for v in r.p5), transform=ax.transAxes,
                ha="right", va="top", fontsize=9, color=pb.INK2)
        ax.yaxis.grid(True, color=pb.GRID, lw=0.8, zorder=0)
        ax.set_axisbelow(True)
        for sp in ax.spines.values():
            sp.set_visible(False)
        ax.tick_params(colors=pb.INK2, length=0)
    axes[0].set_ylim(0, 106)
    axes[0].set_yticks(range(0, 101, 20), [f"{v}%" for v in range(0, 101, 20)])
    axes[0].set_ylabel("Married women rated attractive (4 or 5 of 5)", color=pb.INK2, fontsize=9.5)

    fig.subplots_adjust(left=0.06, right=0.985, top=0.75, bottom=0.235, wspace=0.12)
    fig.text(0.015, 0.94, "Wives in the richest households are about twice as likely to be rated attractive",
             fontsize=15, fontweight="bold", color=pb.INK, ha="left")
    fig.text(0.015, 0.855, "Share of married women an interviewer rated 4 or 5 on a 1-5 looks scale, by household "
             "income. Two US surveys; in Add Health the ratings came\nyears before the income, including ratings made "
             "when the women were teenagers, so they don't reflect what money later buys.",
             fontsize=10.5, color=pb.INK2, ha="left", va="bottom", linespacing=1.4)
    fig.text(0.015, 0.02, "Bars: weighted share rated 4-5, with 95% intervals. Odds ratio: top vs lowest income group. "
             "GSS: married women 22-60, 2016/2018/2022, N = 904, income\npercentiles within year. Add Health: married "
             "women at Wave V (2016-18), N = 1,176, one cohort born 1974-83, longitudinal weight GSW145. Ratings: 1 "
             "very\nunattractive, 3 average, 5 very attractive. One interviewer's rating is noisy, so these gaps "
             "understate the true difference. Holding the wife's own education and earnings equal\nroughly halves the "
             "top-vs-lowest gap (part of it runs through her schooling and pay); the adjusted gaps are not significant "
             "on their own. Details on the methods page.",
             fontsize=8, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)
    raw = SN / "Unwatermarked graphs" / SUB / f"{NAME}.png"
    wm = SN / SUB / f"{NAME}_wm.png"
    raw.parent.mkdir(parents=True, exist_ok=True)
    wm.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
                   check=True)
    print("wrote", raw, "\n     ", wm)


if __name__ == "__main__":
    g = load_gss()
    a = load_ah()
    sets = {"gss": g,
            "ah_adult": a[a.H4IR1.between(1, 5)].assign(rating=lambda x: x.H4IR1),
            "ah_teen": a[a.H1IR1.between(1, 5)].assign(rating=lambda x: x.H1IR1)}
    rows, summs, extra = [], [], []
    for src, d in sets.items():
        r, s = compare(d, src)
        rows += r
        summs.append(s)
        ctl = ["age", "educ", "work"] if src == "gss" else ["age", "educ", "own_ln", "own_zero"]
        extra += adjusted(d, src, ctl) + sahm_rows(d, src)
    res, summ, ext = pd.DataFrame(rows), pd.DataFrame(summs), pd.DataFrame(extra)
    out = pd.concat([res, summ, ext], ignore_index=True)
    out.round(4).to_csv(HERE / "wife_looks_income_results.csv", index=False)
    pd.set_option("display.width", 200)
    print(res.round(3).to_string(), "\n")
    print(summ.round(3).to_string(), "\n")
    print(ext.round(3).to_string())
    chart(res, summ)
```

### `wife_looks_sahm_chart.py`

```python
"""Stay-at-home wives' looks by education: interviewer ratings of married women, working vs at home.

Question: among married women, are stay-at-home wives rated better-looking than working wives, and does that depend
on her education?

Data and sample: the same married women as wife_looks_income_chart.py (loaders imported from there).
  GSS     2016, 2018, 2022; female, currently married, ages 22-60, rated, family income > 0; weight WTSSPS; N = 904.
          Rating RLOOKS (interviewer, 1 very unattractive .. 5 very attractive), made at the interview.
          Stay-at-home = WRKSTAT 7 "keeping house"; working = everyone else (full-time, part-time, temporarily not
          working, unemployed, retired, in school, other). Education = her DEGREE: no degree (less than high school,
          high school, junior college), bachelor's (3), graduate (4).
  Add Health  married women at Wave V (2016-18, ages 33-43) with household income, rated at Wave IV (2008-09,
          ages 24-32; H4IR1); weight GSW145; N = 1,176. Stay-at-home = not currently working at Wave V (H5LM5 = 2);
          this also includes the unemployed and disabled. Education = H5OD11 at Wave V: no degree (below 10),
          bachelor's (10-11), graduate (12+: master's, doctorate, professional).
  Neither definition requires children, so "stay-at-home wives", not strictly mothers.

Measure: weighted share rated 4-5 per education x work cell. 95% intervals are Wilson score intervals on the Kish
effective sample size, which behave better than the normal approximation for the small cells (n = 14 for GSS
graduate-degree stay-at-home wives, 27 in Add Health). Cell sizes (unweighted respondents) are printed under each bar.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,statsmodels python notebooks/wife_looks_income/wife_looks_sahm_chart.py
Writes wife_looks_sahm_results.csv next to this script, and the chart to
~/Desktop/Recent Projects/Substack Notes/Rich People/wife_looks_sahm_wm.png (original under Unwatermarked graphs/).
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE))
import wife_looks_income_chart as base  # noqa: E402

pb = base.pb
NAME = "wife_looks_sahm"
EDS = [("none", "No degree"), ("ba", "Bachelor's"), ("grad", "Graduate\ndegree")]


def wilson(p, n, z=1.96):
    c = (p + z * z / (2 * n)) / (1 + z * z / n)
    h = z * np.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return c - h, c + h


def cells(d, src):
    rows = []
    for e, _ in EDS:
        for s in (False, True):
            x = d[(d.ed == e) & (d.sahm == s)]
            p = np.average(x.rating >= 4, weights=x.w)
            lo, hi = wilson(p, base.kish(x.w))
            rows.append(dict(src=src, ed=e, sahm=s, n=len(x), p45=p, lo=lo, hi=hi))
    return rows


def chart(res):
    pb.apply()
    fig, axes = plt.subplots(1, 2, figsize=(12, 6.4), sharey=True)
    panels = [("gss", "A  GSS, 2016-22", "Rated at the interview, ages 22-60"),
              ("ah", "B  Add Health", "Rated at 24-32, work and education at 33-43")]
    w = 0.38
    for ax, (src, ttl, sub) in zip(axes, panels):
        r = res[res.src == src]
        for i, (e, lab) in enumerate(EDS):
            for j, s in enumerate((False, True)):
                c = r[(r.ed == e) & (r.sahm == s)].iloc[0]
                x = i + (j - 0.5) * (w + 0.03)
                col = pb.RED if (e == "grad" and s) else (pb.GRAYS[0] if s else pb.NAVY)
                ax.bar(x, 100 * c.p45, width=w, color=col, zorder=2)
                ax.errorbar(x, 100 * c.p45, yerr=[[100 * (c.p45 - c.lo)], [100 * (c.hi - c.p45)]], fmt="none",
                            ecolor=pb.INK2, elinewidth=1, capsize=3, zorder=3)
                ax.text(x, 3, f"{100 * c.p45:.0f}%", ha="center", va="bottom", fontsize=12, fontweight="bold",
                        color="white", zorder=4)
                ax.text(x, -4, f"n = {c.n}", ha="center", va="top", fontsize=9,
                        fontweight="bold" if c.n < 60 else "normal", color=pb.INK if c.n < 60 else pb.INK2)
        ax.set_xticks(range(3), [lab for _, lab in EDS], fontsize=10.5)
        ax.tick_params(axis="x", pad=22, colors=pb.INK, length=0)
        ax.tick_params(axis="y", colors=pb.INK2, length=0)
        ax.set_title(ttl, loc="left", fontsize=12, fontweight="bold", color=pb.INK, pad=22)
        ax.text(0, 1.02, sub, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="bottom")
        ax.yaxis.grid(True, color=pb.GRID, lw=0.8, zorder=0)
        ax.set_axisbelow(True)
        for sp in ax.spines.values():
            sp.set_visible(False)
        ax.set_xlim(-0.6, 2.6)
    axes[0].set_ylim(0, 106)
    axes[0].set_yticks(range(0, 101, 20), [f"{v}%" for v in range(0, 101, 20)])
    axes[0].set_ylabel("Married women rated attractive (4 or 5 of 5)", color=pb.INK2, fontsize=9.5)
    # key
    ax = axes[0]
    for k, (col, lab) in enumerate([(pb.NAVY, "Working (or other)"), (pb.GRAYS[0], "Stay-at-home")]):
        ax.add_patch(plt.Rectangle((-0.5, 99 - k * 7), 0.12, 4.5, color=col, clip_on=False))
        ax.text(-0.33, 101.2 - k * 7, lab, va="center", fontsize=9.5, color=pb.INK)

    fig.subplots_adjust(left=0.065, right=0.985, top=0.75, bottom=0.21, wspace=0.1)
    fig.text(0.015, 0.94, "Stay-at-home wives with degrees are rated the best-looking married women",
             fontsize=15, fontweight="bold", color=pb.INK, ha="left")
    fig.text(0.015, 0.855, "Share of married women an interviewer rated 4 or 5 on a 1-5 looks scale, by her education "
             "and whether she works. Staying home goes with\nbetter looks only among women with degrees. Graduate-degree "
             "stay-at-home wives are a small group (n = 14 and 27): read their bars with the intervals.",
             fontsize=10.5, color=pb.INK2, ha="left", va="bottom", linespacing=1.4)
    fig.text(0.015, 0.02, "Bars: weighted share rated 4-5, 95% Wilson intervals; n = respondents in each cell. GSS: "
             "married women 22-60, 2016/2018/2022, stay-at-home = \"keeping house\", weight WTSSPS.\nAdd Health: "
             "married women at Wave V (2016-18), one cohort born 1974-83, stay-at-home = not currently working (includes "
             "unemployed), weight GSW145.\nRatings: 1 very unattractive, 3 average, 5 very attractive. Children not "
             "required in either survey.",
             fontsize=8, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)
    raw = base.SN / "Unwatermarked graphs" / base.SUB / f"{NAME}.png"
    wm = base.SN / base.SUB / f"{NAME}_wm.png"
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
                   check=True)
    print("wrote", raw, "\n     ", wm)


if __name__ == "__main__":
    g = base.load_gss()
    g["ed"] = np.select([g.degree >= 4, g.degree == 3], ["grad", "ba"], "none")
    a = base.load_ah()
    a = a[a.H4IR1.between(1, 5)].assign(rating=lambda x: x.H4IR1)
    a["ed"] = np.select([a.H5OD11 >= 12, a.H5OD11 >= 10], ["grad", "ba"], "none")
    res = pd.DataFrame(cells(g, "gss") + cells(a, "ah"))
    res.round(4).to_csv(HERE / "wife_looks_sahm_results.csv", index=False)
    print(res.round(3).to_string())
    chart(res)
```
