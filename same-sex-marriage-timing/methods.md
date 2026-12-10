# Same-sex vs straight couples: years from dating to wedding, and breakups 2017-2022 (HCMST)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/same-sex-marriage-timing/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `hcmst_timing.py`

```text
Same-sex vs different-sex marriage timing and dissolution in HCMST 2017-2022.

Tests a commenter's objections to the female-female / male-male / female-male
divorce chart (Socius 2019, doi 10.1177/2378023119829312, which used the
original 2009-2015 HCMST):

  1. Lesbians marry more often than gay men (selection into marriage).
  2. Lesbians marry earlier in the relationship ("year 0 of marriage is preceded
     by 5+ years of cohabitation for straight and gay couples but only 2 for
     lesbians"), so a marriage-duration clock counts their fragile early years.
  3. Married gay men are richer and more educated.

Data: How Couples Meet and Stay Together 2017-2022 v2.2 (Rosenfeld, Thomas &
Hausen), wave 1 (2017, n=3,510 incl. LGB oversample) with follow-ups in 2020
and 2022. Couple type from w1_same_sex_couple_gender. Dates from Q21 (met,
relationship start, first cohabitation, marriage, breakup), year + month
(month midpoint; missing month -> mid-year).

Timing sample: everyone who married the partner they report in 2017, current
spouses and, for unpartnered respondents, their most recent ex (who may have
divorced), so timing is not computed on intact marriages only.

Weights: w1_weight_combo (general population plus LGB oversample weighted
down). Medians and shares are weighted; n is unweighted.

Dissolution: wave-1 couples followed to 2020/2022 (w2_relationship_end,
w3_relationship_end_combo; partner death treated as censoring). Counts are
tiny for same-sex married couples, so these are descriptive only.
```

### `marriage_timing_chart.py`

```text
Same-sex couples married about a decade into their relationships; straight couples about three years in.

Method
------
Data: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford). Wave 1
(2017) is a probability sample of US adults from the Ipsos KnowledgePanel plus an LGB oversample; respondents were
re-interviewed in 2020 and 2022. All estimates use the wave-1 combined weight (w1_weight_combo), which folds the LGB
oversample back to population proportions. Couple type is HCMST's w1_same_sex_couple_gender (straight, gay male,
lesbian), from respondent and partner sex.

Panel A: years from the start of the romantic relationship (Q21B, year and month; missing month set to mid-year) to
the wedding (Q21D), for everyone who married the partner they reported in 2017, restricted to weddings in 2005 or
later. The sample includes divorced respondents' most recent ex-spouse, not only intact marriages. Bars are weighted
medians; whiskers are 95% bootstrap intervals (2,000 resamples of respondents).

Panel B: share of couples together in 2017 (married, or unmarried partners) who reported a divorce, separation or
breakup by their 2020 or 2022 interview, among those re-interviewed at least once. A partner's death is not counted
as a breakup. Bars are weighted shares; whiskers are 95% bootstrap intervals.

Purpose: tests the objection that lesbian couples' higher divorce rate on a marriage-duration clock (Socius 2019,
doi 10.1177/2378023119829312, from the 2009-2015 HCMST) arises because lesbians marry earlier in their relationships.
Calculations live in hcmst_timing.py (same folder), which this script imports.

Writes ~/Desktop/Recent Projects/Substack Notes/same_sex_marriage_timing_wm.png, the unwatermarked original under
Unwatermarked graphs/, and marriage_timing_chart.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyreadstat python notebooks/same_sex_divorce/marriage_timing_chart.py
```

## Results

### `marriage_timing_chart.csv`

| panel | group | type | est | lo | hi | n | events |
|---|---|---|---|---|---|---|---|
| A | Married 2005+ | F-M (straight) | 2.833 | 2.583 | 3.167 | 611 |  |
| A | Married 2005+ | M-M (gay) | 9.583 | 6.083 | 12.083 | 43 |  |
| A | Married 2005+ | F-F (lesbian) | 9.917 | 5.833 | 17.333 | 28 |  |
| B | Married | F-M (straight) | 4.688 | 3.459 | 5.897 | 1332 | 63.000 |
| B | Married | M-M (gay) | 6.268 | 0.000 | 16.186 | 33 | 2.000 |
| B | Married | F-F (lesbian) | 9.295 | 0.000 | 25.176 | 17 | 2.000 |
| B | Unmarried partners | F-M (straight) | 36.095 | 30.470 | 41.585 | 343 | 119.000 |
| B | Unmarried partners | M-M (gay) | 37.527 | 23.968 | 52.804 | 58 | 20.000 |
| B | Unmarried partners | F-F (lesbian) | 44.025 | 24.434 | 64.631 | 30 | 13.000 |

### `hcmst_timing_results.txt`

|  |
|
| ## 1. Share of currently partnered couples who are married (2017 |  weighted) |
|   F-M (straight)   n= 2638  married 75% |
|   M-M (gay)        n=  126  married 29% |
|   F-F (lesbian)    n=   92  married 33% |
|  |
| ## 2. Years from relationship start to marriage (all who married the reported partner) |
|   type              n   median [95% CI]        mean   cohab first   start->cohab med   cohab->marr med |
|   F-M (straight)   2040    2.0 [ 2.0 |   2.2]     3.3      49%          1.1               0.1 |
|   M-M (gay)          44    9.6 [ 5.2 |  12.1]    11.8      98%          0.5               9.2 |
|   F-F (lesbian)      31    8.4 [ 5.8 |  16.9]    11.7     100%          0.6               6.9 |
|  |
| ## 2b. Same |  relationships that began 2004 or later (any same-sex marriage legal somewhere in US) |
|   start>=2004  F-M (straight)   n= 476  median  2.2  mean  2.7 |
|   start>=2004  M-M (gay)        n=  20  median  5.1  mean  5.5 |
|   start>=2004  F-F (lesbian)    n=  12  median  5.8  mean  5.2 |
|   start>=2010  F-M (straight)   n= 193  median  1.8  mean  2.0 |
|   start>=2010  M-M (gay)        n=  11  median  3.4  mean  3.0 |
|   start>=2010  F-F (lesbian)    n=   4  median  2.1  mean  2.2 |
|  |
| ## 2c. Same-sex 'backlog': share of same-sex marriages whose relationship began before 2004 / before 2013 |
|   M-M (gay)        n=44  started<2004: 43%   started<2013: 94%   median marriage year 2015 |
|   F-F (lesbian)    n=31  started<2004: 59%   started<2013: 89%   median marriage year 2014 |
|  |
| ## 2d. Partnered but NOT married in 2017: years together so far (weighted median) |
|   F-M (straight)   n= 611  median years together  3.6  cohabiting 46% |
|   M-M (gay)        n=  82  median years together  6.2  cohabiting 50% |
|   F-F (lesbian)    n=  61  median years together  4.0  cohabiting 60% |
|  |
| ## 2e. Recent marriages only (married 2005+ / 2015+): start->marriage |  share cohabiting first |  cohab->marriage among cohab-first |
|   married 2005+  F-M (straight)   n= 614  start->marr med  2.8  cohab first  68%  cohab->marr med  2.1 |
|   married 2005+  M-M (gay)        n=  43  start->marr med  9.6  cohab first  98%  cohab->marr med  9.2 |
|   married 2005+  F-F (lesbian)    n=  28  start->marr med  9.9  cohab first 100%  cohab->marr med  8.4 |
|   married 2015+  F-M (straight)   n= 121  start->marr med  3.5  cohab first  81%  cohab->marr med  2.2 |
|   married 2015+  M-M (gay)        n=  16  start->marr med 11.0  cohab first  95%  cohab->marr med  9.8 |
|   married 2015+  F-F (lesbian)    n=   8  start->marr med  6.8  cohab first 100%  cohab->marr med  1.8 |
|  |
| ## 3. Married in 2017: respondent BA+ |  household income |  age (weighted) |
|   F-M (straight)   n=2004  BA+ 36%  median income cat 14/21  median age 53 |
|   M-M (gay)        n=  44  BA+ 63%  median income cat 16/21  median age 43 |
|   F-F (lesbian)    n=  31  BA+ 44%  median income cat 16/21  median age 50 |
|  |
| ## 4. Breakups/divorces 2017->2022 among couples intact in 2017 (followed in w2 or w3; death = censored) |
|   married            F-M (straight)   followed n=1332  ended  63  weighted share 4.7% |
|   married            M-M (gay)        followed n=  33  ended   2  weighted share 6.3% |
|   married            F-F (lesbian)    followed n=  17  ended   2  weighted share 9.3% |
|   unmarried partners F-M (straight)   followed n= 343  ended 119  weighted share 36.1% |
|   unmarried partners M-M (gay)        followed n=  58  ended  20  weighted share 37.5% |
|   unmarried partners F-F (lesbian)    followed n=  30  ended  13  weighted share 44.0% |

_Every 1th row of 48 shown; full file: [hcmst_timing_results.txt](hcmst_timing_results.txt)._

## Notes and caveats

# Caveats: same-sex marriage timing and breakups (HCMST 2017-2022)

- **Small same-sex samples.** 2005+ weddings: 43 gay-male and 28 lesbian respondents. Breakup follow-up: 33 gay-male
  and 17 lesbian married couples (2 breakups each), 58 and 30 unmarried. Panel B's same-sex differences are within
  sampling error; treat them as direction only.
- **Not the original chart's data.** The divorce curves this responds to (Socius 2019) used the 2009-2015 HCMST. This
  uses the separate 2017-2022 HCMST panel, a newer cohort with only five years of follow-up.
- **Legalization backlog.** Most same-sex weddings followed legalization (median wedding year 2014-2015), and about
  90% were of relationships begun before 2013. The decade-long gap reflects law as much as preference. For
  relationships begun in 2010 or later the gap shrinks (straight 1.8, gay 3.4, lesbian 2.1 years), but with only 11
  gay and 4 lesbian couples.
- **Survivor and recall effects.** Panel A covers marriages to the partner reported in 2017 (current spouse, or the
  most recent ex for unpartnered respondents). Earlier marriages that ended are missing. Dates are self-reported;
  missing months set to mid-year.
- **Attrition.** Panel B covers only couples re-interviewed in 2020 or 2022; weights are wave-1 weights, not
  attrition-adjusted.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `hcmst_timing.py`

```python
"""Same-sex vs different-sex marriage timing and dissolution in HCMST 2017-2022.

Tests a commenter's objections to the female-female / male-male / female-male
divorce chart (Socius 2019, doi 10.1177/2378023119829312, which used the
original 2009-2015 HCMST):

  1. Lesbians marry more often than gay men (selection into marriage).
  2. Lesbians marry earlier in the relationship ("year 0 of marriage is preceded
     by 5+ years of cohabitation for straight and gay couples but only 2 for
     lesbians"), so a marriage-duration clock counts their fragile early years.
  3. Married gay men are richer and more educated.

Data: How Couples Meet and Stay Together 2017-2022 v2.2 (Rosenfeld, Thomas &
Hausen), wave 1 (2017, n=3,510 incl. LGB oversample) with follow-ups in 2020
and 2022. Couple type from w1_same_sex_couple_gender. Dates from Q21 (met,
relationship start, first cohabitation, marriage, breakup), year + month
(month midpoint; missing month -> mid-year).

Timing sample: everyone who married the partner they report in 2017, current
spouses and, for unpartnered respondents, their most recent ex (who may have
divorced), so timing is not computed on intact marriages only.

Weights: w1_weight_combo (general population plus LGB oversample weighted
down). Medians and shares are weighted; n is unweighted.

Dissolution: wave-1 couples followed to 2020/2022 (w2_relationship_end,
w3_relationship_end_combo; partner death treated as censoring). Counts are
tiny for same-sex married couples, so these are descriptive only.
"""
import sys
import numpy as np
import pandas as pd

PATH = "~/src/revimg/notebooks/us_public_data/hcmst/hcmst_2017_2022_v2.2.dta"
TYPES = {0: "F-M (straight)", 1: "M-M (gay)", 2: "F-F (lesbian)"}


def wq(x, w, q=0.5):
    m = x.notna() & w.notna()
    x, w = x[m].to_numpy(), w[m].to_numpy()
    if len(x) == 0:
        return np.nan
    o = np.argsort(x)
    x, w = x[o], w[o]
    c = np.cumsum(w) / w.sum()
    return x[np.searchsorted(c, q)]


def wmean(x, w):
    m = x.notna() & w.notna()
    return np.average(x[m], weights=w[m]) if m.any() else np.nan


def boot_median_ci(x, w, n=2000, seed=1):
    m = x.notna()
    x, w = x[m].reset_index(drop=True), w[m].reset_index(drop=True)
    rng = np.random.default_rng(seed)
    vals = [wq(x.iloc[i], w.iloc[i]) for i in (rng.integers(0, len(x), len(x)) for _ in range(n))]
    return np.percentile(vals, [2.5, 97.5])


def ym(y, m):
    return y + (m.fillna(6.5).clip(1, 12) - 0.5) / 12


d = pd.read_stata(PATH, convert_categoricals=False)
d = d[d.w1_same_sex_couple_gender.notna()].copy()
d["type"] = d.w1_same_sex_couple_gender.map(TYPES)
w = d.w1_weight_combo
d["start"] = ym(d.w1_q21b_year, d.w1_q21b_month)
d["cohab"] = ym(d.w1_q21c_year, d.w1_q21c_month)
d["marr"] = ym(d.w1_q21d_year, d.w1_q21d_month)
d["start_to_marr"] = d.marr - d.start
d["start_to_cohab"] = d.cohab - d.start
d["cohab_to_marr"] = d.marr - d.cohab
d.loc[d.start_to_marr < 0, ["start_to_marr"]] = np.nan
d["cohab_first"] = np.where(d.cohab.notna() & d.marr.notna(), (d.cohab < d.marr - 1 / 12).astype(float), np.nan)

out = []
P = lambda *a: (print(*a), out.append(" ".join(map(str, a))))

# --- 1. Who marries -------------------------------------------------------
P("\n## 1. Share of currently partnered couples who are married (2017, weighted)")
cur = d[d.w1_partnership_status.isin([1, 2])]
for t in TYPES.values():
    s = cur[cur.type == t]
    P(f"  {t:16s} n={len(s):5d}  married {wmean((s.w1_partnership_status == 1).astype(float), s.w1_weight_combo):.0%}")

# --- 2. Timing --------------------------------------------------------------
mar = d[d.marr.notna() & d.start.notna()]
P("\n## 2. Years from relationship start to marriage (all who married the reported partner)")
P("  type              n   median [95% CI]        mean   cohab first   start->cohab med   cohab->marr med")
for t in TYPES.values():
    s = mar[mar.type == t]
    ws = s.w1_weight_combo
    lo, hi = boot_median_ci(s.start_to_marr, ws)
    P(f"  {t:16s} {len(s):4d}   {wq(s.start_to_marr, ws):4.1f} [{lo:4.1f}, {hi:4.1f}]   {wmean(s.start_to_marr, ws):5.1f}"
      f"   {wmean(s.cohab_first, ws):6.0%}        {wq(s.start_to_cohab, ws):5.1f}             {wq(s.cohab_to_marr, ws):5.1f}")

P("\n## 2b. Same, relationships that began 2004 or later (any same-sex marriage legal somewhere in US)")
for yr0, lab in [(2004, "start>=2004"), (2010, "start>=2010")]:
    s0 = mar[mar.start >= yr0]
    for t in TYPES.values():
        s = s0[s0.type == t]
        P(f"  {lab}  {t:16s} n={len(s):4d}  median {wq(s.start_to_marr, s.w1_weight_combo):4.1f}  mean {wmean(s.start_to_marr, s.w1_weight_combo):4.1f}")

P("\n## 2c. Same-sex 'backlog': share of same-sex marriages whose relationship began before 2004 / before 2013")
for t in list(TYPES.values())[1:]:
    s = mar[mar.type == t]
    P(f"  {t:16s} n={len(s)}  started<2004: {wmean((s.start < 2004).astype(float), s.w1_weight_combo):.0%}"
      f"   started<2013: {wmean((s.start < 2013).astype(float), s.w1_weight_combo):.0%}"
      f"   median marriage year {wq(s.marr, s.w1_weight_combo):.0f}")

P("\n## 2d. Partnered but NOT married in 2017: years together so far (weighted median)")
unm = d[(d.w1_partnership_status == 2) & d.start.notna()]
for t in TYPES.values():
    s = unm[unm.type == t]
    P(f"  {t:16s} n={len(s):4d}  median years together {wq(2017.5 - s.start, s.w1_weight_combo):4.1f}  cohabiting {wmean((s.w1_q19 == 1).astype(float), s.w1_weight_combo):.0%}")

P("\n## 2e. Recent marriages only (married 2005+ / 2015+): start->marriage, share cohabiting first, cohab->marriage among cohab-first")
for yr0 in (2005, 2015):
    s0 = mar[mar.marr >= yr0]
    for t in TYPES.values():
        s = s0[s0.type == t]
        cf = s[s.cohab_first == 1]
        P(f"  married {yr0}+  {t:16s} n={len(s):4d}  start->marr med {wq(s.start_to_marr, s.w1_weight_combo):4.1f}"
          f"  cohab first {wmean(s.cohab_first, s.w1_weight_combo):4.0%}  cohab->marr med {wq(cf.cohab_to_marr, cf.w1_weight_combo):4.1f}")

# --- 3. Selection on SES ---------------------------------------------------
P("\n## 3. Married in 2017: respondent BA+, household income, age (weighted)")
m17 = d[d.w1_partnership_status == 1]
for t in TYPES.values():
    s = m17[m17.type == t]
    ws = s.w1_weight_combo
    P(f"  {t:16s} n={len(s):4d}  BA+ {wmean((s.w1_ppeducat == 4).astype(float), ws):.0%}"
      f"  median income cat {wq(s.w1_ppincimp, ws):.0f}/21  median age {wq(s.w1_ppage, ws):.0f}")

# --- 4. Prospective dissolution 2017 -> 2022 -------------------------------
P("\n## 4. Breakups/divorces 2017->2022 among couples intact in 2017 (followed in w2 or w3; death = censored)")
d["followed"] = d.w2_relationship_end.notna() | d.w3_relationship_end_combo.notna()
d["ended"] = d.w2_relationship_end.isin([1, 2]) | d.w3_relationship_end_combo.isin([1, 2])
# codes: 1 = divorce, 2 = separation/breakup, 3 = partner died
for st, lab in [(1, "married"), (2, "unmarried partners")]:
    s0 = d[(d.w1_partnership_status == st) & d.followed]
    for t in TYPES.values():
        s = s0[s0.type == t]
        P(f"  {lab:18s} {t:16s} followed n={len(s):4d}  ended {int(s.ended.sum()):3d}  weighted share {wmean(s.ended.astype(float), s.w1_weight_combo):.1%}")

open(__file__.replace(".py", "_results.txt"), "w").write("\n".join(out) + "\n")
```

### `marriage_timing_chart.py`

```python
"""Same-sex couples married about a decade into their relationships; straight couples about three years in.

Method
------
Data: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford). Wave 1
(2017) is a probability sample of US adults from the Ipsos KnowledgePanel plus an LGB oversample; respondents were
re-interviewed in 2020 and 2022. All estimates use the wave-1 combined weight (w1_weight_combo), which folds the LGB
oversample back to population proportions. Couple type is HCMST's w1_same_sex_couple_gender (straight, gay male,
lesbian), from respondent and partner sex.

Panel A: years from the start of the romantic relationship (Q21B, year and month; missing month set to mid-year) to
the wedding (Q21D), for everyone who married the partner they reported in 2017, restricted to weddings in 2005 or
later. The sample includes divorced respondents' most recent ex-spouse, not only intact marriages. Bars are weighted
medians; whiskers are 95% bootstrap intervals (2,000 resamples of respondents).

Panel B: share of couples together in 2017 (married, or unmarried partners) who reported a divorce, separation or
breakup by their 2020 or 2022 interview, among those re-interviewed at least once. A partner's death is not counted
as a breakup. Bars are weighted shares; whiskers are 95% bootstrap intervals.

Purpose: tests the objection that lesbian couples' higher divorce rate on a marriage-duration clock (Socius 2019,
doi 10.1177/2378023119829312, from the 2009-2015 HCMST) arises because lesbians marry earlier in their relationships.
Calculations live in hcmst_timing.py (same folder), which this script imports.

Writes ~/Desktop/Recent Projects/Substack Notes/same_sex_marriage_timing_wm.png, the unwatermarked original under
Unwatermarked graphs/, and marriage_timing_chart.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyreadstat python notebooks/same_sex_divorce/marriage_timing_chart.py
"""
import contextlib
import io
import runpy
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

with contextlib.redirect_stdout(io.StringIO()):
    g = runpy.run_path(str(HERE / "hcmst_timing.py"))
d, mar, wq, wmean, TYPES = g["d"], g["mar"], g["wq"], g["wmean"], g["TYPES"]
ORDER = list(TYPES.values())
LABEL = {ORDER[0]: "Straight", ORDER[1]: "Gay male", ORDER[2]: "Lesbian"}


def boot(x, w, stat, n=2000, seed=7):
    m = x.notna()
    x, w = x[m].to_numpy(), w[m].to_numpy()
    rng = np.random.default_rng(seed)
    vals = []
    for _ in range(n):
        i = rng.integers(0, len(x), len(x))
        vals.append(stat(pd.Series(x[i]), pd.Series(w[i])))
    return stat(pd.Series(x), pd.Series(w)), *np.percentile(vals, [2.5, 97.5]), int(m.sum())


rows = []
recent = mar[mar.marr >= 2005]
for t in ORDER:
    s = recent[recent.type == t]
    est, lo, hi, n = boot(s.start_to_marr, s.w1_weight_combo, wq)
    rows.append(dict(panel="A", group="Married 2005+", type=t, est=est, lo=lo, hi=hi, n=n))
for st, lab in [(1, "Married"), (2, "Unmarried partners")]:
    s0 = d[(d.w1_partnership_status == st) & d.followed]
    for t in ORDER:
        s = s0[s0.type == t]
        est, lo, hi, n = boot(s.ended.astype(float), s.w1_weight_combo, wmean)
        rows.append(dict(panel="B", group=lab, type=t, est=est * 100, lo=lo * 100, hi=hi * 100, n=n,
                         events=int(s.ended.sum())))
res = pd.DataFrame(rows)
res.round(3).to_csv(HERE / "marriage_timing_chart.csv", index=False)
print(res.round(2).to_string(index=False))

# ---- chart -------------------------------------------------------------------------------------------------
pb.apply()
COL = {ORDER[0]: pb.NAVY, ORDER[1]: pb.GRAYS[0], ORDER[2]: pb.GRAYS[2]}
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED

fig = plt.figure(figsize=(11, 6.4))
axA = fig.add_axes([0.06, 0.17, 0.36, 0.56])
axB = fig.add_axes([0.53, 0.17, 0.44, 0.56])
fig.text(0.04, 0.94, "Same-sex couples married a decade into their relationships",
         fontsize=17, fontweight="bold", color=INK)
fig.text(0.04, 0.865,
         "Straight couples wed about three years in, so a clock that starts at the wedding skips far more of the early, "
         "fragile years\nfor gay and lesbian couples alike. Lesbian couples still split up somewhat more often, unmarried "
         "as well as married.",
         fontsize=10.5, color=INK2, va="top", linespacing=1.45)


def bars(ax, sub, xs, fmt):
    for x, (_, r) in zip(xs, sub.iterrows()):
        ax.bar(x, r.est, width=0.72, color=COL[r.type], zorder=2)
        ax.plot([x, x], [r.lo, r.hi], color=INK, lw=1.1, zorder=3)
        ax.text(x, r.hi + ax.get_ylim()[1] * 0.02, fmt(r), ha="center", va="bottom", fontsize=10.5,
                fontweight="bold", color=INK)


A = res[res.panel == "A"]
axA.set_ylim(0, 19)
bars(axA, A, range(3), lambda r: f"{r.est:.1f} yrs")
axA.set_xticks(range(3), [f"{LABEL[t]}\n(n={n})" for t, n in zip(A.type, A.n)], fontsize=10)
axA.set_yticks([0, 5, 10, 15])
axA.tick_params(axis="y", labelsize=9.5)
axA.set_title("A   Years from first dating to wedding", loc="left", fontsize=11.5, fontweight="bold",
              color=INK, pad=18)
axA.text(0, 1.0, "Median, weddings in 2005 or later", transform=axA.transAxes, fontsize=9.5, color=INK2, va="bottom")

B = res[res.panel == "B"]
xs = [0, 1, 2, 3.6, 4.6, 5.6]
axB.set_ylim(0, 76)
bars(axB, B, xs, lambda r: f"{r.est:.0f}%")
axB.set_xticks(xs, [f"{LABEL[t]}\n{e} of {n}" for t, n, e in zip(B.type, B.n, B.events.astype(int))], fontsize=9.5)
axB.set_yticks([0, 20, 40, 60])
axB.set_yticklabels(["0", "20", "40", "60%"])
axB.tick_params(axis="y", labelsize=9.5)
for x, lab in [(1, "Married in 2017"), (4.6, "Unmarried partners in 2017")]:
    axB.text(x, 71, lab, ha="center", fontsize=10.5, fontweight="bold", color=INK)
axB.set_title("B   Couples together in 2017 who split up by 2022", loc="left", fontsize=11.5,
              fontweight="bold", color=INK, pad=18)
axB.text(0, 1.0, "Share who broke up, separated or divorced; labels show breakups of couples followed",
         transform=axB.transAxes, fontsize=9.5, color=INK2, va="bottom")

fig.text(0.04, 0.035,
         "Source: How Couples Meet and Stay Together 2017-2022 (Rosenfeld, Thomas & Hausen, Stanford), weighted. "
         "Whiskers are 95% bootstrap intervals; same-sex samples are small.\n"
         "A includes divorced respondents' ex-spouses. B: breakup, separation or divorce reported in 2020 or 2022; "
         "partner deaths excluded.",
         fontsize=8.3, color=MUTED, linespacing=1.5)

out = NOTES / "Unwatermarked graphs" / "same_sex_marriage_timing.png"
out.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
wm = NOTES / (out.stem + "_wm.png")
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print(out, wm, sep="\n")
```
