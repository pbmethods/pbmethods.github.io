# US single motherhood 1940-2024: by route, mother's education and poverty (IPUMS census + ACS)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-19.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/single-motherhood/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `build_single_mothers.py`

```text
Single motherhood in the US, 1940-2024: build the series from census and ACS microdata.

Data
----
* 1940-2000: IPUMS USA decennial census samples (extract usa_00006: 1940 1%, 1950 1%, 1960 1%, 1970 1%
  form samples, 1980 5%, 1990 5%, 2000 5%), person weight PERWT.
* 2001-2024: American Community Survey 1-year PUMS person files (Census Bureau, acs_full/), weight PWGTP.
  2020 is skipped (the 2020 1-year file was released only with experimental weights). ACS 2000 is read
  too, but only as a bridge check against the 2000 census; the plotted 2000 point is the census.

Who counts
----------
* A *mother* is a woman aged 18-54 living with at least one of her own children (birth, adopted or step)
  under 18 in the same household.
  - ACS: PAOC in 1-3 (own child under 6 and/or 6-17 present).
  - Census: NCHILD >= 1 and the youngest own child is under 18. IPUMS gives only the eldest own child's
    age (ELDCH), so the youngest is read off the household roster: for female householders and wives of
    householders it is the youngest member coded "child" of the householder; for a woman who is herself
    the householder's child it is the youngest "grandchild"; for any other mother it falls back to
    ELDCH < 18 (all her children are minors). A mother whose roster children are all 18+ is dropped.
* *Single* = not married with spouse present: never married, divorced, separated, widowed, or married
  with spouse absent (ACS MSP 2-6; census MARST 2-6). Cohabiting mothers count as single, as in Census
  Bureau "mother-only" tables: neither source identifies cohabiting partners consistently before 1990.
* never_married_ba_75k (1990 and 2000 census, ACS 2005+): never-married mothers with a
  bachelor's+ and own earnings (wages + self-employment) of $75k+ in 2024 dollars, as a share of all mothers.
  Partnered mothers are not excluded here, matching the never-married band it sits inside.
* Education (mothers aged 25-54 only, so schooling is mostly finished): less than high school
  (incl. 12th grade without diploma), high school or GED, some college or associate degree, bachelor's+.
  Census: EDUC/EDUCD; ACS: SCHL (2000-2007 and 2008+ codings mapped separately).
* Poverty: family income below the official poverty line (census POVERTY, ACS POVPIP, both % of
  threshold, < 100), for mothers who head the household or are the head's wife only (the official
  "female householder, no spouse present" vs "married-couple family" split). Mothers living in someone
  else's household are left out of this measure because the 2000 census file assigns cohabiting and
  subfamily mothers the poverty status of the whole household while ACS does not, which made the two
  sources disagree by ~8 points in 2000. Not available for 1940.
* ACS 2000-2004 (the Census 2000 Supplementary Survey and ACS test years, household population only,
  smaller and differently weighted) run ~3 points below both the 2000 census and ACS 2005 on the single
  share; they are kept in the CSVs as source "acs" but the chart uses census 2000 and ACS 2005+.

Outputs (in this folder)
------------------------
* single_mothers_series.csv: year, source, overall single share, share by marital route
  (never married / divorced-separated-spouse absent / widowed), sample size.
* single_mothers_by_educ.csv: year, education group, single share among mothers in that group,
  and that group's share of all mothers and of single mothers.
* single_mothers_poverty.csv: year, poverty rate of single vs married mothers.
```

### `single_motherhood_chart.py`

```text
Chart: US single motherhood 1940-2024, overall, by route, by mother's education, and poverty.

Reads the CSVs written by build_single_mothers.py (run that first; its docstring is the full method:
IPUMS USA decennial census 1940-2000 + ACS 1-year PUMS 2005-2024, mothers aged 18-54 living with an own
child under 18, "single" = not married with spouse present).

Panels
  A  Share of mothers who are single, stacked by route: widowed / divorced, separated or spouse absent /
     never married.
  B  Share single within each education group (mothers 25-54).
  C  Education of single mothers (mothers 25-54): each group's share of all single mothers.
  D  Poverty rate (official threshold) of single vs married mothers who head their household or are the
     head's wife; 1950 onward (1940 census has no income-based poverty measure).

Census years are decennial points (1940..2000); ACS is annual 2005-2024 without 2020. ACS 2000-2004
(supplementary/test surveys) are excluded from the chart, see build script.

Outputs: Substack Notes/Unwatermarked graphs/single_motherhood.png, then watermarked
Substack Notes/single_motherhood_wm.png (house watermark style 7, which also updates the methods page).
```

## Results

### `single_mothers_series.csv`

| year | source | single | never_married | never_married_ba_75k | div_sep_absent | widowed | n_mothers |
|---|---|---|---|---|---|---|---|
| 2000 | acs | 0.252 | 0.090 |  | 0.150 | 0.011 | 42845 |
| 2001 | acs | 0.251 | 0.092 |  | 0.149 | 0.010 | 136564 |
| 2002 | acs | 0.252 | 0.095 |  | 0.147 | 0.010 | 121972 |
| 2003 | acs | 0.254 | 0.098 |  | 0.147 | 0.010 | 134832 |
| 2004 | acs | 0.255 | 0.101 |  | 0.144 | 0.010 | 132462 |
| 2005 | acs | 0.288 | 0.126 | 0.003 | 0.152 | 0.010 | 331581 |
| 2006 | acs | 0.294 | 0.130 | 0.003 | 0.155 | 0.009 | 330055 |
| 2007 | acs | 0.297 | 0.135 | 0.004 | 0.153 | 0.010 | 328679 |
| 2008 | acs | 0.301 | 0.140 | 0.003 | 0.152 | 0.009 | 326095 |
| 2009 | acs | 0.317 | 0.153 | 0.004 | 0.155 | 0.009 | 327213 |
| 2010 | acs | 0.323 | 0.158 | 0.004 | 0.156 | 0.009 | 325073 |
| 2011 | acs | 0.332 | 0.165 | 0.004 | 0.158 | 0.009 | 312194 |
| 2012 | acs | 0.332 | 0.166 | 0.004 | 0.157 | 0.009 | 310526 |
| 2013 | acs | 0.332 | 0.169 | 0.004 | 0.154 | 0.009 | 310522 |
| 2014 | acs | 0.332 | 0.172 | 0.004 | 0.151 | 0.009 | 303488 |
| 2015 | acs | 0.327 | 0.173 | 0.005 | 0.145 | 0.009 | 300996 |
| 2016 | acs | 0.323 | 0.173 | 0.005 | 0.142 | 0.008 | 298357 |
| 2017 | acs | 0.319 | 0.171 | 0.006 | 0.140 | 0.008 | 300663 |
| 2018 | acs | 0.315 | 0.170 | 0.006 | 0.137 | 0.008 | 296803 |
| 2019 | acs | 0.316 | 0.171 | 0.006 | 0.137 | 0.008 | 290403 |
| 2021 | acs | 0.305 | 0.168 | 0.007 | 0.129 | 0.008 | 286285 |
| 2022 | acs | 0.301 | 0.167 | 0.007 | 0.125 | 0.009 | 294832 |
| 2023 | acs | 0.301 | 0.169 | 0.008 | 0.124 | 0.009 | 292674 |
| 2024 | acs | 0.299 | 0.169 | 0.008 | 0.121 | 0.008 | 289632 |
| 1940 | census | 0.092 | 0.004 |  | 0.047 | 0.041 | 170654 |
| 1950 | census | 0.084 | 0.004 |  | 0.054 | 0.026 | 289087 |
| 1960 | census | 0.092 | 0.006 |  | 0.064 | 0.022 | 1281255 |
| 1970 | census | 0.134 | 0.017 |  | 0.090 | 0.028 | 875830 |
| 1980 | census | 0.193 | 0.042 |  | 0.133 | 0.018 | 1517457 |
| 1990 | census | 0.242 | 0.081 | 0.001 | 0.149 | 0.012 | 1620006 |
| 2000 | census | 0.280 | 0.118 | 0.002 | 0.151 | 0.010 | 1777390 |

### `single_mothers_by_educ.csv`

| year | source | edu | education | single_share | share_of_mothers | share_of_single_mothers | n |
|---|---|---|---|---|---|---|---|
| 2000 | acs | 0 | Less than high school | 0.340 | 0.134 | 0.192 | 4015 |
| 2000 | acs | 3 | Bachelor's+ | 0.132 | 0.264 | 0.147 | 12026 |
| 2001 | acs | 2 | Some college | 0.258 | 0.327 | 0.355 | 43626 |
| 2002 | acs | 1 | High school | 0.272 | 0.269 | 0.306 | 29811 |
| 2003 | acs | 0 | Less than high school | 0.337 | 0.121 | 0.169 | 11997 |
| 2003 | acs | 3 | Bachelor's+ | 0.133 | 0.285 | 0.157 | 40135 |
| 2004 | acs | 2 | Some college | 0.268 | 0.329 | 0.367 | 42974 |
| 2005 | acs | 1 | High school | 0.317 | 0.260 | 0.311 | 76820 |
| 2006 | acs | 0 | Less than high school | 0.378 | 0.114 | 0.158 | 30648 |
| 2006 | acs | 3 | Bachelor's+ | 0.147 | 0.299 | 0.161 | 100592 |
| 2007 | acs | 2 | Some college | 0.311 | 0.322 | 0.363 | 100808 |
| 2008 | acs | 1 | High school | 0.343 | 0.232 | 0.286 | 67274 |
| 2009 | acs | 0 | Less than high school | 0.404 | 0.112 | 0.155 | 29466 |
| 2009 | acs | 3 | Bachelor's+ | 0.155 | 0.317 | 0.169 | 106665 |
| 2010 | acs | 2 | Some college | 0.346 | 0.339 | 0.395 | 103318 |
| 2011 | acs | 1 | High school | 0.381 | 0.220 | 0.274 | 62935 |
| 2012 | acs | 0 | Less than high school | 0.417 | 0.109 | 0.149 | 28944 |
| 2012 | acs | 3 | Bachelor's+ | 0.165 | 0.339 | 0.182 | 105146 |
| 2013 | acs | 2 | Some college | 0.367 | 0.333 | 0.399 | 96978 |
| 2014 | acs | 1 | High school | 0.401 | 0.207 | 0.269 | 56014 |
| 2015 | acs | 0 | Less than high school | 0.413 | 0.105 | 0.142 | 26079 |
| 2015 | acs | 3 | Bachelor's+ | 0.165 | 0.364 | 0.196 | 113214 |
| 2016 | acs | 2 | Some college | 0.368 | 0.322 | 0.392 | 90808 |
| 2017 | acs | 1 | High school | 0.406 | 0.200 | 0.271 | 52983 |
| 2018 | acs | 0 | Less than high school | 0.404 | 0.096 | 0.130 | 23041 |
| 2018 | acs | 3 | Bachelor's+ | 0.161 | 0.395 | 0.214 | 122445 |
| 2019 | acs | 2 | Some college | 0.373 | 0.306 | 0.381 | 84470 |
| 2021 | acs | 1 | High school | 0.413 | 0.194 | 0.275 | 49495 |
| 2022 | acs | 0 | Less than high school | 0.394 | 0.084 | 0.114 | 20659 |
| 2022 | acs | 3 | Bachelor's+ | 0.160 | 0.430 | 0.239 | 134191 |
| 2023 | acs | 2 | Some college | 0.365 | 0.288 | 0.363 | 78998 |
| 2024 | acs | 1 | High school | 0.414 | 0.191 | 0.276 | 48768 |
| 1940 | census | 0 | Less than high school | 0.100 | 0.737 | 0.796 | 108430 |
| 1940 | census | 3 | Bachelor's+ | 0.072 | 0.030 | 0.023 | 4260 |
| 1950 | census | 2 | Some college | 0.077 | 0.092 | 0.075 | 4601 |
| 1960 | census | 1 | High school | 0.068 | 0.383 | 0.289 | 425205 |
| 1970 | census | 0 | Less than high school | 0.175 | 0.349 | 0.483 | 264444 |
| 1970 | census | 3 | Bachelor's+ | 0.085 | 0.086 | 0.057 | 64874 |
| 1980 | census | 2 | Some college | 0.173 | 0.185 | 0.179 | 245261 |
| 1990 | census | 1 | High school | 0.222 | 0.333 | 0.334 | 501160 |
| 2000 | census | 0 | Less than high school | 0.358 | 0.134 | 0.189 | 215515 |
| 2000 | census | 3 | Bachelor's+ | 0.142 | 0.255 | 0.142 | 394111 |

_Every 3th row of 124 shown; full file: [single_mothers_by_educ.csv](single_mothers_by_educ.csv)._

### `single_mothers_poverty.csv`

| year | source | single | poverty_rate | n |
|---|---|---|---|---|
| 2000 | acs | false | 0.063 | 33315 |
| 2000 | acs | true | 0.361 | 9307 |
| 2001 | acs | false | 0.059 | 106912 |
| 2001 | acs | true | 0.361 | 28934 |
| 2002 | acs | false | 0.065 | 95532 |
| 2002 | acs | true | 0.380 | 25687 |
| 2003 | acs | false | 0.064 | 105381 |
| 2003 | acs | true | 0.378 | 28713 |
| 2004 | acs | false | 0.068 | 103897 |
| 2004 | acs | true | 0.395 | 27798 |
| 2005 | acs | false | 0.070 | 246293 |
| 2005 | acs | true | 0.396 | 67720 |
| 2006 | acs | false | 0.063 | 243962 |
| 2006 | acs | true | 0.386 | 68179 |
| 2007 | acs | false | 0.062 | 242836 |
| 2007 | acs | true | 0.382 | 67629 |
| 2008 | acs | false | 0.063 | 238995 |
| 2008 | acs | true | 0.382 | 67883 |
| 2009 | acs | false | 0.073 | 234729 |
| 2009 | acs | true | 0.402 | 68710 |
| 2010 | acs | false | 0.083 | 229415 |
| 2010 | acs | true | 0.417 | 70833 |
| 2011 | acs | false | 0.087 | 215638 |
| 2011 | acs | true | 0.428 | 70953 |
| 2012 | acs | false | 0.086 | 215714 |
| 2012 | acs | true | 0.441 | 69505 |
| 2013 | acs | false | 0.085 | 217947 |
| 2013 | acs | true | 0.434 | 67186 |
| 2014 | acs | false | 0.081 | 212180 |
| 2014 | acs | true | 0.432 | 65814 |
| 2015 | acs | false | 0.076 | 212249 |
| 2015 | acs | true | 0.419 | 63781 |
| 2016 | acs | false | 0.071 | 211698 |
| 2016 | acs | true | 0.396 | 62008 |
| 2017 | acs | false | 0.065 | 213846 |
| 2017 | acs | true | 0.382 | 62224 |
| 2018 | acs | false | 0.062 | 212620 |
| 2018 | acs | true | 0.373 | 60612 |
| 2019 | acs | false | 0.056 | 209492 |
| 2019 | acs | true | 0.358 | 57753 |
| 2021 | acs | false | 0.061 | 207050 |
| 2021 | acs | true | 0.363 | 57526 |
| 2022 | acs | false | 0.057 | 215147 |
| 2022 | acs | true | 0.348 | 57983 |
| 2023 | acs | false | 0.056 | 214228 |
| 2023 | acs | true | 0.340 | 56247 |
| 2024 | acs | false | 0.054 | 212875 |
| 2024 | acs | true | 0.332 | 54837 |
| 1950 | census | false | 0.286 | 53056 |
| 1950 | census | true | 0.673 | 3284 |
| 1960 | census | false | 0.153 | 1143967 |
| 1960 | census | true | 0.578 | 87362 |
| 1970 | census | false | 0.068 | 751304 |
| 1970 | census | true | 0.418 | 94772 |
| 1980 | census | false | 0.069 | 1211456 |
| 1980 | census | true | 0.413 | 238877 |
| 1990 | census | false | 0.070 | 1219918 |
| 1990 | census | true | 0.415 | 279937 |
| 2000 | census | false | 0.064 | 1256311 |
| 2000 | census | true | 0.326 | 359222 |

_Every 1th row of 60 shown; full file: [single_mothers_poverty.csv](single_mothers_poverty.csv)._

## Notes and caveats

# Caveats: US single motherhood 1940-2024

- **"Single" means no spouse present, not "raising a child alone".** Cohabiting mothers count as single,
  including those living with the child's father. In ACS 2024 at least 16% of single mothers live with a
  partner (householder-partner pairs only, so a lower bound); in 2015, 13%. Census files before 1990 do not
  identify partners, so the series cannot net them out consistently.
- **Only co-resident children count.** A mother whose children all live elsewhere is not a mother here;
  fathers raising children alone are not counted at all.
- **Census youngest-child proxy.** IPUMS gives the eldest own child's age; the youngest is taken from the
  household roster for householders, wives and the householder's daughters, and otherwise the mother is
  kept only if her eldest child is under 18.
- **Source break at 2000/2005.** Census 2000 gives 28.0% single; ACS 2005 gives 28.8%. ACS 2000-2004 (the
  supplementary and test surveys) give ~25% and are left off the chart; they sit in the CSVs.
- **Education** uses mothers aged 25-54. "High school" includes GED; 12th grade without a diploma counts as
  no diploma. 1940-1980 census measures years of schooling, not degrees: 12 years = high school, 16+ =
  bachelor's. The bachelor's+ group was small and selected before 1970 (about 3-8% of mothers).
- **Poverty** is official-threshold family poverty for mothers heading a household or married to its head.
  1950 and 1960 poverty is IPUMS's retrospective construction. The 2000 census (1999 income, a boom year)
  sits below ACS 2005; ACS poverty also runs a little above CPS official figures.
- **Composition panel (C)** mostly reflects rising education among all mothers, not a change in who becomes
  a single mother; panel B is the like-for-like comparison.
- **Navy wedge on the 2000-2024 chart** (never-married mothers with a bachelor's+ earning $75k+ in 2024
  dollars): her own wages and self-employment income, CPI-U adjusted; census 2000 earnings refer to 1999.
  Partnered mothers are not excluded, unlike the separate solo-professional-mothers chart. It rises from
  0.2% of mothers (2000) to 0.8% (2024), i.e. from ~2% to ~5% of never-married mothers.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `build_single_mothers.py`

```python
"""Single motherhood in the US, 1940-2024: build the series from census and ACS microdata.

Data
----
* 1940-2000: IPUMS USA decennial census samples (extract usa_00006: 1940 1%, 1950 1%, 1960 1%, 1970 1%
  form samples, 1980 5%, 1990 5%, 2000 5%), person weight PERWT.
* 2001-2024: American Community Survey 1-year PUMS person files (Census Bureau, acs_full/), weight PWGTP.
  2020 is skipped (the 2020 1-year file was released only with experimental weights). ACS 2000 is read
  too, but only as a bridge check against the 2000 census; the plotted 2000 point is the census.

Who counts
----------
* A *mother* is a woman aged 18-54 living with at least one of her own children (birth, adopted or step)
  under 18 in the same household.
  - ACS: PAOC in 1-3 (own child under 6 and/or 6-17 present).
  - Census: NCHILD >= 1 and the youngest own child is under 18. IPUMS gives only the eldest own child's
    age (ELDCH), so the youngest is read off the household roster: for female householders and wives of
    householders it is the youngest member coded "child" of the householder; for a woman who is herself
    the householder's child it is the youngest "grandchild"; for any other mother it falls back to
    ELDCH < 18 (all her children are minors). A mother whose roster children are all 18+ is dropped.
* *Single* = not married with spouse present: never married, divorced, separated, widowed, or married
  with spouse absent (ACS MSP 2-6; census MARST 2-6). Cohabiting mothers count as single, as in Census
  Bureau "mother-only" tables: neither source identifies cohabiting partners consistently before 1990.
* never_married_ba_75k (1990 and 2000 census, ACS 2005+): never-married mothers with a
  bachelor's+ and own earnings (wages + self-employment) of $75k+ in 2024 dollars, as a share of all mothers.
  Partnered mothers are not excluded here, matching the never-married band it sits inside.
* Education (mothers aged 25-54 only, so schooling is mostly finished): less than high school
  (incl. 12th grade without diploma), high school or GED, some college or associate degree, bachelor's+.
  Census: EDUC/EDUCD; ACS: SCHL (2000-2007 and 2008+ codings mapped separately).
* Poverty: family income below the official poverty line (census POVERTY, ACS POVPIP, both % of
  threshold, < 100), for mothers who head the household or are the head's wife only (the official
  "female householder, no spouse present" vs "married-couple family" split). Mothers living in someone
  else's household are left out of this measure because the 2000 census file assigns cohabiting and
  subfamily mothers the poverty status of the whole household while ACS does not, which made the two
  sources disagree by ~8 points in 2000. Not available for 1940.
* ACS 2000-2004 (the Census 2000 Supplementary Survey and ACS test years, household population only,
  smaller and differently weighted) run ~3 points below both the 2000 census and ACS 2005 on the single
  share; they are kept in the CSVs as source "acs" but the chart uses census 2000 and ACS 2005+.

Outputs (in this folder)
------------------------
* single_mothers_series.csv: year, source, overall single share, share by marital route
  (never married / divorced-separated-spouse absent / widowed), sample size.
* single_mothers_by_educ.csv: year, education group, single share among mothers in that group,
  and that group's share of all mothers and of single mothers.
* single_mothers_poverty.csv: year, poverty rate of single vs married mothers.
"""
from pathlib import Path

import polars as pl

DATA = Path(__file__).resolve().parents[1] / "us_public_data"
OUT = Path(__file__).resolve().parent
# "Professional" mothers: bachelor's+ and own earnings >= $75k in 2024 dollars. Census INCEARN refers to the
# prior calendar year; ACS PERNP is put in survey-year dollars with ADJUST/ADJINC. CPI-U annual averages.
PRO_EARN = 75_000
CPI_2024 = 313.689
CPI_INC = {1990: 124.0, 2000: 166.6}          # census year -> CPI of the income year
CPI_ACS = {2005: 195.3, 2006: 201.6, 2007: 207.342, 2008: 215.303, 2009: 214.537, 2010: 218.056,
           2011: 224.939, 2012: 229.594, 2013: 232.957, 2014: 236.736, 2015: 237.017, 2016: 240.007,
           2017: 245.120, 2018: 251.107, 2019: 255.657, 2021: 270.970, 2022: 292.655, 2023: 304.702,
           2024: 313.689}
EDU = ["Less than high school", "High school", "Some college", "Bachelor's+"]


def census_year(y: int) -> pl.DataFrame:
    cols = ["SERIAL", "PERWT", "RELATE", "SEX", "AGE", "MARST", "NCHILD", "ELDCH", "EDUC", "EDUCD", "POVERTY",
            "INCEARN"]
    d = pl.scan_parquet(DATA / f"ipums/usa_00006/YEAR={y}/*.parquet").select(cols).collect()
    kid = d.filter(pl.col("RELATE") == 3).group_by("SERIAL").agg(pl.col("AGE").min().alias("ykid_child"))
    gkid = d.filter(pl.col("RELATE") == 9).group_by("SERIAL").agg(pl.col("AGE").min().alias("ykid_grand"))
    w = (d.filter((pl.col("SEX") == 2) & pl.col("AGE").is_between(18, 54) & (pl.col("NCHILD") >= 1))
         .join(kid, on="SERIAL", how="left").join(gkid, on="SERIAL", how="left"))
    youngest = (pl.when(pl.col("RELATE").is_in([1, 2])).then(pl.col("ykid_child"))
                .when(pl.col("RELATE") == 3).then(pl.col("ykid_grand"))
                .otherwise(None))
    minor = pl.when(youngest.is_not_null()).then(youngest < 18).otherwise(pl.col("ELDCH") < 18)
    w = w.filter(minor)
    edu = (pl.when(pl.col("EDUC") == 0).then(None)  # N/A (1950: asked of sample-line persons only)
           .when((pl.col("EDUC") < 6) | (pl.col("EDUCD") == 61)).then(0)
           .when(pl.col("EDUC") == 6).then(1)
           .when(pl.col("EDUC").is_between(7, 9)).then(2)
           .when(pl.col("EDUC") >= 10).then(3))
    route = (pl.when(pl.col("MARST") == 1).then(pl.lit("married"))
             .when(pl.col("MARST") == 6).then(pl.lit("never"))
             .when(pl.col("MARST") == 5).then(pl.lit("widowed"))
             .otherwise(pl.lit("div_sep_abs")))
    head = pl.col("RELATE").is_in([1, 2])
    pov = pl.when((pl.col("POVERTY") > 0) & head).then(pl.col("POVERTY") < 100).otherwise(None)
    pro = (pl.when(pl.lit(y in CPI_INC))
           .then(((edu == 3) & (pl.col("INCEARN") * CPI_2024 / CPI_INC.get(y, 1) >= PRO_EARN)).fill_null(False))
           .otherwise(None))
    return w.select(pl.lit(y).alias("year"), pl.lit("census").alias("source"), pl.col("PERWT").alias("w"),
                    pl.col("AGE").alias("age"), route.alias("route"), edu.alias("edu"), pov.alias("poor"),
                    pro.alias("pro"))


def acs_year(y: int) -> pl.DataFrame:
    adj = None if y < 2005 else "ADJUST" if y <= 2007 else "ADJINC"
    rel, heads = ("REL", [0, 1]) if y <= 2009 else ("RELP", [0, 1]) if y <= 2018 else ("RELSHIPP", [20, 21, 23])
    d = (pl.scan_parquet(DATA / f"acs_full/persons/year={y}/*.parquet")
         .select("PWGTP", "SEX", "AGEP", "MSP", "PAOC", "SCHL", "POVPIP", pl.col(rel).alias("rel"),
                 pl.col("PERNP").alias("earn"), pl.col(adj).alias("adj") if adj else pl.lit(None).alias("adj"))
         .with_columns(pl.col(c).cast(pl.Int64, strict=False) for c in
                       ["PWGTP", "SEX", "AGEP", "MSP", "PAOC", "SCHL", "POVPIP", "rel", "earn", "adj"])
         .filter((pl.col("SEX") == 2) & pl.col("AGEP").is_between(18, 54) & pl.col("PAOC").is_between(1, 3))
         .collect())
    if y <= 2007:   # 1 none .. 8 12th no diploma, 9 HS grad, 10-12 some college/assoc, 13-16 BA+
        edu = (pl.when(pl.col("SCHL") <= 8).then(0).when(pl.col("SCHL") == 9).then(1)
               .when(pl.col("SCHL") <= 12).then(2).otherwise(3))
    else:           # 1-15 below diploma, 16 HS, 17 GED, 18-20 some college/assoc, 21-24 BA+
        edu = (pl.when(pl.col("SCHL") <= 15).then(0).when(pl.col("SCHL") <= 17).then(1)
               .when(pl.col("SCHL") <= 20).then(2).otherwise(3))
    route = (pl.when(pl.col("MSP") == 1).then(pl.lit("married"))
             .when(pl.col("MSP") == 6).then(pl.lit("never"))
             .when(pl.col("MSP") == 3).then(pl.lit("widowed"))
             .otherwise(pl.lit("div_sep_abs")))
    pov = (pl.when((pl.col("POVPIP") >= 0) & pl.col("rel").is_in(heads)).then(pl.col("POVPIP") < 100)
           .otherwise(None))
    pro = (pl.when(pl.lit(adj is not None))
           .then((edu == 3) & (pl.col("earn").fill_null(0) * pl.col("adj") / 1e6 * CPI_2024 / CPI_ACS.get(y, 1)
                               >= PRO_EARN))
           .otherwise(None))
    return d.select(pl.lit(y).alias("year"), pl.lit("acs").alias("source"), pl.col("PWGTP").alias("w"),
                    pl.col("AGEP").alias("age"), route.alias("route"), edu.alias("edu"), pov.alias("poor"),
                    pro.alias("pro"))


def main():
    frames = [census_year(y) for y in (1940, 1950, 1960, 1970, 1980, 1990, 2000)]
    frames += [acs_year(y) for y in range(2000, 2025) if y != 2020]
    m = pl.concat(frames, how="vertical_relaxed").with_columns((pl.col("route") != "married").alias("single"))

    ws = lambda e: (pl.col("w") * e).sum() / pl.col("w").sum()
    series = (m.group_by("year", "source")
              .agg(ws(pl.col("single")).alias("single"),
                   ws(pl.col("route") == "never").alias("never_married"),
                   pl.when(pl.col("pro").is_not_null().all())
                   .then(ws((pl.col("route") == "never") & pl.col("pro"))).alias("never_married_ba_75k"),
                   ws(pl.col("route") == "div_sep_abs").alias("div_sep_absent"),
                   ws(pl.col("route") == "widowed").alias("widowed"),
                   pl.len().alias("n_mothers"))
              .sort("source", "year"))
    series.write_csv(OUT / "single_mothers_series.csv", float_precision=4)

    e = m.filter((pl.col("age") >= 25) & pl.col("edu").is_not_null())
    tot = e.group_by("year", "source").agg(pl.col("w").sum().alias("W"),
                                           (pl.col("w") * pl.col("single")).sum().alias("WS"))
    byedu = (e.group_by("year", "source", "edu")
             .agg(ws(pl.col("single")).alias("single_share"),
                  pl.col("w").sum().alias("w_all"),
                  (pl.col("w") * pl.col("single")).sum().alias("w_single"),
                  pl.len().alias("n"))
             .join(tot, on=["year", "source"])
             .with_columns((pl.col("w_all") / pl.col("W")).alias("share_of_mothers"),
                           (pl.col("w_single") / pl.col("WS")).alias("share_of_single_mothers"),
                           pl.col("edu").map_elements(lambda i: EDU[i], return_dtype=pl.Utf8).alias("education"))
             .select("year", "source", "edu", "education", "single_share", "share_of_mothers",
                     "share_of_single_mothers", "n")
             .sort("source", "year", "edu"))
    byedu.write_csv(OUT / "single_mothers_by_educ.csv", float_precision=4)

    pov = (m.filter(pl.col("poor").is_not_null())
           .group_by("year", "source", "single")
           .agg(ws(pl.col("poor")).alias("poverty_rate"), pl.len().alias("n"))
           .sort("source", "year", "single"))
    pov.write_csv(OUT / "single_mothers_poverty.csv", float_precision=4)

    with pl.Config(tbl_rows=60, tbl_cols=10):
        print(series)
        print(byedu.pivot(on="education", index=["year", "source"], values="single_share"))
        print(pov.pivot(on="single", index=["year", "source"], values="poverty_rate"))


if __name__ == "__main__":
    main()
```

### `single_motherhood_chart.py`

```python
"""Chart: US single motherhood 1940-2024, overall, by route, by mother's education, and poverty.

Reads the CSVs written by build_single_mothers.py (run that first; its docstring is the full method:
IPUMS USA decennial census 1940-2000 + ACS 1-year PUMS 2005-2024, mothers aged 18-54 living with an own
child under 18, "single" = not married with spouse present).

Panels
  A  Share of mothers who are single, stacked by route: widowed / divorced, separated or spouse absent /
     never married.
  B  Share single within each education group (mothers 25-54).
  C  Education of single mothers (mothers 25-54): each group's share of all single mothers.
  D  Poverty rate (official threshold) of single vs married mothers who head their household or are the
     head's wife; 1950 onward (1940 census has no income-based poverty measure).

Census years are decennial points (1940..2000); ACS is annual 2005-2024 without 2020. ACS 2000-2004
(supplementary/test surveys) are excluded from the chart, see build script.

Outputs: Substack Notes/Unwatermarked graphs/single_motherhood.png, then watermarked
Substack Notes/single_motherhood_wm.png (house watermark style 7, which also updates the methods page).
"""
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import polars as pl

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs/single_motherhood.png"
WM = NOTES / "single_motherhood_wm.png"
RAW2 = NOTES / "Unwatermarked graphs/single_motherhood_routes_2000.png"
WM2 = NOTES / "single_motherhood_routes_2000_wm.png"

EDU = ["Less than high school", "High school", "Some college", "Bachelor's+"]
EDU_SHORT = ["No HS diploma", "High school", "Some college", "Bachelor's+"]


def keep(df):  # census 1940-2000 + ACS 2005+
    return df.filter((pl.col("source") == "census") | (pl.col("year") >= 2005)).sort("year")


def main():
    pal = pb.apply()
    edu_col = {0: pb.GRAYS[2], 1: pb.GRAYS[1], 2: pb.GRAYS[0], 3: pb.NAVY}

    s = keep(pl.read_csv(HERE / "single_mothers_series.csv"))
    e = keep(pl.read_csv(HERE / "single_mothers_by_educ.csv"))
    p = keep(pl.read_csv(HERE / "single_mothers_poverty.csv"))

    fig, axs = plt.subplots(2, 2, figsize=(14.5, 10.6))
    fig.subplots_adjust(left=0.055, right=0.875, top=0.835, bottom=0.115, hspace=0.36, wspace=0.40)
    yrs = s["year"].to_list()
    xt = [1940, 1960, 1980, 2000, 2024]

    # A: stacked by route
    ax = axs[0, 0]
    wid, div, nev = (s[c].to_numpy() * 100 for c in ("widowed", "div_sep_absent", "never_married"))
    ax.stackplot(yrs, wid, div, nev, colors=[pb.MUTE, pb.GRAYS[0], pb.RED], linewidth=0)
    tot = wid + div + nev
    ax.plot(yrs, tot, color=pb.INK, lw=1.2)
    for y, v in zip(yrs, tot):
        if y in (1940, 1960, 2000, 2024) or y == 2013:
            ax.annotate(f"{v:.0f}%", (y, v), xytext=(0, 6), textcoords="offset points", ha="center",
                        fontsize=10.5, fontweight=700, color=pb.INK)
    ax.text(1944, 2.0, "Widowed", fontsize=10, color=pb.INK, va="center")
    ax.text(1979, 9.0, "Divorced, separated\nor spouse absent", fontsize=10, color=pb.INK, va="center")
    ax.text(2012, 24.5, "Never\nmarried", fontsize=10, color="white", fontweight=700, va="center", ha="center")
    ax.set_ylim(0, 38)
    ax.set_title("A  Share of mothers who are single, by route", loc="left", fontweight=700, fontsize=12.5)

    # B: by education
    ax = axs[0, 1]
    for k in range(4):
        d = e.filter(pl.col("edu") == k)
        ax.plot(d["year"], d["single_share"] * 100, color=edu_col[k], lw=2.4 if k == 3 else 2)
        ax.scatter(d.filter(pl.col("source") == "census")["year"],
                   d.filter(pl.col("source") == "census")["single_share"] * 100, s=14, color=edu_col[k], zorder=3)
    last = e.filter(pl.col("year") == 2024).sort("edu")["single_share"].to_list()
    nudge = {0: -0.6, 1: 1.6, 2: -1.6, 3: 0}
    for k in range(4):
        ax.text(2025.5, last[k] * 100 + nudge[k], f"{EDU_SHORT[k]}  {last[k]*100:.0f}%", fontsize=10,
                va="center", color=pb.INK, fontweight=700 if k == 3 else 400)
    ax.set_ylim(0, 48)
    ax.set_title("B  Share single, by mother's education", loc="left", fontweight=700, fontsize=12.5)

    # C: education of single mothers
    ax = axs[1, 0]
    ey = sorted(set(e["year"].to_list()))
    shares = [[e.filter((pl.col("year") == y) & (pl.col("edu") == k))["share_of_single_mothers"].item() * 100
               for y in ey] for k in range(4)]
    ax.stackplot(ey, *shares, colors=[edu_col[k] for k in range(4)], linewidth=0.6, edgecolors=pal["SURFACE"])
    cum = 0
    for k in range(4):
        v = shares[k][-1]
        ax.text(2025.5, cum + v / 2, f"{EDU_SHORT[k]}  {v:.0f}%", fontsize=10, va="center", color=pb.INK)
        cum += v
    for k, (x, y) in {0: (1950, 40)}.items():
        ax.text(x, y, "No HS diploma", fontsize=10.5, color="white", fontweight=700, va="center")
    ax.set_ylim(0, 100)
    ax.set_title("C  Who single mothers are: education mix", loc="left", fontweight=700, fontsize=12.5)

    # D: poverty
    ax = axs[1, 1]
    for flag, col, lab in ((False, pb.NAVY, "Married mothers"), (True, pb.RED, "Single mothers")):
        d = p.filter(pl.col("single") == flag)
        ax.plot(d["year"], d["poverty_rate"] * 100, color=col, lw=2.4)
        ax.scatter(d.filter(pl.col("source") == "census")["year"],
                   d.filter(pl.col("source") == "census")["poverty_rate"] * 100, s=14, color=col, zorder=3)
        v = d["poverty_rate"].to_list()
        ax.text(2025.5, v[-1] * 100, f"{lab.split()[0]}  {v[-1]*100:.0f}%", fontsize=10, va="center",
                color=pb.INK, fontweight=700)
        ax.annotate(f"{v[0]*100:.0f}%", (1950, v[0] * 100), xytext=(0, 7), textcoords="offset points",
                    ha="center", fontsize=10, color=pb.INK)
    ax.set_ylim(0, 75)
    ax.set_title("D  Poverty rate of mothers heading a household", loc="left", fontweight=700, fontsize=12.5)

    for ax in axs.flat:
        ax.set_xlim(1938, 2025)
        ax.set_xticks(xt)
        ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
        ax.tick_params(labelsize=10)

    fig.text(0.06, 0.955, "Unmarried motherhood tripled after 1960, and now splits on a college degree",
             fontsize=19, fontweight=700, color=pb.INK)
    fig.text(0.06, 0.915,
             "US mothers aged 18–54 living with their own child under 18 (education panels: aged 25–54). "
             "“Single” = not married\nwith a spouse present. Decennial census 1940–2000 (dots), "
             "American Community Survey annually 2005–2024.",
             fontsize=11.5, color=pb.INK2, va="top", linespacing=1.4)
    fig.text(0.06, 0.022,
             "Single includes cohabiting mothers (at least 16% of single mothers in 2024 live with a partner). "
             "Own children include adopted and stepchildren living in the same household.\n"
             "D: official poverty line, mothers who head their household or are the head's wife "
             "(1950 and 1960 poverty status is IPUMS's retrospective estimate). No ACS 2020 (experimental weights).\n"
             "Sources: IPUMS USA census samples 1940–2000; Census Bureau ACS 1-year PUMS 2005–2024. "
             "Own tabulation, person-weighted.",
             fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.45)

    RAW.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(RAW, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)],
                   check=True, env=os.environ)
    print(RAW, WM, sep="\n")
    routes_2000(s)


def watermark(raw, wm):
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)],
                   check=True, env=os.environ)


def routes_2000(s):
    """Standalone single: panel A for 2000-2024 only (census 2000, then ACS 2005-2024)."""
    s = s.filter(pl.col("year") >= 2000)
    yrs = s["year"].to_list()
    wid, div, nev, pro = (s[c].to_numpy() * 100 for c in
                          ("widowed", "div_sep_absent", "never_married", "never_married_ba_75k"))
    tot = wid + div + nev
    fig, ax = plt.subplots(figsize=(10, 7.4))
    fig.subplots_adjust(left=0.08, right=0.76, top=0.79, bottom=0.15)
    ax.stackplot(yrs, wid, div, pro, nev - pro, colors=[pb.MUTE, pb.GRAYS[0], pb.NAVY, pb.RED], linewidth=0)
    base = wid + div
    ax.text(2024.6, base[-1] + pro[-1] / 2 + 0.2, f"…of whom bachelor's+,\nearning $75k+  {pro[-1]:.1f}%",
            fontsize=10.5, va="bottom", color=pb.INK, fontweight=700, linespacing=1.15)
    ax.annotate(f"{pro[0]:.1f}%", (2000.3, base[0] + pro[0]), xytext=(2001.4, base[0] + 3.2), fontsize=10.5,
                color="white", fontweight=700, va="center",
                arrowprops=dict(arrowstyle="-", color="white", lw=0.9))
    ax.plot(yrs, tot, color=pb.INK, lw=1.4)
    for y, v in zip(yrs, tot):
        if y in (2000, 2012, 2024):
            ax.annotate(f"{v:.0f}%", (y, v), xytext=(4 if y == 2000 else 0, 7), textcoords="offset points",
                        ha="left" if y == 2000 else "center",
                        fontsize=12, fontweight=700, color=pb.INK)
    ends = {"Never married": (div[-1] + wid[-1] + nev[-1] / 2 + 1.5, nev[-1]),
            "Divorced, separated\nor spouse absent": (wid[-1] + div[-1] / 2, div[-1]),
            "Widowed": (wid[-1] / 2 + 0.6, wid[-1])}
    for lab, (y, v) in ends.items():
        ax.text(2024.6, y, f"{lab}  {v:.0f}%" if "\n" not in lab else f"{lab}  {v:.0f}%", fontsize=11,
                va="center", color=pb.INK, fontweight=700 if lab == "Never married" else 400)
    ax.text(2001.5, nev[0] / 2 + div[0] + wid[0] + 1.5, f"{nev[0]:.0f}%", color="white", fontsize=11,
            fontweight=700, va="center")
    ax.set_xlim(2000, 2024)
    ax.set_ylim(0, 37)
    ax.set_xticks([2000, 2005, 2010, 2015, 2020, 2024])
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
    ax.tick_params(labelsize=11)
    fig.text(0.08, 0.935, "Never-married mothers now outnumber divorced and separated ones",
             fontsize=17, fontweight=700, color=pb.INK)
    fig.text(0.08, 0.9, "Share of US mothers aged 18–54 living with their own child under 18 who are not married "
             "with a spouse\npresent, by marital status. Navy: never-married mothers with a bachelor's degree or more who earn\n$75,000+ "
             "(2024 dollars). Census 2000, then American Community Survey 2005–2024.",
             fontsize=11.5, color=pb.INK2, va="top", linespacing=1.4)
    fig.text(0.08, 0.03, "Single includes cohabiting mothers (at least 16% of single mothers in 2024 live with a "
             "partner). Earnings = her own wages and\nself-employment income, CPI-U adjusted. 2001–04 interpolated; "
             "no ACS 2020 (experimental weights). Sources: IPUMS USA 2000 census 5% "
             "sample;\nCensus Bureau ACS 1-year PUMS. Own tabulation.",
             fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.45)
    fig.savefig(RAW2, dpi=200)
    watermark(RAW2, WM2)
    print(RAW2, WM2, sep="\n")


if __name__ == "__main__":
    main()
```
