# Marriages in serious trouble: how common, how much they raise the odds of a split, and how people feel after leaving (NSFH 1987–2003)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-29.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/marriage-trouble/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nsfh_trouble_split_or.py`

```text
Adjusted odds of a split for married people reporting each marriage problem vs those not reporting it. NSFH, two
windows. Feeds panel B of nsfh_marriage_ledger_chart.py.

Data: notebooks/us_public_data/nsfh/wave1/ICPSR_06041 (Wave 1, 1987-88, weight AWEIGHT), nsfh/wave2/ICPSR_06906
(Wave 2, 1992-94: self-enumerated questionnaire DS0004, weight MUFINW93 and NSFH1 union status MUT1UTRA from DS0007)
and nsfh/wave3 (2001-03 marriage history marhist111605.sav and status file statusfile_010307.sav). Waves link on
MCASEID (= Wave 3 case id).

Samples (currently married main respondents who rated the marriage 1-7; widowhood dropped):
  Window 1  the Wave 1 marriage followed to Wave 2, about 5 years. Split = MUT1UTRA separated or divorced (3, 4);
            intact = still married or reunited (7, 8).
  Window 2  the Wave 2 marriage followed to Wave 3, about 9 years, from the Wave 3 marriage history: the union that was
            a marriage at the Wave 2 interview month, split if it ended in separation or divorce before the Wave 3
            interview. Only about half of Wave 2 was re-interviewed and dropouts skew unstable, so this window's split
            rates run low; odds ratios are less affected than levels, but are not immune.

Problems (same questions in both waves, Wave 1 / Wave 2 item):
  trouble   thought the marriage was in trouble in the past year (E715 / MT624 = yes)
  nosex     no sex in the past month (E705 / MT608 = 0)
  low       rates the marriage 4 or lower of 7 (E701 / MT601)
  chance    chance of separating even or higher (E718 / MT627 >= 3 of 5)
  apart     expects overall happiness to be better or much better if separated (E713D / MT620G >= 4 of 5)
  heated    argues heatedly often or always (E707C / MT614C >= 4 of 5)
  physical  arguments became physical in the past year (E708 / MT615 = yes)
  any       any of the seven (only people who answered all seven)
  serious   low, chance or apart ("serious trouble")

Model: for each window and problem, a weighted logistic regression of split on the problem flag plus baseline
covariates; the reported number is exp(coefficient on the flag), the odds of splitting for people reporting the problem
relative to otherwise similar people not reporting it, with a 95% interval from HC1 (sandwich) standard errors. Weights
are normalized to mean 1 within each sample (GLM freq_weights). Covariates, measured at the start of the window:
  age and age squared       Wave 1 roster age (M2BP01); Window 2 adds the months elapsed to the Wave 2 interview
  female                    M2DP01 = 2
  race/ethnicity            M484: Black (1), Hispanic (3-7), other non-white (8+); white non-Hispanic the reference
  education                 less than high school (M508 0-11), bachelor's or more (M520B = 1); high school the reference
  years married, log        Window 1: current marriage date (M96M if first marriage, else M103T0kM for marriage k)
                            Window 2: marriage date of that union in the Wave 3 history
  remarriage                Window 1: M95 >= 2; Window 2: an earlier union in the history was also a marriage
  child under 18 at home    Window 1: own or adopted child (M2EP 3 or 5) aged <= 18 on the Wave 1 roster. Window 2
                            uses the Wave 1 roster (a child aged <= 12 then is still under 18 at Wave 2), so children
                            born between the waves are missed.
Covariate missing (refused, unknown date) drops the person from that model. Problems are tested one at a time, each
with the covariates, not against each other. These are associations: people who report problems differ in ways the
covariates do not capture, and some of the "effect" is the problem itself being an early stage of the split.

Output: nsfh_trouble_split_or.csv (window, problem, odds ratio, 95% interval, raw odds ratio, n, n reporting the
problem, weighted split rate with and without the problem).
Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/marital_happiness/nsfh_trouble_split_or.py
```

### `nsfh_marriage_trouble_chart.py`

```text
Marriage trouble in the NSFH: how common each problem is, how much it raises the odds of a split, and how people who
split feel afterwards. A three-panel remake of nsfh_marriage_ledger_chart.py.

Data: notebooks/us_public_data/nsfh/wave2/ICPSR_06906 (NSFH Wave 2, 1992-94; self-enumerated questionnaire of the main
respondent DS0004; weight MUFINW93 from DS0007), plus nsfh_trouble_split_or.csv from nsfh_trouble_split_or.py (Waves
1-3; run it first). All shares are weighted.

A  Currently married Wave 2 main respondents (answered the marriage rating MT601, n about 5,300), all ages and
   durations. Each bar is the weighted share reporting the problem among those who answered that question:
     thought the marriage was in trouble in the past year (MT624 = yes); no sex in the past month (MT608 = 0); rates
     the marriage 4 or lower of 7 (MT601); chance of separating even or higher (MT627 >= 3 of 5); expects overall
     happiness to be better or much better if separated (MT620G >= 4); heated arguments often or always (MT614C >= 4);
     arguments became physical in the past year (MT615 = yes).
   "Any of the above" and "serious" count only people who answered all seven. Serious trouble = rates the marriage 4 or
   lower, puts the chance of separating at even or higher, or expects to be happier apart.
B  Adjusted odds ratios from nsfh_trouble_split_or.py: weighted logistic regressions of splitting (separation or
   divorce; widowhood dropped) by the next interview on each problem, one problem at a time, adjusting for age, age
   squared, sex, race/ethnicity, education, years married (log), remarriage and a child under 18 at home. Two windows:
   the Wave 1 (1987-88) marriage followed about 5 years to Wave 2, and the Wave 2 marriage followed about 9 years to
   Wave 3 (2001-03). Lines are 95% intervals (HC1). Log scale. Only about half of Wave 2 was re-interviewed in 2001-03
   and dropouts skew unstable.
C  Wave 2 respondents who had separated from their Wave 1 spouse or partner since 1987-88, asked how their overall
   happiness compares with before the separation (MT313F, 1 much worse - 5 much better). Top bar: all of them. The two
   bars below split those who were married at Wave 1 and answered all three serious-trouble questions then (Wave 1
   E701, E718, E713D) by whether their marriage was in serious trouble in 1987-88; people cohabiting at Wave 1 or with
   a missing answer appear only in the top bar.
Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/marital_happiness/nsfh_trouble_split_or.py
      uv run --with pandas,matplotlib,pillow,fonttools python notebooks/marital_happiness/nsfh_marriage_trouble_chart.py
```

## Results

### `nsfh_trouble_split_or.csv`

| window | problem | odds_ratio | lo | hi | raw_or | n | n_problem | split_with | split_without |
|---|---|---|---|---|---|---|---|---|---|
| 1987–88 → 1992–94 | trouble | 2.559 | 2.076 | 3.155 | 3.381 | 4551 | 1079 | 21.643 | 7.552 |
| 1987–88 → 1992–94 | nosex | 2.582 | 1.837 | 3.630 | 1.067 | 4000 | 432 | 11.504 | 10.862 |
| 1987–88 → 1992–94 | low | 2.842 | 2.233 | 3.618 | 2.797 | 4908 | 627 | 21.564 | 8.950 |
| 1987–88 → 1992–94 | chance | 4.621 | 3.545 | 6.022 | 5.807 | 4562 | 415 | 34.866 | 8.440 |
| 1987–88 → 1992–94 | apart | 3.159 | 2.353 | 4.240 | 3.513 | 4581 | 345 | 26.776 | 9.427 |
| 1987–88 → 1992–94 | heated | 1.896 | 1.359 | 2.644 | 2.575 | 4616 | 266 | 22.319 | 10.038 |
| 1987–88 → 1992–94 | physical | 1.969 | 1.439 | 2.694 | 2.760 | 4484 | 331 | 23.003 | 9.766 |
| 1987–88 → 1992–94 | any | 2.657 | 2.126 | 3.322 | 2.667 | 3661 | 1551 | 16.899 | 7.085 |
| 1987–88 → 1992–94 | serious | 3.209 | 2.578 | 3.994 | 3.522 | 4494 | 862 | 23.192 | 7.896 |
| 1992–94 → 2001–03 | trouble | 3.462 | 2.442 | 4.907 | 4.785 | 2280 | 552 | 17.592 | 4.271 |
| 1992–94 → 2001–03 | nosex | 3.757 | 2.372 | 5.950 | 1.286 | 2170 | 307 | 8.941 | 7.096 |
| 1992–94 → 2001–03 | low | 4.310 | 2.931 | 6.338 | 3.887 | 2326 | 310 | 18.229 | 5.424 |
| 1992–94 → 2001–03 | chance | 5.711 | 3.722 | 8.763 | 7.667 | 2263 | 221 | 28.990 | 5.055 |
| 1992–94 → 2001–03 | apart | 7.009 | 4.444 | 11.055 | 6.718 | 2277 | 177 | 28.255 | 5.537 |
| 1992–94 → 2001–03 | heated | 2.651 | 1.602 | 4.388 | 3.143 | 2291 | 145 | 17.549 | 6.342 |
| 1992–94 → 2001–03 | physical | 2.495 | 1.220 | 5.104 | 4.455 | 2281 | 78 | 23.973 | 6.611 |
| 1992–94 → 2001–03 | any | 2.914 | 2.029 | 4.184 | 2.743 | 2055 | 855 | 11.609 | 4.570 |
| 1992–94 → 2001–03 | serious | 3.780 | 2.602 | 5.493 | 3.799 | 2233 | 427 | 16.515 | 4.950 |

## Notes and caveats

# Caveats: marriage trouble and splits

- **Associations, not causes.** The odds ratios compare people reporting a problem with otherwise similar people (age,
  sex, race, education, years married, remarriage, children) who did not report it. People with problems differ in
  ways those covariates do not capture, and a problem such as "chance of separating" is partly the split already
  under way, not something that causes it.
- **Odds, not risk.** "3×" is an odds ratio. Because splits are fairly rare (about 8% of untroubled marriages split
  within five years), odds ratios and risk ratios are close here, but the odds ratio runs a bit higher: serious-trouble
  marriages split at 23% vs 8% over 1987–92 (risk ratio about 2.9) and 17% vs 5% over 1992–2003 (about 3.3).
- **One problem at a time.** Each problem is its own model. The problems overlap heavily (someone rating the marriage
  ≤4 usually also thought it was in trouble), so the odds ratios cannot be added together or compared as independent
  effects.
- **"No sex in the past month" is confounded by age.** Its raw odds ratio is about 1 because sexless marriages are
  mostly older ones, which rarely divorce; the adjusted figure (about 2.6–3.8×) compares people of the same age and
  marriage length.
- **Second window under-counts.** Only about half of Wave 2 respondents were re-interviewed in 2001–03, and unstable
  couples dropped out more. The second window's split rates run low; its odds ratios are less affected, but not immune.
- **Children in the second window.** The child-at-home control for 1992–2003 uses the 1987–88 household roster, so it
  misses children born between the waves.
- **Panel C is self-reported and one-sided.** It asks people who had separated how happy they are now compared with
  before, a retrospective judgement, and only of the respondent, not the former spouse. The serious-trouble split uses
  the 1987–88 answers, so it covers only people who were married (not cohabiting) then and answered all three
  questions (545 of 812).
- **Older data.** NSFH covers US marriages in 1987–2003. Divorce rates have fallen since, mostly among the
  college-educated; the shares and odds ratios may differ today.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nsfh_trouble_split_or.py`

```python
"""Adjusted odds of a split for married people reporting each marriage problem vs those not reporting it. NSFH, two
windows. Feeds panel B of nsfh_marriage_ledger_chart.py.

Data: notebooks/us_public_data/nsfh/wave1/ICPSR_06041 (Wave 1, 1987-88, weight AWEIGHT), nsfh/wave2/ICPSR_06906
(Wave 2, 1992-94: self-enumerated questionnaire DS0004, weight MUFINW93 and NSFH1 union status MUT1UTRA from DS0007)
and nsfh/wave3 (2001-03 marriage history marhist111605.sav and status file statusfile_010307.sav). Waves link on
MCASEID (= Wave 3 case id).

Samples (currently married main respondents who rated the marriage 1-7; widowhood dropped):
  Window 1  the Wave 1 marriage followed to Wave 2, about 5 years. Split = MUT1UTRA separated or divorced (3, 4);
            intact = still married or reunited (7, 8).
  Window 2  the Wave 2 marriage followed to Wave 3, about 9 years, from the Wave 3 marriage history: the union that was
            a marriage at the Wave 2 interview month, split if it ended in separation or divorce before the Wave 3
            interview. Only about half of Wave 2 was re-interviewed and dropouts skew unstable, so this window's split
            rates run low; odds ratios are less affected than levels, but are not immune.

Problems (same questions in both waves, Wave 1 / Wave 2 item):
  trouble   thought the marriage was in trouble in the past year (E715 / MT624 = yes)
  nosex     no sex in the past month (E705 / MT608 = 0)
  low       rates the marriage 4 or lower of 7 (E701 / MT601)
  chance    chance of separating even or higher (E718 / MT627 >= 3 of 5)
  apart     expects overall happiness to be better or much better if separated (E713D / MT620G >= 4 of 5)
  heated    argues heatedly often or always (E707C / MT614C >= 4 of 5)
  physical  arguments became physical in the past year (E708 / MT615 = yes)
  any       any of the seven (only people who answered all seven)
  serious   low, chance or apart ("serious trouble")

Model: for each window and problem, a weighted logistic regression of split on the problem flag plus baseline
covariates; the reported number is exp(coefficient on the flag), the odds of splitting for people reporting the problem
relative to otherwise similar people not reporting it, with a 95% interval from HC1 (sandwich) standard errors. Weights
are normalized to mean 1 within each sample (GLM freq_weights). Covariates, measured at the start of the window:
  age and age squared       Wave 1 roster age (M2BP01); Window 2 adds the months elapsed to the Wave 2 interview
  female                    M2DP01 = 2
  race/ethnicity            M484: Black (1), Hispanic (3-7), other non-white (8+); white non-Hispanic the reference
  education                 less than high school (M508 0-11), bachelor's or more (M520B = 1); high school the reference
  years married, log        Window 1: current marriage date (M96M if first marriage, else M103T0kM for marriage k)
                            Window 2: marriage date of that union in the Wave 3 history
  remarriage                Window 1: M95 >= 2; Window 2: an earlier union in the history was also a marriage
  child under 18 at home    Window 1: own or adopted child (M2EP 3 or 5) aged <= 18 on the Wave 1 roster. Window 2
                            uses the Wave 1 roster (a child aged <= 12 then is still under 18 at Wave 2), so children
                            born between the waves are missed.
Covariate missing (refused, unknown date) drops the person from that model. Problems are tested one at a time, each
with the covariates, not against each other. These are associations: people who report problems differ in ways the
covariates do not capture, and some of the "effect" is the problem itself being an early stage of the split.

Output: nsfh_trouble_split_or.csv (window, problem, odds ratio, 95% interval, raw odds ratio, n, n reporting the
problem, weighted split rate with and without the problem).
Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/marital_happiness/nsfh_trouble_split_or.py
"""
import re
from pathlib import Path

import numpy as np
import pandas as pd
import pyreadstat
import statsmodels.api as sm

HERE = Path(__file__).resolve().parent
NSFH = HERE.parent / "us_public_data" / "nsfh"
W1 = NSFH / "wave1" / "ICPSR_06041"
W2 = NSFH / "wave2" / "ICPSR_06906"
W3 = NSFH / "wave3"
OUT = HERE / "nsfh_trouble_split_or.csv"
ROSTER = [f"{i:02d}" for i in range(2, 16)]
PROBLEMS = ["trouble", "nosex", "low", "chance", "apart", "heated", "physical", "any", "serious"]
COVARS = ["age", "age2", "female", "black", "hisp", "othrace", "lths", "ba", "logdur", "remar", "kid"]


def w2(ds, cols):
    return pd.read_stata(W2 / f"DS{ds}" / f"06906-{ds}-Data.dta", convert_categoricals=False, columns=cols)


def flags(d, rating, trouble, sex, chance, apart, heated, physical):
    """Problem flags; NaN where the question was not answered."""
    spec = {"trouble": (trouble, [1, 2], lambda x: x == 1), "nosex": (sex, range(0, 96), lambda x: x == 0),
            "low": (rating, range(1, 8), lambda x: x <= 4), "chance": (chance, range(1, 6), lambda x: x >= 3),
            "apart": (apart, range(1, 6), lambda x: x >= 4), "heated": (heated, range(1, 6), lambda x: x >= 4),
            "physical": (physical, [1, 2], lambda x: x == 1)}
    for name, (col, valid, test) in spec.items():
        d[name] = test(d[col]).astype(float).where(d[col].isin(valid))
    items = d[list(spec)]
    d["any"] = items.eq(1).any(axis=1).astype(float).where(items.notna().all(axis=1))
    s = d[["low", "chance", "apart"]]
    d["serious"] = s.eq(1).any(axis=1).astype(float).where(s.notna().all(axis=1))
    return d


# Wave 1 baseline: problems and demographics
W1COLS = (["MCASEID", "AWEIGHT", "MYEAR", "MMONTH", "M2BP01", "M2DP01", "M484", "M508", "M520B", "M95", "M96M",
           "E701", "E705", "E707C", "E708", "E713D", "E715", "E718"]
          + [f"M103T0{k}M" for k in range(2, 6)] + [f"M2BP{p}" for p in ROSTER] + [f"M2EP{p}" for p in ROSTER])
b = pd.read_stata(W1 / "DS0001" / "06041-0001-Data.dta", convert_categoricals=False, columns=W1COLS)
b["cm1"] = b.MYEAR * 12 + b.MMONTH
b["age1"] = b.M2BP01.where(b.M2BP01.between(15, 99))
b["female"] = (b.M2DP01 == 2).astype(float)
b["black"] = (b.M484 == 1).astype(float).where(b.M484 < 97)
b["hisp"] = b.M484.between(3, 7).astype(float).where(b.M484 < 97)
b["othrace"] = b.M484.between(8, 9).astype(float).where(b.M484 < 97)
b["lths"] = b.M508.between(0, 11).astype(float).where(b.M508 <= 96)
b["ba"] = (b.M520B == 1).astype(float).where(b.M520B.isin([1, 2, 6]))
age_r = b[[f"M2BP{p}" for p in ROSTER]].to_numpy()
rel_r = b[[f"M2EP{p}" for p in ROSTER]].to_numpy()
own = np.isin(rel_r, [3, 5])
b["kid1"] = (own & (age_r <= 18)).any(axis=1).astype(float)
b["kid2"] = (own & (age_r <= 12)).any(axis=1).astype(float)

# Window 1: Wave 1 marriage -> Wave 2
ids = w2("0004", ["CASEID", "MCASEID"]).merge(w2("0007", ["CASEID", "MUT1UTRA"]))
d1 = b[b.E701.between(1, 7)].merge(ids)
d1 = d1[d1.MUT1UTRA.isin([3, 4, 7, 8])].copy()
d1["split"] = d1.MUT1UTRA.isin([3, 4]).astype(float)
d1["w"] = d1.AWEIGHT
nmar = d1.M95.where(d1.M95.between(1, 7))
mdate = d1.M96M.where(nmar == 1)
for k in range(2, 6):
    mdate = mdate.fillna(d1[f"M103T0{k}M"].where(nmar == k))
dur = (d1.cm1 - mdate.where(mdate < 9000)) / 12
d1["logdur"] = np.log1p(dur.where(dur.between(0, 75)))
d1["remar"] = (nmar >= 2).astype(float).where(nmar.notna())
d1["age"] = d1.age1
d1["kid"] = d1.kid1
d1 = flags(d1, "E701", "E715", "E705", "E718", "E713D", "E707C", "E708")

# Window 2: Wave 2 marriage -> Wave 3
mh, _ = pyreadstat.read_sav(W3 / "marhist111605.sav")
st, _ = pyreadstat.read_sav(W3 / "statusfile_010307.sav", usecols=["caseid", "r2intyr", "r2intmo", "r3intyr_", "r3intmo_"])
st["cm2"] = st.r2intyr * 12 + st.r2intmo
st["cm3"] = (st.r3intyr_ - 1900) * 12 + st.r3intmo_
mh = mh.merge(st, left_on="case", right_on="caseid")
slots = sorted({m.group(1) for c in mh.columns if (m := re.match(r"howend(\d+)", c))})


def w3_outcome(r):
    """(outcome, marriage date, earlier marriage?) for the union that was a marriage at the Wave 2 interview."""
    earlier = False
    for k in slots:
        md, how, end = r[f"mardat{k}"], r[f"howend{k}"], r[f"enddat{k}"]
        if pd.isna(md) or md >= 9999 or pd.isna(how) or md > r.cm2:
            continue
        if how == 8 or (0 < end < 9999 and end > r.cm2):
            if how == 8 or end > r.cm3:
                return "intact", md, earlier
            return {2: "split", 3: "split", 4: "widowed"}.get(how), md, earlier
        earlier = True
    return None, np.nan, np.nan


mh[["w3", "mdate", "earlier"]] = mh.apply(w3_outcome, axis=1, result_type="expand")
d2 = w2("0004", ["CASEID", "MCASEID", "MT601", "MT608", "MT614C", "MT615", "MT620G", "MT624", "MT627"])
d2 = d2[d2.MT601.between(1, 7)].merge(w2("0007", ["CASEID", "MUFINW93"]))
d2 = d2.merge(mh[["case", "w3", "mdate", "earlier", "cm2"]].rename(columns={"case": "MCASEID"}))
d2 = d2[d2.w3.isin(["intact", "split"])].merge(b, on="MCASEID", suffixes=("", "_w1"))
d2["split"] = (d2.w3 == "split").astype(float)
d2["w"] = d2.MUFINW93
dur2 = (d2.cm2 - d2.mdate) / 12
d2["logdur"] = np.log1p(dur2.where(dur2.between(0, 80)))
d2["remar"] = d2.earlier.astype(float)
d2["age"] = d2.age1 + (d2.cm2 - d2.cm1) / 12
d2["kid"] = d2.kid2
d2 = flags(d2, "MT601", "MT624", "MT608", "MT627", "MT620G", "MT614C", "MT615")

WINDOWS = [("1987–88 → 1992–94", d1), ("1992–94 → 2001–03", d2)]
rows = []
for name, d in WINDOWS:
    d["age2"] = (d.age - 45) ** 2 / 100
    for p in PROBLEMS:
        m = d.dropna(subset=["split", "w", p] + COVARS)
        X = sm.add_constant(m[[p] + COVARS])
        fw = m.w / m.w.mean()
        fit = sm.GLM(m.split, X, family=sm.families.Binomial(), freq_weights=fw).fit(cov_type="HC1")
        lo, hi = np.exp(fit.conf_int().loc[p])
        r1 = np.average(m.split[m[p] == 1], weights=m.w[m[p] == 1])
        r0 = np.average(m.split[m[p] == 0], weights=m.w[m[p] == 0])
        rows.append(dict(window=name, problem=p, odds_ratio=np.exp(fit.params[p]), lo=lo, hi=hi,
                         raw_or=(r1 / (1 - r1)) / (r0 / (1 - r0)), n=len(m), n_problem=int((m[p] == 1).sum()),
                         split_with=r1 * 100, split_without=r0 * 100))
res = pd.DataFrame(rows)
res.to_csv(OUT, index=False, float_format="%.4f")
print(res.round(2).to_string())
for name, d in WINDOWS:
    print(name, "n =", len(d), "covariate-complete:", len(d.dropna(subset=COVARS)),
          "mean age", round(np.average(d.age.dropna(), weights=d.w[d.age.notna()]), 1))
```

### `nsfh_marriage_trouble_chart.py`

```python
"""Marriage trouble in the NSFH: how common each problem is, how much it raises the odds of a split, and how people who
split feel afterwards. A three-panel remake of nsfh_marriage_ledger_chart.py.

Data: notebooks/us_public_data/nsfh/wave2/ICPSR_06906 (NSFH Wave 2, 1992-94; self-enumerated questionnaire of the main
respondent DS0004; weight MUFINW93 from DS0007), plus nsfh_trouble_split_or.csv from nsfh_trouble_split_or.py (Waves
1-3; run it first). All shares are weighted.

A  Currently married Wave 2 main respondents (answered the marriage rating MT601, n about 5,300), all ages and
   durations. Each bar is the weighted share reporting the problem among those who answered that question:
     thought the marriage was in trouble in the past year (MT624 = yes); no sex in the past month (MT608 = 0); rates
     the marriage 4 or lower of 7 (MT601); chance of separating even or higher (MT627 >= 3 of 5); expects overall
     happiness to be better or much better if separated (MT620G >= 4); heated arguments often or always (MT614C >= 4);
     arguments became physical in the past year (MT615 = yes).
   "Any of the above" and "serious" count only people who answered all seven. Serious trouble = rates the marriage 4 or
   lower, puts the chance of separating at even or higher, or expects to be happier apart.
B  Adjusted odds ratios from nsfh_trouble_split_or.py: weighted logistic regressions of splitting (separation or
   divorce; widowhood dropped) by the next interview on each problem, one problem at a time, adjusting for age, age
   squared, sex, race/ethnicity, education, years married (log), remarriage and a child under 18 at home. Two windows:
   the Wave 1 (1987-88) marriage followed about 5 years to Wave 2, and the Wave 2 marriage followed about 9 years to
   Wave 3 (2001-03). Lines are 95% intervals (HC1). Log scale. Only about half of Wave 2 was re-interviewed in 2001-03
   and dropouts skew unstable.
C  Wave 2 respondents who had separated from their Wave 1 spouse or partner since 1987-88, asked how their overall
   happiness compares with before the separation (MT313F, 1 much worse - 5 much better). Top bar: all of them. The two
   bars below split those who were married at Wave 1 and answered all three serious-trouble questions then (Wave 1
   E701, E718, E713D) by whether their marriage was in serious trouble in 1987-88; people cohabiting at Wave 1 or with
   a missing answer appear only in the top bar.
Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/marital_happiness/nsfh_trouble_split_or.py
      uv run --with pandas,matplotlib,pillow,fonttools python notebooks/marital_happiness/nsfh_marriage_trouble_chart.py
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
W2 = HERE.parent / "us_public_data" / "nsfh" / "wave2" / "ICPSR_06906"
ORS = pd.read_csv(HERE / "nsfh_trouble_split_or.csv")
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes" / "Marriage"
OUT = NOTES.parent / "Unwatermarked graphs" / "Marriage" / "nsfh_marriage_trouble.png"


def w2(ds, cols):
    return pd.read_stata(W2 / f"DS{ds}" / f"06906-{ds}-Data.dta", convert_categoricals=False, columns=cols)


ITEMS = ["MT601", "MT620G", "MT624", "MT627", "MT608", "MT614C", "MT615"]
resp = w2("0004", ["CASEID", "MCASEID", "MT313F"] + ITEMS).merge(w2("0007", ["CASEID", "MUFINW93"]))
mar = resp[resp.MT601.between(1, 7)]


def share(mask, valid):
    return np.average(mask[valid], weights=mar.MUFINW93[valid]) * 100


# A: problem ledger (key matches the problem names in nsfh_trouble_split_or.csv)
LEDGER = [("trouble", "Thought the marriage was in trouble, past year", mar.MT624 == 1, mar.MT624.isin([1, 2])),
          ("nosex", "No sex in the past month", mar.MT608 == 0, mar.MT608 < 99),
          ("low", "Rates the marriage 4 or lower out of 7", mar.MT601 <= 4, mar.MT601.between(1, 7)),
          ("chance", "Chance of separating: even or higher", mar.MT627 >= 3, mar.MT627.between(1, 5)),
          ("apart", "Would be happier separated", mar.MT620G >= 4, mar.MT620G.between(1, 5)),
          ("heated", "Heated arguments often or always", mar.MT614C >= 4, mar.MT614C.between(1, 5)),
          ("physical", "Physical fight in the past year", mar.MT615 == 1, mar.MT615.isin([1, 2]))]
all_valid = np.logical_and.reduce([v for *_, v in LEDGER])
any_flag = np.logical_or.reduce([m for _, _, m, _ in LEDGER])
serious = (mar.MT601 <= 4) | (mar.MT627 >= 3) | (mar.MT620G >= 4)
rows = [(key, label, share(m, v)) for key, label, m, v in LEDGER]
rows += [("any", "Any of the above", share(any_flag, all_valid)),
         ("serious", "Serious: rates ≤4, split likely, or happier apart", share(serious, all_valid))]
ledger_serious = rows[-1][2]

# C: separated since Wave 1, happiness vs before
sep = resp[resp.MT313F.between(1, 5)]
AFTER = ["Much worse", "Worse", "Same", "Better", "Much better"]
W1 = HERE.parent / "us_public_data" / "nsfh" / "wave1" / "ICPSR_06041" / "DS0001" / "06041-0001-Data.dta"
b1 = pd.read_stata(W1, convert_categoricals=False, columns=["MCASEID", "E701", "E718", "E713D"])
sep1 = sep.merge(b1, on="MCASEID")
sep1 = sep1[sep1.E701.between(1, 7) & sep1.E718.between(1, 5) & sep1.E713D.between(1, 5)]
ser1 = (sep1.E701 <= 4) | (sep1.E718 >= 3) | (sep1.E713D >= 4)


def dist(d):
    return [np.average(d.MT313F == k, weights=d.MUFINW93) * 100 for k in range(1, 6)]


after = dist(sep)
C_ROWS = [(f"All who separated (n = {len(sep):,})", after, True),
          (f"Serious trouble in 1987–88 (n = {ser1.sum():,})", dist(sep1[ser1]), False),
          (f"No serious trouble in 1987–88 (n = {(~ser1).sum():,})", dist(sep1[~ser1]), False)]

WINDOWS = [("1987–88 → 1992–94", "~5 years", pb.NAVY), ("1992–94 → 2001–03", "~9 years", pb.GRAYS[0])]
ser = ORS[ORS.problem == "serious"].set_index("window")

pb.apply()
fig = plt.figure(figsize=(14, 9.2))
axA = fig.add_axes([0.33, 0.44, 0.20, 0.365])
axB = fig.add_axes([0.62, 0.44, 0.34, 0.365], sharey=axA)
axC = fig.add_axes([0.33, 0.135, 0.63, 0.19])


def clean(ax):
    for s in ax.spines.values():
        s.set_visible(False)
    ax.set_yticks([])


y = np.arange(len(rows))[::-1].astype(float)
y[-2:] -= 0.4
for yi, (key, label, v) in zip(y, rows):
    color = pb.RED if key == "any" else (pb.GRAYS[2] if key == "serious" else pb.NAVY)
    axA.barh(yi, v, height=0.68, color=color)
    axA.text(v + 0.8, yi, f"{v:.0f}%", va="center", fontsize=10, fontweight="bold", color=pb.INK)
    axA.text(-1.5, yi, label, va="center", ha="right", fontsize=10, color=pb.INK,
             fontweight="bold" if key in ("any", "serious") else "normal")
axA.set_xlim(0, 50)
axA.set_xticks([])
axA.set_ylim(y.min() - 0.6, y.max() + 0.6)
clean(axA)
fig.text(0.04, 0.865, "A  Share of married people reporting each problem, 1992–94", fontsize=12, fontweight="bold",
         color=pb.INK)

# B: adjusted odds ratios, rows aligned with A
axB.axvline(1, color=pb.MUTED, lw=1, zorder=1)
for yi, (key, *_) in zip(y, rows):
    for i, (name, _, color) in enumerate(WINDOWS):
        r = ORS[(ORS.window == name) & (ORS.problem == key)].iloc[0]
        c = (pb.RED if i == 0 else "#e59a95") if key == "serious" else color
        yy = yi + (0.17 if i == 0 else -0.17)
        axB.plot([r.lo, r.hi], [yy, yy], color=c, lw=2, solid_capstyle="butt", zorder=2)
        axB.plot(r.odds_ratio, yy, "o", ms=7, color=c, mec=pb.SURFACE, mew=1, zorder=3)
        axB.text(r.hi * 1.06, yy, f"{r.odds_ratio:.1f}×", va="center", fontsize=9,
                 fontweight="bold" if key == "serious" else "normal", color=pb.INK)
axB.set_xscale("log")
axB.set_xlim(0.8, 18)
TICKS = [1, 2, 4, 8]
axB.set_xticks(TICKS, [f"{t}×" for t in TICKS])
axB.xaxis.set_minor_locator(plt.NullLocator())
axB.tick_params(axis="x", length=0, labelsize=9.5, colors=pb.INK2)
for t in TICKS[1:]:
    axB.axvline(t, color="#e4e3df", lw=0.8, zorder=0)
clean(axB)
axB.set_xlabel("Odds of splitting vs similar people without the problem (log scale)", color=pb.INK2, fontsize=9.5)
fig.text(0.62, 0.865, "B  How much each problem raises the odds of a split, adjusted", fontsize=12,
         fontweight="bold", color=pb.INK)
handles = [plt.Line2D([], [], marker="o", color=c, lw=2, ms=6, label=f"{n}  ({span})") for n, span, c in WINDOWS]
fig.legend(handles=handles, loc="upper left", bbox_to_anchor=(0.615, 0.858), ncol=2, fontsize=9, frameon=False,
           handlelength=1.6, columnspacing=1.2)

AFTER_COLORS = [(pb.RED, "white"), ("#e59a95", pb.INK), ("#dcdad4", pb.INK), (pb.NAVY_RAMP[0], pb.INK),
                (pb.NAVY, "white")]
YC = [0, 1.25, 2.1]
for yc, (rlabel, vals, top) in zip(YC, C_ROWS):
    left = 0
    for label, v, (color, txt) in zip(AFTER, vals, AFTER_COLORS):
        axC.barh(yc, v, left=left, height=0.62, color=color, edgecolor=pb.SURFACE, linewidth=1.5)
        if v >= 6:
            axC.text(left + v / 2, yc, f"{v:.0f}%", ha="center", va="center", fontsize=10.5, fontweight="bold",
                     color=txt)
        if top and label in ("Same", "Better", "Much better"):
            axC.text(left + v / 2, yc - 0.42, label, ha="center", va="bottom", fontsize=10, color=pb.INK2)
        left += v
    axC.text(-0.8, yc, rlabel, ha="right", va="center", fontsize=10, color=pb.INK,
             fontweight="bold" if top else "normal")
    better = vals[3] + vals[4]
    axC.text(101, yc, f"{better:.0f}%", ha="left", va="center", fontsize=10, fontweight="bold", color=pb.INK)
axC.text(101, -0.42, "happier", ha="left", va="bottom", fontsize=9, color=pb.INK2)
axC.text((after[0] + after[1]) / 2, -0.42, "Worse", ha="center", va="bottom", fontsize=10, color=pb.INK2)
axC.set_xlim(0, 100)
axC.set_ylim(2.55, -0.95)
axC.set_xticks([])
clean(axC)
fig.text(0.04, 0.355, "C  Separated since 1987–88: overall happiness now vs before the split", fontsize=12,
         fontweight="bold", color=pb.INK)

o1, o2 = ser.loc[WINDOWS[0][0]], ser.loc[WINDOWS[1][0]]
fig.text(0.04, 0.955, f"About {ledger_serious:.0f}% of marriages are in serious trouble, and those marriages are "
         f"about {round((o1.odds_ratio + o2.odds_ratio) / 2):.0f}× as likely to end",
         fontsize=16, fontweight="bold", color=pb.INK)
fig.text(0.04, 0.915, "National Survey of Families and Households, US married people 1987–94, followed to 1992–2003. "
         f"{after[3] + after[4]:.0f}% of those who left say they're happier",
         fontsize=11, color=pb.INK2)
fig.text(0.04, 0.02, f"Source: NSFH Waves 1–3, private self-administered questionnaires, weighted. A: n = {len(mar):,} "
         "married respondents, all ages (no sex in the past month rises with age). Serious trouble = rates the marriage ≤4,\n"
         "puts the chance of separating at even or higher, or expects to be happier apart. B: odds ratios from weighted "
         "logistic regressions, one problem at a time, adjusted for age, sex, race, education, years married, remarriage\n"
         f"and children; lines are 95% intervals. Serious trouble: {o1.odds_ratio:.1f}× ({o1.split_with:.0f}% vs "
         f"{o1.split_without:.0f}% split, n = {o1.n:,.0f}) and {o2.odds_ratio:.1f}× ({o2.split_with:.0f}% vs "
         f"{o2.split_without:.0f}%, n = {o2.n:,.0f}); widowhood excluded. Only half of Wave 2 was re-interviewed in "
         "2001–03.\nC asks people who had separated since Wave 1 how happy they are now compared with before; the lower bars use the "
         "1987–88 answers of those married then. Much worse (red): "
         + ", ".join(f"{r[1][0]:.0f}%" for r in C_ROWS) + ", top to bottom.",
         fontsize=9, color=pb.MUTED, linespacing=1.4)

NOTES.mkdir(parents=True, exist_ok=True)
OUT.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(OUT),
                str(NOTES / (OUT.stem + "_wm.png"))], check=True)
print(rows, after, ser.round(2), sep="\n")
```
