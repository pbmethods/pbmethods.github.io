# Sex frequency by age: married vs unmarried, US (GSS) and Britain (Natsal-3)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-06.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/sex-by-age-marital/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `sexfreq_data.py`

```text
Sex frequency extracts from the GSS (US) and Natsal-3 (Britain), for the married-vs-single and years-married charts.

Run:  uv run --with pandas,pyarrow python notebooks/sexfreq/sexfreq_data.py
Reads: notebooks/us_public_data/GSS_stata/gss7224_r3a.dta (GSS 1972-2024 cumulative, R3a)
       notebooks/us_public_data/NATSAL/UKDA-7799-stata/stata/stata11/eul_natsal_2010_for_archive.dta (Natsal-3, 2010-12)
Writes: gss_sexfreq.parquet, natsal_sexfreq.parquet (next to this script)

GSS
  sexfreq  past-year frequency in 7 bands (asked 1989-2024, self-completion). Mapped to times/year at the usual
           midpoints 0, 2, 12, 30, 52, 130, 208: banded, so means are only as good as the midpoints, and the top
           band ("more than 3 times a week") is open-ended.
  partners numwomen + nummen, partners since age 18 (asked 1989-2022, not 2024). 989 = "989 or more"; codes above
           are missing. "Body count" here = all partners since 18, both sexes.
  dur      years in the current marriage = age - agewed, kept only for the married who were never divorced/separated
           (divorce == 2) or widowed (widowed == 2), so the first marriage is the current one. agewed was asked only
           in 1988-94 and 2006, so dur exists for those years only; it is whole years and can be off by one.
  conrinc  respondent's own income, constant 2000 $ (rescaled to 2024 $). Used as the income control because family
           income (coninc) mechanically counts a spouse's pay, which would soak up part of the married effect.
  w        wtssps (person post-stratification weight) scaled to mean 1 within each year.
Natsal-3
  sex4wks  occasions of heterosexual sex in the past 4 weeks: a count, not a band (995+ = missing).
  dur      years married to the current spouse = interview year - year married, for "married & living with spouse"
           whose most recent live-in partner is the spouse: year cohabitation began if they were married at the start
           (pp1ms == 1), otherwise the year they later married (pp1mar == 1, pp1ymar). Whole years, off by up to one.
  frequent "would you like to have sex more often, less often, or is it about right": 1-2 = wants more.
  sffsatis "I feel satisfied with my sex life": 1-2 agree, 4-5 disagree.
  totlife  lifetime partners, both sexes (9995+ missing). income: household, 8 bands, top band 50,000+.
  w        total_wt (core + boost samples).
```

### `sexfreq_by_age_marital_chart.py`

```text
Sex frequency by age, married vs unmarried, in the US (GSS) and Britain (Natsal-3).

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/sexfreq/sexfreq_by_age_marital_chart.py
Data: gss_sexfreq.parquet and natsal_sexfreq.parquet, built by sexfreq_data.py.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  sexfreq_by_age_marital.png   (+ sexfreq_by_age_marital.csv next to the _wm copy: every cell plotted)

Method. Plain weighted means by 5-year age band, no controls: this is a descriptive cut, not a causal one.
  GSS 1989-2024 pooled (all 20 waves with SEXFREQ), ages 18-89, both sexes. Times a year = midpoints of the 7
    past-year bands (0, 2, 12, 30, 52, 130, 208); the top band is open-ended. "No sex" = none in the past year.
    Married = MARITAL 1. Unmarried = never married (5) + divorced (3), separated (4), widowed (2). The GSS has no
    cohabitation item across these years, so cohabiting couples sit inside "never married" / "divorced".
    Weight: wtssps scaled to mean 1 within each year.
  Natsal-3 2010-12, ages 16-74, both sexes. Times a year = occasions of heterosexual sex in the past 4 weeks
    x 365/28. "No sex" = none in the past 4 weeks (a stricter test than the GSS year, so its levels run higher).
    Married = marstat 2 (married) or 3 (civil partnership). Unmarried = everyone else, split by whether a partner
    lives in the household (partnerhh). Weight: total_wt.
  Bands: 18/16-24, 25-29, ..., 70-74, and 75-89 (GSS only). Cells with fewer than 40 respondents are not drawn.
  Shaded bands on the two main lines are +-1.96 weighted standard errors (Kish effective n), ignoring the
  survey designs' clustering, so they are a little too narrow.
```

## Results

### `sexfreq_by_age_marital.csv`

| survey | group | age_lo | age_hi | band | x | n | times | times_se | none | none_se |
|---|---|---|---|---|---|---|---|---|---|---|
| GSS | married | 18 | 24 | 18–24 | 21.500 | 464 | 112.528 | 3.445 | 0.009 | 0.005 |
| GSS | married | 25 | 29 | 25–29 | 27.500 | 1288 | 90.867 | 1.951 | 0.008 | 0.003 |
| GSS | married | 30 | 34 | 30–34 | 32.500 | 1996 | 84.386 | 1.478 | 0.006 | 0.002 |
| GSS | married | 35 | 39 | 35–39 | 37.500 | 2131 | 75.478 | 1.371 | 0.007 | 0.002 |
| GSS | married | 40 | 44 | 40–44 | 42.500 | 2073 | 69.998 | 1.457 | 0.015 | 0.003 |
| GSS | married | 45 | 49 | 45–49 | 47.500 | 1838 | 64.260 | 1.528 | 0.018 | 0.004 |
| GSS | married | 50 | 54 | 50–54 | 52.500 | 1624 | 54.025 | 1.463 | 0.050 | 0.006 |
| GSS | married | 55 | 59 | 55–59 | 57.500 | 1424 | 41.304 | 1.433 | 0.097 | 0.009 |
| GSS | married | 60 | 64 | 60–64 | 62.500 | 1282 | 33.196 | 1.283 | 0.123 | 0.011 |
| GSS | married | 65 | 69 | 65–69 | 67.500 | 1159 | 25.746 | 1.171 | 0.206 | 0.013 |
| GSS | married | 70 | 74 | 70–74 | 72.500 | 860 | 19.673 | 1.167 | 0.281 | 0.017 |
| GSS | married | 75 | 89 | 75+ | 77.500 | 908 | 12.009 | 0.981 | 0.508 | 0.018 |
| GSS | never | 18 | 24 | 18–24 | 21.500 | 2765 | 59.639 | 1.624 | 0.223 | 0.010 |
| GSS | never | 25 | 29 | 25–29 | 27.500 | 1932 | 68.515 | 1.971 | 0.157 | 0.010 |
| GSS | never | 30 | 34 | 30–34 | 32.500 | 1345 | 61.311 | 2.252 | 0.192 | 0.014 |
| GSS | never | 35 | 39 | 35–39 | 37.500 | 919 | 54.473 | 2.651 | 0.196 | 0.016 |
| GSS | never | 40 | 44 | 40–44 | 42.500 | 622 | 43.969 | 2.804 | 0.280 | 0.021 |
| GSS | never | 45 | 49 | 45–49 | 47.500 | 455 | 32.147 | 2.982 | 0.364 | 0.027 |
| GSS | never | 50 | 54 | 50–54 | 52.500 | 397 | 22.607 | 2.742 | 0.525 | 0.030 |
| GSS | never | 55 | 59 | 55–59 | 57.500 | 296 | 15.057 | 2.842 | 0.573 | 0.040 |
| GSS | never | 60 | 64 | 60–64 | 62.500 | 221 | 11.431 | 2.416 | 0.609 | 0.039 |
| GSS | never | 65 | 69 | 65–69 | 67.500 | 146 | 7.805 | 1.981 | 0.672 | 0.049 |
| GSS | never | 70 | 74 | 70–74 | 72.500 | 120 | 4.009 | 1.656 | 0.818 | 0.041 |
| GSS | never | 75 | 89 | 75+ | 77.500 | 100 | 7.473 | 3.243 | 0.842 | 0.047 |
| Natsal-3 | married | 16 | 24 | 16–24 | 20.500 | 105 | 92.827 | 8.938 | 0.072 | 0.026 |
| Natsal-3 | married | 25 | 29 | 25–29 | 27.500 | 560 | 74.050 | 3.121 | 0.109 | 0.014 |
| Natsal-3 | married | 30 | 34 | 30–34 | 32.500 | 747 | 60.430 | 3.010 | 0.121 | 0.013 |
| Natsal-3 | married | 35 | 39 | 35–39 | 37.500 | 533 | 51.954 | 2.234 | 0.136 | 0.016 |
| Natsal-3 | married | 40 | 44 | 40–44 | 42.500 | 545 | 48.234 | 2.248 | 0.167 | 0.017 |
| Natsal-3 | married | 45 | 49 | 45–49 | 47.500 | 493 | 47.983 | 2.612 | 0.188 | 0.019 |
| Natsal-3 | married | 50 | 54 | 50–54 | 52.500 | 427 | 44.860 | 4.056 | 0.205 | 0.021 |
| Natsal-3 | married | 55 | 59 | 55–59 | 57.500 | 435 | 33.477 | 2.058 | 0.336 | 0.024 |
| Natsal-3 | married | 60 | 64 | 60–64 | 62.500 | 500 | 27.334 | 2.589 | 0.482 | 0.023 |
| Natsal-3 | married | 65 | 69 | 65–69 | 67.500 | 474 | 20.856 | 1.950 | 0.568 | 0.024 |
| Natsal-3 | married | 70 | 74 | 70–74 | 72.500 | 294 | 8.706 | 1.183 | 0.698 | 0.028 |
| Natsal-3 | alone | 16 | 24 | 16–24 | 20.500 | 2561 | 61.980 | 2.037 | 0.316 | 0.011 |
| Natsal-3 | alone | 25 | 29 | 25–29 | 27.500 | 1044 | 54.183 | 2.735 | 0.350 | 0.018 |
| Natsal-3 | alone | 30 | 34 | 30–34 | 32.500 | 591 | 47.227 | 3.203 | 0.435 | 0.024 |
| Natsal-3 | alone | 35 | 39 | 35–39 | 37.500 | 291 | 49.474 | 5.904 | 0.497 | 0.035 |
| Natsal-3 | alone | 40 | 44 | 40–44 | 42.500 | 329 | 30.867 | 3.642 | 0.577 | 0.031 |
| Natsal-3 | alone | 45 | 49 | 45–49 | 47.500 | 393 | 32.679 | 3.628 | 0.582 | 0.028 |
| Natsal-3 | alone | 50 | 54 | 50–54 | 52.500 | 353 | 27.851 | 3.243 | 0.594 | 0.029 |
| Natsal-3 | alone | 55 | 59 | 55–59 | 57.500 | 317 | 13.918 | 2.418 | 0.771 | 0.026 |
| Natsal-3 | alone | 60 | 64 | 60–64 | 62.500 | 335 | 15.503 | 3.163 | 0.804 | 0.024 |
| Natsal-3 | alone | 65 | 69 | 65–69 | 67.500 | 313 | 3.807 | 0.968 | 0.912 | 0.017 |

_Every 2th row of 90 shown; full file: [sexfreq_by_age_marital.csv](sexfreq_by_age_marital.csv)._

## Notes and caveats

- **Descriptive, not causal.** These are plain weighted means by age band with no controls. Who marries, and who stays
  married, is selected on health, income, looks, relationship quality and age gap, so the married–unmarried gap is not
  the effect of marriage itself.
- **The two surveys measure different things.** GSS asks for past-year frequency in 7 bands, scored at midpoints
  (0, 2, 12, 30, 52, 130, 208). The top band ("more than 3 times a week") is open-ended, which caps the highest-frequency
  groups, mostly the young married. Natsal-3 asks for a count of occasions of heterosexual sex in the past 4 weeks, scaled
  to a year (× 365/28). Natsal's "no sex" uses that 4-week window, so its levels run well above the GSS past-year share
  and the two bottom panels can't be compared directly.
- **"Unmarried" is mixed.** The GSS has no cohabitation item across 1989–2024, so its unmarried lines include people
  living with a partner. Natsal can separate them out, and they look more like the married than like singles. That is
  most of why Britain's unmarried line draws level with the married in the 30s.
- **Pooled years.** The GSS line pools 20 waves from 1989 to 2024 (about 36,000 respondents). Married sex has fallen
  over that period while unmarried middle-aged people's has risen slightly, so the gap has narrowed. At 35–39 it was 79 vs
  60 times a year in 1989–2004, against 67 vs 62 in 2010–24. The married still lead in every age band in both periods.
  Natsal-3 is one wave, 2010–12.
- **Small cells.** Married 16–24-year-olds in Britain (n = 105) and divorced, separated or widowed 18–24-year-olds in the
  US (n = 98) are thin. Cells with fewer than 40 respondents are not drawn, which is why Britain's cohabiting line stops
  at 60–64.
- **Confidence intervals are a little too narrow.** They use the weighted standard error with Kish's effective sample
  size and ignore each survey's clustering and stratification.
- Natsal "married" includes civil partnerships. Natsal counts heterosexual sex only, while the GSS question covers all
  sex.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `sexfreq_data.py`

```python
"""Sex frequency extracts from the GSS (US) and Natsal-3 (Britain), for the married-vs-single and years-married charts.

Run:  uv run --with pandas,pyarrow python notebooks/sexfreq/sexfreq_data.py
Reads: notebooks/us_public_data/GSS_stata/gss7224_r3a.dta (GSS 1972-2024 cumulative, R3a)
       notebooks/us_public_data/NATSAL/UKDA-7799-stata/stata/stata11/eul_natsal_2010_for_archive.dta (Natsal-3, 2010-12)
Writes: gss_sexfreq.parquet, natsal_sexfreq.parquet (next to this script)

GSS
  sexfreq  past-year frequency in 7 bands (asked 1989-2024, self-completion). Mapped to times/year at the usual
           midpoints 0, 2, 12, 30, 52, 130, 208: banded, so means are only as good as the midpoints, and the top
           band ("more than 3 times a week") is open-ended.
  partners numwomen + nummen, partners since age 18 (asked 1989-2022, not 2024). 989 = "989 or more"; codes above
           are missing. "Body count" here = all partners since 18, both sexes.
  dur      years in the current marriage = age - agewed, kept only for the married who were never divorced/separated
           (divorce == 2) or widowed (widowed == 2), so the first marriage is the current one. agewed was asked only
           in 1988-94 and 2006, so dur exists for those years only; it is whole years and can be off by one.
  conrinc  respondent's own income, constant 2000 $ (rescaled to 2024 $). Used as the income control because family
           income (coninc) mechanically counts a spouse's pay, which would soak up part of the married effect.
  w        wtssps (person post-stratification weight) scaled to mean 1 within each year.
Natsal-3
  sex4wks  occasions of heterosexual sex in the past 4 weeks: a count, not a band (995+ = missing).
  dur      years married to the current spouse = interview year - year married, for "married & living with spouse"
           whose most recent live-in partner is the spouse: year cohabitation began if they were married at the start
           (pp1ms == 1), otherwise the year they later married (pp1mar == 1, pp1ymar). Whole years, off by up to one.
  frequent "would you like to have sex more often, less often, or is it about right": 1-2 = wants more.
  sffsatis "I feel satisfied with my sex life": 1-2 agree, 4-5 disagree.
  totlife  lifetime partners, both sexes (9995+ missing). income: household, 8 bands, top band 50,000+.
  w        total_wt (core + boost samples).
"""
from pathlib import Path

import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
GSS = DATA / "GSS_stata" / "gss7224_r3a.dta"
NATSAL = DATA / "NATSAL" / "UKDA-7799-stata" / "stata" / "stata11" / "eul_natsal_2010_for_archive.dta"
CPI_2000_TO_2024 = 313.689 / 172.2
TIMES_PER_YEAR = {0: 0, 1: 2, 2: 12, 3: 30, 4: 52, 5: 130, 6: 208}


def gss():
    cols = ["year", "age", "sex", "marital", "sexfreq", "numwomen", "nummen", "agewed", "divorce", "widowed",
            "degree", "conrinc", "coninc", "wtssps", "hapmar", "sexornt"]
    d = pd.read_stata(GSS, columns=cols, convert_categoricals=False)
    d = d[(d.year >= 1989) & d.sexfreq.isin(TIMES_PER_YEAR) & d.age.between(18, 89) & d.wtssps.notna()
          & d.marital.isin([1, 2, 3, 4, 5])].copy()
    d["female"] = (d.sex == 2).astype(int)
    d["times"] = d.sexfreq.map(TIMES_PER_YEAR).astype(float)
    d["weekly"] = (d.sexfreq >= 4).astype(float)
    d["sexless"] = (d.sexfreq == 0).astype(float)
    for c in ("numwomen", "nummen"):
        d.loc[d[c] > 989, c] = np.nan
    d["partners"] = d.numwomen + d.nummen
    d["inc_own"] = d.conrinc * CPI_2000_TO_2024
    d["inc_fam"] = d.coninc * CPI_2000_TO_2024
    first = (d.marital == 1) & (d.divorce == 2) & (d.widowed == 2)
    d["dur"] = np.where(first & d.agewed.between(12, 80), d.age - d.agewed, np.nan)
    d.loc[d.dur < 0, "dur"] = np.nan
    d["w"] = d.wtssps / d.groupby("year").wtssps.transform("mean")
    keep = ["year", "age", "female", "marital", "sexfreq", "times", "weekly", "sexless", "numwomen", "nummen",
            "partners", "degree", "inc_own", "inc_fam", "agewed", "divorce", "widowed", "dur", "hapmar", "sexornt", "w"]
    return d[keep].reset_index(drop=True)


def natsal():
    cols = ["rsex", "dage", "dateyoi", "marstat", "partnerhh", "pp1ms", "pp1mar", "pp1ystrt", "pp1ymar", "sex4wks",
            "frequent", "sffsatis", "sfrint", "relsat", "totlife", "hetlife", "educ3", "income", "total_wt"]
    d = pd.read_stata(NATSAL, columns=cols, convert_categoricals=False)
    d = d[(d.total_wt > 0) & (d.sex4wks < 995)].copy()
    d["female"] = (d.rsex == 2).astype(int)
    d["age"] = d.dage
    d["sex4wks"] = d.sex4wks.astype(float)
    for c in ("totlife", "hetlife"):
        d[c] = d[c].where(d[c] < 9995).astype(float)
    for c in ("frequent", "sffsatis", "sfrint", "relsat"):
        d[c] = d[c].where(d[c].between(1, 7)).astype(float)
    d["educ3"] = d.educ3.where(d.educ3.between(1, 5))
    d["income"] = d.income.where(d.income.between(1, 8))
    married = d.marstat == 2
    yr = np.where((d.pp1ms == 1) & d.pp1ystrt.between(1930, 2012), d.pp1ystrt,
                  np.where((d.pp1mar == 1) & d.pp1ymar.between(1930, 2012), d.pp1ymar, np.nan))
    d["year_married"] = np.where(married, yr, np.nan)
    d["dur"] = d.dateyoi - d.year_married
    d.loc[d.dur < 0, "dur"] = np.nan
    d["w"] = d.total_wt / d.total_wt.mean()
    keep = ["age", "female", "dateyoi", "marstat", "partnerhh", "year_married", "dur", "sex4wks", "frequent",
            "sffsatis", "sfrint", "relsat", "totlife", "hetlife", "educ3", "income", "w"]
    return d[keep].reset_index(drop=True)


def main():
    g = gss()
    g.to_parquet(HERE / "gss_sexfreq.parquet", index=False)
    print(f"GSS {g.year.min()}-{g.year.max()}: {len(g):,} rows; partners known {g.partners.notna().sum():,}; "
          f"married with duration {g.dur.notna().sum():,} (years {sorted(g[g.dur.notna()].year.unique())})")
    n = natsal()
    n.to_parquet(HERE / "natsal_sexfreq.parquet", index=False)
    print(f"Natsal-3: {len(n):,} rows; married {(n.marstat == 2).sum():,}, with duration {n.dur.notna().sum():,}")


if __name__ == "__main__":
    main()
```

### `sexfreq_by_age_marital_chart.py`

```python
"""Sex frequency by age, married vs unmarried, in the US (GSS) and Britain (Natsal-3).

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/sexfreq/sexfreq_by_age_marital_chart.py
Data: gss_sexfreq.parquet and natsal_sexfreq.parquet, built by sexfreq_data.py.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  sexfreq_by_age_marital.png   (+ sexfreq_by_age_marital.csv next to the _wm copy: every cell plotted)

Method. Plain weighted means by 5-year age band, no controls: this is a descriptive cut, not a causal one.
  GSS 1989-2024 pooled (all 20 waves with SEXFREQ), ages 18-89, both sexes. Times a year = midpoints of the 7
    past-year bands (0, 2, 12, 30, 52, 130, 208); the top band is open-ended. "No sex" = none in the past year.
    Married = MARITAL 1. Unmarried = never married (5) + divorced (3), separated (4), widowed (2). The GSS has no
    cohabitation item across these years, so cohabiting couples sit inside "never married" / "divorced".
    Weight: wtssps scaled to mean 1 within each year.
  Natsal-3 2010-12, ages 16-74, both sexes. Times a year = occasions of heterosexual sex in the past 4 weeks
    x 365/28. "No sex" = none in the past 4 weeks (a stricter test than the GSS year, so its levels run higher).
    Married = marstat 2 (married) or 3 (civil partnership). Unmarried = everyone else, split by whether a partner
    lives in the household (partnerhh). Weight: total_wt.
  Bands: 18/16-24, 25-29, ..., 70-74, and 75-89 (GSS only). Cells with fewer than 40 respondents are not drawn.
  Shaded bands on the two main lines are +-1.96 weighted standard errors (Kish effective n), ignoring the
  survey designs' clustering, so they are a little too narrow.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT, RAW = SN, SN / "Unwatermarked graphs"
NAME = "sexfreq_by_age_marital"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID = pb.INK, pb.INK2, pb.MUTED, pb.GRID
MIN_N = 40
BINS = [16, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75, 90]

# group -> (label, color, linestyle, linewidth, main line?)
STYLE = {
    "married": ("Married", pb.NAVY, "-", 2.6, True),
    "unmarried": ("All unmarried", pb.GRAYS[2], "-", 2.6, True),
    "never": ("Never married", pb.GRAYS[0], (0, (4, 2.5)), 1.4, False),
    "prev": ("Divorced, separated\nor widowed", pb.GRAYS[0], (0, (1, 2)), 1.6, False),
    "cohab": ("Unmarried, living\nwith a partner", pb.GRAYS[0], (0, (4, 2.5)), 1.4, False),
    "alone": ("Unmarried, no\nlive-in partner", pb.GRAYS[0], (0, (1, 2)), 1.6, False),
}


def gss():
    g = pd.read_parquet(HERE / "gss_sexfreq.parquet")
    g["main"] = np.where(g.marital == 1, "married", "unmarried")
    g["sub"] = np.select([g.marital == 1, g.marital == 5], ["married", "never"], "prev")
    g["none"] = (g.sexfreq == 0).astype(float)
    return g


def natsal():
    n = pd.read_parquet(HERE / "natsal_sexfreq.parquet")
    n = n[n.marstat.isin([1, 2, 3, 4, 5, 6])].copy()
    married = n.marstat.isin([2, 3])
    n["main"] = np.where(married, "married", "unmarried")
    n["sub"] = np.select([married, n.partnerhh == 1], ["married", "cohab"], "alone")
    n["times"] = n.sex4wks * 365 / 28
    n["none"] = (n.sex4wks == 0).astype(float)
    return n


def wstats(s, y):
    w = s.w.to_numpy()
    x = s[y].to_numpy()
    m = np.average(x, weights=w)
    neff = w.sum() ** 2 / (w ** 2).sum()
    se = np.sqrt(np.average((x - m) ** 2, weights=w) / neff)
    return m, se


def table(d, survey):
    d = d.assign(band=pd.cut(d.age, BINS, right=False))
    rows = []
    for col in ("main", "sub"):
        for (band, grp), s in d.groupby(["band", col], observed=True):
            if col == "sub" and grp == "married":
                continue
            tm, tse = wstats(s, "times")
            zm, zse = wstats(s, "none")
            lo = max(int(band.left), int(d.age.min()))
            hi = int(band.right) - 1
            rows.append(dict(survey=survey, group=grp, age_lo=lo, age_hi=hi,
                             band=f"{lo}–{hi}" if hi < 89 else f"{lo}+",
                             x=(lo + min(hi, 79)) / 2 + 0.5, n=len(s),
                             times=tm, times_se=tse, none=zm, none_se=zse))
    t = pd.DataFrame(rows)
    return t[t.n >= MIN_N]


def draw(ax, t, y, groups, scale=1.0):
    for grp in groups:
        lab, col, ls, lw, main = STYLE[grp]
        s = t[t.group == grp].sort_values("x")
        v, se = s[y] * scale, s[f"{y}_se"] * scale
        if main:
            ax.fill_between(s.x, v - 1.96 * se, v + 1.96 * se, color=col, alpha=0.13, lw=0, zorder=1)
        ax.plot(s.x, v, color=col, ls=ls, lw=lw, zorder=3 if main else 2,
                marker="o" if main else None, ms=4.5, mec=pb.SURFACE, mew=0.8)


def style_ax(ax, title, ymax, step, pct=False, xmax=86):
    ax.set_title(title, loc="left", fontsize=12.5, fontweight="bold", pad=10)
    ax.set_xlim(17, xmax)
    ax.set_ylim(0, ymax)
    ax.set_xticks([20, 30, 40, 50, 60, 70, 80])
    yt = np.arange(0, ymax + 0.001, step)
    ax.set_yticks(yt)
    ax.set_yticklabels([f"{v:.0f}%" if pct else f"{v:.0f}" for v in yt])
    ax.spines["left"].set_visible(False)
    ax.set_xlabel("Age", color=INK2, fontsize=10)


def main():
    tg, tn = table(gss(), "GSS"), table(natsal(), "Natsal-3")
    t = pd.concat([tg, tn], ignore_index=True)
    with pd.option_context("display.width", 200):
        print(t.round(2).to_string())

    fig = plt.figure(figsize=(14, 11.4))
    gs = fig.add_gridspec(2, 2, left=0.055, right=0.86, top=0.85, bottom=0.135, wspace=0.32, hspace=0.36)
    a, b = fig.add_subplot(gs[0, 0]), fig.add_subplot(gs[0, 1])
    c, d = fig.add_subplot(gs[1, 0]), fig.add_subplot(gs[1, 1])

    def at(tt, grp, lo, y="times"):
        return tt[(tt.group == grp) & (tt.age_lo == lo)][y].iloc[0]

    fig.text(0.055, 0.955, "Married people have more sex than unmarried people at almost every age",
             fontsize=19, fontweight="bold", ha="left")
    fig.text(0.055, 0.922,
             f"US: the married lead at every age (45–49: {at(tg, 'married', 45):.0f} times a year vs "
             f"{at(tg, 'unmarried', 45):.0f}). Britain: the unmarried draw level in their 30s, and unmarried people "
             f"living with a partner",
             fontsize=11.5, color=INK2, ha="left")
    fig.text(0.055, 0.898,
             "have more sex than the married at most ages. The widest gap is sexlessness: from the mid-50s, half or "
             "more of unmarried people report none.",
             fontsize=11.5, color=INK2, ha="left")

    us_groups = ["never", "prev", "unmarried", "married"]
    uk_groups = ["cohab", "alone", "unmarried", "married"]
    draw(a, tg, "times", us_groups)
    draw(b, tn, "times", uk_groups)
    draw(c, tg, "none", us_groups, 100)
    draw(d, tn, "none", uk_groups, 100)
    style_ax(a, "A  US (GSS): times a year", 125, 25)
    style_ax(b, "B  Britain (Natsal-3): times a year", 125, 25, xmax=77)
    style_ax(c, "C  US: no sex in the past year", 100, 25, pct=True)
    style_ax(d, "D  Britain: no sex in the past 4 weeks", 100, 25, pct=True, xmax=77)
    a.set_ylabel("Times a year", color=INK2)
    c.set_ylabel("Share of respondents", color=INK2)

    # main lines: direct labels at the right end (placed by hand so they clear each other)
    for ax, grp, x, y in [(a, "married", 79.5, 16), (a, "unmarried", 79.5, 3),
                          (b, "married", 73.8, 13), (b, "unmarried", 73.8, 1),
                          (c, "married", 79.5, 51), (c, "unmarried", 79.5, 92),
                          (d, "married", 73.8, 70), (d, "unmarried", 73.8, 88)]:
        lab, col, *_ = STYLE[grp]
        ax.text(x, y, lab, color=col, fontsize=10.5, fontweight="bold", va="center", ha="left")
    # sub-groups: a small line-style key per survey (applies to the panel below too)
    from matplotlib.lines import Line2D
    for ax, subs in [(a, ["never", "prev"]), (b, ["cohab", "alone"])]:
        hs = [Line2D([], [], color=STYLE[g][1], ls=STYLE[g][2], lw=STYLE[g][3]) for g in subs]
        ax.legend(hs, [STYLE[g][0].replace("\n", " ") for g in subs], loc="upper right", frameon=False,
                  fontsize=9.5, handlelength=2.6, labelcolor=INK2, title="Unmarried, split:",
                  title_fontproperties=dict(size=9.5, weight="bold"), alignment="left")

    fig.text(0.055, 0.035,
             "Sources: General Social Survey 1989–2024 pooled (US), ages 18–89, weighted (wtssps). Natsal-3 2010–12 "
             "(Britain), ages 16–74, weighted. Plain weighted means by 5-year age band (first band 18–24 / 16–24; last "
             "US band 75–89),\nno controls. Shading = 95% CI on the two main lines. GSS \"times a year\" are midpoints "
             "of 7 past-year bands (0, 2, 12, 30, 52, 130, 208); the top band is open-ended. Natsal = occasions of "
             "heterosexual sex in the past 4 weeks × 365/28,\nso its \"no sex\" share uses a 4-week window and runs "
             "higher. Married includes UK civil partnerships. The GSS cannot separate cohabiting couples from other "
             f"unmarried people. Cells with fewer than {MIN_N} respondents are omitted.",
             fontsize=8.6, color=MUTED, ha="left", va="bottom", linespacing=1.5)

    RAW.mkdir(parents=True, exist_ok=True)
    OUT.mkdir(parents=True, exist_ok=True)
    orig, wm = RAW / f"{NAME}.png", OUT / f"{NAME}_wm.png"
    t.round(3).to_csv(OUT / f"{NAME}.csv", index=False)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```
