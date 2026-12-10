# How many US births are unintended? Two surveys, 2000-2023

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/unintended-births/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nsfg_io.py`

```text
Readers for NSFG female pregnancy files (fixed-width .dat + Stata .dct).
```

### `nsfg_series.py`

```text
Share of recent US births that were unintended, NSFG female pregnancy files 2002-2023.

Unit: live births (OUTCOME==1) reported by women 15-44/49, weighted by the cycle's final weight.
Window: births ending in calendar years [interview year - 3, interview year] (~3.5 years), using
calendar year because the 2015+ public files give only the year of DATEND.
Intendedness: WANTRESP recode (1 later/overdue, 2 right time, 3 too soon/mistimed, 4 didn't care,
5 unwanted, 6 don't know). Unintended = mistimed + unwanted, over all births (NCHS convention).
Each pregnancy counts once (twins count once).
95% CIs: Taylor linearization of a weighted ratio with the cycle's strata (SEST/VEST) and PSUs
(SECU/VECL), with-replacement PSU approximation.
Validation: 2002 and 2006-10 match NCHS published births-intendedness (Mosher, Jones & Abma 2012,
NHSR 55: 35% and 37% unintended).
```

### `prams_series.py`

```text
PRAMS all-sites aggregate pregnancy intention among recent live births, 2016-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook (sites aggregated row; not nationally
representative, ~31-43 jurisdictions weighted by births). Phase 8 question: feelings just before pregnancy:
wanted later (mistimed), wanted then/sooner (intended), didn't want then or ever (unwanted), unsure.
Unintended = mistimed + unwanted; 'unsure' is a separate category in the denominator.
```

### `nsfg_cuts.py`

```text
Unintended births by mother's characteristics, NSFG 2017-19 + 2022-23 pooled (births ~2014-2023).

Sample: live births in calendar years [interview year - 3, interview year], as in nsfg_series.py.
Weights: each cycle's final weight divided by the number of cycles pooled (2), the NSFG-recommended
way to pool cycles. CIs: Taylor linearization with strata/PSU (cycle-specific strata).
Cuts:
- education: highest degree AT INTERVIEW, mothers 25+ at interview only (younger mothers may still be
  in school). The 2022-23 HIEDUC codebook was not reachable, and its 1-11 codes are NOT the 2017-19
  codes shifted (a straight shift put 19% of mothers in '12th grade, no diploma', which is 0% in 2017-19).
  Mapping inferred from each code's age and income profile (respondent file): 1-3 less than high school
  (code 1 is 62% under 20), 4 high school, 5 some college, 6-7 associate, 8 bachelor's (no one under 20,
  median income 390% of poverty), 9-11 graduate/professional. Weighted shares for women 30+ then match
  ACS (about 48% BA+). RMAROUT3 2 = cohabiting confirmed by cross-tab with RMARITAL at interview.
- poverty: family income as % of the federal poverty line AT INTERVIEW (after the birth, so partly
  a consequence of it).
- age at birth (AGEPREG), marital/cohabiting status at birth (RMAROUT6 / RMAROUT3),
  race/Hispanic origin (HISPRACE2), metro residence at interview (METRO).
Unintended = mistimed + unwanted (WANTRESP 3 or 5) over all births.
```

### `prams_states.py`

```text
PRAMS unintended births by state (and New York City), 2020-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook, per-site columns. Unintended =
mistimed + unwanted (% of recent live births; 'unsure' stays in the denominator). For each site the
value is the mean of whichever of 2020, 2021 and 2022 it reported (sites drop out in years their
response rate fell below 50%); n_years says how many. CIs are not combined: per-year state CIs run
about +/-2-4 points. PRAMS covers only participating states; New York City is the only city-level site.
```

### `unintended_births_chart.py`

```text
Chart: share of US births that were unintended, 2000-2023, from two independent surveys.

Data
- NSFG (National Survey of Family Growth, NCHS), female pregnancy files 2002, 2006-10, 2011-13,
  2013-15, 2015-17, 2017-19, 2022-23. Live births in the ~3.5 calendar years before interview,
  weighted; built by nsfg_series.py (nsfg_unintended_by_cycle.csv). Each point sits at the weighted
  mean birth year of its window; whiskers are 95% CIs from the survey design (strata/PSU).
- PRAMS (Pregnancy Risk Assessment Monitoring System, CDC), "sites aggregated" estimates from the
  Selected MCH Indicators 2016-2022 workbook; built by prams_series.py (prams_intention_by_year.csv).
  Mothers surveyed 2-6 months after a live birth in 31-43 participating states (not national).

Definition (both surveys): unintended = mistimed ("too soon" / "wanted it later") + unwanted
("didn't want then or ever"). Denominator is all births, so 'didn't care', 'don't know' and PRAMS's
'unsure' (about 15% of births) count as not unintended. The dotted line adds PRAMS 'unsure' to show
the "not clearly planned" upper bound.

Checks: NSFG 2002 (35%) and 2006-10 (37%) reproduce NCHS published figures (Mosher, Jones & Abma
2012, NHSR 55). PRAMS 2019->2022 decline holds in a fixed 17-state panel (22.6% -> 19.7%) and 25 of
29 states with both years fell.
```

### `unintended_cuts_chart.py`

```text
Chart: who has unintended births, and where. Two panels.

A: NSFG 2017-19 + 2022-23 pooled (births ~2014-2023): share of births unintended (mistimed +
   unwanted) by mother's education (mothers 25+, measured at interview), family income as % of the
   poverty line (at interview), relationship status at birth, and age at birth. Bars with 95% design-
   based CIs; built by nsfg_cuts.py (nsfg_cuts.csv). See that script for the inferred 2022-23
   education codes.
B: PRAMS 2020-2022, mean of available years per state; New York City is a separate PRAMS site (the
   only city), and "New York State" there excludes NYC. Territories (Puerto Rico 40%, N. Mariana Is.)
   omitted. Built by prams_states.py (prams_states.csv). Sites with only 1 of the 3 years are marked
   with an open circle.
Levels differ a little between surveys (NSFG pooled 28%, PRAMS 2020-22 22%): PRAMS keeps 'unsure'
births (~15%) in the denominator, NSFG asks later and covers older births in the pool.
```

## Results

### `nsfg_unintended_by_cycle.csv`

| cycle | n | mid_birth_year | later | right | mistimed | indiff | unwanted | dk | unintended | lo | hi |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2002 | 2005 | 2000.500 | 9.200 | 54.500 | 20.800 | 0.800 | 14.500 | 0.200 | 35.200 | 32.400 | 38.100 |
| 2006-10 | 3187 | 2006.100 | 9.300 | 52.300 | 24.300 | 0.600 | 13.100 | 0.400 | 37.500 | 34.100 | 40.800 |
| 2011-13 | 1407 | 2010.400 | 8.500 | 57.600 | 20.500 | 1.600 | 11.700 | 0.100 | 32.200 | 28.200 | 36.300 |
| 2013-15 | 1417 | 2012.400 | 11.100 | 54.700 | 17.800 | 0.500 | 15.800 | 0.000 | 33.600 | 30.200 | 37.100 |
| 2015-17 | 1238 | 2014.500 | 8.900 | 57.400 | 21.000 | 0.700 | 12.000 | 0.000 | 33.000 | 28.800 | 37.200 |
| 2017-19 | 1211 | 2016.400 | 10.000 | 57.100 | 18.500 | 1.100 | 13.100 | 0.200 | 31.600 | 27.700 | 35.600 |
| 2022-23 | 1048 | 2020.800 | 9.400 | 64.500 | 13.500 | 0.600 | 11.900 | 0.100 | 25.400 | 21.000 | 29.700 |

### `prams_intention_by_year.csv`

| year | mistimed | mistimed_lo | mistimed_hi | N | unwanted | unwanted_lo | unwanted_hi | unsure | unsure_lo | unsure_hi | intended | intended_lo | intended_hi | unintended | unintended_excl_unsure |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2016 | 19.500 | 18.800 | 20.200 | 35398 | 6.300 | 5.800 | 6.700 | 15.100 | 14.500 | 15.700 | 59.200 | 58.400 | 60.000 | 25.800 | 30.400 |
| 2017 | 19.500 | 18.900 | 20.100 | 37901 | 6.100 | 5.700 | 6.500 | 15.500 | 15.000 | 16.100 | 58.900 | 58.100 | 59.600 | 25.600 | 30.300 |
| 2018 | 19.400 | 18.800 | 20.000 | 43897 | 6.500 | 6.100 | 6.900 | 15.600 | 15.100 | 16.100 | 58.500 | 57.800 | 59.200 | 25.900 | 30.700 |
| 2019 | 19.300 | 18.700 | 19.900 | 44548 | 6.500 | 6.200 | 6.900 | 15.700 | 15.100 | 16.200 | 58.500 | 57.700 | 59.300 | 25.800 | 30.600 |
| 2020 | 17.700 | 17.200 | 18.400 | 40960 | 6.300 | 6.000 | 6.700 | 15.500 | 15.000 | 16.100 | 60.400 | 59.600 | 61.100 | 24.000 | 28.400 |
| 2021 | 16.300 | 15.700 | 16.900 | 35845 | 5.400 | 5.000 | 5.800 | 15.800 | 15.200 | 16.400 | 62.500 | 61.700 | 63.300 | 21.700 | 25.800 |
| 2022 | 15.800 | 15.200 | 16.500 | 30880 | 5.400 | 5.000 | 5.800 | 15.500 | 14.800 | 16.100 | 63.300 | 62.500 | 64.200 | 21.200 | 25.100 |

### `nsfg_cuts.csv`

| cut | group | n | unintended | lo | hi | unwanted |
|---|---|---|---|---|---|---|
| All | All births | 2259 | 28.300 | 25.300 | 31.200 | 12.400 |
| Education (mothers 25+) | No HS diploma | 208 | 34.100 | 25.600 | 42.500 | 19.700 |
| Education (mothers 25+) | HS diploma | 421 | 32.300 | 27.100 | 37.500 | 16.800 |
| Education (mothers 25+) | Some college / AA | 524 | 28.900 | 23.500 | 34.400 | 15.200 |
| Education (mothers 25+) | Bachelor's | 411 | 15.700 | 10.500 | 21.000 | 5.200 |
| Education (mothers 25+) | Graduate degree | 309 | 6.000 | 3.500 | 8.500 | 1.400 |
| Family income (% of poverty line) | Under 100% | 720 | 44.900 | 39.600 | 50.200 | 24.300 |
| Family income (% of poverty line) | 100-199% | 564 | 33.400 | 27.800 | 39.000 | 13.100 |
| Family income (% of poverty line) | 200-399% | 531 | 20.800 | 16.600 | 25.000 | 8.200 |
| Family income (% of poverty line) | 400%+ | 444 | 11.300 | 7.500 | 15.200 | 2.500 |
| Age at birth | Under 20 | 119 | 66.700 | 52.200 | 81.200 | 18.500 |
| Age at birth | 20-24 | 457 | 45.800 | 39.200 | 52.500 | 17.900 |
| Age at birth | 25-29 | 640 | 27.800 | 22.600 | 33.000 | 11.200 |
| Age at birth | 30-34 | 621 | 17.200 | 13.300 | 21.100 | 8.700 |
| Age at birth | 35+ | 422 | 18.700 | 13.800 | 23.700 | 12.700 |
| Relationship at birth | Married | 1207 | 16.100 | 13.300 | 18.800 | 5.400 |
| Relationship at birth | Cohabiting | 573 | 38.300 | 32.200 | 44.400 | 19.000 |
| Relationship at birth | Single | 479 | 63.200 | 57.400 | 69.000 | 31.200 |
| Race / ethnicity | Black | 437 | 46.800 | 40.700 | 52.800 | 22.000 |
| Race / ethnicity | Hispanic | 625 | 31.500 | 26.100 | 36.900 | 14.500 |
| Race / ethnicity | Other | 220 | 24.800 | 17.500 | 32.200 | 8.100 |
| Race / ethnicity | White | 977 | 22.600 | 18.900 | 26.400 | 9.800 |
| Residence | Big-city core | 829 | 32.300 | 27.800 | 36.800 | 16.800 |
| Residence | Non-metro | 397 | 27.600 | 20.500 | 34.800 | 10.000 |
| Residence | Suburb / other metro | 1033 | 26.000 | 22.000 | 29.900 | 10.500 |

### `prams_states.csv`

|  | unintended_2020_22 | n_years | unintended_2016_19 |
|---|---|---|---|
| Vermont | 16.200 | 3 | 19.900 |
| West Virginia | 16.400 | 2 | 22.600 |
| Minnesota | 16.400 | 2 | 20.900 |
| Massachusetts | 16.600 | 3 | 19.600 |
| Iowa | 17.600 | 1 | 21.100 |
| North Dakota | 17.800 | 3 | 23.900 |
| Connecticut | 17.800 | 3 | 20.800 |
| Oregon | 18.200 | 2 | 19.400 |
| New Jersey | 18.400 | 3 | 21.800 |
| Hawaii | 18.800 | 3 | 21.100 |
| Utah | 18.900 | 3 | 20.800 |
| Wisconsin | 19.200 | 3 | 23.300 |
| Maine | 19.300 | 3 | 20.600 |
| Washington | 19.400 | 3 | 21.400 |
| New Hampshire | 19.400 | 1 | 17.800 |
| District of Columbia | 19.400 | 3 | 21.800 |
| New York City | 19.900 | 3 | 22.800 |
| Montana | 20.200 | 3 | 23.400 |
| Pennsylvania | 20.200 | 3 | 26.000 |
| Alaska | 20.500 | 1 | 21.700 |
| Colorado | 20.700 | 3 | 23.300 |
| Michigan | 21.500 | 3 | 25.000 |
| South Dakota | 21.800 | 3 | 24.000 |
| Virginia | 21.800 | 3 | 24.300 |
| Nebraska | 22.100 | 3 | 23.500 |
| New York State | 22.200 | 2 | 21.600 |
| Sites aggregated | 22.300 | 3 | 25.800 |
| Wyoming | 22.300 | 3 | 24.800 |
| Rhode Island | 22.500 | 1 | 22.600 |
| New Mexico | 22.600 | 3 | 23.600 |
| Georgia | 23.200 | 2 | 29.400 |
| Illinois | 23.600 | 2 | 26.800 |
| Arizona | 24.000 | 2 |  |
| Maryland | 24.300 | 1 | 26.600 |
| Kansas | 24.600 | 3 | 25.500 |
| Missouri | 24.700 | 3 | 29.300 |
| Delaware | 25.600 | 3 | 27.800 |
| Arkansas | 26.300 | 2 | 29.400 |
| Kentucky | 26.400 | 2 | 26.300 |
| Oklahoma | 26.600 | 2 | 29.300 |
| Alabama | 29.200 | 3 | 30.800 |
| Louisiana | 29.600 | 2 | 35.000 |
| Tennessee | 31.200 | 2 | 31.100 |
| Florida | 31.500 | 1 | 35.300 |
| Mississippi | 31.500 | 2 | 37.000 |
| Northern Mariana Islands | 36.700 | 1 |  |
| Puerto Rico | 40.300 | 3 | 44.100 |

_Every 1th row of 47 shown; full file: [prams_states.csv](prams_states.csv)._

## Notes and caveats

# Caveats: unintended births, 2000-2023

- **"Unintended" is not "unplanned."** Both surveys ask how the mother felt about the timing just before
  conception. Unintended = too soon (mistimed) + not wanted at all. Births she was 'unsure' about (PRAMS,
  ~15%) or 'didn't care' about (NSFG, ~1%) are not counted. Counting PRAMS 'unsure' too gives ~37% in 2022:
  that is the "not clearly planned" upper bound, not the unintended rate.
- **Retrospective reports.** NSFG asks years later; PRAMS a few months after the birth. Mothers tend to
  re-rate a child as intended once born, so both likely understate intent-at-conception problems.
- **Mostly mistimed, not unwanted.** About half to two-thirds of unintended births were "too soon"
  (often by under two years), not unwanted.
- **PRAMS is not national.** 31-43 participating states each year, and the set changes (2022 lacks several
  high-rate Southern states). The decline also holds in a fixed 17-state panel (22.6% to 19.7%, 2019-2022)
  and in 25 of 29 states with both years.
- **NSFG 2022-23 changed mode** (more self-administered web interviews). PRAMS, which did not change mode,
  shows a similar post-2019 decline, so the drop is unlikely to be only a mode artifact.
- **Why it fell (not tested here):** fewer teen and unmarried births, wider LARC use, and pandemic-era
  drops in conception. Dobbs (2022) would push the other way; its effect is too recent for these data.
- **NSFG windows overlap time** (each point covers ~3.5 birth years) and the 2022-23 point has n=1,048 births
  (95% CI 21-30%).
- Pregnancies count once (twins once). Fathers' reports (NSFG male file) were not used.

## Cuts (second chart)

- **Pooled NSFG 2017-19 + 2022-23** (births ~2014-2023, n=2,259), so its overall level (28%) sits between the
  two waves. Subgroup CIs are wide (e.g. under-20 mothers: n=119, 52-81%).
- **Education and income are measured at interview**, after the birth. An unintended birth can itself lower
  income or interrupt schooling, so these gradients mix cause and consequence. Education is restricted to
  mothers 25+ at interview so women still in school are not counted as low-education.
- **2022-23 education codes were inferred.** The NSFG 2022-23 codebook could not be fetched, and its HIEDUC
  codes are not the 2017-19 codes shifted. The mapping was inferred from each code's age and income profile.
  The bachelor's and graduate groups are the same under the naive and inferred mappings. The three
  non-degree groups shift by 1-2 points between them.
- **The groups overlap heavily** (young, unmarried, low income, less education go together). These are raw
  shares, not effects of any one factor holding the others fixed.
- Not charted: race/ethnicity (Black 47%, Hispanic 32%, White 23%, Other 25%) and residence (big-city core
  32%, suburbs 26%, non-metro 28%). Both are in `nsfg_cuts.csv`.
- **Geography:** PRAMS is the only source below national level, and New York City is the only city-level
  site. States run 16-32%, highest in the Deep South. Some states have only one of 2020-22 (open circles),
  and some states don't take part in PRAMS (e.g. California, Texas and Ohio are absent in these years).
  Puerto Rico (40%) is omitted from the chart.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nsfg_io.py`

```python
"""Readers for NSFG female pregnancy files (fixed-width .dat + Stata .dct)."""
import re
import numpy as np
import pandas as pd

D = "~/src/revimg/notebooks/us_public_data"

def read_dct(dct, dat, want):
    specs = []
    pat = re.compile(r"_column\((\d+)\)\s+\w+\s+(\w+)\s+%(\d+)")
    for line in open(dct, encoding="latin1"):
        m = pat.search(line)
        if m:
            start, name, w = int(m[1]), m[2].upper(), int(m[3])
            if name in want:
                specs.append((name, start - 1, start - 1 + w))
    names = [s[0] for s in specs]
    df = pd.read_fwf(dat, colspecs=[(a, b) for _, a, b in specs], names=names, header=None)
    return df

CYCLES = {
    "2002": ("nsfg_fempreg/2002FemPreg.dct", "nsfg_fempreg/2002FemPreg.dat", "FINALWGT"),
    "2006-10": ("nsfg_fempreg/2006_2010_FemPregSetup.dct", "nsfg_fempreg/2006_2010_FemPreg.dat", "WGTQ1Q16"),
    "2011-13": ("nsfg_fempreg/2011_2013_FemPregSetup.dct", "nsfg_fempreg/2011_2013_FemPregData.dat", "WGT2011_2013"),
    "2013-15": ("nsfg_fempreg/2013_2015_FemPregSetup.dct", "nsfg_fempreg/2013_2015_FemPregData.dat", "WGT2013_2015"),
    "2015-17": ("nsfg_fempreg/2015_2017_FemPregSetup.dct", "nsfg_fempreg/2015_2017_FemPregData.dat", "WGT2015_2017"),
    "2017-19": ("2017_2019_FemPregSetup.dct", "2017_2019_FemPregData.dat", "WGT2017_2019"),
}


def cm_year(cm): return 1900 + (cm - 1) // 12

def ratio_ci(y, w, st, psu):
    """Weighted mean of y with linearized SE (strata, PSU)."""
    r = np.sum(w * y) / np.sum(w)
    z = w * (y - r) / np.sum(w)
    d = pd.DataFrame({"st": st, "psu": psu, "z": z}).groupby(["st", "psu"]).z.sum().reset_index()
    var = 0
    for _, g in d.groupby("st"):
        n = len(g)
        if n > 1: var += n / (n - 1) * np.sum((g.z - g.z.mean()) ** 2)
    se = np.sqrt(var)
    return 100 * r, 100 * (r - 1.96 * se), 100 * (r + 1.96 * se)
```

### `nsfg_series.py`

```python
"""Share of recent US births that were unintended, NSFG female pregnancy files 2002-2023.

Unit: live births (OUTCOME==1) reported by women 15-44/49, weighted by the cycle's final weight.
Window: births ending in calendar years [interview year - 3, interview year] (~3.5 years), using
calendar year because the 2015+ public files give only the year of DATEND.
Intendedness: WANTRESP recode (1 later/overdue, 2 right time, 3 too soon/mistimed, 4 didn't care,
5 unwanted, 6 don't know). Unintended = mistimed + unwanted, over all births (NCHS convention).
Each pregnancy counts once (twins count once).
95% CIs: Taylor linearization of a weighted ratio with the cycle's strata (SEST/VEST) and PSUs
(SECU/VECL), with-replacement PSU approximation.
Validation: 2002 and 2006-10 match NCHS published births-intendedness (Mosher, Jones & Abma 2012,
NHSR 55: 35% and 37% unintended).
"""
import sys, pandas as pd, numpy as np
sys.path.insert(0, "~/src/revimg/notebooks/unintended_births")
from nsfg_io import read_dct, CYCLES, D, cm_year, ratio_ci

pooled = []
for cyc, (dct, dat, w) in CYCLES.items():
    want = {"CASEID","OUTCOME","DATEND","CMINTVW","WANTRESP",w,"SECU","SECU_P","SEST"}
    df = read_dct(f"{D}/{dct}", f"{D}/{dat}", want).rename(columns={w: "W", "SECU_P": "SECU"})
    df["byear"] = np.where(df.DATEND >= 1950, df.DATEND, cm_year(df.DATEND))  # year in 2015+ files, CM before
    df["iyear"] = cm_year(df.CMINTVW); df["cycle"] = cyc
    pooled.append(df[["cycle","OUTCOME","byear","iyear","WANTRESP","W","SEST","SECU"]])

p = pd.read_sas(f"{D}/nsfg/NSFG-2022-2023-FemPregPUFData.sas7bdat", format="sas7bdat", encoding="latin1")
p = p.rename(columns={"wantresp":"WANTRESP","WGT2022_2023":"W","VEST":"SEST","VECL":"SECU"})
p["byear"] = p.DATEND; p["iyear"] = cm_year(p.CMINTVW); p["cycle"] = "2022-23"
pooled.append(p[["cycle","OUTCOME","byear","iyear","WANTRESP","W","SEST","SECU"]])
allp = pd.concat(pooled)

b = allp[(allp.OUTCOME == 1) & (allp.byear <= allp.iyear) & (allp.byear >= allp.iyear - 3)]
lab = {1:"later",2:"right",3:"mistimed",4:"indiff",5:"unwanted",6:"dk"}
rows = []
for cyc, g in b.groupby("cycle", sort=False):
    r = {"cycle": cyc, "n": len(g), "mid_birth_year": round(np.average(g.byear, weights=g.W), 1)}
    for k, name in lab.items():
        r[name] = round(100 * g.W[g.WANTRESP == k].sum() / g.W.sum(), 1)
    est, lo, hi = ratio_ci(g.WANTRESP.isin([3, 5]).astype(float).values, g.W.values, g.SEST.values, g.SECU.values)
    r.update(unintended=round(est, 1), lo=round(lo, 1), hi=round(hi, 1))
    rows.append(r)
out = pd.DataFrame(rows)
print(out.to_string(index=False))
out.to_csv("~/src/revimg/notebooks/unintended_births/nsfg_unintended_by_cycle.csv", index=False)
```

### `prams_series.py`

```python
"""PRAMS all-sites aggregate pregnancy intention among recent live births, 2016-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook (sites aggregated row; not nationally
representative, ~31-43 jurisdictions weighted by births). Phase 8 question: feelings just before pregnancy:
wanted later (mistimed), wanted then/sooner (intended), didn't want then or ever (unwanted), unsure.
Unintended = mistimed + unwanted; 'unsure' is a separate category in the denominator.
"""
import pandas as pd
F = "~/src/revimg/notebooks/us_public_data/prams/PRAMS-MCH-Indicators-2016-2022-508.xlsx"
x = pd.read_excel(F, sheet_name=None, header=None)
rows = []
for yr in map(str, range(2016, 2023)):
    v = x[yr]
    hi = v.iloc[3].astype(str).str.strip()
    agg = v[v.iloc[:, 0].astype(str).str.startswith("Sites aggregated")].iloc[0]
    r = {"year": int(yr)}
    for key, lab in [("Mistimed","mistimed"),("Unwanted pregnancy","unwanted"),("Unsure whether","unsure"),("Intended pregnancy","intended")]:
        j = [i for i, h in enumerate(hi) if h.startswith(key)][0]
        r[lab] = float(agg.iloc[j+2]); r[lab+"_lo"] = float(agg.iloc[j+3]); r[lab+"_hi"] = float(agg.iloc[j+4])
        r["N"] = int(agg.iloc[j])
    rows.append(r)
out = pd.DataFrame(rows)
out["unintended"] = out.mistimed + out.unwanted
out["unintended_excl_unsure"] = (out.unintended / (100 - out.unsure) * 100).round(1)
out.to_csv("prams_intention_by_year.csv", index=False)
print(out.to_string(index=False))
```

### `nsfg_cuts.py`

```python
"""Unintended births by mother's characteristics, NSFG 2017-19 + 2022-23 pooled (births ~2014-2023).

Sample: live births in calendar years [interview year - 3, interview year], as in nsfg_series.py.
Weights: each cycle's final weight divided by the number of cycles pooled (2), the NSFG-recommended
way to pool cycles. CIs: Taylor linearization with strata/PSU (cycle-specific strata).
Cuts:
- education: highest degree AT INTERVIEW, mothers 25+ at interview only (younger mothers may still be
  in school). The 2022-23 HIEDUC codebook was not reachable, and its 1-11 codes are NOT the 2017-19
  codes shifted (a straight shift put 19% of mothers in '12th grade, no diploma', which is 0% in 2017-19).
  Mapping inferred from each code's age and income profile (respondent file): 1-3 less than high school
  (code 1 is 62% under 20), 4 high school, 5 some college, 6-7 associate, 8 bachelor's (no one under 20,
  median income 390% of poverty), 9-11 graduate/professional. Weighted shares for women 30+ then match
  ACS (about 48% BA+). RMAROUT3 2 = cohabiting confirmed by cross-tab with RMARITAL at interview.
- poverty: family income as % of the federal poverty line AT INTERVIEW (after the birth, so partly
  a consequence of it).
- age at birth (AGEPREG), marital/cohabiting status at birth (RMAROUT6 / RMAROUT3),
  race/Hispanic origin (HISPRACE2), metro residence at interview (METRO).
Unintended = mistimed + unwanted (WANTRESP 3 or 5) over all births.
"""
import sys, numpy as np, pandas as pd
sys.path.insert(0, "~/src/revimg/notebooks/unintended_births")
from nsfg_io import read_dct, D, cm_year, ratio_ci

V = {"OUTCOME","DATEND","CMINTVW","WANTRESP","WGT2017_2019","SEST","SECU","AGEPREG","RMAROUT6",
     "HIEDUC","POVERTY","HISPRACE2","METRO","AGER"}
a = read_dct(f"{D}/2017_2019_FemPregSetup.dct", f"{D}/2017_2019_FemPregData.dat", V)
a = a.rename(columns={"WGT2017_2019": "W"}); a["cyc"] = "2017-19"
a["mar"] = a.RMAROUT6.map({1: "Married", 5: "Cohabiting", 2: "Single", 3: "Single", 4: "Single", 6: "Single"})
b = pd.read_sas(f"{D}/nsfg/NSFG-2022-2023-FemPregPUFData.sas7bdat", format="sas7bdat", encoding="latin1")
b = b.rename(columns={"wantresp": "WANTRESP", "WGT2022_2023": "W", "VEST": "SEST", "VECL": "SECU", "agepreg": "AGEPREG"})
b["HIEDUC"] = b.HIEDUC.map({1: 5, 2: 6, 3: 7, 4: 9, 5: 10, 6: 11, 7: 11, 8: 12, 9: 13, 10: 14, 11: 15}); b["cyc"] = "2022-23"
b["mar"] = b.RMAROUT3.map({1: "Married", 2: "Cohabiting", 3: "Single"})
cols = ["cyc","OUTCOME","DATEND","CMINTVW","WANTRESP","W","SEST","SECU","AGEPREG","mar","HIEDUC","POVERTY","HISPRACE2","METRO","AGER"]
x = pd.concat([a[cols], b[cols]])
x["iyear"] = cm_year(x.CMINTVW)
x = x[(x.OUTCOME == 1) & (x.DATEND <= x.iyear) & (x.DATEND >= x.iyear - 3)].copy()
x["W"] = x.W / 2
x["SEST"] = x.cyc + "_" + x.SEST.astype(int).astype(str)
x["y"] = x.WANTRESP.isin([3, 5]).astype(float)
x["unw"] = (x.WANTRESP == 5).astype(float)

x["Education (mothers 25+)"] = pd.cut(x.HIEDUC, [0, 8, 9, 11, 12, 99], labels=["No HS diploma", "HS diploma", "Some college / AA", "Bachelor's", "Graduate degree"]).where(x.AGER >= 25)
x["Family income (% of poverty line)"] = pd.cut(x.POVERTY, [0, 99, 199, 399, 9999], labels=["Under 100%", "100-199%", "200-399%", "400%+"])
x["Age at birth"] = pd.cut(x.AGEPREG, [0, 19, 24, 29, 34, 60], labels=["Under 20", "20-24", "25-29", "30-34", "35+"])
x["Relationship at birth"] = pd.Categorical(x.mar, ["Married", "Cohabiting", "Single"])
x["Race / ethnicity"] = x.HISPRACE2.map({1: "Hispanic", 2: "White", 3: "Black", 4: "Other"})
x["Residence"] = x.METRO.map({1: "Big-city core", 2: "Suburb / other metro", 3: "Non-metro"})

rows = []
est, lo, hi = ratio_ci(x.y.values, x.W.values, x.SEST.values, x.SECU.values)
rows.append(dict(cut="All", group="All births", n=len(x), unintended=est, lo=lo, hi=hi,
                 unwanted=100 * np.average(x.unw, weights=x.W)))
for cut in ["Education (mothers 25+)", "Family income (% of poverty line)", "Age at birth",
            "Relationship at birth", "Race / ethnicity", "Residence"]:
    for g, s in x.groupby(cut, observed=True, sort=True):
        est, lo, hi = ratio_ci(s.y.values, s.W.values, s.SEST.values, s.SECU.values)
        rows.append(dict(cut=cut, group=g, n=len(s), unintended=est, lo=lo, hi=hi,
                         unwanted=100 * np.average(s.unw, weights=s.W)))
out = pd.DataFrame(rows).round(1)
print(out.to_string(index=False))
out.to_csv("~/src/revimg/notebooks/unintended_births/nsfg_cuts.csv", index=False)
# by cycle check for the education gradient
for c, s in x.groupby("cyc"):
    print(c, s.groupby("Education (mothers 25+)", observed=True)[["y","W"]].apply(lambda g: round(100*np.average(g.y, weights=g.W), 1)).to_dict())
```

### `prams_states.py`

```python
"""PRAMS unintended births by state (and New York City), 2020-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook, per-site columns. Unintended =
mistimed + unwanted (% of recent live births; 'unsure' stays in the denominator). For each site the
value is the mean of whichever of 2020, 2021 and 2022 it reported (sites drop out in years their
response rate fell below 50%); n_years says how many. CIs are not combined: per-year state CIs run
about +/-2-4 points. PRAMS covers only participating states; New York City is the only city-level site.
"""
import pandas as pd
F = "~/src/revimg/notebooks/us_public_data/prams/PRAMS-MCH-Indicators-2016-2022-508.xlsx"
x = pd.read_excel(F, sheet_name=None, header=None)
res = {}
for yr in range(2016, 2023):
    v = x[str(yr)]; hi = v.iloc[3].astype(str).str.strip()
    jm = [i for i, h in enumerate(hi) if h.startswith("Mistimed")][0]
    ju = [i for i, h in enumerate(hi) if h.startswith("Unwanted pregnancy")][0]
    for _, r in v.iloc[5:].iterrows():
        s = str(r.iloc[0]).strip()
        try: res[(s, yr)] = float(r.iloc[jm + 2]) + float(r.iloc[ju + 2])
        except (ValueError, TypeError): pass
d = pd.Series(res).unstack()
d.index = d.index.str.replace(r"\*$", "", regex=True)
recent = d[[2020, 2021, 2022]]
out = pd.DataFrame({"unintended_2020_22": recent.mean(axis=1).round(1), "n_years": recent.notna().sum(axis=1),
                    "unintended_2016_19": d[[2016, 2017, 2018, 2019]].mean(axis=1).round(1)})
out = out[out.n_years > 0].sort_values("unintended_2020_22")
out.to_csv("~/src/revimg/notebooks/unintended_births/prams_states.csv")
print(out.to_string())
```

### `unintended_births_chart.py`

```python
"""Chart: share of US births that were unintended, 2000-2023, from two independent surveys.

Data
- NSFG (National Survey of Family Growth, NCHS), female pregnancy files 2002, 2006-10, 2011-13,
  2013-15, 2015-17, 2017-19, 2022-23. Live births in the ~3.5 calendar years before interview,
  weighted; built by nsfg_series.py (nsfg_unintended_by_cycle.csv). Each point sits at the weighted
  mean birth year of its window; whiskers are 95% CIs from the survey design (strata/PSU).
- PRAMS (Pregnancy Risk Assessment Monitoring System, CDC), "sites aggregated" estimates from the
  Selected MCH Indicators 2016-2022 workbook; built by prams_series.py (prams_intention_by_year.csv).
  Mothers surveyed 2-6 months after a live birth in 31-43 participating states (not national).

Definition (both surveys): unintended = mistimed ("too soon" / "wanted it later") + unwanted
("didn't want then or ever"). Denominator is all births, so 'didn't care', 'don't know' and PRAMS's
'unsure' (about 15% of births) count as not unintended. The dotted line adds PRAMS 'unsure' to show
the "not clearly planned" upper bound.

Checks: NSFG 2002 (35%) and 2006-10 (37%) reproduce NCHS published figures (Mosher, Jones & Abma
2012, NHSR 55). PRAMS 2019->2022 decline holds in a fixed 17-state panel (22.6% -> 19.7%) and 25 of
29 states with both years fell.
"""
import sys, subprocess
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUT / "Unwatermarked graphs" / "unintended_births.png"
WM = OUT / "unintended_births_wm.png"

pb.apply()
n = pd.read_csv(HERE / "nsfg_unintended_by_cycle.csv")
p = pd.read_csv(HERE / "prams_intention_by_year.csv")

fig, ax = plt.subplots(figsize=(8, 5.6), dpi=200)
fig.subplots_adjust(left=0.09, right=0.80, top=0.80, bottom=0.17)

ax.axhline(100 / 3, color=pb.MUTED, lw=0.9, ls=(0, (4, 3)), zorder=1)
ax.text(2007.6, 100 / 3 - 0.8, "1 in 3", color=pb.INK2, fontsize=9, va="top")

# PRAMS unintended + CI band, and the 'counting unsure' upper bound
ax.fill_between(p.year, p.mistimed_lo + p.unwanted_lo, p.mistimed_hi + p.unwanted_hi, color=pb.GRAYS[0], alpha=0.18, lw=0)
ax.plot(p.year, p.unintended, color=pb.GRAYS[1], lw=2, marker="o", ms=3.5, zorder=3)
ax.plot(p.year, p.unintended + p.unsure, color=pb.GRAYS[0], lw=1.3, ls=(0, (1, 2)), zorder=2)

# NSFG points with design-based 95% CIs
for i, r in n.iterrows():
    last = i == len(n) - 1
    c = pb.RED if last else pb.NAVY
    ax.errorbar(r.mid_birth_year, r.unintended, yerr=[[r.unintended - r.lo], [r.hi - r.unintended]],
                fmt="o", color=c, ms=7, capsize=0, elinewidth=1.6, zorder=4)
ax.plot(n.mid_birth_year, n.unintended, color=pb.NAVY, lw=1, alpha=0.5, zorder=3)

# direct labels
lx = 2023.6
ax.text(lx, n.unintended.iloc[-1], f"NSFG\n{n.unintended.iloc[-1]:.0f}%", color=pb.INK, fontsize=10, fontweight=700, va="center")
ax.text(lx, p.unintended.iloc[-1] - 1.2, f"PRAMS\n{p.unintended.iloc[-1]:.0f}%", color=pb.INK2, fontsize=10, fontweight=700, va="center")
ax.text(lx, (p.unintended + p.unsure).iloc[-1], f"PRAMS incl.\n'unsure' {(p.unintended + p.unsure).iloc[-1]:.0f}%", color=pb.INK2, fontsize=9, va="center")
ax.text(n.mid_birth_year.iloc[1], n.hi.iloc[1] + 1.0, "37%", color=pb.INK, fontsize=10, fontweight=700, ha="center")

ax.set_xlim(1999.5, 2023.3); ax.set_ylim(0, 45)
ax.set_yticks(range(0, 46, 10)); ax.set_yticklabels([f"{v}%" for v in range(0, 46, 10)])
ax.set_xticks(range(2000, 2024, 4))
ax.set_xlabel("Year of birth", color=pb.INK2)
ax.grid(axis="y", color=pb.GRID, lw=0.6); ax.grid(axis="x", visible=False)
for s in ax.spines.values(): s.set_visible(False)
ax.tick_params(length=0)

fig.text(0.09, 0.945, "About 1 in 4 US births is now unintended, down from 1 in 3", fontsize=14.5, fontweight=700, color=pb.INK)
fig.text(0.09, 0.895, "Share of births the mother says came too soon or weren't wanted at all, in two\n"
         "independent surveys. 'Unsure' and 'didn't care' births count as not unintended.",
         fontsize=10, color=pb.INK2, va="top")
fig.text(0.09, 0.02, "NSFG: births in the ~3.5 years before each survey wave (2002 to 2022-23), plotted at the window's mean year; bars are\n"
         "95% CIs. PRAMS: mothers 2-6 months postpartum in 31-43 states (not national), 2016-2022. Sources: NCHS NSFG; CDC PRAMS.",
         fontsize=7.5, color=pb.MUTED, va="bottom")

RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print(WM)
```

### `unintended_cuts_chart.py`

```python
"""Chart: who has unintended births, and where. Two panels.

A: NSFG 2017-19 + 2022-23 pooled (births ~2014-2023): share of births unintended (mistimed +
   unwanted) by mother's education (mothers 25+, measured at interview), family income as % of the
   poverty line (at interview), relationship status at birth, and age at birth. Bars with 95% design-
   based CIs; built by nsfg_cuts.py (nsfg_cuts.csv). See that script for the inferred 2022-23
   education codes.
B: PRAMS 2020-2022, mean of available years per state; New York City is a separate PRAMS site (the
   only city), and "New York State" there excludes NYC. Territories (Puerto Rico 40%, N. Mariana Is.)
   omitted. Built by prams_states.py (prams_states.csv). Sites with only 1 of the 3 years are marked
   with an open circle.
Levels differ a little between surveys (NSFG pooled 28%, PRAMS 2020-22 22%): PRAMS keeps 'unsure'
births (~15%) in the denominator, NSFG asks later and covers older births in the pool.
"""
import sys, subprocess
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUT / "Unwatermarked graphs" / "unintended_births_cuts.png"
WM = OUT / "unintended_births_cuts_wm.png"

pb.apply()
c = pd.read_csv(HERE / "nsfg_cuts.csv")
s = pd.read_csv(HERE / "prams_states.csv", index_col=0)
s = s.drop(index=[i for i in s.index if i in ("Sites aggregated", "Puerto Rico", "Northern Mariana Islands")])
s = s.sort_values("unintended_2020_22")
overall = c.loc[c.cut == "All", "unintended"].item()

fig = plt.figure(figsize=(10, 10), dpi=200)
axA = fig.add_axes([0.27, 0.10, 0.30, 0.72])
axB = fig.add_axes([0.76, 0.10, 0.20, 0.72])

cuts = [("Education (mothers 25+)", "Mother's education"), ("Family income (% of poverty line)", "Family income, % of poverty line"),
        ("Relationship at birth", "Relationship at birth"), ("Age at birth", "Age at birth")]
y, ticks, labels, heads = 0, [], [], []
for key, head in cuts:
    heads.append((y, head)); y += 1
    for _, r in c[c.cut == key].iterrows():
        axA.barh(y, r.unintended, color=pb.NAVY, height=0.66)
        axA.plot([r.lo, r.hi], [y, y], color=pb.GRAYS[0], lw=1.1, solid_capstyle="butt")
        axA.text(r.hi + 1.2, y, f"{r.unintended:.0f}%", va="center", fontsize=9, fontweight=700, color=pb.INK)
        ticks.append(y); labels.append(r.group.replace("Some college / AA", "Some college / assoc."))
        y += 1
    y += 0.6
axA.axvline(overall, color=pb.MUTED, lw=0.9, ls=(0, (4, 3)))
axA.text(overall + 0.8, -0.9, f"all births {overall:.0f}%", color=pb.INK2, fontsize=8.5, va="bottom")
for yy, h in heads:
    axA.text(-0.02, yy, h, transform=axA.get_yaxis_transform(), ha="right", va="center", fontsize=9.5, fontweight=700, color=pb.INK)
axA.set_yticks(ticks); axA.set_yticklabels(labels, fontsize=9, color=pb.INK2)
axA.set_ylim(y - 0.4, -1.2); axA.set_xlim(0, 85)
axA.set_xticks([0, 20, 40, 60, 80]); axA.set_xticklabels(["0%", "20%", "40%", "60%", "80%"], fontsize=8.5)

ys = range(len(s))
axB.hlines(list(ys), 0, s.unintended_2020_22, color=pb.GRID, lw=0.8)
for i, (name, r) in enumerate(s.iterrows()):
    one = r.n_years == 1
    axB.plot(r.unintended_2020_22, i, "o", ms=5, mfc=pb.SURFACE if one else pb.NAVY, mec=pb.NAVY, mew=1.2)
    axB.text(r.unintended_2020_22 + 0.8, i, f"{r.unintended_2020_22:.0f}", va="center", fontsize=7, color=pb.INK2)
axB.set_yticks(list(ys)); axB.set_yticklabels(s.index, fontsize=7.4, color=pb.INK2)
axB.set_ylim(-0.8, len(s) - 0.2); axB.set_xlim(10, 36)
axB.set_xticks([10, 20, 30]); axB.set_xticklabels(["10%", "20%", "30%"], fontsize=8.5)

for ax in (axA, axB):
    for sp in ax.spines.values(): sp.set_visible(False)
    ax.tick_params(length=0); ax.grid(axis="x", color=pb.GRID, lw=0.6); ax.grid(axis="y", visible=False)
    ax.set_axisbelow(True)

fig.text(0.04, 0.955, "Unintended births track education, money and marriage", fontsize=15, fontweight=700, color=pb.INK)
fig.text(0.04, 0.925, "Share of US births the mother says came too soon or weren't wanted at all", fontsize=10.5, color=pb.INK2, va="top")
fig.text(0.04, 0.865, "A  Births ~2014-2023, by mother (NSFG)", fontsize=11, fontweight=700, color=pb.INK)
fig.text(0.62, 0.865, "B  By state, 2020-22 (PRAMS)", fontsize=11, fontweight=700, color=pb.INK)
fig.text(0.04, 0.025, "A: NSFG 2017-19 and 2022-23 pooled, n=2,259 births; bars show 95% CIs. Education and income are measured at interview, after\n"
         "the birth. B: PRAMS mothers 2-6 months postpartum, mean of 2020-22 where available (open circle: one year only); New York City\n"
         "is a separate site and New York State excludes it. Only participating states. Sources: NCHS NSFG; CDC PRAMS.",
         fontsize=7.5, color=pb.MUTED, va="bottom")

RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print(WM)
```
