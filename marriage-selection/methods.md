# How strongly marriage selects men on income and education, US 1940-2024

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-23.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/marriage-selection/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `load.py`

```text
Loader for the marriage-selection analysis: one tidy person file per survey year (census 1940-2000, ACS 2006-2024).

Columns: serial, pern, sex (1 man, 2 woman), age, w, never (never married), curmar, cohab (unmarried partner in the
household, householder couples only), inc (total personal income, NaN if not asked), edu (1-6), native, gq, sploc.
edu: 1 = 8th grade or less, 2 = 9th-12th without diploma (1940-80: grades 9-11), 3 = high school, 4 = some college or
associate, 5 = bachelor's (4 years), 6 = graduate (5+ years).
```

### `gradient_data.py`

```text
Selection gradient for marriage on SES, by birth cohort. Run:
  uv run --no-project --with duckdb,pandas,numpy,scipy python gradient_data.py YEAR [YEAR ...]   (parts/, one per year)

For each year, sex, five-year age band and SES trait (total personal income rank; education rank), with rank z-scored
as a normal score inside single year of age x sex:
  p      share ever married
  S      selection differential = mean z of the ever-married minus mean z of everyone (equals the univariate
         Lande-Arnold gradient, because z has unit variance and relative fitness = married / share married)
  Smax   the S you would get if the same number married but strictly from the top of the SES order down
  rho    S / Smax: how much of the available selection is used
  b      logit slope of ever-married on z: does not move just because fewer people marry
Plus ever-married / currently partnered shares by SES decile (ties broken at random), and the woman-side table:
women by own education quintile x husband's income (or education) quintile among ALL men of his age, or never married.
```

### `match_model.py`

```text
Matching with an opt-out (Choo & Siow 2006), read from the woman's side. Uses parts/match_YEAR.csv.

Women 35-44, by own education quintile (ranked in single year of age). Each woman is never married, married to a husband
in income (or education) quintile h among ALL men his age, or other (formerly married / spouse absent). Every male
quintile holds 20% of men by construction, so ln(married to h / never married) = ln(mu_hj / mu_0j) is the Choo-Siow
net return to a type-j woman from marrying an h-man rather than staying single, up to supply. Its change over time by h
says WHICH men women stopped marrying. Outputs match_logodds.csv.
```

### `decompose.py`

```text
Split the rise in S (men's income) into 'fewer men marry' vs 'marriage is more tied to income'.

Logit model P(ever married | z) = L(a + b z), z ~ N(0,1), fitted to each year's (p, b). Counterfactual S from moving p
with b held fixed and vice versa, averaged over both orders (Shapley). Also the shift-share test of fixed standards:
take 1980's ever-married rate by men's income relative to the median woman's income (then by relative-to-median-man
income) and apply it to 2024's men; if women's bar were a fixed multiple of their own income this reproduces 2024.
```

### `nlsy_extract.py`

```text
Pull the pre-marriage SES columns from the full NLSY79 or NLSY97 zip. Run: uv run --no-project --with pandas,pyarrow python nlsy_extract.py 79|97
Writes us_public_data/nlsy/nlsy{79,97}_premarital_extract.parquet, columns named TAG|YEAR.
```

### `nlsy_premarital.py`

```text
Does the SES gradient hold with SES measured BEFORE marriage, and did it steepen? NLSY79 (born 1957-64) vs NLSY97 (born 1980-84).

Test 1: youth test score (AFQT / ASVAB math-verbal percentile) and parents' income in the first interview, against ever
  married by the last interview at age 38+. Normal-score ranks within birth year x sex, weighted.
Test 2: discrete-time hazard. Never-married people aged 23-37 at interview year t, ranked by earnings in calendar year
  t-1 among never-married people of the same sex, age and cohort (zeros kept); outcome = married by the end of t+2.
  Logit with single-year age dummies, SEs clustered by person. Earnings come before the wedding, so the marriage wage
  premium cannot create the gradient (anticipation still can).
Limits: NLSY79 earnings are top-coded, both by rank so it hardly matters; NLSY79 uses wages only from 1982 on.
```

### `bottom_decile_data.py`

```text
Share of US men aged 40-44 who have ever married, by income decile, 1950-2024.

Run: uv run --no-project --with duckdb,pandas python bottom_decile_data.py   -> bottom_decile.csv
Men are ranked on total personal income within single year of age and survey year, so the bottom tenth is always the
poorest 10% of same-age men. Income ties (mostly zeros) straddling a decile edge are split proportionally, i.e. the
expected value of breaking ties at random. Computed for all men and for men outside group quarters (prisons, mental
hospitals, barracks etc.), re-ranked. 95% intervals use Kish's effective sample size.
Sources: decennial census 1950-2000 (IPUMS), ACS 1-year 2006-2024 (no 2020). In 1950 income was asked of one
sample-line person per household, so weights are multiplied by household size.
```

### `benchmarks.py`

```text
Benchmarks for the size of S. Run: uv run --no-project --with scipy,numpy,pandas python benchmarks.py -> benchmarks.csv

1. Cull equivalent: if only the lowest-ranked share c of a normal trait were excluded, S = pdf(cut) / (1 - c). Solve for c.
2. Breeding: strict selection of the top share p gives S = i(p) (standard selection intensity).
3. Dairy: US Holstein milk per lactation rose from 12,949 lb (cows born 1957) to 26,331 lb (born 2003), about 55% of it
   genetic (University of Kentucky extension). ASSUMED, not sourced: 5-6 years per generation and a phenotypic SD of 20%
   of the mean at the start or at the midpoint. Heritability 0.25-0.30 (USDA evaluation values). The implied S is what
   selecting parents on their own records would need: S = gain per generation in SD / heritability.
```

### `bottom_decile_chart.py`

```text
Time series: share of US men 40-44 ever married, poorest / middle / richest tenth by income, 1950-2024.

Run: uv run --with matplotlib,pillow,fonttools,pandas python bottom_decile_chart.py   (data: bottom_decile_data.py)
Decades are census points joined by straight lines; 2006-2024 is annual ACS (no 2020 file).
```

### `marriage_selection_chart.py`

```text
Summary chart: who drops out of marriage, and how strong selection on SES has become (ages 40-44, US).

Run: uv run --with matplotlib,pillow,fonttools,pandas python marriage_selection_chart.py
A: ever-married share by men's own income decile, 1980 census vs 2024 ACS. B: selection differential S for men, 1950/
1940-2024 (see gradient_data.py). C: never-married share of women 35-44 by their own education quintile (match_model.py).
```

## Results

### `bottom_decile.csv`

| year | men | decile | ever_married | lo | hi |
|---|---|---|---|---|---|
| 1950 | all | 1 | 0.766 | 0.744 | 0.788 |
| 1950 | household | 3 | 0.906 | 0.891 | 0.921 |
| 1960 | all | 5 | 0.943 | 0.941 | 0.946 |
| 1960 | household | 7 | 0.964 | 0.962 | 0.966 |
| 1970 | all | 9 | 0.970 | 0.967 | 0.972 |
| 1980 | all | 1 | 0.789 | 0.784 | 0.794 |
| 1980 | household | 3 | 0.929 | 0.926 | 0.932 |
| 1990 | all | 5 | 0.924 | 0.921 | 0.927 |
| 1990 | household | 7 | 0.941 | 0.938 | 0.943 |
| 2000 | all | 9 | 0.919 | 0.917 | 0.922 |
| 2006 | all | 1 | 0.592 | 0.580 | 0.603 |
| 2006 | household | 3 | 0.778 | 0.768 | 0.788 |
| 2007 | all | 5 | 0.828 | 0.819 | 0.837 |
| 2007 | household | 7 | 0.873 | 0.865 | 0.880 |
| 2008 | all | 9 | 0.896 | 0.889 | 0.903 |
| 2009 | all | 1 | 0.589 | 0.577 | 0.602 |
| 2009 | household | 3 | 0.749 | 0.738 | 0.761 |
| 2010 | all | 5 | 0.815 | 0.806 | 0.825 |
| 2010 | household | 7 | 0.867 | 0.859 | 0.875 |
| 2011 | all | 9 | 0.902 | 0.894 | 0.910 |
| 2012 | all | 1 | 0.578 | 0.565 | 0.590 |
| 2012 | household | 3 | 0.735 | 0.723 | 0.747 |
| 2013 | all | 5 | 0.799 | 0.789 | 0.810 |
| 2013 | household | 7 | 0.865 | 0.856 | 0.874 |
| 2014 | all | 9 | 0.899 | 0.891 | 0.906 |
| 2015 | all | 1 | 0.564 | 0.551 | 0.576 |
| 2015 | household | 3 | 0.726 | 0.714 | 0.739 |
| 2016 | all | 5 | 0.789 | 0.778 | 0.800 |
| 2016 | household | 7 | 0.860 | 0.851 | 0.869 |
| 2017 | all | 9 | 0.897 | 0.889 | 0.904 |
| 2018 | all | 1 | 0.536 | 0.523 | 0.550 |
| 2018 | household | 3 | 0.706 | 0.693 | 0.719 |
| 2019 | all | 5 | 0.767 | 0.755 | 0.779 |
| 2019 | household | 7 | 0.843 | 0.832 | 0.853 |
| 2021 | all | 9 | 0.880 | 0.872 | 0.889 |
| 2022 | all | 1 | 0.534 | 0.522 | 0.547 |
| 2022 | household | 3 | 0.680 | 0.667 | 0.693 |
| 2023 | all | 5 | 0.758 | 0.746 | 0.769 |
| 2023 | household | 7 | 0.832 | 0.822 | 0.842 |
| 2024 | all | 9 | 0.873 | 0.864 | 0.881 |

_Every 12th row of 480 shown; full file: [bottom_decile.csv](bottom_decile.csv)._

### `decomposition.csv`

| trait | sex | y0 | y1 | S0 | S1 | model0 | model1 | only_fewer_marry | only_steeper | from_fewer | from_steeper |
|---|---|---|---|---|---|---|---|---|---|---|---|
| inc | 1 | 1980 | 2024 | 0.048 | 0.173 | 0.048 | 0.175 | 0.181 | 0.046 | 0.131 | -0.004 |
| inc | 1 | 1980 | 2000 | 0.048 | 0.085 | 0.048 | 0.086 | 0.107 | 0.038 | 0.053 | -0.015 |
| inc | 1 | 2000 | 2024 | 0.085 | 0.173 | 0.086 | 0.175 | 0.148 | 0.102 | 0.067 | 0.021 |
| inc | 2 | 1980 | 2024 | -0.031 | 0.015 | -0.029 | 0.015 | -0.114 | 0.004 | -0.037 | 0.081 |
| inc | 2 | 1980 | 2000 | -0.031 | -0.025 | -0.029 | -0.025 | -0.063 | -0.011 | -0.024 | 0.028 |
| inc | 2 | 2000 | 2024 | -0.025 | 0.015 | -0.025 | 0.015 | -0.046 | 0.008 | -0.007 | 0.047 |
| edu | 1 | 1980 | 2024 | 0.010 | 0.098 | 0.010 | 0.097 | 0.038 | 0.025 | 0.051 | 0.037 |
| edu | 1 | 1980 | 2000 | 0.010 | 0.023 | 0.010 | 0.023 | 0.022 | 0.010 | 0.013 | 0.001 |
| edu | 1 | 2000 | 2024 | 0.023 | 0.098 | 0.023 | 0.097 | 0.041 | 0.056 | 0.029 | 0.044 |
| edu | 2 | 1980 | 2024 | -0.006 | 0.060 | -0.006 | 0.059 | -0.026 | 0.015 | 0.012 | 0.053 |
| edu | 2 | 1980 | 2000 | -0.006 | -0.001 | -0.006 | -0.001 | -0.014 | -0.001 | -0.004 | 0.009 |
| edu | 2 | 2000 | 2024 | -0.001 | 0.060 | -0.001 | 0.059 | -0.002 | 0.032 | 0.013 | 0.048 |

### `nlsy_youth_ses.csv`

| study | sex | trait | n | p | S | S_se | b | b_se | q1 | q2 | q3 | q4 | q5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NLSY79 | 1 | test | 4064 | 0.837 | 0.057 | 0.020 | 0.356 | 0.053 | 0.711 | 0.796 | 0.856 | 0.876 | 0.868 |
| NLSY79 | 1 | par | 3482 | 0.836 | 0.036 | 0.022 | 0.221 | 0.055 | 0.745 | 0.813 | 0.843 | 0.859 | 0.857 |
| NLSY79 | 2 | test | 4246 | 0.895 | 0.033 | 0.019 | 0.313 | 0.063 | 0.791 | 0.879 | 0.912 | 0.915 | 0.915 |
| NLSY79 | 2 | par | 3507 | 0.894 | 0.041 | 0.021 | 0.398 | 0.066 | 0.790 | 0.853 | 0.902 | 0.937 | 0.919 |
| NLSY97 | 1 | test | 2839 | 0.663 | 0.122 | 0.024 | 0.374 | 0.044 | 0.514 | 0.612 | 0.655 | 0.702 | 0.763 |
| NLSY97 | 1 | par | 2616 | 0.656 | 0.084 | 0.025 | 0.247 | 0.044 | 0.539 | 0.619 | 0.639 | 0.737 | 0.691 |
| NLSY97 | 2 | test | 2942 | 0.731 | 0.091 | 0.023 | 0.345 | 0.047 | 0.582 | 0.689 | 0.727 | 0.787 | 0.798 |
| NLSY97 | 2 | par | 2682 | 0.735 | 0.095 | 0.024 | 0.368 | 0.049 | 0.597 | 0.683 | 0.738 | 0.782 | 0.808 |

### `nlsy_hazard.csv`

| study | sex | ages | person_years | people | rate | b | b_se | low | mid | high |
|---|---|---|---|---|---|---|---|---|---|---|
| NLSY79 | 1 | 23-37 | 23348 | 3705 | 0.164 | 0.305 | 0.030 | 0.115 | 0.154 | 0.207 |
| NLSY79 | 1 | 23-29 | 16438 | 3695 | 0.183 | 0.245 | 0.034 | 0.140 | 0.173 | 0.222 |
| NLSY79 | 1 | 30-37 | 6910 | 1651 | 0.120 | 0.515 | 0.060 | 0.056 | 0.107 | 0.171 |
| NLSY79 | 2 | 23-37 | 17731 | 2740 | 0.178 | 0.383 | 0.035 | 0.100 | 0.164 | 0.237 |
| NLSY79 | 2 | 23-29 | 12242 | 2738 | 0.207 | 0.414 | 0.039 | 0.117 | 0.183 | 0.281 |
| NLSY79 | 2 | 30-37 | 5489 | 1217 | 0.110 | 0.262 | 0.066 | 0.066 | 0.116 | 0.133 |
| NLSY97 | 1 | 23-37 | 23659 | 3485 | 0.102 | 0.402 | 0.029 | 0.062 | 0.092 | 0.144 |
| NLSY97 | 1 | 23-29 | 17104 | 3454 | 0.109 | 0.366 | 0.035 | 0.068 | 0.101 | 0.149 |
| NLSY97 | 1 | 30-37 | 6555 | 2085 | 0.084 | 0.528 | 0.051 | 0.044 | 0.069 | 0.131 |
| NLSY97 | 2 | 23-37 | 20729 | 2990 | 0.116 | 0.338 | 0.031 | 0.074 | 0.108 | 0.157 |
| NLSY97 | 2 | 23-29 | 14897 | 2964 | 0.129 | 0.332 | 0.035 | 0.083 | 0.120 | 0.174 |
| NLSY97 | 2 | 30-37 | 5832 | 1752 | 0.080 | 0.364 | 0.060 | 0.050 | 0.074 | 0.110 |

### `benchmarks.csv`

| item | value |
|---|---|
| cull bottom share giving S=0.048 | 0.019 |
| cull bottom share giving S=0.059 | 0.025 |
| cull bottom share giving S=0.098 | 0.044 |
| cull bottom share giving S=0.173 | 0.087 |
| S if only top 80% breed | 0.350 |
| S if only top 50% breed | 0.798 |
| S if only top 20% breed | 1.400 |
| S if only top 10% breed | 1.755 |
| S if only top 5% breed | 2.063 |
| S if only top 1% breed | 2.665 |
| dairy generations low | 7.667 |
| dairy generations high | 9.200 |
| dairy genetic gain per generation, SD low | 0.204 |
| dairy genetic gain per generation, SD high | 0.371 |
| dairy implied S per generation low | 0.679 |
| dairy implied S per generation high | 1.483 |

## Notes and caveats

# Marriage selection on SES: results and caveats

Selection differential S = mean SES z-score of people ever married by 40-44 minus everyone's (equals the univariate
Lande-Arnold gradient). Methods are in the docstrings of gradient_data.py, decompose.py, match_model.py, nlsy_premarital.py.

Run order: gradient_data.py YEAR... (rebuilds the combined CSVs; run once more with no years if years ran in parallel) ->
match_model.py -> decompose.py -> nlsy_extract.py 79|97 -> nlsy_premarital.py -> bottom_decile_data.py ->
benchmarks.py -> bottom_decile_chart.py, marriage_selection_chart.py

- **Volume vs steepness.** S rises mechanically when fewer people marry. The logit slope does not. For men's income all of
  the 1980-2024 rise is volume (slope 0.75 -> 0.72); for education about 58% volume, 42% steeper slope (0.15 -> 0.37).
- **1980 is the low point.** Income S was about 0.06 in 1950-1970, so the multiple from those years is ~2.8x, not 3.6x.
- **Income is current income at 40-44**, so marriage raising earnings (or men earning more once married) inflates its level.
  NLSY hazards use earnings from before the wedding: men's slope 0.31 -> 0.40 (difference about 2.3 SE).
- **The data cannot say who refused whom.** Choo-Siow net returns mix women's and men's preferences. "Women opt out" is
  one reading; men opting out or being unavailable (prison, disability) fits the same counts.
- **Fixed-bar test** (28% of men's decline) uses the median woman's income, itself affected by marriage and work.
- Education has six levels; ranks are mid-ranks for S and random tie-splits for deciles and quintiles.
- 1950 income/education come from sample-line persons, reweighted by household size. 1940 has no total income.
- Institutions included; dropping them, or the foreign-born, leaves the pattern (marriage_gradient.csv, samp column).
- Woman-side table uses current husbands; formerly married women have no husband observed.
- NLSY97 has no post-1997 immigrants and shows lower ever-married shares than the ACS.
- **Bottom-decile series.** Men in prisons, mental hospitals and barracks are included and are part of the poorest tenth's low
  rate, more so in 1950-1970. Without them it goes from 81% (1950) to 54% (2024). The poorest tenth is redefined each year.
- **1950 selection was not zero.** 91% of men 40-44 had married, and income S was 0.06, about a third of 2024's 0.17.
- **Benchmarks.** S = 0.17 is what strictly excluding the bottom ~9% of men would produce; 0.10, the bottom ~4%. Median
  strength of directional selection in wild populations is about 0.16 (Kingsolver et al. 2012, from Kingsolver et al. 2001;
  traits, species and fitness measures differ, and small samples bias that median upward). The dairy figure in benchmarks.csv
  rests on an assumed generation length and phenotypic SD.
- **Marriage is not reproduction.** S describes who marries. It is an evolutionary gradient only as far as marriage tracks
  children, and any genetic response would also be scaled down by heritability and by acting on one parent.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `load.py`

```python
"""Loader for the marriage-selection analysis: one tidy person file per survey year (census 1940-2000, ACS 2006-2024).

Columns: serial, pern, sex (1 man, 2 woman), age, w, never (never married), curmar, cohab (unmarried partner in the
household, householder couples only), inc (total personal income, NaN if not asked), edu (1-6), native, gq, sploc.
edu: 1 = 8th grade or less, 2 = 9th-12th without diploma (1940-80: grades 9-11), 3 = high school, 4 = some college or
associate, 5 = bachelor's (4 years), 6 = graduate (5+ years).
"""
from pathlib import Path
import duckdb, numpy as np, pandas as pd

D = Path(__file__).resolve().parent.parent / "us_public_data"
CENSUS = [1940, 1950, 1960, 1970, 1980, 1990, 2000]
ACS = [y for y in range(2006, 2025) if y != 2020]


def census(y):
    # INCTOT is sample-line only in 1950 (one person per dwelling, so PERWT is multiplied by the number of people
    # in the unit to undo the unequal chance of selection); 1940 asked wages only.
    q = f"""select SAMPLE*100000000::HUGEINT+SERIAL serial, PERNUM pern, SEX sex, AGE age, PERWT w, MARST=6 never,
      MARST in (1,2) curmar, RELATED=1114 cohab_p, RELATE relate, INCTOT inc, EDUC educ, BPL<100 native,
      GQ in (3,4) gq, SPLOC sploc,
      count(*) over (partition by SAMPLE,SERIAL) nper
      from read_parquet('{D}/ipums/usa_00006/YEAR={y}/*.parquet')"""
    d = duckdb.sql(f"select * from ({q}) where age between 15 and 79").df()
    d["inc"] = d.inc.astype(float).where(d.inc < 9999998)
    if y == 1940:
        d["inc"] = np.nan
    d["winc"] = d.w * (d.nper if y == 1950 else 1)
    e = d.educ
    d["edu"] = np.select([e <= 2, e <= 5, e == 6, e <= 9, e == 10, e == 11], [1, 2, 3, 4, 5, 6], np.nan)
    if y == 1950:
        d["edu"] = d.edu.where(d.inc.notna())  # education is sample-line only too
    has = d.groupby("serial").cohab_p.transform("max")
    d["cohab"] = has & (d.cohab_p | (d.relate == 1)) & ~d.curmar
    return d


def acs(y):
    cols = {r[0] for r in duckdb.sql(f"describe select * from read_parquet('{D}/acs_full/persons/year={y}/*.parquet')").fetchall()}
    rel = "RELSHIPP" if "RELSHIPP" in cols else ("RELP" if "RELP" in cols else "REL")
    i = lambda c: f"try_cast({c} as integer)"
    ps = f"{i('SPORDER')}" if "SPORDER" in cols else "row_number() over ()"
    nat = "NATIVITY" if "NATIVITY" in cols else "CIT"
    d = duckdb.sql(f"""select cast(SERIALNO as varchar) serial, {ps} pern, {i('SEX')} sex, {i('AGEP')} age,
      try_cast(PWGTP as double) w, {i('MAR')} mar, {i(rel)} rel, try_cast(PINCP as double) inc, {i('SCHL')} s,
      {i(nat)} nat from read_parquet('{D}/acs_full/persons/year={y}/*.parquet')
      where {i('AGEP')} between 15 and 79""").df()
    d["never"], d["curmar"] = d.mar == 5, d.mar == 1
    # relationship codes: householder, spouse, unmarried partner, group quarters
    if rel == "RELSHIPP":
        H, S, P, G = [20], [21, 23], [22, 24], [37, 38]
    elif y >= 2008:  # 0-17 codes from 2008 on, even where the 2008 file still calls the column REL
        H, S, P, G = [0], [1], [13], [16, 17]
    else:
        H, S, P, G = [0], [1], [10], [13, 14]
    d["is_h"], d["is_s"] = d.rel.isin(H), d.rel.isin(S)
    d["gq"] = d.rel.isin(G)
    p = d.rel.isin(P)
    d["cohab"] = p.groupby(d.serial).transform("max") & (p | d.is_h) & ~d.curmar
    s = d.s
    cut = [8 + 3, 15, 17, 20, 21, 24] if y >= 2008 else [4, 8, 9, 12, 13, 16]
    d["edu"] = np.select([s <= c for c in cut], [1, 2, 3, 4, 5, 6], np.nan)
    d["native"] = d.nat == 1 if nat == "NATIVITY" else d.nat <= 3
    d["winc"] = d.w
    return d


def load(y):
    return census(y) if y <= 2000 else acs(y)


def midrank(d, col, w):
    """Weighted mid-rank (0-1) of col within single year of age x sex; ties share a rank."""
    g = d.groupby(["sex", "age", col], observed=True)[w].sum().rename("m").reset_index().sort_values(["sex", "age", col])
    c = g.groupby(["sex", "age"]).m
    g["r"] = (c.cumsum() - g.m / 2) / c.transform("sum")
    return d[["sex", "age", col]].merge(g, on=["sex", "age", col], how="left").r.to_numpy()


def splitrank(d, col, w, rng):
    """Like midrank but ties are broken at random, so quantile groups are exactly equal-sized."""
    t = pd.DataFrame({"sex": d.sex.to_numpy(), "age": d.age.to_numpy(), "v": d[col].to_numpy(), "w": d[w].to_numpy(),
                      "u": rng.random(len(d))}).sort_values(["sex", "age", "v", "u"])
    c = t.groupby(["sex", "age"]).w
    t["r"] = (c.cumsum() - t.w / 2) / c.transform("sum")
    return t.r.sort_index().to_numpy()
```

### `gradient_data.py`

```python
"""Selection gradient for marriage on SES, by birth cohort. Run:
  uv run --no-project --with duckdb,pandas,numpy,scipy python gradient_data.py YEAR [YEAR ...]   (parts/, one per year)

For each year, sex, five-year age band and SES trait (total personal income rank; education rank), with rank z-scored
as a normal score inside single year of age x sex:
  p      share ever married
  S      selection differential = mean z of the ever-married minus mean z of everyone (equals the univariate
         Lande-Arnold gradient, because z has unit variance and relative fitness = married / share married)
  Smax   the S you would get if the same number married but strictly from the top of the SES order down
  rho    S / Smax: how much of the available selection is used
  b      logit slope of ever-married on z: does not move just because fewer people marry
Plus ever-married / currently partnered shares by SES decile (ties broken at random), and the woman-side table:
women by own education quintile x husband's income (or education) quintile among ALL men of his age, or never married.
"""
import sys
from pathlib import Path
import numpy as np, pandas as pd
from scipy.special import ndtri
from load import load, midrank, splitrank

OUT = Path(__file__).resolve().parent / "parts"
OUT.mkdir(exist_ok=True)
BANDS = [(25, 29), (30, 34), (35, 39), (40, 44), (45, 49)]


def logit(z, y, w):
    X = np.column_stack([np.ones_like(z), z]); b = np.zeros(2)
    for _ in range(30):
        p = 1 / (1 + np.exp(-X @ b)); g = X.T @ (w * (y - p)); H = (X * (w * p * (1 - p))[:, None]).T @ X
        step = np.linalg.solve(H, g); b += step
        if abs(step).max() < 1e-9: break
    n_eff = w.sum() ** 2 / (w ** 2).sum()
    return b[1], np.sqrt(np.linalg.inv(H)[1, 1] * w.sum() / n_eff)


def stats(z, y, w):
    z = (z - np.average(z, weights=w)); z /= np.sqrt(np.average(z ** 2, weights=w))
    p = np.average(y, weights=w); S = np.average(z, weights=w * y)
    o = np.argsort(-z, kind="stable"); c = np.cumsum(w[o]); k = c <= p * c[-1]
    Smax = np.average(z[o][k], weights=w[o][k])
    e = (y / p) * (z - S); n_eff = w.sum() ** 2 / (w ** 2).sum()
    se = np.sqrt(np.average(e ** 2, weights=w) / n_eff)
    b, bse = logit(z, y.astype(float), w)
    return dict(p=p, S=S, S_se=se, Smax=Smax, rho=S / Smax, b=b, b_se=bse, n=len(z))


for y in map(int, sys.argv[1:]):
    rng = np.random.default_rng(y)
    d = load(y); G, Q = [], []
    d["part"] = d.curmar | d.cohab
    if y >= 1950: d["never"] = d.never.astype(bool)
    for trait in ("inc", "edu"):
        s = d[d[trait].notna()].reset_index(drop=True)
        if s.empty: continue
        wt = "winc" if y == 1950 else "w"
        s["z"] = ndtri(np.clip(midrank(s, trait, wt), 1e-5, 1 - 1e-5)); s["r"] = splitrank(s, trait, wt, rng)
        for a, b in BANDS:
            for sex in (1, 2):
                k = s[s.age.between(a, b) & (s.sex == sex)]
                for samp, m in (("all", slice(None)), ("native", k.native), ("nogq", ~k.gq)):
                    j = k[m] if samp != "all" else k
                    G.append(dict(year=y, sex=sex, a=a, trait=trait, samp=samp, fit="ever", **stats(j.z.to_numpy(), (~j.never).to_numpy(), j[wt].to_numpy())))
                G.append(dict(year=y, sex=sex, a=a, trait=trait, samp="all", fit="partnered", **stats(k.z.to_numpy(), k.part.to_numpy(), k[wt].to_numpy())))
                dec = np.minimum((k.r * 10).astype(int), 9)
                for q, j in k.groupby(dec):
                    ww = j[wt]
                    Q.append(dict(year=y, sex=sex, a=a, trait=trait, dec=q + 1, n=len(j), ever=np.average(~j.never, weights=ww),
                                  cur=np.average(j.curmar, weights=ww), part=np.average(j.part, weights=ww), inc_med=j.inc.median()))
        d[f"r_{trait}"] = pd.Series(s.r.to_numpy(), index=d.index[d[trait].notna()])
    pd.DataFrame(G).to_csv(OUT / f"grad_{y}.csv", index=False)
    pd.DataFrame(Q).to_csv(OUT / f"dec_{y}.csv", index=False)

    # woman-side table (needs both spouses' traits, so not 1940/1950)
    if y >= 1960:
        men = d[(d.sex == 1) & d.curmar]; wom = d[(d.sex == 2) & d.age.between(35, 44)].copy()
        if y <= 2000:
            h = men[["serial", "pern", "r_inc", "r_edu"]].rename(columns={"pern": "sploc", "r_inc": "h_inc", "r_edu": "h_edu"})
            wom = wom.merge(h, on=["serial", "sploc"], how="left")
        else:
            h = men[men.is_h | men.is_s].drop_duplicates("serial")[["serial", "r_inc", "r_edu"]].rename(columns={"r_inc": "h_inc", "r_edu": "h_edu"})
            wom = wom.merge(h, on="serial", how="left")
            wom.loc[~(wom.curmar & (wom.is_h | wom.is_s)), ["h_inc", "h_edu"]] = np.nan
        wom["wq"] = np.minimum((wom.r_edu * 5).astype(int), 4) + 1
        T = []
        for ht in ("h_inc", "h_edu"):
            lab = np.where(wom.never, "never", np.where(wom[ht].notna(), "q" + (np.minimum((wom[ht].fillna(0) * 5).astype(int), 4) + 1).astype(str),
                           np.where(wom.curmar, "married_unlinked", "formerly")))
            t = wom.groupby(["wq", lab]).w.agg(["sum", "size"]).reset_index().set_axis(["wq", "state", "w", "n"], axis=1)
            T.append(t.assign(year=y, htrait=ht))
        pd.concat(T).to_csv(OUT / f"match_{y}.csv", index=False)
    print(y, "done", flush=True)

# always rebuild the combined tables from whatever years are in parts/
for stem, name in (("grad", "marriage_gradient"), ("dec", "marriage_by_decile")):
    pd.concat(map(pd.read_csv, sorted(OUT.glob(f"{stem}_*.csv")))).to_csv(OUT.parent / f"{name}.csv", index=False)
```

### `match_model.py`

```python
"""Matching with an opt-out (Choo & Siow 2006), read from the woman's side. Uses parts/match_YEAR.csv.

Women 35-44, by own education quintile (ranked in single year of age). Each woman is never married, married to a husband
in income (or education) quintile h among ALL men his age, or other (formerly married / spouse absent). Every male
quintile holds 20% of men by construction, so ln(married to h / never married) = ln(mu_hj / mu_0j) is the Choo-Siow
net return to a type-j woman from marrying an h-man rather than staying single, up to supply. Its change over time by h
says WHICH men women stopped marrying. Outputs match_logodds.csv.
"""
import glob
import numpy as np, pandas as pd
m = pd.concat(map(pd.read_csv, sorted(glob.glob("parts/match_*.csv"))))
allw = m.groupby(["year", "htrait", "state"]).w.sum().reset_index().assign(wq=0)
m = pd.concat([m, allw])
t = m.pivot_table(index=["htrait", "wq", "year"], columns="state", values="w", aggfunc="sum")
sh = t.div(t.sum(axis=1), axis=0)
lo = np.log(sh[[f"q{i}" for i in range(1, 6)]].div(sh["never"], axis=0)).add_prefix("lo_")
out = sh.join(lo).reset_index(); out.to_csv("match_logodds.csv", index=False)
if __name__ == "__main__":
    pd.set_option("display.width", 220)
    for h in ("h_inc", "h_edu"):
        print(h); print(out[(out.htrait == h) & out.year.isin([1960, 1970, 1980, 1990, 2000, 2010, 2024])].round(3).to_string(index=False))
```

### `decompose.py`

```python
"""Split the rise in S (men's income) into 'fewer men marry' vs 'marriage is more tied to income'.

Logit model P(ever married | z) = L(a + b z), z ~ N(0,1), fitted to each year's (p, b). Counterfactual S from moving p
with b held fixed and vice versa, averaged over both orders (Shapley). Also the shift-share test of fixed standards:
take 1980's ever-married rate by men's income relative to the median woman's income (then by relative-to-median-man
income) and apply it to 2024's men; if women's bar were a fixed multiple of their own income this reproduces 2024.
"""
import numpy as np, pandas as pd
from scipy.optimize import brentq
from load import load
z = np.linspace(-5, 5, 2001); f = np.exp(-z ** 2 / 2); f /= f.sum()
L = lambda x: 1 / (1 + np.exp(-x))
def S(p, b):
    a = brentq(lambda a: (L(a + b * z) * f).sum() - p, -15, 15); return (z * L(a + b * z) * f).sum() / p
g = pd.read_csv("marriage_gradient.csv"); g = g[(g.a == 40) & (g.samp == "all") & (g.fit == "ever")]
R = []
for t in ("inc", "edu"):
    for s in (1, 2):
        k = g[(g.trait == t) & (g.sex == s)].set_index("year")
        for y0, y1 in ((1980, 2024), (1980, 2000), (2000, 2024)):
            p0, b0, p1, b1 = *k.loc[y0, ["p", "b"]], *k.loc[y1, ["p", "b"]]
            s00, s10, s01, s11 = S(p0, b0), S(p1, b0), S(p0, b1), S(p1, b1)
            R.append(dict(trait=t, sex=s, y0=y0, y1=y1, S0=k.S[y0], S1=k.S[y1], model0=s00, model1=s11, only_fewer_marry=s10, only_steeper=s01,
                          from_fewer=(s10 - s00 + s11 - s01) / 2, from_steeper=(s01 - s00 + s11 - s10) / 2))
R = pd.DataFrame(R); R.to_csv("decomposition.csv", index=False); print(R.round(3).to_string(index=False))
def band(y):
    d = load(y); d = d[d.age.between(40, 44) & d.inc.notna()]
    m, w = d[d.sex == 1], d[d.sex == 2]
    med = lambda k: np.interp(.5, (k.sort_values("inc").w.cumsum() / k.w.sum()), np.sort(k.inc))
    return m, med(w), med(m)
m0, w0, h0 = band(1980); m1, w1, h1 = band(2024)
print("median man / median woman income:", h0 / w0, h1 / w1)
for nm, d0, d1 in (("vs median woman", w0, w1), ("vs median man", h0, h1)):
    e = np.quantile(m0.inc / d0, np.linspace(0, 1, 41)); e = np.unique(e); e[0], e[-1] = -np.inf, np.inf
    b0, b1 = pd.cut(m0.inc / d0, e, labels=False), pd.cut(m1.inc / d1, e, labels=False)
    r = (~m0.never * m0.w).groupby(b0).sum() / m0.w.groupby(b0).sum()
    print(nm, "1980 actual", round(np.average(~m0.never, weights=m0.w), 3), "2024 men at 1980 rates", round(np.average(b1.map(r), weights=m1.w), 3), "2024 actual", round(np.average(~m1.never, weights=m1.w), 3))
```

### `nlsy_extract.py`

```python
"""Pull the pre-marriage SES columns from the full NLSY79 or NLSY97 zip. Run: uv run --no-project --with pandas,pyarrow python nlsy_extract.py 79|97
Writes us_public_data/nlsy/nlsy{79,97}_premarital_extract.parquet, columns named TAG|YEAR."""
import re, subprocess, sys
from pathlib import Path
import pandas as pd, pyarrow as pa, pyarrow.csv as pc
N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"
W = {"79": (r"CASEID|SAMPLE_ID|SAMPLE_SEX|SAMPLE_RACE|SAMPWEIGHT|Q1-3_A~Y|AFQT-3|TNFI_TRUNC|HGC-MOTHER|HGC-FATHER|MARSTAT-KEY|Q13-5_TRUNC|Q13-5_TRUNC_REVISED|YRBG1M|CURDATE~Y", "nlsy79_all_1979-2022"),
     "97": (r"PUBID|KEY!SEX|KEY!BDATE_Y|KEY!RACE_ETHNICITY|CV_SAMPLE_TYPE|SAMPLING_WEIGHT_CC|ASVAB_MATH_VERBAL_SCORE_PCT|CV_INCOME_GROSS_YR|CV_MARSTAT_COLLAPSED|YINC-1400|YINC-1700|YINC-1800|CV_INTERVIEW_DATE[~_]Y", "nlsy97_all_1997-2023")}
pat, stem = W[sys.argv[1]]
cdb = subprocess.run(["unzip", "-p", str(N / f"{stem}.zip"), f"{stem}.cdb"], capture_output=True).stdout.decode("latin-1")
meta = {}
for l in cdb.splitlines():
    m = re.match(r"^([A-Z])(\d{5})\.(\d{2})\s+\[(\S+)\]\s+Survey Year: (\S+)", l)
    if m and re.fullmatch(pat, m[4]):
        meta.setdefault((m[4], m[5]), m[1] + m[2] + m[3])
cols = {v: f"{t}|{y}" for (t, y), v in meta.items()}
print(len(cols), "columns", flush=True)
src = subprocess.Popen(["unzip", "-p", str(N / f"{stem}.zip"), f"{stem}.csv"], stdout=subprocess.PIPE).stdout
df = pc.read_csv(src, read_options=pc.ReadOptions(block_size=256 << 20), convert_options=pc.ConvertOptions(
    include_columns=list(cols), column_types={c: pa.float64() for c in cols})).to_pandas().rename(columns=cols)
df.to_parquet(N / f"nlsy{sys.argv[1]}_premarital_extract.parquet", index=False); print(df.shape)
```

### `nlsy_premarital.py`

```python
"""Does the SES gradient hold with SES measured BEFORE marriage, and did it steepen? NLSY79 (born 1957-64) vs NLSY97 (born 1980-84).

Test 1: youth test score (AFQT / ASVAB math-verbal percentile) and parents' income in the first interview, against ever
  married by the last interview at age 38+. Normal-score ranks within birth year x sex, weighted.
Test 2: discrete-time hazard. Never-married people aged 23-37 at interview year t, ranked by earnings in calendar year
  t-1 among never-married people of the same sex, age and cohort (zeros kept); outcome = married by the end of t+2.
  Logit with single-year age dummies, SEs clustered by person. Earnings come before the wedding, so the marriage wage
  premium cannot create the gradient (anticipation still can).
Limits: NLSY79 earnings are top-coded, both by rank so it hardly matters; NLSY79 uses wages only from 1982 on.
"""
from pathlib import Path
import numpy as np, pandas as pd
from scipy.special import ndtri
N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"

def tidy79():
    d = pd.read_parquet(N / "nlsy79_premarital_extract.parquet"); d = d.where(d >= 0)
    b = 1900 + d["Q1-3_A~Y|1979"]; ym = d["YRBG1M|XRND"]
    ym = ym.where(ym > 1900); P, st = [], {}
    for y in [*range(1982, 1995), *range(1996, 2024, 2)]:
        c = f"MARSTAT-KEY|{y}"
        if c in d: st[y] = d[c]
        e = d.get(f"Q13-5_TRUNC_REVISED|{y}", d.get(f"Q13-5_TRUNC|{y}"))
        if e is not None and y in st: P.append(pd.DataFrame(dict(id=d["CASEID|1979"], t=y, earn=e, ms=st[y])))
    base = pd.DataFrame(dict(id=d["CASEID|1979"], sex=d["SAMPLE_SEX|1979"], by=b, w=d["SAMPWEIGHT|1979"], test=d["AFQT-3|1981"], par=d["TNFI_TRUNC|1979"], ym=ym))
    return base, pd.concat(P), {1: "never code"}

def tidy97():
    d = pd.read_parquet(N / "nlsy97_premarital_extract.parquet"); d = d.where(d >= 0)
    P = []
    for y in [*range(1998, 2012), *range(2013, 2024, 2)]:
        c = f"CV_MARSTAT_COLLAPSED|{y}"
        if c not in d: print("no", c); continue
        e = d[f"YINC-1700|{y}"].fillna(d[f"YINC-1800|{y}"].map({1: 2500, 2: 7500, 3: 17500, 4: 37500, 5: 75000, 6: 175000, 7: 300000}))
        e = e.where(d.get(f"YINC-1400|{y}") != 0, 0)
        P.append(pd.DataFrame(dict(id=d["PUBID|1997"], t=y, earn=e, ms=d[c])))
    base = pd.DataFrame(dict(id=d["PUBID|1997"], sex=d["KEY!SEX|1997"], by=d["KEY!BDATE_Y|1997"], w=d["SAMPLING_WEIGHT_CC|1997"], test=d["ASVAB_MATH_VERBAL_SCORE_PCT|XRND"], par=d["CV_INCOME_GROSS_YR|1997"], ym=np.nan))
    return base, pd.concat(P), None

def nz(d, col, by):
    t = d[[*by, col, "w"]].copy(); t["i"] = np.arange(len(t))
    g = t.groupby([*by, col]).w.sum().rename("m").reset_index().sort_values([*by, col]); c = g.groupby(by).m
    g["r"] = (c.cumsum() - g.m / 2) / c.transform("sum")
    return ndtri(np.clip(t.merge(g, on=[*by, col], how="left").sort_values("i").r.to_numpy(), 1e-4, 1 - 1e-4))

def clogit(X, y, w, cl):
    b = np.zeros(X.shape[1]); w = w / w.mean()
    for _ in range(40):
        p = 1 / (1 + np.exp(-X @ b)); H = (X * (w * p * (1 - p))[:, None]).T @ X; s = np.linalg.solve(H, X.T @ (w * (y - p))); b += s
        if abs(s).max() < 1e-9: break
    U = pd.DataFrame(X * (w * (y - p))[:, None]).groupby(np.asarray(cl)).sum().to_numpy(); Hi = np.linalg.inv(H)
    return b[0], np.sqrt((Hi @ (U.T @ U) @ Hi)[0, 0])

R, HZ = [], []
for nm, (b, p, _) in (("NLSY79", tidy79()), ("NLSY97", tidy97())):
    p = p.merge(b, on="id"); p["age"] = p.t - p.by
    never = 0                      # both studies: MARSTAT-KEY / MARSTAT_COLLAPSED 0 = never married
    p = p[p.ms.notna() & (p.w > 0)].sort_values(["id", "t"]); print(nm, p.ms.value_counts().to_dict())
    p["ever"] = (p.ms != never) | ((p.ym <= p.t) if nm == "NLSY79" else False); p["ever"] = p.groupby("id").ever.cummax()
    last = p[p.age.between(38, 44)].groupby("id").tail(1)
    first = p[p.ever].groupby("id").t.min(); lastt = p.groupby("id").t.max()
    for s in (1, 2):
        for c in ("test", "par"):
            k = last[(last.sex == s) & last[c].notna()].copy(); z = nz(k, c, ["by"]); w = k.w.to_numpy(); y = k.ever.to_numpy().astype(float)
            z = (z - np.average(z, weights=w)); z /= np.sqrt(np.average(z ** 2, weights=w)); pr = np.average(y, weights=w); S = np.average(z, weights=w * y)
            neff = w.sum() ** 2 / (w ** 2).sum(); se = np.sqrt(np.average(((y / pr) * (z - S)) ** 2, weights=w) / neff)
            bb, bs = clogit(np.column_stack([z, np.ones(len(z))]), y, w, k.id)
            q = pd.Series(y * w).groupby(np.clip((pd.Series(z).rank(pct=True) * 5).astype(int), 0, 4).to_numpy()).sum() / pd.Series(w).groupby(np.clip((pd.Series(z).rank(pct=True) * 5).astype(int), 0, 4).to_numpy()).sum()
            R.append(dict(study=nm, sex=s, trait=c, n=len(k), p=pr, S=S, S_se=se, b=bb, b_se=bs, **{f"q{i+1}": v for i, v in q.items()}))
        h = p[(p.sex == s) & ~p.ever & p.age.between(23, 37) & p.earn.notna()].copy()
        h["m"] = h.id.map(first); h["last"] = h.id.map(lastt)
        h["y"] = (h.m <= h.t + 2).astype(float); h = h[(h.y == 1) | (h["last"] >= h.t + 2)]
        h["z"] = nz(h, "earn", ["age"])
        for a0, a1 in ((23, 37), (23, 29), (30, 37)):
            k = h[h.age.between(a0, a1)]; A = pd.get_dummies(k.age).to_numpy(float)
            bb, bs = clogit(np.column_stack([k.z, A]), k.y.to_numpy(), k.w.to_numpy(), k.id)
            q = np.clip((k.z.rank(pct=True) * 3).astype(int), 0, 2); r = (k.y * k.w).groupby(q).sum() / k.w.groupby(q).sum()
            HZ.append(dict(study=nm, sex=s, ages=f"{a0}-{a1}", person_years=len(k), people=k.id.nunique(), rate=np.average(k.y, weights=k.w), b=bb, b_se=bs, low=r[0], mid=r[1], high=r[2]))
R, HZ = pd.DataFrame(R), pd.DataFrame(HZ); R.to_csv("nlsy_youth_ses.csv", index=False); HZ.to_csv("nlsy_hazard.csv", index=False)
pd.set_option("display.width", 220); print(R.round(3).to_string(index=False)); print(HZ.round(3).to_string(index=False))
```

### `bottom_decile_data.py`

```python
"""Share of US men aged 40-44 who have ever married, by income decile, 1950-2024.

Run: uv run --no-project --with duckdb,pandas python bottom_decile_data.py   -> bottom_decile.csv
Men are ranked on total personal income within single year of age and survey year, so the bottom tenth is always the
poorest 10% of same-age men. Income ties (mostly zeros) straddling a decile edge are split proportionally, i.e. the
expected value of breaking ties at random. Computed for all men and for men outside group quarters (prisons, mental
hospitals, barracks etc.), re-ranked. 95% intervals use Kish's effective sample size.
Sources: decennial census 1950-2000 (IPUMS), ACS 1-year 2006-2024 (no 2020). In 1950 income was asked of one
sample-line person per household, so weights are multiplied by household size.
"""
from pathlib import Path
import duckdb, numpy as np, pandas as pd
H = Path(__file__).resolve().parent; D = H.parent / "us_public_data"
def src(y):
    if y <= 2000:
        p = f"read_parquet('{D}/ipums/usa_00006/YEAR={y}/*.parquet')"
        if y == 1950: p = f"(select *, count(*) over (partition by SAMPLE,SERIAL) n from {p})"
        return f"""select AGE a, PERWT{'*n' if y == 1950 else ''} w, INCTOT i, MARST<>6 e, GQ in (3,4) gq from {p}
                   where SEX=1 and AGE between 40 and 44 and INCTOT<9999998"""
    cols = {r[0] for r in duckdb.sql(f"describe select * from read_parquet('{D}/acs_full/persons/year={y}/*.parquet')").fetchall()}
    rel = next(c for c in ("RELSHIPP", "RELP", "REL") if c in cols)  # codes follow the year, not the column name
    codes = "37,38" if rel == "RELSHIPP" else "16,17" if y >= 2008 else "13,14"
    return f"""select try_cast(AGEP as int) a, try_cast(PWGTP as double) w, try_cast(PINCP as double) i, try_cast(MAR as int)<>5 e,
        try_cast({rel} as int) in ({codes}) gq from read_parquet('{D}/acs_full/persons/year={y}/*.parquet')
        where try_cast(SEX as int)=1 and try_cast(AGEP as int) between 40 and 44"""
R = []
for y in [1950, 1960, 1970, 1980, 1990, 2000] + [y for y in range(2006, 2025) if y != 2020]:
    duckdb.sql(f"create or replace temp table t as {src(y)}")
    for samp, wh in (("all", "true"), ("household", "not gq")):
        g = duckdb.sql(f"""with g as (select a,i,sum(w) m,sum(w*e::int) e,sum(w*w) w2 from t where {wh} group by 1,2)
            select *, sum(m) over (partition by a order by i)/sum(m) over (partition by a) hi, m/sum(m) over (partition by a) s from g""").df()
        for dec in range(1, 11):
            lo, hi = (dec - 1) / 10, dec / 10
            f = ((np.minimum(g.hi, hi) - np.maximum(g.hi - g.s, lo)).clip(lower=0) / g.s)
            W = (f * g.m).sum(); p = (f * g.e).sum() / W; se = np.sqrt(p * (1 - p) * (f * g.w2).sum() / W ** 2)
            R.append(dict(year=y, men=samp, decile=dec, ever_married=p, lo=p - 1.96 * se, hi=p + 1.96 * se))
R = pd.DataFrame(R); R.to_csv(H / "bottom_decile.csv", index=False)
print(R.pivot(index="year", columns=["men", "decile"], values="ever_married").round(3).to_string()); print(R[(R.year == 1950)].round(3).to_string())
```

### `benchmarks.py`

```python
"""Benchmarks for the size of S. Run: uv run --no-project --with scipy,numpy,pandas python benchmarks.py -> benchmarks.csv

1. Cull equivalent: if only the lowest-ranked share c of a normal trait were excluded, S = pdf(cut) / (1 - c). Solve for c.
2. Breeding: strict selection of the top share p gives S = i(p) (standard selection intensity).
3. Dairy: US Holstein milk per lactation rose from 12,949 lb (cows born 1957) to 26,331 lb (born 2003), about 55% of it
   genetic (University of Kentucky extension). ASSUMED, not sourced: 5-6 years per generation and a phenotypic SD of 20%
   of the mean at the start or at the midpoint. Heritability 0.25-0.30 (USDA evaluation values). The implied S is what
   selecting parents on their own records would need: S = gain per generation in SD / heritability.
"""
import numpy as np, pandas as pd
from scipy.stats import norm
from scipy.optimize import brentq
S = lambda p: norm.pdf(norm.ppf(1 - p)) / p
R = [dict(item=f"cull bottom share giving S={s}", value=1 - brentq(lambda p: S(p) - s, .3, .9999)) for s in (.048, .059, .098, .173)]
R += [dict(item=f"S if only top {p:.0%} breed", value=S(p)) for p in (.8, .5, .2, .1, .05, .01)]
g = .55 * (26331 - 12949); v = []
for L in (5, 6):
    for sd in (.2 * 12949, .2 * (12949 + 26331) / 2):
        for h in (.25, .30): v.append((46 / L, g / (46 / L) / sd, g / (46 / L) / sd / h))
v = np.array(v)
for i, n in enumerate(("dairy generations", "dairy genetic gain per generation, SD", "dairy implied S per generation")):
    R += [dict(item=n + " low", value=v[:, i].min()), dict(item=n + " high", value=v[:, i].max())]
pd.DataFrame(R).round(4).to_csv("benchmarks.csv", index=False); print(pd.DataFrame(R).round(3).to_string())
```

### `bottom_decile_chart.py`

```python
"""Time series: share of US men 40-44 ever married, poorest / middle / richest tenth by income, 1950-2024.

Run: uv run --with matplotlib,pillow,fonttools,pandas python bottom_decile_chart.py   (data: bottom_decile_data.py)
Decades are census points joined by straight lines; 2006-2024 is annual ACS (no 2020 file).
"""
import subprocess, sys
from pathlib import Path
import matplotlib; matplotlib.use("Agg")
import matplotlib.pyplot as plt, pandas as pd
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb
H = Path(__file__).resolve().parent; NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"; NAME = "poorest_men_ever_married"
pb.apply()
d = pd.read_csv(H / "bottom_decile.csv"); d = d[d.men == "all"]
fig = plt.figure(figsize=(10.5, 7.2)); ax = fig.add_axes([.075, .2, .75, .59])
for dec, c, lab in ((10, pb.NAVY, "Richest tenth"), (5, pb.GRAYS[0], "Just below the\nmedian"), (1, pb.RED, "Poorest tenth")):
    t = d[d.decile == dec].set_index("year"); v = t.ever_married * 100
    ax.fill_between(t.index, t.lo * 100, t.hi * 100, color=c, alpha=.14, lw=0)
    ax.plot(v.index, v, color=c, lw=2.6)
    k = [1950, 1960, 1970, 1980, 1990, 2000, 2024]; ax.plot(k, v[k], "o", ms=7, color=c, mec=pb.SURFACE, mew=1.3)
    for y in (1950, 1980, 2000): ax.annotate(f"{v[y]:.0f}%", (y, v[y]), (0, 9 if dec == 10 else -20), textcoords="offset points", ha="center", fontsize=12, fontweight="bold")
    ax.annotate(f"{v[2024]:.0f}%", (2024, v[2024]), (10, 0), textcoords="offset points", va="center", fontsize=14, fontweight="bold")
    ax.annotate(lab, (2024, v[2024]), (50, 0), textcoords="offset points", va="center", fontsize=11.5, color=pb.INK2)
p = d.pivot(index="year", columns="decile", values="ever_married") * 100
assert round(p[1][1950]) == 77 and round(p[1][2024]) == 50
ax.set(xlim=(1947, 2025), ylim=(40, 104)); ax.set_yticks(range(40, 101, 20)); ax.set_yticklabels([f"{x}%" for x in range(40, 101, 20)])
T = [1950, 1960, 1970, 1980, 1990, 2000, 2010, 2024]
ax.set_xticks(T); ax.set_xticklabels([f"{y}\nborn\n{y-44}–{str(y-40)[2:]}" for y in T]); ax.tick_params(labelsize=10.5)
fig.text(.035, .93, "Half of the poorest men now reach their 40s never married", fontsize=20.5, fontweight="bold")
fig.text(.035, .85, f"US men aged 40–44 who have ever married, by income rank among men the same age. In 1950 about a quarter\nof the poorest tenth had never married. The gap between richest and poorest tenths has nearly doubled, from {p[10][1950]-p[1][1950]:.0f} points to {p[10][2024]-p[1][2024]:.0f}.", fontsize=12, color=pb.INK2, linespacing=1.35)
fig.text(.035, .025, "Source: decennial census 1950–2000 and American Community Survey 2006–2024 (IPUMS, Census Bureau). Vertical axis starts at 40%.\n"
         "Income is current personal income, and marriage itself can raise men's earnings. Shading: 95% interval. Includes men in institutions;\n"
         "without them the poorest tenth goes from 81% to 54%.", fontsize=9, color=pb.MUTED, linespacing=1.45)
out, wm = NOTES / "Unwatermarked graphs" / f"{NAME}.png", NOTES / f"{NAME}_wm.png"
fig.savefig(out, dpi=190); subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(out), str(wm)], check=True)
```

### `marriage_selection_chart.py`

```python
"""Summary chart: who drops out of marriage, and how strong selection on SES has become (ages 40-44, US).

Run: uv run --with matplotlib,pillow,fonttools,pandas python marriage_selection_chart.py
A: ever-married share by men's own income decile, 1980 census vs 2024 ACS. B: selection differential S for men, 1950/
1940-2024 (see gradient_data.py). C: never-married share of women 35-44 by their own education quintile (match_model.py).
"""
import subprocess, sys
from pathlib import Path
import matplotlib; matplotlib.use("Agg")
import matplotlib.pyplot as plt, pandas as pd
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb
H = Path(__file__).resolve().parent
pb.apply()
q = pd.read_csv(H / "bottom_decile.csv"); q = q[q.men == "all"].pivot(index="decile", columns="year", values="ever_married") * 100
g = pd.read_csv(H / "marriage_gradient.csv"); g = g[(g.a == 40) & (g.sex == 1) & (g.samp == "all") & (g.fit == "ever")].pivot(index="year", columns="trait", values="S").sort_index()
m = pd.read_csv(H / "match_logodds.csv"); m = m[(m.htrait == "h_inc") & (m.wq > 0)].pivot(index="wq", columns="year", values="never") * 100
fig = plt.figure(figsize=(14, 7.2)); ax = [fig.add_axes([x, .19, .26, .5]) for x in (.045, .375, .7)]
for y, c in ((1980, pb.NAVY), (2024, pb.RED)):
    ax[0].plot(q.index, q[y], color=c, marker="o", ms=7, mec=pb.SURFACE, mew=1.3)
    ax[2].plot(m.index, m[y], color=c, marker="o", ms=7, mec=pb.SURFACE, mew=1.3)
    for d in (1, 5, 10): ax[0].annotate(f"{q[y][d]:.0f}%", (d, q[y][d]), (-4 if (y, d) == (1980, 1) else 12 if (y, d) == (2024, 5) else 0, 9 if (y, d) in ((1980, 5), (1980, 10)) else -20), textcoords="offset points", ha="center", fontweight="bold", fontsize=11.5)
    for d in (1, 3, 5): ax[2].annotate(f"{m[y][d]:.0f}%", (d, m[y][d]), (0, 9 if y == 2024 else -19), textcoords="offset points", ha="center", fontweight="bold", fontsize=11.5)
ax[0].text(5.6, 91, "1980 (born 1936–40)", fontsize=11, color=pb.INK2); ax[0].text(6.2, 70.5, "2024 (born 1980–84)", fontsize=11, color=pb.INK2)
ax[2].text(2.1, 31.5, "2024", fontsize=11, color=pb.INK2); ax[2].text(3.4, 6.7, "1980", fontsize=11, color=pb.INK2)
ax[0].set(ylim=(40, 104), xticks=[1, 5, 10]); ax[0].set_xticklabels(["Lowest\n10%", "Just below\nmedian", "Highest\n10%"])
ax[0].set_yticks(range(40, 101, 20)); ax[0].set_yticklabels([f"{v}%" for v in range(40, 101, 20)])
ax[2].set(ylim=(0, 40), xticks=[1, 3, 5]); ax[2].set_xticklabels(["Least educated\nfifth", "Middle\nfifth", "Most educated\nfifth"])
ax[2].set_yticks(range(0, 41, 10)); ax[2].set_yticklabels([f"{v}%" for v in range(0, 41, 10)])
for t, c, lab, dy in (("inc", pb.RED, "Income", 9), ("edu", pb.GRAYS[0], "Education", 9)):
    s = g[t].dropna(); ax[1].plot(s.index, s, color=c, lw=2.4)
    for y in (1980, 2024):
        ax[1].plot(y, s[y], "o", ms=7, color=c, mec=pb.SURFACE, mew=1.3); ax[1].annotate(f"{s[y]:.2f}", (y, s[y]), (-3, dy if y == 2024 or t == "edu" else -20), textcoords="offset points", ha="center", fontweight="bold", fontsize=11.5)
ax[1].text(1988, .112, "Men's income", ha="center", fontsize=11, color=pb.INK2); ax[1].text(2015, .015, "Men's education", ha="center", fontsize=11, color=pb.INK2)
ax[1].set(ylim=(0, .2), xlim=(1938, 2028), xticks=[1940, 1960, 1980, 2000, 2024], yticks=[0, .05, .1, .15, .2])
for a, t, s in zip(ax, ("A  Men ever married by 40–44", "B  Strength of selection on men", "C  Women never married, 35–44"),
                   ("By own income rank among same-age men", "Average SES rank of men who ever marry,\nminus all men (standard deviations)", "By own education rank among same-age women")):
    a.tick_params(labelsize=10.5); x = a.get_position().x0 - .025
    fig.text(x, .775, t, fontsize=14, fontweight="bold"); fig.text(x, .757, s, fontsize=10.5, color=pb.INK2, va="top", linespacing=1.3)
r = g.inc[2024] / g.inc[1980]; assert 3.4 < r < 3.8
fig.text(.02, .93, "Marriage now selects men on income about 3.6 times as strongly as in 1980", fontsize=21, fontweight="bold")
fig.text(.02, .85, "Marriage fell at every rank, but most in the bottom half, and that wider retreat accounts for the rise. Less-educated women\n"
         "dropped out most, so this is not mainly high-status women turning down average men.", fontsize=12.5, color=pb.INK2, linespacing=1.35)
fig.text(.02, .03, "Source: decennial census 1940–2000 and American Community Survey 2006–2024 (IPUMS, Census Bureau). Panel A's axis starts at 40%. Income is current income, so part of its level reflects\n"
         "marriage raising men's earnings; pre-marriage earnings and youth test scores in the NLSY79 and NLSY97 cohorts also show selection rising.", fontsize=9, color=pb.MUTED, linespacing=1.45)
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
out = NOTES / "Unwatermarked graphs/marriage_selection.png"; fig.savefig(out, dpi=170)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(out), str(NOTES / "marriage_selection_wm.png")], check=True)
```
