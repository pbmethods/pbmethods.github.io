# US women's family sizes in 1976 and 2025, for college graduates and all women, and how much marrying later and opting out of marriage account for (CPS, SIPP, Geruso fecundity curve)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-28.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/marriage-delay/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `marriage_delay_data.py`

```text
How much of the US fertility drop comes from marrying later? Geruso fecundity curve + two accounting tests.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_data.py
Writes marriage_delay_{curve,sim,cohort,orders,period,explained}.csv next to this script.

METHOD
1. Curve. Geruso, LoPalo & Spears (2023), "Age and Infertility Revisited", Appendix Figure A4: monthly probability of
   starting a pregnancy that ends in a live birth, married non-contracepting women, 62 low- and middle-income countries
   (DHS). Read off the published figure by pixel position (about +/-0.001 a month). The figure is MONTHLY. A 12-month
   chance is 1-(1-p)^12, not 12p: 52% at 20, 30% at 30, 19% at 35.
2. Biology-only simulation (exact month-by-month recursion, no random draws). A woman starts at age S, never
   contracepts until she has the number of children she wants, then stops. Each month at risk she starts a live-birth
   pregnancy with probability f(age); each birth takes 9 months plus 9 months before she is at risk again (6 and 18
   as sensitivity). No sterility differences between women, no divorce. Two levels for f:
     as-measured: the Geruso curve itself (all non-contracepting wives, including couples not trying).
     trying:      Geruso's age shape, scaled so age 29 matches couples actively trying: 0.25 clinical pregnancies per
                  cycle x 0.88 surviving = 0.22 a month, capped at 0.25. An optimistic bound: healthy couples only.
3. Completed families, by age at first marriage. Women 40-49 in the June 1976 CPS (born about 1927-36; children ever
   born FREVER, age at first marriage MHAGEMAR1 in months, weight FRSUPPWT) and in SIPP 2025 (born about 1975-84;
   TCEB, first wedding year TMAR1_YR, weight WPFINWGT). Mean children = sum over k of P(at least k children), so the
   drop splits exactly by birth order. Kitagawa decomposition over age-at-first-marriage groups (incl. never married):
     timing part = sum (share76 - share25) x average of the two group means
     rate part   = sum (mean76 - mean25) x average of the two shares
   Selection: women who want fewer children marry later, so the timing part is an UPPER bound on what later marriage
   causes. Intervals: 400 bootstrap resamples of women.
4. Yearly birth rates. TFR in 1970, 1980 and 2007 vs 2024 from NCHS age-specific birth rates for all women and for
   unmarried women (NVSR 64-12 Tables 4 and 16; NVSR 75-2 Tables 2 and 7), with the share of women currently married
   (incl. separated) from the 1970/1980 census (IPUMS) and ACS 2007/2024. Marital rate = (all - unmarried share x
   unmarried rate) / married share. Same Kitagawa split: share of women married at each age vs birth rates within
   marriage and outside it. Married share here mixes later marriage, never marrying and divorce.
```

### `marriage_delay_split.py`

```text
Splits the US fertility drop into marrying later, never marrying, divorce, and birth rates.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_split.py
Writes marriage_delay_split.csv. Uses the birth rates and samples defined in marriage_delay_data.py.

METHOD
Births per woman (TFR). At each age band a, the share of women currently married is written as P x G(a) x C(a):
  P     share who ever marry: ever-married share at 45-49 that year (1 - never marrying)
  G(a)  timing: share ever married by age a, divided by P
  C(a)  share of ever-married women still in a marriage (divorce, widowhood)
Birth rate at age a = P G C x marital rate + (1 - P G C) x unmarried rate. The change in TFR between two years is
shared among five factors (P, G, C, marital rates, unmarried rates) by Shapley value: each factor's effect of moving
from its old to its new level, averaged over every order in which the five could be switched. Parts sum to the drop.
Sensitivity: women now in their 20s may end up marrying less than today's 45-49s, so P is also set to 0.75 and 0.70
for 2024, with G = min(1, ever married by a / P).
Completed families (women 40-49, 1976 CPS vs 2025 SIPP). Four factors, same Shapley rule: share never married; mix of
ages at first marriage among those who married; average children at each marriage age; average children of never-married
women (which rose, so it offsets part of the drop; column unmarried_rates).
Selection applies throughout: women who want fewer children marry later or not at all.
```

### `marriage_delay_firstbirth.py`

```text
Does age at first birth tell a different story from age at first marriage? Same women, same split.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_firstbirth.py
Writes marriage_delay_firstbirth.csv.

METHOD
Women 40-49 in SIPP 2025, against the generation that was 40-49 in 1976 (born 1927-36), taken from the June 1980 CPS at
ages 44-53: the 1976 file records only the most recent birth (FRBIRTHY), while 1980 has the first (FRBIRTHY1). Age at
first birth = first child's birth year minus (survey year - age), accurate to about a year. 2025: earliest TCBYR_*.
The drop in average children is split by the same Shapley rule as marriage_delay_split.py, once by age at first marriage
(never married apart) and once by age at first birth (childless apart).
```

### `marriage_delay_grads.py`

```text
The marriage-delay chart's numbers for women with a bachelor's degree or more (and, for comparison, without one).

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_grads.py
Writes marriage_delay_grads.csv (one row per education group).

METHOD
Women 40-49 in the June 1976 CPS and SIPP 2025, as in marriage_delay_data.py, split by schooling: a degree is four or
more years of college in 1976 (EDUC >= 110) and a bachelor's or higher in 2025 (EEDUC >= 43). For each group: share with
0, 1, 2, 3, 4, 5+ children ever born, and the four-factor Shapley split of the drop in average children from
marriage_delay_split.py (marrying later; fewer children at the same marriage age; more women never marrying; change in
never-married women's children). Intervals: 300 bootstrap resamples of women.
Median age at first birth, mothers only: the 1976 file records only the latest birth, so the older generation (born
1927-36) comes from the June 1980 CPS at ages 44-53, as in marriage_delay_firstbirth.py; 2025 from SIPP.
```

### `marriage_delay_chart.py`

```text
Charts: family sizes in 1976 vs 2025, and what marrying later and opting out account for. One for college graduates, one for all women.

Run after marriage_delay_data.py, marriage_delay_split.py and marriage_delay_grads.py:
  uv run --with matplotlib,pillow,fonttools,pandas,scipy python notebooks/fertility/marriage_delay_chart.py

marriage_delay_fertility.png: women with a bachelor's degree (four or more years of college in 1976).
marriage_delay_fertility_all.png: all women. Numbers for both, and for women without a degree, are in marriage_delay_grads.csv.
A. Number of children ever born, women 40-49, June 1976 CPS vs SIPP 2025.
B. Geruso et al. (2023) Appendix Fig. A4, monthly probabilities turned into 12-month chances, 1-(1-p)^12. Shaded: the
   part of the curve between the median ages at first birth of the two groups' mothers (the older from the June 1980 CPS
   for the same generation, born 1927-36, the newer from SIPP 2025: graduates 24 and 30, all women 22 and 27), as a share
   of the whole area from the first of those ages to 50, using the monthly
   rate. The curve itself is for wives in 62 low- and middle-income countries, not for US women.
C. The drop in average children between the two groups in A, split into smaller families among women who marry
   (marrying later, and fewer children at the same marriage age) and opting out of marriage (more women never marrying,
   partly offset by never-married women having more children than they used to). Shapley split, see
   marriage_delay_grads.py.
```

## Results

### `marriage_delay_curve.csv`

| age | monthly | annual |
|---|---|---|
| 15 | 0.044 | 0.421 |
| 16 | 0.049 | 0.453 |
| 17 | 0.055 | 0.493 |
| 18 | 0.058 | 0.512 |
| 19 | 0.060 | 0.525 |
| 20 | 0.060 | 0.524 |
| 21 | 0.058 | 0.512 |
| 22 | 0.055 | 0.492 |
| 23 | 0.051 | 0.468 |
| 24 | 0.048 | 0.442 |
| 25 | 0.044 | 0.421 |
| 26 | 0.041 | 0.393 |
| 27 | 0.038 | 0.370 |
| 28 | 0.035 | 0.348 |
| 29 | 0.032 | 0.325 |
| 30 | 0.029 | 0.301 |
| 31 | 0.027 | 0.277 |
| 32 | 0.024 | 0.253 |
| 33 | 0.022 | 0.231 |
| 34 | 0.019 | 0.209 |
| 35 | 0.017 | 0.186 |
| 36 | 0.015 | 0.162 |
| 37 | 0.012 | 0.137 |
| 38 | 0.010 | 0.118 |
| 39 | 0.009 | 0.099 |
| 40 | 0.007 | 0.080 |
| 41 | 0.005 | 0.062 |
| 42 | 0.004 | 0.045 |
| 43 | 0.003 | 0.035 |
| 44 | 0.002 | 0.025 |
| 45 | 0.001 | 0.015 |
| 46 | 0.001 | 0.011 |
| 47 | 0.001 | 0.006 |
| 48 | 0.000 | 0.004 |
| 49 | 0.000 | 0.002 |

### `marriage_delay_sim.csv`

| level | gap | start | max_births | p1 | p2 | p3 | p4 | p5 | p6 |
|---|---|---|---|---|---|---|---|---|---|
| as-measured | 6 | 18 | 5.985 | 1.000 | 0.998 | 0.987 | 0.940 | 0.819 | 0.613 |
| as-measured | 6 | 21 | 4.817 | 0.999 | 0.990 | 0.941 | 0.805 | 0.575 | 0.321 |
| as-measured | 6 | 24 | 3.710 | 0.994 | 0.949 | 0.803 | 0.548 | 0.280 | 0.103 |
| as-measured | 6 | 27 | 2.737 | 0.973 | 0.835 | 0.558 | 0.265 | 0.086 | 0.018 |
| as-measured | 6 | 30 | 1.904 | 0.906 | 0.619 | 0.282 | 0.081 | 0.014 | 0.002 |
| as-measured | 6 | 33 | 1.219 | 0.761 | 0.351 | 0.092 | 0.014 | 0.001 | 0.000 |
| as-measured | 6 | 36 | 0.690 | 0.535 | 0.136 | 0.017 | 0.001 | 0.000 | 0.000 |
| as-measured | 6 | 39 | 0.330 | 0.295 | 0.033 | 0.002 | 0.000 | 0.000 | 0.000 |
| as-measured | 9 | 19 | 5.253 | 1.000 | 0.997 | 0.974 | 0.887 | 0.694 | 0.429 |
| as-measured | 9 | 22 | 4.190 | 0.998 | 0.980 | 0.894 | 0.688 | 0.404 | 0.169 |
| as-measured | 9 | 25 | 3.209 | 0.990 | 0.916 | 0.705 | 0.400 | 0.154 | 0.038 |
| as-measured | 9 | 28 | 2.345 | 0.957 | 0.762 | 0.431 | 0.156 | 0.034 | 0.004 |
| as-measured | 9 | 31 | 1.605 | 0.867 | 0.515 | 0.182 | 0.036 | 0.004 | 0.000 |
| as-measured | 9 | 34 | 1.001 | 0.693 | 0.256 | 0.048 | 0.004 | 0.000 | 0.000 |
| as-measured | 9 | 37 | 0.544 | 0.453 | 0.084 | 0.007 | 0.000 | 0.000 | 0.000 |
| as-measured | 9 | 40 | 0.242 | 0.225 | 0.016 | 0.000 | 0.000 | 0.000 | 0.000 |
| as-measured | 18 | 20 | 4.179 | 1.000 | 0.991 | 0.928 | 0.721 | 0.390 | 0.126 |
| as-measured | 18 | 23 | 3.344 | 0.997 | 0.956 | 0.777 | 0.441 | 0.146 | 0.025 |
| as-measured | 18 | 26 | 2.574 | 0.983 | 0.851 | 0.521 | 0.184 | 0.032 | 0.002 |
| as-measured | 18 | 29 | 1.885 | 0.935 | 0.646 | 0.253 | 0.047 | 0.004 | 0.000 |
| as-measured | 18 | 32 | 1.284 | 0.819 | 0.380 | 0.079 | 0.006 | 0.000 | 0.000 |
| as-measured | 18 | 35 | 0.787 | 0.617 | 0.156 | 0.014 | 0.000 | 0.000 | 0.000 |
| as-measured | 18 | 38 | 0.414 | 0.373 | 0.040 | 0.001 | 0.000 | 0.000 | 0.000 |
| trying | 6 | 18 | 14.247 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 6 | 21 | 12.559 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 6 | 24 | 10.571 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 6 | 27 | 8.571 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.994 |
| trying | 6 | 30 | 6.596 | 1.000 | 1.000 | 1.000 | 0.996 | 0.961 | 0.821 |
| trying | 6 | 33 | 4.751 | 1.000 | 0.998 | 0.977 | 0.863 | 0.585 | 0.255 |
| trying | 6 | 36 | 3.089 | 0.995 | 0.937 | 0.706 | 0.345 | 0.093 | 0.013 |
| trying | 6 | 39 | 1.712 | 0.912 | 0.574 | 0.194 | 0.031 | 0.002 | 0.000 |
| trying | 9 | 19 | 12.213 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 9 | 22 | 10.500 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 9 | 25 | 8.786 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.999 |
| trying | 9 | 28 | 7.071 | 1.000 | 1.000 | 1.000 | 1.000 | 0.992 | 0.928 |
| trying | 9 | 31 | 5.397 | 1.000 | 1.000 | 0.997 | 0.965 | 0.803 | 0.460 |
| trying | 9 | 34 | 3.834 | 1.000 | 0.991 | 0.909 | 0.627 | 0.253 | 0.049 |
| trying | 9 | 37 | 2.429 | 0.985 | 0.840 | 0.463 | 0.126 | 0.015 | 0.001 |
| trying | 9 | 40 | 1.278 | 0.829 | 0.375 | 0.070 | 0.005 | 0.000 | 0.000 |
| trying | 18 | 20 | 8.640 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| trying | 18 | 23 | 7.439 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.990 |
| trying | 18 | 26 | 6.238 | 1.000 | 1.000 | 1.000 | 1.000 | 0.983 | 0.816 |
| trying | 18 | 29 | 5.039 | 1.000 | 1.000 | 0.999 | 0.972 | 0.746 | 0.285 |
| trying | 18 | 32 | 3.869 | 1.000 | 0.999 | 0.958 | 0.677 | 0.214 | 0.020 |
| trying | 18 | 35 | 2.760 | 0.999 | 0.950 | 0.629 | 0.170 | 0.012 | 0.000 |
| trying | 18 | 38 | 1.746 | 0.961 | 0.626 | 0.151 | 0.009 | 0.000 | 0.000 |

_Every 3th row of 138 shown; full file: [marriage_delay_sim.csv](marriage_delay_sim.csv)._

### `marriage_delay_cohort.csv`

| group | share76 | share25 | kids76 | kids25 | p3_76 | p3_25 | n76 | n25 |
|---|---|---|---|---|---|---|---|---|
| Under 20 | 0.429 | 0.088 | 3.571 | 2.538 | 0.657 | 0.463 | 2999 | 159 |
| 20-22 | 0.293 | 0.141 | 3.160 | 2.271 | 0.600 | 0.381 | 2039 | 262 |
| 23-25 | 0.130 | 0.148 | 2.947 | 2.206 | 0.537 | 0.394 | 915 | 268 |
| 26-29 | 0.061 | 0.184 | 2.465 | 2.098 | 0.447 | 0.321 | 426 | 332 |
| 30+ | 0.045 | 0.250 | 1.606 | 1.746 | 0.269 | 0.213 | 315 | 439 |
| Never married | 0.042 | 0.188 | 0.533 | 1.274 | 0.080 | 0.213 | 295 | 322 |

### `marriage_delay_orders.csv`

| order | p76 | p25 | drop | timing |
|---|---|---|---|---|
| 1 | 0.892 | 0.801 | 0.091 | 0.133 |
| 2 | 0.796 | 0.628 | 0.168 | 0.157 |
| 3 | 0.571 | 0.306 | 0.265 | 0.139 |
| 4 | 0.352 | 0.129 | 0.223 | 0.099 |
| 5 | 0.208 | 0.050 | 0.157 | 0.056 |
| 6+ | 0.268 | 0.020 | 0.248 | 0.067 |

### `marriage_delay_period.csv`

| base | tfr | tfr24 | drop | marriage | marital_rates | unmarried_rates | marriage_share | tfr24_with_old_marriage |
|---|---|---|---|---|---|---|---|---|
| 1970 | 2.474 | 1.599 | 0.876 | 0.960 | 0.007 | -0.092 | 1.096 | 2.340 |
| 1980 | 1.834 | 1.599 | 0.235 | 0.600 | -0.263 | -0.101 | 2.548 | 2.126 |
| 2007 | 2.117 | 1.599 | 0.518 | 0.168 | 0.031 | 0.319 | 0.324 | 1.765 |

### `marriage_delay_explained.csv`

| test | share | lo | hi |
|---|---|---|---|
| TFR 1970-2024 | 1.096 | 0.847 | 1.346 |
| completed 1976-2025 | 0.564 | 0.318 | 0.809 |
| TFR 2007-2024 | 0.324 | 0.321 | 0.327 |

### `marriage_delay_split.csv`

| test | P2024 | old | new | drop | never | later | divorce | marital_rates | unmarried_rates |
|---|---|---|---|---|---|---|---|---|---|
| TFR 1970-2024 | 0.835 | 2.474 | 1.599 | 0.876 | 0.130 | 0.826 | 0.012 | 0.002 | -0.094 |
| TFR 1970-2024 | 0.750 | 2.474 | 1.598 | 0.876 | 0.235 | 0.727 | 0.012 | -0.003 | -0.096 |
| TFR 1970-2024 | 0.700 | 2.474 | 1.595 | 0.879 | 0.301 | 0.668 | 0.012 | -0.005 | -0.097 |
| TFR 1980-2024 | 0.835 | 1.834 | 1.599 | 0.235 | 0.105 | 0.532 | -0.035 | -0.265 | -0.102 |
| TFR 1980-2024 | 0.750 | 1.834 | 1.598 | 0.236 | 0.188 | 0.452 | -0.035 | -0.266 | -0.103 |
| TFR 1980-2024 | 0.700 | 1.834 | 1.595 | 0.239 | 0.239 | 0.404 | -0.035 | -0.265 | -0.105 |
| TFR 2007-2024 | 0.835 | 2.117 | 1.599 | 0.519 | 0.031 | 0.162 | -0.025 | 0.031 | 0.319 |
| TFR 2007-2024 | 0.750 | 2.117 | 1.598 | 0.519 | 0.095 | 0.099 | -0.025 | 0.031 | 0.320 |
| TFR 2007-2024 | 0.700 | 2.117 | 1.595 | 0.522 | 0.135 | 0.062 | -0.025 | 0.031 | 0.319 |
| completed 1976-2025 | 0.812 | 3.087 | 1.934 | 1.152 | 0.245 | 0.415 |  | 0.578 | -0.085 |

### `marriage_delay_firstbirth.csv`

| by | median76 | median25 | out76 | out25 | old | new | opt_out | later | smaller |
|---|---|---|---|---|---|---|---|---|---|
| first marriage | 20.000 | 26.000 | 0.044 | 0.188 | 3.050 | 1.934 | 0.226 | 0.409 | 0.481 |
| first birth | 22.000 | 27.000 | 0.108 | 0.199 | 3.050 | 1.934 | 0.263 | 0.385 | 0.469 |

### `marriage_delay_grads.csv`

| group | n76 | n25 | mean76 | mean25 | drop | never | never_lo | never_hi | later | later_lo | later_hi | fewer | fewer_lo | fewer_hi | never_kids | never_kids_lo | never_kids_hi | k0_76 | k1_76 | k2_76 | k3_76 | k4_76 | k5_76 | p30_76 | never_76 | nkids_76 | afm_76 | k0_25 | k1_25 | k2_25 | k3_25 | k4_25 | k5_25 | p30_25 | never_25 | nkids_25 | afm_25 | afb_80 | afb_25 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| degree | 749 | 788 | 2.547 | 1.615 | 0.933 | 0.170 | 0.094 | 0.232 | 0.307 | 0.224 | 0.397 | 0.507 | 0.351 | 0.666 | -0.051 | -0.072 | -0.034 | 0.167 | 0.089 | 0.247 | 0.246 | 0.133 | 0.118 | 0.084 | 0.061 | 0.000 | 22.417 | 0.229 | 0.200 | 0.374 | 0.145 | 0.039 | 0.014 | 0.289 | 0.149 | 0.484 | 27.000 | 24.000 | 30.000 |
| no degree | 6240 | 994 | 3.151 | 2.193 | 0.958 | 0.283 | 0.225 | 0.337 | 0.347 | 0.271 | 0.418 | 0.468 | 0.337 | 0.595 | -0.139 | -0.185 | -0.101 | 0.101 | 0.098 | 0.222 | 0.215 | 0.146 | 0.218 | 0.041 | 0.039 | 0.632 | 20.083 | 0.174 | 0.153 | 0.281 | 0.202 | 0.111 | 0.079 | 0.218 | 0.220 | 1.705 | 25.000 | 21.000 | 23.000 |
| all | 6989 | 1782 | 3.087 | 1.934 | 1.152 | 0.245 | 0.203 | 0.288 | 0.415 | 0.357 | 0.479 | 0.578 | 0.464 | 0.672 | -0.085 | -0.113 | -0.051 | 0.108 | 0.097 | 0.225 | 0.218 | 0.145 | 0.208 | 0.045 | 0.042 | 0.533 | 20.417 | 0.199 | 0.174 | 0.322 | 0.176 | 0.079 | 0.050 | 0.250 | 0.188 | 1.274 | 26.000 | 22.000 | 27.000 |

## Notes and caveats

# Caveats: later marriage and the US fertility drop

- **There are two charts: one for college graduates, one for all women.** 11% of women in their 40s had four years of college in 1976, against 45% with a bachelor's in 2025, so graduates were a more selected group then. Points below that don't mention graduates are for all women.
- **Is the shift stronger among graduates?** For big families, yes: three or more children went from 50% to 20% of graduates (a 60% fall), against 58% to 39% of women without a degree (a 32% fall). In children per woman the drops are about equal (0.93 and 0.96), because graduates started lower. Childlessness rose about as much in both groups (17% to 23%; 10% to 17%).
- **Graduates' split of the 0.93 drop:** women who marry 0.81 (87%), made of marrying later 0.31 and fewer children at the same marriage age 0.51; opting out 0.12 (13%), made of more women never marrying 0.17, less 0.05 because never-married graduates now average 0.5 children, up from none.
- **Small groups.** In 1976 only 47 graduates had never married and 63 had married at 30 or older.
- **The curve is monthly, not yearly.** Geruso's 6% at age 20 is a monthly chance. Over 12 months it is 52%, not 60%; at 30 it is 30%, at 35 it is 19%.
- **The curve understates couples who are trying.** It covers all wives not using contraception in 62 poorer countries, including couples who are not trying, rarely have sex, or are infertile. Taken literally, only 25% of women starting at 30 and wanting three children would get there. Scaled to healthy couples actively trying, nearly all would. The truth lies between. So biology alone does not show that marrying at 28 forces small families.
- **Upper bounds.** Women who want fewer children marry later or not at all, and some early marriages followed a pregnancy. The split credits all of that to marriage.
- **All women's split (the second chart), 3.1 to 1.9 children:** women who marry 0.99 (86%), made of marrying later 0.41 and fewer children at the same marriage age 0.58; opting out of marriage 0.16 (14%), made of more women never marrying 0.24, less 0.09 because never-married women now average 1.3 children, up from 0.5.
- **First birth or first marriage: nearly the same answer.** For the same generation (born 1927-36, first births from the June 1980 CPS) against women in their 40s in 2025, splitting by first marriage gives later 0.41, never marrying 0.23, fewer children 0.48. (Here "fewer children" includes the change among never-married women.) Splitting by first birth gives later 0.39, childless 0.26, fewer children 0.47. The two ages differ more than they used to: 29% of married mothers in 2025 had a first child before the wedding year, against 7% then, and never-married mothers went from 1% to 10% of women.
- **Births per woman in a year give a different split.** 1970 to 2024 (2.47 to 1.60): marrying later 0.83, never marrying 0.13, everything else -0.08. 2007 to 2024 (2.12 to 1.60): 0.16, 0.03 and 0.33, where the last is mostly lower birth rates among unmarried women (0.32). Yearly rates fall temporarily when births are postponed, which inflates the "later" part.
- **Never marrying may still be growing.** The yearly split uses the 2024 never-married share at 45-49 (16%). If 30% of today's young women never marry, never marrying rises to 0.30 (since 1970) and 0.14 (since 2007), and marrying later falls to 0.67 and 0.06. Since 2007, then, which of the two is larger depends on that forecast.
- **Base year matters.** Against 1980, when births per woman were already down to 1.84, later and less marriage account for more than the whole net drop, because birth rates within marriage have risen since.
- **1976 is a high baseline.** Women in their 40s then were the mothers of the baby boom.
- **Third and later children** are 78% of the fall in completed family size (sampling interval 75-81%). Marrying later and never marrying together account for about 40% of that part: families of three or more also became rarer among women who married young (66% to 46% for those marrying before 20).
- **The completed-family comparison** covers women born about 1975-84, who married at a median of 26, not today's 28.4.
- Marriage age in SIPP is accurate to about a year. SIPP's sample is small (1,783 women).

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `marriage_delay_data.py`

```python
"""How much of the US fertility drop comes from marrying later? Geruso fecundity curve + two accounting tests.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_data.py
Writes marriage_delay_{curve,sim,cohort,orders,period,explained}.csv next to this script.

METHOD
1. Curve. Geruso, LoPalo & Spears (2023), "Age and Infertility Revisited", Appendix Figure A4: monthly probability of
   starting a pregnancy that ends in a live birth, married non-contracepting women, 62 low- and middle-income countries
   (DHS). Read off the published figure by pixel position (about +/-0.001 a month). The figure is MONTHLY. A 12-month
   chance is 1-(1-p)^12, not 12p: 52% at 20, 30% at 30, 19% at 35.
2. Biology-only simulation (exact month-by-month recursion, no random draws). A woman starts at age S, never
   contracepts until she has the number of children she wants, then stops. Each month at risk she starts a live-birth
   pregnancy with probability f(age); each birth takes 9 months plus 9 months before she is at risk again (6 and 18
   as sensitivity). No sterility differences between women, no divorce. Two levels for f:
     as-measured: the Geruso curve itself (all non-contracepting wives, including couples not trying).
     trying:      Geruso's age shape, scaled so age 29 matches couples actively trying: 0.25 clinical pregnancies per
                  cycle x 0.88 surviving = 0.22 a month, capped at 0.25. An optimistic bound: healthy couples only.
3. Completed families, by age at first marriage. Women 40-49 in the June 1976 CPS (born about 1927-36; children ever
   born FREVER, age at first marriage MHAGEMAR1 in months, weight FRSUPPWT) and in SIPP 2025 (born about 1975-84;
   TCEB, first wedding year TMAR1_YR, weight WPFINWGT). Mean children = sum over k of P(at least k children), so the
   drop splits exactly by birth order. Kitagawa decomposition over age-at-first-marriage groups (incl. never married):
     timing part = sum (share76 - share25) x average of the two group means
     rate part   = sum (mean76 - mean25) x average of the two shares
   Selection: women who want fewer children marry later, so the timing part is an UPPER bound on what later marriage
   causes. Intervals: 400 bootstrap resamples of women.
4. Yearly birth rates. TFR in 1970, 1980 and 2007 vs 2024 from NCHS age-specific birth rates for all women and for
   unmarried women (NVSR 64-12 Tables 4 and 16; NVSR 75-2 Tables 2 and 7), with the share of women currently married
   (incl. separated) from the 1970/1980 census (IPUMS) and ACS 2007/2024. Marital rate = (all - unmarried share x
   unmarried rate) / married share. Same Kitagawa split: share of women married at each age vs birth rates within
   marriage and outside it. Married share here mixes later marriage, never marrying and divorce.
"""
from pathlib import Path

import numpy as np
import pandas as pd
import pyarrow.dataset as ds

HERE = Path(__file__).resolve().parent
PUB = HERE.parent / "us_public_data"

AGE = [15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 32, 35, 37, 40, 42, 45, 47, 49, 50]
F = [.0445, .0490, .0550, .0580, .0602, .0600, .0580, .0548, .0513, .0475, .0445, .0408, .0378, .0350, .0322, .0294,
     .0240, .0170, .0122, .0069, .0038, .0013, .0005, .0002, 0]
GROUPS = [("Under 20", 0, 20), ("20-22", 20, 23), ("23-25", 23, 26), ("26-29", 26, 30), ("30+", 30, 99)]
BANDS = [15, 20, 25, 30, 35, 40, 45]


def f_month(age, level):
    f = np.interp(age, AGE, F)
    return f if level == "as-measured" else np.minimum(f / np.interp(29, AGE, F) * .25 * .88, .25)


def births_dist(start, level, want=15, gap=9):
    """P(at least k births), k=1..want, for a woman starting at `start` who stops at `want`."""
    n = int(round((50 - start) * 12))
    f = f_month(start + np.arange(n) / 12, level)
    arrive = np.zeros(n + 9 + gap + 1)
    arrive[0] = 1
    out = []
    for _ in range(want):
        waiting, nxt = 0.0, np.zeros_like(arrive)
        for t in range(n):
            waiting += arrive[t]
            c = waiting * f[t]
            waiting -= c
            if t + 9 + gap < len(nxt):
                nxt[t + 9 + gap] = c
            out_t = c
            nxt_total = out_t if t == 0 else nxt_total + out_t
        out.append(nxt_total)
        arrive = nxt
    return np.array(out)


def simulate():
    rows = []
    for level in ("as-measured", "trying"):
        for gap in (6, 9, 18):
            for s in range(18, 41):
                p = births_dist(s, level, gap=gap)
                rows.append(dict(level=level, gap=gap, start=s, max_births=p.sum(),
                                 **{f"p{k}": p[k - 1] for k in range(1, 7)}))
    return pd.DataFrame(rows)


def cohort_frames():
    c = pd.read_parquet(PUB / "ipums/cps_00001/YEAR=1976/part-0.parquet")
    c = c[(c.SEX == 2) & c.AGE.between(40, 49) & (c.FREVER < 90)]
    a = pd.DataFrame(dict(kids=c.FREVER, w=c.FRSUPPWT, never=c.MARST == 6,
                          afm=np.where(c.MHAGEMAR1 < 9000, c.MHAGEMAR1 / 12, np.nan)))
    k = ["SSUID", "PNUM", "SPANEL"]
    s = pd.read_parquet(PUB / "sipp/sipp2025_marhist.parquet").merge(
        pd.read_parquet(PUB / "sipp/sipp2025_fert.parquet")[k + ["TCEB"]], on=k, how="left")
    s = s[(s.ESEX == 2) & s.TAGE.between(40, 49)]
    b = pd.DataFrame(dict(kids=s.TCEB.fillna(0), w=s.WPFINWGT, never=s.EMS == 6,
                          afm=s.TMAR1_YR - (2024 - s.TAGE)))
    out = []
    for name, d in (("1976", a), ("2025", b)):
        g = pd.Series(None, index=d.index, dtype=object)
        for lab, lo, hi in GROUPS:
            g[(d.afm >= lo) & (d.afm < hi)] = lab
        g[d.never] = "Never married"
        print(name, "n", len(d), "dropped, no marriage age", int(g.isna().sum()),
              "median afm", round(d.afm.median(), 1))
        out.append(d.assign(g=g).dropna(subset=["g"]).reset_index(drop=True))
    return out


EXPLAINED = []
LABS = [g[0] for g in GROUPS] + ["Never married"]


def tab(d):
    w = d.w.to_numpy(float)
    kids = d.kids.to_numpy(float)
    sh, mk, pk = [], [], []
    for lab in LABS:
        m = (d.g == lab).to_numpy()
        sh.append(w[m].sum() / w.sum())
        mk.append((w[m] * kids[m]).sum() / w[m].sum())
        pk.append([(w[m] * (kids[m] >= k)).sum() / w[m].sum() for k in range(1, 6)] +
                  [(w[m] * np.maximum(kids[m] - 5, 0)).sum() / w[m].sum()])
    return np.array(sh), np.array(mk), np.array(pk)


def split(A, B):
    (s1, m1, p1), (s2, m2, p2) = A, B
    timing = ((s1 - s2)[:, None] * (p1 + p2) / 2).sum(0)      # by birth order: 1,2,3,4,5,6+
    total = (s1[:, None] * p1).sum(0) - (s2[:, None] * p2).sum(0)
    return total, timing


def cohort():
    a, b = cohort_frames()
    A, B = tab(a), tab(b)
    total, timing = split(A, B)
    rng = np.random.default_rng(0)
    bs = []
    for _ in range(400):
        x = split(tab(a.iloc[rng.integers(0, len(a), len(a))]), tab(b.iloc[rng.integers(0, len(b), len(b))]))
        bs.append((x[1].sum() / x[0].sum(), x[0][2:].sum() / x[0].sum(), x[0].sum()))
    lo, hi = np.percentile(bs, [2.5, 97.5], axis=0)
    g = pd.DataFrame(dict(group=LABS, share76=A[0], share25=B[0], kids76=A[1], kids25=B[1],
                          p3_76=A[2][:, 2], p3_25=B[2][:, 2], n76=[(a.g == l).sum() for l in LABS],
                          n25=[(b.g == l).sum() for l in LABS]))
    print(g.round(3).to_string())
    print("mean kids", (A[0] * A[1]).sum(), (B[0] * B[1]).sum())
    print("P(>=k) 76", (A[0][:, None] * A[2]).sum(0).round(3), "25", (B[0][:, None] * B[2]).sum(0).round(3))
    print("drop by birth order 1..5,6+", total.round(3), "timing part", timing.round(3))
    print(f"timing share {timing.sum()/total.sum():.3f} [{lo[0]:.3f},{hi[0]:.3f}]; 3rd+ births share of drop "
          f"{total[2:].sum()/total.sum():.3f} [{lo[1]:.3f},{hi[1]:.3f}]; timing share of 3rd+ {timing[2:].sum()/total[2:].sum():.3f}")
    one = [((A[0] - B[0]) * m).sum() / total.sum() for m in (A[1], B[1])]
    print("one-way versions", one, "SIPP TCEB missing", int(b.kids.isna().sum()))
    EXPLAINED.append(dict(test="completed 1976-2025", share=timing.sum() / total.sum(), lo=min(one), hi=max(one)))
    g.to_csv(HERE / "marriage_delay_cohort.csv", index=False)
    pd.DataFrame(dict(order=["1", "2", "3", "4", "5", "6+"], p76=(A[0][:, None] * A[2]).sum(0),
                      p25=(B[0][:, None] * B[2]).sum(0), drop=total, timing=timing)).to_csv(
        HERE / "marriage_delay_orders.csv", index=False)


ALL = {1970: [68.3, 167.8, 145.1, 73.3, 31.7, 8.1, .5], 1980: [53.0, 115.1, 112.9, 61.9, 19.8, 3.9, .2],
       2007: [41.5, 105.4, 118.1, 100.6, 47.6, 9.6, .6], 2024: [12.6, 55.8, 89.5, 93.7, 54.3, 12.7, 1.1]}
UNM = {1970: [22.4, 38.4, 37.0, 27.1, 13.6, 3.5, 0], 1980: [27.6, 40.9, 34.0, 21.1, 9.7, 2.6, 0],
       2007: [36.5, 79.8, 76.9, 58.0, 28.7, 6.8, 0], 2024: [11.7, 42.5, 55.8, 57.4, 38.4, 11.9, 0]}


def married_share(y):
    if y < 2000:
        t = ds.dataset(PUB / f"ipums/usa_00006/YEAR={y}").to_table(
            columns=["AGE", "MARST", "PERWT"], filter=(ds.field("SEX") == 2) & (ds.field("AGE") >= 15) &
            (ds.field("AGE") < 50)).to_pandas()
        t = t.set_axis(["a", "m", "w"], axis=1).assign(m=lambda d: d.m <= 3)
    else:
        t = ds.dataset(PUB / f"acs_full/persons/year={y}").to_table(columns=["AGEP", "MAR", "PWGTP", "SEX"]).to_pandas()
        t = t.apply(pd.to_numeric, errors="coerce")
        t = t[(t.SEX == 2) & t.AGEP.between(15, 49)]
        t = pd.DataFrame(dict(a=t.AGEP, m=t.MAR.isin([1, 4]), w=t.PWGTP))
    b = (t.a // 5 * 5)
    return ((t.w * t.m).groupby(b).sum() / t.w.groupby(b).sum()).reindex(BANDS).to_numpy()


def period():
    d = {}
    for y in ALL:
        s, allr, u = married_share(y), np.array(ALL[y]), np.array(UNM[y])
        u[-1] = 0
        d[y] = (s, (allr - (1 - s) * u) / s, u, allr)
        print(y, "TFR", round(5 * allr.sum() / 1000, 3), "married share", s.round(3), "marital", d[y][1].round(0))
    rows = []
    s2, m2, u2, r2 = d[2024]
    for y in (1970, 1980, 2007):
        s1, m1, u1, r1 = d[y]
        tot = 5 * (r1 - r2).sum() / 1000
        comp = 5 * ((s1 - s2) * ((m1 + m2) / 2 - (u1 + u2) / 2)).sum() / 1000
        rate_m = 5 * ((m1 - m2) * (s1 + s2) / 2).sum() / 1000
        rate_u = 5 * ((u1 - u2) * (2 - s1 - s2) / 2).sum() / 1000
        cf = 5 * (s1 * m2 + (1 - s1) * u2).sum() / 1000
        one = [5 * ((s1 - s2) * (m - u)).sum() / 1000 / tot for m, u in ((m1, u1), (m2, u2))]
        if y != 1980:
            EXPLAINED.append(dict(test=f"TFR {y}-2024", share=comp / tot, lo=min(one), hi=max(one)))
        rows.append(dict(base=y, tfr=5 * r1.sum() / 1000, tfr24=5 * r2.sum() / 1000, drop=tot, marriage=comp,
                         marital_rates=rate_m, unmarried_rates=rate_u, marriage_share=comp / tot, tfr24_with_old_marriage=cf))
    t = pd.DataFrame(rows)
    print(t.round(3).to_string())
    t.to_csv(HERE / "marriage_delay_period.csv", index=False)


if __name__ == "__main__":
    a = np.arange(15, 50)
    c = pd.DataFrame(dict(age=a, monthly=np.interp(a, AGE, F)))
    c["annual"] = 1 - (1 - c.monthly) ** 12
    c.to_csv(HERE / "marriage_delay_curve.csv", index=False)
    print("area left under curve vs 20:", {s: round(c.monthly[c.age >= s].sum() / c.monthly[c.age >= 20].sum(), 2) for s in (25, 28, 30, 35)})
    sim = simulate()
    sim.to_csv(HERE / "marriage_delay_sim.csv", index=False)
    print(sim[sim.start.isin([20, 25, 28, 30, 35])].round(2).to_string())
    cohort()
    period()
    x = pd.DataFrame(EXPLAINED).iloc[[1, 0, 2]]
    print(x.round(3).to_string())
    x.to_csv(HERE / "marriage_delay_explained.csv", index=False)
```

### `marriage_delay_split.py`

```python
"""Splits the US fertility drop into marrying later, never marrying, divorce, and birth rates.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_split.py
Writes marriage_delay_split.csv. Uses the birth rates and samples defined in marriage_delay_data.py.

METHOD
Births per woman (TFR). At each age band a, the share of women currently married is written as P x G(a) x C(a):
  P     share who ever marry: ever-married share at 45-49 that year (1 - never marrying)
  G(a)  timing: share ever married by age a, divided by P
  C(a)  share of ever-married women still in a marriage (divorce, widowhood)
Birth rate at age a = P G C x marital rate + (1 - P G C) x unmarried rate. The change in TFR between two years is
shared among five factors (P, G, C, marital rates, unmarried rates) by Shapley value: each factor's effect of moving
from its old to its new level, averaged over every order in which the five could be switched. Parts sum to the drop.
Sensitivity: women now in their 20s may end up marrying less than today's 45-49s, so P is also set to 0.75 and 0.70
for 2024, with G = min(1, ever married by a / P).
Completed families (women 40-49, 1976 CPS vs 2025 SIPP). Four factors, same Shapley rule: share never married; mix of
ages at first marriage among those who married; average children at each marriage age; average children of never-married
women (which rose, so it offsets part of the drop; column unmarried_rates).
Selection applies throughout: women who want fewer children marry later or not at all.
"""
from itertools import combinations
from math import factorial

import numpy as np
import pandas as pd
import pyarrow.dataset as ds

import marriage_delay_data as md


def shapley(f, old, new):
    n = len(old)
    out = np.zeros(n)
    val = lambda S: f(*[new[i] if i in S else old[i] for i in range(n)])
    for i in range(n):
        rest = [j for j in range(n) if j != i]
        for k in range(n):
            for S in combinations(rest, k):
                out[i] += factorial(k) * factorial(n - k - 1) / factorial(n) * (val(set(S)) - val(set(S) | {i}))
    return out  # positive = lowers fertility


def shares(y):
    """ever-married and currently-married share of women by age band"""
    if y < 2000:
        t = ds.dataset(md.PUB / f"ipums/usa_00006/YEAR={y}").to_table(
            columns=["AGE", "MARST", "PERWT"], filter=(ds.field("SEX") == 2) & (ds.field("AGE") >= 15) &
            (ds.field("AGE") < 50)).to_pandas().set_axis(["a", "m", "w"], axis=1)
        ever, cur = t.m != 6, t.m <= 3
    else:
        t = ds.dataset(md.PUB / f"acs_full/persons/year={y}").to_table(
            columns=["AGEP", "MAR", "PWGTP", "SEX"]).to_pandas().apply(pd.to_numeric, errors="coerce")
        t = t[(t.SEX == 2) & t.AGEP.between(15, 49)].set_axis(["a", "m", "w", "s"], axis=1)
        ever, cur = t.m != 5, t.m.isin([1, 4])
    b = t.a // 5 * 5
    d = t.w.groupby(b).sum()
    return [((t.w * x).groupby(b).sum() / d).reindex(md.BANDS).to_numpy() for x in (ever, cur)]


def factors(y, P=None):
    ever, cur = shares(y)
    allr, u = np.array(md.ALL[y]), np.array(md.UNM[y], float)
    m = (allr - (1 - cur) * u) / cur
    P = ever[-1] if P is None else P
    return [P, np.minimum(1, ever / P), cur / ever, m, u], ever


def tfr(P, G, C, m, u):
    s = P * G * C
    return 5 * (s * m + (1 - s) * u).sum() / 1000


def main():
    rows = []
    names = ["never", "later", "divorce", "marital_rates", "unmarried_rates"]
    new = {p: factors(2024, p)[0] for p in (None, .75, .70)}
    print("2024 ever married", factors(2024)[1].round(3))
    for y in (1970, 1980, 2007):
        old, ever = factors(y)
        print(y, "ever married", ever.round(3))
        for p, nw in new.items():
            x = shapley(tfr, old, nw)
            drop = tfr(*old) - tfr(*nw)
            assert abs(x.sum() - drop) < 1e-9
            rows.append(dict(test=f"TFR {y}-2024", P2024=nw[0], old=tfr(*old), new=tfr(*nw), drop=drop, **dict(zip(names, x))))
    a, b = md.cohort_frames()

    def fac(d):
        s, k, _ = md.tab(d)
        return [s[-1], s[:-1] / s[:-1].sum(), k[:-1], k[-1]]

    mean = lambda n, mix, k, kn: (1 - n) * (mix * k).sum() + n * kn
    A, B = fac(a), fac(b)
    x = shapley(mean, A, B)
    rng = np.random.default_rng(0)
    bs = np.array([shapley(mean, fac(a.iloc[rng.integers(0, len(a), len(a))]), fac(b.iloc[rng.integers(0, len(b), len(b))]))
                   for _ in range(300)])
    print("cohort 95%:", np.percentile(bs, [2.5, 97.5], axis=0).round(3))
    rows.append(dict(test="completed 1976-2025", P2024=1 - B[0], old=mean(*A), new=mean(*B), drop=x.sum(), never=x[0], later=x[1],
                     divorce=np.nan, marital_rates=x[2], unmarried_rates=x[3]))
    r = pd.DataFrame(rows)
    print(r.round(3).to_string())
    print((r[names].div(r["drop"], axis=0) * 100).round(0).assign(test=r.test, P=r.P2024).to_string())
    r.to_csv(md.HERE / "marriage_delay_split.csv", index=False)


if __name__ == "__main__":
    main()
```

### `marriage_delay_firstbirth.py`

```python
"""Does age at first birth tell a different story from age at first marriage? Same women, same split.

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_firstbirth.py
Writes marriage_delay_firstbirth.csv.

METHOD
Women 40-49 in SIPP 2025, against the generation that was 40-49 in 1976 (born 1927-36), taken from the June 1980 CPS at
ages 44-53: the 1976 file records only the most recent birth (FRBIRTHY), while 1980 has the first (FRBIRTHY1). Age at
first birth = first child's birth year minus (survey year - age), accurate to about a year. 2025: earliest TCBYR_*.
The drop in average children is split by the same Shapley rule as marriage_delay_split.py, once by age at first marriage
(never married apart) and once by age at first birth (childless apart).
"""
import numpy as np
import pandas as pd

import marriage_delay_data as md
from marriage_delay_split import shapley

ORDER = [g[0] for g in md.GROUPS]


def wmedian(x, w):
    i = np.argsort(x.to_numpy())
    x, w = x.to_numpy()[i], w.to_numpy(float)[i]
    return x[np.searchsorted(w.cumsum(), w.sum() / 2)]


def frames():
    c = pd.read_parquet(md.PUB / "ipums/cps_00001/YEAR=1980/part-0.parquet")
    c = c[(c.SEX == 2) & c.AGE.between(44, 53) & (c.FREVER < 90)]
    a = pd.DataFrame(dict(kids=c.FREVER, w=c.FRSUPPWT, afm=np.where(c.MHAGEMAR1 < 9000, c.MHAGEMAR1 // 12, np.nan),
                          never=c.MARST == 6, afb=np.where(c.FRBIRTHY1.between(1930, 1980), c.FRBIRTHY1 - (1980 - c.AGE), np.nan)))
    k = ["SSUID", "PNUM", "SPANEL"]
    f = pd.read_parquet(md.PUB / "sipp/sipp2025_fert.parquet")
    f["fb"] = f[[x for x in f if x.startswith("TCBYR")]].min(axis=1)
    s = pd.read_parquet(md.PUB / "sipp/sipp2025_marhist.parquet").merge(f[k + ["TCEB", "fb"]], on=k, how="left")
    s = s[(s.ESEX == 2) & s.TAGE.between(40, 49)]
    b = pd.DataFrame(dict(kids=s.TCEB.fillna(0), w=s.WPFINWGT, afm=s.TMAR1_YR - (2024 - s.TAGE), never=s.EMS == 6,
                          afb=s.fb - (2024 - s.TAGE)))
    return a, b


def parts(d, col, out):
    g = pd.cut(d[col], [0, 19, 22, 25, 29, 99], labels=ORDER).astype(object)
    g[out(d)] = "out"
    d = d.assign(g=g).dropna(subset=["g"])
    w = d.groupby("g").w.sum().reindex(ORDER + ["out"])
    k = (d.w * d.kids).groupby(d.g).sum().reindex(ORDER + ["out"]) / w
    sh = (w / w.sum()).to_numpy()
    return [sh[-1], sh[:-1] / sh[:-1].sum(), k.to_numpy()]


def main():
    a, b = frames()
    mean = lambda n, mix, k: (1 - n) * (mix * k[:-1]).sum() + n * k[-1]
    rows = []
    for col, out, lab in (("afm", lambda d: d.never, "first marriage"), ("afb", lambda d: d.kids == 0, "first birth")):
        A, B = parts(a, col, out), parts(b, col, out)
        x = shapley(mean, A, B)
        miss = [int(((d.kids > 0) & d.afb.isna()).sum()) for d in (a, b)] if col == "afb" else [0, 0]
        print(lab, "missing", miss, "shares", A[1].round(2), B[1].round(2), "kids", A[2].round(2), B[2].round(2))
        rows.append(dict(by=lab, median76=wmedian(*[a.dropna(subset=[col])[z] for z in (col, "w")]),
                         median25=wmedian(*[b.dropna(subset=[col])[z] for z in (col, "w")]), out76=A[0], out25=B[0],
                         old=mean(*A), new=mean(*B), opt_out=x[0], later=x[1], smaller=x[2]))
    for n, d in (("born 1927-36", a), ("2025", b)):
        m = d.dropna(subset=["afm", "afb"])
        print(n, "first birth before marriage year", round((m.w * (m.afb < m.afm)).sum() / m.w.sum(), 3),
              "median gap", wmedian(m.afb - m.afm, m.w), "never-married mothers share of women", round(d.w[d.never & (d.kids > 0)].sum() / d.w.sum(), 3))
    r = pd.DataFrame(rows)
    print(r.round(3).to_string())
    r.to_csv(md.HERE / "marriage_delay_firstbirth.csv", index=False)


if __name__ == "__main__":
    main()
```

### `marriage_delay_grads.py`

```python
"""The marriage-delay chart's numbers for women with a bachelor's degree or more (and, for comparison, without one).

Run: uv run --with numpy,pandas,pyarrow python notebooks/fertility/marriage_delay_grads.py
Writes marriage_delay_grads.csv (one row per education group).

METHOD
Women 40-49 in the June 1976 CPS and SIPP 2025, as in marriage_delay_data.py, split by schooling: a degree is four or
more years of college in 1976 (EDUC >= 110) and a bachelor's or higher in 2025 (EEDUC >= 43). For each group: share with
0, 1, 2, 3, 4, 5+ children ever born, and the four-factor Shapley split of the drop in average children from
marriage_delay_split.py (marrying later; fewer children at the same marriage age; more women never marrying; change in
never-married women's children). Intervals: 300 bootstrap resamples of women.
Median age at first birth, mothers only: the 1976 file records only the latest birth, so the older generation (born
1927-36) comes from the June 1980 CPS at ages 44-53, as in marriage_delay_firstbirth.py; 2025 from SIPP.
"""
import numpy as np
import pandas as pd

import marriage_delay_data as md
from marriage_delay_firstbirth import wmedian
from marriage_delay_split import shapley

LABS = md.LABS
mean = lambda n, mix, k, kn: (1 - n) * (mix * k).sum() + n * kn


def cps(year, lo, hi):
    c = pd.read_parquet(md.PUB / f"ipums/cps_00001/YEAR={year}/part-0.parquet")
    c = c[(c.SEX == 2) & c.AGE.between(lo, hi) & (c.FREVER < 90)]
    fb = c.FRBIRTHY1.where(c.FRBIRTHY1.between(1930, year)) if year == 1980 else np.nan
    return pd.DataFrame(dict(kids=c.FREVER, w=c.FRSUPPWT, never=c.MARST == 6, ba=c.EDUC >= 110, afb=fb - (year - c.AGE),
                             afm=np.where(c.MHAGEMAR1 < 9000, c.MHAGEMAR1 / 12, np.nan)))


def sipp():
    k = ["SSUID", "PNUM", "SPANEL"]
    f = pd.read_parquet(md.PUB / "sipp/sipp2025_fert.parquet")
    f["fb"] = f[[x for x in f if x.startswith("TCBYR")]].min(axis=1)
    s = (pd.read_parquet(md.PUB / "sipp/sipp2025_marhist.parquet").merge(f[k + ["TCEB", "fb"]], on=k, how="left")
         .merge(pd.read_parquet(md.PUB / "sipp/sipp2025_educ.parquet"), on=k, how="left"))
    s = s[(s.ESEX == 2) & s.TAGE.between(40, 49)]
    by = 2024 - s.TAGE
    return pd.DataFrame(dict(kids=s.TCEB.fillna(0), w=s.WPFINWGT, never=s.EMS == 6, ba=s.EEDUC >= 43, afb=s.fb - by, afm=s.TMAR1_YR - by))


def group(d):
    g = pd.cut(d.afm, [0, 20, 23, 26, 30, 99], right=False, labels=LABS[:-1]).astype(object)
    g[d.never] = LABS[-1]
    return d.assign(g=g).dropna(subset=["g"]).reset_index(drop=True)


def fac(d):
    w = d.groupby("g").w.sum().reindex(LABS).to_numpy()
    k = (d.w * d.kids).groupby(d.g).sum().reindex(LABS).to_numpy() / w
    s = w / w.sum()
    return [s[-1], s[:-1] / s[:-1].sum(), k[:-1], k[-1]]


def main():
    a, a80, b = group(cps(1976, 40, 49)), cps(1980, 44, 53), group(sipp())
    print("share with a degree", (a.w * a.ba).sum() / a.w.sum(), (b.w * b.ba).sum() / b.w.sum())
    rng, rows = np.random.default_rng(0), []
    for name, pick in (("degree", lambda d: d[d.ba]), ("no degree", lambda d: d[~d.ba]), ("all", lambda d: d)):
        x, y = pick(a).reset_index(drop=True), pick(b).reset_index(drop=True)
        A, B = fac(x), fac(y)
        p = shapley(mean, A, B)
        bs = np.array([shapley(mean, fac(x.iloc[rng.integers(0, len(x), len(x))]), fac(y.iloc[rng.integers(0, len(y), len(y))])) for _ in range(300)])
        lo, hi = np.nanpercentile(bs, [2.5, 97.5], axis=0)
        r = dict(group=name, n76=len(x), n25=len(y), mean76=mean(*A), mean25=mean(*B), drop=p.sum())
        for i, f in enumerate(("never", "later", "fewer", "never_kids")):
            r.update({f: p[i], f + "_lo": lo[i], f + "_hi": hi[i]})
        for yr, d, F in (("76", x, A), ("25", y, B)):
            for k in range(6):
                r[f"k{k}_{yr}"] = d.w[(d.kids == k) if k < 5 else (d.kids >= 5)].sum() / d.w.sum()
            r[f"p30_{yr}"], r[f"never_{yr}"] = d.w[d.g == "30+"].sum() / d.w.sum(), F[0]
            r[f"nkids_{yr}"] = F[3]
            m = d.dropna(subset=["afm"])
            r[f"afm_{yr}"] = wmedian(m.afm, m.w)
        m, q = pick(a80).dropna(subset=["afb"]), y.dropna(subset=["afb"])
        r["afb_80"], r["afb_25"] = wmedian(m.afb, m.w), wmedian(q.afb, q.w)
        print(name, "cell n 1976", x.g.value_counts().reindex(LABS).tolist(), "2025", y.g.value_counts().reindex(LABS).tolist(),
              "kids by marriage age", A[2].round(2), B[2].round(2), "bootstrap nan", int(np.isnan(bs).any(axis=1).sum()))
        rows.append(r)
    t = pd.DataFrame(rows)
    print(t.set_index("group").T.round(3).to_string())
    t.to_csv(md.HERE / "marriage_delay_grads.csv", index=False)


if __name__ == "__main__":
    main()
```

### `marriage_delay_chart.py`

```python
"""Charts: family sizes in 1976 vs 2025, and what marrying later and opting out account for. One for college graduates, one for all women.

Run after marriage_delay_data.py, marriage_delay_split.py and marriage_delay_grads.py:
  uv run --with matplotlib,pillow,fonttools,pandas,scipy python notebooks/fertility/marriage_delay_chart.py

marriage_delay_fertility.png: women with a bachelor's degree (four or more years of college in 1976).
marriage_delay_fertility_all.png: all women. Numbers for both, and for women without a degree, are in marriage_delay_grads.csv.
A. Number of children ever born, women 40-49, June 1976 CPS vs SIPP 2025.
B. Geruso et al. (2023) Appendix Fig. A4, monthly probabilities turned into 12-month chances, 1-(1-p)^12. Shaded: the
   part of the curve between the median ages at first birth of the two groups' mothers (the older from the June 1980 CPS
   for the same generation, born 1927-36, the newer from SIPP 2025: graduates 24 and 30, all women 22 and 27), as a share
   of the whole area from the first of those ages to 50, using the monthly
   rate. The curve itself is for wives in 62 low- and middle-income countries, not for US women.
C. The drop in average children between the two groups in A, split into smaller families among women who marry
   (marrying later, and fewer children at the same marriage age) and opting out of marriage (more women never marrying,
   partly offset by never-married women having more children than they used to). Shapley split, see
   marriage_delay_grads.py.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy.interpolate import PchipInterpolator

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"

pb.apply()
c = pd.read_csv(HERE / "marriage_delay_curve.csv")
data = pd.read_csv(HERE / "marriage_delay_grads.csv").set_index("group")


def draw(NAME, group, who, who_mid, lead, those, note):
    r = data.loc[group]
    wide = r.afb_25 - r.afb_80 > 5.5          # room for the longer labels in B
    sfx = " group" if wide else ""
    k76, k25 = (np.array([r[f"k{k}_{y}"] for k in range(6)]) * 100 for y in ("76", "25"))
    M75, M25 = r.afb_80, r.afb_25

    fig = plt.figure(figsize=(13, 12), dpi=180)
    fig.text(.04, .963, f"{who} with three or more children: {k76[3:].sum():.0f}% then, {k25[3:].sum():.0f}% now", fontsize=22, fontweight=700, va="center")
    fig.text(.04, .929, f"{lead}Smaller families among {those} who marry account for {(r.later + r.fewer) / r['drop'] * 100:.0f}% of the lost children.",
             fontsize=14, color=pb.INK2, va="center")


    def head(x, y, t, sub):
        fig.text(x, y, t, fontsize=14, fontweight=700)
        fig.text(x, y - .021, sub, fontsize=11.5, color=pb.INK2)


    # A
    head(.04, .878, f"A  How many children {who_mid} in their 40s have had",
         f"share of women aged 40–49; the average fell from {r.mean76:.1f} to {r.mean25:.1f}")
    ax = fig.add_axes([.065, .545, .905, .285])
    for off, v, col, lab in ((-.2, k76, pb.NAVY, "1976"), (.2, k25, pb.GRAYS[0], "2025")):
        ax.bar(np.arange(6) + off, v, .38, color=col, label=lab)
        for i, q in enumerate(v):
            ax.text(i + off, q + .7, f"{q:.0f}%", ha="center", fontsize=13, fontweight=700)
    ax.set(ylim=(0, 42), yticks=[0, 10, 20, 30], xticks=range(6), xlim=(-.5, 5.5))
    ax.set_yticklabels(["0", "10", "20", "30%"], fontsize=11)
    ax.set_xticklabels(["No children", "1", "2", "3", "4", "5 or more"], fontsize=13)
    ax.legend(frameon=False, fontsize=13, loc="upper right", handlelength=1, handleheight=1)

    # B
    head(.04, .452, "B  Waiting skips the most fertile years", "yearly chance of a pregnancy that ends in birth, by age")
    ax = fig.add_axes([.065, .175, .38, .225])
    x = np.linspace(15, 49, 600)
    y = PchipInterpolator(c.age[::2], c.annual[::2])(x) * 100
    ax.plot(x, y, color=pb.NAVY, lw=2.6)
    m = (x >= M75) & (x <= M25)
    ax.fill_between(x[m], 0, y[m], color=pb.RED, alpha=.85, lw=0)
    q = np.linspace(M75, 49, 3000)
    fm = np.interp(q, c.age, c.monthly)
    ax.text((M75 + M25) / 2, 16, f"{fm[q < M25].sum() / fm.sum() * 100:.0f}% of the\nfertility left\nat {M75:.0f}", ha="center", va="center",
            color="white", fontsize=10 if wide else 8.6, fontweight=700, linespacing=1.25)
    for a in (20, 30, 35):
        v = np.interp(a, c.age, c.annual) * 100
        ax.plot(a, v, "o", color=pb.NAVY, ms=7, mec=pb.SURFACE, mew=1.5)
        ax.text(a + 1, v + 1.4, f"{v:.0f}% at {a}", fontsize=11.5, fontweight=700)
    ax.set(xlim=(15, 49), ylim=(0, 62), xticks=[15, M75, M25, 35, 40, 45], yticks=[0, 20, 40, 60])
    ax.set_xticklabels(["15", f"{M75:.0f}\n1976{sfx}", f"{M25:.0f}\n2025{sfx}", "35", "40", "45"])
    ax.set_yticklabels(["0", "20", "40", "60%"])
    ax.set_xlabel(f"Woman’s age ({M75:.0f} and {M25:.0f}: median age at first birth of the women in A)", fontsize=11)

    # C
    head(.53, .452, f"C  Where the {r['drop']:.1f} lost children per woman went", f"split of the drop in A, from {r.mean76:.1f} to {r.mean25:.1f} children")
    ax = fig.add_axes([.53, .118, .44, .292])
    sh = lambda k: (r[k + "_76"] * 100, r[k + "_25"] * 100)
    lab = lambda v: f"{v:.2f}  ({v / r['drop'] * 100:.0f}%)".replace("-", "−")
    married = r.later + r.fewer
    never = r.never + r.never_kids
    groups = [("Smaller families among women who marry", married, 3.62), ("Opting out of marriage", never, 1.42)]
    for t, v, y0 in groups:
        ax.text(0, y0, t, fontsize=13, fontweight=700, va="center")
        ax.text(.78, y0, lab(v), fontsize=13, fontweight=700, va="center", ha="right")
        ax.plot([0, .78], [y0 - .2] * 2, color=pb.INK2, lw=1)
    rows = [("marrying later (at 30 or older: %.0f%% of women, now %.0f%%)" % sh("p30"), r.later, pb.RED, 3.22),
            ("fewer children at the same marriage age", r.fewer, pb.MUTE, 2.40),
            ("more women never marrying (%.0f%%, now %.0f%%)" % sh("never"), r.never, pb.NAVY, 1.02),
            ("but never-married women have more children than before", r.never_kids, pb.MUTE, .20)]
    for sub, v, col, y0 in rows:
        ax.text(0, y0, sub, fontsize=11, color=pb.INK2, va="center")
        ax.barh(y0 - .32, abs(v), .3, color=col if v > 0 else pb.SURFACE, edgecolor=col if v > 0 else pb.INK2, lw=0 if v > 0 else 1.2)
        ax.text(abs(v) + .012, y0 - .32, lab(v), va="center", fontsize=12.5, fontweight=700)
    ax.grid(False)
    ax.set(xlim=(0, .78), ylim=(-.35, 3.8), xticks=[], yticks=[])

    ci = lambda f: f"{abs(r[f + '_lo']):.2f}–{abs(r[f + '_hi']):.2f}"
    fig.text(.04, .022,
             f"{note}“Marrying later” and “opting out” are upper bounds: women who want fewer children tend to do both.\n"
             f"A and C: June 1976 CPS (n = {r.n76:,.0f}) and SIPP 2025 (n = {r.n25:,.0f}). 95% intervals for C: marrying later {ci('later')}, fewer children {ci('fewer')}, never marrying {ci('never')}.\n"
             "B: Geruso, LoPalo & Spears 2023, Fig. A4, read off the figure; wives not using contraception in 62 low- and middle-income countries. First-birth ages: June 1980 CPS (same generation), SIPP 2025.",
             fontsize=9.1, color=pb.MUTED, linespacing=1.5)

    raw = OUT / "Unwatermarked graphs" / f"{NAME}.png"
    fig.savefig(raw)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(OUT / f"{NAME}_wm.png")],
                   check=True)
    plt.close(fig)


draw("marriage_delay_fertility", "degree", "College-educated women", "college-educated women", "Women with a bachelor’s degree only. ",
     "those", "Bachelor’s degree or higher (four years of college in 1976): 11% of women in their 40s in 1976, 45% in 2025. ")
draw("marriage_delay_fertility_all", "all", "US women", "women", "", "women",
     "All US women; those in their 40s in 1976 had most of their children in the 1950s and 60s. ")
```
