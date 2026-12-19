# Kids and happiness: marital happiness by SES (GSS), before/after a first child (NSFH), later-life payoff, and what splits troubled marriages

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-19.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

![chart 4](chart4.png)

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

### `nsfh_panel_first_birth.py`

```text
Same couples, before and after a first child: NSFH wave 1 (1987-88) -> wave 2 (1992-94).

Data
----
National Survey of Families and Households, wave 1 (ICPSR 6041, main respondent file) linked to wave 2
(ICPSR 6906: DS0001 main interview, DS0004 self-enumerated questionnaire) on MCASEID.

Sample: wave-1 respondents married and living with their spouse (MARCOHAB = 1), with no children born,
fathered or adopted (M204 = 0, M202 = 0) and no biological, step or adopted child under 18 in the
household, aged 19-44, who were re-interviewed at wave 2 and say they are still married to the same
spouse (MI30 = 1).

Groups: had a child since wave 1 (MJ1 = 1 for men, MJ3 = 1 for women) vs did not.

Outcomes, asked identically at both waves of the married respondent:
  trouble   "During the past year, have you ever thought your marriage was in trouble?"
            (wave 1 E715, wave 2 MT624), yes = 1.
  happiness "Taking all things together, how would you describe your marriage?" 1 very unhappy ... 7 very happy
            (wave 1 E701, wave 2 MT601); also "very happy" = 7.

Estimate: change from wave 1 to wave 2 in each group, and the difference-in-differences (new parents'
change minus still-childless change). Because everyone ages about five years and moves further from the
wedding between waves, the still-childless couples are the control for that drift. A regression version
adds wave-1 age, years married, sex and BA+ as controls (weighted LPM on the change, HC1 SEs).
SES splits: education (BA+ vs less) and wave-1 couple income relative to the poverty line (above vs
below the sample median). Weights: wave-1 AWEIGHT. 90% bootstrap intervals (2,000 resamples).

Also reported: the share of wave-1 childless couples who split up by wave 2 (MI30 = 2), and how that
differs by wave-1 trouble, because couples who split leave the before/after comparison.

Writes nsfh_panel_results.csv and nsfh_panel_summary.txt next to this script.
```

### `gss_ses_moderation.py`

```text
Does the parenthood gap in marital happiness depend on SES? GSS 1973-2024, married, ages 25-49.

Same sample and model as marriage_kids_data.py (weighted LPM of "very happy" on parent + 5-yr age bands +
survey year + sex, HC1 SEs), here with: income quintiles within survey year; degree x sex cells; a pooled
interaction test (parent x BA+, parent x income-quintile slope); an outcome that is not ceiling-bound
("not too happy"); and parents with kids under 18 at home only (vs all parents).
Writes gss_ses_moderation.csv.
```

### `kids_marriage_panel_chart.py`

```text
Chart: the same couples before and after a first child, and who the parenthood gap falls on.

Method
------
A: NSFH panel (nsfh_panel_first_birth.py; see its docstring). Couples married, childless and aged 19-44 in
   1987-88 and still married to the same spouse in 1992-94. Share rating their marriage 7 of 7 ("very happy")
   at each wave, for those who had a child between the waves (n=240) and those who did not (n=194). The new
   parents had been married 2.9 years at wave 1 vs 6.6 for the still-childless, so part of their drop is the
   usual early-marriage decline; the note under the panel gives the difference-in-differences among couples
   married under 5 years at wave 1 (90% bootstrap interval).
B: GSS 1973-2024, married, ages 25-49 (gss_ses_moderation.py): parents minus non-parents in share "very happy",
   adjusted for 5-year age band, survey year and sex, by degree x sex. 95% intervals from HC1 SEs.

Run the data scripts first, then:
uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/kids_marriage_panel_chart.py
```

### `later_life_payoff.py`

```text
Do parents get the happiness back later? Parents vs childless people by age band, GSS 1972-2024.

Data: General Social Survey cumulative file 1972-2024, all adults 25-89 with valid CHILDS (children ever
had). Weighted by WTSSPS (WTSSALL where missing).

Outcomes:
  happy  HAPPY = 1 "very happy" ("Taking all things together, how would you say things are these days...").
  unhappy HAPPY = 3 "not too happy".
  exciting LIFE = 1 "In general, do you find life exciting, pretty routine, or dull?" (asked in fewer years).
Parent = CHILDS > 0.

For each age band (25-34, 35-44, 45-54, 55-64, 65-74, 75+) the parent-minus-childless gap is estimated with a
weighted linear probability model, HC1 robust SEs, under nested controls:
  M1 raw (survey-year dummies only),
  M2 + sex, single-year age within band,
  M3 + current marital status (married / widowed / divorced-separated / never married),
  M4 + degree and family-income quintile within survey year (REALINC).
Sensitivity: ever-married people only (the never-married are mostly childless and less happy, so marriage
is the main confounder of an older-age comparison); cohort split (born before vs from 1940); and the M4 gap by
sex. Marital status and income are partly consequences of having children, so M3/M4 are "same situation"
comparisons, not total effects.

Writes later_life_payoff.csv next to this script.
```

### `later_life_payoff_chart.py`

```text
Chart: do parents get the happiness back later in life? GSS 1972-2024.

Method
------
Numbers from later_life_payoff.py (see its docstring). All adults 25-89, parent = has ever had a child.
Outcome: general happiness "very happy" (HAPPY = 1). Weighted (WTSSPS, WTSSALL where missing).
A: parent-minus-childless gap by age band from weighted linear probability models: gray = survey year, sex and
   age only; navy = also current marital status, degree and family-income quintile within year ("same
   situation"). Whiskers are 95% intervals (HC1 robust SEs).
B: the same-situation gap pooled over ages 25-44, 45-54 and 55+, separately for men and women.
Marital status and income can themselves be shaped by having children, so the navy series compares parents and
childless people in the same circumstances rather than estimating the total effect of having children.

Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/later_life_payoff_chart.py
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

### `nsfh_panel_results.csv`

| group | outcome | did | lo90 | hi90 | n_birth | n_none | birth_w1 | birth_w2 | none_w1 | none_w2 |
|---|---|---|---|---|---|---|---|---|---|---|
| All | troubled | 0.051 | -0.033 | 0.138 | 240 | 194 | 0.174 | 0.283 | 0.194 | 0.251 |
| All | happiness_1to7 | -0.303 | -0.545 | -0.081 | 240 | 194 | 6.391 | 5.896 | 6.239 | 6.047 |
| All | very_happy | -0.130 | -0.223 | -0.038 | 240 | 194 | 0.529 | 0.299 | 0.552 | 0.451 |
| BA+ | troubled | 0.008 | -0.130 | 0.153 | 104 | 71 | 0.152 | 0.284 | 0.148 | 0.272 |
| BA+ | happiness_1to7 | -0.077 | -0.466 | 0.309 | 104 | 71 | 6.390 | 5.816 | 6.289 | 5.793 |
| BA+ | very_happy | -0.078 | -0.247 | 0.089 | 104 | 71 | 0.511 | 0.221 | 0.554 | 0.342 |
| No BA | troubled | 0.069 | -0.039 | 0.172 | 136 | 123 | 0.192 | 0.282 | 0.218 | 0.240 |
| No BA | happiness_1to7 | -0.406 | -0.695 | -0.146 | 136 | 123 | 6.392 | 5.961 | 6.212 | 6.187 |
| No BA | very_happy | -0.142 | -0.256 | -0.024 | 136 | 123 | 0.544 | 0.362 | 0.550 | 0.511 |
| Income above median | troubled | -0.001 | -0.119 | 0.126 | 103 | 91 | 0.145 | 0.216 | 0.140 | 0.211 |
| Income above median | happiness_1to7 | -0.421 | -0.779 | -0.121 | 103 | 91 | 6.395 | 5.942 | 6.151 | 6.119 |
| Income above median | very_happy | -0.255 | -0.413 | -0.111 | 103 | 91 | 0.518 | 0.255 | 0.532 | 0.524 |
| Income below median | troubled | 0.095 | -0.054 | 0.244 | 107 | 88 | 0.179 | 0.304 | 0.241 | 0.271 |
| Income below median | happiness_1to7 | -0.188 | -0.474 | 0.120 | 107 | 88 | 6.416 | 5.957 | 6.310 | 6.038 |
| Income below median | very_happy | -0.013 | -0.133 | 0.102 | 107 | 88 | 0.550 | 0.349 | 0.571 | 0.384 |
| Men | troubled | 0.174 | 0.059 | 0.300 | 116 | 91 | 0.166 | 0.289 | 0.255 | 0.204 |
| Men | happiness_1to7 | -0.274 | -0.570 | -0.005 | 116 | 91 | 6.383 | 5.912 | 6.205 | 6.007 |
| Men | very_happy | -0.112 | -0.256 | 0.035 | 116 | 91 | 0.506 | 0.317 | 0.460 | 0.384 |
| Women | troubled | -0.075 | -0.199 | 0.045 | 124 | 103 | 0.182 | 0.276 | 0.131 | 0.300 |
| Women | happiness_1to7 | -0.335 | -0.715 | -0.014 | 124 | 103 | 6.399 | 5.878 | 6.274 | 6.088 |
| Women | very_happy | -0.151 | -0.275 | -0.019 | 124 | 103 | 0.554 | 0.278 | 0.645 | 0.520 |

### `nsfh_panel_duration_matched.csv`

| married_under | outcome | did | lo90 | hi90 | n_birth | n_none |
|---|---|---|---|---|---|---|
| 3 | t | -0.070 | -0.200 | 0.064 | 165 | 68 |
| 3 | v | -0.036 | -0.199 | 0.121 | 165 | 68 |
| 3 | h | 0.003 | -0.302 | 0.355 | 165 | 68 |
| 5 | t | 0.013 | -0.095 | 0.121 | 212 | 115 |
| 5 | v | -0.091 | -0.208 | 0.024 | 212 | 115 |
| 5 | h | -0.281 | -0.576 | -0.015 | 212 | 115 |

### `gss_ses_moderation.csv`

| group | outcome | gap | se | n | n_np | base_np |
|---|---|---|---|---|---|---|
| Income quintile 1 | vh | -0.079 | 0.028 | 3498 | 502.000 | 0.637 |
| Income quintile 2 | vh | -0.087 | 0.027 | 3476 | 549.000 | 0.672 |
| Income quintile 3 | vh | -0.097 | 0.024 | 3475 | 593.000 | 0.723 |
| Income quintile 4 | vh | -0.070 | 0.025 | 3476 | 545.000 | 0.721 |
| Income quintile 5 | vh | -0.049 | 0.026 | 3488 | 540.000 | 0.726 |
| No BA men | vh | -0.043 | 0.021 | 5771 | 840.000 | 0.642 |
| No BA women | vh | -0.105 | 0.020 | 7308 | 783.000 | 0.680 |
| BA+ men | vh | -0.004 | 0.026 | 2622 | 588.000 | 0.723 |
| BA+ women | vh | -0.114 | 0.024 | 2887 | 694.000 | 0.770 |
| Income quintile 1 | ntoo | 0.016 | 0.011 | 3498 | 502.000 | 0.028 |
| Income quintile 2 | ntoo | 0.004 | 0.008 | 3476 | 549.000 | 0.021 |
| Income quintile 3 | ntoo | 0.015 | 0.006 | 3475 | 593.000 | 0.011 |
| Income quintile 4 | ntoo | 0.005 | 0.008 | 3476 | 545.000 | 0.017 |
| Income quintile 5 | ntoo | 0.001 | 0.008 | 3488 | 540.000 | 0.019 |
| No BA | ntoo | 0.011 | 0.005 | 13083 | 1624.000 | 0.021 |
| BA+ | ntoo | 0.001 | 0.005 | 5511 | 1282.000 | 0.017 |
| Kids-at-home parents only: No BA | vh | -0.083 | 0.015 | 10682 | 1624.000 | 0.660 |
| Kids-at-home parents only: BA+ | vh | -0.066 | 0.019 | 4559 | 1282.000 | 0.747 |
| Kids-at-home parents only: income Q1 | vh | -0.090 | 0.028 | 2852 | 502.000 | 0.637 |
| Kids-at-home parents only: income Q5 | vh | -0.057 | 0.026 | 2782 | 540.000 | 0.726 |
| interaction parent x BA+ | vh | -0.042 | 0.023 | 17413 |  |  |
| interaction parent x income quintile | vh | 0.010 | 0.008 | 17413 |  |  |

### `later_life_payoff.csv`

| sample | outcome | model | band | gap | se | n | n_childless | childless_share | parent_rate | childless_rate |
|---|---|---|---|---|---|---|---|---|---|---|
| all | vh | M1 | 25-34 | 0.043 | 0.009 | 14579 | 5889 | 0.423 | 0.325 | 0.276 |
| all | vh | M1 | 35-44 | 0.043 | 0.012 | 13621 | 2758 | 0.183 | 0.320 | 0.271 |
| all | vh | M1 | 45-54 | 0.057 | 0.014 | 11269 | 1858 | 0.134 | 0.326 | 0.258 |
| all | vh | M1 | 55-64 | 0.077 | 0.014 | 10068 | 1672 | 0.139 | 0.335 | 0.247 |
| all | vh | M1 | 65-74 | 0.044 | 0.017 | 8172 | 1355 | 0.140 | 0.367 | 0.322 |
| all | vh | M1 | 75+ | 0.024 | 0.021 | 5342 | 811 | 0.132 | 0.348 | 0.331 |
| all | vh | M2 | 25-34 | 0.030 | 0.010 | 14579 | 5889 | 0.423 | 0.325 | 0.276 |
| all | vh | M2 | 35-44 | 0.042 | 0.012 | 13621 | 2758 | 0.183 | 0.320 | 0.271 |
| all | vh | M2 | 45-54 | 0.057 | 0.014 | 11269 | 1858 | 0.134 | 0.326 | 0.258 |
| all | vh | M2 | 55-64 | 0.078 | 0.014 | 10068 | 1672 | 0.139 | 0.335 | 0.247 |
| all | vh | M2 | 65-74 | 0.045 | 0.017 | 8172 | 1355 | 0.140 | 0.367 | 0.322 |
| all | vh | M2 | 75+ | 0.019 | 0.021 | 5342 | 811 | 0.132 | 0.348 | 0.331 |
| all | vh | M3 | 25-34 | -0.040 | 0.010 | 14579 | 5889 | 0.423 | 0.325 | 0.276 |
| all | vh | M3 | 35-44 | -0.029 | 0.013 | 13621 | 2758 | 0.183 | 0.320 | 0.271 |
| all | vh | M3 | 45-54 | -0.015 | 0.015 | 11269 | 1858 | 0.134 | 0.326 | 0.258 |
| all | vh | M3 | 55-64 | 0.025 | 0.016 | 10068 | 1672 | 0.139 | 0.335 | 0.247 |
| all | vh | M3 | 65-74 | 0.007 | 0.019 | 8172 | 1355 | 0.140 | 0.367 | 0.322 |
| all | vh | M3 | 75+ | 0.011 | 0.024 | 5342 | 811 | 0.132 | 0.348 | 0.331 |
| all | vh | M4 | 25-34 | -0.016 | 0.011 | 13641 | 5481 | 0.418 | 0.322 | 0.275 |
| all | vh | M4 | 35-44 | -0.013 | 0.013 | 12674 | 2538 | 0.180 | 0.319 | 0.267 |
| all | vh | M4 | 45-54 | -0.014 | 0.016 | 10298 | 1709 | 0.136 | 0.323 | 0.259 |
| all | vh | M4 | 55-64 | 0.021 | 0.017 | 9030 | 1499 | 0.137 | 0.332 | 0.251 |
| all | vh | M4 | 65-74 | 0.022 | 0.020 | 7148 | 1202 | 0.143 | 0.366 | 0.308 |
| all | vh | M4 | 75+ | 0.005 | 0.026 | 4301 | 672 | 0.137 | 0.344 | 0.336 |
| all | nth | M4 | 25-34 | 0.008 | 0.008 | 13641 | 5481 | 0.418 | 0.113 | 0.126 |
| all | nth | M4 | 35-44 | 0.008 | 0.010 | 12674 | 2538 | 0.180 | 0.116 | 0.143 |
| all | nth | M4 | 45-54 | 0.035 | 0.012 | 10298 | 1709 | 0.136 | 0.128 | 0.149 |
| all | nth | M4 | 55-64 | -0.005 | 0.017 | 9030 | 1499 | 0.137 | 0.134 | 0.188 |
| all | nth | M4 | 65-74 | 0.010 | 0.014 | 7148 | 1202 | 0.143 | 0.123 | 0.141 |
| all | nth | M4 | 75+ | -0.025 | 0.019 | 4301 | 672 | 0.137 | 0.130 | 0.151 |
| all | exc | M4 | 25-34 | -0.047 | 0.015 | 8860 | 3638 | 0.424 | 0.453 | 0.528 |
| all | exc | M4 | 35-44 | -0.017 | 0.018 | 8360 | 1683 | 0.179 | 0.470 | 0.506 |
| all | exc | M4 | 45-54 | 0.009 | 0.023 | 6707 | 1101 | 0.135 | 0.468 | 0.466 |
| all | exc | M4 | 55-64 | -0.006 | 0.023 | 5957 | 977 | 0.135 | 0.444 | 0.432 |
| all | exc | M4 | 65-74 | 0.009 | 0.025 | 4757 | 789 | 0.138 | 0.441 | 0.411 |
| all | exc | M4 | 75+ | 0.044 | 0.034 | 2820 | 443 | 0.139 | 0.408 | 0.358 |
| ever married | vh | M1 | 25-34 | -0.034 | 0.014 | 9329 | 2192 | 0.248 | 0.352 | 0.384 |
| ever married | vh | M1 | 35-44 | -0.007 | 0.016 | 11274 | 1332 | 0.114 | 0.332 | 0.334 |
| ever married | vh | M1 | 45-54 | 0.012 | 0.018 | 9993 | 1022 | 0.089 | 0.333 | 0.313 |
| ever married | vh | M1 | 55-64 | 0.039 | 0.018 | 9171 | 1015 | 0.098 | 0.338 | 0.294 |
| ever married | vh | M1 | 65-74 | 0.027 | 0.020 | 7619 | 888 | 0.103 | 0.369 | 0.343 |
| ever married | vh | M1 | 75+ | 0.017 | 0.024 | 5104 | 607 | 0.106 | 0.347 | 0.337 |
| ever married | vh | M4 | 25-34 | -0.020 | 0.015 | 8807 | 2070 | 0.248 | 0.347 | 0.377 |
| ever married | vh | M4 | 35-44 | -0.007 | 0.016 | 10542 | 1243 | 0.113 | 0.332 | 0.326 |
| ever married | vh | M4 | 45-54 | -0.008 | 0.019 | 9126 | 937 | 0.090 | 0.330 | 0.312 |
| ever married | vh | M4 | 55-64 | 0.013 | 0.019 | 8232 | 904 | 0.097 | 0.335 | 0.298 |
| ever married | vh | M4 | 65-74 | 0.027 | 0.021 | 6649 | 781 | 0.104 | 0.368 | 0.326 |
| ever married | vh | M4 | 75+ | -0.008 | 0.025 | 4102 | 499 | 0.108 | 0.344 | 0.339 |
| men | vh | M4 | 25-34 | -0.022 | 0.016 | 6048 | 3042 | 0.504 | 0.300 | 0.248 |
| men | vh | M4 | 35-44 | 0.012 | 0.019 | 5735 | 1456 | 0.230 | 0.322 | 0.237 |
| men | vh | M4 | 45-54 | 0.008 | 0.023 | 4777 | 937 | 0.161 | 0.328 | 0.225 |
| men | vh | M4 | 55-64 | 0.040 | 0.026 | 4142 | 750 | 0.147 | 0.348 | 0.211 |
| men | vh | M4 | 65-74 | 0.045 | 0.029 | 3220 | 564 | 0.146 | 0.391 | 0.284 |
| men | vh | M4 | 75+ | -0.004 | 0.039 | 1760 | 261 | 0.124 | 0.384 | 0.362 |
| women | vh | M4 | 25-34 | -0.004 | 0.016 | 7588 | 2436 | 0.336 | 0.338 | 0.314 |
| women | vh | M4 | 35-44 | -0.038 | 0.019 | 6938 | 1082 | 0.136 | 0.317 | 0.312 |
| women | vh | M4 | 45-54 | -0.036 | 0.023 | 5521 | 772 | 0.111 | 0.318 | 0.305 |
| women | vh | M4 | 55-64 | 0.000 | 0.022 | 4886 | 748 | 0.127 | 0.316 | 0.297 |
| women | vh | M4 | 65-74 | 0.002 | 0.026 | 3927 | 638 | 0.141 | 0.341 | 0.333 |
| women | vh | M4 | 75+ | 0.017 | 0.033 | 2541 | 411 | 0.149 | 0.309 | 0.317 |
| born before 1940 | vh | M4 | 35-44 | -0.021 | 0.057 | 1579 | 131 | 0.076 | 0.349 | 0.245 |
| born before 1940 | vh | M4 | 45-54 | -0.008 | 0.037 | 3078 | 335 | 0.093 | 0.368 | 0.322 |
| born before 1940 | vh | M4 | 55-64 | -0.011 | 0.028 | 4231 | 588 | 0.116 | 0.372 | 0.317 |
| born before 1940 | vh | M4 | 65-74 | 0.012 | 0.026 | 4271 | 711 | 0.143 | 0.404 | 0.351 |
| born before 1940 | vh | M4 | 75+ | -0.022 | 0.027 | 3590 | 578 | 0.146 | 0.349 | 0.351 |
| born 1940+ | vh | M4 | 25-34 | -0.016 | 0.011 | 13550 | 5470 | 0.420 | 0.321 | 0.276 |
| born 1940+ | vh | M4 | 35-44 | -0.014 | 0.014 | 11090 | 2406 | 0.195 | 0.314 | 0.268 |
| born 1940+ | vh | M4 | 45-54 | -0.013 | 0.018 | 7218 | 1374 | 0.155 | 0.301 | 0.241 |
| born 1940+ | vh | M4 | 55-64 | 0.042 | 0.022 | 4796 | 910 | 0.157 | 0.293 | 0.206 |
| born 1940+ | vh | M4 | 65-74 | 0.032 | 0.030 | 2875 | 490 | 0.143 | 0.306 | 0.240 |
| born 1940+ | vh | M4 | 75+ | 0.109 | 0.059 | 709 | 94 | 0.094 | 0.324 | 0.211 |

_Every 1th row of 71 shown; full file: [later_life_payoff.csv](later_life_payoff.csv)._

### `later_life_payoff_pooled.csv`

| sample | ages | model | gap | se | n |
|---|---|---|---|---|---|
| all | 25-44 | M1 | 0.042 | 0.007 | 26315 |
| all | 25-44 | M4 | -0.014 | 0.008 | 26315 |
| ever married | 25-44 | M1 | -0.025 | 0.010 | 19349 |
| ever married | 25-44 | M4 | -0.013 | 0.011 | 19349 |
| men | 25-44 | M1 | 0.064 | 0.010 | 11783 |
| men | 25-44 | M4 | -0.008 | 0.012 | 11783 |
| women | 25-44 | M1 | 0.007 | 0.011 | 14526 |
| women | 25-44 | M4 | -0.017 | 0.012 | 14526 |
| all | 45-54 | M1 | 0.054 | 0.014 | 10298 |
| all | 45-54 | M4 | -0.014 | 0.016 | 10298 |
| ever married | 45-54 | M1 | 0.010 | 0.019 | 9126 |
| ever married | 45-54 | M4 | -0.008 | 0.019 | 9126 |
| men | 45-54 | M1 | 0.098 | 0.019 | 4777 |
| men | 45-54 | M4 | 0.008 | 0.023 | 4777 |
| women | 45-54 | M1 | -0.000 | 0.022 | 5521 |
| women | 45-54 | M4 | -0.036 | 0.023 | 5521 |
| all | 55+ | M1 | 0.057 | 0.010 | 20479 |
| all | 55+ | M4 | 0.017 | 0.012 | 20479 |
| ever married | 55+ | M1 | 0.033 | 0.012 | 18983 |
| ever married | 55+ | M4 | 0.014 | 0.012 | 18983 |
| men | 55+ | M1 | 0.103 | 0.015 | 9122 |
| men | 55+ | M4 | 0.032 | 0.017 | 9122 |
| women | 55+ | M1 | 0.013 | 0.014 | 11354 |
| women | 55+ | M4 | 0.004 | 0.015 | 11354 |
| all | 65+ | M1 | 0.047 | 0.014 | 11449 |
| all | 65+ | M4 | 0.018 | 0.016 | 11449 |
| ever married | 65+ | M1 | 0.035 | 0.016 | 10751 |
| ever married | 65+ | M4 | 0.016 | 0.016 | 10751 |
| men | 65+ | M1 | 0.087 | 0.022 | 4980 |
| men | 65+ | M4 | 0.029 | 0.023 | 4980 |
| women | 65+ | M1 | 0.008 | 0.019 | 6468 |
| women | 65+ | M4 | 0.010 | 0.021 | 6468 |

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

## Same couples before and after a first child (NSFH waves 1-2)

- 769 couples were married, childless and 19-44 in 1987-88; 72% were re-interviewed in 1992-94. Of those, 6% had
  split up (9% of those who said their marriage was in trouble at wave 1, 5% of the rest) and drop out of the
  before/after comparison, so the panel slightly favours surviving marriages in both groups.
- New parents' "very happy" share fell 53% -> 30%; still-childless couples' fell 55% -> 45%: 13 points extra
  (90% interval -22 to -4). But the new parents had been married 2.9 years vs 6.6, and early-marriage decline is
  steepest. Among couples married under 5 years at wave 1 the extra drop is -9 points (90% interval -21 to +2);
  under 3 years it is about -4 (wide interval); with age, duration, sex and degree controls, -5 (SE 6.5).
  "Marriage in trouble" shows no reliable extra rise. Read it as a real but modest effect, about the size the
  cross-section suggests, with part of the raw panel drop being the honeymoon ending anyway.
- Women and men in the panel are different respondents (one per couple), not husband and wife of the same couple.

## SES moderation, checked harder (GSS, gss_ses_moderation.py)

- By income quintile within year: -8, -9, -10, -7, -5 points (SE about 2.5 each); only the top fifth looks softer.
  Pooled parent x income-quintile interaction: +1.0 per step (SE 0.8), not significant.
- The split that matters is sex: men without a degree -4, men with a BA 0 (interval about -5 to +5), women -10.5
  without a degree and -11.4 with one. The parenthood gap in marital happiness is mostly a wives' gap at every
  education level.
- "Not too happy" (the rare bad-marriage tail, 2-4%) rises with parenthood only about 1 point and only below BA.
- In the panel the SES splits are too small to read (n about 100 per cell) and point in opposite directions for
  education and income.

## Later-life payoff (GSS general happiness by age band, later_life_payoff.py)

- Raw (same age, sex, year), parents are 2-8 points more likely to be "very happy" at every age, most at 55-64.
  That is mostly marriage: the childless are far more often never married, and the never-married are less happy.
- With marital status, degree and income quintile held equal, the gap is about -1.4 at 25-54 and +1.7 at 55+
  (SE 1.2); 65+ is +1.8 (SE 1.6). Ever-married only: +1.4 at 55+. Men 55+: +3.2 (SE 1.7); women 55+: +0.4.
- So the commenters' "hit now, payoff later" shape shows up in point estimates, but both the hit and the payoff are
  about 1-3 points and mostly inside the noise. The bigger raw payoff runs through being married and better off.
- Controlling for marital status and income removes channels that kids might cause (kids may keep marriages
  together, or keep widows connected), so the same-situation gap understates any total effect, and the raw gap
  overstates it because healthier, better-matched people are more likely both to marry and to have children.
- Cross-sectional: different cohorts at each age; older childless people grew up when childlessness was rarer and
  more often involuntary. Cohort split: born 1940+ shows a somewhat larger later gap (+4 at 55-64, SE 2.2).
- General happiness is not life satisfaction; the GSS has no life-satisfaction item. "Life exciting" shows no
  later-life parent advantage beyond noise (+4.4 at 75+, SE 3.4).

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

### `nsfh_panel_first_birth.py`

```python
"""Same couples, before and after a first child: NSFH wave 1 (1987-88) -> wave 2 (1992-94).

Data
----
National Survey of Families and Households, wave 1 (ICPSR 6041, main respondent file) linked to wave 2
(ICPSR 6906: DS0001 main interview, DS0004 self-enumerated questionnaire) on MCASEID.

Sample: wave-1 respondents married and living with their spouse (MARCOHAB = 1), with no children born,
fathered or adopted (M204 = 0, M202 = 0) and no biological, step or adopted child under 18 in the
household, aged 19-44, who were re-interviewed at wave 2 and say they are still married to the same
spouse (MI30 = 1).

Groups: had a child since wave 1 (MJ1 = 1 for men, MJ3 = 1 for women) vs did not.

Outcomes, asked identically at both waves of the married respondent:
  trouble   "During the past year, have you ever thought your marriage was in trouble?"
            (wave 1 E715, wave 2 MT624), yes = 1.
  happiness "Taking all things together, how would you describe your marriage?" 1 very unhappy ... 7 very happy
            (wave 1 E701, wave 2 MT601); also "very happy" = 7.

Estimate: change from wave 1 to wave 2 in each group, and the difference-in-differences (new parents'
change minus still-childless change). Because everyone ages about five years and moves further from the
wedding between waves, the still-childless couples are the control for that drift. A regression version
adds wave-1 age, years married, sex and BA+ as controls (weighted LPM on the change, HC1 SEs).
SES splits: education (BA+ vs less) and wave-1 couple income relative to the poverty line (above vs
below the sample median). Weights: wave-1 AWEIGHT. 90% bootstrap intervals (2,000 resamples).

Also reported: the share of wave-1 childless couples who split up by wave 2 (MI30 = 2), and how that
differs by wave-1 trouble, because couples who split leave the before/after comparison.

Writes nsfh_panel_results.csv and nsfh_panel_summary.txt next to this script.
"""
import numpy as np
import pandas as pd
from pathlib import Path

HERE = Path(__file__).resolve().parent
D = Path.home() / "src/revimg/notebooks/us_public_data/nsfh"
W1 = D / "wave1/ICPSR_06041/DS0001/06041-0001-Data.dta"
W2M = D / "wave2/ICPSR_06906/DS0001/06906-0001-Data.dta"
W2S = D / "wave2/ICPSR_06906/DS0004/06906-0004-Data.dta"
rng = np.random.default_rng(20261214)
log = []


def say(*a):
    s = " ".join(str(x) for x in a)
    print(s)
    log.append(s)


w1 = pd.read_stata(W1, convert_categoricals=False, columns=[
    "MCASEID", "MARCOHAB", "M204", "M202", "K1", "K3", "K4", "M2BP01", "M2DP01", "E715", "E701", "AWEIGHT",
    "EDUCAT", "ICTOT2", "IPOVLINE", "CURMARCO", "CMINT"])
w2m = pd.read_stata(W2M, convert_categoricals=False, columns=["MCASEID", "MI30", "MJ1", "MJ3", "MJ4"])
w2s = pd.read_stata(W2S, convert_categoricals=False, columns=["MCASEID", "MT624", "MT601"])

b = w1[(w1.MARCOHAB == 1) & (w1.M204 == 0) & (w1.M202.isin([0, 96])) & (w1.K1 == 0) & (w1.K3 == 0)
       & (w1.K4 == 0) & w1.M2BP01.between(19, 44)].copy()
say(f"Wave 1 married, childless, 19-44: n={len(b)}")
b = b.merge(w2m, on="MCASEID", how="left").merge(w2s, on="MCASEID", how="left")
b["reint"] = b.MI30.notna() & b.MI30.isin([1, 2])
say(f"  re-interviewed with MI30 answered: {b.reint.sum()} ({b.reint.mean():.0%})")
b["split"] = b.MI30 == 2
b["birth"] = np.where(b.M2DP01 == 1, b.MJ1 == 1, b.MJ3 == 1)
r = b[b.reint]
for lab, m in [("all", r.E715.isin([1, 2])), ("troubled at W1", r.E715 == 1), ("not troubled", r.E715 == 2)]:
    say(f"  split by wave 2 [{lab}]: {np.average(r.split[m], weights=r.AWEIGHT[m]):.1%} (n={m.sum()})")

s = b[(b.MI30 == 1) & b.E715.isin([1, 2]) & b.MT624.isin([1, 2]) & b.E701.between(1, 7)
      & b.MT601.between(1, 7)].copy()
s["t1"], s["t2"] = (s.E715 == 1).astype(float), (s.MT624 == 1).astype(float)
s["h1"], s["h2"] = s.E701.astype(float), s.MT601.astype(float)
s["v1"], s["v2"] = (s.E701 == 7).astype(float), (s.MT601 == 7).astype(float)
s["w"] = s.AWEIGHT
s["ba"] = s.EDUCAT.between(16, 20)
s["dur"] = np.where(s.CURMARCO < 9000, (s.CMINT - s.CURMARCO) / 12, np.nan)
pov = np.where((s.ICTOT2 < 9e7) & (s.IPOVLINE > 0), s.ICTOT2 / s.IPOVLINE, np.nan)
s["pov"] = pov
s["hiinc"] = s.pov > np.nanmedian(s.pov)
say(f"Panel: still married to same spouse, outcomes at both waves: n={len(s)}; "
    f"had a child: {int(s.birth.sum())}, still childless: {int((~s.birth).sum())}")


def boot(d, f, reps=2000):
    w = d.w.to_numpy()
    idx = rng.integers(0, len(d), (reps, len(d)))
    vals = np.array([f(d.iloc[i]) for i in idx[:reps]])
    return np.percentile(vals, [5, 95])


def summarize(d, label):
    out = []
    for y in ["t", "h", "v"]:
        def did(x):
            g1, g0 = x[x.birth], x[~x.birth]
            c1 = np.average(g1[y + "2"] - g1[y + "1"], weights=g1.w)
            c0 = np.average(g0[y + "2"] - g0[y + "1"], weights=g0.w)
            return c1 - c0
        est = did(d)
        lo, hi = boot(d, did, 1000)
        row = dict(group=label, outcome={"t": "troubled", "h": "happiness_1to7", "v": "very_happy"}[y],
                   did=est, lo90=lo, hi90=hi, n_birth=int(d.birth.sum()), n_none=int((~d.birth).sum()))
        for nm, g in [("birth", d[d.birth]), ("none", d[~d.birth])]:
            row[f"{nm}_w1"] = np.average(g[y + "1"], weights=g.w)
            row[f"{nm}_w2"] = np.average(g[y + "2"], weights=g.w)
        out.append(row)
    return out


rows = summarize(s, "All")
for lab, m in [("BA+", s.ba), ("No BA", ~s.ba), ("Income above median", s.hiinc),
               ("Income below median", ~s.hiinc & s.pov.notna()), ("Men", s.M2DP01 == 1),
               ("Women", s.M2DP01 == 2)]:
    rows += summarize(s[m], lab)
res = pd.DataFrame(rows)
res.to_csv(HERE / "nsfh_panel_results.csv", index=False)
pd.set_option("display.width", 200)
say(res.round(3).to_string())

# regression-adjusted DiD (change score on birth + controls)
def wls(y, X, w):
    Xv, yv, wv = X.to_numpy(float), np.asarray(y, float), np.asarray(w, float) / np.mean(w)
    sw = np.sqrt(wv); Xw, yw = Xv * sw[:, None], yv * sw
    beta, *_ = np.linalg.lstsq(Xw, yw, rcond=None)
    e = yw - Xw @ beta; XtXi = np.linalg.pinv(Xw.T @ Xw); n, k = Xw.shape
    V = XtXi @ (Xw.T * e ** 2) @ Xw @ XtXi * n / (n - k)
    return pd.Series(beta, X.columns), pd.Series(np.sqrt(np.diag(V)), X.columns)


a = s.dropna(subset=["dur"])
X = pd.DataFrame({"const": 1.0, "birth": a.birth.astype(float), "age": a.M2BP01, "dur": a.dur,
                  "wife": (a.M2DP01 == 2).astype(float), "ba": a.ba.astype(float)}, index=a.index)
for y in ["t", "h", "v"]:
    bb, se = wls(a[y + "2"] - a[y + "1"], X, a.w)
    say(f"Adjusted DiD [{y}]: birth effect on change = {bb.birth:+.3f} (SE {se.birth:.3f}), n={len(a)}")
    Xi = X.assign(birth_x_ba=X.birth * X.ba)
    bi, sei = wls(a[y + "2"] - a[y + "1"], Xi, a.w)
    say(f"   interaction birth x BA+ = {bi.birth_x_ba:+.3f} (SE {sei.birth_x_ba:.3f})")

# honeymoon check: who had kids, and the DiD within recently-married couples only
hm = []
for nm, g in [("had child", a[a.birth]), ("still childless", a[~a.birth])]:
    say(f"{nm}: wave-1 age {np.average(g.M2BP01, weights=g.w):.1f}, years married {np.average(g.dur, weights=g.w):.1f}")
for cut in (3, 5):
    r_ = a[a.dur < cut]
    for y in ["t", "v", "h"]:
        g1, g0 = r_[r_.birth], r_[~r_.birth]
        d_ = np.average(g1[y + "2"] - g1[y + "1"], weights=g1.w) - np.average(g0[y + "2"] - g0[y + "1"], weights=g0.w)
        lo, hi = boot(r_, lambda x: np.average(x[x.birth][y + "2"] - x[x.birth][y + "1"], weights=x[x.birth].w)
                      - np.average(x[~x.birth][y + "2"] - x[~x.birth][y + "1"], weights=x[~x.birth].w), 1000)
        hm.append(dict(married_under=cut, outcome=y, did=d_, lo90=lo, hi90=hi, n_birth=len(g1), n_none=len(g0)))
        say(f"married <{cut} yrs at W1 [{y}]: DiD {d_:+.3f} (90% {lo:+.3f} to {hi:+.3f}); n={len(g1)} vs {len(g0)}")
pd.DataFrame(hm).to_csv(HERE / "nsfh_panel_duration_matched.csv", index=False)
(HERE / "nsfh_panel_summary.txt").write_text("\n".join(log))
```

### `gss_ses_moderation.py`

```python
"""Does the parenthood gap in marital happiness depend on SES? GSS 1973-2024, married, ages 25-49.

Same sample and model as marriage_kids_data.py (weighted LPM of "very happy" on parent + 5-yr age bands +
survey year + sex, HC1 SEs), here with: income quintiles within survey year; degree x sex cells; a pooled
interaction test (parent x BA+, parent x income-quintile slope); an outcome that is not ceiling-bound
("not too happy"); and parents with kids under 18 at home only (vs all parents).
Writes gss_ses_moderation.csv.
"""
import numpy as np, pandas as pd
from pathlib import Path
import importlib.util
HERE = Path(__file__).resolve().parent
g = pd.read_stata(Path.home() / "src/revimg/notebooks/us_public_data/gss7224_r2.dta", convert_categoricals=False,
                  columns=["year", "marital", "hapmar", "childs", "babies", "preteen", "teens", "age", "sex",
                           "degree", "realinc", "wtssall", "wtssps"])
g = g[(g.marital == 1) & g.hapmar.between(1, 3) & g.age.between(25, 49) & g.childs.between(0, 8)].copy()
g["w"] = g.wtssps.fillna(g.wtssall); g = g[g.w > 0]
g["vh"] = (g.hapmar == 1).astype(float); g["ntoo"] = (g.hapmar == 3).astype(float)
g["parent"] = g.childs > 0
g["kh"] = g[["babies", "preteen", "teens"]].fillna(0).sum(1) > 0
g["ba"] = g.degree >= 3
g["q"] = g.groupby("year").realinc.transform(lambda s: pd.qcut(s.rank(method="first"), 5, labels=False))


def wls(y, X, w):
    Xv, yv, wv = X.to_numpy(float), np.asarray(y, float), np.asarray(w, float) / np.mean(w)
    sw = np.sqrt(wv); Xw, yw = Xv * sw[:, None], yv * sw
    beta, *_ = np.linalg.lstsq(Xw, yw, rcond=None)
    e = yw - Xw @ beta; XtXi = np.linalg.pinv(Xw.T @ Xw); n, k = Xw.shape
    V = XtXi @ (Xw.T * e ** 2) @ Xw @ XtXi * n / (n - k)
    return pd.Series(beta, X.columns), pd.Series(np.sqrt(np.diag(V)), X.columns)


def design(d, extra=None):
    X = pd.get_dummies(pd.DataFrame({"ageb": (d.age // 5).astype(int).astype(str), "yr": d.year.astype(str)},
                                    index=d.index), drop_first=True).astype(float)
    X.insert(0, "female", (d.sex == 2).astype(float)); X.insert(0, "parent", d.parent.astype(float))
    X.insert(0, "const", 1.0)
    if extra is not None:
        for k, v in extra.items(): X[k] = v
    return X


rows = []
def gap(d, label, y="vh"):
    b, se = wls(d[y], design(d), d.w)
    rows.append(dict(group=label, outcome=y, gap=b.parent, se=se.parent, n=len(d), n_np=int((~d.parent).sum()),
                     base_np=np.average(d[y][~d.parent], weights=d.w[~d.parent])))
    print(f"{label:38s} {y}: {100*b.parent:+5.1f} pts (SE {100*se.parent:.1f}) n={len(d)} childless={int((~d.parent).sum())}")

for q in range(5): gap(g[g.q == q], f"Income quintile {q+1}")
for ba in (False, True):
    for s, sl in ((1, "men"), (2, "women")):
        gap(g[(g.ba == ba) & (g.sex == s)], f"{'BA+' if ba else 'No BA'} {sl}")
for q in range(5): gap(g[g.q == q], f"Income quintile {q+1}", "ntoo")
for lv, m in (("No BA", ~g.ba), ("BA+", g.ba)): gap(g[m], f"{lv}", "ntoo")
kh = g[g.kh | ~g.parent]
for lv, m in (("No BA", ~kh.ba), ("BA+", kh.ba)): gap(kh[m], f"Kids-at-home parents only: {lv}")
for q in (0, 4): gap(kh[kh.q == q], f"Kids-at-home parents only: income Q{q+1}")
d = g.dropna(subset=["q"])
X = design(d, {"ba": d.ba.astype(float), "p_ba": (d.parent & d.ba).astype(float), "q": d.q,
               "p_q": d.parent * d.q})
b, se = wls(d.vh, X, d.w)
print(f"Pooled interactions: parent x BA+ {100*b.p_ba:+.1f} (SE {100*se.p_ba:.1f}); "
      f"parent x income quintile (per step) {100*b.p_q:+.1f} (SE {100*se.p_q:.1f})")
rows.append(dict(group="interaction parent x BA+", outcome="vh", gap=b.p_ba, se=se.p_ba, n=len(d)))
rows.append(dict(group="interaction parent x income quintile", outcome="vh", gap=b.p_q, se=se.p_q, n=len(d)))
pd.DataFrame(rows).to_csv(HERE / "gss_ses_moderation.csv", index=False)
```

### `kids_marriage_panel_chart.py`

```python
"""Chart: the same couples before and after a first child, and who the parenthood gap falls on.

Method
------
A: NSFH panel (nsfh_panel_first_birth.py; see its docstring). Couples married, childless and aged 19-44 in
   1987-88 and still married to the same spouse in 1992-94. Share rating their marriage 7 of 7 ("very happy")
   at each wave, for those who had a child between the waves (n=240) and those who did not (n=194). The new
   parents had been married 2.9 years at wave 1 vs 6.6 for the still-childless, so part of their drop is the
   usual early-marriage decline; the note under the panel gives the difference-in-differences among couples
   married under 5 years at wave 1 (90% bootstrap interval).
B: GSS 1973-2024, married, ages 25-49 (gss_ses_moderation.py): parents minus non-parents in share "very happy",
   adjusted for 5-year age band, survey year and sex, by degree x sex. 95% intervals from HC1 SEs.

Run the data scripts first, then:
uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/kids_marriage_panel_chart.py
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

res = pd.read_csv(HERE / "nsfh_panel_results.csv")
hm = pd.read_csv(HERE / "nsfh_panel_duration_matched.csv")
mod = pd.read_csv(HERE / "gss_ses_moderation.csv")
v = res[(res.group == "All") & (res.outcome == "very_happy")].iloc[0]
m5 = hm[(hm.married_under == 5) & (hm.outcome == "v")].iloc[0]

fig, axs = plt.subplots(1, 2, figsize=(14, 6.6), gridspec_kw=dict(width_ratios=[4, 5], wspace=0.45))
fig.subplots_adjust(left=0.06, right=0.97, top=0.75, bottom=0.3)
fig.text(0.04, 0.95, "A first child dents the marriage a little, and mostly the wife’s view of it",
         fontsize=17, fontweight=700, color=pb.INK)
fig.text(0.04, 0.905, "A follows the same couples from 1987–88 to 1992–94 (NSFH). B: parents vs childless "
         "married people of the same age, survey year\nand sex, General Social Survey 1973–2024.",
         fontsize=11, color=pb.INK2, va="top", linespacing=1.4)

ax = axs[0]
for key, c, lab in (("none", pb.NAVY, f"Stayed childless (n={int(v.n_none)})"),
                    ("birth", pb.RED, f"Had a first child (n={int(v.n_birth)})")):
    y = [v[f"{key}_w1"] * 100, v[f"{key}_w2"] * 100]
    ax.plot([0, 1], y, color=c, lw=3, marker="o", ms=9)
    ax.text(-0.06, y[0], f"{y[0]:.0f}%", ha="right", va="center", fontsize=11.5, fontweight=700, color=pb.INK)
    ax.text(1.06, y[1], f"{y[1]:.0f}%", ha="left", va="center", fontsize=11.5, fontweight=700, color=pb.INK)
    ax.text(1.3, y[1], lab, ha="left", va="center", fontsize=10, color=pb.INK2)
ax.set_xlim(-0.3, 2.3)
ax.set_ylim(20, 62)
ax.set_xticks([0, 1], ["1987–88\n(both childless)", "1992–94"], fontsize=10.5)
ax.tick_params(axis="x", pad=8)
ax.yaxis.set_major_formatter(lambda t, _: f"{t:.0f}%")
ax.grid(axis="y")
ax.set_title("A  “Very happy” marriage (7 of 7), same couples", loc="left", fontsize=12.5, fontweight=700, pad=12)
did = (v.birth_w2 - v.birth_w1 - (v.none_w2 - v.none_w1)) * 100
ax.text(0, -0.2, f"Extra drop for new parents: {did:.0f} pts, but they were newer\nmarriages (2.9 vs 6.6 years). Among couples married under 5 years:\n"
        f"{m5.did*100:.0f} pts (90% interval {m5.lo90*100:.0f} to "
        f"+{m5.hi90*100:.0f}).".replace("-", "−"),
        transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="top", linespacing=1.45)

ax = axs[1]
cells = [("Men, no degree", "No BA men"), ("Men, BA+", "BA+ men"),
         ("Women, no degree", "No BA women"), ("Women, BA+", "BA+ women")]
yp = [0, 1, 2.4, 3.4]
for yy, (lab, key) in zip(yp, cells):
    r = mod[(mod.group == key) & (mod.outcome == "vh")].iloc[0]
    m, lo, hi = r.gap * 100, (r.gap - 1.96 * r.se) * 100, (r.gap + 1.96 * r.se) * 100
    c = pb.RED if "Women" in lab else pb.NAVY
    ax.plot([lo, hi], [yy, yy], color=c, lw=2.2, alpha=0.45, solid_capstyle="round")
    ax.plot(m, yy, "o", color=c, ms=10)
    ax.text(6.0, yy, ("0 pts" if abs(m) < 0.5 else f"{m:+.0f} pts".replace("-", "−")), va="center", fontsize=11, fontweight=700, color=pb.INK)
ax.axvline(0, color=pb.INK2, lw=1)
ax.set_yticks(yp, [c[0] for c in cells], fontsize=11)
ax.invert_yaxis()
ax.set_xlim(-18, 10)
ax.xaxis.set_major_formatter(lambda t, _: (f"{t:+.0f}".replace("-", "−")) if t else "0")
ax.grid(axis="y", visible=False)
ax.grid(axis="x", visible=True)
ax.set_xlabel("Parents minus childless, points “very happy” (95% interval)", fontsize=10)
ax.set_title("B  Parenthood gap by sex and degree, ages 25–49", loc="left", fontsize=12.5, fontweight=700, pad=12)
q = mod[mod.outcome == "vh"].set_index("group")
ax.text(0, -0.2, "By income quintile, bottom to top: " + ", ".join(
        f"{q.loc[f'Income quintile {i}', 'gap']*100:.0f}" for i in range(1, 6)).replace("-", "−") + " pts.",
        transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="top")

fig.text(0.04, 0.03, "A: NSFH waves 1–2 (ICPSR 6041, 6906), married respondents re-interviewed and still with the same "
         "spouse; 6% of childless couples split up between waves\nand drop out. B: GSS cumulative file 1972–2024 (NORC), "
         "weighted, linear probability model with age band, year and sex controls.",
         fontsize=8.5, color=pb.MUTED, linespacing=1.4)

out = NOTES / "Unwatermarked graphs" / "kids_marriage_panel.png"
wm = NOTES / "kids_marriage_panel_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)
```

### `later_life_payoff.py`

```python
"""Do parents get the happiness back later? Parents vs childless people by age band, GSS 1972-2024.

Data: General Social Survey cumulative file 1972-2024, all adults 25-89 with valid CHILDS (children ever
had). Weighted by WTSSPS (WTSSALL where missing).

Outcomes:
  happy  HAPPY = 1 "very happy" ("Taking all things together, how would you say things are these days...").
  unhappy HAPPY = 3 "not too happy".
  exciting LIFE = 1 "In general, do you find life exciting, pretty routine, or dull?" (asked in fewer years).
Parent = CHILDS > 0.

For each age band (25-34, 35-44, 45-54, 55-64, 65-74, 75+) the parent-minus-childless gap is estimated with a
weighted linear probability model, HC1 robust SEs, under nested controls:
  M1 raw (survey-year dummies only),
  M2 + sex, single-year age within band,
  M3 + current marital status (married / widowed / divorced-separated / never married),
  M4 + degree and family-income quintile within survey year (REALINC).
Sensitivity: ever-married people only (the never-married are mostly childless and less happy, so marriage
is the main confounder of an older-age comparison); cohort split (born before vs from 1940); and the M4 gap by
sex. Marital status and income are partly consequences of having children, so M3/M4 are "same situation"
comparisons, not total effects.

Writes later_life_payoff.csv next to this script.
"""
import numpy as np
import pandas as pd
from pathlib import Path

HERE = Path(__file__).resolve().parent
g = pd.read_stata(Path.home() / "src/revimg/notebooks/us_public_data/gss7224_r2.dta", convert_categoricals=False,
                  columns=["year", "happy", "life", "childs", "age", "sex", "marital", "degree", "realinc",
                           "cohort", "wtssall", "wtssps"])
g = g[g.age.between(25, 89) & g.childs.between(0, 8) & g.marital.between(1, 5)].copy()
g["w"] = g.wtssps.fillna(g.wtssall)
g = g[g.w > 0]
g["parent"] = g.childs > 0
g["vh"] = np.where(g.happy.between(1, 3), (g.happy == 1).astype(float), np.nan)
g["nth"] = np.where(g.happy.between(1, 3), (g.happy == 3).astype(float), np.nan)
g["exc"] = np.where(g.life.between(1, 3), (g.life == 1).astype(float), np.nan)
g["mar"] = g.marital.map({1: "married", 2: "widowed", 3: "divsep", 4: "divsep", 5: "never"})
g["q"] = g.groupby("year").realinc.transform(lambda s: pd.qcut(s.rank(method="first"), 5, labels=False))
g["band"] = pd.cut(g.age, [24, 34, 44, 54, 64, 74, 90], labels=["25-34", "35-44", "45-54", "55-64", "65-74", "75+"])


def wls(y, X, w):
    Xv, yv, wv = X.to_numpy(float), np.asarray(y, float), np.asarray(w, float) / np.mean(w)
    sw = np.sqrt(wv); Xw, yw = Xv * sw[:, None], yv * sw
    beta, *_ = np.linalg.lstsq(Xw, yw, rcond=None)
    e = yw - Xw @ beta; XtXi = np.linalg.pinv(Xw.T @ Xw); n, k = Xw.shape
    V = XtXi @ (Xw.T * e ** 2) @ Xw @ XtXi * n / (n - k)
    return pd.Series(beta, X.columns), pd.Series(np.sqrt(np.diag(V)), X.columns)


def X_for(d, level):
    parts = [pd.DataFrame({"const": 1.0, "parent": d.parent.astype(float)}, index=d.index),
             pd.get_dummies(d.year.astype(str), prefix="y", drop_first=True)]
    if level >= 2:
        parts.append(pd.DataFrame({"female": (d.sex == 2).astype(float), "age": d.age}, index=d.index))
    if level >= 3:
        parts.append(pd.get_dummies(d.mar, prefix="m", drop_first=True))
    if level >= 4:
        parts.append(pd.get_dummies(d.degree.astype(int).astype(str), prefix="d", drop_first=True))
        parts.append(pd.get_dummies(d.q.astype(int).astype(str), prefix="q", drop_first=True))
    return pd.concat(parts, axis=1).astype(float)


rows = []


def run(d, sample, outcome, level):
    d = d.dropna(subset=[outcome] + (["q"] if level >= 4 else []))
    d = d[d.degree.between(0, 4)] if level >= 4 else d
    for band, x in d.groupby("band", observed=True):
        if (~x.parent).sum() < 40:
            continue
        b, se = wls(x[outcome], X_for(x, level), x.w)
        rows.append(dict(sample=sample, outcome=outcome, model=f"M{level}", band=band, gap=b.parent, se=se.parent,
                         n=len(x), n_childless=int((~x.parent).sum()),
                         childless_share=np.average(~x.parent, weights=x.w),
                         parent_rate=np.average(x[outcome][x.parent], weights=x.w[x.parent]),
                         childless_rate=np.average(x[outcome][~x.parent], weights=x.w[~x.parent])))


for lvl in (1, 2, 3, 4):
    run(g, "all", "vh", lvl)
run(g, "all", "nth", 4)
run(g, "all", "exc", 4)
em = g[g.mar != "never"]
for lvl in (1, 4):
    run(em, "ever married", "vh", lvl)
run(g[g.sex == 1], "men", "vh", 4)
run(g[g.sex == 2], "women", "vh", 4)
run(g[g.cohort.between(1880, 1939)], "born before 1940", "vh", 4)
run(g[g.cohort.between(1940, 2005)], "born 1940+", "vh", 4)

res = pd.DataFrame(rows)
res.to_csv(HERE / "later_life_payoff.csv", index=False)
pd.set_option("display.width", 220)
piv = res.assign(cell=lambda r: (100 * r.gap).round(1).astype(str) + " (" + (100 * r.se).round(1).astype(str) + ")")
print(piv.pivot_table(index=["sample", "outcome", "model"], columns="band", values="cell", aggfunc="first",
                      observed=True).to_string())
print(res[(res["sample"] == "all") & (res.model == "M1") & (res.outcome == "vh")][
    ["band", "n", "n_childless", "childless_share", "parent_rate", "childless_rate"]].round(3).to_string())

# pooled age ranges for tighter estimates (M4 controls; within-range age is a control)
g["band_orig"] = g.band
pooled = []
for lab, lo, hi in (("25-44", 25, 44), ("45-54", 45, 54), ("55+", 55, 89), ("65+", 65, 89)):
    for sample, d in (("all", g), ("ever married", em), ("men", g[g.sex == 1]), ("women", g[g.sex == 2])):
        x = d[d.age.between(lo, hi)].dropna(subset=["vh", "q"])
        x = x[x.degree.between(0, 4)]
        for lvl in (1, 4):
            b, se = wls(x.vh, X_for(x, lvl), x.w)
            pooled.append(dict(sample=sample, ages=lab, model=f"M{lvl}", gap=b.parent, se=se.parent, n=len(x)))
pp = pd.DataFrame(pooled)
pp.to_csv(HERE / "later_life_payoff_pooled.csv", index=False)
print(pp.assign(gap=lambda r: (100 * r.gap).round(1), se=lambda r: (100 * r.se).round(1)).to_string())
```

### `later_life_payoff_chart.py`

```python
"""Chart: do parents get the happiness back later in life? GSS 1972-2024.

Method
------
Numbers from later_life_payoff.py (see its docstring). All adults 25-89, parent = has ever had a child.
Outcome: general happiness "very happy" (HAPPY = 1). Weighted (WTSSPS, WTSSALL where missing).
A: parent-minus-childless gap by age band from weighted linear probability models: gray = survey year, sex and
   age only; navy = also current marital status, degree and family-income quintile within year ("same
   situation"). Whiskers are 95% intervals (HC1 robust SEs).
B: the same-situation gap pooled over ages 25-44, 45-54 and 55+, separately for men and women.
Marital status and income can themselves be shaped by having children, so the navy series compares parents and
childless people in the same circumstances rather than estimating the total effect of having children.

Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/marriage_kids/later_life_payoff_chart.py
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
r = pd.read_csv(HERE / "later_life_payoff.csv")
p = pd.read_csv(HERE / "later_life_payoff_pooled.csv")
BANDS = ["25-34", "35-44", "45-54", "55-64", "65-74", "75+"]

fig, axs = plt.subplots(1, 2, figsize=(14, 6.6), gridspec_kw=dict(width_ratios=[6, 4], wspace=0.25))
fig.subplots_adjust(left=0.07, right=0.97, top=0.74, bottom=0.2)
fig.text(0.04, 0.95, "Parents don’t get much happiness back later, once you compare like with like",
         fontsize=17, fontweight=700, color=pb.INK)
fig.text(0.04, 0.905, "General Social Survey 1972–2024, adults 25–89: parents minus childless people in the share "
         "calling themselves “very happy”.\nRaw, older parents look happier, but mostly because they are more often "
         "married and better off.", fontsize=11, color=pb.INK2, va="top", linespacing=1.4)


def fmt(ax):
    ax.axhline(0, color=pb.INK2, lw=1)
    ax.yaxis.set_major_formatter(lambda t, _: (f"{t:+.0f}".replace("-", "−")) if t else "0")
    ax.set_ylim(-9, 12)
    ax.set_yticks([-8, -4, 0, 4, 8])


ax = axs[0]
x = np.arange(len(BANDS))
for model, c, off, lab in (("M2", pb.GRAYS[0], -0.12, "Same age, sex and year"),
                           ("M4", pb.NAVY, 0.12, "Also same marital status, degree, income")):
    d = r[(r["sample"] == "all") & (r.outcome == "vh") & (r.model == model)].set_index("band").loc[BANDS]
    m, se = d.gap * 100, d.se * 100
    ax.vlines(x + off, m - 1.96 * se, m + 1.96 * se, color=c, lw=2.2, alpha=0.45)
    ax.plot(x + off, m, "o", color=c, ms=9, label=lab)
    for xi, mi in zip(x + off, m):
        ax.text(xi + 0.07 if model == "M4" else xi - 0.07, mi, ("0" if abs(mi) < 0.5 else f"{mi:+.0f}".replace("-", "−")),
                ha="left" if model == "M4" else "right", va="center", fontsize=9.5, fontweight=700, color=pb.INK)
fmt(ax)
ax.set_xticks(x, BANDS, fontsize=10.5)
ax.set_xlabel("Age", fontsize=10)
ax.set_ylabel("Points “very happy”, parents minus childless", fontsize=10)
ax.legend(loc="upper left", frameon=False, fontsize=10)
ax.set_title("A  Gap by age, two ways of comparing", loc="left", fontsize=12.5, fontweight=700, pad=12)

ax = axs[1]
AG = ["25-44", "45-54", "55+"]
for sex, c, off in (("men", pb.NAVY, -0.14), ("women", pb.RED, 0.14)):
    d = p[(p["sample"] == sex) & (p.model == "M4")].set_index("ages").loc[AG]
    m, se = d.gap * 100, d.se * 100
    xx = np.arange(3) + off
    ax.vlines(xx, m - 1.96 * se, m + 1.96 * se, color=c, lw=2.2, alpha=0.45)
    ax.plot(xx, m, "o", color=c, ms=9, label=sex.capitalize())
    for xi, mi in zip(xx, m):
        ax.text(xi + (0.08 if sex == "women" else -0.08), mi, f"{mi:+.0f}".replace("-", "−").replace("+0", "0").replace("−0", "0"),
                ha="left" if sex == "women" else "right", va="center", fontsize=9.5, fontweight=700, color=pb.INK)
fmt(ax)
ax.set_xticks(range(3), AG, fontsize=10.5)
ax.set_xlabel("Age", fontsize=10)
ax.legend(loc="upper left", frameon=False, fontsize=10)
ax.set_title("B  Same-situation gap, by sex", loc="left", fontsize=12.5, fontweight=700, pad=12)

fig.text(0.04, 0.03, "Whiskers: 95% intervals. Cross-sectional: each age band is a different set of people, not the same "
         "parents followed over time; older childless people are\nfrom earlier cohorts, when childlessness was rarer. "
         "Marital status and income partly result from having kids. Source: GSS cumulative file 1972–2024 (NORC).",
         fontsize=8.5, color=pb.MUTED, linespacing=1.4)
out = NOTES / "Unwatermarked graphs" / "kids_later_life_happiness.png"
wm = NOTES / "kids_later_life_happiness_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)
```
