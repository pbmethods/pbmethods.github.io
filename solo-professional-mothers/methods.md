# Solo professional mothers: never-married, unpartnered, college-educated, high-earning mothers 2005-2024 (ACS)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-28.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/solo-professional-mothers/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `build_solo_professional.py`

```text
Solo professional mothers: high-earning, college-educated, never-married mothers with no partner at home.

The "single mother by choice" route (donor sperm, IVF or adoption by a woman who never married) is not
recorded in any federal survey, so this is a proxy built from the American Community Survey 1-year PUMS,
2005-2024 (no 2020: experimental weights), person weight PWGTP.

Proxy definition ("solo professional mother", SPM)
--------------------------------------------------
* woman aged 30-54, living with at least one own child under 18 (PAOC 1-3; own = birth, adopted or step);
* never married (MSP = 6);
* no unmarried partner in the household: she is not coded as the householder's unmarried partner, and if
  she is the householder no one in the household is coded as her unmarried partner
  (REL 10 in 2005-07, REL 13 in 2008-09, RELP 13 in 2010-18, RELSHIPP 22/24 from 2019);
* bachelor's degree or higher (SCHL; graduate = master's, professional or doctorate);
* personal earnings (PERNP, wages + self-employment) >= $100,000 in 2024 dollars. PERNP is put into
  survey-year dollars with ADJUST (2005-07) / ADJINC (2008+) and into 2024 dollars with the CPI-U annual
  average. A $75k line is computed too for sensitivity.

Two lenses
----------
* Stock: SPMs as a share of all mothers 30-54 with a child under 18, and as a share of mothers 30-54 with a
  bachelor's+ earning $100k+ (i.e. among high-earning educated mothers, how many are solo).
  Also each group's graduate-degree share and median age.
* Flow: births in the last 12 months (FER = 1, asked of women 15-50) to women aged 35-50 with a
  bachelor's+: the share going to never-married, unpartnered women. Earnings are not used here because
  they dip around a birth. Pooled into 3-year windows to tame sampling noise.

What it cannot see: how the child was conceived. The group also contains women whose child came from a
past relationship that never became a marriage, and it misses divorced or widowed women who later had a
child alone. Women who have never married and live with their child but whose partner lives elsewhere
("living apart together") count as solo.

Outputs: solo_professional_stock.csv, solo_professional_births.csv (this folder).
```

### `solo_professional_chart.py`

```text
Chart: solo professional mothers (never married, no partner at home, bachelor's+, earning $100k+), 2005-2024.

Reads the CSVs from build_solo_professional.py, whose docstring is the full method (ACS 1-year PUMS
2005-2024 without 2020; proxy definition; earnings in 2024 dollars via ADJUST/ADJINC and CPI-U).

Panels
  A  Number of solo professional mothers (women 30-54 with own child under 18), $100k and $75k lines.
  B  Share of mothers 30-54 who are never married with no partner at home: no degree, bachelor's+,
     and bachelor's+ earning $100k+.
  C  Births in the last 12 months to women 35-50 with a bachelor's+: share to never-married, unpartnered
     women, 3-year pooled windows; all bachelor's+ vs graduate degree.

Outputs: Substack Notes/Unwatermarked graphs/solo_professional_mothers.png and the watermarked
Substack Notes/solo_professional_mothers_wm.png.
```

### `check_partner_split.py`

```text
Answers "are the never-married BA+ $75k+ mothers just couples who never married?"

Splits the never-married, bachelor's+, own earnings >= $75k (2024 dollars) mothers aged 18-54 with an own
child under 18 (ACS 1-year PUMS; the navy wedge on the 2000-2024 chart) into those with an unmarried
partner in the household and those without. Partner codes, education and earnings as in
build_solo_professional.py. A partner is seen only if he/she is the householder's partner, so couples in
subfamilies and couples living apart fall in "no partner". Output: partner_split.csv.
```

### `natality_solo_fertility.py`

```text
US births from fertility treatment to unmarried mothers with no acknowledged father, 2014-2025.

A direct check on the "single mothers by choice are growing" claim that does not use income or education.

Data: CDC/NCHS public-use natality files (every registered US birth), us_public_data/natality/raw/: the original
fixed-width NatYYYYus.zip (from CDC, or NBER's copy) or, for 2023-24, NBER's CSV conversion natalityYYYYus.zip.
Fixed-width positions from the 2014 and 2024 User Guides: MAGER 75-76, RESTATUS 104, MAR_P 119 (paternity
acknowledged: Y/N/U/X = not applicable), DMAR 120 (1 married, 2 unmarried, blank = not reported), MEDUC 124
(6-8 = bachelor's+), FAGECOMB 147-148 (99 = father's age unknown/not stated), RF_INFTR 325 (infertility
treatment used), RF_FEDRG 326 (fertility drugs, artificial or intrauterine insemination), RF_ARTEC 327 (IVF etc.).

Measures (births to US residents, RESTATUS 1-3)
  solo_ft    infertility treatment = Y, unmarried, paternity NOT acknowledged (MAR_P = N)
  part_ft    infertility treatment = Y, unmarried, paternity acknowledged (MAR_P = Y): unmarried couples
  nofather_ft  infertility treatment = Y and father's age missing, whatever the marital status. This one
             includes California in every year.
California stopped releasing marital status in 2017, so its births drop out of solo_ft/part_ft from then on.
Compare 2017 onward for those, or use the share of births with known marital status.

  solo_ba, solo_ba35, solo_ba40 (and _ft)  ALL births to unmarried bachelor's+ mothers with no acknowledged
             father (any age, 35+, 40+), and how many report treatment: tests how much of the group is donor-type.
Limits: infertility treatment is under-reported on birth certificates, and at-home insemination is missed,
so levels are floors. Unmarried female couples are counted as solo when no second parent is acknowledged.
Reporting of the item can improve over time, which is why all fertility-treatment births (all_ft) are
tabulated as a comparison: growth beyond all_ft is not explained by better reporting in general.
2014 covers the 47 states + DC using the revised certificate (about 96% of births).

Output: natality_solo_fertility.csv
```

## Results

### `solo_professional_stock.csv`

| year | spm_n | spm_share_all_mothers | spm_share_of_hi_ba_mothers | spm_grad_share | other_hi_ba_grad_share | solo_share_all_mothers | solo_share_ba_mothers | solo_share_nonba_mothers | spm_records | earn_threshold |
|---|---|---|---|---|---|---|---|---|---|---|
| 2005 | 70026.000 | 0.003 | 0.026 | 0.390 | 0.453 | 0.063 | 0.024 | 0.081 | 627 | 75000 |
| 2006 | 75313.000 | 0.003 | 0.027 | 0.436 | 0.451 | 0.068 | 0.026 | 0.088 | 665 | 75000 |
| 2007 | 82372.000 | 0.003 | 0.027 | 0.398 | 0.458 | 0.070 | 0.027 | 0.092 | 743 | 75000 |
| 2008 | 78657.000 | 0.003 | 0.028 | 0.435 | 0.476 | 0.072 | 0.028 | 0.094 | 707 | 75000 |
| 2009 | 91074.000 | 0.003 | 0.030 | 0.445 | 0.484 | 0.080 | 0.030 | 0.106 | 819 | 75000 |
| 2010 | 87485.000 | 0.003 | 0.028 | 0.390 | 0.485 | 0.082 | 0.031 | 0.109 | 791 | 75000 |
| 2011 | 99974.000 | 0.004 | 0.031 | 0.399 | 0.492 | 0.088 | 0.035 | 0.118 | 803 | 75000 |
| 2012 | 91699.000 | 0.003 | 0.028 | 0.440 | 0.498 | 0.089 | 0.034 | 0.121 | 775 | 75000 |
| 2013 | 93806.000 | 0.003 | 0.029 | 0.430 | 0.505 | 0.091 | 0.036 | 0.124 | 784 | 75000 |
| 2014 | 100734.000 | 0.004 | 0.029 | 0.412 | 0.511 | 0.095 | 0.036 | 0.131 | 825 | 75000 |
| 2015 | 105892.000 | 0.004 | 0.029 | 0.470 | 0.517 | 0.097 | 0.038 | 0.135 | 869 | 75000 |
| 2016 | 111583.000 | 0.004 | 0.028 | 0.416 | 0.519 | 0.099 | 0.037 | 0.139 | 940 | 75000 |
| 2017 | 131501.000 | 0.005 | 0.031 | 0.439 | 0.530 | 0.099 | 0.039 | 0.141 | 1057 | 75000 |
| 2018 | 132107.000 | 0.005 | 0.030 | 0.444 | 0.534 | 0.099 | 0.038 | 0.144 | 1076 | 75000 |
| 2019 | 129998.000 | 0.005 | 0.029 | 0.435 | 0.537 | 0.102 | 0.039 | 0.149 | 1021 | 75000 |
| 2021 | 151211.000 | 0.005 | 0.030 | 0.417 | 0.548 | 0.101 | 0.040 | 0.151 | 1209 | 75000 |
| 2022 | 142619.000 | 0.005 | 0.028 | 0.478 | 0.545 | 0.103 | 0.041 | 0.154 | 1201 | 75000 |
| 2023 | 166162.000 | 0.006 | 0.033 | 0.445 | 0.550 | 0.106 | 0.043 | 0.159 | 1266 | 75000 |
| 2024 | 181277.000 | 0.006 | 0.034 | 0.461 | 0.551 | 0.107 | 0.044 | 0.162 | 1392 | 75000 |
| 2005 | 34797.000 | 0.001 | 0.022 | 0.363 | 0.481 | 0.063 | 0.024 | 0.081 | 313 | 100000 |
| 2006 | 38863.000 | 0.001 | 0.024 | 0.497 | 0.477 | 0.068 | 0.026 | 0.088 | 348 | 100000 |
| 2007 | 40563.000 | 0.002 | 0.024 | 0.442 | 0.481 | 0.070 | 0.027 | 0.092 | 372 | 100000 |
| 2008 | 42517.000 | 0.002 | 0.024 | 0.486 | 0.495 | 0.072 | 0.028 | 0.094 | 384 | 100000 |
| 2009 | 48144.000 | 0.002 | 0.025 | 0.531 | 0.506 | 0.080 | 0.030 | 0.106 | 441 | 100000 |
| 2010 | 46756.000 | 0.002 | 0.024 | 0.445 | 0.503 | 0.082 | 0.031 | 0.109 | 431 | 100000 |
| 2011 | 46405.000 | 0.002 | 0.025 | 0.469 | 0.516 | 0.088 | 0.035 | 0.118 | 391 | 100000 |
| 2012 | 45033.000 | 0.002 | 0.023 | 0.466 | 0.521 | 0.089 | 0.034 | 0.121 | 388 | 100000 |
| 2013 | 48384.000 | 0.002 | 0.024 | 0.473 | 0.527 | 0.091 | 0.036 | 0.124 | 424 | 100000 |
| 2014 | 54178.000 | 0.002 | 0.025 | 0.453 | 0.532 | 0.095 | 0.036 | 0.131 | 455 | 100000 |
| 2015 | 55388.000 | 0.002 | 0.025 | 0.486 | 0.544 | 0.097 | 0.038 | 0.135 | 447 | 100000 |
| 2016 | 60658.000 | 0.002 | 0.024 | 0.469 | 0.544 | 0.099 | 0.037 | 0.139 | 523 | 100000 |
| 2017 | 72372.000 | 0.003 | 0.027 | 0.458 | 0.557 | 0.099 | 0.039 | 0.141 | 593 | 100000 |
| 2018 | 71758.000 | 0.003 | 0.025 | 0.506 | 0.563 | 0.099 | 0.038 | 0.144 | 587 | 100000 |
| 2019 | 64893.000 | 0.002 | 0.023 | 0.532 | 0.565 | 0.102 | 0.039 | 0.149 | 544 | 100000 |
| 2021 | 80514.000 | 0.003 | 0.025 | 0.452 | 0.576 | 0.101 | 0.040 | 0.151 | 669 | 100000 |
| 2022 | 79073.000 | 0.003 | 0.024 | 0.481 | 0.560 | 0.103 | 0.041 | 0.154 | 688 | 100000 |
| 2023 | 83649.000 | 0.003 | 0.025 | 0.522 | 0.575 | 0.106 | 0.043 | 0.159 | 669 | 100000 |
| 2024 | 96729.000 | 0.003 | 0.027 | 0.516 | 0.572 | 0.107 | 0.044 | 0.162 | 758 | 100000 |

### `solo_professional_births.csv`

| window | solo_share_births_ba_35plus | solo_share_births_grad_35plus | solo_births_per_year | solo_records | records |
|---|---|---|---|---|---|
| 2005-07 | 0.023 | 0.018 | 8275.333 | 222 | 11589 |
| 2008-10 | 0.024 | 0.018 | 9398.000 | 251 | 12139 |
| 2011-13 | 0.030 | 0.025 | 11240.000 | 273 | 11127 |
| 2014-16 | 0.033 | 0.030 | 13391.667 | 336 | 12035 |
| 2017-19 | 0.035 | 0.029 | 17073.333 | 398 | 14725 |
| 2021-22 | 0.039 | 0.029 | 22463.500 | 337 | 11301 |
| 2023-24 | 0.036 | 0.036 | 22607.500 | 375 | 12372 |

### `partner_split.csv`

| year | mothers | wedge | with_partner | no_partner | n_no_partner | wedge_pct | no_partner_pct | partner_share |
|---|---|---|---|---|---|---|---|---|
| 2005 | 34776579.000 | 101423.000 | 23306.000 | 78117.000 | 688 | 0.292 | 0.225 | 0.230 |
| 2006 | 33919737.000 | 108585.000 | 24066.000 | 84519.000 | 733 | 0.320 | 0.249 | 0.222 |
| 2007 | 33905295.000 | 127255.000 | 33083.000 | 94172.000 | 834 | 0.375 | 0.278 | 0.260 |
| 2008 | 33828331.000 | 108837.000 | 24204.000 | 84633.000 | 764 | 0.322 | 0.250 | 0.222 |
| 2009 | 34001099.000 | 127465.000 | 28183.000 | 99282.000 | 883 | 0.375 | 0.292 | 0.221 |
| 2010 | 33960664.000 | 124828.000 | 28803.000 | 96025.000 | 862 | 0.368 | 0.283 | 0.231 |
| 2011 | 33681552.000 | 138965.000 | 29743.000 | 109222.000 | 869 | 0.413 | 0.324 | 0.214 |
| 2012 | 33448197.000 | 130720.000 | 32242.000 | 98478.000 | 830 | 0.391 | 0.294 | 0.247 |
| 2013 | 33265102.000 | 129250.000 | 28296.000 | 100954.000 | 846 | 0.389 | 0.303 | 0.219 |
| 2014 | 33029144.000 | 144223.000 | 32967.000 | 111256.000 | 900 | 0.437 | 0.337 | 0.229 |
| 2015 | 32979474.000 | 151033.000 | 34729.000 | 116304.000 | 943 | 0.458 | 0.353 | 0.230 |
| 2016 | 32788593.000 | 161127.000 | 38841.000 | 122286.000 | 1015 | 0.491 | 0.373 | 0.241 |
| 2017 | 32705207.000 | 187350.000 | 43828.000 | 143522.000 | 1144 | 0.573 | 0.439 | 0.234 |
| 2018 | 32495279.000 | 188674.000 | 44523.000 | 144151.000 | 1165 | 0.581 | 0.444 | 0.236 |
| 2019 | 32110306.000 | 185597.000 | 44952.000 | 140645.000 | 1086 | 0.578 | 0.438 | 0.242 |
| 2021 | 32310845.000 | 226316.000 | 63954.000 | 162362.000 | 1293 | 0.700 | 0.502 | 0.283 |
| 2022 | 31984195.000 | 219197.000 | 63889.000 | 155308.000 | 1283 | 0.685 | 0.486 | 0.291 |
| 2023 | 31959175.000 | 248980.000 | 72968.000 | 176012.000 | 1345 | 0.779 | 0.551 | 0.293 |
| 2024 | 32101153.000 | 265736.000 | 71838.000 | 193898.000 | 1474 | 0.828 | 0.604 | 0.270 |

### `natality_solo_fertility.csv`

| year | births | births_known_marital | births_known_ft | all_ft | married_ft | unmarried_ft | part_ft | solo_ft | solo_ft_ba | solo_ft_35plus | solo_ft_ivf | solo_ft_drug_iui | nofather_ft | solo_ba | solo_ba35 | solo_ba35_ft | solo_ba40 | solo_ba40_ft |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2014 | 3988076 | 3988076 | 3838389 | 59172 | 54749 | 4423 | 1941 | 2417 | 1587 | 1538 | 1231 | 1082 | 2704 | 22378 | 7081 | 1229 | 2270 | 682 |
| 2017 | 3855500 | 3383894 | 3851789 | 72120 | 59930 | 4846 | 2607 | 2215 | 1453 | 1522 | 1323 | 905 | 2850 | 20590 | 6641 | 1193 | 2123 | 713 |
| 2020 | 3613647 | 3193744 | 3609584 | 73206 | 59044 | 5552 | 2853 | 2603 | 1684 | 1758 | 1672 | 1009 | 3418 | 23655 | 7921 | 1373 | 2497 | 809 |
| 2023 | 3596017 | 3196122 | 3590265 | 88185 | 69609 | 7914 | 4180 | 3576 | 2347 | 2465 | 2566 | 1213 | 4595 | 22962 | 8767 | 1962 | 3047 | 1131 |
| 2024 | 3628934 | 3227288 | 3621633 | 90941 | 71128 | 8184 | 4276 | 3741 | 2410 | 2567 | 2794 | 1178 | 4922 | 22607 | 8916 | 1987 | 3177 | 1234 |
| 2025 | 3612012 | 3218720 | 3594585 | 93545 | 73344 | 8009 | 3884 | 3622 | 2370 | 2503 | 2729 | 1202 | 4915 | 20881 | 8439 | 1953 | 3037 | 1132 |

## Notes and caveats

# Caveats: solo professional mothers

- **A proxy, not single mothers by choice.** No federal survey records donor conception, IVF or how a child
  came to be. The group is never-married, unpartnered, bachelor's+, $100k+ mothers aged 30-54. It includes
  adoptive mothers and women whose child came from a past relationship that never became a marriage, and
  misses divorced or widowed women who later had a child alone.
- **"No partner at home" is not "no partner".** Couples living apart, and co-parents in separate homes,
  count as solo.
- **Small samples.** 300-750 ACS records a year for the $100k group, so year-to-year wiggles of a few
  thousand are noise. Births (panel C) are pooled into 3-year windows (2021-22 is two years).
- **Earnings dip around a birth**, so the births lens uses education and age only, not income.
- **Most of the growth in the count is composition:** there are far more college-educated mothers earning
  $100k+ (in 2024 dollars) than in 2005, while the solo share among them moved only from ~2.2% to ~2.7%.
  Growth among births to degree-holders aged 35+ (2.3% to ~3.7% solo) is the clearer sign of a trend.
- **Rival explanation for panel C:** a rising share of degree-holders' births happen at 35+ for everyone,
  and couples who later marry may still be unmarried and living apart at the birth.
- Income is put in 2024 dollars with ACS ADJUST/ADJINC and CPI-U annual averages; ACS 2005-2007 used a
  different education coding, mapped to the same categories.
- **Outside check (2026-12-28).** US birth certificates: births from fertility treatment to unmarried mothers with no
  acknowledged father rose from 6.3 to 11.6 per 10,000 births, 2014-2024 (1.8x), close to the proxy's growth. UK
  single IVF patients rose from 1,100 to 3,700 (HFEA). Growth is corroborated; the share of the proxy group that used
  a donor is not known and is probably a minority below age 40: 10.7% of 2024 births to degree-holding mothers with no
  acknowledged father report fertility treatment (39% at 40+), and certificates miss about half of IVF births.
- **Live-in partners** are 27% of all never-married bachelor's+ $75k+ mothers aged 18-54 (23% in 2014). Without them
  that group's share of mothers rose 1.8x over 2014-2024 instead of 1.9x.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `build_solo_professional.py`

```python
"""Solo professional mothers: high-earning, college-educated, never-married mothers with no partner at home.

The "single mother by choice" route (donor sperm, IVF or adoption by a woman who never married) is not
recorded in any federal survey, so this is a proxy built from the American Community Survey 1-year PUMS,
2005-2024 (no 2020: experimental weights), person weight PWGTP.

Proxy definition ("solo professional mother", SPM)
--------------------------------------------------
* woman aged 30-54, living with at least one own child under 18 (PAOC 1-3; own = birth, adopted or step);
* never married (MSP = 6);
* no unmarried partner in the household: she is not coded as the householder's unmarried partner, and if
  she is the householder no one in the household is coded as her unmarried partner
  (REL 10 in 2005-07, REL 13 in 2008-09, RELP 13 in 2010-18, RELSHIPP 22/24 from 2019);
* bachelor's degree or higher (SCHL; graduate = master's, professional or doctorate);
* personal earnings (PERNP, wages + self-employment) >= $100,000 in 2024 dollars. PERNP is put into
  survey-year dollars with ADJUST (2005-07) / ADJINC (2008+) and into 2024 dollars with the CPI-U annual
  average. A $75k line is computed too for sensitivity.

Two lenses
----------
* Stock: SPMs as a share of all mothers 30-54 with a child under 18, and as a share of mothers 30-54 with a
  bachelor's+ earning $100k+ (i.e. among high-earning educated mothers, how many are solo).
  Also each group's graduate-degree share and median age.
* Flow: births in the last 12 months (FER = 1, asked of women 15-50) to women aged 35-50 with a
  bachelor's+: the share going to never-married, unpartnered women. Earnings are not used here because
  they dip around a birth. Pooled into 3-year windows to tame sampling noise.

What it cannot see: how the child was conceived. The group also contains women whose child came from a
past relationship that never became a marriage, and it misses divorced or widowed women who later had a
child alone. Women who have never married and live with their child but whose partner lives elsewhere
("living apart together") count as solo.

Outputs: solo_professional_stock.csv, solo_professional_births.csv (this folder).
"""
from pathlib import Path

import polars as pl

DATA = Path(__file__).resolve().parents[1] / "us_public_data" / "acs_full" / "persons"
OUT = Path(__file__).resolve().parent
YEARS = [y for y in range(2005, 2025) if y != 2020]
CPI = {2005: 195.3, 2006: 201.6, 2007: 207.342, 2008: 215.303, 2009: 214.537, 2010: 218.056,
       2011: 224.939, 2012: 229.594, 2013: 232.957, 2014: 236.736, 2015: 237.017, 2016: 240.007,
       2017: 245.120, 2018: 251.107, 2019: 255.657, 2021: 270.970, 2022: 292.655, 2023: 304.702,
       2024: 313.689}


def rel_spec(y):
    if y <= 2007:
        return "REL", 0.0, [10.0]
    if y <= 2009:
        return "REL", 0.0, [13.0]
    if y <= 2018:
        return "RELP", 0.0, [13.0]
    return "RELSHIPP", 20.0, [22.0, 24.0]


def year(y):
    rel, head, partner = rel_spec(y)
    adj = "ADJUST" if y <= 2007 else "ADJINC"
    num = ["PWGTP", "SEX", "AGEP", "MSP", "PAOC", "SCHL", "PERNP", "FER", "r", adj]
    d = (pl.scan_parquet(DATA / f"year={y}/*.parquet")
         .select("SERIALNO", "PWGTP", "SEX", "AGEP", "MSP", "PAOC", "SCHL", "PERNP", "FER", adj,
                 pl.col(rel).alias("r"))
         .with_columns(pl.col(c).cast(pl.Float64, strict=False) for c in num)
         .collect())
    hh_partner = d.filter(pl.col("r").is_in(partner)).select("SERIALNO").unique() \
                  .with_columns(pl.lit(True).alias("hp"))
    ba_code, grad_code = (13, 14) if y <= 2007 else (21, 22)
    w = (d.filter((pl.col("SEX") == 2) & pl.col("AGEP").is_between(30, 54))
         .join(hh_partner, on="SERIALNO", how="left")
         .with_columns(
             partnered=pl.col("r").is_in(partner) | ((pl.col("r") == head) & pl.col("hp").fill_null(False)),
             mother=pl.col("PAOC").is_between(1, 3),
             ba=pl.col("SCHL") >= ba_code,
             grad=pl.col("SCHL") >= grad_code,
             earn24=pl.col("PERNP").fill_null(0) * pl.col(adj) / 1e6 * CPI[2024] / CPI[y],
             birth=pl.col("FER") == 1,
         )
         .with_columns(solo=(pl.col("MSP") == 6) & ~pl.col("partnered")))
    return w.select("PWGTP", "AGEP", "mother", "ba", "grad", "earn24", "birth", "solo", "MSP") \
            .with_columns(pl.lit(y).alias("year"))


def main():
    m = pl.concat([year(y) for y in YEARS])
    W = pl.col("PWGTP")
    stock = []
    for thr in (100_000, 75_000):
        hi = (pl.col("earn24") >= thr)
        moms = m.filter(pl.col("mother"))
        s = (moms.group_by("year").agg(
                (W * (pl.col("solo") & pl.col("ba") & hi)).sum().alias("spm_n"),
                ((W * (pl.col("solo") & pl.col("ba") & hi)).sum() / W.sum()).alias("spm_share_all_mothers"),
                ((W * (pl.col("solo") & pl.col("ba") & hi)).sum()
                 / (W * (pl.col("ba") & hi)).sum()).alias("spm_share_of_hi_ba_mothers"),
                ((W * (pl.col("solo") & pl.col("ba") & hi & pl.col("grad"))).sum()
                 / (W * (pl.col("solo") & pl.col("ba") & hi)).sum()).alias("spm_grad_share"),
                ((W * (~pl.col("solo") & pl.col("ba") & hi & pl.col("grad"))).sum()
                 / (W * (~pl.col("solo") & pl.col("ba") & hi)).sum()).alias("other_hi_ba_grad_share"),
                ((W * pl.col("solo")).sum() / W.sum()).alias("solo_share_all_mothers"),
                ((W * (pl.col("solo") & pl.col("ba"))).sum() / (W * pl.col("ba")).sum())
                .alias("solo_share_ba_mothers"),
                ((W * (pl.col("solo") & ~pl.col("ba"))).sum() / (W * ~pl.col("ba")).sum())
                .alias("solo_share_nonba_mothers"),
                (pl.col("solo") & pl.col("ba") & hi).sum().alias("spm_records"))
             .with_columns(pl.lit(thr).alias("earn_threshold")))
        stock.append(s)
    stock = pl.concat(stock).sort("earn_threshold", "year")
    stock.write_csv(OUT / "solo_professional_stock.csv", float_precision=5)

    # flow: births in the last year to women 35-50 with BA+, pooled 3-year windows
    b = (m.filter(pl.col("birth") & pl.col("ba") & pl.col("AGEP").is_between(35, 50))
         .with_columns(window=pl.col("year").map_elements(
             lambda y: {2005: "2005-07", 2006: "2005-07", 2007: "2005-07", 2008: "2008-10", 2009: "2008-10",
                        2010: "2008-10", 2011: "2011-13", 2012: "2011-13", 2013: "2011-13", 2014: "2014-16",
                        2015: "2014-16", 2016: "2014-16", 2017: "2017-19", 2018: "2017-19", 2019: "2017-19",
                        2021: "2021-22", 2022: "2021-22", 2023: "2023-24", 2024: "2023-24"}[y],
             return_dtype=pl.Utf8)))
    births = (b.group_by("window").agg(
                ((W * pl.col("solo")).sum() / W.sum()).alias("solo_share_births_ba_35plus"),
                ((W * (pl.col("solo") & pl.col("grad"))).sum() / (W * pl.col("grad")).sum())
                .alias("solo_share_births_grad_35plus"),
                ((W * pl.col("solo")).sum() / pl.col("year").n_unique()).alias("solo_births_per_year"),
                pl.col("solo").sum().alias("solo_records"), pl.len().alias("records"))
              .sort("window"))
    births.write_csv(OUT / "solo_professional_births.csv", float_precision=5)
    with pl.Config(tbl_rows=50, tbl_cols=12, tbl_width_chars=220):
        print(stock)
        print(births)


if __name__ == "__main__":
    main()
```

### `solo_professional_chart.py`

```python
"""Chart: solo professional mothers (never married, no partner at home, bachelor's+, earning $100k+), 2005-2024.

Reads the CSVs from build_solo_professional.py, whose docstring is the full method (ACS 1-year PUMS
2005-2024 without 2020; proxy definition; earnings in 2024 dollars via ADJUST/ADJINC and CPI-U).

Panels
  A  Number of solo professional mothers (women 30-54 with own child under 18), $100k and $75k lines.
  B  Share of mothers 30-54 who are never married with no partner at home: no degree, bachelor's+,
     and bachelor's+ earning $100k+.
  C  Births in the last 12 months to women 35-50 with a bachelor's+: share to never-married, unpartnered
     women, 3-year pooled windows; all bachelor's+ vs graduate degree.

Outputs: Substack Notes/Unwatermarked graphs/solo_professional_mothers.png and the watermarked
Substack Notes/solo_professional_mothers_wm.png.
"""
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import polars as pl

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs/solo_professional_mothers.png"
WM = NOTES / "solo_professional_mothers_wm.png"


def main():
    pb.apply()
    st = pl.read_csv(HERE / "solo_professional_stock.csv")
    bi = pl.read_csv(HERE / "solo_professional_births.csv").sort("window")
    s100 = st.filter(pl.col("earn_threshold") == 100_000).sort("year")
    s75 = st.filter(pl.col("earn_threshold") == 75_000).sort("year")

    fig, axs = plt.subplots(1, 3, figsize=(15, 7.4), gridspec_kw=dict(width_ratios=[1, 1, 1.05]))
    fig.subplots_adjust(left=0.05, right=0.97, top=0.76, bottom=0.25, wspace=0.42)

    # A: counts
    ax = axs[0]
    for d, col, lab, lw in ((s75, pb.GRAYS[0], "Earning $75k+", 2), (s100, pb.RED, "Earning $100k+", 2.6)):
        y = d["spm_n"].to_numpy() / 1000
        ax.plot(d["year"], y, color=col, lw=lw)
        ax.text(2024.4, y[-1], f"{y[-1]:.0f}k", fontsize=11, va="center", fontweight=700, color=pb.INK)
        ax.annotate(f"{y[0]:.0f}k", (2005, y[0]), xytext=(0, 8), textcoords="offset points", ha="center",
                    fontsize=10.5, color=pb.INK)
        ax.text(2012.5, y[7] + (16 if col != pb.RED else -16), lab, fontsize=10.5, color=pb.INK, ha="center",
                fontweight=700 if col == pb.RED else 400)
    ax.set_ylim(0, 200)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}k")
    g = s100["spm_grad_share"].to_numpy()[-3:].mean() * 100
    o = s100["other_hi_ba_grad_share"].to_numpy()[-3:].mean() * 100
    ax.text(0.0, -0.1, f"{g:.0f}% hold a graduate degree (2022–24), vs {o:.0f}% of\n"
            "married or partnered mothers with the same degree and pay.", transform=ax.transAxes,
            fontsize=9.5, color=pb.INK2, va="top", linespacing=1.4)
    ax.set_title("A  Solo professional mothers, number", loc="left", fontweight=700, fontsize=12.5)

    # B: solo share by group
    ax = axs[1]
    lines = ((s100["solo_share_nonba_mothers"], pb.GRAYS[1], "No degree", 2),
             (s100["solo_share_ba_mothers"], pb.NAVY, "Bachelor's+", 2),
             (s100["spm_share_of_hi_ba_mothers"], pb.RED, "Bachelor's+,\n$100k+", 2.6))
    for v, col, lab, lw in lines:
        y = v.to_numpy() * 100
        ax.plot(s100["year"], y, color=col, lw=lw)
        ax.text(2024.4, y[-1] + (0.45 if col == pb.NAVY else -0.55 if col == pb.RED else 0), f"{lab}  {y[-1]:.1f}%",
                fontsize=10.5, va="center", color=pb.INK, fontweight=700 if col == pb.RED else 400,
                linespacing=1.1)
        off = {pb.GRAYS[1]: 7, pb.NAVY: 7, pb.RED: -14}[col]
        ax.annotate(f"{y[0]:.1f}%", (2005, y[0]), xytext=(0, off), textcoords="offset points", ha="center",
                    fontsize=10, color=pb.INK)
    ax.set_ylim(0, 18)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
    ax.set_title("B  Share never married, no partner at home", loc="left", fontweight=700, fontsize=12.5)

    # C: births
    ax = axs[2]
    x = np.arange(len(bi))
    ba = bi["solo_share_births_ba_35plus"].to_numpy() * 100
    gr = bi["solo_share_births_grad_35plus"].to_numpy() * 100
    ax.bar(x - 0.2, ba, width=0.38, color=pb.RED, label="Bachelor's+")
    ax.bar(x + 0.2, gr, width=0.38, color=pb.GRAYS[1], label="Graduate degree")
    for i, (a, b) in enumerate(zip(ba, gr)):
        ax.text(i - 0.2, a + 0.08, f"{a:.1f}", ha="center", fontsize=9, fontweight=700, color=pb.INK)
        ax.text(i + 0.2, b + 0.08, f"{b:.1f}", ha="center", fontsize=9, color=pb.INK)
    ax.set_xticks(x, [w.replace("-", "–\n") for w in bi["window"].to_list()], fontsize=9.5)
    ax.set_ylim(0, 5)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
    ax.legend(frameon=False, loc="upper left", fontsize=10)
    n0, n1 = bi["solo_births_per_year"][0] / 1000, bi["solo_births_per_year"][-1] / 1000
    ax.text(0.0, -0.14, f"About {n1:.0f}k such births a year in 2023–24, up from {n0:.0f}k in 2005–07.",
            transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="top")
    ax.set_title("C  Births to degree-holders 35+ that are solo", loc="left", fontweight=700, fontsize=12.5)

    for ax in axs[:2]:
        ax.set_xlim(2004, 2024)
        ax.set_xticks([2005, 2010, 2015, 2024])
        ax.tick_params(labelsize=10)

    r = s100["spm_share_all_mothers"][-1]
    fig.text(0.05, 0.94, f"Solo professional mothers nearly tripled since 2005, but they are still about 1 in "
             f"{round(1 / r, -2):.0f} mothers", fontsize=18, fontweight=700, color=pb.INK)
    fig.text(0.05, 0.895,
             "Women aged 30–54 living with their own child under 18 who have never married, have no partner "
             "living with them, hold a bachelor's degree or\nhigher and earn at least $100,000 (2024 dollars). "
             "A proxy for single mothers by choice: surveys do not record donor conception or IVF.",
             fontsize=11.5, color=pb.INK2, va="top", linespacing=1.4)
    fig.text(0.05, 0.02,
             "Includes adoptive mothers, and mothers whose child came from a past unmarried relationship; misses "
             "divorced or widowed women who later had a child alone. Earnings = wages + self-employment.\n"
             "C: births in the past 12 months, mothers aged 35–50, pooled 3-year windows (2021–22 is two years; "
             "no 2020). Source: Census Bureau American Community Survey 1-year PUMS 2005–2024. Own tabulation.",
             fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.45)

    fig.savefig(RAW, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)],
                   check=True, env=os.environ)
    print(WM)


if __name__ == "__main__":
    main()
```

### `check_partner_split.py`

```python
"""Answers "are the never-married BA+ $75k+ mothers just couples who never married?"

Splits the never-married, bachelor's+, own earnings >= $75k (2024 dollars) mothers aged 18-54 with an own
child under 18 (ACS 1-year PUMS; the navy wedge on the 2000-2024 chart) into those with an unmarried
partner in the household and those without. Partner codes, education and earnings as in
build_solo_professional.py. A partner is seen only if he/she is the householder's partner, so couples in
subfamilies and couples living apart fall in "no partner". Output: partner_split.csv.
"""
from concurrent.futures import ThreadPoolExecutor
import polars as pl
from build_solo_professional import CPI, DATA, OUT, rel_spec

def year(y):
    rel, head, partner = rel_spec(y)
    adj = "ADJUST" if y <= 2007 else "ADJINC"
    c = ["PWGTP", "SEX", "AGEP", "MSP", "PAOC", "SCHL", "PERNP", adj, "r"]
    d = (pl.scan_parquet(DATA / f"year={y}/*.parquet")
         .select("SERIALNO", *c[:-1], pl.col(rel).alias("r"))
         .with_columns(pl.col(x).cast(pl.Float64, strict=False) for x in c).collect())
    hp = d.filter(pl.col("r").is_in(partner)).select("SERIALNO").unique().with_columns(hp=pl.lit(True))
    m = (d.filter((pl.col("SEX") == 2) & pl.col("AGEP").is_between(18, 54) & pl.col("PAOC").is_between(1, 3))
         .join(hp, on="SERIALNO", how="left")
         .with_columns(part=pl.col("r").is_in(partner) | ((pl.col("r") == head) & pl.col("hp").fill_null(False)),
                       e=pl.col("PERNP").fill_null(0) * pl.col(adj) / 1e6 * CPI[2024] / CPI[y]))
    w = pl.col("PWGTP")
    g = (pl.col("MSP") == 6) & (pl.col("SCHL") >= (13 if y <= 2007 else 21)) & (pl.col("e") >= 75000)
    return m.select(pl.lit(y).alias("year"), w.sum().alias("mothers"), (w * g).sum().alias("wedge"),
                    (w * (g & pl.col("part"))).sum().alias("with_partner"),
                    (w * (g & ~pl.col("part"))).sum().alias("no_partner"),
                    (g & ~pl.col("part")).sum().alias("n_no_partner"))

if __name__ == "__main__":
    with ThreadPoolExecutor(3) as ex:
        t = pl.concat(list(ex.map(year, [y for y in CPI])))
    t = t.with_columns(wedge_pct=pl.col("wedge") / pl.col("mothers") * 100,
                       no_partner_pct=pl.col("no_partner") / pl.col("mothers") * 100,
                       partner_share=pl.col("with_partner") / pl.col("wedge"))
    t.write_csv(OUT / "partner_split.csv", float_precision=4)
    with pl.Config(tbl_rows=30, tbl_cols=12, tbl_width_chars=160): print(t)
```

### `natality_solo_fertility.py`

```python
"""US births from fertility treatment to unmarried mothers with no acknowledged father, 2014-2025.

A direct check on the "single mothers by choice are growing" claim that does not use income or education.

Data: CDC/NCHS public-use natality files (every registered US birth), us_public_data/natality/raw/: the original
fixed-width NatYYYYus.zip (from CDC, or NBER's copy) or, for 2023-24, NBER's CSV conversion natalityYYYYus.zip.
Fixed-width positions from the 2014 and 2024 User Guides: MAGER 75-76, RESTATUS 104, MAR_P 119 (paternity
acknowledged: Y/N/U/X = not applicable), DMAR 120 (1 married, 2 unmarried, blank = not reported), MEDUC 124
(6-8 = bachelor's+), FAGECOMB 147-148 (99 = father's age unknown/not stated), RF_INFTR 325 (infertility
treatment used), RF_FEDRG 326 (fertility drugs, artificial or intrauterine insemination), RF_ARTEC 327 (IVF etc.).

Measures (births to US residents, RESTATUS 1-3)
  solo_ft    infertility treatment = Y, unmarried, paternity NOT acknowledged (MAR_P = N)
  part_ft    infertility treatment = Y, unmarried, paternity acknowledged (MAR_P = Y): unmarried couples
  nofather_ft  infertility treatment = Y and father's age missing, whatever the marital status. This one
             includes California in every year.
California stopped releasing marital status in 2017, so its births drop out of solo_ft/part_ft from then on.
Compare 2017 onward for those, or use the share of births with known marital status.

  solo_ba, solo_ba35, solo_ba40 (and _ft)  ALL births to unmarried bachelor's+ mothers with no acknowledged
             father (any age, 35+, 40+), and how many report treatment: tests how much of the group is donor-type.
Limits: infertility treatment is under-reported on birth certificates, and at-home insemination is missed,
so levels are floors. Unmarried female couples are counted as solo when no second parent is acknowledged.
Reporting of the item can improve over time, which is why all fertility-treatment births (all_ft) are
tabulated as a comparison: growth beyond all_ft is not explained by better reporting in general.
2014 covers the 47 states + DC using the revised certificate (about 96% of births).

Output: natality_solo_fertility.csv
"""
import csv
import subprocess
import sys
from collections import Counter
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

RAW = Path(__file__).resolve().parents[1] / "us_public_data/natality/raw"
OUT = Path(__file__).resolve().parent / "natality_solo_fertility.csv"


def tab(y):
    # count distinct combinations of the needed columns; the unpacked file never touches disk
    raw = RAW / f"Nat{y}us.zip"
    if raw.exists():
        prog = ("$c{substr($_,74,2).substr($_,103,1).substr($_,118,2).substr($_,123,1).substr($_,146,2)"
                ".substr($_,324,3)}++;")
    else:
        raw = RAW / f"natality{y}us.zip"
        head = subprocess.run(f"unzip -p '{raw}' | head -1", shell=True, capture_output=True, text=True).stdout
        names = [h.strip().strip('"').lower() for h in head.split(",")]
        idx = ",".join(str(names.index(c)) for c in ("mager", "restatus", "mar_p", "dmar", "meduc", "fagecomb",
                                                     "rf_inftr", "rf_fedrg", "rf_artec"))
        prog = (f"next if $.==1; tr/\"//d; @f=split(/,/,$_,-1); "
                f"$c{{sprintf('%2s%1s%1s%1s%1s%2s%1s%1s%1s',@f[{idx}])}}++;")
    cmd = f"unzip -p '{raw}' | LC_ALL=C perl -ne '" + prog.replace("'", "'\\''") + \
          " END{print \"$c{$_}\\t$_\\n\" for keys %c}'"
    r = Counter(year=y)
    for line in subprocess.run(["bash", "-o", "pipefail", "-c", cmd], capture_output=True, text=True,
                               check=True).stdout.splitlines():
        n, k = line.split("\t", 1)
        n, k = int(n), k.ljust(11)
        age, res, pat, mar, edu, fage, ft, drug, art = (k[0:2], k[2], k[3], k[4], k[5], k[6:8], k[8], k[9], k[10])
        if res not in "123":
            continue
        ba, old = edu in "678", int(age) >= 35
        r["births"] += n
        r["births_known_marital"] += n * (mar in "12")
        r["births_known_ft"] += n * (ft in "YN")
        if ba and mar == "2" and pat == "N" and ft in "YN":   # denominators: every no-father birth, treated or not
            r["solo_ba"] += n
            r["solo_ba35"] += n * old
            r["solo_ba40"] += n * (int(age) >= 40)
            r["solo_ba35_ft"] += n * (old and ft == "Y")
            r["solo_ba40_ft"] += n * (int(age) >= 40 and ft == "Y")
        if ft != "Y":
            continue
        r["all_ft"] += n
        r["married_ft"] += n * (mar == "1")
        r["nofather_ft"] += n * (fage == "99")
        if mar == "2":
            r["unmarried_ft"] += n
            r["part_ft"] += n * (pat == "Y")
            if pat == "N":
                r["solo_ft"] += n
                r["solo_ft_ba"] += n * ba
                r["solo_ft_35plus"] += n * old
                r["solo_ft_ivf"] += n * (art == "Y")
                r["solo_ft_drug_iui"] += n * (drug == "Y")
    return r


if __name__ == "__main__":
    years = sorted({int("".join(filter(str.isdigit, p.name))) for p in RAW.glob("*us.zip")} - {2016})  # 2016 zip: unsupported compression
    if len(sys.argv) > 1:
        years = [int(a) for a in sys.argv[1:]]
    with ThreadPoolExecutor(6) as ex:
        rows = list(ex.map(tab, years))
    cols = ["year", "births", "births_known_marital", "births_known_ft", "all_ft", "married_ft", "unmarried_ft",
            "part_ft", "solo_ft", "solo_ft_ba", "solo_ft_35plus", "solo_ft_ivf", "solo_ft_drug_iui", "nofather_ft",
            "solo_ba", "solo_ba35", "solo_ba35_ft", "solo_ba40", "solo_ba40_ft"]
    with open(OUT, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(cols)
        w.writerows([[r[c] for c in cols] for r in rows])
    print(OUT.read_text())
```
