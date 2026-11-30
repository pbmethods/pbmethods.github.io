# Do older husbands divorce more? 10-year divorce by age gap, his remarriage and his earnings (PSID 1968–2021)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-30.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/age-gap-divorce/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `age_gap_divorce_data.py`

```text
Does the "finish school, then marry an older, well-off man" recipe carry a divorce penalty? PSID, women's first
marriages: 10-year divorce by her age at marriage, the husband-wife age gap, and the husband's early-marriage earnings.

Run:  uv run --with pandas,pyarrow,numpy,statsmodels python notebooks/divorce/age_gap_divorce_data.py
Inputs (notebooks/us_public_data/):
  - psid_marriage_slim.parquet and psid_slim.parquet: the PSID-SHELF 1968-2021 long file's slim extracts.
  - psid_marriage_ids.parquet: REL_MAR1_ID / REL_MAR2_ID (the spouse's person ID on each marriage record), pulled
    from PSIDSHELF_1968_2021_LONG.dta (2021 rows; the marriage history is time-invariant in SHELF). The IDs are
    reciprocal (her marriage-1 spouse lists her on one of his records), so the spouse's birth year is known even
    after a divorce, which cross-sectional surveys (ACS, SIPP) cannot give.
Writes notebooks/divorce/age_gap_divorce.csv (descriptive cells) and age_gap_divorce_model.csv (regression).

Sample: women who are PSID sample members (IW > 0 in an early-marriage wave) with a first marriage (REL_MAR1_MYEAR)
begun 1968-2011, so 10 years have passed by 2021, and whose first husband has a known birth year.
  - Age gap = his birth year minus hers, negative = husband older; reported as years he is older (gap >= 10 means
    he is at least 10 years older).
  - Her age at marriage = wedding year minus her birth year.
  - Husband's earnings = mean real labour earnings (2024 USD) of her husband in survey years 1-3 after the wedding,
    taken from her family unit (the reference person's or the spouse's earnings, whichever she is not, in years the
    reference person is legally married), before any separation. Same rule as divorce_income_quintile_psid.py.
    Ranked as a weighted percentile within wedding decade (1968-79, 1980s, 1990s, 2000-11), so "top 10%" means the
    top 10% of new husbands' early earnings in that decade.
  - Her degree: highest years of schooling she reports in any wave (EDU_YEAR_RP or _SP, by her role) >= 16.
  - Outcome: separated (REL_MAR1_SYEAR) within 10 years of the wedding. A dissolution year with no separation
    year is not counted (SHELF does not give the end type, and those are mostly widowhood).
  - Kept only if she is observed in the panel at wedding + 10 or later, or the marriage ended first (attrition would
    otherwise hide later divorces). Weight = her individual longitudinal weight (IW) in the first early wave.
Cells: weighted 10-year separation share with a 95% interval on Kish's effective n, and the weighted share of
husbands for whom this was also a first marriage.
Model: weighted linear probability model, separated within 10 years on her age at marriage (bins), the gap (bins),
husband earnings rank (bottom 50 / 50-80 / 80-90 / top 10), her degree, and wedding decade; HC1 errors. A second
model adds whether this was also his first marriage (his REL_MAR1_ID names her), since older husbands are more
often remarrying and remarriages break up more.
Waterfall (age_gap_divorce_waterfall.csv): that model plus a graduate-school term (17+ years of schooling, PSID's top
code, so "graduate degree" = at least a year of graduate school). Steps run from the weighted average 10-year risk to
the predicted risk for one couple: she is 25 (23-26 group) with a graduate degree, he is 35 (10+ years older), never
married before, top-10% early-marriage earner, wedding in 2000-11. Each step = coefficients x (profile value -
sample mean) for that variable, so the steps add exactly to the prediction; 95% intervals from the HC1 covariance.
PSID samples few very high earners, so top 1-3% cells are too small to estimate; top 10% is the finest cut.
```

### `age_gap_divorce_chart.py`

```text
Does marrying a man 10+ years older raise divorce risk? Mostly because he is often on his second marriage.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/age_gap_divorce_chart.py
Data: age_gap_divorce.csv and age_gap_divorce_model.csv, built by age_gap_divorce_data.py from the PSID 1968-2021
(PSID-SHELF), women's first marriages begun 1968-2011 with 10 years of follow-up (n = 2,626). See that script's
docstring for the full method; in short:
  - Age gap = how many years older her first husband is (spouse linked through the marriage-record spouse IDs, so
    known even after a divorce). Outcome = separated within 10 years of the wedding. Weighted by PSID individual
    weights.
  - Panel A: women who married at 22-30 (the "finish school, then marry" window), 10-year separation share by gap,
    with the share of husbands for whom it was also a first marriage under each bar.
  - Panel B: weighted linear probability model coefficients (percentage points, 95% HC1 intervals) for 10-year
    separation on her age at marriage, the gap, husband's early-marriage earnings rank within wedding decade, her
    bachelor's degree and wedding decade. The 10+ gap is shown before and after adding whether this was his first
    marriage too; the other rows come from the model with that control.
  - Top 1-3% husbands can't be estimated: PSID has 12 such women (married 22-30, husband top 10% and 10+ older).
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Marriage/ and the original to
Unwatermarked graphs/Marriage/: age_gap_divorce.png
```

### `age_gap_divorce_waterfall_chart.py`

```text
Waterfall: from the average first marriage's 10-year divorce risk to one couple's, step by step.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/age_gap_divorce_waterfall_chart.py
Data: age_gap_divorce_waterfall.csv, built by age_gap_divorce_data.py (waterfall()) from the PSID 1968-2021
(PSID-SHELF), women's first marriages begun 1968-2011 followed 10 years (n = 2,626).
  - Model: weighted linear probability model of separating within 10 years of the wedding on her age at marriage
    (bins), the husband-wife age gap (bins), his early-marriage earnings rank within wedding decade, her bachelor's
    degree, a graduate-school term (17+ years of schooling, PSID's top code), whether it was his first marriage too,
    and wedding decade; HC1 errors.
  - Profile: she is 25 (23-26 group) with a graduate degree, he is 35 (10+ years older), never married before, a
    top-10% earner, wedding in 2000-11.
  - Start bar = the weighted average 10-year risk (in a linear model, the prediction at the sample means). Each step
    = that variable's coefficients x (profile value - sample mean), so the steps add exactly to the profile's
    predicted risk. Steps are measured against the average marriage, not against "none": e.g. "He's never been
    married" is small because most first-time wives' husbands are also first-timers.
  - The last bar changes one thing: he has been married before. Whiskers: 95% intervals.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Marriage/ and the original to
Unwatermarked graphs/Marriage/: age_gap_divorce_waterfall.png
```

## Results

### `age_gap_divorce.csv`

| cut | dim | level | share | lo | hi | n | neff | his_first |
|---|---|---|---|---|---|---|---|---|
| all | gap | she's older | 0.248 | 0.199 | 0.298 | 447 | 296.400 | 0.877 |
| all | gap | 0-3 | 0.231 | 0.204 | 0.257 | 1373 | 958.800 | 0.892 |
| all | gap | 4-6 | 0.286 | 0.235 | 0.337 | 462 | 306.800 | 0.782 |
| all | gap | 7-9 | 0.253 | 0.178 | 0.328 | 186 | 129.100 | 0.553 |
| all | gap | 10+ | 0.362 | 0.270 | 0.453 | 160 | 105.600 | 0.316 |
| all | gap | any | 0.252 | 0.232 | 0.272 | 2628 | 1793.700 | 0.817 |
| her age 22-30 | gap | she's older | 0.224 | 0.165 | 0.283 | 280 | 189.200 | 0.904 |
| her age 22-30 | gap | 0-3 | 0.179 | 0.147 | 0.212 | 787 | 549.800 | 0.920 |
| her age 22-30 | gap | 4-6 | 0.211 | 0.146 | 0.275 | 230 | 154.500 | 0.813 |
| her age 22-30 | gap | 7-9 | 0.215 | 0.120 | 0.311 | 103 | 71.500 | 0.538 |
| her age 22-30 | gap | 10+ | 0.415 | 0.295 | 0.536 | 93 | 64.400 | 0.313 |
| her age 22-30 | gap | any | 0.208 | 0.183 | 0.233 | 1493 | 1027.300 | 0.844 |
| her age 22-30, top 20% husband | gap | she's older | 0.164 | 0.012 | 0.316 | 28 | 22.800 | 0.913 |
| her age 22-30, top 20% husband | gap | 0-3 | 0.102 | 0.048 | 0.156 | 152 | 120.800 | 0.914 |
| her age 22-30, top 20% husband | gap | 4-6 | 0.160 | 0.046 | 0.275 | 47 | 39.300 | 0.777 |
| her age 22-30, top 20% husband | gap | 7-9 | 0.080 | 0.000 | 0.202 | 26 | 19.100 | 0.615 |
| her age 22-30, top 20% husband | gap | 10+ | 0.305 | 0.123 | 0.488 | 29 | 24.500 | 0.162 |
| her age 22-30, top 20% husband | gap | any | 0.137 | 0.092 | 0.182 | 282 | 224.900 | 0.798 |
| her age 22-30, top 10% husband | gap | she's older | 0.159 | 0.000 | 0.378 | 14 | 10.800 | 0.956 |
| her age 22-30, top 10% husband | gap | 0-3 | 0.105 | 0.021 | 0.189 | 57 | 51.400 | 0.959 |
| her age 22-30, top 10% husband | gap | 4-6 | 0.052 | 0.000 | 0.146 | 24 | 21.700 | 0.779 |
| her age 22-30, top 10% husband | gap | 7-9 | 0.000 | 0.000 | 0.000 | 14 | 10.100 | 0.738 |
| her age 22-30, top 10% husband | gap | 10+ | 0.256 | 0.003 | 0.509 | 12 | 11.400 | 0.095 |
| her age 22-30, top 10% husband | gap | any | 0.107 | 0.048 | 0.166 | 121 | 104.200 | 0.825 |
| her age 22-30, degree | gap | she's older | 0.171 | 0.092 | 0.251 | 117 | 86.100 | 0.913 |
| her age 22-30, degree | gap | 0-3 | 0.121 | 0.085 | 0.157 | 400 | 309.700 | 0.938 |
| her age 22-30, degree | gap | 4-6 | 0.197 | 0.103 | 0.290 | 90 | 69.600 | 0.878 |
| her age 22-30, degree | gap | 7-9 | 0.107 | 0.000 | 0.225 | 31 | 26.400 | 0.683 |
| her age 22-30, degree | gap | 10+ | 0.391 | 0.191 | 0.591 | 30 | 22.800 | 0.340 |
| her age 22-30, degree | gap | any | 0.151 | 0.120 | 0.182 | 668 | 513.600 | 0.889 |
| her age 22-30, degree, top 20% husband | gap | she's older | 0.189 | 0.000 | 0.407 | 16 | 12.300 | 0.915 |
| her age 22-30, degree, top 20% husband | gap | 0-3 | 0.072 | 0.016 | 0.129 | 100 | 80.000 | 0.963 |
| her age 22-30, degree, top 20% husband | gap | 4-6 | 0.154 | 0.010 | 0.298 | 27 | 24.200 | 0.964 |
| her age 22-30, degree, top 20% husband | gap | 7-9 | 0.096 | 0.000 | 0.278 | 11 | 10.100 | 0.587 |
| her age 22-30, degree, top 20% husband | gap | 10+ | 0.281 | 0.014 | 0.548 | 12 | 10.900 | 0.203 |
| her age 22-30, degree, top 20% husband | gap | any | 0.115 | 0.062 | 0.169 | 166 | 136.600 | 0.880 |
| all | age | 20 or younger | 0.385 | 0.339 | 0.431 | 584 | 426.700 | 0.857 |
| all | age | 21-22 | 0.272 | 0.223 | 0.321 | 458 | 319.700 | 0.866 |
| all | age | 23-26 | 0.204 | 0.172 | 0.237 | 834 | 585.200 | 0.865 |
| all | age | 27-30 | 0.199 | 0.153 | 0.246 | 431 | 287.300 | 0.794 |
| all | age | 31+ | 0.214 | 0.158 | 0.271 | 321 | 199.500 | 0.614 |
| her age 22-30 | income | bottom 50% | 0.288 | 0.246 | 0.329 | 747 | 461.100 | 0.868 |
| her age 22-30 | income | 50-80th | 0.147 | 0.110 | 0.185 | 464 | 341.300 | 0.843 |
| her age 22-30 | income | 80-90th | 0.163 | 0.097 | 0.229 | 161 | 120.800 | 0.774 |
| her age 22-30 | income | top 10% | 0.107 | 0.048 | 0.166 | 121 | 104.200 | 0.825 |
| recipe: age 22-30, he 10+ older, top 20% | recipe | recipe | 0.305 | 0.123 | 0.488 | 29 | 24.500 | 0.162 |
| recipe: age 22-30, he 10+ older, top 20% | recipe | peers | 0.206 | 0.181 | 0.231 | 1464 | 1003.200 | 0.859 |

_Every 1th row of 47 shown; full file: [age_gap_divorce.csv](age_gap_divorce.csv)._

### `age_gap_divorce_model.csv`

|  | coef | lo | hi | p | n | model |
|---|---|---|---|---|---|---|
| Intercept | 0.284 | 0.209 | 0.358 | 0.000 | 2626 | main |
| C(age_grp, Treatment('23-26'))[T.20 or younger] | 0.115 | 0.053 | 0.177 | 0.000 | 2626 | main |
| C(age_grp, Treatment('23-26'))[T.21-22] | 0.039 | -0.020 | 0.097 | 0.194 | 2626 | main |
| C(age_grp, Treatment('23-26'))[T.27-30] | 0.009 | -0.046 | 0.065 | 0.737 | 2626 | main |
| C(age_grp, Treatment('23-26'))[T.31+] | 0.018 | -0.049 | 0.086 | 0.591 | 2626 | main |
| C(gap_grp, Treatment('0-3'))[T.she's older] | 0.045 | -0.011 | 0.102 | 0.117 | 2626 | main |
| C(gap_grp, Treatment('0-3'))[T.4-6] | 0.058 | 0.003 | 0.113 | 0.040 | 2626 | main |
| C(gap_grp, Treatment('0-3'))[T.7-9] | 0.034 | -0.039 | 0.107 | 0.359 | 2626 | main |
| C(gap_grp, Treatment('0-3'))[T.10+] | 0.149 | 0.052 | 0.246 | 0.003 | 2626 | main |
| C(inc_grp, Treatment('bottom 50%'))[T.50-80th] | -0.133 | -0.178 | -0.088 | 0.000 | 2626 | main |
| C(inc_grp, Treatment('bottom 50%'))[T.80-90th] | -0.126 | -0.191 | -0.061 | 0.000 | 2626 | main |
| C(inc_grp, Treatment('bottom 50%'))[T.top 10%] | -0.153 | -0.220 | -0.087 | 0.000 | 2626 | main |
| C(decade)[T.1980s] | 0.038 | -0.028 | 0.104 | 0.258 | 2626 | main |
| C(decade)[T.1990s] | -0.008 | -0.076 | 0.060 | 0.812 | 2626 | main |
| C(decade)[T.2000-11] | 0.005 | -0.063 | 0.073 | 0.885 | 2626 | main |
| ba | -0.083 | -0.125 | -0.041 | 0.000 | 2626 | main |
| Intercept | 0.454 | 0.368 | 0.539 | 0.000 | 2626 | with his_first |
| C(age_grp, Treatment('23-26'))[T.20 or younger] | 0.132 | 0.071 | 0.192 | 0.000 | 2626 | with his_first |
| C(age_grp, Treatment('23-26'))[T.21-22] | 0.048 | -0.009 | 0.105 | 0.099 | 2626 | with his_first |
| C(age_grp, Treatment('23-26'))[T.27-30] | -0.008 | -0.064 | 0.047 | 0.771 | 2626 | with his_first |
| C(age_grp, Treatment('23-26'))[T.31+] | -0.045 | -0.112 | 0.023 | 0.193 | 2626 | with his_first |
| C(gap_grp, Treatment('0-3'))[T.she's older] | 0.059 | 0.003 | 0.115 | 0.039 | 2626 | with his_first |
| C(gap_grp, Treatment('0-3'))[T.4-6] | 0.034 | -0.022 | 0.089 | 0.235 | 2626 | with his_first |
| C(gap_grp, Treatment('0-3'))[T.7-9] | -0.043 | -0.119 | 0.033 | 0.268 | 2626 | with his_first |
| C(gap_grp, Treatment('0-3'))[T.10+] | 0.020 | -0.079 | 0.118 | 0.692 | 2626 | with his_first |
| C(inc_grp, Treatment('bottom 50%'))[T.50-80th] | -0.129 | -0.173 | -0.085 | 0.000 | 2626 | with his_first |
| C(inc_grp, Treatment('bottom 50%'))[T.80-90th] | -0.131 | -0.194 | -0.067 | 0.000 | 2626 | with his_first |
| C(inc_grp, Treatment('bottom 50%'))[T.top 10%] | -0.150 | -0.215 | -0.085 | 0.000 | 2626 | with his_first |
| C(decade)[T.1980s] | 0.077 | 0.016 | 0.137 | 0.013 | 2626 | with his_first |
| C(decade)[T.1990s] | 0.044 | -0.019 | 0.107 | 0.170 | 2626 | with his_first |
| C(decade)[T.2000-11] | 0.062 | -0.001 | 0.125 | 0.052 | 2626 | with his_first |
| ba | -0.070 | -0.111 | -0.029 | 0.001 | 2626 | with his_first |
| his_first | -0.244 | -0.305 | -0.183 | 0.000 | 2626 | with his_first |

### `age_gap_divorce_waterfall.csv`

| step | label | value | lo | hi | grad_coef | grad_lo | grad_hi | n |
|---|---|---|---|---|---|---|---|---|
| start | Average first marriage, 1968–2011 | 0.252 |  |  | 0.064 | 0.011 | 0.117 | 2626 |
| decade | Married in 2000–11 | 0.009 | -0.020 | 0.037 | 0.064 | 0.011 | 0.117 | 2626 |
| age | She's 25 | -0.025 | -0.051 | 0.002 | 0.064 | 0.011 | 0.117 | 2626 |
| degree | She has a graduate degree | -0.012 | -0.046 | 0.023 | 0.064 | 0.011 | 0.117 | 2626 |
| first | He's never been married | -0.045 | -0.056 | -0.034 | 0.064 | 0.011 | 0.117 | 2626 |
| income | He's a top-10% earner | -0.084 | -0.138 | -0.029 | 0.064 | 0.011 | 0.117 | 2626 |
| gap | He's 10 years older | 0.007 | -0.084 | 0.097 | 0.064 | 0.011 | 0.117 | 2626 |
| end | Her 10-year divorce risk | 0.102 | -0.021 | 0.225 | 0.064 | 0.011 | 0.117 | 2626 |
| alt | Same, but he's been married before | 0.348 | 0.224 | 0.472 | 0.064 | 0.011 | 0.117 | 2626 |

## Notes and caveats

# Caveats: age gap, husband's income and divorce (PSID)

- **Small sample.** 2,626 women's first marriages in all, and only 93 in the 10+ gap cell for women who married at
  22–30. Top 1–3% husbands can't be estimated (12 women married at 22–30 to a top-10% husband 10+ years older), so
  the finest income cut is the top 10%.
- **The gap and his remarriage are hard to separate.** Only about 30% of husbands 10+ years older were marrying for
  the first time, against about 90% of near-age husbands. Among the 24 women whose 10+-years-older husband was
  also marrying for the first time, the raw 10-year separation rate is 35% (95% interval 14–56%), vs 17% with
  younger first-time husbands. The model's "allowing for it" estimate (+2 points) assumes the two effects add up. The
  data can't rule out a gap penalty of up to about +12 points, or a real one among first-time husbands.
- **Separation, not divorce decree**, within 10 years of the wedding. A marriage that ended without a separation
  year (mostly widowhood) counts as intact. Older husbands die sooner, so this slightly flatters the 10+ gap group's
  "intact" share.
- **Husband's earnings are early-marriage labor earnings** (1–3 years after the wedding), ranked within wedding
  decade. Not wealth. PSID undersamples very high earners.
- **Her degree** is the highest schooling she reports in any wave, not at the wedding.
- **Attrition**: women not seen 10 years after the wedding (and not separated before) are dropped.
- **Weddings span 1968–2011**, with decade controls in the model. Descriptive and associational: women who marry
  much older men differ in other ways too.
- **Waterfall profile (25-year-old with a graduate degree, 35-year-old never-married top-10% earner).** This is a model
  prediction for a couple the data barely contains, built by adding up average effects; its 95% interval runs from
  about 0 to 23%. "Graduate degree" means at least a year of graduate school (PSID tops schooling at 17 years). On
  top of a bachelor's, graduate school *raises* the estimated risk by about 6 points (95% interval 1–12), so the
  degree step is smaller than a bachelor's alone would give. That may be real (the literature is mixed) or noise.
- **The steps are measured from the average marriage**, not from zero. "He's never been married" looks small
  (−4.5) because most husbands in the sample were already first-timers. Against a remarrying husband it is worth
  about 24 points, which is the gap between the last two bars.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `age_gap_divorce_data.py`

```python
"""Does the "finish school, then marry an older, well-off man" recipe carry a divorce penalty? PSID, women's first
marriages: 10-year divorce by her age at marriage, the husband-wife age gap, and the husband's early-marriage earnings.

Run:  uv run --with pandas,pyarrow,numpy,statsmodels python notebooks/divorce/age_gap_divorce_data.py
Inputs (notebooks/us_public_data/):
  - psid_marriage_slim.parquet and psid_slim.parquet: the PSID-SHELF 1968-2021 long file's slim extracts.
  - psid_marriage_ids.parquet: REL_MAR1_ID / REL_MAR2_ID (the spouse's person ID on each marriage record), pulled
    from PSIDSHELF_1968_2021_LONG.dta (2021 rows; the marriage history is time-invariant in SHELF). The IDs are
    reciprocal (her marriage-1 spouse lists her on one of his records), so the spouse's birth year is known even
    after a divorce, which cross-sectional surveys (ACS, SIPP) cannot give.
Writes notebooks/divorce/age_gap_divorce.csv (descriptive cells) and age_gap_divorce_model.csv (regression).

Sample: women who are PSID sample members (IW > 0 in an early-marriage wave) with a first marriage (REL_MAR1_MYEAR)
begun 1968-2011, so 10 years have passed by 2021, and whose first husband has a known birth year.
  - Age gap = his birth year minus hers, negative = husband older; reported as years he is older (gap >= 10 means
    he is at least 10 years older).
  - Her age at marriage = wedding year minus her birth year.
  - Husband's earnings = mean real labour earnings (2024 USD) of her husband in survey years 1-3 after the wedding,
    taken from her family unit (the reference person's or the spouse's earnings, whichever she is not, in years the
    reference person is legally married), before any separation. Same rule as divorce_income_quintile_psid.py.
    Ranked as a weighted percentile within wedding decade (1968-79, 1980s, 1990s, 2000-11), so "top 10%" means the
    top 10% of new husbands' early earnings in that decade.
  - Her degree: highest years of schooling she reports in any wave (EDU_YEAR_RP or _SP, by her role) >= 16.
  - Outcome: separated (REL_MAR1_SYEAR) within 10 years of the wedding. A dissolution year with no separation
    year is not counted (SHELF does not give the end type, and those are mostly widowhood).
  - Kept only if she is observed in the panel at wedding + 10 or later, or the marriage ended first (attrition would
    otherwise hide later divorces). Weight = her individual longitudinal weight (IW) in the first early wave.
Cells: weighted 10-year separation share with a 95% interval on Kish's effective n, and the weighted share of
husbands for whom this was also a first marriage.
Model: weighted linear probability model, separated within 10 years on her age at marriage (bins), the gap (bins),
husband earnings rank (bottom 50 / 50-80 / 80-90 / top 10), her degree, and wedding decade; HC1 errors. A second
model adds whether this was also his first marriage (his REL_MAR1_ID names her), since older husbands are more
often remarrying and remarriages break up more.
Waterfall (age_gap_divorce_waterfall.csv): that model plus a graduate-school term (17+ years of schooling, PSID's top
code, so "graduate degree" = at least a year of graduate school). Steps run from the weighted average 10-year risk to
the predicted risk for one couple: she is 25 (23-26 group) with a graduate degree, he is 35 (10+ years older), never
married before, top-10% early-marriage earner, wedding in 2000-11. Each step = coefficients x (profile value -
sample mean) for that variable, so the steps add exactly to the prediction; 95% intervals from the HC1 covariance.
PSID samples few very high earners, so top 1-3% cells are too small to estimate; top 10% is the finest cut.
"""
from pathlib import Path

import numpy as np
import pandas as pd
import statsmodels.formula.api as smf

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
OUT = HERE / "age_gap_divorce.csv"
OUT_MODEL = HERE / "age_gap_divorce_model.csv"
OUT_WATERFALL = HERE / "age_gap_divorce_waterfall.csv"
FIRST, LAST, HORIZON = 1968, 2011, 10
NUM = ["DEMO_SEX", "DEMO_BIRTH_YEAR", "REL_MAR1_MYEAR", "REL_MAR1_SYEAR", "REL_MAR1_DYEAR", "REL", "FAM_MARRIED"]


def wq_rank(v, w):
    o = np.argsort(v, kind="stable")
    cw = np.cumsum(w[o]) - 0.5 * w[o]
    r = np.empty(len(v))
    r[o] = cw / w.sum()
    return r


def build():
    d = pd.read_parquet(DATA / "psid_marriage_slim.parquet",
                        columns=["ID", "YEAR", "IW", "EARN_TOT_RD_RP", "EARN_TOT_RD_SP"] + NUM)
    for c in NUM:
        d[c] = pd.to_numeric(d[c], errors="coerce")
    birth = d.groupby("ID").DEMO_BIRTH_YEAR.max()
    edu = pd.read_parquet(DATA / "psid_slim.parquet", columns=["ID", "REL", "EDU_YEAR_RP", "EDU_YEAR_SP"])
    edu["own"] = np.where(edu.REL == 1, edu.EDU_YEAR_RP, np.where(edu.REL == 2, edu.EDU_YEAR_SP, np.nan))
    edu = edu[edu.own.between(0, 17)].groupby("ID").own.max()
    ids = pd.read_parquet(DATA / "psid_marriage_ids.parquet").set_index("ID")

    w = d[(d.DEMO_SEX == 2) & d.REL_MAR1_MYEAR.between(FIRST, LAST)].copy()
    h = np.where((w.REL == 2) & (w.FAM_MARRIED == 1), w.EARN_TOT_RD_RP,
                 np.where((w.REL == 1) & (w.FAM_MARRIED == 1), w.EARN_TOT_RD_SP, np.nan))
    w["h_earn"] = h
    per = w.groupby("ID").agg(m=("REL_MAR1_MYEAR", "first"), s=("REL_MAR1_SYEAR", "first"),
                              e=("REL_MAR1_DYEAR", "first"), last_seen=("YEAR", "max"), birth=("DEMO_BIRTH_YEAR", "max"))
    early = w.merge(per[["m", "s"]], left_on="ID", right_index=True)
    early = early[(early.YEAR - early.m).between(1, 3) & ~(early.YEAR >= early.s) & early.h_earn.notna() & (early.IW > 0)]
    inc = early.sort_values("YEAR").groupby("ID").agg(inc=("h_earn", "mean"), w=("IW", "first"))
    p = per.join(inc, how="inner").join(ids.REL_MAR1_ID.rename("spouse"), how="left")
    p["h_birth"] = p.spouse.map(birth)
    # his first marriage? his marriage-1 record names her (spouse IDs are reciprocal)
    p["his_first"] = (p.spouse.map(ids.REL_MAR1_ID) == p.index.to_series()).astype(float)
    p.loc[~p.spouse.isin(ids.index), "his_first"] = np.nan
    p["edu"] = edu.reindex(p.index)
    n0 = len(p)
    p = p[p.h_birth.notna() & p.birth.notna()].copy()
    print(f"{n0} women's first marriages with early husband earnings; {len(p)} with husband's birth year")
    p["sep10"] = (p.s <= p.m + HORIZON).astype(float)
    p = p[(p.last_seen >= p.m + HORIZON) | (p.sep10 == 1)].copy()
    p["older"] = p.birth - p.h_birth  # years the husband is older
    p["age_mar"] = p.m - p.birth
    p = p[p.age_mar.between(16, 45) & p.older.between(-15, 30)]
    p["ba"] = (p.edu >= 16).astype(float)
    p["decade"] = pd.cut(p.m, [1967, 1979, 1989, 1999, 2011], labels=["1968-79", "1980s", "1990s", "2000-11"])
    p["rank"] = np.nan
    for _, g in p.groupby("decade", observed=True):
        p.loc[g.index, "rank"] = wq_rank(g.inc.to_numpy(), g.w.to_numpy())
    p["inc_grp"] = pd.cut(p["rank"], [-0.01, 0.5, 0.8, 0.9, 1.01], labels=["bottom 50%", "50-80th", "80-90th", "top 10%"])
    p["gap_grp"] = pd.cut(p.older, [-99, -1, 3, 6, 9, 99], labels=["she's older", "0-3", "4-6", "7-9", "10+"])
    p["age_grp"] = pd.cut(p.age_mar, [15, 20, 22, 26, 30, 45], labels=["20 or younger", "21-22", "23-26", "27-30", "31+"])
    print(f"{len(p)} in sample after follow-up and range checks")
    return p


def cell(g):
    w, y = g.w.to_numpy(), g.sep10.to_numpy()
    if len(g) == 0:
        return dict(share=np.nan, lo=np.nan, hi=np.nan, n=0, neff=0, his_first=np.nan)
    pr = (w * y).sum() / w.sum()
    neff = w.sum() ** 2 / (w ** 2).sum()
    se = np.sqrt(pr * (1 - pr) / neff)
    hf = (w * g.his_first.to_numpy()).sum() / w.sum()
    return dict(share=pr, lo=max(pr - 1.96 * se, 0), hi=min(pr + 1.96 * se, 1), n=len(g), neff=round(neff, 1),
                his_first=hf)


def waterfall(q, formula):
    """Steps from the average first marriage to one profile: she's 25 with a graduate degree, he's 35, never married
    before, top-10% earner, married 2000-11. Uses the his_first model plus a graduate-school term (17+ years of
    schooling, PSID's top code), so each step = coefficient x (profile value - weighted sample mean) summed over the
    term's columns. In a linear model the prediction at the sample means is the sample mean, so the start is the
    weighted average risk and the steps add exactly to the profile's predicted risk."""
    from patsy import dmatrices

    q = q.copy()
    q["grad"] = (q.edu >= 17).astype(float)
    mod = smf.wls(formula + " + grad", data=q, weights=q.w).fit(cov_type="HC1")
    X = pd.DataFrame(mod.model.exog, columns=mod.model.exog_names)
    w = q.w.to_numpy()
    xbar = (X.mul(w, axis=0)).sum() / w.sum()
    prof = pd.DataFrame(dict(age_grp=["23-26"], gap_grp=["10+"], inc_grp=["top 10%"], ba=[1.0], grad=[1.0],
                             decade=["2000-11"], his_first=[1.0], sep10=[0.0]))
    for c in ["age_grp", "gap_grp", "inc_grp", "decade"]:
        prof[c] = pd.Categorical(prof[c], categories=q[c].cat.categories)
    # profile's design row: build the matrix on sample + profile and take the last row, so dummies match the fit
    both = pd.concat([q[prof.columns], prof], ignore_index=True)
    _, Xb = dmatrices(formula + " + grad", both, return_type="dataframe")
    xp = Xb.iloc[-1][X.columns]
    V = mod.cov_params()
    terms = [("start", "Average first marriage, 1968–2011", None),
             ("decade", "Married in 2000–11", "decade"),
             ("age", "She's 25", "age_grp"),
             ("degree", "She has a graduate degree", ("ba", "grad")),
             ("first", "He's never been married", ("his_first",)),
             ("income", "He's a top-10% earner", "inc_grp"),
             ("gap", "He's 10 years older", "gap_grp")]
    rows = []
    for key, lab, t in terms:
        if t is None:
            v, se = float(xbar @ mod.params), np.nan
        else:
            cols = [c for c in X.columns if (c in t if isinstance(t, tuple) else c.startswith(f"C({t}"))]
            d = (xp[cols] - xbar[cols])
            v = float(d @ mod.params[cols])
            se = float(np.sqrt(d @ V.loc[cols, cols] @ d))
        rows.append(dict(step=key, label=lab, value=v, lo=v - 1.96 * se, hi=v + 1.96 * se))
    pred = float(xp @ mod.params)
    se = float(np.sqrt(xp @ V @ xp))
    rows.append(dict(step="end", label="Her 10-year divorce risk", value=pred, lo=pred - 1.96 * se, hi=pred + 1.96 * se))
    # counterfactual: same couple, but he has been married before
    alt = xp.copy()
    alt["his_first"] = 0.0
    pa, sa = float(alt @ mod.params), float(np.sqrt(alt @ V @ alt))
    rows.append(dict(step="alt", label="Same, but he's been married before", value=pa, lo=pa - 1.96 * sa,
                     hi=pa + 1.96 * sa))
    out = pd.DataFrame(rows)
    out["grad_coef"] = mod.params["grad"]
    out["grad_lo"], out["grad_hi"] = mod.conf_int().loc["grad"]
    out["n"] = int(mod.nobs)
    assert abs(out.value.iloc[:-2].sum() - pred) < 1e-9
    out.to_csv(OUT_WATERFALL, index=False, float_format="%.4f")
    print(out.round(3).to_string(index=False))


def main():
    p = build()
    rows = []
    recipe_age = p.age_mar.between(22, 30)
    cuts = {
        "all": p,
        "her age 22-30": p[recipe_age],
        "her age 22-30, top 20% husband": p[recipe_age & (p["rank"] >= 0.8)],
        "her age 22-30, top 10% husband": p[recipe_age & (p["rank"] >= 0.9)],
        "her age 22-30, degree": p[recipe_age & (p.ba == 1)],
        "her age 22-30, degree, top 20% husband": p[recipe_age & (p.ba == 1) & (p["rank"] >= 0.8)],
    }
    for name, g in cuts.items():
        for gap, gg in g.groupby("gap_grp", observed=False):
            rows.append(dict(cut=name, dim="gap", level=str(gap), **cell(gg)))
        rows.append(dict(cut=name, dim="gap", level="any", **cell(g)))
    for age, gg in p.groupby("age_grp", observed=False):
        rows.append(dict(cut="all", dim="age", level=str(age), **cell(gg)))
    for inc, gg in p[recipe_age].groupby("inc_grp", observed=False):
        rows.append(dict(cut="her age 22-30", dim="income", level=str(inc), **cell(gg)))
    # the recipe itself vs her peers who married at the same ages
    rec = recipe_age & (p.older >= 10) & (p["rank"] >= 0.8)
    rows.append(dict(cut="recipe: age 22-30, he 10+ older, top 20%", dim="recipe", level="recipe", **cell(p[rec])))
    rows.append(dict(cut="recipe: age 22-30, he 10+ older, top 20%", dim="recipe", level="peers", **cell(p[recipe_age & ~rec])))
    out = pd.DataFrame(rows)
    out.to_csv(OUT, index=False, float_format="%.4f")
    print(out.to_string(index=False))

    q = p.dropna(subset=["inc_grp", "gap_grp", "age_grp", "edu"]).copy()
    mod = smf.wls("sep10 ~ C(age_grp, Treatment('23-26')) + C(gap_grp, Treatment('0-3')) + "
                  "C(inc_grp, Treatment('bottom 50%')) + ba + C(decade)", data=q, weights=q.w).fit(cov_type="HC1")
    ci = mod.conf_int()
    m = pd.DataFrame(dict(coef=mod.params, lo=ci[0], hi=ci[1], p=mod.pvalues))
    m["n"] = int(mod.nobs)
    m["model"] = "main"
    # robustness: add whether this is his first marriage (older husbands are more often remarrying)
    q2 = q.dropna(subset=["his_first"])
    mod2 = smf.wls(mod.model.formula + " + his_first", data=q2, weights=q2.w).fit(cov_type="HC1")
    ci2 = mod2.conf_int()
    m2 = pd.DataFrame(dict(coef=mod2.params, lo=ci2[0], hi=ci2[1], p=mod2.pvalues))
    m2["n"] = int(mod2.nobs)
    m2["model"] = "with his_first"
    print("10+ gap, his first marriage:", q.groupby("gap_grp", observed=True).his_first.mean().round(2).to_dict())
    m = pd.concat([m, m2])
    m.to_csv(OUT_MODEL, float_format="%.4f")
    waterfall(q2, mod2.model.formula)
    print(m.round(3).to_string())
    print("wrote", OUT, OUT_MODEL)


if __name__ == "__main__":
    main()
```

### `age_gap_divorce_chart.py`

```python
"""Does marrying a man 10+ years older raise divorce risk? Mostly because he is often on his second marriage.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/age_gap_divorce_chart.py
Data: age_gap_divorce.csv and age_gap_divorce_model.csv, built by age_gap_divorce_data.py from the PSID 1968-2021
(PSID-SHELF), women's first marriages begun 1968-2011 with 10 years of follow-up (n = 2,626). See that script's
docstring for the full method; in short:
  - Age gap = how many years older her first husband is (spouse linked through the marriage-record spouse IDs, so
    known even after a divorce). Outcome = separated within 10 years of the wedding. Weighted by PSID individual
    weights.
  - Panel A: women who married at 22-30 (the "finish school, then marry" window), 10-year separation share by gap,
    with the share of husbands for whom it was also a first marriage under each bar.
  - Panel B: weighted linear probability model coefficients (percentage points, 95% HC1 intervals) for 10-year
    separation on her age at marriage, the gap, husband's early-marriage earnings rank within wedding decade, her
    bachelor's degree and wedding decade. The 10+ gap is shown before and after adding whether this was his first
    marriage too; the other rows come from the model with that control.
  - Top 1-3% husbands can't be estimated: PSID has 12 such women (married 22-30, husband top 10% and 10+ older).
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Marriage/ and the original to
Unwatermarked graphs/Marriage/: age_gap_divorce.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "age_gap_divorce"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
GAP_LABELS = {"she's older": "She's\nolder", "0-3": "0–3", "4-6": "4–6", "7-9": "7–9", "10+": "10+"}

FOOTNOTE = (
    "Source: Panel Study of Income Dynamics 1968–2021 (PSID-SHELF), women's first marriages begun 1968–2011, followed "
    "10 years (n = 2,626; 1,493 married at 22–30), weighted. Divorced = separated within\n10 years of the wedding. "
    "Husband's earnings = his labor earnings 1–3 years after the wedding, ranked within wedding decade. B: linear "
    "probability model with her age at marriage, the gap, his earnings rank,\nher degree, wedding decade and (except "
    "the gray dot) whether it was his first marriage. Top 1–3% husbands can't be split out: PSID has only 12 such "
    "women. Bars and whiskers: 95% intervals."
)


def main():
    c = pd.read_csv(HERE / "age_gap_divorce.csv")
    m = pd.read_csv(HERE / "age_gap_divorce_model.csv", index_col=0)
    a_ = c[(c.cut == "her age 22-30") & (c.dim == "gap") & (c.level != "any")].set_index("level").loc[list(GAP_LABELS)]
    main_m = m[m.model == "main"]
    full = m[m.model == "with his_first"]
    gap_key = "C(gap_grp, Treatment('0-3'))[T.10+]"

    fig = plt.figure(figsize=(13, 7.6))
    gs = fig.add_gridspec(1, 2, left=0.055, right=0.975, top=0.79, bottom=0.2, wspace=0.42, width_ratios=[1, 1.05])
    a, b = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])

    fig.text(0.055, 0.945, "Older husbands divorce more mostly because they've been married before",
             fontsize=19, fontweight="bold", ha="left")
    lo10 = a_.loc["10+"]
    fig.text(0.055, 0.88, f"Women who married at 22–30: {lo10.share * 100:.0f}% of matches with a man 10+ years older ended "
             f"within 10 years, vs {a_.loc['0-3'].share * 100:.0f}% with a near-age man. But only "
             f"{lo10.his_first * 100:.0f}% of those older men\nwere marrying for the first time. Allow for that, and the "
             f"age gap's own effect shrinks to about zero; a well-paid husband and her degree still help.",
             fontsize=11.5, color=INK2, ha="left", linespacing=1.4)

    # A: bars by gap
    x = np.arange(len(a_))
    y = a_.share.to_numpy() * 100
    a.bar(x, y, width=0.68, color=[pb.RED if k == "10+" else pb.NAVY for k in a_.index], zorder=2)
    a.errorbar(x, y, yerr=[y - a_.lo * 100, a_.hi * 100 - y], fmt="none", ecolor=MUTED, elinewidth=1, zorder=3)
    for xi, yi, hi in zip(x, y, a_.hi * 100):
        a.text(xi, hi + 1.2, f"{yi:.0f}%", ha="center", va="bottom", fontsize=10.5, fontweight="bold", color=INK)
    a.set_xticks(x)
    a.set_xticklabels([f"{GAP_LABELS[k]}\n{hf * 100:.0f}%" for k, hf in zip(a_.index, a_.his_first)], fontsize=10)
    a.set_ylim(0, 60)
    a.set_yticks(range(0, 61, 10))
    a.set_yticklabels([f"{v}%" for v in range(0, 61, 10)])
    a.set_xlabel("Years the husband is older (second line: share of husbands marrying for the first time)", color=INK2,
                 labelpad=8)
    a.grid(axis="x", visible=False)
    a.set_title("A  Divorced within 10 years, women married at 22–30", loc="left", fontsize=12.5, fontweight="bold",
                pad=10)

    # B: model effects
    rows = [
        ("Husband 10+ years older,\nignoring his marital history", main_m.loc[gap_key], pb.GRAYS[0]),
        ("Husband 10+ years older,\nallowing for it", full.loc[gap_key], pb.RED),
        ("His first marriage too", full.loc["his_first"], pb.NAVY),
        ("Husband's earnings top 10%\n(vs bottom half)", full.loc["C(inc_grp, Treatment('bottom 50%'))[T.top 10%]"],
         pb.NAVY),
        ("Husband's earnings 50th–80th\n(vs bottom half)", full.loc["C(inc_grp, Treatment('bottom 50%'))[T.50-80th]"],
         pb.NAVY),
        ("She has a bachelor's degree", full.loc["ba"], pb.NAVY),
        ("She married at 20 or younger\n(vs 23–26)", full.loc["C(age_grp, Treatment('23-26'))[T.20 or younger]"], pb.NAVY),
    ]
    yy = np.arange(len(rows))[::-1]
    for yi, (lab, r, col) in zip(yy, rows):
        b.plot([r.lo * 100, r.hi * 100], [yi, yi], color=col, lw=2, solid_capstyle="round", zorder=2)
        b.plot(r.coef * 100, yi, "o", color=col, ms=9, mec=pb.SURFACE, mew=1.5, zorder=3)
        neg = r.coef < 0
        b.text(r.lo * 100 - 1.2 if neg else r.hi * 100 + 1.2, yi, f"{r.coef * 100:+.0f}".replace("-", "−"),
               va="center", ha="right" if neg else "left", fontsize=10.5, fontweight="bold", color=INK)
    b.axvline(0, color=INK2, lw=1, zorder=1)
    b.set_yticks(yy)
    b.set_yticklabels([r[0] for r in rows], fontsize=10.2, linespacing=1.1)
    b.set_xlim(-38, 30)
    b.set_xticks(range(-30, 31, 10))
    b.set_xticklabels([f"{v:+d}" if v else "0" for v in range(-30, 31, 10)])
    b.set_xlabel("Change in 10-year divorce risk, percentage points", color=INK2)
    b.grid(axis="y", visible=False)
    b.set_title("B  What moves the risk, all else equal", loc="left", fontsize=12.5, fontweight="bold", pad=10)

    fig.text(0.055, 0.025, FOOTNOTE, fontsize=8.3, color=MUTED, ha="left", va="bottom", linespacing=1.45)

    orig = NOTES / "Unwatermarked graphs" / "Marriage" / f"{NAME}.png"
    wm = NOTES / "Marriage" / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    wm.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```

### `age_gap_divorce_waterfall_chart.py`

```python
"""Waterfall: from the average first marriage's 10-year divorce risk to one couple's, step by step.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/age_gap_divorce_waterfall_chart.py
Data: age_gap_divorce_waterfall.csv, built by age_gap_divorce_data.py (waterfall()) from the PSID 1968-2021
(PSID-SHELF), women's first marriages begun 1968-2011 followed 10 years (n = 2,626).
  - Model: weighted linear probability model of separating within 10 years of the wedding on her age at marriage
    (bins), the husband-wife age gap (bins), his early-marriage earnings rank within wedding decade, her bachelor's
    degree, a graduate-school term (17+ years of schooling, PSID's top code), whether it was his first marriage too,
    and wedding decade; HC1 errors.
  - Profile: she is 25 (23-26 group) with a graduate degree, he is 35 (10+ years older), never married before, a
    top-10% earner, wedding in 2000-11.
  - Start bar = the weighted average 10-year risk (in a linear model, the prediction at the sample means). Each step
    = that variable's coefficients x (profile value - sample mean), so the steps add exactly to the profile's
    predicted risk. Steps are measured against the average marriage, not against "none": e.g. "He's never been
    married" is small because most first-time wives' husbands are also first-timers.
  - The last bar changes one thing: he has been married before. Whiskers: 95% intervals.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Marriage/ and the original to
Unwatermarked graphs/Marriage/: age_gap_divorce_waterfall.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "age_gap_divorce_waterfall"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
LABELS = {
    "start": "Average\nfirst marriage,\n1968–2011",
    "decade": "Married\nin 2000s",
    "age": "She's 25",
    "degree": "She has a\ngrad degree",
    "first": "He's never\nbeen married",
    "income": "He's a\ntop-10%\nearner",
    "gap": "He's 10\nyears older",
    "end": "Her 10-year\ndivorce risk",
    "alt": "Same, but he's\nbeen married\nbefore",
}
FOOTNOTE = (
    "Source: Panel Study of Income Dynamics 1968–2021 (PSID-SHELF), women's first marriages begun 1968–2011, followed "
    "10 years (n = 2,626), weighted. Divorce = separated within 10 years of the wedding.\nLinear probability model with "
    "her age at marriage, her degree, graduate school (17+ years of schooling, PSID's top code), his first marriage or "
    "not, his earnings 1–3 years after the wedding\n(ranked within decade), the age gap and wedding decade. Each step "
    "moves one variable from the sample average to this couple, so the steps add up exactly. Whiskers: 95% intervals."
)


def main():
    w = pd.read_csv(HERE / "age_gap_divorce_waterfall.csv").set_index("step")
    steps = ["decade", "age", "degree", "first", "income", "gap"]
    order = ["start"] + steps + ["end", "alt"]
    x = {k: i for i, k in enumerate(order)}
    x["alt"] += 0.35  # set the counterfactual apart

    fig = plt.figure(figsize=(13, 7.6))
    ax = fig.add_axes([0.055, 0.215, 0.92, 0.6])
    end, alt, gap = w.loc["end"], w.loc["alt"], w.loc["gap"]
    fig.text(0.055, 0.945, f"Grad at 25, never-married top earner at 35: about a {end.value * 100:.0f}% chance of "
             f"divorce within 10 years", fontsize=19, fontweight="bold", ha="left")
    fig.text(0.055, 0.88, f"Steps from the average first marriage's 10-year divorce risk ({w.loc['start'].value * 100:.0f}%) "
             f"to this couple's. The 10-year age gap adds about {gap.value * 100:.0f} point "
             f"(95% interval {gap.lo * 100:+.0f} to {gap.hi * 100:+.0f}).".replace("(95% interval -", "(95% interval −") + f"\nWhat matters more is who he is: a top earner "
             f"cuts the risk, and if he had been married before, the same couple's risk would be "
             f"{alt.value * 100:.0f}%.", fontsize=11.5, color=INK2, ha="left", linespacing=1.4)

    bw = 0.62
    level = w.loc["start"].value * 100
    ax.bar(x["start"], level, width=bw, color=pb.NAVY, zorder=2)
    ax.text(x["start"], level + 1, f"{level:.0f}%", ha="center", va="bottom", fontsize=11, fontweight="bold", color=INK)
    for k in steps:
        v = w.loc[k].value * 100
        new = level + v
        col = pb.RED if k == "gap" else (pb.NAVY_RAMP[0] if v < 0 else pb.GRAYS[0])
        ax.bar(x[k], v, bottom=level, width=bw, color=col, zorder=2)
        ax.plot([x[k] - 1 + bw / 2, x[k] - bw / 2], [level, level], color=MUTED, lw=0.8, zorder=1)
        top = max(level, new)
        ax.text(x[k], top + 1, f"{v:+.1f}".replace("-", "−"), ha="center", va="bottom", fontsize=10.5,
                fontweight="bold", color=INK)
        level = new
    ax.plot([x["gap"] + bw / 2, x["end"] - bw / 2], [level, level], color=MUTED, lw=0.8, zorder=1)
    for k, col in [("end", pb.NAVY), ("alt", pb.GRAYS[1])]:
        r = w.loc[k]
        ax.bar(x[k], r.value * 100, width=bw, color=col, zorder=2)
        ax.errorbar(x[k], r.value * 100, yerr=[[r.value * 100 - max(r.lo, 0) * 100], [(r.hi - r.value) * 100]],
                    fmt="none", ecolor=MUTED, elinewidth=1, zorder=3)
        ax.text(x[k] + bw / 2 + 0.05, r.value * 100, f"{r.value * 100:.0f}%", ha="left", va="center", fontsize=12,
                fontweight="bold", color=INK)
    ax.axvline((x["end"] + x["alt"]) / 2, color=pb.GRID if hasattr(pb, "GRID") else "#e4e3df", lw=1, ls=(0, (2, 3)))
    ax.set_xticks([x[k] for k in order])
    ax.set_xticklabels([LABELS[k] for k in order], fontsize=10, linespacing=1.15)
    ax.set_xlim(-0.6, x["alt"] + 0.75)
    ax.set_ylim(0, 50)
    ax.set_yticks(range(0, 51, 10))
    ax.set_yticklabels([f"{v}%" for v in range(0, 51, 10)])
    ax.grid(axis="x", visible=False)
    ax.set_ylabel("Divorced within 10 years", color=INK2)

    fig.text(0.055, 0.025, FOOTNOTE, fontsize=8.3, color=MUTED, ha="left", va="bottom", linespacing=1.45)

    orig = NOTES / "Unwatermarked graphs" / "Marriage" / f"{NAME}.png"
    wm = NOTES / "Marriage" / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    wm.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```
