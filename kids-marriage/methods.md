# Kids and marital happiness by SES (GSS 1973-2024) and what splits troubled marriages (NSFH 1987-88)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-14.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/kids-marriage/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `marriage_kids_data.py`

```text
Are marriages with or without children happier? And what splits troubled marriages from the rest?

Data
----
1. General Social Survey, cumulative file 1973-2024 (gss7224_r2.dta). Currently married respondents
   who answered HAPMAR ("Taking things all together, how would you describe your marriage? Would you
   say that your marriage is very happy, pretty happy, or not too happy?"). Outcome: share "very happy".
   Weight: WTSSPS where present, else WTSSALL.
   - Parent = CHILDS > 0 (ever had a child). Kids at home = any household member under 18
     (BABIES + PRETEEN + TEENS > 0); GSS does not say whether they are the respondent's own.
   - Life stages: no kids & under 45; kids under 18 at home; kids but none under 18 at home
     ("grown / empty nest"); no kids & 45+.
   - Like-for-like gap: respondents aged 25-49, parents vs non-parents, from a weighted linear
     probability model with 5-year age-band dummies, survey-year dummies and sex; HC1 robust SEs.
     Run on everyone and separately within each SES stratum: degree (HS or less / some college or
     junior college / BA+) and family income tercile (REALINC, terciles within survey year).

2. National Survey of Families and Households, wave 1 (1987-88, ICPSR 6041). Married respondents
   living with their spouse (MARCOHAB = 1). Outcome: E715, "During the past year, have you ever
   thought your marriage was in trouble?" (yes = "troubled"). Cross-check: E701 marital happiness on
   a 1-7 scale (7 = very happy). Weight: AWEIGHT.
   - Same parent/kids-at-home splits (K1/K3/K4: biological, step or adopted child under 18 in HH;
     M204 children born/fathered).
   - "Splitters": every candidate variable is binned, and its weighted troubled-share is computed
     in each bin (bins with < 100 respondents dropped). Variables are ranked by the spread between
     their highest and lowest bin. Two families are kept apart: background/structural variables (who
     the couple is: kids, SES, age, duration, remarriage, religion, premarital cohabitation, age at
     marriage, race) and inside-the-marriage variables (time together, sex frequency, arguments,
     money disagreements, perceived fairness, physical fights). The second family is closer to a
     description of a troubled marriage than a cause of one.
   - A depth-3 weighted decision tree on the background variables gives the joint splits.

Outputs (next to this script): gss_stages.csv, gss_gap_by_ses.csv, nsfh_stages.csv,
nsfh_splitters.csv, nsfh_tree.txt, summary.txt.
```

### `marriage_kids_charts.py`

```text
Charts: are marriages with or without kids happier, and what splits troubled marriages from the rest.

Method
------
Numbers come from marriage_kids_data.py (run it first); see its docstring for the full method. In short:

Chart 1 (kids_marriage_happiness), General Social Survey 1973-2024, currently married respondents,
HAPMAR "very happy" vs "pretty happy" / "not too happy", weighted by WTSSPS (WTSSALL where missing).
  A: share "very happy" by life stage: no kids and under 45; any household member under 18
     ("kids at home"); has had kids but none under 18 at home; no kids and 45+.
  B: like-for-like gap, ages 25-49: parents (CHILDS > 0) minus non-parents, from a weighted linear
     probability model with 5-year age bands, survey-year dummies and sex, run within each group.
     Whiskers are 95% intervals from HC1 robust standard errors. Education from DEGREE; income terciles
     of REALINC within each survey year.

Chart 2 (troubled_marriage_splitters), National Survey of Families and Households wave 1 (1987-88),
married respondents living with their spouse, weighted by AWEIGHT. Outcome: "During the past year, have
you ever thought your marriage was in trouble?" (20% yes). For each variable, the dots are the lowest-
and highest-trouble bins (bins under 100 respondents dropped), adjusted for 5-year age band and sex by
a weighted linear probability model, averaged over the whole sample. Red rows describe life inside the
marriage (conflict, time together, sex, fairness); gray rows describe who the couple is.

Writes ~/Desktop/Recent Projects/Substack Notes/kids_marriage_happiness_wm.png and
troubled_marriage_splitters_wm.png, unwatermarked originals under Unwatermarked graphs/.

Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/marriage_kids_charts.py
```

## Results

### `gss_stages.csv`

| stage | very_happy | se | not_too_happy | n | mean_age |
|---|---|---|---|---|---|
| Kids grown / out | 0.643 | 0.005 | 0.029 | 15119 | 58.439 |
| Kids under 18 at home | 0.594 | 0.005 | 0.034 | 14834 | 38.856 |
| No kids, 45+ | 0.634 | 0.013 | 0.022 | 1746 | 60.301 |
| No kids, under 45 | 0.723 | 0.009 | 0.019 | 3215 | 30.154 |

### `gss_gap_by_ses.csv`

| group | nonparent_vh | parent_vh | raw_gap | adj_gap | adj_se | n | n_nonparent | share_nonparent |
|---|---|---|---|---|---|---|---|---|
| All married, 25-49 | 0.697 | 0.603 | -0.094 | -0.087 | 0.011 | 18594 | 2906 | 0.155 |
| Degree: HS or less | 0.658 | 0.589 | -0.069 | -0.072 | 0.016 | 11759 | 1389 | 0.119 |
| Degree: Some college / JC | 0.667 | 0.583 | -0.083 | -0.067 | 0.040 | 1300 | 233 | 0.180 |
| Degree: BA+ | 0.747 | 0.647 | -0.101 | -0.061 | 0.018 | 5511 | 1282 | 0.234 |
| Income: Bottom third | 0.646 | 0.553 | -0.092 | -0.079 | 0.022 | 5804 | 859 | 0.152 |
| Income: Middle third | 0.723 | 0.612 | -0.110 | -0.103 | 0.018 | 5795 | 978 | 0.169 |
| Income: Top third | 0.720 | 0.638 | -0.082 | -0.057 | 0.020 | 5814 | 892 | 0.148 |
| Men | 0.674 | 0.622 | -0.051 | -0.046 | 0.016 | 8393 | 1428 | 0.171 |
| Women | 0.721 | 0.586 | -0.135 | -0.129 | 0.015 | 10195 | 1477 | 0.141 |
| Decade: 1970s | 0.720 | 0.630 | -0.090 | -0.088 | 0.030 | 3268 | 367 | 0.111 |
| Decade: 1980s | 0.697 | 0.596 | -0.101 | -0.109 | 0.023 | 4422 | 640 | 0.148 |
| Decade: 1990s | 0.723 | 0.591 | -0.132 | -0.116 | 0.021 | 3970 | 655 | 0.159 |
| Decade: 2000s | 0.678 | 0.588 | -0.091 | -0.087 | 0.029 | 2623 | 437 | 0.168 |
| Decade: 2010s | 0.700 | 0.615 | -0.085 | -0.072 | 0.029 | 2430 | 442 | 0.177 |
| Decade: 2020s | 0.648 | 0.606 | -0.042 | -0.016 | 0.037 | 1881 | 365 | 0.182 |

### `nsfh_stages.csv`

| stage | troubled | se | very_happy | n | mean_age |
|---|---|---|---|---|---|
| Kids grown / out | 0.113 | 0.008 | 0.517 | 1892 | 59.645 |
| Kids under 18 at home | 0.272 | 0.009 | 0.386 | 3316 | 36.121 |
| No kids, 45+ | 0.109 | 0.026 | 0.582 | 164 | 63.047 |
| No kids, under 45 | 0.241 | 0.018 | 0.497 | 712 | 29.204 |

### `nsfh_splitters.csv`

| family | variable | level | troubled | se | n | spread | hi_level | lo_level | troubled_age_adj | spread_age_adj |
|---|---|---|---|---|---|---|---|---|---|---|
| background | Kids under 18 at home | No | 0.135 | 0.007 | 2769 | 0.138 | Yes | No | 0.177 | 0.053 |
| background | Number of kids at home | 0 | 0.135 | 0.007 | 2690 | 0.141 | 2 | 0 | 0.178 | 0.060 |
| background | Number of kids at home | 2 | 0.276 | 0.014 | 1317 | 0.141 | 2 | 0 | 0.232 | 0.060 |
| background | Youngest child under 5 | 5-18 | 0.266 | 0.012 | 1686 | 0.146 | Under 5 | No kids home | 0.245 | 0.066 |
| background | Youngest child under 5 | Under 5 | 0.280 | 0.012 | 1630 | 0.146 | Under 5 | No kids home | 0.210 | 0.066 |
| background | Stepchild in household | Yes | 0.301 | 0.029 | 292 | 0.100 | Yes | No | 0.258 | 0.056 |
| background | Ever had children | Yes | 0.204 | 0.006 | 5208 | 0.002 | No | Yes | 0.209 | 0.044 |
| background | Education | HS | 0.206 | 0.009 | 2421 | 0.100 | Some college | No HS diploma | 0.204 | 0.040 |
| background | Education | Some college | 0.237 | 0.014 | 1217 | 0.100 | Some college | No HS diploma | 0.214 | 0.040 |
| background | Couple income / poverty line | 4-6x | 0.216 | 0.014 | 1108 | 0.026 | 4-6x | 6x+ | 0.212 | 0.015 |
| background | Couple income / poverty line | <2x | 0.208 | 0.013 | 1310 | 0.026 | 4-6x | 6x+ | 0.209 | 0.015 |
| background | Respondent age | 40s | 0.214 | 0.014 | 1084 | 0.240 | <30 | 65+ |  |  |
| background | Respondent age | 65+ | 0.064 | 0.010 | 709 | 0.240 | <30 | 65+ |  |  |
| background | Years married | 10-19 | 0.252 | 0.013 | 1344 | 0.231 | 3-9 | 35+ | 0.231 | 0.114 |
| background | Years married | 3-9 | 0.302 | 0.013 | 1688 | 0.231 | 3-9 | 35+ | 0.265 | 0.114 |
| background | Years married | <3 | 0.255 | 0.015 | 1022 | 0.231 | 3-9 | 35+ | 0.195 | 0.114 |
| background | Age at this marriage | 23-26 | 0.212 | 0.013 | 1366 | 0.014 | 23-26 | 20-22 | 0.216 | 0.066 |
| background | Age at this marriage | Under 20 | 0.201 | 0.012 | 1376 | 0.014 | 23-26 | 20-22 | 0.173 | 0.066 |
| background | Married before | Yes | 0.249 | 0.014 | 1371 | 0.056 | Yes | No | 0.263 | 0.074 |
| background | Lived together before marrying | Yes | 0.348 | 0.017 | 1014 | 0.166 | Yes | No | 0.285 | 0.093 |
| background | Religious attendance | Never | 0.243 | 0.014 | 1232 | 0.090 | <monthly | weekly+ | 0.245 | 0.079 |
| background | Religious attendance | weekly+ | 0.156 | 0.008 | 2416 | 0.090 | <monthly | weekly+ | 0.166 | 0.079 |
| background | Race | Hispanic | 0.152 | 0.022 | 319 | 0.057 | Black | Hispanic | 0.120 | 0.089 |
| background | Respondent sex | Husband | 0.182 | 0.008 | 2782 | 0.044 | Wife | Husband | 0.190 | 0.027 |
| background | Education gap with spouse | 1-2 yrs | 0.247 | 0.022 | 513 | 0.037 | 3+ yrs | Same | 0.240 | 0.056 |
| background | Education gap with spouse | Same | 0.236 | 0.024 | 405 | 0.037 | 3+ yrs | Same | 0.231 | 0.056 |
| inside | Time alone together | 2-3x/week | 0.224 | 0.014 | 1120 | 0.310 | Never/monthly | Almost daily | 0.207 | 0.277 |
| inside | Time alone together | Never/monthly | 0.421 | 0.025 | 541 | 0.310 | Never/monthly | Almost daily | 0.404 | 0.277 |
| inside | Sex in past month | 1-3 | 0.267 | 0.016 | 950 | 0.068 | 1-3 | 4-8 | 0.295 | 0.212 |
| inside | Sex in past month | 9+ | 0.216 | 0.012 | 1505 | 0.068 | 1-3 | 4-8 | 0.145 | 0.212 |
| inside | Disagree about money | Monthly or less | 0.217 | 0.010 | 2297 | 0.452 | Weekly+ | Never | 0.204 | 0.408 |
| inside | Disagree about money | Several/month | 0.391 | 0.021 | 716 | 0.452 | Weekly+ | Never | 0.369 | 0.408 |
| inside | Disagree about sex | Monthly or less | 0.299 | 0.014 | 1428 | 0.324 | Weekly+ | Never | 0.282 | 0.285 |
| inside | Disagree about sex | Several/month | 0.439 | 0.028 | 413 | 0.324 | Weekly+ | Never | 0.419 | 0.285 |
| inside | Disagree about chores | Monthly or less | 0.231 | 0.010 | 2388 | 0.391 | Weekly+ | Never | 0.217 | 0.344 |
| inside | Disagree about chores | Several/month | 0.371 | 0.022 | 626 | 0.391 | Weekly+ | Never | 0.347 | 0.344 |
| inside | Disagree about the children | Monthly or less | 0.228 | 0.012 | 1562 | 0.331 | Weekly+ | Never | 0.214 | 0.288 |
| inside | Disagree about the children | Several/month | 0.359 | 0.023 | 575 | 0.331 | Weekly+ | Never | 0.342 | 0.288 |
| inside | Argue heatedly / shout | Never | 0.071 | 0.006 | 2027 | 0.484 | Often/always | Never | 0.091 | 0.440 |
| inside | Argue heatedly / shout | Seldom | 0.193 | 0.010 | 2180 | 0.484 | Often/always | Never | 0.185 | 0.440 |
| inside | Chores fair? | Fair | 0.154 | 0.006 | 4206 | 0.299 | Very unfair to me | Fair | 0.164 | 0.274 |
| inside | Chores fair? | Unfair to spouse | 0.261 | 0.018 | 767 | 0.299 | Very unfair to me | Fair | 0.240 | 0.274 |
| inside | Physical fight past year | No | 0.167 | 0.006 | 5441 | 0.466 | Yes | No | 0.169 | 0.437 |

_Every 2th row of 86 shown; full file: [nsfh_splitters.csv](nsfh_splitters.csv)._

## Notes and caveats

# Caveats: kids, SES and marital happiness

- **Cross-sectional, survivor-filtered.** Unhappy marriages end in divorce, so older and longer marriages
  (empty nesters, 45+ childless, 35+ years married) are pre-selected toward happy ones. The life-stage
  bars are snapshots, not the path one couple follows.
- **Selection into parenthood.** Childless married 25-49-year-olds differ from parents (more educated, more
  often recently married). The parenthood gap adjusts for age, year and sex only, not marriage duration.
  Panel-data studies (e.g. Doss et al. 2009; Twenge, Campbell & Foster 2003 meta-analysis, d around -0.2)
  find a similar-sized drop after the first birth, so the gap is not just selection, but the cross-section
  cannot prove that.
- **GSS "kids at home"** counts any household member under 18, not only the respondent's own children.
- **SES moderation is weak.** Adjusted gaps run -6 to -10 points across education and income groups with
  overlapping intervals; this does not reproduce the Twenge et al. finding of a larger penalty at high SES.
- **Recent years.** The GSS gap is -2 pts (95% interval roughly -9 to +6) in 2021-24, down from -7 to
  -12 in earlier decades. Mode changes (web/push-to-web in 2021-24) and small childless samples make this
  provisional.
- **NSFH is 1987-88.** It is the best US survey with a "marriage in trouble" item plus detailed conflict
  items, but it is old. 20% said yes; "trouble now" was 21%; 12.5% rated their marriage 4 or less on 1-7.
- **Inside-the-marriage variables are partly symptoms.** Shouting, fights, money disagreements and little
  time together describe a troubled marriage as much as they predict one. They are shown to answer "what
  separates troubled from untroubled marriages", not as causes.
- **Premarital cohabitation** in 1987-88 was a minority, selected behaviour; its association with trouble
  has since weakened (Rosenfeld & Roesler 2019 find it reverses within the first year of marriage).
- Splitter spreads are adjusted for 5-year age band and sex only; bins under 100 respondents are dropped.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `marriage_kids_data.py`

```python
"""Are marriages with or without children happier? And what splits troubled marriages from the rest?

Data
----
1. General Social Survey, cumulative file 1973-2024 (gss7224_r2.dta). Currently married respondents
   who answered HAPMAR ("Taking things all together, how would you describe your marriage? Would you
   say that your marriage is very happy, pretty happy, or not too happy?"). Outcome: share "very happy".
   Weight: WTSSPS where present, else WTSSALL.
   - Parent = CHILDS > 0 (ever had a child). Kids at home = any household member under 18
     (BABIES + PRETEEN + TEENS > 0); GSS does not say whether they are the respondent's own.
   - Life stages: no kids & under 45; kids under 18 at home; kids but none under 18 at home
     ("grown / empty nest"); no kids & 45+.
   - Like-for-like gap: respondents aged 25-49, parents vs non-parents, from a weighted linear
     probability model with 5-year age-band dummies, survey-year dummies and sex; HC1 robust SEs.
     Run on everyone and separately within each SES stratum: degree (HS or less / some college or
     junior college / BA+) and family income tercile (REALINC, terciles within survey year).

2. National Survey of Families and Households, wave 1 (1987-88, ICPSR 6041). Married respondents
   living with their spouse (MARCOHAB = 1). Outcome: E715, "During the past year, have you ever
   thought your marriage was in trouble?" (yes = "troubled"). Cross-check: E701 marital happiness on
   a 1-7 scale (7 = very happy). Weight: AWEIGHT.
   - Same parent/kids-at-home splits (K1/K3/K4: biological, step or adopted child under 18 in HH;
     M204 children born/fathered).
   - "Splitters": every candidate variable is binned, and its weighted troubled-share is computed
     in each bin (bins with < 100 respondents dropped). Variables are ranked by the spread between
     their highest and lowest bin. Two families are kept apart: background/structural variables (who
     the couple is: kids, SES, age, duration, remarriage, religion, premarital cohabitation, age at
     marriage, race) and inside-the-marriage variables (time together, sex frequency, arguments,
     money disagreements, perceived fairness, physical fights). The second family is closer to a
     description of a troubled marriage than a cause of one.
   - A depth-3 weighted decision tree on the background variables gives the joint splits.

Outputs (next to this script): gss_stages.csv, gss_gap_by_ses.csv, nsfh_stages.csv,
nsfh_splitters.csv, nsfh_tree.txt, summary.txt.
"""
import numpy as np
import pandas as pd
from pathlib import Path

OUT = Path(__file__).parent
GSS = Path.home() / "src/revimg/notebooks/us_public_data/gss7224_r2.dta"
NSFH = Path.home() / "src/revimg/notebooks/us_public_data/nsfh/wave1/ICPSR_06041/DS0001/06041-0001-Data.dta"
log = []


def say(*a):
    s = " ".join(str(x) for x in a)
    print(s)
    log.append(s)


def wmean(y, w):
    y, w = np.asarray(y, float), np.asarray(w, float)
    p = np.sum(w * y) / np.sum(w)
    neff = w.sum() ** 2 / np.sum(w ** 2)
    return p, np.sqrt(p * (1 - p) / neff), len(y)


def wls(y, X, w):
    """Weighted LS with HC1 robust SEs. X: DataFrame incl. constant."""
    Xv, yv, wv = X.to_numpy(float), np.asarray(y, float), np.asarray(w, float)
    wv = wv / wv.mean()
    sw = np.sqrt(wv)
    Xw, yw = Xv * sw[:, None], yv * sw
    beta, *_ = np.linalg.lstsq(Xw, yw, rcond=None)
    e = yw - Xw @ beta
    XtXi = np.linalg.pinv(Xw.T @ Xw)
    n, k = Xw.shape
    V = XtXi @ (Xw.T * e ** 2) @ Xw @ XtXi * n / (n - k)
    return pd.Series(beta, X.columns), pd.Series(np.sqrt(np.diag(V)), X.columns)


# ---------------------------------------------------------------- GSS
cols = ["year", "marital", "hapmar", "childs", "babies", "preteen", "teens", "age", "sex",
        "degree", "realinc", "wtssall", "wtssps"]
g = pd.read_stata(GSS, columns=cols, convert_categoricals=False)
g = g[(g.marital == 1) & g.hapmar.between(1, 3) & g.age.between(18, 89) & g.childs.between(0, 8)].copy()
g["w"] = g.wtssps.fillna(g.wtssall)
g = g[g.w > 0]
g["vh"] = (g.hapmar == 1).astype(float)
g["kids_home"] = g[["babies", "preteen", "teens"]].fillna(0).sum(1) > 0
g["parent"] = g.childs > 0
g["stage"] = np.select(
    [~g.parent & (g.age < 45), g.kids_home & g.parent, g.parent & ~g.kids_home, ~g.parent & (g.age >= 45)],
    ["No kids, under 45", "Kids under 18 at home", "Kids grown / out", "No kids, 45+"], "other")
say(f"GSS married with HAPMAR: n={len(g):,}, years {g.year.min()}-{g.year.max()}")
say(f"GSS overall very happy: {wmean(g.vh, g.w)[0]:.3f}; not too happy: {wmean(g.hapmar == 3, g.w)[0]:.3f}")

rows = []
for st, d in g[g.stage != "other"].groupby("stage"):
    p, se, n = wmean(d.vh, d.w)
    nt = wmean(d.hapmar == 3, d.w)[0]
    rows.append(dict(stage=st, very_happy=p, se=se, not_too_happy=nt, n=n, mean_age=np.average(d.age, weights=d.w)))
gs = pd.DataFrame(rows)
say(gs.round(3).to_string())
gs.to_csv(OUT / "gss_stages.csv", index=False)

# like-for-like parents vs non-parents, ages 25-49
a = g[g.age.between(25, 49)].copy()
a["edu"] = pd.cut(a.degree, [-1, 1, 2, 4], labels=["HS or less", "Some college / JC", "BA+"])
a["inc"] = a.groupby("year").realinc.transform(lambda s: pd.qcut(s.rank(method="first"), 3, labels=False))
a["inc"] = a.inc.map({0: "Bottom third", 1: "Middle third", 2: "Top third"})
a["decade"] = (a.year // 10 * 10).clip(1970, 2020)


def gap(d, label, extra=()):
    X = pd.get_dummies(pd.DataFrame({"ageb": (d.age // 5).astype(int).astype(str),
                                     "yr": d.year.astype(str)}), drop_first=True).astype(float)
    X.insert(0, "female", (d.sex == 2).astype(float).values)
    X.insert(0, "parent", d.parent.astype(float).values)
    X.insert(0, "const", 1.0)
    X.index = d.index
    b, se = wls(d.vh, X, d.w)
    raw_np = wmean(d.vh[~d.parent], d.w[~d.parent])[0]
    raw_p = wmean(d.vh[d.parent], d.w[d.parent])[0]
    return dict(group=label, nonparent_vh=raw_np, parent_vh=raw_p, raw_gap=raw_p - raw_np,
                adj_gap=b.parent, adj_se=se.parent, n=len(d), n_nonparent=int((~d.parent).sum()),
                share_nonparent=wmean(~d.parent, d.w)[0])


res = [gap(a, "All married, 25-49")]
for lev in ["HS or less", "Some college / JC", "BA+"]:
    res.append(gap(a[a.edu == lev], f"Degree: {lev}"))
for lev in ["Bottom third", "Middle third", "Top third"]:
    res.append(gap(a[a.inc == lev].dropna(subset=["inc"]), f"Income: {lev}"))
for s, lab in [(1, "Men"), (2, "Women")]:
    d = a[a.sex == s]
    r = gap(d, lab)
    res.append(r)
for dec in sorted(a.decade.unique()):
    res.append(gap(a[a.decade == dec], f"Decade: {dec}s"))
gap_df = pd.DataFrame(res)
say(gap_df.round(3).to_string())
gap_df.to_csv(OUT / "gss_gap_by_ses.csv", index=False)

# kids at home vs not, among parents & non-parents 25-49 (stage effect)
b2 = a.copy()
for lab, m in [("Kids <18 at home", b2.kids_home & b2.parent), ("Parent, none at home", b2.parent & ~b2.kids_home),
               ("No kids", ~b2.parent)]:
    say(f"GSS 25-49 {lab}: vh={wmean(b2.vh[m], b2.w[m])[0]:.3f} n={m.sum()}")

# ---------------------------------------------------------------- NSFH
nc = ["MARCOHAB", "E701", "E715", "E716", "E718", "AWEIGHT", "EDUCAT", "ICTOT2", "IPOVLINE", "K1", "K3", "K4",
      "AYOC", "RELKID", "CURMARCO", "CMINT", "M492A", "M492B", "M484", "M2BP01", "M2DP01", "M204", "M202",
      "M95", "M113", "E704", "E705", "E706A", "E706B", "E706D", "E706G", "E707C", "E703A", "E708", "M170"]
n = pd.read_stata(NSFH, columns=nc, convert_categoricals=False)
n = n[(n.MARCOHAB == 1) & n.E715.isin([1, 2])].copy()
n["w"] = n.AWEIGHT
n["trouble"] = (n.E715 == 1).astype(float)
n["age"] = n.M2BP01
n["kids_home"] = (n.K1 == 1) | (n.K3 == 1) | (n.K4 == 1)
n["parent"] = (n.M204.between(1, 20)) | (n.M202.between(1, 20)) | n.kids_home
n.loc[n.M204 == 99, "parent"] = np.nan
say(f"\nNSFH married, spouse present, answered E715: n={len(n):,}")
say(f"NSFH troubled last yr (weighted): {wmean(n.trouble, n.w)[0]:.3f}")
hv = n[n.E701.between(1, 7)]
say(f"NSFH E701 =7 very happy: {wmean(hv.E701 == 7, hv.w)[0]:.3f}; <=4 (mid or unhappy): {wmean(hv.E701 <= 4, hv.w)[0]:.3f}")
tn = n[n.E716.isin([0, 1, 2])]
say(f"NSFH trouble now (E716 any): {wmean(tn.E716 > 0, tn.w)[0]:.3f}")

n["stage"] = np.select(
    [(n.parent == False) & (n.age < 45), n.kids_home, (n.parent == True) & ~n.kids_home,
     (n.parent == False) & (n.age >= 45)],
    ["No kids, under 45", "Kids under 18 at home", "Kids grown / out", "No kids, 45+"], "other")
rows = []
for st, d in n[n.stage != "other"].groupby("stage"):
    p, se, k = wmean(d.trouble, d.w)
    dv = d[d.E701.between(1, 7)]
    rows.append(dict(stage=st, troubled=p, se=se, very_happy=wmean(dv.E701 == 7, dv.w)[0], n=k,
                     mean_age=np.average(d.age, weights=d.w)))
ns = pd.DataFrame(rows)
say(ns.round(3).to_string())
ns.to_csv(OUT / "nsfh_stages.csv", index=False)

# ---- candidate splitters (binned)
dur = np.where(n.CURMARCO < 9000, (n.CMINT - n.CURMARCO) / 12, np.nan)
n["dur"] = dur
n["agemar"] = n.age - n.dur
pov = np.where((n.ICTOT2 < 9e7) & (n.IPOVLINE > 0), n.ICTOT2 / n.IPOVLINE, np.nan)
n["povratio"] = pov
att = n.M492A.where(n.M492A < 90)
per_yr = att * n.M492B.map({1: 365, 2: 52, 3: 12, 4: 1})
per_yr[n.M492A == 0] = 0
n["attend_yr"] = per_yr


def cut(s, bins, labels):
    return pd.cut(s, bins, labels=labels, right=False).astype(object)


def lik(v, mapping):
    return n[v].map(mapping)


B = {}  # background
B["Kids under 18 at home"] = n.kids_home.map({True: "Yes", False: "No"})
B["Number of kids at home"] = cut(n.RELKID.where(n.RELKID < 20), [0, 1, 2, 3, 99], ["0", "1", "2", "3+"])
B["Youngest child under 5"] = np.where(n.kids_home, np.where(n.AYOC < 5, "Under 5", "5-18"), "No kids home")
B["Stepchild in household"] = n.K3.map({1: "Yes", 0: "No"})
B["Ever had children"] = n.parent.map({True: "Yes", False: "No"})
B["Education"] = cut(n.EDUCAT.where(n.EDUCAT < 30), [0, 12, 13, 16, 99],
                     ["No HS diploma", "HS", "Some college", "BA+"])
B["Couple income / poverty line"] = cut(n.povratio, [0, 2, 4, 6, 1e9], ["<2x", "2-4x", "4-6x", "6x+"])
B["Respondent age"] = cut(n.age, [18, 30, 40, 50, 65, 120], ["<30", "30s", "40s", "50-64", "65+"])
B["Years married"] = cut(n.dur, [0, 3, 10, 20, 35, 99], ["<3", "3-9", "10-19", "20-34", "35+"])
B["Age at this marriage"] = cut(n.agemar, [0, 20, 23, 27, 99], ["Under 20", "20-22", "23-26", "27+"])
B["Married before"] = n.M95.map(lambda x: "Yes" if 2 <= x <= 9 else ("No" if x == 1 else np.nan))
B["Lived together before marrying"] = n.M113.map({1: "Yes", 2: "No"})
B["Religious attendance"] = cut(n.attend_yr, [0, 1, 12, 45, 1e9], ["Never", "<monthly", "monthly-ish", "weekly+"])
B["Race"] = n.M484.map({1: "Black", 2: "White", 3: "Hispanic"})
B["Respondent sex"] = n.M2DP01.map({1: "Husband", 2: "Wife"})
sp_ed = n.M170.where(n.M170 <= 20)
ed_yrs = n.EDUCAT.where(n.EDUCAT <= 20)
B["Education gap with spouse"] = cut((ed_yrs - sp_ed).abs(), [0, 1, 3, 99], ["Same", "1-2 yrs", "3+ yrs"])

I = {}  # inside the marriage
I["Time alone together"] = n.E704.map({1: "Never/monthly", 2: "Never/monthly", 3: "2-3x/month",
                                      4: "Weekly", 5: "2-3x/week", 6: "Almost daily"})
I["Sex in past month"] = cut(n.E705.where(n.E705 < 90), [0, 1, 4, 9, 99], ["None", "1-3", "4-8", "9+"])
dis = {1: "Never", 2: "Monthly or less", 3: "Several/month", 4: "Weekly+", 5: "Weekly+", 6: "Weekly+"}
I["Disagree about money"] = n.E706B.map(dis)
I["Disagree about sex"] = n.E706D.map(dis)
I["Disagree about chores"] = n.E706A.map(dis)
I["Disagree about the children"] = n.E706G.map(dis)
I["Argue heatedly / shout"] = n.E707C.map({1: "Never", 2: "Seldom", 3: "Sometimes", 4: "Often/always", 5: "Often/always"})
I["Chores fair?"] = n.E703A.map({1: "Very unfair to me", 2: "Somewhat unfair to me", 3: "Fair",
                                 4: "Unfair to spouse", 5: "Unfair to spouse"})
I["Physical fight past year"] = n.E708.map({1: "Yes", 2: "No"})

rows = []
for fam, D in [("background", B), ("inside", I)]:
    for name, s in D.items():
        s = pd.Series(s, index=n.index)
        tab = []
        for lev, d in n.groupby(s):
            if len(d) < 100:
                continue
            p, se, k = wmean(d.trouble, d.w)
            tab.append((lev, p, se, k))
        if len(tab) < 2:
            continue
        hi = max(tab, key=lambda t: t[1]); lo = min(tab, key=lambda t: t[1])
        for lev, p, se, k in tab:
            rows.append(dict(family=fam, variable=name, level=lev, troubled=p, se=se, n=k,
                             spread=hi[1] - lo[1], hi_level=hi[0], lo_level=lo[0]))
sp = pd.DataFrame(rows)

# age- and sex-adjusted rate per level: weighted LPM with level dummies + 5-yr age bands + wife,
# then average predictions over the whole sample with every row set to that level.
ageb = pd.get_dummies((n.age.clip(18, 79) // 5).astype(int).astype(str), prefix="a", drop_first=True).astype(float)
adj = {}
for fam, D in [("background", B), ("inside", I)]:
    for name, s in D.items():
        if name in ("Respondent age",):
            continue
        s = pd.Series(s, index=n.index)
        keep_lv = sp.loc[sp.variable == name, "level"].unique()
        ok_ = s.isin(keep_lv)
        L = pd.get_dummies(s[ok_].astype(str), prefix="L").astype(float)
        parts = [L, ageb[ok_]]
        if name != "Respondent sex":  # sex is the variable itself; a sex control would be collinear
            parts.append((n.M2DP01[ok_] == 2).astype(float).rename("wife"))
        X = pd.concat(parts, axis=1)
        b, _ = wls(n.trouble[ok_], X, n.w[ok_])
        ctrl = X[[c for c in X.columns if not c.startswith("L_")]]
        base = np.average(ctrl.to_numpy() @ b[ctrl.columns].to_numpy(), weights=n.w[ok_])
        for lv in keep_lv:
            adj[(name, lv)] = base + b[f"L_{lv}"]
sp["troubled_age_adj"] = [adj.get((v, l), np.nan) for v, l in zip(sp.variable, sp.level)]
spread_adj = sp.groupby("variable").troubled_age_adj.agg(lambda x: x.max() - x.min())
sp["spread_age_adj"] = sp.variable.map(spread_adj)
sp.to_csv(OUT / "nsfh_splitters.csv", index=False)
say("\nAge/sex-adjusted spreads (pp):")
for v, s in spread_adj.sort_values(ascending=False).items():
    t = sp[sp.variable == v].sort_values("troubled_age_adj")
    say(f"  {v}: {100*s:.1f}  [{t.level.iloc[0]} {100*t.troubled_age_adj.iloc[0]:.0f}% -> "
        f"{t.level.iloc[-1]} {100*t.troubled_age_adj.iloc[-1]:.0f}%]")
rank = sp.drop_duplicates("variable").sort_values(["family", "spread"], ascending=[True, False])
say("\nNSFH splitters ranked by spread in troubled share (pp):")
for _, r in rank.iterrows():
    lo = sp[(sp.variable == r.variable) & (sp.level == r.lo_level)].iloc[0]
    hi = sp[(sp.variable == r.variable) & (sp.level == r.hi_level)].iloc[0]
    say(f"  [{r.family}] {r.variable}: {100*r.spread:.1f}pp  low={r.lo_level} {100*lo.troubled:.0f}%  "
        f"high={r.hi_level} {100*hi.troubled:.0f}%")

# ---- tree on background
from sklearn.tree import DecisionTreeClassifier, export_text
Xb = pd.DataFrame({
    "kids_home": n.kids_home.astype(float), "n_kids_home": n.RELKID.where(n.RELKID < 20),
    "youngest_under5": (n.kids_home & (n.AYOC < 5)).astype(float), "stepkid": (n.K3 == 1).astype(float),
    "educ_grade": ed_yrs, "pov_ratio": n.povratio.clip(upper=15), "age": n.age, "years_married": n.dur,
    "age_at_marriage": n.agemar, "married_before": (n.M95.between(2, 9)).astype(float),
    "cohab_first": (n.M113 == 1).astype(float), "attend_per_yr": n.attend_yr.clip(upper=104),
    "black": (n.M484 == 1).astype(float), "wife": (n.M2DP01 == 2).astype(float)})
ok = Xb.notna().all(1)
tree = DecisionTreeClassifier(max_depth=3, min_samples_leaf=200, random_state=0)
tree.fit(Xb[ok], n.trouble[ok], sample_weight=n.w[ok])
txt = export_text(tree, feature_names=list(Xb.columns), show_weights=False, decimals=1)
imp = pd.Series(tree.feature_importances_, Xb.columns).sort_values(ascending=False)
(OUT / "nsfh_tree.txt").write_text(txt + "\nImportances:\n" + imp.round(3).to_string())
say(f"\nTree (n={ok.sum()}):\n" + txt)
say(imp.round(3).head(8).to_string())

# kids gap within SES in NSFH (age 25-49), adjusted like GSS
m = n[n.age.between(25, 49) & n.parent.notna()].copy()
m["edu"] = B["Education"].reindex(m.index)
m["incg"] = B["Couple income / poverty line"].reindex(m.index)
say("\nNSFH 25-49: troubled share, non-parents vs kids at home, by SES")
for col in ["edu", "incg"]:
    for lev, d in m.groupby(col):
        np_ = d[d.parent == False]; kh = d[d.kids_home]
        if len(np_) < 30:
            say(f"  {col}={lev}: too few non-parents ({len(np_)})"); continue
        say(f"  {col}={lev}: no kids {100*wmean(np_.trouble, np_.w)[0]:.0f}% (n={len(np_)}) | "
            f"kids home {100*wmean(kh.trouble, kh.w)[0]:.0f}% (n={len(kh)})")

(OUT / "summary.txt").write_text("\n".join(log))
```

### `marriage_kids_charts.py`

```python
"""Charts: are marriages with or without kids happier, and what splits troubled marriages from the rest.

Method
------
Numbers come from marriage_kids_data.py (run it first); see its docstring for the full method. In short:

Chart 1 (kids_marriage_happiness), General Social Survey 1973-2024, currently married respondents,
HAPMAR "very happy" vs "pretty happy" / "not too happy", weighted by WTSSPS (WTSSALL where missing).
  A: share "very happy" by life stage: no kids and under 45; any household member under 18
     ("kids at home"); has had kids but none under 18 at home; no kids and 45+.
  B: like-for-like gap, ages 25-49: parents (CHILDS > 0) minus non-parents, from a weighted linear
     probability model with 5-year age bands, survey-year dummies and sex, run within each group.
     Whiskers are 95% intervals from HC1 robust standard errors. Education from DEGREE; income terciles
     of REALINC within each survey year.

Chart 2 (troubled_marriage_splitters), National Survey of Families and Households wave 1 (1987-88),
married respondents living with their spouse, weighted by AWEIGHT. Outcome: "During the past year, have
you ever thought your marriage was in trouble?" (20% yes). For each variable, the dots are the lowest-
and highest-trouble bins (bins under 100 respondents dropped), adjusted for 5-year age band and sex by
a weighted linear probability model, averaged over the whole sample. Red rows describe life inside the
marriage (conflict, time together, sex, fairness); gray rows describe who the couple is.

Writes ~/Desktop/Recent Projects/Substack Notes/kids_marriage_happiness_wm.png and
troubled_marriage_splitters_wm.png, unwatermarked originals under Unwatermarked graphs/.

Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/marriage_kids_charts.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
pb.apply()


def head(fig, title, sub, y=0.95):
    fig.text(0.04, y, title, fontsize=17, fontweight=700, color=pb.INK)
    fig.text(0.04, y - 0.045, sub, fontsize=11, color=pb.INK2, va="top", linespacing=1.4)


def save(fig, stem):
    out = NOTES / "Unwatermarked graphs" / f"{stem}.png"
    wm = NOTES / f"{stem}_wm.png"
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print("wrote", wm)


# ---------------------------------------------------------------- Chart 1
st = pd.read_csv(HERE / "gss_stages.csv").set_index("stage")
gap = pd.read_csv(HERE / "gss_gap_by_ses.csv").set_index("group")
ORDER = ["No kids, under 45", "Kids under 18 at home", "Kids grown / out", "No kids, 45+"]
LBL = ["No kids,\nunder 45", "Kids under 18\nat home", "Kids grown\nor moved out", "No kids,\n45 and over"]

fig, axs = plt.subplots(1, 2, figsize=(14, 6.6), gridspec_kw=dict(width_ratios=[4.3, 5], wspace=0.42))
fig.subplots_adjust(left=0.05, right=0.97, top=0.76, bottom=0.2)
head(fig, "Marriages are least happy while the kids are at home, at every income and education level",
     "General Social Survey 1973–2024, currently married people: share calling their marriage “very happy”.\n"
     "B compares parents with childless people of the same age (25–49), survey year and sex.")

ax = axs[0]
x = np.arange(4)
vals = st.loc[ORDER, "very_happy"] * 100
ax.bar(x, vals, width=0.66, color=[pb.MUTE, pb.RED, pb.MUTE, pb.MUTE])
for i, s in enumerate(ORDER):
    ax.text(i, vals.iloc[i] + 1.2, f"{vals.iloc[i]:.0f}%", ha="center", fontsize=12, fontweight=700, color=pb.INK)
    ax.text(i, -3.5, f"n={int(st.loc[s, 'n']):,}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
ax.set_xticks(x, LBL, fontsize=10)
ax.tick_params(axis="x", pad=22)
ax.set_ylim(0, 85)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_title("A  “Very happy” marriage, by life stage", loc="left", fontsize=12.5, fontweight=700, pad=12)

ax = axs[1]
rows = [("All married, 25–49", "All married, 25-49"), ("Men", "Men"), ("Women", "Women"),
        ("HS or less", "Degree: HS or less"), ("Some college", "Degree: Some college / JC"),
        ("BA or more", "Degree: BA+"), ("Bottom income third", "Income: Bottom third"),
        ("Middle income third", "Income: Middle third"), ("Top income third", "Income: Top third")]
ypos = np.array([0, 1.4, 2.4, 3.8, 4.8, 5.8, 7.2, 8.2, 9.2])
for yv, (lab, key) in zip(ypos, rows):
    r = gap.loc[key]
    m, lo, hi = r.adj_gap * 100, (r.adj_gap - 1.96 * r.adj_se) * 100, (r.adj_gap + 1.96 * r.adj_se) * 100
    c = pb.RED if key.startswith("All") else pb.NAVY
    ax.plot([lo, hi], [yv, yv], color=c, lw=2, alpha=0.45, solid_capstyle="round")
    ax.plot(m, yv, "o", color=c, ms=9)
    ax.text(2.6, yv, f"{m:+.0f} pts".replace("-", "−"), va="center", fontsize=10.5,
            fontweight=700, color=pb.INK)
ax.axvline(0, color=pb.INK2, lw=1)
ax.set_yticks(ypos, [r[0] for r in rows], fontsize=10.5)
ax.invert_yaxis()
ax.set_xlim(-21, 8)
ax.xaxis.set_major_formatter(lambda v, _: (f"{v:+.0f}".replace("-", "−")) if v else "0")
ax.grid(axis="y", visible=False)
ax.grid(axis="x", visible=True)
ax.set_xlabel("Parents minus non-parents, percentage points “very happy” (95% interval)", fontsize=10)
ax.set_title("B  Parenthood gap, same age, year and sex", loc="left", fontsize=12.5, fontweight=700, pad=12)

fig.text(0.04, 0.035, "Kids at home = anyone under 18 in the household. Weighted (WTSSPS/WTSSALL). Cross-sectional: "
         "people in unhappy marriages divorce, so older and longer\nmarriages are pre-filtered toward happy ones. "
         "The gap shrank to −2 pts (±7) in 2021–24 samples. Source: GSS cumulative file 1972–2024 (NORC).",
         fontsize=8.5, color=pb.MUTED, linespacing=1.4)
save(fig, "kids_marriage_happiness")

# ---------------------------------------------------------------- Chart 2
sp = pd.read_csv(HERE / "nsfh_splitters.csv", keep_default_na=False, na_values=[""])
SHOW = {  # variable -> display name
    "Argue heatedly / shout": "Argue heatedly or shout",
    "Physical fight past year": "Physical fight in past year",
    "Disagree about money": "Disagree about money",
    "Disagree about chores": "Disagree about chores",
    "Time alone together": "Time alone together",
    "Chores fair?": "Chores split fairly?",
    "Sex in past month": "Sex in past month",
    "Years married": "Years married",
    "Lived together before marrying": "Lived together before marrying",
    "Religious attendance": "Religious attendance",
    "Married before": "Married before",
    "Kids under 18 at home": "Kids under 18 at home",
    "Stepchild in household": "Stepchild in the home",
    "Education": "Education",
    "Couple income / poverty line": "Couple income",
}
LEV = {"Never/monthly": "monthly or less", "Almost daily": "almost daily", "Often/always": "often", "Never": "never",
       "Weekly+": "weekly+", "Very unfair to me": "very unfair to me", "Fair": "fair", "None": "none", "9+": "9+ times",
       "35+": "35+", "3-9": "3–9", "weekly+": "weekly+", "No HS diploma": "no HS diploma", "BA+": "BA+",
       "2-4x": "2–4× poverty", "4-6x": "4–6× poverty", "Yes": "yes", "No": "no"}
rows = []
for v, name in SHOW.items():
    t = sp[sp.variable == v].sort_values("troubled_age_adj")
    lo, hi = t.iloc[0], t.iloc[-1]
    rows.append(dict(name=name, fam=lo.family, lo=lo.troubled_age_adj * 100, hi=hi.troubled_age_adj * 100,
                     lo_l=LEV.get(lo.level, lo.level), hi_l=LEV.get(hi.level, hi.level)))
d = pd.DataFrame(rows).assign(spread=lambda z: z.hi - z.lo).sort_values("spread", ascending=False).reset_index(drop=True)

fig, ax = plt.subplots(figsize=(12.5, 8.6))
fig.subplots_adjust(left=0.27, right=0.96, top=0.79, bottom=0.1)
head(fig, "How a couple fights splits troubled marriages; kids and income barely do",
     "Married Americans, 1987–88: share who thought their marriage was in trouble in the past year (20% overall),\n"
     "in the lowest- and highest-trouble group of each trait, adjusted for age and sex.", y=0.95)
for i, r in d.iterrows():
    c = pb.RED if r.fam == "inside" else pb.GRAYS[0]
    ax.plot([r.lo, r.hi], [i, i], color=c, lw=3, alpha=0.35, solid_capstyle="round")
    ax.plot(r.lo, i, "o", color=c, ms=8, mfc=pb.SURFACE, mew=2)
    ax.plot(r.hi, i, "o", color=c, ms=8)
    ax.text(r.lo - 1.2, i, r.lo_l, ha="right", va="center", fontsize=9, color=pb.INK2)
    ax.text(r.hi + 1.2, i, f"{r.hi_l}  {r.hi:.0f}%", ha="left", va="center", fontsize=9, color=pb.INK2)
ax.set_yticks(range(len(d)), d.name, fontsize=10.5)
ax.invert_yaxis()
ax.axvline(20.4, color=pb.INK2, lw=1, ls=(0, (3, 3)))
ax.text(20.4, -1.05, "all married: 20%", ha="center", fontsize=9, color=pb.INK2)
ax.set_xlim(-6, 75)
ax.set_ylim(len(d) - 0.4, -1.5)
ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%" if v >= 0 else "")
ax.grid(axis="y", visible=False)
ax.grid(axis="x", visible=True)
fig.text(0.27, 0.825, "●", color=pb.RED, fontsize=11)
fig.text(0.285, 0.826, "Life inside the marriage", fontsize=10, color=pb.INK2)
fig.text(0.47, 0.825, "●", color=pb.GRAYS[0], fontsize=11)
fig.text(0.485, 0.826, "Who the couple is", fontsize=10, color=pb.INK2)
fig.text(0.04, 0.03, "Open dot = lowest-trouble group, filled = highest. Red rows describe a troubled marriage as much "
         "as they predict one (cause and symptom are tangled).\nSource: National Survey of Families and Households, "
         "wave 1 (ICPSR 6041), n = 6,085 married respondents living with their spouse, weighted.",
         fontsize=8.5, color=pb.MUTED, linespacing=1.4)
save(fig, "troubled_marriage_splitters")
```
