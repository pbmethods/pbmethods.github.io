# The master post of sexual and relationship dynamics: looks, money, height, paying for sex, marriage, porn and wanting more

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

![chart 4](chart4.png)

![chart 5](chart5.png)

![chart 6](chart6.png)

![chart 7](chart7.png)

![chart 8](chart8.png)

![chart 9](chart9.png)

![chart 10](chart10.png)

![chart 11](chart11.png)

![chart 12](chart12.png)

![chart 13](chart13.png)

![chart 14](chart14.png)

![chart 15](chart15.png)

![chart 16](chart16.png)

![chart 17](chart17.png)

![chart 18](chart18.png)

![chart 19](chart19.png)

![chart 20](chart20.png)

![chart 21](chart21.png)

![chart 22](chart22.png)

![chart 23](chart23.png)

![chart 24](chart24.png)

![chart 25](chart25.png)

![chart 26](chart26.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/sex-dynamics/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `sexfreq_model.py`

```text
Regression helpers for the sex-frequency charts: weighted quintiles and regression-adjusted cell means.

adjusted_means fits one weighted least-squares model per call,
    y ~ cell dummies (group x quintile, no intercept) + controls
with HC1 sandwich SEs, and reports each cell's mean standardized to the controls of the whole sample passed in
(every person's controls, with the cell switched on), so all cells are compared at the same education, income, age
and survey-year mix. Being linear, that standardized mean is b_cell + mean(controls) @ b_controls, and its SE comes
straight from the coefficient covariance.
```

### `master_post_data.py`

```text
Data for "The master post of sexual and relationship dynamics": every number behind the post's reworked charts.

    uv run --with pandas,pyarrow,numpy,scipy,statsmodels python notebooks/master_post/master_post_data.py

Writes small CSVs next to this script; `master_post_charts.py` draws them. Run from the repo root.

**Sources computed here.**

* **GSS 1972-2024 cumulative file** (`gss7224_r2.dta`), survey-weighted with `wtssps` (missing weight = 1).
  - *Looks* (`rlooks`, asked 2016, 2018 and 2022): the interviewer rates the respondent's physical attractiveness
    1-5 at the end of the interview. Single men (never married, divorced or separated) aged 20-60, mean lifetime
    female partners since 18 (`numwomen`, 0-989) *uncapped*, as in the post's original chart. The CSV also keeps
    each rating's median, largest answer, and mean without that largest answer.
  - *SES rungs*: own income (`conrinc`) and occupational prestige (`prestg10`), each ranked within survey year x
    sex and cut into thirds. "Bottom both" = bottom third on both; "bottom either" = bottom third on one; "high
    both" = top third on both; "high either" = top third on one (and not bottom on the other); the rest are
    "middle". Split by bachelor's degree or more (`degree` >= 3). Men 25-60, partners capped at 300.
  - *Paying for sex* (`evpaidsx`, men 25-60, 1991-2022): share who have ever paid, by own-income decile ranked
    within survey year; and standardised differences (buyers minus non-buyers, divided by the pooled SD) on
    degree, income and prestige rank, interviewer looks (raw and SES-adjusted: residual after regressing on age,
    age^2, income rank, prestige rank, degree and year), height (`rheight`, 2022 only), lifetime partners
    (capped at 300) and marital status.
  - *Partner distribution* (men 40-60, so counts are close to lifetime): weighted percentiles of `numwomen`
    (uncapped), the mean capped at 300, and men ranked by count and split into fifths, each fifth's share of all
    reported partners (capped at 300). The trait profile compares men in the middle of the distribution (40th-60th
    percentile, 4-10 partners) with the top 10% (40+): share with a bachelor's degree, top-third own income (within
    year), monthly church attendance (`attend`), currently married, ever divorced (`divorce`), interviewer looks
    4-5 (2016-22 only), an X-rated film in the past year (`xmovie`), ever cheated while married (`evstray`) and
    ever paid for sex (`evpaidsx`). Each rate uses the men who answered that question.
  - Intervals are percentile bootstraps of the weighted mean (800 draws; 600 for the standardised differences).

* **Natsal-3** (Britain 2010-12, `eul_natsal_2010_for_archive.dta`), weighted with `total_wt`.
  - *Years married*: reuses `sexfreq/natsal_sexfreq.parquet` (built by `sexfreq/sexfreq_data.py`): married
    respondents with a known year of marriage (`pp1ystrt`/`pp1ymar`). Occasions of sex in the last 4 weeks
    (`sex4wks`) and "would like sex more often" (`frequent` = much or a bit more) by years-married bin, each bin
    regression-adjusted to the same age mix (`sexfreq_model.adjusted_means`: WLS on bin dummies + age + age^2,
    HC1 intervals), so the lines show years married rather than ageing. Single men (not living with a partner,
    never married/divorced/separated/widowed) give the reference share wanting more.
  - *Desired frequency*: partnered (`partnerhh` = 1) men and women aged 25-40. Ideal monthly frequency is fitted
    per sex as an interval-censored lognormal from each person's achieved count plus the direction of their wish
    ("a bit more" capped at twice the achieved count; "much more" above that). The matching curves give, for an
    ideal of x a month, the share of women whose ideal is x or more and the share of men whose ideal is x or less.
  - *Pairing by desire* (`natsal_desire_pairing.csv`): the two fitted lognormals paired under a Gaussian copula on
    log desire with correlation rho: 1 = sorted rank-to-rank pairing (the optimal one-to-one assignment for any
    convex cost of the gap, by 1-D optimal transport), 0.21 = the partner correlation in desire measured in real
    mixed-sex couples (Kim, Muise et al. 2020, Social Psychological and Personality Science, 366 couples), 0 =
    random, -1 = worst. With one man per woman the median his/hers ratio is the same under every pairing; pairing
    only changes the spread around it. Reported: typical gap (exp of mean |log ratio|), mean absolute gap per month,
    shares where he wants 2x+, she wants more, or his/hers is 0.8-1.2x (about matched), or they are within 2x, 2-3x or 3x+ apart either way. Monte Carlo, 2 million couples.

* **Who has the most sex** (GSS 1989-2022, ages 25-60): the "more than 3 times a week" band of `sexfreq` (about
  7% of adults; GSS can't separate a finer top 3-5%) against the "about once a week" band, which holds the median.
  By sex: mean height (`rheight`, 2022 only), interviewer looks (`rlooks`, 2016-22), share with a bachelor's
  degree, share currently married, own-income and occupational-prestige percentile (within year and sex),
  lifetime opposite-sex partners (capped at 300) and partners in the last year (`partners`; the 5-10, 11-20 and
  21-100 bands scored 7.5, 15.5 and 60.5; "1+, number unknown" dropped). The top band averages 36.5 years old
  against 41 for the median band, so every comparison is regression-adjusted to the same age mix (WLS on band +
  age + age^2, `sexfreq_model.adjusted_means`, HC1 95% intervals); the CSV keeps the raw means too.

* **Who has the most sex, men by segment**: the same comparison for men only in three segments: all men 25-60,
  BA+ men 25-60, and single (never married, divorced or separated) BA+ men 20-35, the "on the market" college
  sample of the Chadopoly post. Each segment uses its own median band (once a week for the first two, two or three
  times a month for single BA+ men) and is age-adjusted within itself. Points resting on fewer than 20 top-band
  men are not drawn.

* **Cheating** (GSS `evstray`, ever had sex with someone other than one's spouse while married; undated, so every
  cut is an association). Men's outside partners last year: currently married men 25-60, `partners` (scored as
  above) minus one for the spouse; share of men with any, share with exactly one, and how the outside partners are
  spread across them. Ever divorced (currently divorced or separated, or married with a prior divorce) among
  ever-married people 25-70 who cheated vs did not. Ever cheated by age band within birth cohorts (1930-44,
  1945-59, 1960-74, 1975-89) and within own-income thirds (ranked within year), ever-married men 25-64; cells
  under 60 men are dropped. `evstray` is "ever", so it also rises with years of marriage. Mate switching:
  among remarried people after a divorce, whether the current spouse has a bachelor's degree (`speduc` >= 16),
  cheaters vs not; and Natsal-3, for people whose last marriage ended, whether the current relationship began
  before it ended (years since first sex with the current partner vs years since the marriage stopped, against
  a 2011 fieldwork midpoint), overall and by whether unfaithfulness was cited (the checklist doesn't say whose).

* **Who the rich high-count men are** (the archetype chart): GSS 1989-2024, men 25-65 with a valid `numwomen`,
  marital status and, if ever married, a yes/no `evstray` (n about 10,400). High count = weighted 90th percentile of
  lifetime female partners (30+). Rich = top 10% of own income (`conrinc`), as a weighted percentile within survey
  year among these men, ties at mid-rank; the group with both is about 1% of men (n = 116). Archetypes: never
  married (`marital` = 5); cheater (ever married, `evstray` = 1); serial monogamist (faithful, ever divorced:
  currently divorced or `divorce` = 1); reformed rake (faithful, never divorced). A compares their mix with
  equally rich men below 30 partners; B with all men at 30+ regardless of income. 2010+ alone has only 36 such men,
  with the same pattern (cheaters 27% vs 14%, never married 6%, faithful never divorced 53%).

* **Orgasm by couple type** (the orgasm chart): not our microdata. Values are printed in Frederick, St. John, Garcia
  & Lloyd (2018), "Differences in orgasm frequency among gay, lesbian, bisexual, and heterosexual men and women in a
  U.S. national sample", Archives of Sexual Behavior 47, 273-288: an online sample (NBCNews.com / ELLE) of 52,588
  adults 18-65 in relationships, not a probability sample. Own orgasm frequency when sexually intimate in the past
  month (never / rarely / half the time / usually / always; Figure 1), and how often the respondent's partner
  orgasmed (results text). Unadjusted shares; the paper's regressions find age and relationship length matter
  little for women (betas .03-.08). Usually + always from the stacked figure can differ by 1 point from the text
  through rounding; the text values are labelled. Triangulation: Garcia, Lloyd, Wallen & Fisher (2014, J Sex Med
  11:2645-52; 6,151 US singles, mean % of the time they orgasm with a familiar partner: heterosexual women 61.6,
  lesbian women 74.7, gay men 84.7, heterosexual men 85.5), and Natsal-3 microdata: share with no orgasm or a long
  time to orgasm despite arousal for 3+ months in the past year (nolgorg3m), by sex of most recent partner (r1sex),
  weighted. Age/BMI correction for lesbian women: Natsal-3 logit of that outcome on a same-sex-partner dummy, raw
  and with age, age^2 and self-reported BMI (14-70) or obesity; the coefficient barely moves (-0.55 to -0.57) and
  BMI has no effect for women (it does for men). Frederick has no BMI; its lesbian women are older (36.5 vs 33.8),
  and older women orgasm slightly more there, so an age correction would lower their 86% slightly, if anything.

* **What drives women's orgasm trouble** (the drivers chart): Natsal-3 women sexually active in the past year.
  Outcome: no orgasm or a long time to orgasm despite arousal for 3+ months in the past year (nolgorg3m). A: one
  weighted logit with all factors together (partner-fit items sfrlikes2, sfrpdf2, sfrint2, sfrem2; health condition
  affecting sex, hafsex; depression = diagnosed (medwchd3) or on antidepressants (drgdep); diabetes medication;
  non-volitional sex (viosuc2); relationship happiness; living together; age and age^2), among sexually active women
  answering the partner items (in a relationship). BMI is left out of A on purpose: the problem items are asked only of
  people who had sex in the past year, heavier women with problems more often stop having sex (so the heavier women
  left are selected), and BMI's other costs run through health and depression, which are in the model. B: ALL women
  25-64 by WHO BMI class, counting those with no sex: no sex in the past year, orgasm trouble among the sexually active,
  "no sex or orgasm trouble", depression; obese-vs-not odds ratios adjusted for age and age^2.

* **How long sex lasts** (the duration chart): published values. A: Blair & Pukall (2014) Figure 4, average
  encounter length by relationship type, digitised from the printed bars. B: point and range estimates, minutes:
  Waldinger et al. (2005) stopwatch IELT median; Richters et al. (2006), the IPG female sexuality survey, Miller &
  Byers (2004), Nagao et al. (2014) and Cohen & Byers (2014) as reported in Blair & Pukall's literature review;
  Blair & Pukall medians are the duration band holding each group's 50th percentile.

* **Concentration** (the two-panel concentration chart): men are ranked by lifetime partners (GSS men 40-60,
  capped at 300) and everyone by occasions of sex in the last 4 weeks (Natsal-3, all respondents 16-74 with a
  valid count, men and women together); each top group's share of the summed volume, its mean, and the overall
  median. Every person's own report counts, so a couple's sex is counted once for each partner.

* **NSFG 2011-13, 2013-15, 2015-17 male files** (CDC public-use, `nsfg_2011_2017/`), pooled with each cycle's
  final weight divided by 3. Heterosexual (`ORIENT`/`ORIENT_A`/`ORIENT_B` = 1) non-Hispanic white (`HISPRACE2` = 2)
  men aged 18-29 with a self-reported height (`INCHES`): share with no opposite-sex partner in the past 12 months
  (`PARTS1YR` = 0, which includes virgins) and share who never had intercourse (`HADSEX` = 2), by height in
  inches (65 and under, 76 and over pooled). Replicates NuancePill, "The Bumble height filter graph and height's
  effect on male celibacy" (https://nuancepill.substack.com/p/the-bumble-height-filter-graph-and-heights-effect-on-male-celibacy),
  whose idea and sample definition this follows; our n is 2,191 against their 2,623 (they likely used a looser
  orientation filter), and the pattern is the same: flat across heights.

**Sources digitised, not recomputed** (we do not have the microdata; values read off the author's published
charts by pixel measurement against their axis gridlines, accurate to about +/-0.2 points):

* **Sex and porn by relationship length, and sex-life satisfaction**: Aella, "Monogamous men in long-term
  relationships aren't doin too hot" (Knowingless, 14 Mar 2023,
  https://aella.substack.com/p/monogamous-men-in-long-term-relationships). Her relationships survey (~25,000
  respondents, mostly her own followers). Monthly sex and porn occasions by relationship length in years; and
  agreement with "I'm satisfied with my sex life" (-3 to +3) for straight, non-poly men in relationships of
  12+ years (n = 3,720).
```

### `master_post_charts.py`

```text
Charts for "The master post of sexual and relationship dynamics" (Performative Bafflement).

    uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/master_post/master_post_charts.py

Draws the post's six reworked figures from the CSVs that `master_post_data.py` writes (run that first), saves
the unwatermarked PNGs to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Sex/ and the watermarked
`_wm.png` copies to ~/Desktop/Recent Projects/Substack Notes/Sex/ (house watermark, style 7; this also rebuilds
the methods page pbmethods.github.io/sex-dynamics, unless PB_NO_PUSH=1).

1. `motivation_looks_ses_height` -- men's lifetime partners by interviewer-rated looks (1-5) and by income x
   prestige rung (GSS), and the share of young men sexless in the past year by height (NSFG 2011-17).
2. `paid_sex_profile` -- how men who have paid for sex differ from those who have not (standardised
   differences), and the share who have paid by income decile (GSS).
3. `bodycount_distribution` -- percentiles of men's lifetime partners, each fifth's share of the total, and the
   median vs 90th percentile across groups (GSS, men 40-60).
4. `married_sex_porn` -- sex per month by years married (Natsal-3, age-adjusted), and sex vs porn by relationship
   length (Aella's relationships survey, digitised).
5. `wants_more` -- how many of the other sex want sex at least / at most as often as you (Natsal-3 desired
   frequency), and the share wanting more sex by years married.
6. `sex_satisfaction` -- long-partnered men's agreement with "I'm satisfied with my sex life", in full and
   grouped (Aella's relationships survey, digitised).

Every number and method is in `master_post_data.py`'s docstring; caveats are in CAVEATS.md.
```

### `gss_partners_gay_straight.py`

```text
GSS: lifetime sex partners for gay vs straight men, by income quintile, education and age.

Run:  .venv/bin/python notebooks/gss_partners_gay_straight.py

Data: notebooks/us_public_data/GSS_stata/gss7224_r3a.dta (GSS 1972-2024 cumulative, R3a).
  sexornt   asked 2008-2024; 1 gay, 2 bisexual, 3 heterosexual (bisexual men dropped)
  numwomen, nummen  female / male sex partners since 18; 989 = "989 or more"; 990+ are
            non-answers ("many", "1 or more, number unknown", refused) and are dropped
  partners = numwomen + nummen
  coninc    family income; bucketed into weighted quintiles within each survey year among the
            men in the sample (gay and straight together, so both share the same cut points)
  wtssps    person post-stratification weight, rescaled to mean 1 within each year
Medians and means, each with 80% bootstrap intervals. Means are taken after capping answers at
the pooled 99th percentile (200), so a handful of "989"s don't decide the result; the raw means
and upper percentiles (p80/p90) are printed too. The top-10% income bucket holds only ~19 gay men,
so the top quintile is the finest income cut the sample supports.
```

### `sexfreq_married_single_chart.py`

```text
Married vs. still-single sex frequency at 35-45, by lifetime-partner quintile, adjusted for education and income.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/sexfreq/sexfreq_married_single_chart.py
Data: gss_sexfreq.parquet and natsal_sexfreq.parquet, built by sexfreq_data.py.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Sex/ and the original to Unwatermarked graphs/Sex/:
  sexfreq_married_single.png   (+ sexfreq_married_single.csv next to the _wm copy: every cell and contrast)

Claim tested: among 35-45-year-olds, people still single have more sex than the married once education, income and
lifetime-partner quintile are held fixed; main cut = men in the top partner quintile.
Model (per sex, one WLS fit): times/yr ~ (marital group x partner quintile) + degree + log own income (+ no-income flag)
+ age + survey-year dummies; cells are standardized to the sex's whole 35-45 sample (sexfreq_model.adjusted_means).
Quintiles are weighted, within sex, over the pooled 35-45 sample; tied counts share a quintile, so sizes are uneven.
```

### `sexless_marriage_chart.py`

```text
Is a sexless marriage a separate failure mode from divorce? Split risk, marital quality and persistence by age.

Data:
  NSFH Wave 1 (1987-88) married respondents with a 1-7 marriage rating and a past-month sex count (E705), followed to
  Wave 2 (1992-94) via NSFH1 union status MUT1UTRA (DS0007); widowhood dropped. Weight AWEIGHT. Controls: age
  (roster M2BP01), current-marriage length (interview month minus latest marriage date M96M / M103T0xM), children under
  18 in the household (roster ages), self-rated health (E207), and the 1-7 rating (E701). Persistence: Wave 2 past-month
  sex count (MT608) among couples still together.
  GSS 2006, 2008 and 2010 panels (notebooks/us_public_data/gss_panel): married at wave 1, sex in the past 12 months
  (SEXFREQ = 0 is none), split = divorced or separated at wave 2 or 3 (2-4 years on); widowhood dropped. Weight
  WTPANNR12 (the 2010 panel has no three-wave weight). Controls: age and age squared, then marital happiness (HAPMAR).
Odds ratios are weighted logits (statsmodels GLM, weights scaled to mean 1) with 95% intervals.
Run:  uv run --with pandas,statsmodels,matplotlib,pillow,fonttools python notebooks/marital_happiness/sexless_marriage_chart.py
```

### `nsfh_marriage_ledger_chart.py`

```text
Marriage quality the honest way: NSFH problem ledger, both spouses' ratings, whether ratings predict splits,
and how people who split feel afterwards.

Data: notebooks/us_public_data/nsfh/wave2/ICPSR_06906 (NSFH Wave 2, 1992-94; self-enumerated questionnaires of the
main respondent DS0004 and spouse DS0005; weight MUFINW93 and NSFH1 union status MUT1UTRA from DS0007),
nsfh/wave1/ICPSR_06041 (Wave 1, 1987-88; weight AWEIGHT) and nsfh/wave3 (2001-03 marriage history and status file).
Waves link on MCASEID (= Wave 3 case id).
A, B, C: currently married main respondents (answered the married-couple section, MT601).
D: Wave 2 respondents who had separated from their Wave 1 partner (MT313F).
C: share split by the next wave, by the respondent's own rating, for two windows: the Wave 1 marriage to Wave 2
   (about 5 years, MUT1UTRA) and the Wave 2 marriage to Wave 3 (about 9 years, from the marriage history); widowhood
   dropped. "Serious trouble" = rates the marriage 4 or lower, puts the chance of separating at even or higher, or
   expects to be happier separated. Only about half of Wave 2 was re-interviewed at Wave 3 and dropouts skew toward
   the unstable, so that window's rates run low. The stacked bar is the Wave 2 cross-section of ratings.
The spouse file (DS0005) links to the main respondent on MCASEID; its CASEID is its own row index.
Run:  uv run --with pandas,pyreadstat,matplotlib,pillow,fonttools python notebooks/marital_happiness/nsfh_marriage_ledger_chart.py
```

## Results

### `looks_partners.csv`

| looks | code | n | mean_partners | lo | hi | median | largest_answer | mean_without_largest |
|---|---|---|---|---|---|---|---|---|
| 1 (lowest) | 1 | 17 | 9.471 | 4.558 | 16.627 | 11.000 | 50.000 | 8.368 |
| 2 | 2 | 37 | 23.491 | 8.563 | 47.514 | 6.000 | 500.000 | 16.471 |
| 3 | 3 | 343 | 12.669 | 10.214 | 15.692 | 5.000 | 200.000 | 12.174 |
| 4 | 4 | 190 | 13.222 | 9.887 | 17.473 | 6.500 | 200.000 | 12.191 |
| 5 (highest) | 5 | 44 | 12.988 | 6.984 | 21.840 | 5.500 | 200.000 | 9.309 |

### `ses_partners.csv`

| college | rung | n | mean_partners | lo | hi |
|---|---|---|---|---|---|
| True | bottom both | 117 | 7.962 | 5.843 | 10.587 |
| True | bottom either | 538 | 12.125 | 10.211 | 14.050 |
| True | middle | 246 | 18.919 | 10.205 | 29.481 |
| True | high either | 897 | 12.025 | 10.199 | 13.811 |
| True | high both | 1127 | 11.504 | 10.130 | 12.879 |
| False | bottom both | 1166 | 12.134 | 10.792 | 13.496 |
| False | bottom either | 2113 | 16.326 | 14.944 | 18.041 |
| False | middle | 848 | 16.107 | 13.706 | 19.031 |
| False | high either | 960 | 15.770 | 13.661 | 18.152 |
| False | high both | 468 | 16.375 | 13.354 | 19.805 |

### `nsfg_height_sexless.csv`

| inches | height | n | pct_sexless | sexless_lo | sexless_hi | pct_virgin | virgin_lo | virgin_hi |
|---|---|---|---|---|---|---|---|---|
| 65 | ≤5'5 | 84 | 19.784 | 11.389 | 30.964 | 13.279 | 6.006 | 23.063 |
| 66 | 5'6 | 85 | 18.834 | 9.987 | 30.306 | 10.252 | 3.777 | 19.422 |
| 67 | 5'7 | 128 | 19.424 | 9.742 | 29.720 | 8.665 | 3.298 | 15.490 |
| 68 | 5'8 | 156 | 17.768 | 11.787 | 24.975 | 11.373 | 6.542 | 16.552 |
| 69 | 5'9 | 243 | 18.689 | 12.457 | 25.013 | 12.218 | 7.427 | 17.982 |
| 70 | 5'10 | 246 | 23.989 | 17.602 | 31.367 | 12.073 | 7.579 | 16.772 |
| 71 | 5'11 | 149 | 22.972 | 14.143 | 33.242 | 16.064 | 7.954 | 26.273 |
| 72 | 6'0 | 456 | 20.428 | 15.597 | 25.390 | 13.707 | 9.160 | 18.375 |
| 73 | 6'1 | 214 | 18.882 | 11.822 | 26.654 | 8.229 | 2.757 | 15.074 |
| 74 | 6'2 | 198 | 24.391 | 15.691 | 33.259 | 11.472 | 6.457 | 17.221 |
| 75 | 6'3 | 113 | 17.670 | 9.862 | 27.101 | 8.702 | 3.664 | 16.423 |
| 76 | ≥6'4 | 119 | 19.540 | 12.003 | 27.872 | 14.674 | 7.803 | 21.966 |
| 0 | all | 2191 | 20.525 |  |  | 11.988 |  |  |

### `paid_sex_profile.csv`

| measure | buyers | non_buyers | d | d_lo | d_hi | n_buyers | n_others |
|---|---|---|---|---|---|---|---|
| Lifetime partners | 33.299 | 12.136 | 0.549 | 0.471 | 0.635 | 1393 | 8063 |
| Height | 71.557 | 70.254 | 0.392 | -0.143 | 1.069 | 20 | 234 |
| Looks, SES-adjusted | 0.015 | -0.002 | 0.023 | -0.237 | 0.278 | 92 | 686 |
| Looks (interviewer) | 3.301 | 3.338 | -0.047 | -0.284 | 0.180 | 117 | 896 |
| Income rank | 49.794 | 49.586 | 0.007 | -0.064 | 0.079 | 1201 | 7210 |
| Prestige rank | 47.074 | 49.154 | -0.073 | -0.132 | -0.001 | 1473 | 8628 |
| Has a BA+ | 0.239 | 0.303 | -0.140 | -0.199 | -0.076 | 1493 | 8729 |
| Ever married | 0.727 | 0.756 | -0.065 | -0.125 | -0.009 | 1495 | 8733 |
| Currently married | 0.499 | 0.614 | -0.234 | -0.303 | -0.168 | 1495 | 8733 |

### `paid_sex_partners.csv`

| group | n | mean_capped | lo | hi | median | mean_uncapped |
|---|---|---|---|---|---|---|
| has paid for sex | 1393 | 33.299 | 30.389 | 36.484 | 15.000 | 35.662 |
| has not | 8063 | 12.136 | 11.451 | 12.866 | 5.000 | 12.514 |

### `paid_sex_by_income.csv`

| decile | share_paid | lo | hi | n |
|---|---|---|---|---|
| 1 | 0.141 | 0.117 | 0.167 | 839 |
| 2 | 0.139 | 0.115 | 0.167 | 817 |
| 3 | 0.127 | 0.103 | 0.156 | 791 |
| 4 | 0.101 | 0.080 | 0.123 | 864 |
| 5 | 0.135 | 0.110 | 0.161 | 829 |
| 6 | 0.150 | 0.119 | 0.176 | 834 |
| 7 | 0.141 | 0.118 | 0.165 | 891 |
| 8 | 0.125 | 0.101 | 0.148 | 830 |
| 9 | 0.147 | 0.120 | 0.176 | 884 |
| 10 | 0.126 | 0.100 | 0.153 | 832 |
| 0 | 0.135 |  |  | 10231 |

### `bodycount_distribution.csv`

| stat | value |
|---|---|
| p10 | 1.000 |
| p20 | 2.000 |
| p30 | 3.000 |
| p40 | 4.000 |
| p50 | 6.000 |
| p60 | 10.000 |
| p70 | 12.000 |
| p80 | 20.000 |
| p90 | 40.000 |
| p95 | 70.000 |
| mean_capped | 16.621 |
| share_below_mean | 0.758 |
| fifth1_share | 0.010 |
| fifth1_mean | 0.828 |
| fifth2_share | 0.036 |
| fifth2_mean | 2.973 |
| fifth3_share | 0.074 |
| fifth3_mean | 6.162 |
| fifth4_share | 0.162 |
| fifth4_mean | 13.472 |
| fifth5_share | 0.718 |
| fifth5_mean | 59.667 |

### `bodycount_crosscuts.csv`

| trait | family | median_men | n_median_men | top_decile | n_top_decile | ratio |
|---|---|---|---|---|---|---|
| Bachelor's degree+ | status | 0.318 | 1853 | 0.241 | 573 | 0.757 |
| Income top third | status | 0.356 | 1515 | 0.301 | 443 | 0.844 |
| Attends church monthly+ | status | 0.366 | 1841 | 0.301 | 570 | 0.823 |
| Currently married | history | 0.698 | 1853 | 0.558 | 575 | 0.800 |
| Ever divorced | history | 0.467 | 1547 | 0.707 | 461 | 1.516 |
| Looks rated 4-5 of 5 | status | 0.282 | 204 | 0.404 | 50 | 1.431 |
| Saw X-rated film, past yr | appetite | 0.296 | 1164 | 0.454 | 384 | 1.533 |
| Cheated while married | appetite | 0.232 | 1511 | 0.458 | 453 | 1.971 |
| Ever paid for sex | appetite | 0.138 | 1736 | 0.431 | 538 | 3.111 |

### `concentration.csv`

| top | share_volume | mean_top | threshold | median_all | mean_all | measure | sample | n |
|---|---|---|---|---|---|---|---|---|
| 0.050 | 0.414 | 137.668 | 70.000 | 6.000 | 16.621 | lifetime female partners | GSS men 40-60 | 5435 |
| 0.100 | 0.560 | 93.131 | 40.000 | 6.000 | 16.621 | lifetime female partners | GSS men 40-60 | 5435 |
| 0.030 | 0.195 | 22.581 | 15.000 | 2.000 | 3.476 | sex in the last 4 weeks | Natsal-3 everyone 16-74 | 13653 |
| 0.100 | 0.427 | 14.864 | 10.000 | 2.000 | 3.476 | sex in the last 4 weeks | Natsal-3 everyone 16-74 | 13653 |

### `sexfreq_top_vs_median.csv`

| sex | group | trait | key | kind | value | lo | hi | raw | n | top_band_share |
|---|---|---|---|---|---|---|---|---|---|---|
| men | about once a week | Height (inches) | rheight | mean | 69.859 | 67.925 | 71.792 | 70.019 | 37 | 0.081 |
| men | more than 3 times a week | Height (inches) | rheight | mean | 70.761 | 69.331 | 72.191 | 70.287 | 21 | 0.081 |
| men | about once a week | Looks rating (1-5) | rlooks | mean | 3.282 | 3.133 | 3.430 | 3.281 | 161 | 0.081 |
| men | more than 3 times a week | Looks rating (1-5) | rlooks | mean | 3.400 | 3.220 | 3.580 | 3.418 | 72 | 0.081 |
| men | about once a week | Bachelor's degree+ | ba | share | 0.326 | 0.304 | 0.348 | 0.326 | 2252 | 0.081 |
| men | more than 3 times a week | Bachelor's degree+ | ba | share | 0.194 | 0.162 | 0.226 | 0.192 | 848 | 0.081 |
| men | about once a week | Currently married | married | share | 0.725 | 0.705 | 0.746 | 0.733 | 2254 | 0.081 |
| men | more than 3 times a week | Currently married | married | share | 0.558 | 0.520 | 0.596 | 0.512 | 848 | 0.081 |
| men | about once a week | Income percentile | inc | mean | 53.059 | 51.661 | 54.456 | 53.514 | 1942 | 0.081 |
| men | more than 3 times a week | Income percentile | inc | mean | 44.485 | 42.154 | 46.815 | 41.819 | 708 | 0.081 |
| men | about once a week | Job prestige percentile | pres | mean | 50.739 | 49.374 | 52.105 | 50.798 | 2239 | 0.081 |
| men | more than 3 times a week | Job prestige percentile | pres | mean | 45.995 | 43.556 | 48.433 | 45.366 | 838 | 0.081 |
| men | about once a week | Lifetime partners | life | mean | 13.018 | 11.896 | 14.139 | 13.244 | 2034 | 0.081 |
| men | more than 3 times a week | Lifetime partners | life | mean | 28.764 | 24.336 | 33.192 | 27.813 | 752 | 0.081 |
| men | about once a week | Partners in the last year | ly | mean | 1.411 | 1.335 | 1.487 | 1.391 | 2205 | 0.081 |
| men | more than 3 times a week | Partners in the last year | ly | mean | 1.807 | 1.592 | 2.022 | 1.904 | 826 | 0.081 |
| women | about once a week | Height (inches) | rheight | mean | 64.671 | 63.589 | 65.754 | 65.368 | 51 | 0.062 |
| women | more than 3 times a week | Height (inches) | rheight | mean | 66.392 | 63.340 | 69.444 | 65.927 | 21 | 0.062 |
| women | about once a week | Looks rating (1-5) | rlooks | mean | 3.492 | 3.337 | 3.646 | 3.483 | 214 | 0.062 |
| women | more than 3 times a week | Looks rating (1-5) | rlooks | mean | 3.469 | 3.249 | 3.688 | 3.482 | 72 | 0.062 |
| women | about once a week | Bachelor's degree+ | ba | share | 0.331 | 0.310 | 0.352 | 0.331 | 2514 | 0.062 |
| women | more than 3 times a week | Bachelor's degree+ | ba | share | 0.187 | 0.155 | 0.220 | 0.189 | 805 | 0.062 |
| women | about once a week | Currently married | married | share | 0.741 | 0.723 | 0.759 | 0.752 | 2517 | 0.062 |
| women | more than 3 times a week | Currently married | married | share | 0.579 | 0.540 | 0.618 | 0.554 | 806 | 0.062 |
| women | about once a week | Income percentile | inc | mean | 49.543 | 48.001 | 51.084 | 49.970 | 1827 | 0.062 |
| women | more than 3 times a week | Income percentile | inc | mean | 45.900 | 42.901 | 48.898 | 44.839 | 531 | 0.062 |
| women | about once a week | Job prestige percentile | pres | mean | 51.808 | 50.504 | 53.112 | 51.928 | 2418 | 0.062 |
| women | more than 3 times a week | Job prestige percentile | pres | mean | 43.829 | 41.269 | 46.388 | 43.551 | 757 | 0.062 |
| women | about once a week | Lifetime partners | life | mean | 4.870 | 4.402 | 5.337 | 4.920 | 2306 | 0.062 |
| women | more than 3 times a week | Lifetime partners | life | mean | 7.861 | 6.110 | 9.611 | 7.755 | 721 | 0.062 |
| women | about once a week | Partners in the last year | ly | mean | 1.130 | 1.101 | 1.159 | 1.122 | 2460 | 0.062 |
| women | more than 3 times a week | Partners in the last year | ly | mean | 1.351 | 1.231 | 1.470 | 1.368 | 786 | 0.062 |

### `sexfreq_segments_men.csv`

| segment | group | band | band_share | trait | kind | value | lo | hi | raw | n |
|---|---|---|---|---|---|---|---|---|---|---|
| All men 25-60 | median band | 4 | 0.214 | Height (inches) | mean | 69.859 | 67.925 | 71.792 | 70.019 | 37 |
| All men 25-60 | top band | 6 | 0.081 | Height (inches) | mean | 70.761 | 69.331 | 72.191 | 70.287 | 21 |
| All men 25-60 | median band | 4 | 0.214 | Looks rating (1-5) | mean | 3.282 | 3.133 | 3.430 | 3.281 | 161 |
| All men 25-60 | top band | 6 | 0.081 | Looks rating (1-5) | mean | 3.400 | 3.220 | 3.580 | 3.418 | 72 |
| All men 25-60 | median band | 4 | 0.214 | Bachelor's degree+ | share | 0.326 | 0.304 | 0.348 | 0.326 | 2252 |
| All men 25-60 | top band | 6 | 0.081 | Bachelor's degree+ | share | 0.194 | 0.162 | 0.226 | 0.192 | 848 |
| All men 25-60 | median band | 4 | 0.214 | Currently married | share | 0.725 | 0.705 | 0.746 | 0.733 | 2254 |
| All men 25-60 | top band | 6 | 0.081 | Currently married | share | 0.558 | 0.520 | 0.596 | 0.512 | 848 |
| All men 25-60 | median band | 4 | 0.214 | Income percentile | mean | 56.594 | 55.275 | 57.913 | 57.006 | 1942 |
| All men 25-60 | top band | 6 | 0.081 | Income percentile | mean | 48.433 | 46.214 | 50.651 | 45.967 | 708 |
| All men 25-60 | median band | 4 | 0.214 | Job prestige percentile | mean | 51.632 | 50.280 | 52.983 | 51.684 | 2239 |
| All men 25-60 | top band | 6 | 0.081 | Job prestige percentile | mean | 46.857 | 44.459 | 49.256 | 46.242 | 838 |
| All men 25-60 | median band | 4 | 0.214 | Lifetime partners | mean | 13.018 | 11.896 | 14.139 | 13.244 | 2034 |
| All men 25-60 | top band | 6 | 0.081 | Lifetime partners | mean | 28.764 | 24.336 | 33.192 | 27.813 | 752 |
| All men 25-60 | median band | 4 | 0.214 | Partners in the last year | mean | 1.411 | 1.335 | 1.487 | 1.391 | 2205 |
| All men 25-60 | top band | 6 | 0.081 | Partners in the last year | mean | 1.807 | 1.592 | 2.022 | 1.904 | 826 |
| BA+ men 25-60 | median band | 4 | 0.235 | Height (inches) | mean | 69.520 | 67.401 | 71.639 | 69.672 | 20 |
| BA+ men 25-60 | top band | 6 | 0.053 | Height (inches) | mean | 71.073 | 67.284 | 74.861 | 71.272 | 3 |
| BA+ men 25-60 | median band | 4 | 0.235 | Looks rating (1-5) | mean | 3.465 | 3.291 | 3.639 | 3.462 | 59 |
| BA+ men 25-60 | top band | 6 | 0.053 | Looks rating (1-5) | mean | 3.666 | 3.344 | 3.988 | 3.650 | 15 |
| BA+ men 25-60 | median band | 4 | 0.235 | Bachelor's degree+ | share | 1.000 | 1.000 | 1.000 | 1.000 | 787 |
| BA+ men 25-60 | top band | 6 | 0.053 | Bachelor's degree+ | share | 1.000 | 1.000 | 1.000 | 1.000 | 176 |
| BA+ men 25-60 | median band | 4 | 0.235 | Currently married | share | 0.793 | 0.763 | 0.824 | 0.801 | 787 |
| BA+ men 25-60 | top band | 6 | 0.053 | Currently married | share | 0.619 | 0.535 | 0.703 | 0.547 | 176 |
| BA+ men 25-60 | median band | 4 | 0.235 | Income percentile | mean | 68.301 | 66.272 | 70.331 | 68.995 | 693 |
| BA+ men 25-60 | top band | 6 | 0.053 | Income percentile | mean | 65.374 | 60.160 | 70.588 | 60.652 | 155 |
| BA+ men 25-60 | median band | 4 | 0.235 | Job prestige percentile | mean | 68.885 | 66.837 | 70.932 | 69.011 | 782 |
| BA+ men 25-60 | top band | 6 | 0.053 | Job prestige percentile | mean | 68.385 | 64.006 | 72.763 | 67.879 | 174 |
| BA+ men 25-60 | median band | 4 | 0.235 | Lifetime partners | mean | 11.479 | 9.707 | 13.250 | 11.722 | 725 |
| BA+ men 25-60 | top band | 6 | 0.053 | Lifetime partners | mean | 28.779 | 18.341 | 39.216 | 27.990 | 163 |
| BA+ men 25-60 | median band | 4 | 0.235 | Partners in the last year | mean | 1.355 | 1.192 | 1.519 | 1.339 | 770 |
| BA+ men 25-60 | top band | 6 | 0.053 | Partners in the last year | mean | 1.703 | 1.369 | 2.037 | 1.803 | 174 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Height (inches) | mean | 71.214 | 70.601 | 71.827 | 71.844 | 5 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Height (inches) | mean | 76.655 | 74.203 | 79.107 | 75.000 | 1 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Looks rating (1-5) | mean | 2.974 | 2.273 | 3.674 | 2.922 | 8 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Looks rating (1-5) | mean | 4.135 | 3.448 | 4.821 | 4.200 | 4 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Bachelor's degree+ | share | 1.000 | 1.000 | 1.000 | 1.000 | 142 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Bachelor's degree+ | share | 1.000 | 1.000 | 1.000 | 1.000 | 57 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Income percentile | mean | 48.423 | 43.016 | 53.831 | 48.609 | 122 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Income percentile | mean | 49.027 | 38.333 | 59.722 | 46.492 | 48 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Job prestige percentile | mean | 60.416 | 54.775 | 66.057 | 60.261 | 136 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Job prestige percentile | mean | 69.033 | 61.634 | 76.431 | 69.741 | 56 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Lifetime partners | mean | 10.456 | 7.654 | 13.258 | 10.023 | 127 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Lifetime partners | mean | 19.180 | 13.082 | 25.279 | 18.413 | 55 |
| Single BA+ men 20-35 | median band | 3 | 0.175 | Partners in the last year | mean | 2.481 | 1.923 | 3.039 | 2.523 | 139 |
| Single BA+ men 20-35 | top band | 6 | 0.087 | Partners in the last year | mean | 2.395 | 1.675 | 3.114 | 2.579 | 56 |

_Every 1th row of 46 shown; full file: [sexfreq_segments_men.csv](sexfreq_segments_men.csv)._

### `natsal_years_married.csv`

| adj | se | lo | hi | raw | n | years_married | sex | outcome |
|---|---|---|---|---|---|---|---|---|
| 5.898 | 0.790 | 4.349 | 7.447 | 6.550 | 42.000 | 0.000 | men | sex_per_month |
| 5.438 | 1.508 | 2.483 | 8.393 | 6.030 | 116.000 | 1.000 | men | sex_per_month |
| 5.546 | 1.038 | 3.512 | 7.580 | 6.114 | 80.000 | 2.000 | men | sex_per_month |
| 4.542 | 0.610 | 3.345 | 5.738 | 5.085 | 104.000 | 3.000 | men | sex_per_month |
| 3.246 | 0.441 | 2.382 | 4.111 | 3.705 | 78.000 | 4.000 | men | sex_per_month |
| 3.553 | 0.327 | 2.913 | 4.194 | 3.999 | 167.000 | 5.500 | men | sex_per_month |
| 3.792 | 0.408 | 2.993 | 4.591 | 4.085 | 172.000 | 8.000 | men | sex_per_month |
| 3.196 | 0.227 | 2.752 | 3.641 | 3.376 | 216.000 | 12.000 | men | sex_per_month |
| 3.661 | 0.254 | 3.162 | 4.159 | 3.694 | 181.000 | 17.000 | men | sex_per_month |
| 3.228 | 0.229 | 2.779 | 3.676 | 3.005 | 241.000 | 24.500 | men | sex_per_month |
| 2.649 | 0.293 | 2.074 | 3.223 | 1.945 | 571.000 | 35.000 | men | sex_per_month |
| 0.434 | 0.088 | 0.260 | 0.607 | 0.501 | 42.000 | 0.000 | men | want_more |
| 0.576 | 0.053 | 0.472 | 0.680 | 0.635 | 114.000 | 1.000 | men | want_more |
| 0.668 | 0.059 | 0.553 | 0.783 | 0.728 | 76.000 | 2.000 | men | want_more |
| 0.590 | 0.058 | 0.475 | 0.704 | 0.643 | 102.000 | 3.000 | men | want_more |
| 0.675 | 0.060 | 0.558 | 0.791 | 0.724 | 78.000 | 4.000 | men | want_more |
| 0.582 | 0.042 | 0.499 | 0.666 | 0.631 | 166.000 | 5.500 | men | want_more |
| 0.634 | 0.041 | 0.553 | 0.715 | 0.664 | 165.000 | 8.000 | men | want_more |
| 0.659 | 0.035 | 0.589 | 0.728 | 0.671 | 206.000 | 12.000 | men | want_more |
| 0.620 | 0.040 | 0.542 | 0.697 | 0.617 | 165.000 | 17.000 | men | want_more |
| 0.653 | 0.035 | 0.583 | 0.722 | 0.621 | 219.000 | 24.500 | men | want_more |
| 0.645 | 0.035 | 0.576 | 0.714 | 0.552 | 417.000 | 35.000 | men | want_more |
| 5.460 | 0.665 | 4.158 | 6.763 | 6.844 | 45.000 | 0.000 | women | sex_per_month |
| 4.418 | 0.525 | 3.389 | 5.448 | 5.646 | 108.000 | 1.000 | women | sex_per_month |
| 3.462 | 0.401 | 2.676 | 4.247 | 4.502 | 126.000 | 2.000 | women | sex_per_month |
| 3.588 | 0.421 | 2.763 | 4.413 | 4.586 | 146.000 | 3.000 | women | sex_per_month |
| 3.700 | 0.489 | 2.741 | 4.659 | 4.613 | 122.000 | 4.000 | women | sex_per_month |
| 3.014 | 0.283 | 2.460 | 3.567 | 3.850 | 250.000 | 5.500 | women | sex_per_month |
| 3.402 | 0.232 | 2.947 | 3.857 | 4.092 | 317.000 | 8.000 | women | sex_per_month |
| 3.235 | 0.261 | 2.723 | 3.748 | 3.561 | 351.000 | 12.000 | women | sex_per_month |
| 3.566 | 0.379 | 2.823 | 4.309 | 3.557 | 231.000 | 17.000 | women | sex_per_month |
| 3.645 | 0.192 | 3.269 | 4.022 | 3.204 | 401.000 | 24.500 | women | sex_per_month |
| 3.177 | 0.207 | 2.770 | 3.583 | 1.609 | 777.000 | 35.000 | women | sex_per_month |
| 0.561 | 0.089 | 0.387 | 0.734 | 0.573 | 44.000 | 0.000 | women | want_more |
| 0.531 | 0.057 | 0.420 | 0.643 | 0.540 | 107.000 | 1.000 | women | want_more |
| 0.566 | 0.052 | 0.464 | 0.668 | 0.574 | 122.000 | 2.000 | women | want_more |
| 0.520 | 0.050 | 0.422 | 0.618 | 0.528 | 146.000 | 3.000 | women | want_more |
| 0.503 | 0.054 | 0.396 | 0.609 | 0.508 | 117.000 | 4.000 | women | want_more |
| 0.547 | 0.038 | 0.473 | 0.621 | 0.553 | 243.000 | 5.500 | women | want_more |
| 0.481 | 0.033 | 0.416 | 0.546 | 0.485 | 307.000 | 8.000 | women | want_more |
| 0.459 | 0.030 | 0.401 | 0.517 | 0.461 | 333.000 | 12.000 | women | want_more |
| 0.421 | 0.036 | 0.352 | 0.491 | 0.419 | 212.000 | 17.000 | women | want_more |
| 0.402 | 0.029 | 0.345 | 0.458 | 0.394 | 356.000 | 24.500 | women | want_more |
| 0.320 | 0.033 | 0.254 | 0.386 | 0.306 | 530.000 | 35.000 | women | want_more |
| 0.586 |  |  |  |  | 2207.000 |  | single men | want_more |

_Every 1th row of 45 shown; full file: [natsal_years_married.csv](natsal_years_married.csv)._

### `natsal_desire_matching.csv`

| per_month | women_want_at_least | men_want_at_most |
|---|---|---|
| 1.000 | 0.876 | 0.078 |
| 1.500 | 0.790 | 0.141 |
| 2.000 | 0.712 | 0.202 |
| 2.500 | 0.643 | 0.258 |
| 3.000 | 0.583 | 0.310 |
| 3.500 | 0.531 | 0.357 |
| 4.000 | 0.485 | 0.400 |
| 4.500 | 0.444 | 0.439 |
| 5.000 | 0.409 | 0.474 |
| 5.500 | 0.377 | 0.506 |
| 6.000 | 0.349 | 0.535 |
| 6.500 | 0.324 | 0.561 |
| 7.000 | 0.301 | 0.586 |
| 7.500 | 0.281 | 0.608 |
| 8.000 | 0.262 | 0.629 |
| 8.500 | 0.245 | 0.648 |
| 9.000 | 0.230 | 0.666 |
| 9.500 | 0.216 | 0.682 |
| 10.000 | 0.204 | 0.697 |
| 10.500 | 0.192 | 0.711 |
| 11.000 | 0.181 | 0.725 |
| 11.500 | 0.171 | 0.737 |
| 12.000 | 0.162 | 0.748 |
| 12.500 | 0.154 | 0.759 |
| 13.000 | 0.146 | 0.769 |
| 13.500 | 0.138 | 0.779 |
| 14.000 | 0.132 | 0.788 |
| 14.500 | 0.125 | 0.796 |
| 15.000 | 0.119 | 0.804 |
| 15.500 | 0.114 | 0.812 |
| 16.000 | 0.109 | 0.819 |
| 16.500 | 0.104 | 0.826 |
| 17.000 | 0.099 | 0.832 |
| 17.500 | 0.095 | 0.838 |
| 18.000 | 0.091 | 0.844 |
| 18.500 | 0.087 | 0.849 |
| 19.000 | 0.083 | 0.854 |
| 19.500 | 0.080 | 0.859 |
| 20.000 | 0.077 | 0.864 |
| 20.500 | 0.074 | 0.869 |
| 21.000 | 0.071 | 0.873 |
| 21.500 | 0.068 | 0.877 |
| 22.000 | 0.066 | 0.881 |
| 22.500 | 0.063 | 0.884 |
| 23.000 | 0.061 | 0.888 |
| 23.500 | 0.059 | 0.891 |
| 24.000 | 0.057 | 0.895 |
| 24.500 | 0.055 | 0.898 |
| 25.000 | 0.053 | 0.901 |
| 25.500 | 0.051 | 0.904 |
| 26.000 | 0.049 | 0.906 |
| 26.500 | 0.047 | 0.909 |
| 27.000 | 0.046 | 0.912 |
| 27.500 | 0.044 | 0.914 |
| 28.000 | 0.043 | 0.916 |
| 28.500 | 0.042 | 0.919 |
| 29.000 | 0.040 | 0.921 |
| 29.500 | 0.039 | 0.923 |
| 30.000 | 0.038 | 0.925 |

_Every 2th row of 117 shown; full file: [natsal_desire_matching.csv](natsal_desire_matching.csv)._

### `natsal_desire_pairing.csv`

| pairing | rho | median_ratio | typical_gap_x | mean_abs_gap_per_month | share_he_2x | share_she_more | share_3x_apart | share_within_2x | share_08_12 | share_2_to_3x | sd_log_ratio | mu_m | sg_m | mu_w | sg_w |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sorted (optimal) | 1.000 | 1.414 | 1.414 | 3.496 | 0.000 | 0.000 | 0.000 | 1.000 | 0.000 | 0.000 | 0.031 | 1.688 | 1.190 | 1.342 | 1.159 |
| real couples (r = .21) | 0.210 | 1.417 | 3.356 | 10.244 | 0.408 | 0.407 | 0.469 | 0.352 | 0.106 | 0.179 | 1.477 | 1.688 | 1.190 | 1.342 | 1.159 |
| random | 0.000 | 1.417 | 3.874 | 11.197 | 0.418 | 0.417 | 0.517 | 0.317 | 0.095 | 0.165 | 1.661 | 1.688 | 1.190 | 1.342 | 1.159 |
| reverse sorted (worst) | -1.000 | 1.417 | 6.649 | 14.153 | 0.442 | 0.441 | 0.644 | 0.230 | 0.068 | 0.127 | 2.349 | 1.688 | 1.190 | 1.342 | 1.159 |

### `cheating_outside_partners.csv`

| stat | value | n |
|---|---|---|
| share_married_men_with_outside_partner | 0.042 | 6326 |
| share_cheaters_exactly_one | 0.537 | 269 |
| partners_held_by_one_partner_cheaters | 0.215 | 269 |
| partners_held_by_top20 | 0.551 | 269 |
| partners_held_by_top10 | 0.374 | 269 |

### `cheating_divorce.csv`

| sex | group | ever_divorced | lo | hi | n |
|---|---|---|---|---|---|
| women | cheated | 0.694 | 0.670 | 0.719 | 1819 |
| women | faithful | 0.372 | 0.361 | 0.383 | 10220 |
| men | cheated | 0.596 | 0.572 | 0.621 | 2052 |
| men | faithful | 0.331 | 0.318 | 0.343 | 7009 |

### `cheating_by_age.csv`

| split | group | age_band | ever_cheated | lo | hi | n |
|---|---|---|---|---|---|---|
| cohort | born 1930-44 | 45-54 | 0.285 | 0.220 | 0.344 | 241 |
| cohort | born 1930-44 | 55-64 | 0.295 | 0.259 | 0.333 | 683 |
| cohort | born 1945-59 | 35-44 | 0.225 | 0.198 | 0.256 | 915 |
| cohort | born 1945-59 | 45-54 | 0.250 | 0.226 | 0.278 | 1242 |
| cohort | born 1945-59 | 55-64 | 0.225 | 0.193 | 0.254 | 969 |
| cohort | born 1960-74 | 25-34 | 0.140 | 0.116 | 0.167 | 869 |
| cohort | born 1960-74 | 35-44 | 0.177 | 0.151 | 0.201 | 1084 |
| cohort | born 1960-74 | 45-54 | 0.181 | 0.151 | 0.215 | 735 |
| cohort | born 1960-74 | 55-64 | 0.237 | 0.176 | 0.302 | 233 |
| cohort | born 1975-89 | 25-34 | 0.127 | 0.095 | 0.162 | 525 |
| cohort | born 1975-89 | 35-44 | 0.151 | 0.110 | 0.190 | 429 |
| income | bottom third | 25-34 | 0.158 | 0.127 | 0.190 | 595 |
| income | bottom third | 35-44 | 0.223 | 0.184 | 0.262 | 630 |
| income | bottom third | 45-54 | 0.261 | 0.220 | 0.305 | 551 |
| income | bottom third | 55-64 | 0.218 | 0.179 | 0.259 | 429 |
| income | middle third | 25-34 | 0.119 | 0.090 | 0.153 | 488 |
| income | middle third | 35-44 | 0.190 | 0.161 | 0.224 | 739 |
| income | middle third | 45-54 | 0.212 | 0.177 | 0.251 | 595 |
| income | middle third | 55-64 | 0.269 | 0.218 | 0.321 | 375 |
| income | top third | 25-34 | 0.093 | 0.054 | 0.135 | 231 |
| income | top third | 35-44 | 0.165 | 0.138 | 0.192 | 745 |
| income | top third | 45-54 | 0.239 | 0.207 | 0.273 | 732 |
| income | top third | 55-64 | 0.239 | 0.197 | 0.278 | 515 |

### `natsal_next_began_before_end.csv`

| sex | subset | began_before_end | lo | hi | n |
|---|---|---|---|---|---|
| women | all ended marriages | 0.337 | 0.292 | 0.374 | 697 |
| women | ended by unfaithfulness | 0.244 | 0.182 | 0.312 | 208 |
| women | ended for other reasons | 0.374 | 0.325 | 0.424 | 489 |
| men | all ended marriages | 0.267 | 0.214 | 0.314 | 371 |
| men | ended by unfaithfulness | 0.215 | 0.132 | 0.310 | 101 |
| men | ended for other reasons | 0.287 | 0.230 | 0.348 | 270 |

### `mate_switch_trading_up.csv`

| sex | group | new_spouse_ba | lo | hi | n |
|---|---|---|---|---|---|
| women | cheated | 0.284 | 0.225 | 0.337 | 334 |
| women | faithful | 0.231 | 0.208 | 0.254 | 1515 |
| men | cheated | 0.262 | 0.219 | 0.306 | 438 |
| men | faithful | 0.243 | 0.217 | 0.271 | 1190 |

### `aella_sex_porn_digitised.csv`

| years_together | sex_per_month | porn_per_month_men | porn_per_month_women | source |
|---|---|---|---|---|
| 0-1 | 12.150 | 10.800 | 3.560 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 1-2 | 8.790 | 11.710 | 2.910 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 2-4 | 6.890 | 12.720 | 3.240 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 4-6 | 5.430 | 13.840 | 3.280 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 6-8 | 4.750 | 14.580 | 2.570 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 8-10 | 4.410 | 13.600 | 2.680 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 10-12 | 4.410 | 13.840 | 2.240 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 12-14 | 4.160 | 13.760 | 2.510 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 14-16 | 4.320 | 13.540 | 2.680 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 16-22 | 3.870 | 13.340 | 2.670 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |
| 22+ | 4.160 | 12.290 | 1.690 | Aella relationships survey, Knowingless 2023-03-14 (digitised) |

### `aella_satisfaction_digitised.csv`

| agreement | pct | source |
|---|---|---|
| -3 | 13.713 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| -2 | 21.786 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| -1 | 17.914 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| 0 | 6.018 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| 1 | 13.852 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| 2 | 20.609 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |
| 3 | 6.108 | Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised) |

### `top_decile_archetypes.csv`

| archetype | cutoff | rich_top_share_of_men | n_rich_top | share_rich_top | n_rich_rest | share_rich_rest | n_all_top | share_all_top |
|---|---|---|---|---|---|---|---|---|
| cheater | 30.000 | 0.011 | 41 | 0.359 | 141 | 0.188 | 453 | 0.324 |
| never married | 30.000 | 0.011 | 15 | 0.073 | 53 | 0.049 | 407 | 0.271 |
| faithful, divorced | 30.000 | 0.011 | 21 | 0.220 | 109 | 0.139 | 284 | 0.216 |
| faithful, never divorced | 30.000 | 0.011 | 39 | 0.349 | 396 | 0.624 | 210 | 0.189 |

### `frederick_orgasm.csv`

| group | n | never | rarely | half | usually | always | usually_always_text | partner_usually_always | source |
|---|---|---|---|---|---|---|---|---|---|
| heterosexual women | 24102 | 8 | 10 | 17 | 32 | 33 | 65 | 95 | Frederick et al. 2018, Arch Sex Behav, Figure 1 and results |
| lesbian women | 340 | 3 | 3 | 8 | 27 | 59 | 86 | 87 | Frederick et al. 2018, Arch Sex Behav, Figure 1 and results |
| gay men | 452 | 2 | 3 | 6 | 23 | 66 | 89 | 89 | Frederick et al. 2018, Arch Sex Behav, Figure 1 and results |
| heterosexual men | 26032 | 1 | 1 | 3 | 20 | 75 | 95 | 73 | Frederick et al. 2018, Arch Sex Behav, Figure 1 and results |

### `natsal_orgasm_trouble.csv`

| group | n | orgasm_trouble | mean_age | mean_bmi | obese | coef | lo | hi | p | coef_bmi | p_bmi | coef_obese | p_obese |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| heterosexual men | 4705.000 | 0.091 | 41.530 | 26.404 | 0.180 |  |  |  |  |  |  |  |  |
| gay men | 135.000 | 0.137 | 39.454 | 25.343 | 0.195 |  |  |  |  |  |  |  |  |
| heterosexual women | 6545.000 | 0.164 | 40.708 | 25.735 | 0.183 |  |  |  |  |  |  |  |  |
| lesbian women | 124.000 | 0.106 | 37.652 | 26.274 | 0.205 |  |  |  |  |  |  |  |  |
| logit same-sex partner, women: raw |  |  |  |  |  | -0.550 | -1.216 | 0.115 | 0.105 |  |  |  |  |
| logit same-sex partner, women: age |  |  |  |  |  | -0.573 | -1.238 | 0.093 | 0.092 |  |  |  |  |
| logit same-sex partner, women: age_bmi |  |  |  |  |  | -0.567 | -1.232 | 0.099 | 0.095 | -0.008 | 0.255 |  |  |
| logit same-sex partner, women: age_obese |  |  |  |  |  | -0.570 | -1.235 | 0.096 | 0.093 |  |  | -0.099 | 0.312 |
| logit same-sex partner, men: raw |  |  |  |  |  | 0.536 | 0.032 | 1.041 | 0.037 |  |  |  |  |
| logit same-sex partner, men: age |  |  |  |  |  | 0.536 | 0.031 | 1.042 | 0.037 |  |  |  |  |
| logit same-sex partner, men: age_bmi |  |  |  |  |  | 0.561 | 0.055 | 1.067 | 0.030 | 0.027 | 0.008 |  |  |
| logit same-sex partner, men: age_obese |  |  |  |  |  | 0.530 | 0.025 | 1.036 | 0.040 |  |  | 0.323 | 0.004 |

### `garcia2014_orgasm.csv`

| group | pct_of_time | source |
|---|---|---|
| heterosexual women | 61.600 | Garcia et al. 2014, J Sex Med, abstract |
| lesbian women | 74.700 | Garcia et al. 2014, J Sex Med, abstract |
| gay men | 84.700 | Garcia et al. 2014, J Sex Med, abstract |
| heterosexual men | 85.500 | Garcia et al. 2014, J Sex Med, abstract |

### `orgasm_capacity.csv`

| item | value | lo | hi | kind | source |
|---|---|---|---|---|---|
| Women, sex with a man | 0.600 | 0.492 | 0.686 | partnered | Frederick et al. 2018 (US, n = 24,102) |
| Women, sex with a woman | 0.750 | 0.625 | 0.851 | partnered | Frederick et al. 2018 (n = 340) |
| Men, sex with a woman | 0.821 | 0.697 | 0.927 | partnered | Frederick et al. 2018 (n = 26,032) |
| Multi-orgasmic women, typical session | 3.000 |  |  | capacity | Gerard et al. 2020/21, J Sex Res (419 women), via Psychology Today |
| Claimed ceiling, with a vibrator | 50.000 |  |  | ceiling | Sherfey 1972, theoretical maximum |

### `natsal_orgasm_drivers.csv`

| factor | label | OR | lo | hi | p | n | prevalence | rate_yes | rate_no |
|---|---|---|---|---|---|---|---|---|---|
| sfrlikes2 | Doesn't share partner's sexual likes | 1.896 | 1.422 | 2.529 | 0.000 | 4284 | 0.073 | 0.339 | 0.147 |
| sfrpdf2 | Partner has sexual difficulties | 1.810 | 1.464 | 2.239 | 0.000 | 4284 | 0.170 | 0.250 | 0.143 |
| sfrint2 | Different interest in sex from partner | 1.693 | 1.391 | 2.060 | 0.000 | 4284 | 0.273 | 0.247 | 0.129 |
| sfrem2 | Not emotionally close during sex | 1.654 | 1.052 | 2.601 | 0.029 | 4284 | 0.025 | 0.364 | 0.156 |
| health | Health condition affects sex | 1.747 | 1.428 | 2.137 | 0.000 | 4284 | 0.189 | 0.266 | 0.137 |
| depr | Depression or antidepressants | 1.611 | 1.260 | 2.060 | 0.000 | 4284 | 0.109 | 0.274 | 0.147 |
| diab | Diabetes medication | 1.360 | 0.755 | 2.451 | 0.306 | 4284 | 0.018 | 0.256 | 0.160 |
| viosuc2 | Ever had sex against her will | 1.424 | 1.102 | 1.841 | 0.007 | 4284 | 0.100 | 0.244 | 0.152 |
| unhappy | Less than happy in relationship | 0.932 | 0.776 | 1.118 | 0.448 | 4284 | 0.382 | 0.180 | 0.149 |
| cohab | Living together (vs dating) | 0.977 | 0.755 | 1.265 | 0.862 | 4284 | 0.861 | 0.160 | 0.171 |
| age10 | 10 years older | 0.924 | 0.857 | 0.996 | 0.039 | 4284 |  |  |  |

### `natsal_bmi_problems.csv`

| sex | bmi_class | n | nosex | org_active | nosex_or_org | health | depr | OR | lo | hi | p |
|---|---|---|---|---|---|---|---|---|---|---|---|
| women | under 18.5 | 140 | 0.222 | 0.205 | 0.381 | 0.249 | 0.174 |  |  |  |  |
| women | 25-30 | 1519 | 0.187 | 0.155 | 0.313 | 0.171 | 0.135 |  |  |  |  |
| women | 35+ | 435 | 0.307 | 0.146 | 0.408 | 0.199 | 0.233 |  |  |  |  |
| women | 30-35 | 734 | 0.234 | 0.147 | 0.346 | 0.209 | 0.221 |  |  |  |  |
| women | 18.5-25 | 2690 | 0.146 | 0.163 | 0.285 | 0.179 | 0.103 |  |  |  |  |
| women | obese OR, age-adjusted: nosex | 5518 |  |  |  |  |  | 1.612 | 1.366 | 1.902 | 0.000 |
| women | obese OR, age-adjusted: org_active | 4483 |  |  |  |  |  | 0.896 | 0.724 | 1.108 | 0.310 |
| women | obese OR, age-adjusted: nosex_or_org | 5518 |  |  |  |  |  | 1.266 | 1.098 | 1.459 | 0.001 |
| women | obese OR, age-adjusted: health | 5287 |  |  |  |  |  | 1.186 | 1.002 | 1.405 | 0.048 |
| women | obese OR, age-adjusted: depr | 5518 |  |  |  |  |  | 2.204 | 1.859 | 2.613 | 0.000 |
| men | 18.5-25 | 1472 | 0.154 | 0.083 | 0.224 | 0.147 | 0.068 |  |  |  |  |
| men | 25-30 | 1512 | 0.122 | 0.086 | 0.198 | 0.152 | 0.066 |  |  |  |  |
| men | 30-35 | 550 | 0.167 | 0.105 | 0.254 | 0.199 | 0.085 |  |  |  |  |
| men | 35+ | 204 | 0.298 | 0.118 | 0.381 | 0.266 | 0.140 |  |  |  |  |
| men | under 18.5 | 36 | 0.316 | 0.187 | 0.444 | 0.223 | 0.132 |  |  |  |  |
| men | obese OR, age-adjusted: nosex | 3774 |  |  |  |  |  | 1.478 | 1.237 | 1.765 | 0.000 |
| men | obese OR, age-adjusted: org_active | 3155 |  |  |  |  |  | 1.332 | 1.042 | 1.703 | 0.022 |
| men | obese OR, age-adjusted: nosex_or_org | 3774 |  |  |  |  |  | 1.457 | 1.249 | 1.700 | 0.000 |
| men | obese OR, age-adjusted: health | 3571 |  |  |  |  |  | 1.457 | 1.225 | 1.735 | 0.000 |
| men | obese OR, age-adjusted: depr | 3774 |  |  |  |  |  | 1.475 | 1.168 | 1.861 | 0.001 |

### `blair2014_duration.csv`

| group | n | lt10 | m10_15 | m15_30 | m30_45 | m45_60 | h1_2 | h2plus | source |
|---|---|---|---|---|---|---|---|---|---|
| heterosexual women | 290 | 5.200 | 17.600 | 32.200 | 25.600 | 12.500 | 5.800 | 1.000 | Blair & Pukall 2014, Figure 4 (digitised) |
| lesbian women | 215 | 0.500 | 2.700 | 15.700 | 34.400 | 24.200 | 20.000 | 2.300 | Blair & Pukall 2014, Figure 4 (digitised) |
| gay men | 211 | 0.800 | 16.000 | 34.100 | 25.100 | 12.800 | 9.000 | 1.900 | Blair & Pukall 2014, Figure 4 (digitised) |
| heterosexual men | 106 | 4.700 | 16.000 | 41.500 | 19.800 | 9.400 | 7.500 | 0.900 | Blair & Pukall 2014, Figure 4 (digitised) |

### `sex_duration_studies.csv`

| kind | label | lo | hi | note |
|---|---|---|---|---|
| ielt | Waldinger 2005: stopwatch, 500 couples, 5 countries (median) | 5.400 | 5.400 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| mf | Richters 2006, Australia: by number of activities (means) | 8.500 | 29.500 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| mf | IPG female sexuality survey: women with men | 10.000 | 30.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| mf | Miller & Byers 2004: long-term couples (mean) | 19.000 | 19.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| mf | Blair & Pukall 2014: women with men (median band) | 15.000 | 30.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| mf | Nagao 2014, Japanese women (median) | 30.000 | 30.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| ff | IPG female sexuality survey: women with women | 30.000 | 60.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| ff | Blair & Pukall 2014: women with women (median band) | 30.000 | 45.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |
| ff | Cohen & Byers 2014: women with women (mean) | 57.000 | 57.000 | Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; Blair medians from Figure 4; Waldinger from its abstract |

## Notes and caveats

## Caveats

**Everything here is cross-sectional.** The years-married lines compare different couples at different durations
rather than following the same couples, so couples who split early drop out of the later years. The looks, SES
and height panels compare different men at the same moment, and say nothing about what would happen if one man's
looks, income or height changed.

**Self-report.** Partner counts, sex frequency, height and paying for sex are all self-reported. Men report about
2.4 times as many opposite-sex partners as women do in the GSS, which cannot be literally true, so the levels
carry a reporting bias. Comparisons *within* men (by looks, rung or height) are less exposed to it, as long as the
bias doesn't itself vary by looks, rung or height.

**Looks is one stranger's rating.** The GSS interviewer rates attractiveness after an hour-long interview, only
in 2016, 2018 and 2022. Only 19 men got a 1, 60 a 2 and 66 a 5, so those bars have wide intervals.

**Height in the paid-sex profile rests on 20 buyers** (GSS asked height only in 2022). Read it as a curiosity.
The height panel in the first chart uses NSFG instead, with about 2,200 young men.

**The NSFG height panel is narrow by design.** It follows NuancePill's sample: heterosexual non-Hispanic white
men aged 18-29. Older men, other groups, and outcomes beyond past-year sexlessness and virginity aren't covered.

**Britain vs the US.** The years-married and wanting-more charts use Natsal-3 (Britain, 2010-12), because it is the
only large probability survey that asks both how often people have sex, as a count, and whether they want more.
Its achieved frequencies are close to the GSS's, but it is still a different country and a decade old.

**"Wanting more" is a direction, not an amount.** Natsal asks whether people would like sex more or less often,
not how much more. The desired-frequency fit in the wanting-more chart caps "a bit more" at twice the achieved
count. The cap moves the levels in panel A, but not the gap between the sexes.

**Partner counts are a skewed, self-reported distribution.** The median and percentiles use raw answers; means and
shares cap answers at 300. That keeps plausible high-volume men (athletes, musicians) and trims only a handful of
implausible reports (GSS allows 989; one Natsal man reports 3,300): 12 GSS men aged 40-60 answer above 300. Year-0
married estimates rest on about 40 people per sex.

**The porn and satisfaction charts are Aella's data, redrawn.** We don't have her microdata. Values were read
off her published charts by pixel measurement, to within about 0.2 points. Her relationships survey is a
convenience sample, mostly her own followers, who skew liberal and sexually open, so treat its levels as
indicative. Its patterns (sex falling with relationship length, porn rising) agree with the probability
surveys. Her sex line is per respondent, not per couple.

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

### `sexfreq_model.py`

```python
"""Regression helpers for the sex-frequency charts: weighted quintiles and regression-adjusted cell means.

adjusted_means fits one weighted least-squares model per call,
    y ~ cell dummies (group x quintile, no intercept) + controls
with HC1 sandwich SEs, and reports each cell's mean standardized to the controls of the whole sample passed in
(every person's controls, with the cell switched on), so all cells are compared at the same education, income, age
and survey-year mix. Being linear, that standardized mean is b_cell + mean(controls) @ b_controls, and its SE comes
straight from the coefficient covariance.
"""
import numpy as np
import pandas as pd


def wls_robust(y, X, w):
    """WLS with HC1 sandwich covariance. Returns coef, cov."""
    sw = np.sqrt(w)
    Xw, yw = X * sw[:, None], y * sw
    XtX_inv = np.linalg.pinv(Xw.T @ Xw)
    b = XtX_inv @ Xw.T @ yw
    e = yw - Xw @ b
    meat = (Xw * e[:, None]).T @ (Xw * e[:, None])
    n, k = X.shape
    return b, XtX_inv @ meat @ XtX_inv * n / (n - k)


def weighted_quintile(x, w):
    """Weighted quintile 1..5 of x; tied values share the quintile of their tie group's weighted midpoint."""
    x, w = pd.Series(x), pd.Series(w, index=x.index)
    order = x.sort_values().index
    cw = w[order].cumsum() / w.sum()
    mid = cw - w[order] / w.sum() / 2
    tie_mid = mid.groupby(x[order]).transform("mean")
    return np.clip((tie_mid * 5).astype(int) + 1, 1, 5).reindex(x.index)


def dummies(s, prefix, drop_first=True):
    return pd.get_dummies(s.astype("category"), prefix=prefix, drop_first=drop_first, dtype=float)


def adjusted_means(d, y, cell, controls):
    """Regression-adjusted mean of y for each value of `cell`, standardized to d's control mix.

    controls: DataFrame of control columns (already dummied), indexed like d.
    Returns a DataFrame indexed by cell value: adj, se, lo, hi (95%), raw (weighted), n.
    """
    C = dummies(d[cell], "c", drop_first=False)
    X = pd.concat([C, controls], axis=1)
    b, V = wls_robust(d[y].to_numpy(float), X.to_numpy(float), d.w.to_numpy(float))
    k = C.shape[1]
    cbar = controls.to_numpy(float).mean(axis=0)
    rows = {}
    for j, name in enumerate(C.columns):
        g = np.zeros(X.shape[1])
        g[j] = 1.0
        g[k:] = cbar
        m, se = g @ b, np.sqrt(g @ V @ g)
        lev = C[name] == 1
        rows[name[2:]] = dict(adj=m, se=se, lo=m - 1.96 * se, hi=m + 1.96 * se,
                              raw=np.average(d.loc[lev, y], weights=d.loc[lev, "w"]), n=int(lev.sum()))
    out = pd.DataFrame(rows).T
    out.attrs["coef"], out.attrs["cov"], out.attrs["cols"] = b, V, list(X.columns)
    return out


def contrast(res, a, b_):
    """Difference adj[a] - adj[b_] with its SE (cells are from one model, so use the joint covariance)."""
    cols, b, V = res.attrs["cols"], res.attrs["coef"], res.attrs["cov"]
    g = np.zeros(len(b))
    g[cols.index(f"c_{a}")], g[cols.index(f"c_{b_}")] = 1.0, -1.0
    return g @ b, np.sqrt(g @ V @ g)
```

### `master_post_data.py`

```python
"""Data for "The master post of sexual and relationship dynamics": every number behind the post's reworked charts.

    uv run --with pandas,pyarrow,numpy,scipy,statsmodels python notebooks/master_post/master_post_data.py

Writes small CSVs next to this script; `master_post_charts.py` draws them. Run from the repo root.

**Sources computed here.**

* **GSS 1972-2024 cumulative file** (`gss7224_r2.dta`), survey-weighted with `wtssps` (missing weight = 1).
  - *Looks* (`rlooks`, asked 2016, 2018 and 2022): the interviewer rates the respondent's physical attractiveness
    1-5 at the end of the interview. Single men (never married, divorced or separated) aged 20-60, mean lifetime
    female partners since 18 (`numwomen`, 0-989) *uncapped*, as in the post's original chart. The CSV also keeps
    each rating's median, largest answer, and mean without that largest answer.
  - *SES rungs*: own income (`conrinc`) and occupational prestige (`prestg10`), each ranked within survey year x
    sex and cut into thirds. "Bottom both" = bottom third on both; "bottom either" = bottom third on one; "high
    both" = top third on both; "high either" = top third on one (and not bottom on the other); the rest are
    "middle". Split by bachelor's degree or more (`degree` >= 3). Men 25-60, partners capped at 300.
  - *Paying for sex* (`evpaidsx`, men 25-60, 1991-2022): share who have ever paid, by own-income decile ranked
    within survey year; and standardised differences (buyers minus non-buyers, divided by the pooled SD) on
    degree, income and prestige rank, interviewer looks (raw and SES-adjusted: residual after regressing on age,
    age^2, income rank, prestige rank, degree and year), height (`rheight`, 2022 only), lifetime partners
    (capped at 300) and marital status.
  - *Partner distribution* (men 40-60, so counts are close to lifetime): weighted percentiles of `numwomen`
    (uncapped), the mean capped at 300, and men ranked by count and split into fifths, each fifth's share of all
    reported partners (capped at 300). The trait profile compares men in the middle of the distribution (40th-60th
    percentile, 4-10 partners) with the top 10% (40+): share with a bachelor's degree, top-third own income (within
    year), monthly church attendance (`attend`), currently married, ever divorced (`divorce`), interviewer looks
    4-5 (2016-22 only), an X-rated film in the past year (`xmovie`), ever cheated while married (`evstray`) and
    ever paid for sex (`evpaidsx`). Each rate uses the men who answered that question.
  - Intervals are percentile bootstraps of the weighted mean (800 draws; 600 for the standardised differences).

* **Natsal-3** (Britain 2010-12, `eul_natsal_2010_for_archive.dta`), weighted with `total_wt`.
  - *Years married*: reuses `sexfreq/natsal_sexfreq.parquet` (built by `sexfreq/sexfreq_data.py`): married
    respondents with a known year of marriage (`pp1ystrt`/`pp1ymar`). Occasions of sex in the last 4 weeks
    (`sex4wks`) and "would like sex more often" (`frequent` = much or a bit more) by years-married bin, each bin
    regression-adjusted to the same age mix (`sexfreq_model.adjusted_means`: WLS on bin dummies + age + age^2,
    HC1 intervals), so the lines show years married rather than ageing. Single men (not living with a partner,
    never married/divorced/separated/widowed) give the reference share wanting more.
  - *Desired frequency*: partnered (`partnerhh` = 1) men and women aged 25-40. Ideal monthly frequency is fitted
    per sex as an interval-censored lognormal from each person's achieved count plus the direction of their wish
    ("a bit more" capped at twice the achieved count; "much more" above that). The matching curves give, for an
    ideal of x a month, the share of women whose ideal is x or more and the share of men whose ideal is x or less.
  - *Pairing by desire* (`natsal_desire_pairing.csv`): the two fitted lognormals paired under a Gaussian copula on
    log desire with correlation rho: 1 = sorted rank-to-rank pairing (the optimal one-to-one assignment for any
    convex cost of the gap, by 1-D optimal transport), 0.21 = the partner correlation in desire measured in real
    mixed-sex couples (Kim, Muise et al. 2020, Social Psychological and Personality Science, 366 couples), 0 =
    random, -1 = worst. With one man per woman the median his/hers ratio is the same under every pairing; pairing
    only changes the spread around it. Reported: typical gap (exp of mean |log ratio|), mean absolute gap per month,
    shares where he wants 2x+, she wants more, or his/hers is 0.8-1.2x (about matched), or they are within 2x, 2-3x or 3x+ apart either way. Monte Carlo, 2 million couples.

* **Who has the most sex** (GSS 1989-2022, ages 25-60): the "more than 3 times a week" band of `sexfreq` (about
  7% of adults; GSS can't separate a finer top 3-5%) against the "about once a week" band, which holds the median.
  By sex: mean height (`rheight`, 2022 only), interviewer looks (`rlooks`, 2016-22), share with a bachelor's
  degree, share currently married, own-income and occupational-prestige percentile (within year and sex),
  lifetime opposite-sex partners (capped at 300) and partners in the last year (`partners`; the 5-10, 11-20 and
  21-100 bands scored 7.5, 15.5 and 60.5; "1+, number unknown" dropped). The top band averages 36.5 years old
  against 41 for the median band, so every comparison is regression-adjusted to the same age mix (WLS on band +
  age + age^2, `sexfreq_model.adjusted_means`, HC1 95% intervals); the CSV keeps the raw means too.

* **Who has the most sex, men by segment**: the same comparison for men only in three segments: all men 25-60,
  BA+ men 25-60, and single (never married, divorced or separated) BA+ men 20-35, the "on the market" college
  sample of the Chadopoly post. Each segment uses its own median band (once a week for the first two, two or three
  times a month for single BA+ men) and is age-adjusted within itself. Points resting on fewer than 20 top-band
  men are not drawn.

* **Cheating** (GSS `evstray`, ever had sex with someone other than one's spouse while married; undated, so every
  cut is an association). Men's outside partners last year: currently married men 25-60, `partners` (scored as
  above) minus one for the spouse; share of men with any, share with exactly one, and how the outside partners are
  spread across them. Ever divorced (currently divorced or separated, or married with a prior divorce) among
  ever-married people 25-70 who cheated vs did not. Ever cheated by age band within birth cohorts (1930-44,
  1945-59, 1960-74, 1975-89) and within own-income thirds (ranked within year), ever-married men 25-64; cells
  under 60 men are dropped. `evstray` is "ever", so it also rises with years of marriage. Mate switching:
  among remarried people after a divorce, whether the current spouse has a bachelor's degree (`speduc` >= 16),
  cheaters vs not; and Natsal-3, for people whose last marriage ended, whether the current relationship began
  before it ended (years since first sex with the current partner vs years since the marriage stopped, against
  a 2011 fieldwork midpoint), overall and by whether unfaithfulness was cited (the checklist doesn't say whose).

* **Who the rich high-count men are** (the archetype chart): GSS 1989-2024, men 25-65 with a valid `numwomen`,
  marital status and, if ever married, a yes/no `evstray` (n about 10,400). High count = weighted 90th percentile of
  lifetime female partners (30+). Rich = top 10% of own income (`conrinc`), as a weighted percentile within survey
  year among these men, ties at mid-rank; the group with both is about 1% of men (n = 116). Archetypes: never
  married (`marital` = 5); cheater (ever married, `evstray` = 1); serial monogamist (faithful, ever divorced:
  currently divorced or `divorce` = 1); reformed rake (faithful, never divorced). A compares their mix with
  equally rich men below 30 partners; B with all men at 30+ regardless of income. 2010+ alone has only 36 such men,
  with the same pattern (cheaters 27% vs 14%, never married 6%, faithful never divorced 53%).

* **Orgasm by couple type** (the orgasm chart): not our microdata. Values are printed in Frederick, St. John, Garcia
  & Lloyd (2018), "Differences in orgasm frequency among gay, lesbian, bisexual, and heterosexual men and women in a
  U.S. national sample", Archives of Sexual Behavior 47, 273-288: an online sample (NBCNews.com / ELLE) of 52,588
  adults 18-65 in relationships, not a probability sample. Own orgasm frequency when sexually intimate in the past
  month (never / rarely / half the time / usually / always; Figure 1), and how often the respondent's partner
  orgasmed (results text). Unadjusted shares; the paper's regressions find age and relationship length matter
  little for women (betas .03-.08). Usually + always from the stacked figure can differ by 1 point from the text
  through rounding; the text values are labelled. Triangulation: Garcia, Lloyd, Wallen & Fisher (2014, J Sex Med
  11:2645-52; 6,151 US singles, mean % of the time they orgasm with a familiar partner: heterosexual women 61.6,
  lesbian women 74.7, gay men 84.7, heterosexual men 85.5), and Natsal-3 microdata: share with no orgasm or a long
  time to orgasm despite arousal for 3+ months in the past year (nolgorg3m), by sex of most recent partner (r1sex),
  weighted. Age/BMI correction for lesbian women: Natsal-3 logit of that outcome on a same-sex-partner dummy, raw
  and with age, age^2 and self-reported BMI (14-70) or obesity; the coefficient barely moves (-0.55 to -0.57) and
  BMI has no effect for women (it does for men). Frederick has no BMI; its lesbian women are older (36.5 vs 33.8),
  and older women orgasm slightly more there, so an age correction would lower their 86% slightly, if anything.

* **What drives women's orgasm trouble** (the drivers chart): Natsal-3 women sexually active in the past year.
  Outcome: no orgasm or a long time to orgasm despite arousal for 3+ months in the past year (nolgorg3m). A: one
  weighted logit with all factors together (partner-fit items sfrlikes2, sfrpdf2, sfrint2, sfrem2; health condition
  affecting sex, hafsex; depression = diagnosed (medwchd3) or on antidepressants (drgdep); diabetes medication;
  non-volitional sex (viosuc2); relationship happiness; living together; age and age^2), among sexually active women
  answering the partner items (in a relationship). BMI is left out of A on purpose: the problem items are asked only of
  people who had sex in the past year, heavier women with problems more often stop having sex (so the heavier women
  left are selected), and BMI's other costs run through health and depression, which are in the model. B: ALL women
  25-64 by WHO BMI class, counting those with no sex: no sex in the past year, orgasm trouble among the sexually active,
  "no sex or orgasm trouble", depression; obese-vs-not odds ratios adjusted for age and age^2.

* **How long sex lasts** (the duration chart): published values. A: Blair & Pukall (2014) Figure 4, average
  encounter length by relationship type, digitised from the printed bars. B: point and range estimates, minutes:
  Waldinger et al. (2005) stopwatch IELT median; Richters et al. (2006), the IPG female sexuality survey, Miller &
  Byers (2004), Nagao et al. (2014) and Cohen & Byers (2014) as reported in Blair & Pukall's literature review;
  Blair & Pukall medians are the duration band holding each group's 50th percentile.

* **Concentration** (the two-panel concentration chart): men are ranked by lifetime partners (GSS men 40-60,
  capped at 300) and everyone by occasions of sex in the last 4 weeks (Natsal-3, all respondents 16-74 with a
  valid count, men and women together); each top group's share of the summed volume, its mean, and the overall
  median. Every person's own report counts, so a couple's sex is counted once for each partner.

* **NSFG 2011-13, 2013-15, 2015-17 male files** (CDC public-use, `nsfg_2011_2017/`), pooled with each cycle's
  final weight divided by 3. Heterosexual (`ORIENT`/`ORIENT_A`/`ORIENT_B` = 1) non-Hispanic white (`HISPRACE2` = 2)
  men aged 18-29 with a self-reported height (`INCHES`): share with no opposite-sex partner in the past 12 months
  (`PARTS1YR` = 0, which includes virgins) and share who never had intercourse (`HADSEX` = 2), by height in
  inches (65 and under, 76 and over pooled). Replicates NuancePill, "The Bumble height filter graph and height's
  effect on male celibacy" (https://nuancepill.substack.com/p/the-bumble-height-filter-graph-and-heights-effect-on-male-celibacy),
  whose idea and sample definition this follows; our n is 2,191 against their 2,623 (they likely used a looser
  orientation filter), and the pattern is the same: flat across heights.

**Sources digitised, not recomputed** (we do not have the microdata; values read off the author's published
charts by pixel measurement against their axis gridlines, accurate to about +/-0.2 points):

* **Sex and porn by relationship length, and sex-life satisfaction**: Aella, "Monogamous men in long-term
  relationships aren't doin too hot" (Knowingless, 14 Mar 2023,
  https://aella.substack.com/p/monogamous-men-in-long-term-relationships). Her relationships survey (~25,000
  respondents, mostly her own followers). Monthly sex and porn occasions by relationship length in years; and
  agreement with "I'm satisfied with my sex life" (-3 to +3) for straight, non-poly men in relationships of
  12+ years (n = 3,720).
"""
import re
import sys
from pathlib import Path

import numpy as np
import pandas as pd
import statsmodels.api as sm
from scipy.optimize import minimize
from scipy.stats import norm

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
GSS = DATA / "gss7224_r2.dta"
CAP = 300          # partner counts above this are set to it (GSS allows 989, Natsal has a 3,300)
NAT = DATA / "NATSAL" / "UKDA-7799-stata" / "stata" / "stata11" / "eul_natsal_2010_for_archive.dta"


def wmean(x, w):
    x = np.asarray(x, float); w = np.asarray(w, float)
    return float((x * w).sum() / w.sum())


def boot_ci(x, w, n=800, seed=0):
    x = np.asarray(x, float); w = np.asarray(w, float)
    rng = np.random.default_rng(seed)
    out = [wmean(x[i], w[i]) for i in (rng.integers(0, len(x), len(x)) for _ in range(n))]
    return tuple(np.percentile(out, [2.5, 97.5]))


def read_gss(cols):
    return pd.concat(list(pd.read_stata(GSS, columns=cols, convert_categoricals=False, chunksize=20000)),
                     ignore_index=True)


# ---------------------------------------------------------------- GSS: looks and SES (men 25-60)
g = read_gss(["year", "age", "sex", "numwomen", "rlooks", "conrinc", "prestg10", "degree", "wtssps"])
g = g[g.age.between(25, 60) & g.sex.isin([1, 2])].copy()
g["w"] = g.wtssps.fillna(1.0)
g["inc_pct"] = g.groupby(["year", "sex"]).conrinc.rank(pct=True) * 100
g["pres_pct"] = g.groupby(["year", "sex"]).prestg10.rank(pct=True) * 100
men = g[g.sex.eq(1) & g.numwomen.between(0, 989)].copy()
men["bc"] = men.numwomen.clip(upper=CAP)

# single men (never married, divorced, separated) 20-60, UNCAPPED partner counts, as in the post's original chart
lk = read_gss(["year", "age", "sex", "numwomen", "rlooks", "marital", "wtssps"])
lk = lk[lk.sex.eq(1) & lk.age.between(20, 60) & lk.marital.isin([3, 4, 5]) & lk.rlooks.between(1, 5)
        & lk.numwomen.between(0, 989)].copy()
lk["w"] = lk.wtssps.fillna(1.0)
LOOKS_LAB = {1: "1 (lowest)", 2: "2", 3: "3", 4: "4", 5: "5 (highest)"}
rows = []
for k, lab in LOOKS_LAB.items():
    s_ = lk[lk.rlooks == k]
    lo, hi = boot_ci(s_.numwomen, s_.w)
    top = s_.numwomen.idxmax()
    rows.append({"looks": lab, "code": k, "n": len(s_), "mean_partners": wmean(s_.numwomen, s_.w), "lo": lo, "hi": hi,
                 "median": float(s_.numwomen.median()), "largest_answer": float(s_.numwomen.max()),
                 "mean_without_largest": wmean(s_.numwomen.drop(top), s_.w.drop(top))})
LOOKS = pd.DataFrame(rows)
LOOKS.to_csv(HERE / "looks_partners.csv", index=False)
print("looks:\n", LOOKS.round(2).to_string(index=False))

bk = men[men.inc_pct.notna() & men.pres_pct.notna() & men.degree.between(0, 4)].copy()
bk["college"] = bk.degree.ge(3)
lo_i, hi_i = bk.inc_pct.lt(100 / 3), bk.inc_pct.gt(200 / 3)
lo_p, hi_p = bk.pres_pct.lt(100 / 3), bk.pres_pct.gt(200 / 3)
RUNGS = ["bottom both", "bottom either", "middle", "high either", "high both"]
bk["rung"] = np.select([lo_i & lo_p, hi_i & hi_p, lo_i | lo_p, hi_i | hi_p], [RUNGS[0], RUNGS[4], RUNGS[1], RUNGS[3]],
                       default="middle")
rows = []
for coll in (True, False):
    for r in RUNGS:
        s = bk[(bk.college == coll) & (bk.rung == r)]
        lo, hi = boot_ci(s.bc, s.w)
        rows.append({"college": coll, "rung": r, "n": len(s), "mean_partners": wmean(s.bc, s.w), "lo": lo, "hi": hi})
SES = pd.DataFrame(rows)
SES.to_csv(HERE / "ses_partners.csv", index=False)
print("SES rungs (men):\n", SES.round(2).to_string(index=False))

# ---------------------------------------------------------------- GSS: paying for sex (men 25-60)
p = read_gss(["year", "age", "sex", "evpaidsx", "rlooks", "rheight", "numwomen", "degree", "conrinc", "prestg10",
              "marital", "wtssps"])
p = p[p.sex.eq(1) & p.age.between(25, 60) & p.evpaidsx.isin([1, 2])].copy()
p["w"] = p.wtssps.fillna(1.0)
p["paid"] = p.evpaidsx.eq(1)
p["inc_pct"] = p.groupby("year").conrinc.rank(pct=True) * 100
p["pres_pct"] = p.groupby("year").prestg10.rank(pct=True) * 100
p["ba"] = p.degree.where(p.degree.between(0, 4)).ge(3)
p.loc[~p.degree.between(0, 4), "ba"] = np.nan
p["bc_cap"] = p.numwomen.where(p.numwomen.between(0, 989)).clip(upper=CAP)
mar = p.marital.where(p.marital.between(1, 5))
p["evermar"] = mar.ne(5).where(mar.notna())
p["curmar"] = mar.eq(1).where(mar.notna())
p["looks"] = p.rlooks.where(p.rlooks.between(1, 5))
p["height"] = p.rheight.where(p.rheight.between(48, 90))
PAID_SHARE = wmean(p.paid, p.w)

lkp = p[p.looks.notna() & p.inc_pct.notna() & p.pres_pct.notna() & p.ba.notna()].copy()
X = np.column_stack([np.ones(len(lkp)), (lkp.age - 42) / 10, ((lkp.age - 42) / 10) ** 2, lkp.inc_pct / 100,
                     lkp.pres_pct / 100, lkp.ba.astype(float), (lkp.year - 2019) / 10])
lkp["looks_resid"] = lkp.looks - sm.WLS(lkp.looks.astype(float), X, weights=lkp.w).fit().predict(X)

MEASURES = [("Lifetime partners", "bc_cap"), ("Height", "height"), ("Looks, SES-adjusted", "looks_resid"),
            ("Looks (interviewer)", "looks"), ("Income rank", "inc_pct"), ("Prestige rank", "pres_pct"),
            ("Has a BA+", "ba"), ("Ever married", "evermar"), ("Currently married", "curmar")]
rows = []
for lab, col in MEASURES:
    src = lkp if col == "looks_resid" else p
    d = src[src[col].notna()]
    a, b = d[d.paid], d[~d.paid]
    pooled = np.sqrt((np.var(a[col].astype(float)) + np.var(b[col].astype(float))) / 2)
    diff = wmean(a[col], a.w) - wmean(b[col], b.w)
    rng = np.random.default_rng(0); boots = []
    for _ in range(600):
        ia, ib = rng.integers(0, len(a), len(a)), rng.integers(0, len(b), len(b))
        boots.append(wmean(a[col].iloc[ia], a.w.iloc[ia]) - wmean(b[col].iloc[ib], b.w.iloc[ib]))
    lo, hi = np.percentile(boots, [2.5, 97.5])
    rows.append({"measure": lab, "buyers": wmean(a[col], a.w), "non_buyers": wmean(b[col], b.w), "d": diff / pooled,
                 "d_lo": lo / pooled, "d_hi": hi / pooled, "n_buyers": len(a), "n_others": len(b)})
PAIDP = pd.DataFrame(rows)
PAIDP.to_csv(HERE / "paid_sex_profile.csv", index=False)
print(f"ever paid for sex: {PAID_SHARE:.1%} of men 25-60 (n = {len(p):,})")
print(PAIDP.round(2).to_string(index=False))

bcp = p[p.bc_cap.notna()]
rows = []
for lab, mask in [("has paid for sex", bcp.paid), ("has not", ~bcp.paid)]:
    d = bcp[mask]
    lo, hi = boot_ci(d.bc_cap, d.w)
    raw = d.numwomen.where(d.numwomen.between(0, 989))
    o = np.argsort(raw.to_numpy()); x_, w_ = raw.to_numpy()[o], d.w.to_numpy()[o]
    rows.append({"group": lab, "n": len(d), "mean_capped": wmean(d.bc_cap, d.w), "lo": lo, "hi": hi,
                 "median": float(np.interp(0.5, (np.cumsum(w_) - 0.5 * w_) / w_.sum(), x_)),
                 "mean_uncapped": wmean(raw, d.w)})
pd.DataFrame(rows).to_csv(HERE / "paid_sex_partners.csv", index=False)
print(pd.DataFrame(rows).round(1).to_string(index=False))

inc = p[p.inc_pct.notna()].copy()
inc["dec"] = np.minimum((inc.inc_pct // 10).astype(int), 9) + 1
rows = []
for d_ in range(1, 11):
    s = inc[inc.dec == d_]
    lo, hi = boot_ci(s.paid, s.w)
    rows.append({"decile": d_, "share_paid": wmean(s.paid, s.w), "lo": lo, "hi": hi, "n": len(s)})
rows.append({"decile": 0, "share_paid": PAID_SHARE, "lo": np.nan, "hi": np.nan, "n": len(p)})   # 0 = all men
pd.DataFrame(rows).to_csv(HERE / "paid_sex_by_income.csv", index=False)

# ---------------------------------------------------------------- Natsal: by years married (reuses sexfreq/)
sys.path.insert(0, str(HERE.parent / "sexfreq"))
from sexfreq_model import adjusted_means  # noqa: E402

NATSAL_BINS = [-1, 0, 1, 2, 3, 4, 6, 9, 14, 19, 29, 80]
NATSAL_X = [0, 1, 2, 3, 4, 5.5, 8, 12, 17, 24.5, 35]
ns_ = pd.read_parquet(HERE.parent / "sexfreq" / "natsal_sexfreq.parquet")
mar = ns_[ns_.dur.notna()].copy()


def by_years_married(d, y):
    d = d.copy()
    d["db"] = pd.cut(d.dur, NATSAL_BINS, labels=False)
    ctrl = pd.DataFrame({"a": d.age - 40, "a2": (d.age - 40) ** 2 / 100}, index=d.index)
    r = adjusted_means(d, y, "db", ctrl)
    r.index = r.index.astype(int)
    r = pd.DataFrame(r.to_dict()).sort_index()
    r["years_married"] = [NATSAL_X[i] for i in r.index]
    return r


rows = []
for f, sx in [(0, "men"), (1, "women")]:
    d = mar[mar.female == f].assign(pm=lambda x: x.sex4wks)
    rows.append(by_years_married(d[d.pm.notna()], "pm").assign(sex=sx, outcome="sex_per_month"))
    d = mar[(mar.female == f) & mar.frequent.notna()].assign(more=lambda x: (x.frequent <= 2).astype(float))
    rows.append(by_years_married(d, "more").assign(sex=sx, outcome="want_more"))
single = ns_[(ns_.female == 0) & (ns_.partnerhh == 0) & ns_.marstat.isin([1, 4, 5, 6]) & ns_.frequent.notna()]
YM = pd.concat(rows)
YM = pd.concat([YM, pd.DataFrame([{"sex": "single men", "outcome": "want_more",
                                    "adj": np.average(single.frequent <= 2, weights=single.w), "n": len(single)}])])
YM.to_csv(HERE / "natsal_years_married.csv", index=False)
print(f"Natsal married with a known marriage year: n = {len(mar):,}")
print(YM[["sex", "outcome", "years_married", "adj", "lo", "hi", "n"]].round(2).to_string(index=False))

# ---------------------------------------------------------------- Natsal: desired frequency (partnered 25-40)
nat = pd.read_stata(NAT, columns=["rsex", "dage", "sex4wks", "frequent", "total_wt", "partnerhh"],
                    convert_categoricals=False)
nat = nat[(nat.sex4wks < 900) & nat.frequent.between(1, 5) & (nat.total_wt > 0)].copy()
nat["male"] = nat.rsex.eq(1); nat["w"] = nat.total_wt; nat["A"] = nat.sex4wks.astype(float)
nb = nat[nat.dage.between(25, 40) & nat.partnerhh.eq(1)]
WANT_ALL = {sx: wmean(nb[nb.male == (sx == "men")].frequent.le(2), nb[nb.male == (sx == "men")].w)
            for sx in ("men", "women")}


def fit_desired(s, k=2.0):
    A = np.clip(s.A.to_numpy(float), 0.25, None); w = s.w.to_numpy(); f = s.frequent.to_numpy()
    lo = np.where(f == 1, k * A, np.where(f == 2, A, np.where(f == 3, A * 0.999, np.where(f == 4, A / 2, 1e-6))))
    hi = np.where(f == 1, np.inf, np.where(f == 2, k * A, np.where(f == 3, A * 1.001, np.where(f == 4, A, A / 2))))

    def nll(par):
        mu, ls = par[0], np.exp(par[1])
        pr = norm.cdf((np.log(hi) - mu) / ls) - norm.cdf((np.log(lo) - mu) / ls)
        return -float((w * np.log(np.clip(pr, 1e-12, None))).sum())

    r = minimize(nll, [1.5, 0.0], method="Nelder-Mead", options=dict(maxiter=9000, xatol=1e-7, fatol=1e-7))
    return float(r.x[0]), float(np.exp(r.x[1]))


FIT = {sx: fit_desired(nb[nb.male == (sx == "men")]) for sx in ("men", "women")}
xs = np.round(np.arange(1, 30.01, 0.25), 2)
(mu_m, sg_m), (mu_w, sg_w) = FIT["men"], FIT["women"]
MATCH = pd.DataFrame({
    "per_month": xs,
    "women_want_at_least": norm.sf((np.log(xs) - mu_w) / sg_w),    # he wants x: women who want x or more
    "men_want_at_most": norm.cdf((np.log(xs) - mu_m) / sg_m),      # she wants x: men who want x or less
})
MATCH.to_csv(HERE / "natsal_desire_matching.csv", index=False)
print({sx: f"median wanted {np.exp(mu):.1f}/mo" for sx, (mu, sg) in FIT.items()}, WANT_ALL)
print(MATCH[MATCH.per_month.isin([2, 4.25, 4.5, 8.75, 13, 17.25, 30])].round(3).to_string(index=False))

# ---------------------------------------------------------------- Pairing men and women by desired frequency
# Pair the two fitted ideal-frequency distributions under different couplings: a Gaussian copula on log desire with
# correlation rho. rho = 1 is the sorted (rank-to-rank) pairing, the optimal one-to-one assignment for any convex cost
# of the gap (1-D optimal transport); rho = 0 is random pairing; rho = -1 the worst. rho = 0.21 is the partner
# correlation in desire in Kim, Muise et al. (2020, SPPS 12(4), 366 mixed-sex couples), an upper bound for sorting at
# pairing (intact, fairly satisfied couples who may also have converged). Monte Carlo, 2 million couples, seed 0.
rng = np.random.default_rng(0); z1, z2 = rng.standard_normal(2_000_000), rng.standard_normal(2_000_000)
PAIR = []
for rho, lab in [(1.0, "sorted (optimal)"), (0.21, "real couples (r = .21)"), (0.0, "random"),
                 (-1.0, "reverse sorted (worst)")]:
    Mx = np.exp(mu_m + sg_m * z1); Wx = np.exp(mu_w + sg_w * (rho * z1 + np.sqrt(max(0.0, 1 - rho ** 2)) * z2))
    L = np.log(Mx / Wx)
    PAIR.append(dict(pairing=lab, rho=rho, median_ratio=float(np.exp(np.median(L))),
                     typical_gap_x=float(np.exp(np.abs(L).mean())), mean_abs_gap_per_month=float(np.abs(Mx - Wx).mean()),
                     share_he_2x=float((L >= np.log(2)).mean()), share_she_more=float((L < 0).mean()),
                     share_3x_apart=float((np.abs(L) >= np.log(3)).mean()),
                     share_within_2x=float((np.abs(L) < np.log(2)).mean()),
                     share_08_12=float(((L >= np.log(0.8)) & (L <= np.log(1.2))).mean()),
                     share_2_to_3x=float(((np.abs(L) >= np.log(2)) & (np.abs(L) < np.log(3))).mean()),
                     sd_log_ratio=float(np.sqrt(sg_m ** 2 + sg_w ** 2 - 2 * rho * sg_m * sg_w)),
                     mu_m=mu_m, sg_m=sg_m, mu_w=mu_w, sg_w=sg_w))
PAIR = pd.DataFrame(PAIR)
PAIR.to_csv(HERE / "natsal_desire_pairing.csv", index=False)
print(PAIR.round(3).to_string(index=False))

# ---------------------------------------------------------------- GSS: men's lifetime partner distribution (40-60)
bcg = read_gss(["year", "age", "sex", "numwomen", "marital", "divorce", "degree", "conrinc", "evpaidsx", "xmovie",
                "evstray", "attend", "rlooks", "wtssps"])
bcg = bcg[bcg.sex.eq(1) & bcg.age.between(40, 60) & bcg.numwomen.between(0, 989)].copy()
bcg["w"] = bcg.wtssps.fillna(1.0)
bcg["inc"] = bcg.groupby("year").conrinc.rank(pct=True)


def wq(x, w, q):
    o = np.argsort(np.asarray(x, float)); x_, w_ = np.asarray(x, float)[o], np.asarray(w, float)[o]
    return float(np.interp(q, (np.cumsum(w_) - 0.5 * w_) / w_.sum(), x_))


PCTS = [10, 20, 30, 40, 50, 60, 70, 80, 90, 95]
dist = [{"stat": f"p{q}", "value": wq(bcg.numwomen, bcg.w, q / 100)} for q in PCTS]
dist.append({"stat": "mean_capped", "value": wmean(bcg.numwomen.clip(upper=CAP), bcg.w)})
dist.append({"stat": "share_below_mean", "value": wmean(bcg.numwomen < wmean(bcg.numwomen.clip(upper=CAP), bcg.w), bcg.w)})
# fifths of men ranked by count (ties split by position), and each fifth's share of all partners (capped at CAP)
o = bcg.sort_values("numwomen")
cum = (np.cumsum(o.w) - 0.5 * o.w) / o.w.sum()
o["fifth"] = np.minimum((cum * 5).astype(int), 4) + 1
tot = (o.numwomen.clip(upper=CAP) * o.w).sum()
for q, d in o.groupby("fifth"):
    dist.append({"stat": f"fifth{q}_share", "value": float((d.numwomen.clip(upper=CAP) * d.w).sum() / tot)})
    dist.append({"stat": f"fifth{q}_mean", "value": wmean(d.numwomen.clip(upper=CAP), d.w)})
DIST = pd.DataFrame(dist)
DIST.to_csv(HERE / "bodycount_distribution.csv", index=False)
print(f"men 40-60 with a partner count: n = {len(bcg):,}")
print(DIST.round(2).to_string(index=False))

# who the top-decile men are: trait rates among median men (40th-60th percentile of partners) vs the top 10%
P40, P60, P90 = (wq(bcg.numwomen, bcg.w, q) for q in (.4, .6, .9))
mid, top = bcg[bcg.numwomen.between(P40, P60)], bcg[bcg.numwomen >= P90]
TRAITS = [
    ("Bachelor's degree+", "status", lambda d: d.degree.ge(3).where(d.degree.between(0, 4))),
    ("Income top third", "status", lambda d: (d.inc > 2 / 3).where(d.inc.notna())),
    ("Attends church monthly+", "status", lambda d: d.attend.ge(4).where(d.attend.between(0, 8))),
    ("Currently married", "history", lambda d: d.marital.eq(1).where(d.marital.between(1, 5))),
    ("Ever divorced", "history", lambda d: (d.divorce.eq(1) | d.marital.eq(3)).where(d.divorce.isin([1, 2]) | d.marital.eq(3))),
    ("Looks rated 4-5 of 5", "status", lambda d: d.rlooks.ge(4).where(d.rlooks.between(1, 5))),
    ("Saw X-rated film, past yr", "appetite", lambda d: d.xmovie.eq(1).where(d.xmovie.isin([1, 2]))),
    ("Cheated while married", "appetite", lambda d: d.evstray.eq(1).where(d.evstray.isin([1, 2]))),
    ("Ever paid for sex", "appetite", lambda d: d.evpaidsx.eq(1).where(d.evpaidsx.isin([1, 2]))),
]
rows = []
for lab, fam, f in TRAITS:
    r = {"trait": lab, "family": fam}
    for grp, d in [("median_men", mid), ("top_decile", top)]:
        v = f(d); m_ = v.notna()
        r[grp] = wmean(v[m_].astype(float), d.w[m_]); r[f"n_{grp}"] = int(m_.sum())
    r["ratio"] = r["top_decile"] / r["median_men"]
    rows.append(r)
CUT = pd.DataFrame(rows)
print(f"median band {P40:.0f}-{P60:.0f} partners (n = {len(mid):,}), top decile {P90:.0f}+ (n = {len(top):,})")
print(CUT.round(2).to_string(index=False))
CUT.to_csv(HERE / "bodycount_crosscuts.csv", index=False)
print(CUT.round(1).to_string(index=False))

# ---------------------------------------------------------------- concentration: partners (GSS) and sex (Natsal)
def concentration(x, w, tops):
    """Share of all volume held by the top p of people, their mean, and the overall median."""
    x = np.asarray(x, float); w = np.asarray(w, float)
    o = np.argsort(-x); xs, ws = x[o], w[o]
    cw, vol = np.cumsum(ws) / ws.sum(), np.cumsum(xs * ws) / (xs * ws).sum()
    oo = np.argsort(x)
    med = float(np.interp(0.5, (np.cumsum(w[oo]) - 0.5 * w[oo]) / w.sum(), x[oo]))
    rows = []
    for p_ in tops:
        m_ = cw <= p_
        rows.append({"top": p_, "share_volume": float(np.interp(p_, cw, vol)), "mean_top": wmean(xs[m_], ws[m_]),
                     "threshold": float(xs[m_].min()), "median_all": med, "mean_all": wmean(x, w)})
    return rows


rows = [dict(r, measure="lifetime female partners", sample="GSS men 40-60", n=len(bcg))
        for r in concentration(bcg.numwomen.clip(upper=CAP), bcg.w, (0.05, 0.10))]
nall = pd.read_stata(NAT, columns=["sex4wks", "total_wt"], convert_categoricals=False)
nall = nall[(nall.sex4wks < 900) & (nall.total_wt > 0)]
rows += [dict(r, measure="sex in the last 4 weeks", sample="Natsal-3 everyone 16-74", n=len(nall))
         for r in concentration(nall.sex4wks, nall.total_wt, (0.03, 0.10))]
CONC = pd.DataFrame(rows)
CONC.to_csv(HERE / "concentration.csv", index=False)
print(CONC.round(3).to_string(index=False))

# ---------------------------------------------------------------- GSS: who has the most sex (25-60, 1989-2022)
fq = read_gss(["year", "age", "sex", "sexfreq", "rheight", "rlooks", "degree", "marital", "conrinc", "prestg10",
               "numwomen", "nummen", "partners", "wtssps"])
fq = fq[fq.age.between(25, 60) & fq.sexfreq.between(0, 6) & fq.sex.isin([1, 2])].copy()
fq["w"] = fq.wtssps.fillna(1.0)
fq["inc_pct"] = fq.groupby(["year", "sex"]).conrinc.rank(pct=True) * 100
fq["pres_pct"] = fq.groupby(["year", "sex"]).prestg10.rank(pct=True) * 100
lifetime = np.where(fq.sex.eq(1), fq.numwomen, fq.nummen)        # opposite-sex partners since 18
fq["lifetime"] = pd.Series(lifetime, index=fq.index).where(lambda x: x.between(0, 989)).clip(upper=CAP)
PART_MID = {0: 0, 1: 1, 2: 2, 3: 3, 4: 4, 5: 7.5, 6: 15.5, 7: 60.5}   # PARTNERS bands: 5-10, 11-20, 21-100
fq["last_year"] = fq.partners.map(PART_MID)
TOP_BAND, MID_BAND = 6, 4          # "more than 3 times a week" (~7%) vs "about once a week" (the median band)
FQ_TRAITS = [
    ("Height (inches)", "rheight", lambda d: d.rheight.where(d.rheight.between(48, 90)), "mean"),
    ("Looks rating (1-5)", "rlooks", lambda d: d.rlooks.where(d.rlooks.between(1, 5)), "mean"),
    ("Bachelor's degree+", "ba", lambda d: d.degree.ge(3).where(d.degree.between(0, 4)), "share"),
    ("Currently married", "married", lambda d: d.marital.eq(1).where(d.marital.between(1, 5)), "share"),
    ("Income percentile", "inc", lambda d: d.inc_pct, "mean"),
    ("Job prestige percentile", "pres", lambda d: d.pres_pct, "mean"),
    ("Lifetime partners", "life", lambda d: d.lifetime, "mean"),
    ("Partners in the last year", "ly", lambda d: d.last_year, "mean"),
]
rows = []
for sx_code, sx in [(1, "men"), (2, "women")]:
    base = fq[(fq.sex == sx_code) & fq.sexfreq.isin([MID_BAND, TOP_BAND])]
    for lab, key, f, kind in FQ_TRAITS:
        d = base.assign(y=f(base)).dropna(subset=["y"]).copy()
        d["y"] = d.y.astype(float)
        ctrl = pd.DataFrame({"a": d.age - 40, "a2": (d.age - 40) ** 2 / 100}, index=d.index)
        r = adjusted_means(d, "y", "sexfreq", ctrl)      # both bands set to the same age mix
        for band, grp in [(MID_BAND, "about once a week"), (TOP_BAND, "more than 3 times a week")]:
            rr = r.loc[str(float(band))] if str(float(band)) in r.index else r.loc[str(band)]
            rows.append({"sex": sx, "group": grp, "trait": lab, "key": key, "kind": kind, "value": float(rr.adj),
                         "lo": float(rr.lo), "hi": float(rr.hi), "raw": float(rr.raw), "n": int(rr.n)})
FREQ = pd.DataFrame(rows)
share_top = {sx: wmean(fq[fq.sex == c].sexfreq.eq(TOP_BAND), fq[fq.sex == c].w) for c, sx in [(1, "men"), (2, "women")]}
FREQ["top_band_share"] = FREQ.sex.map(share_top)
FREQ.to_csv(HERE / "sexfreq_top_vs_median.csv", index=False)
print(share_top)
print(FREQ.pivot_table(index="trait", columns=["sex", "group"], values="value").round(2).to_string())

# ---------------------------------------------------------------- same comparison, men: all vs BA+ vs single BA+
fm = read_gss(["year", "age", "sex", "sexfreq", "rheight", "rlooks", "degree", "marital", "conrinc", "prestg10",
               "numwomen", "partners", "wtssps"])
fm = fm[fm.sex.eq(1) & fm.sexfreq.between(0, 6)].copy()
fm["w"] = fm.wtssps.fillna(1.0)
fm["inc_pct"] = fm.groupby("year").conrinc.rank(pct=True) * 100
fm["pres_pct"] = fm.groupby("year").prestg10.rank(pct=True) * 100
fm["lifetime"] = fm.numwomen.where(fm.numwomen.between(0, 989)).clip(upper=CAP)
fm["last_year"] = fm.partners.map(PART_MID)
SEGMENTS = [("All men 25-60", fm.age.between(25, 60)),
            ("BA+ men 25-60", fm.age.between(25, 60) & fm.degree.ge(3)),
            ("Single BA+ men 20-35", fm.age.between(20, 35) & fm.degree.ge(3) & fm.marital.isin([3, 4, 5]))]
rows = []
for seg, mask in SEGMENTS:
    base = fm[mask]
    shares = base.groupby("sexfreq").w.sum() / base.w.sum()
    mid_band = int(shares.cumsum()[shares.cumsum() >= 0.5].index[0])          # each segment's own median band
    two = base[base.sexfreq.isin([mid_band, TOP_BAND])]
    for lab, key, f, kind in FQ_TRAITS:
        if key == "married" and seg.startswith("Single"):
            continue
        d = two.assign(y=f(two)).dropna(subset=["y"]).copy()
        d["y"] = d.y.astype(float)
        ctrl = pd.DataFrame({"a": d.age - 30, "a2": (d.age - 30) ** 2 / 100}, index=d.index)
        r = adjusted_means(d, "y", "sexfreq", ctrl)
        for band, grp in [(mid_band, "median band"), (TOP_BAND, "top band")]:
            key_ = next(k for k in r.index if float(k) == band)
            rr = r.loc[key_]
            rows.append({"segment": seg, "group": grp, "band": band, "band_share": float(shares.get(band, 0)),
                         "trait": lab, "kind": kind, "value": float(rr.adj), "lo": float(rr.lo), "hi": float(rr.hi),
                         "raw": float(rr.raw), "n": int(rr.n)})
SEG = pd.DataFrame(rows)
SEG.to_csv(HERE / "sexfreq_segments_men.csv", index=False)
print(SEG.pivot_table(index="trait", columns=["segment", "group"], values="value").round(2).to_string())
print(SEG.pivot_table(index="trait", columns=["segment", "group"], values="n").to_string())

# ---------------------------------------------------------------- cheating (GSS EVSTRAY, PARTNERS) and mate switching
ch = read_gss(["year", "age", "sex", "evstray", "marital", "divorce", "partners", "conrinc", "cohort", "speduc",
               "wtssps"])
ch["w"] = ch.wtssps.fillna(1.0)
# A (men): outside partners last year among currently married men 25-60 (partners last year minus the spouse)
mm = ch[ch.sex.eq(1) & ch.marital.eq(1) & ch.age.between(25, 60) & ch.partners.between(0, 7)].copy()
mm["outside"] = (mm.partners.map(PART_MID) - 1).clip(lower=0)
chs = mm[mm.outside > 0].sort_values("outside", ascending=False)
cw_ = np.cumsum(chs.w) / chs.w.sum(); vol_ = np.cumsum(chs.outside * chs.w) / (chs.outside * chs.w).sum()
one = chs.outside.eq(1)
OUT_ROWS = [{"stat": "share_married_men_with_outside_partner", "value": wmean(mm.outside > 0, mm.w), "n": len(mm)},
            {"stat": "share_cheaters_exactly_one", "value": wmean(one, chs.w), "n": len(chs)},
            {"stat": "partners_held_by_one_partner_cheaters", "value": float((one * chs.outside * chs.w).sum() /
                                                                             (chs.outside * chs.w).sum()), "n": len(chs)},
            {"stat": "partners_held_by_top20", "value": float(np.interp(0.20, cw_, vol_)), "n": len(chs)},
            {"stat": "partners_held_by_top10", "value": float(np.interp(0.10, cw_, vol_)), "n": len(chs)}]
# divorce link, both sexes (ever-married 25-70, as in the libido notebook's mate-switching tests)
em = ch[ch.evstray.isin([1, 2]) & ch.age.between(25, 70) & ch.marital.isin([1, 2, 3, 4])].copy()
em["stray"] = em.evstray.eq(1)
em["ever_div"] = em.marital.isin([3, 4]) | em.divorce.eq(1)
DIV_ROWS = []
for sx_code, sx in [(2, "women"), (1, "men")]:
    for st, grp in [(True, "cheated"), (False, "faithful")]:
        d = em[(em.sex == sx_code) & (em.stray == st)]
        lo, hi = boot_ci(d.ever_div, d.w)
        DIV_ROWS.append({"sex": sx, "group": grp, "ever_divorced": wmean(d.ever_div, d.w), "lo": lo, "hi": hi,
                         "n": len(d)})
pd.DataFrame(OUT_ROWS).to_csv(HERE / "cheating_outside_partners.csv", index=False)
pd.DataFrame(DIV_ROWS).to_csv(HERE / "cheating_divorce.csv", index=False)
print(pd.DataFrame(OUT_ROWS).round(3).to_string(index=False)); print(pd.DataFrame(DIV_ROWS).round(3).to_string(index=False))

# B, C (men): ever cheated by age band, within birth cohorts and within own-income thirds (ever-married men 25-64)
mn = ch[ch.sex.eq(1) & ch.evstray.isin([1, 2]) & ch.marital.isin([1, 2, 3, 4]) & ch.age.between(25, 64)].copy()
mn["stray"] = mn.evstray.eq(1).astype(float)
mn["ageband"] = pd.cut(mn.age, [24, 34, 44, 54, 64], labels=["25-34", "35-44", "45-54", "55-64"])
mn["coh"] = pd.cut(mn.cohort, [1929, 1944, 1959, 1974, 1989], labels=["born 1930-44", "born 1945-59",
                                                                        "born 1960-74", "born 1975-89"])
mn["inc3"] = pd.cut(mn.groupby("year").conrinc.rank(pct=True), [0, 1 / 3, 2 / 3, 1.0],
                    labels=["bottom third", "middle third", "top third"])
rows = []
for kind, col in [("cohort", "coh"), ("income", "inc3")]:
    for (grp, ab), d in mn.dropna(subset=[col]).groupby([col, "ageband"], observed=True):
        if len(d) < 60:
            continue
        lo, hi = boot_ci(d.stray, d.w)
        rows.append({"split": kind, "group": grp, "age_band": ab, "ever_cheated": wmean(d.stray, d.w), "lo": lo,
                     "hi": hi, "n": len(d)})
AGE_CH = pd.DataFrame(rows)
AGE_CH.to_csv(HERE / "cheating_by_age.csv", index=False)
print(AGE_CH.pivot_table(index=["split", "group"], columns="age_band", values="ever_cheated", observed=True).round(3))

# women's mate switching, C: the CURRENT husband of remarried women (and wives of remarried men) has a BA+
rm = em[em.marital.eq(1) & em.ever_div].copy()
rm["spba"] = rm.speduc.where(rm.speduc.between(0, 20)).ge(16).where(rm.speduc.between(0, 20))
rows = []
for sx_code, sx in [(2, "women"), (1, "men")]:
    for st, grp in [(True, "cheated"), (False, "faithful")]:
        d = rm[(rm.sex == sx_code) & (rm.stray == st) & rm.spba.notna()]
        lo, hi = boot_ci(d.spba.astype(float), d.w)
        rows.append({"sex": sx, "group": grp, "new_spouse_ba": wmean(d.spba.astype(float), d.w), "lo": lo, "hi": hi,
                     "n": len(d)})
TRADE = pd.DataFrame(rows)
TRADE.to_csv(HERE / "mate_switch_trading_up.csv", index=False)
print(TRADE.round(3).to_string(index=False))

# women's mate switching, B: Natsal -- the current relationship began before the last marriage ended
nlow = {c.lower(): c for c in pd.read_stata(NAT, chunksize=5).read(1).columns}
use = [nlow[c] for c in ["pp1why1", "pp1why7", "pp1ystop", "rafsmr", "dage", "rsex", "total_wt", "pp1ms", "pp1mar"]]
nb14 = pd.read_stata(NAT, columns=use, convert_categoricals=False)
nb14.columns = [c.lower() for c in nb14.columns]
nb14 = nb14[(nb14.total_wt > 0) & nb14.pp1why1.eq(0) & (nb14.pp1ms.eq(1) | nb14.pp1mar.eq(1))].copy()
nb14["yrs_since_stop"] = 2011.0 - nb14.pp1ystop.where(nb14.pp1ystop.between(1950, 2012))
nb14["yrs_since_start"] = nb14.dage - nb14.rafsmr.where(nb14.rafsmr.between(10, 80))
nb14 = nb14[nb14.yrs_since_stop.between(0, 30) & nb14.yrs_since_start.between(0, 30)]
nb14["overlap"] = (nb14.yrs_since_start - nb14.yrs_since_stop).gt(0).astype(float)
rows = []
for sx_code, sx in [(2, "women"), (1, "men")]:
    for lab, m_ in [("all ended marriages", nb14.rsex == sx_code),
                    ("ended by unfaithfulness", (nb14.rsex == sx_code) & nb14.pp1why7.eq(1)),
                    ("ended for other reasons", (nb14.rsex == sx_code) & nb14.pp1why7.ne(1))]:
        d = nb14[m_]
        lo, hi = boot_ci(d.overlap, d.total_wt)
        rows.append({"sex": sx, "subset": lab, "began_before_end": wmean(d.overlap, d.total_wt), "lo": lo, "hi": hi,
                     "n": len(d)})
OVL = pd.DataFrame(rows)
OVL.to_csv(HERE / "natsal_next_began_before_end.csv", index=False)
print(OVL.round(3).to_string(index=False))

# ---------------------------------------------------------------- NSFG 2011-17: height (replicating NuancePill)
NSFG = DATA / "nsfg_2011_2017"
NEED = ["AGE_R", "HISPRACE2", "HADSEX", "PARTS1YR", "ORIENT", "ORIENT_A", "ORIENT_B", "INCHES"]


RE_COL = re.compile(r"\s*_column\((\d+)\)\s+\w+\s+(\w+)\s+%(\d+)[a-z]")   # start, name, width


def read_nsfg(cycle):
    """Read the needed fixed-width columns of an NSFG male file using its Stata .dct layout."""
    spec = {}
    for line in (NSFG / f"{cycle}_MaleSetup.dct").read_text(errors="ignore").splitlines():
        m = RE_COL.match(line)
        if m:
            spec[m.group(2)] = (int(m.group(1)) - 1, int(m.group(1)) - 1 + int(m.group(3)))
    names = [c for c in NEED + [f"WGT{cycle}"] if c in spec]
    df = pd.read_fwf(NSFG / f"{cycle}_MaleData.dat", colspecs=[spec[c] for c in names], names=names, header=None)
    df["w"] = df.pop(f"WGT{cycle}") / 3            # three pooled cycles
    df["cycle"] = cycle
    return df


ns = pd.concat([read_nsfg(c) for c in ("2011_2013", "2013_2015", "2015_2017")], ignore_index=True)
orient = ns.ORIENT.fillna(ns.get("ORIENT_A")).fillna(ns.get("ORIENT_B"))
ns = ns[ns.AGE_R.between(18, 29) & ns.HISPRACE2.eq(2) & orient.eq(1) & ns.INCHES.between(48, 90)
        & ns.PARTS1YR.between(0, 50)].copy()
ns["sexless"] = ns.PARTS1YR.eq(0)
ns["virgin"] = ns.HADSEX.eq(2)
ns["hbin"] = ns.INCHES.clip(65, 76).astype(int)
HLAB = {65: "≤5'5", 66: "5'6", 67: "5'7", 68: "5'8", 69: "5'9", 70: "5'10", 71: "5'11", 72: "6'0", 73: "6'1",
        74: "6'2", 75: "6'3", 76: "≥6'4"}
rows = []
for h, lab in HLAB.items():
    s = ns[ns.hbin == h]
    r = {"inches": h, "height": lab, "n": len(s)}
    for col in ("sexless", "virgin"):
        lo, hi = boot_ci(s[col], s.w)
        r.update({f"pct_{col}": 100 * wmean(s[col], s.w), f"{col}_lo": 100 * lo, f"{col}_hi": 100 * hi})
    rows.append(r)
rows.append({"inches": 0, "height": "all", "n": len(ns), "pct_sexless": 100 * wmean(ns.sexless, ns.w),
             "pct_virgin": 100 * wmean(ns.virgin, ns.w)})
HT = pd.DataFrame(rows)
HT.to_csv(HERE / "nsfg_height_sexless.csv", index=False)
print(f"NSFG 2011-17 het. NH white men 18-29 with height: n = {len(ns):,}")
print(HT.round(1).to_string(index=False))

# ---------------------------------------------------------------- top-decile archetypes, rich men (GSS 1989+, men 25-65)
ar = read_gss(["year", "age", "sex", "numwomen", "marital", "evstray", "divorce", "conrinc", "wtssps"])
ar = ar[ar.sex.eq(1) & ar.year.ge(1989) & ar.age.between(25, 65) & ar.numwomen.between(0, 989)
        & ar.marital.between(1, 5)].copy()
ar["w"] = ar.wtssps.fillna(1.0); ar["nw"] = ar.numwomen.clip(upper=CAP)
ar["ip"] = np.nan  # weighted own-income percentile within year (share below + half of ties), men reporting income
for _, s_ in ar[ar.conrinc.gt(0)].groupby("year"):
    tot = s_.w.sum(); by = s_.groupby("conrinc").w.sum()
    ar.loc[s_.index, "ip"] = (s_.conrinc.map(by.cumsum().shift(fill_value=0) / tot) + s_.conrinc.map(by / tot) / 2)
ar_div = ar.marital.eq(3) | ar.divorce.eq(1)
ar["arch"] = np.select([ar.marital.eq(5), ar.evstray.eq(1), ar.evstray.eq(2) & ar_div, ar.evstray.eq(2) & ~ar_div],
                       ["never married", "cheater", "faithful, divorced", "faithful, never divorced"], default="")
ar = ar[ar.arch.ne("")]
AR_CUT = wq(ar.nw, ar.w, 0.9)
hi_bc, rich = ar.nw >= AR_CUT, ar.ip >= 0.9
GROUPS = {"rich_top": ar[hi_bc & rich], "rich_rest": ar[~hi_bc & rich], "all_top": ar[hi_bc]}
rows = []
for a in ["cheater", "never married", "faithful, divorced", "faithful, never divorced"]:
    r = dict(archetype=a, cutoff=AR_CUT, rich_top_share_of_men=GROUPS["rich_top"].w.sum() / ar.w.sum())
    for k, d_ in GROUPS.items():
        r[f"n_{k}"] = int(d_.arch.eq(a).sum())
        r[f"share_{k}"] = d_.w[d_.arch.eq(a)].sum() / d_.w.sum()
    rows.append(r)
AR = pd.DataFrame(rows)
AR.to_csv(HERE / "top_decile_archetypes.csv", index=False)
print(f"rich top-decile archetypes, GSS 1989+ men 25-65 (n = {len(ar):,}, cutoff {AR_CUT:.0f}+, "
      f"rich and high-count n = {len(GROUPS['rich_top'])})")
print(AR.round(3).to_string(index=False))

# ---------------------------------------------------------------- digitised external series
pd.DataFrame({
    "years_together": ["0-1", "1-2", "2-4", "4-6", "6-8", "8-10", "10-12", "12-14", "14-16", "16-22", "22+"],
    "sex_per_month": [12.15, 8.79, 6.89, 5.43, 4.75, 4.41, 4.41, 4.16, 4.32, 3.87, 4.16],
    "porn_per_month_men": [10.80, 11.71, 12.72, 13.84, 14.58, 13.60, 13.84, 13.76, 13.54, 13.34, 12.29],
    "porn_per_month_women": [3.56, 2.91, 3.24, 3.28, 2.57, 2.68, 2.24, 2.51, 2.68, 2.67, 1.69],
}).assign(source="Aella relationships survey, Knowingless 2023-03-14 (digitised)").to_csv(
    HERE / "aella_sex_porn_digitised.csv", index=False)

sat = np.array([13.74, 21.83, 17.95, 6.03, 13.88, 20.65, 6.12])
pd.DataFrame({"agreement": [-3, -2, -1, 0, 1, 2, 3], "pct": sat / sat.sum() * 100}).assign(
    source="Aella relationships survey, straight non-poly men 12+ yrs, n=3,720 (digitised)").to_csv(
    HERE / "aella_satisfaction_digitised.csv", index=False)
print("digitised CSVs written")

# Frederick, St. John, Garcia & Lloyd (2018, Arch Sex Behav 47:273-288), US online sample of 52,588 adults 18-65
# in relationships. Own orgasm frequency "when sexually intimate" in the past month (their Figure 1, printed values,
# % of each group), and the share saying their partner usually-always orgasmed (results text).
pd.DataFrame({
    "group": ["heterosexual women", "lesbian women", "gay men", "heterosexual men"],
    "n": [24102, 340, 452, 26032],
    "never": [8, 3, 2, 1], "rarely": [10, 3, 3, 1], "half": [17, 8, 6, 3], "usually": [32, 27, 23, 20],
    "always": [33, 59, 66, 75],
    "usually_always_text": [65, 86, 89, 95],
    "partner_usually_always": [95, 87, 89, 73],
}).assign(source="Frederick et al. 2018, Arch Sex Behav, Figure 1 and results").to_csv(
    HERE / "frederick_orgasm.csv", index=False)

# Orgasm triangulation and the age/BMI check on lesbian women (Natsal-3, UK probability sample 2010-12).
# Groups by sex of most recent partner (r1sex), outcome = no orgasm or a long time to orgasm despite arousal for 3+
# months in the last year (nolgorg3m). Logit of that on same-sex partner, then + age, age^2 and BMI (self-reported,
# 14-70) or obesity, to see whether women-with-women's advantage moves at straight women's age and BMI.
import statsmodels.formula.api as smf  # noqa: E402
no = pd.read_stata(NAT, columns=["rsex", "r1sex", "dage", "bodymass", "nolgorg3m", "total_wt"],
                   convert_categoricals=False)
no = no[no.nolgorg3m.isin([0, 1]) & no.r1sex.isin([1, 2])].copy()
no["bmi"] = no.bodymass.where(no.bodymass.between(14, 70))
no["obese"] = (no.bmi >= 30).astype(float).where(no.bmi.notna())
no["same"] = (no.rsex == no.r1sex).astype(int)
GLAB = {(2, 0): "heterosexual women", (2, 1): "lesbian women", (1, 1): "gay men", (1, 0): "heterosexual men"}
orows = []
for (s, same), g in no.groupby(["rsex", "same"]):
    gb = g[g.bmi.notna()]
    orows.append(dict(group=GLAB[(s, same)], n=len(g), orgasm_trouble=np.average(g.nolgorg3m, weights=g.total_wt),
                      mean_age=np.average(g.dage, weights=g.total_wt),
                      mean_bmi=np.average(gb.bmi, weights=gb.total_wt),
                      obese=np.average(gb.obese, weights=gb.total_wt)))
NORG = pd.DataFrame(orows)
for s, lab in [(2, "women"), (1, "men")]:
    g = no[(no.rsex == s) & no.bmi.notna()]
    for name, fml in [("raw", "nolgorg3m ~ same"), ("age", "nolgorg3m ~ same + dage + I(dage**2)"),
                      ("age_bmi", "nolgorg3m ~ same + dage + I(dage**2) + bmi"),
                      ("age_obese", "nolgorg3m ~ same + dage + I(dage**2) + obese")]:
        r = smf.glm(fml, data=g, family=sm.families.Binomial(), freq_weights=g.total_wt).fit()
        lo, hi = r.conf_int().loc["same"]
        row = {"group": f"logit same-sex partner, {lab}: {name}", "coef": r.params["same"], "lo": lo, "hi": hi,
               "p": r.pvalues["same"]}
        for k in ["bmi", "obese"]:
            if k in r.params:
                row[f"coef_{k}"], row[f"p_{k}"] = r.params[k], r.pvalues[k]
        NORG = pd.concat([NORG, pd.DataFrame([row])], ignore_index=True)
NORG.to_csv(HERE / "natsal_orgasm_trouble.csv", index=False)
print(NORG.round(3).to_string(index=False))

# Garcia, Lloyd, Wallen & Fisher (2014, J Sex Med 11:2645-52), Singles in America 2012, n = 6,151 US singles:
# mean % of the time respondents orgasm in sex with a familiar partner (abstract values).
pd.DataFrame({"group": ["heterosexual women", "lesbian women", "gay men", "heterosexual men"],
              "pct_of_time": [61.6, 74.7, 84.7, 85.5]}).assign(
    source="Garcia et al. 2014, J Sex Med, abstract").to_csv(HERE / "garcia2014_orgasm.csv", index=False)

# Orgasms per session: what partnered sex delivers vs what women can do. Expected orgasms per encounter from
# Frederick et al.'s frequency distribution (frederick_orgasm.csv) under three scorings of what each answer means
# (never / rarely / about half / usually / always):
#   harsh    0 / 0.15 / 0.5 / 0.4 / 0.8   (a reader's prior: "always" is generous, "usually" well under certain;
#                                          scoring "usually" below "about half" contradicts the answer scale, so this
#                                          is a floor)
#   central  0 / 0.1  / 0.5 / 0.65 / 0.9
#   generous 0 / 0.15 / 0.5 / 0.8  / 1.0
# Cross-check that needs no scoring: Garcia et al. 2014 asked for the percent of the time directly (women with men
# 61.6%). These are chances of at least one orgasm, so multiples are not counted (YouGov 2022: 11% of British women
# have multiple orgasms per session). Against them: the typical total for women who are multi-orgasmic (3, Gerard et
# al. 2020/21, J Sex Res, 419 multi-orgasmic women, as summarised in Psychology Today; not checked against the full
# text), and the often-cited ceiling of up to 50 in one session with a vibrator (Sherfey 1972, a theoretical claim,
# not a measured average; in Davis et al. 1996, most women using a vibrator counted 1-2).
fr = pd.read_csv(HERE / "frederick_orgasm.csv").set_index("group")
SCORES = dict(harsh=dict(never=0, rarely=0.15, half=0.5, usually=0.4, always=0.8),
              central=dict(never=0, rarely=0.1, half=0.5, usually=0.65, always=0.9),
              generous=dict(never=0, rarely=0.15, half=0.5, usually=0.8, always=1.0))
expo = {sc: {g: sum(fr.loc[g, k] / 100 * v for k, v in SC.items()) for g in fr.index} for sc, SC in SCORES.items()}
print(pd.DataFrame(expo).round(3))


def prow(item, g, src):
    return dict(item=item, value=expo["central"][g], lo=expo["harsh"][g], hi=expo["generous"][g], kind="partnered",
                source=src)


pd.DataFrame([
    prow("Women, sex with a man", "heterosexual women", "Frederick et al. 2018 (US, n = 24,102)"),
    prow("Women, sex with a woman", "lesbian women", "Frederick et al. 2018 (n = 340)"),
    prow("Men, sex with a woman", "heterosexual men", "Frederick et al. 2018 (n = 26,032)"),
    dict(item="Multi-orgasmic women, typical session", value=3.0, lo=np.nan, hi=np.nan, kind="capacity",
         source="Gerard et al. 2020/21, J Sex Res (419 women), via Psychology Today"),
    dict(item="Claimed ceiling, with a vibrator", value=50.0, lo=np.nan, hi=np.nan, kind="ceiling",
         source="Sherfey 1972, theoretical maximum"),
]).to_csv(HERE / "orgasm_capacity.csv", index=False)

# What predicts women's orgasm trouble (Natsal-3), and why BMI doesn't. Women sexually active in the past year.
# A: one weighted logit of nolgorg3m (no orgasm / slow to orgasm despite arousal, 3+ months in the past year) on all
#    candidate drivers together, among women answering the partner items (in a relationship). Odds ratios with 95% CI.
# B: by WHO BMI class, ALL women and men 25-64 (sexually active or not): no sex in the past year, orgasm trouble among
#    the sexually active, "no sex or orgasm trouble" (counting everyone), a health condition affecting sex (hafsex,
#    among those answering), depression; plus obesity odds ratios adjusted for age and age^2.
dv = pd.read_stata(NAT, columns=["rsex", "dage", "bodymass", "bmiwho", "total_wt", "nolgorg3m", "oneplus3m",
                                 "sfrint2", "sfrem2", "sfrlikes2", "sfrpdf2", "relsat2", "medwchd3", "drgdep",
                                 "hafsex", "viosuc2", "r1rel", "drgdi", "erect3m"], convert_categoricals=False)
dv = dv[dv.oneplus3m.isin([0, 1])].copy()
dv["bmi"] = dv.bodymass.where(dv.bodymass.between(14, 70))
for c in ["sfrint2", "sfrem2", "sfrlikes2", "sfrpdf2", "viosuc2", "relsat2"]:
    dv[c] = dv[c].where(dv[c].isin([0, 1]))
dv = dv.assign(unhappy=1 - dv.relsat2, depr=((dv.medwchd3 == 1) | (dv.drgdep == 1)).astype(int),
               health=(dv.hafsex == 1).astype(int), cohab=(dv.r1rel == 1).astype(int),
               diab=(dv.drgdi == 1).astype(int), obese=(dv.bmi >= 30).astype(float).where(dv.bmi.notna()),
               age10=(dv.dage - 40) / 10)
DRV = {"sfrlikes2": "Doesn't share partner's sexual likes", "sfrpdf2": "Partner has sexual difficulties",
       "sfrint2": "Different interest in sex from partner", "sfrem2": "Not emotionally close during sex",
       "health": "Health condition affects sex", "depr": "Depression or antidepressants",
       "diab": "Diabetes medication", "viosuc2": "Ever had sex against her will",
       "unhappy": "Less than happy in relationship", "cohab": "Living together (vs dating)",
       "age10": "10 years older"}
# BMI is deliberately not in this model: among sexually active women it is selected (heavier women with problems more
# often stop having sex) and its effects run through health and depression, which are in the model. Its total effect,
# counting women with no sex, is in B below.
zw = dv[(dv.rsex == 2) & dv.nolgorg3m.isin([0, 1])].dropna(subset=[c for c in DRV if c != "age10"])
r = smf.glm("nolgorg3m ~ " + " + ".join(DRV) + " + I(age10**2)", data=zw, family=sm.families.Binomial(),
            freq_weights=zw.total_wt).fit()
ci = np.exp(r.conf_int())
drows = []
for k, lab in DRV.items():
    row = dict(factor=k, label=lab, OR=np.exp(r.params[k]), lo=ci.loc[k, 0], hi=ci.loc[k, 1], p=r.pvalues[k],
               n=len(zw))
    if k != "age10":
        row["prevalence"] = np.average(zw[k], weights=zw.total_wt)
        for v, nm in [(1, "rate_yes"), (0, "rate_no")]:
            g = zw[zw[k] == v]
            row[nm] = np.average(g.nolgorg3m, weights=g.total_wt)
    drows.append(row)
pd.DataFrame(drows).to_csv(HERE / "natsal_orgasm_drivers.csv", index=False)
print(pd.DataFrame(drows).round(3).to_string(index=False))

BCL = {1: "under 18.5", 2: "18.5-25", 3: "25-30", 4: "30-35", 5: "35+", 6: "35+"}
al = pd.read_stata(NAT, columns=["rsex", "dage", "bodymass", "bmiwho", "oneplus3m", "nolgorg3m", "hafsex", "medwchd3",
                                 "drgdep", "total_wt"], convert_categoricals=False)
al = al[al.bmiwho.between(1, 6) & al.dage.between(25, 64)].copy()
al = al.assign(nosex=(~al.oneplus3m.isin([0, 1])).astype(int), obese=(al.bodymass >= 30).astype(int),
               age10=(al.dage - 40) / 10, depr=((al.medwchd3 == 1) | (al.drgdep == 1)).astype(int),
               health=(al.hafsex == 1).astype(float).where(al.hafsex.isin([1, 2])))
al["org_active"] = (al.nolgorg3m == 1).astype(float).where(al.nosex == 0)
al["nosex_or_org"] = ((al.nosex == 1) | (al.nolgorg3m == 1)).astype(int)
wavg = lambda h, k: np.average(h[k].dropna(), weights=h.total_wt[h[k].notna()])
brows = []
for s_, sx in [(2, "women"), (1, "men")]:
    g0 = al[al.rsex == s_]
    for b_, g in g0.groupby(g0.bmiwho.map(BCL), sort=False):
        brows.append(dict(sex=sx, bmi_class=b_, n=len(g), **{k: wavg(g, k) for k in
                     ["nosex", "org_active", "nosex_or_org", "health", "depr"]}))
    for y_ in ["nosex", "org_active", "nosex_or_org", "health", "depr"]:
        g = g0[g0[y_].notna()]
        rr = smf.glm(f"{y_} ~ obese + age10 + I(age10**2)", data=g, family=sm.families.Binomial(),
                     freq_weights=g.total_wt).fit()
        c_ = np.exp(rr.conf_int().loc["obese"])
        brows.append(dict(sex=sx, bmi_class=f"obese OR, age-adjusted: {y_}", n=len(g), OR=np.exp(rr.params.obese),
                          lo=c_[0], hi=c_[1], p=rr.pvalues["obese"]))
BMIP = pd.DataFrame(brows)
BMIP.to_csv(HERE / "natsal_bmi_problems.csv", index=False)
print(BMIP.round(3).to_string(index=False))

# Sexual encounter duration (the duration chart): published values, not microdata.
# Blair & Pukall (2014, Can J Hum Sex 23(2):123-136; n = 822 people in relationships, online, US/Canada), Figure 4:
# "how long does your average sexual encounter with your partner last?", % of each group per band, digitised from the
# printed bar chart (read to about +/-0.5 points; rows sum to 99.7-99.9).
pd.DataFrame({
    "group": ["heterosexual women", "lesbian women", "gay men", "heterosexual men"],
    "n": [290, 215, 211, 106],
    "lt10": [5.2, 0.5, 0.8, 4.7], "m10_15": [17.6, 2.7, 16.0, 16.0], "m15_30": [32.2, 15.7, 34.1, 41.5],
    "m30_45": [25.6, 34.4, 25.1, 19.8], "m45_60": [12.5, 24.2, 12.8, 9.4], "h1_2": [5.8, 20.0, 9.0, 7.5],
    "h2plus": [1.0, 2.3, 1.9, 0.9],
}).assign(source="Blair & Pukall 2014, Figure 4 (digitised)").to_csv(HERE / "blair2014_duration.csv", index=False)
# Point and range estimates from the literature, minutes. kind: ielt = penis-in-vagina time to ejaculation;
# mf / ff = the whole encounter (foreplay, oral, intercourse) for man-woman and woman-woman couples.
pd.DataFrame([
    dict(kind="ielt", label="Waldinger 2005: stopwatch, 500 couples, 5 countries (median)", lo=5.4, hi=5.4),
    dict(kind="mf", label="Richters 2006, Australia: by number of activities (means)", lo=8.5, hi=29.5),
    dict(kind="mf", label="IPG female sexuality survey: women with men", lo=10, hi=30),
    dict(kind="mf", label="Miller & Byers 2004: long-term couples (mean)", lo=19, hi=19),
    dict(kind="mf", label="Blair & Pukall 2014: women with men (median band)", lo=15, hi=30),
    dict(kind="mf", label="Nagao 2014, Japanese women (median)", lo=30, hi=30),
    dict(kind="ff", label="IPG female sexuality survey: women with women", lo=30, hi=60),
    dict(kind="ff", label="Blair & Pukall 2014: women with women (median band)", lo=30, hi=45),
    dict(kind="ff", label="Cohen & Byers 2014: women with women (mean)", lo=57, hi=57),
]).assign(note="Richters, IPG, Miller & Byers, Nagao and Cohen & Byers as reported in Blair & Pukall 2014's review; "
               "Blair medians from Figure 4; Waldinger from its abstract").to_csv(
    HERE / "sex_duration_studies.csv", index=False)
```

### `master_post_charts.py`

```python
"""Charts for "The master post of sexual and relationship dynamics" (Performative Bafflement).

    uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/master_post/master_post_charts.py

Draws the post's six reworked figures from the CSVs that `master_post_data.py` writes (run that first), saves
the unwatermarked PNGs to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Sex/ and the watermarked
`_wm.png` copies to ~/Desktop/Recent Projects/Substack Notes/Sex/ (house watermark, style 7; this also rebuilds
the methods page pbmethods.github.io/sex-dynamics, unless PB_NO_PUSH=1).

1. `motivation_looks_ses_height` -- men's lifetime partners by interviewer-rated looks (1-5) and by income x
   prestige rung (GSS), and the share of young men sexless in the past year by height (NSFG 2011-17).
2. `paid_sex_profile` -- how men who have paid for sex differ from those who have not (standardised
   differences), and the share who have paid by income decile (GSS).
3. `bodycount_distribution` -- percentiles of men's lifetime partners, each fifth's share of the total, and the
   median vs 90th percentile across groups (GSS, men 40-60).
4. `married_sex_porn` -- sex per month by years married (Natsal-3, age-adjusted), and sex vs porn by relationship
   length (Aella's relationships survey, digitised).
5. `wants_more` -- how many of the other sex want sex at least / at most as often as you (Natsal-3 desired
   frequency), and the share wanting more sex by years married.
6. `sex_satisfaction` -- long-partnered men's agreement with "I'm satisfied with my sex life", in full and
   grouped (Aella's relationships survey, digitised).

Every number and method is in `master_post_data.py`'s docstring; caveats are in CAVEATS.md.
"""
import math
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import pb_singles  # noqa: E402


def single(fig, ax, name, title, sub, foot, **kw):
    """One panel as its own chart, for 'SaRGCJ single graphs' (the Sex and relationships post), methods link
    pbmethods.github.io/sex-dynamics. Call before save(), which closes the figure."""
    pb_singles.SARGCJ.export(fig, ax, f"sargcj_{name}", title, sub, foot, **kw)


HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT_WM, OUT_RAW = NOTES / "Sex", NOTES / "Unwatermarked graphs" / "Sex"
OUT_WM.mkdir(parents=True, exist_ok=True); OUT_RAW.mkdir(parents=True, exist_ok=True)

P = pb.apply()
INK, INK2, MUTED, NAVY, RED, MUTE, GRAY = P["INK"], P["INK2"], P["MUTED"], P["NAVY"], P["RED"], P["MUTE"], pb.GRAYS[0]
GRID_C = P["GRID"]
pct = plt.FuncFormatter(lambda v, _: f"{v:.0%}")
ppt = plt.FuncFormatter(lambda v, _: f"{v:.0f}%")
read = lambda name: pd.read_csv(HERE / name)
norm_pdf = lambda z: np.exp(-0.5 * np.asarray(z) ** 2) / np.sqrt(2 * np.pi)


def header(fig, title, subtitle, y=1.0):
    fig.text(0.01, y + 0.075, title, fontsize=17, fontweight="bold", color=INK, ha="left", va="bottom")
    fig.text(0.01, y + 0.035, subtitle, fontsize=11, color=INK2, ha="left", va="bottom")


def panel_title(ax, letter, text):
    ax.set_title(f"{letter}   {text}", loc="left", fontsize=11.5, fontweight="bold", color=INK, pad=12)


def footnote(fig, text, y=-0.04):
    fig.text(0.01, y, text, fontsize=8.2, color=MUTED, ha="left", va="top", linespacing=1.45)


def errbars(ax, x, v, lo, hi, color=INK2):
    ax.errorbar(x, v, yerr=[np.asarray(v) - np.asarray(lo), np.asarray(hi) - np.asarray(v)], fmt="none",
                ecolor=color, elinewidth=0.9, capsize=2.5, zorder=3)


def save(fig, name):
    raw = OUT_RAW / f"{name}.png"
    fig.savefig(raw, dpi=200, bbox_inches="tight", pad_inches=0.25)
    plt.close(fig)
    wm = OUT_WM / f"{name}_wm.png"
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
                   check=True, env=os.environ.copy())
    print("wrote", wm)


# =============================================================== 1. looks, SES, height
looks, ses, ht = read("looks_partners.csv"), read("ses_partners.csv"), read("nsfg_height_sexless.csv")
fig, axes = plt.subplots(1, 3, figsize=(16, 5.4), gridspec_kw=dict(width_ratios=[1.0, 1.25, 1.35], wspace=0.24))

ax = axes[0]
x = np.arange(len(looks))
ax.bar(x, looks.mean_partners, width=0.62, color=NAVY)
errbars(ax, x, looks.mean_partners, looks.lo, looks.hi)
for xi, v, hi, n in zip(x, looks.mean_partners, looks.hi, looks.n):
    ax.text(xi, hi + 0.6, f"{v:.0f}", ha="center", fontsize=10.5, fontweight="bold", color=INK)
    ax.text(xi, 0.6, f"n={n}", ha="center", fontsize=7, color="white")
ax.set_xticks(x, ["1\nlowest", "2", "3", "4", "5\nhighest"], fontsize=9)
ax.set_ylim(0, max(27, looks.hi.max() * 1.12)); ax.set_ylabel("lifetime female partners (mean)")
ax.set_xlabel("interviewer's looks rating, 1-5")
panel_title(ax, "A", "Looks (single men)")

ax = axes[1]
rungs = ["bottom both", "bottom either", "middle", "high either", "high both"]
x = np.arange(len(rungs))
for i, (coll, colr, lab) in enumerate([(True, NAVY, "college grads"), (False, GRAY, "no degree")]):
    d = ses[ses.college == coll].set_index("rung").loc[rungs]
    xs = x + (i - 0.5) * 0.38
    ax.bar(xs, d.mean_partners, width=0.36, color=colr)
    errbars(ax, xs, d.mean_partners, d.lo, d.hi)
    for xi, v, hi in zip(xs, d.mean_partners, d.hi):
        ax.text(xi, hi + 0.6, f"{v:.0f}", ha="center", fontsize=9.5, fontweight="bold", color=INK)
    ax.text(-0.45, 24.5 - 2.0 * i, "■ " + lab, fontsize=9.5, color=colr, fontweight="bold", ha="left")
ax.set_xticks(x, ["bottom\nboth", "bottom\neither", "middle", "top\neither", "top\nboth"], fontsize=9)
ax.set_xlabel("income x occupational prestige (thirds, within year)")
ax.set_ylim(0, max(27, ses.hi.max() * 1.12)); ax.set_ylabel("lifetime female partners (mean)")
panel_title(ax, "B", "Income and job prestige")

ax = axes[2]
x = np.arange(12)
h = ht[ht.inches > 0]
ax.bar(x, h.pct_sexless, width=0.68, color=NAVY)
errbars(ax, x, h.pct_sexless, h.sexless_lo, h.sexless_hi)
avg = float(ht.loc[ht.inches == 0, "pct_sexless"].iloc[0])
ax.axhline(avg, color=INK, lw=1, ls=(0, (4, 3)))
ax.text(11.5, avg + 0.7, f"all heights\n{avg:.0f}%", ha="left", va="bottom", fontsize=9, color=INK, fontweight="bold")
ax.set_xlim(-0.6, 12.9)
ax.set_xticks(x, h.height, fontsize=8.5)
ax.yaxis.set_major_formatter(ppt); ax.set_ylim(0, 36)
ax.set_ylabel("no sex in the past year"); ax.set_xlabel("height, men 18-29")
panel_title(ax, "C", "Height")

header(fig, "Looks, money and height barely move men's sex lives",
       "Lifetime partners by looks, single men 20-60 (A), and by income and prestige, men 25-60 (B); share of young "
       "men with no sex in the past year, by height (C)", y=0.92)
footnote(fig, f"A: GSS 2016-22 (the only years with the interviewer's 1-5 looks rating), never-married, divorced or separated men 20-60, "
              f"uncapped means; rating 2 rests on {int(looks.n[1])} men, one of whom reported {looks.largest_answer[1]:.0f} "
              f"partners (without him: {looks.mean_without_largest[1]:.0f}).\nB: GSS 1989-2022, men 25-60, partners capped "
              "at 300. A, B: survey-weighted, bootstrap 95% intervals. "
              "Income and occupational prestige each split into thirds within survey year; 'top both' = top third "
              "on both. College = bachelor's or more.\n"
              f"C: NSFG 2011-17, heterosexual non-Hispanic white men 18-29 (n = {int(ht.loc[ht.inches == 0, 'n'].iloc[0]):,}), "
              "weighted. Replicates NuancePill's analysis (nuancepill.substack.com); virginity by height is just as flat.",
         y=0.0)
single(fig, axes[0], "looks_partners", "Better-looking single men don't report more partners",
       "Mean lifetime female partners by the interviewer's 1-5 looks rating. US never-married, divorced or separated "
       "men 20-60, GSS 2016-22.",
       f"Source: GSS 2016-22 (the only years with the interviewer's looks rating), survey-weighted, uncapped means, "
       f"bootstrap 95% intervals. Rating 2 rests on {int(looks.n[1])} men, one of whom reported "
       f"{looks.largest_answer[1]:.0f} partners (without him: {looks.mean_without_largest[1]:.0f}).",
       panel_title="Lifetime female partners, by looks")
single(fig, axes[1], "income_prestige_partners", "Income and job prestige barely move men's partner counts",
       "Mean lifetime female partners by income x occupational prestige, college graduates vs not. US men 25-60, "
       "GSS 1989-2022.",
       "Source: GSS 1989-2022, survey-weighted, partners capped at 300, bootstrap 95% intervals. Income and occupational "
       "prestige are each split into thirds within survey year; 'top both' = top third on both. College = bachelor's "
       "or more.", size=(9, 6.4), panel_title="Lifetime female partners, by income and prestige")
single(fig, axes[2], "height_sexless", f"About {avg:.0f}% of young men had no sex last year, whatever their height",
       "Share of men 18-29 with no sex in the past year, by height. Heterosexual non-Hispanic white men, NSFG 2011-17.",
       f"Source: NSFG 2011-17, heterosexual non-Hispanic white men 18-29 "
       f"(n = {int(ht.loc[ht.inches == 0, 'n'].iloc[0]):,}), weighted, 95% intervals. Replicates NuancePill's analysis "
       "(nuancepill.substack.com); virginity by height is just as flat.", size=(9, 6.4),
       panel_title="No sex in the past year, by height")
save(fig, "motivation_looks_ses_height")

# =============================================================== 2. paying for sex
prof, inc, pp = read("paid_sex_profile.csv"), read("paid_sex_by_income.csv"), read("paid_sex_partners.csv")
fig, (ax, axm, ax2) = plt.subplots(1, 3, figsize=(18.5, 5.6), gridspec_kw=dict(width_ratios=[1.15, 0.55, 1], wspace=0.42))

d = prof.iloc[::-1].reset_index(drop=True)
y = np.arange(len(d))
cols = [RED if m == "Lifetime partners" else MUTE for m in d.measure]
ax.barh(y, d.d, color=cols, height=0.62)
ax.errorbar(d.d, y, xerr=[d.d - d.d_lo, d.d_hi - d.d], fmt="none", ecolor=INK2, elinewidth=0.9, capsize=2.5)
for yi, v, hi, lo in zip(y, d.d, d.d_hi, d.d_lo):
    xt = hi + 0.04 if v >= 0 else lo - 0.04
    ax.text(xt, yi, f"{v:+.2f}", va="center", ha="left" if v >= 0 else "right", fontsize=9, fontweight="bold", color=INK)
labels = [f"{m}  (n={nb:,})" if m != "Height" else "Height  (n=20, 2022 only)" for m, nb in zip(d.measure, d.n_buyers)]
ax.set_yticks(y, labels, fontsize=9.5)
ax.axvline(0, color=INK, lw=0.9)
ax.grid(axis="y", visible=False); ax.grid(axis="x", visible=True)
ax.set_xlim(-0.55, 1.15)
ax.set_xlabel("buyers minus everyone else, in standard deviations")
panel_title(ax, "A", "What sets buyers apart: partner count, not status")

x = np.arange(2)
axm.bar(x, pp.mean_capped, width=0.6, color=[RED, MUTE])
errbars(axm, x, pp.mean_capped, pp.lo, pp.hi)
for xi, r_ in zip(x, pp.itertuples()):
    axm.text(xi, r_.hi + 0.8, f"{r_.mean_capped:.0f}", ha="center", fontsize=13, fontweight="bold", color=INK)
    axm.text(xi, 1.0, f"median {r_.median:.0f}\nn={r_.n:,}", ha="center", fontsize=8.5,
             color="white" if xi == 0 else INK2)
axm.set_xticks(x, ["has paid\nfor sex", "has not"], fontsize=9.5)
axm.set_ylim(0, pp.hi.max() * 1.18); axm.set_ylabel("lifetime female partners (mean)")
ratio = pp.mean_capped.iloc[0] / pp.mean_capped.iloc[1]
panel_title(axm, "B", f"{ratio:.1f}x the partners")

dec = inc[inc.decile > 0]
allm = float(inc.loc[inc.decile == 0, "share_paid"].iloc[0])
ax2.bar(dec.decile, dec.share_paid, width=0.68, color=NAVY)
errbars(ax2, dec.decile, dec.share_paid, dec.lo, dec.hi)
ax2.axhline(allm, color=INK, lw=1, ls=(0, (4, 3)))
ax2.text(10.45, allm + 0.004, f"all men\n{allm:.0%}", fontsize=9, color=INK, fontweight="bold", va="bottom")
for xi, v in zip(dec.decile, dec.share_paid):
    ax2.text(xi, 0.006, f"{v:.0%}", ha="center", fontsize=8.5, color="white", fontweight="bold")
ax2.set_xticks(range(1, 11)); ax2.set_xlim(0.4, 11.6)
ax2.yaxis.set_major_formatter(pct); ax2.set_ylim(0, 0.2); ax2.set_yticks([0, .05, .1, .15, .2])
ax2.set_xlabel("own income decile within survey year (1 = poorest)")
ax2.set_ylabel("have ever paid for sex")
panel_title(ax2, "C", "Who pays, by income: basically flat")

header(fig, "Men who pay for sex aren't richer; they just have far more partners",
       f"Men 25-60 who have ever paid for sex ({allm:.1%}) against those who have not, GSS 1991-2022", y=0.92)
footnote(fig, "Survey-weighted, bootstrap 95% intervals. A: differences in means divided by the pooled SD so measures "
              f"are comparable. A, B: partners capped at 300 (uncapped means {pp.mean_uncapped.iloc[0]:.0f} vs "
              f"{pp.mean_uncapped.iloc[1]:.0f}; medians shown in B).\n'Looks, SES-adjusted' removes age, income "
              "rank, prestige rank, degree and year first. Height was asked only in 2022, so its bar rests on 20 buyers.",
         y=0.0)
PAID_FOOT = ("Source: GSS 1991-2022, men 25-60, survey-weighted, bootstrap 95% intervals. Partners capped at 300 "
             f"(uncapped means {pp.mean_uncapped.iloc[0]:.0f} vs {pp.mean_uncapped.iloc[1]:.0f}).")
single(fig, ax, "paid_sex_profile", "What sets men who pay for sex apart is partner count, not status",
       f"Men who have ever paid for sex ({allm:.1%}) minus everyone else, in standard deviations. US men 25-60, "
       "GSS 1991-2022.",
       PAID_FOOT + " Differences in means divided by the pooled SD so measures are comparable. 'Looks, SES-adjusted' "
       "removes age, income rank, prestige rank, degree and year first. Height was asked only in 2022, so its bar "
       "rests on 20 buyers.", size=(9, 6.6), left=0.36, panel_title="Buyers vs everyone else")
single(fig, axm, "paid_sex_partners", f"Men who have paid for sex report {ratio:.1f}x the partners",
       "Mean lifetime female partners, men who have ever paid for sex vs those who have not. US men 25-60, "
       "GSS 1991-2022.", PAID_FOOT + " Medians shown at the foot of each bar.", size=(7.5, 6.6), left=0.14,
       panel_title="Lifetime female partners")
single(fig, ax2, "paid_sex_by_income", f"Paying for sex barely varies with income: about {allm:.0%} of men at every level",
       "Share of men who have ever paid for sex, by own income decile within survey year. US men 25-60, GSS 1991-2022.",
       PAID_FOOT, size=(8.5, 6.4), panel_title="Have ever paid for sex, by income decile")
save(fig, "paid_sex_profile")

# =============================================================== 3. married sex falls, porn rises
ym, ae = read("natsal_years_married.csv"), read("aella_sex_porn_digitised.csv")
fig, (ax, ax2) = plt.subplots(1, 2, figsize=(14.5, 5.4), gridspec_kw=dict(wspace=0.22))
XT = ([0, 5, 10, 15, 20, 25, 30, 35], ["0", "5", "10", "15", "20", "25", "30", "30+"])


def ym_line(ax, outcome, sex, colr, lw=2.4):
    d = ym[(ym.outcome == outcome) & (ym.sex == sex)].sort_values("years_married")
    ax.fill_between(d.years_married, d.lo, d.hi, color=colr, alpha=0.13, lw=0)
    ax.plot(d.years_married, d.adj, color=colr, lw=lw, marker="o", ms=4.5, zorder=3)
    return d.set_index("years_married").adj


def panel_sex_by_years(ax):
    m = ym_line(ax, "sex_per_month", "men", NAVY)
    w = ym_line(ax, "sex_per_month", "women", GRAY, lw=2.0)
    ax.annotate(f"Men, year 0: {m.loc[0]:.1f}/month", xy=(0, m.loc[0]), xytext=(3.5, 8.3), fontsize=9.5,
                fontweight="bold", color=INK, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
    ax.annotate(f"Years 5-6: {m.loc[5.5]:.1f}/month,\n{m.loc[5.5] / m.loc[0]:.0%} of year 0", xy=(5.5, m.loc[5.5]),
                xytext=(10, 6.6), fontsize=9.5, fontweight="bold", color=INK,
                arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
    ax.text(36.5, m.iloc[-1] - 0.35, "men", color=NAVY, fontsize=10, fontweight="bold", ha="right", va="top")
    ax.text(36.5, w.iloc[-1] + 0.3, "women", color=INK2, fontsize=10, fontweight="bold", ha="right", va="bottom")
    ax.set_xticks(*XT); ax.set_xlim(-0.8, 37); ax.set_ylim(0, 10)
    ax.set_xlabel("years married"); ax.set_ylabel("times a month (age-adjusted)")
    panel_title(ax, "A", "Married sex falls 40% by year five, then levels off")



panel_sex_by_years(ax)


def panel_porn(ax):
    x = np.arange(len(ae))
    ax.plot(x, ae.porn_per_month_men, color=RED, lw=2.6, marker="o", ms=4.5)
    ax.plot(x, ae.sex_per_month, color=NAVY, lw=2.6, marker="o", ms=4.5)
    ax.plot(x, ae.porn_per_month_women, color=GRAY, lw=2.2, marker="o", ms=4)
    ax.text(10.25, ae.porn_per_month_men.iloc[-1], "his porn", color=INK, fontsize=9.5, fontweight="bold", va="center")
    ax.text(10.25, ae.sex_per_month.iloc[-1] + 0.5, "sex", color=INK, fontsize=9.5, fontweight="bold", va="center")
    ax.text(10.25, ae.porn_per_month_women.iloc[-1] - 0.5, "her porn", color=INK, fontsize=9.5, fontweight="bold",
             va="center")
    ax.set_xticks(x, ae.years_together, fontsize=8.5, rotation=45, ha="right", rotation_mode="anchor")
    ax.set_xlim(-0.4, 11.8); ax.set_ylim(0, 16)
    ax.set_xlabel("years together"); ax.set_ylabel("times a month")
    panel_title(ax, "B", "As sex fades, his porn use climbs")



panel_porn(ax2)
header(fig, "As married sex falls, men's porn use rises",
       "Sex per month by years married, Britain (A); sex and porn per month by relationship length, Aella's "
       "relationships survey (B)", y=0.92)
footnote(fig, f"A: Natsal-3 (Britain 2010-12), married respondents with a known year of marriage (n = "
              f"{int(ym[(ym.outcome == 'sex_per_month')].n.sum()):,}), weighted; occasions in the last 4 weeks, each "
              "duration bin adjusted to the same age mix,\nso the line shows years married rather than ageing; shaded "
              "bands are 95% intervals. B: redrawn from Aella ('Monogamous men in long-term relationships aren't doin "
              "too hot',\naella.substack.com, 2023); values read off her chart. A different sample from A, so compare "
              "shapes, not levels.", y=0.0)
save(fig, "married_sex_porn")

# =============================================================== 4. wanting more
mt = read("natsal_desire_matching.csv")
fig, (ax, ax2) = plt.subplots(1, 2, figsize=(15, 5.8), gridspec_kw=dict(width_ratios=[1.2, 1], wspace=0.2))

ax.plot(mt.per_month, mt.women_want_at_least, color=NAVY, lw=2.8)
ax.plot(mt.per_month, mt.men_want_at_most, color=GRAY, lw=2.8)
he = pd.Series({"per_month": 104 / 12, "women_want_at_least": np.interp(104 / 12, mt.per_month, mt.women_want_at_least)})
she = pd.Series({"per_month": 52 / 12, "men_want_at_most": np.interp(52 / 12, mt.per_month, mt.men_want_at_most)})
ax.plot([he.per_month], [he.women_want_at_least], "o", ms=10, color=RED, mec=P["SURFACE"], mew=1.6, zorder=5)
ax.plot([she.per_month], [she.men_want_at_most], "o", ms=9, color=INK, mec=P["SURFACE"], mew=1.6, zorder=5)
ax.annotate(f"He wants it twice a week:\nonly {he.women_want_at_least:.0%} of women want it that often",
            xy=(he.per_month, he.women_want_at_least), xytext=(13.5, 0.30), fontsize=9.5, fontweight="bold",
            color=INK, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
ax.annotate(f"She wants it once a week:\n{she.men_want_at_most:.0%} of men would be happy with that little",
            xy=(she.per_month, she.men_want_at_most), xytext=(13.5, 0.52), fontsize=9.5, fontweight="bold",
            color=INK, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
ax.text(29.6, mt.women_want_at_least.iloc[-1] + 0.03, "women who want sex\nat least this often",
        color=NAVY, fontsize=9.5, fontweight="bold", ha="right", va="bottom")
ax.text(29.6, mt.men_want_at_most.iloc[-1] - 0.03, "men who want sex\nno more than this", color=INK2, fontsize=9.5,
        fontweight="bold", ha="right", va="top")
ax.set_xticks([52 / 12, 104 / 12, 156 / 12, 208 / 12, 30.4], ["once\na week", "twice\na week", "3x\na week",
                                                              "4x\na week", "daily"])
ax.grid(axis="x", visible=True)
ax.set_xlim(1, 31); ax.set_ylim(0, 1); ax.yaxis.set_major_formatter(pct)
ax.set_xlabel("how often you'd ideally like sex")
ax.set_ylabel("share of the other sex who'd be a match")
panel_title(ax, "A", "Who wants it as often as you do?")

def panel_want_more(ax):
    m = ym_line(ax, "want_more", "men", NAVY)
    w = ym_line(ax, "want_more", "women", GRAY, lw=2.0)
    single = float(ym.loc[ym.sex == "single men", "adj"].iloc[0])
    ax.axhline(single, color=MUTED, lw=1.0, ls=(0, (1, 2)))
    ax.text(36.5, single - 0.035, f"single men: {single:.0%}", color=MUTED, fontsize=9.5, ha="right", va="top")
    ax.plot([5.5], [m.loc[5.5]], "o", ms=9, color=RED, mec=P["SURFACE"], mew=1.5, zorder=5)
    ax.annotate(f"Men, years 5-6: {m.loc[5.5]:.0%}", xy=(5.5, m.loc[5.5]), xytext=(7.5, 0.88), fontsize=9.5,
                 fontweight="bold", color=INK, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
    ax.text(36.5, m.iloc[-1] + 0.03, "men", color=NAVY, fontsize=10, fontweight="bold", ha="right", va="bottom")
    ax.text(36.5, w.iloc[-1] - 0.03, "women", color=INK2, fontsize=10, fontweight="bold", ha="right", va="top")
    ax.set_xticks(*XT); ax.set_xlim(-0.8, 37); ax.set_ylim(0, 1); ax.yaxis.set_major_formatter(pct)
    ax.set_xlabel("years married"); ax.set_ylabel("would like sex more often")
    panel_title(ax, "B", "Wants sex more often, by years married")



panel_want_more(ax2)
header(fig, "Men want more sex than their partners, and marriage widens the gap",
       "How many of the other sex want sex as often as you do (A); share wanting more sex by years married (B). "
       "Britain, Natsal-3", y=0.92)
footnote(fig, "A: partnered men and women aged 25-40 (n = 1,097 / 1,797). Ideal frequency is estimated per sex from "
              "each person's actual count in the last 4 weeks plus whether they wanted sex more, less or about as "
              "often\n(a lognormal fit; 'a bit more' capped at twice the actual count). Blue: if a man wants sex x times "
              "a month, the share of women whose ideal is x or more. Gray: if a woman wants it x times, the share of "
              "men\nwhose ideal is x or less. B: married respondents with a known year of marriage, weighted, each bin "
              "adjusted to the same age mix; shaded bands are 95% intervals.", y=0.0)
save(fig, "wants_more")

# --------------------------------------------------------------- 4b. panel A alone, annotated at every grid line
def draw_match(ax):
    xs = np.linspace(1, 30.4, 400)
    wl = np.interp(xs, mt.per_month, mt.women_want_at_least)
    mm = np.interp(xs, mt.per_month, mt.men_want_at_most)
    ax.plot(xs, wl, color=NAVY, lw=2.8, zorder=3)
    ax.plot(xs, mm, color=GRAY, lw=2.8, zorder=3)
    GRIDX = [(52 / 12, "once a week"), (104 / 12, "twice a week"), (156 / 12, "3x a week"), (208 / 12, "4x a week"),
             (30.4, "daily")]
    for i, (gx, lab) in enumerate(GRIDX):
        w_ = float(np.interp(gx, mt.per_month, mt.women_want_at_least))
        m_ = float(np.interp(gx, mt.per_month, mt.men_want_at_most))
        red = i == 1
        ax.plot([gx], [w_], "o", ms=10 if red else 7.5, color=RED if red else NAVY, mec=P["SURFACE"], mew=1.5, zorder=5)
        ax.plot([gx], [m_], "o", ms=7.5, color=GRAY, mec=P["SURFACE"], mew=1.5, zorder=5)
        if i == 0:  # the curves cross here, so one label in the gap to the right
            ax.annotate(f"Once a week: {w_:.0%} of women want it at least\nthis often, {m_:.0%} of men no more than this. "
                        "The\ncurves cross here: the best-matched frequency", xy=(gx + 0.25, (w_ + m_) / 2),
                        xytext=(5.9, 0.445), fontsize=9.3, fontweight="bold", color=INK, va="center", linespacing=1.3,
                        arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
            continue
        last = gx > 29
        ha, dx = ("right", -0.4) if last else ("left", 0.4)
        ax.text(gx + dx, w_ + 0.03, f"{w_:.0%} of women", color=RED if red else NAVY, fontsize=11, fontweight="bold",
                ha=ha, va="bottom", zorder=6)
        ax.text(gx + dx, m_ + 0.03 if last else m_ - 0.03, f"{m_:.0%} of men", color=INK2, fontsize=11,
                fontweight="bold", ha=ha, va="bottom" if last else "top", zorder=6)
    ax.text(2.0, 0.885, "Blue: if he wants it this often, the share\nof women who want it at least as often",
            color=NAVY, fontsize=9.8, fontweight="bold", ha="left", va="top")
    ax.text(29.8, 0.70, "Gray: if she wants it this often, the share\nof men who'd want it no more than that",
            color=INK2, fontsize=9.8, fontweight="bold", ha="right", va="top")
    ax.set_xticks([g for g, _ in GRIDX], [l.replace(" a ", "\na ") for _, l in GRIDX])
    ax.grid(axis="x", visible=True)
    ax.set_xlim(1, 31.4); ax.set_ylim(0, 1); ax.yaxis.set_major_formatter(pct)
    ax.set_xlabel("how often you'd ideally like sex")
    ax.set_ylabel("share of the other sex who'd be a match")


fig, ax = plt.subplots(figsize=(11, 6.6))
draw_match(ax)
he2 = float(np.interp(104 / 12, mt.per_month, mt.women_want_at_least))
she1 = float(np.interp(52 / 12, mt.per_month, mt.men_want_at_most))
header(fig, f"If he wants sex twice a week, only {he2:.0%} of women want it that often",
       f"Who wants it as often as you do? A woman who wants it once a week suits {she1:.0%} of men. "
       "Partnered adults 25-40, Britain (Natsal-3)", y=0.86)
footnote(fig, "Partnered men and women aged 25-40 (n = 1,097 / 1,797). Ideal frequency is estimated per sex from "
              "each person's actual count in the last 4 weeks plus whether they wanted sex more,\nless or about as "
              "often (a lognormal fit; 'a bit more' capped at twice the actual count). Blue: if a man wants sex x "
              "times a month, the share of women whose ideal is x or more.\nGray: if a woman wants it x times, the "
              "share of men whose ideal is x or less. The cap moves the levels, not the gap between the sexes.",
         y=0.0)
save(fig, "wants_match")

# --------------------------------------------------------------- 4b2. the meta-analytic gap (A) next to the match curves (B)
G_SD = 0.69                                  # Frankenbach et al. 2022, overall sex drive, men higher (Hedges' g)
fig, (ax, bx) = plt.subplots(1, 2, figsize=(17, 6.6), gridspec_kw=dict(width_ratios=[1, 1.3], wspace=0.17))
fig.subplots_adjust(top=0.84, bottom=0.17)
z = np.linspace(-3.6, 4.4, 600)
fw, fm = norm_pdf(z), norm_pdf(z - G_SD)
ax.fill_between(z, fw, color=NAVY, alpha=0.08, lw=0)
ax.fill_between(z, fm, color=GRAY, alpha=0.08, lw=0)
ax.plot(z, fw, color=NAVY, lw=2.8); ax.plot(z, fm, color=GRAY, lw=2.8)
hi_ = z >= G_SD
ax.fill_between(z[hi_], fw[hi_], color=RED, alpha=0.30, lw=0)
ax.axvline(G_SD, color=INK2, lw=1.1, ls=(0, (4, 3)))
share_above = 0.5 * math.erfc(G_SD / np.sqrt(2))     # women above the male median
ax.annotate(f"{share_above:.1%} of women want sex\nmore than the median man", xy=(1.25, 0.12), xytext=(1.75, 0.30),
            fontsize=10.5, fontweight="bold", color=INK, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
ax.text(G_SD + 0.06, 0.425, f"median man (+{G_SD} SD)", fontsize=9.5, color=INK2, ha="left", va="center")
ax.text(-1.25, 0.30, "women", color=NAVY, fontsize=11, fontweight="bold", ha="right")
ax.text(2.05, 0.19, "men", color=INK2, fontsize=11, fontweight="bold", ha="left")
ax.set_xlim(-3.6, 4.4); ax.set_ylim(0, 0.45); ax.set_yticks([])
ax.set_xticks([-3, -2, -1, 0, 1, 2, 3, 4], ["-3", "-2", "-1", "women's\naverage", "+1", "+2", "+3", "+4 SD"])
ax.grid(axis="y", visible=False)
ax.set_xlabel("sex drive, in standard deviations")
panel_title(ax, "A", f"Men's sex drive averages {G_SD} SD higher (211 studies)")
draw_match(bx)
panel_title(bx, "B", f"If he wants it twice a week, only {he2:.0%} of women do")
header(fig, f"Only a quarter of women want sex more than the median man, so if he wants it twice a week, "
       f"only {he2:.0%} of women do",
       "The meta-analytic gap in sex drive (A), and what it means for matching how often each sex ideally wants sex "
       "(B, partnered adults 25-40, Britain)", y=0.9)
footnote(fig, "A: Frankenbach et al. 2022, meta-analysis of 211 studies (N = 621,463), overall sex drive, g = 0.69; "
              "about 0.54 after removing the gap on bias-prone items. Drawn as two normal curves with equal spread.\n"
              "B: Natsal-3, partnered men and women aged 25-40 (n = 1,097 / 1,797). Ideal frequency is estimated per sex "
              "from each person's actual count in the last 4 weeks plus whether they wanted sex more, less or about\n"
              "as often (a lognormal fit; 'a bit more' capped at twice the actual count). Blue: if a man wants sex x times "
              "a month, the share of women whose ideal is x or more. Gray: if a woman wants it x times, the share\n"
              "of men whose ideal is x or less.", y=0.0)
MATCH_FOOT = ("Natsal-3 (Britain 2010-12), partnered men and women aged 25-40 (n = 1,097 / 1,797). Ideal frequency is "
              "estimated per sex from each person's actual count in the last 4 weeks plus whether they wanted sex more, "
              "less or about as often (a lognormal fit; 'a bit more' capped at twice the actual count).")
single(fig, ax, "libido_gap", f"Only about a quarter of women ({share_above:.1%}) want sex more than the median man",
       f"Sex drive of women and men, drawn as two normal curves {G_SD} standard deviations apart: the gap found across "
       "211 studies.",
       "Source: Frankenbach et al. 2022, meta-analysis of 211 studies (N = 621,463), overall sex drive, g = 0.69; about "
       "0.54 after removing the gap on bias-prone items. Drawn as two normal curves with equal spread.",
       size=(8.5, 6.4), left=0.06, panel_title="Sex drive, women vs men")
single(fig, bx, "libido_match", f"If he wants sex twice a week, only {he2:.0%} of women want it that often",
       "Share of the other sex who'd be a match, by how often you'd ideally like sex. Partnered adults 25-40, Britain.",
       "Source: " + MATCH_FOOT + " Blue: if a man wants sex x times a month, the share of women whose ideal is x or "
       "more. Gray: if a woman wants it x times, the share of men whose ideal is x or less.", size=(10, 6.8),
       panel_title="Who wants it as often as you do?")
save(fig, "libido_gap_match")

# --------------------------------------------------------------- 4d. how well could men and women be paired by desire?
pr = read("natsal_desire_pairing.csv").set_index("pairing")
SO, RE, RA, WO = "sorted (optimal)", "real couples (r = .21)", "random", "reverse sorted (worst)"
dm = pr.loc[RE].mu_m - pr.loc[RE].mu_w
fig, (ax, bx) = plt.subplots(1, 2, figsize=(16, 5.8), gridspec_kw=dict(width_ratios=[1, 1.1], wspace=0.06))
order = [SO, RE, RA, WO]
labs = {SO: "Sorted by desire\n(the optimum)", RE: "Real couples\n(r = .21)", RA: "Random", WO: "Reverse sorted\n(the worst)"}
yb = np.arange(len(order))[::-1]
for yi, k in zip(yb, order):
    r_ = pr.loc[k]
    ax.barh(yi, r_.mean_abs_gap_per_month, height=0.6, color=RED if k == RE else (NAVY if k == SO else MUTE))
    ax.text(r_.mean_abs_gap_per_month + 0.3, yi + 0.1, f"{r_.mean_abs_gap_per_month:.1f} a month", va="center",
            fontsize=12, fontweight="bold", color=INK)
    ax.text(r_.mean_abs_gap_per_month + 0.3, yi - 0.2, f"typical gap {r_.typical_gap_x:.1f}x", va="center",
            fontsize=9.2, color=INK2)
ax.set_yticks(yb, [labs[k] for k in order], fontsize=10.5)
ax.set_xlim(0, 20); ax.set_xticks([0, 5, 10, 15]); ax.set_ylim(-0.55, 3.75); ax.grid(axis="y", visible=False)
ax.set_xlabel("average gap between his and her ideal, times a month")
got = (pr.loc[RA].mean_abs_gap_per_month - pr.loc[RE].mean_abs_gap_per_month) / (
    pr.loc[RA].mean_abs_gap_per_month - pr.loc[SO].mean_abs_gap_per_month)
panel_title(ax, "A", f"Real couples get {got:.0%} of the way from random to sorted")

pr["share_12_to_2x"] = pr.share_within_2x - pr.share_08_12
SEGS = [("share_08_12", "Matched: his ideal 0.8-1.2x hers", NAVY), ("share_12_to_2x", "1.2-2x apart", "#8fa9cf"),
        ("share_2_to_3x", "2-3x apart", pb.GRAYS[0]), ("share_3x_apart", "3x or more apart", RED)]
for yi, k in zip(yb, order):
    if k == SO:
        continue
    left = 0
    for col, _, c in SEGS:
        v = pr.loc[k][col] * 100
        bx.barh(yi, v, left=left, height=0.6, color=c, edgecolor=P["SURFACE"], lw=0.8)
        if v >= 6:
            bx.text(left + v / 2, yi, f"{v:.0f}%", ha="center", va="center", fontsize=11, fontweight="bold",
                    color="white" if c != "#8fa9cf" else INK)
        left += v
for n_, (col, lab, c) in enumerate(SEGS):  # legend in the row the sorted pairing would take
    lx_, ly_ = (0, 50)[n_ % 2], yb[0] + 0.18 - 0.36 * (n_ // 2)
    bx.text(lx_, ly_, "\u25a0", color=c, fontsize=13, va="center")
    bx.text(lx_ + 3.5, ly_, lab, color=INK2, fontsize=10.5, va="center")
bx.set_yticks([]); bx.set_xlim(0, 100); bx.set_ylim(-0.55, 3.75)
bx.set_xticks([0, 25, 50, 75, 100], ["0%", "25%", "50%", "75%", "100%"]); bx.grid(axis="y", visible=False)
bx.set_xlabel("share of couples, by how far apart their ideals are (either way)")
panel_title(bx, "B", f"Only {pr.loc[RE].share_08_12:.0%} of real couples want sex about equally often")
cut = 1 - pr.loc[SO].mean_abs_gap_per_month / pr.loc[RE].mean_abs_gap_per_month
header(fig, f"Couples are paired almost at random on libido: sorting by desire would cut the gap by {cut:.0%}",
       "Ideal sex frequency of partnered British men and women aged 25-40, paired four ways. Even the best pairing "
       f"leaves him wanting about {pr.loc[SO].median_ratio:.1f}x what she wants", y=0.93)
footnote(fig, "Sources: Natsal-3 (Britain 2010-12), partnered men and women aged 25-40: ideal monthly frequency fitted "
              f"per sex as a lognormal (men median {np.exp(pr.loc[RE].mu_m):.1f} a month, women "
              f"{np.exp(pr.loc[RE].mu_w):.1f}; log-SD {pr.loc[RE].sg_m:.2f} and {pr.loc[RE].sg_w:.2f}). Paired by a\n"
              "Gaussian copula on log desire: sorted (rank to rank, the optimal one-to-one pairing for any "
              "cost that grows with the gap), random, and reverse sorted. Real couples use r = .21, the correlation between\n"
              "partners' desire in 366 mixed-sex couples (Kim, Muise et al. 2020, Social Psychological and "
              "Personality Science), an upper bound for sorting at pairing since it includes partners converging. "
              "Typical gap: exp of\nthe mean absolute log ratio. Sorting on income or status barely helps: it passes "
              "on only the product of libido's small correlations with status. Ideals partly estimated from recent "
              "counts, which widens the spread.", y=0.0)
PAIR_FOOT = ("Source: Natsal-3 (Britain 2010-12), partnered men and women aged 25-40, ideal monthly frequency fitted per "
             "sex as a lognormal. Paired by a Gaussian copula on log desire: sorted (rank to rank, the best one-to-one "
             "pairing), random, and reverse sorted. Real couples use r = .21, the correlation between partners' desire "
             "in 366 mixed-sex couples (Kim, Muise et al. 2020), an upper bound for sorting at pairing. Typical gap: exp "
             "of the mean absolute log ratio.")
single(fig, ax, "desire_pairing_gap",
       f"Couples are paired almost at random on libido: real couples get only {got:.0%} of the way to the best pairing",
       "Average gap between his and her ideal sex frequency, times a month, under four ways of pairing partnered "
       "British men and women aged 25-40.", PAIR_FOOT, size=(9, 6.4), left=0.2,
       panel_title="Gap between his and her ideal, by pairing")
bx.set_yticks(yb[1:], [labs[k] for k in order[1:]], fontsize=10.5)
single(fig, bx, "desire_pairing_share", f"Only {pr.loc[RE].share_08_12:.0%} of real couples want sex about equally often",
       f"Couples by how far apart their ideal sex frequencies are; in {pr.loc[RE].share_3x_apart:.0%} of real couples one "
       "wants 3x or more what the other does. Partnered adults 25-40, Britain.", PAIR_FOOT, size=(9.5, 6.4), left=0.2,
       panel_title="How far apart couples' ideals are")
bx.set_yticks([])
save(fig, "desire_pairing")

# --------------------------------------------------------------- 4c. sex falls, porn rises, men still want more
fig, axs = plt.subplots(1, 3, figsize=(19, 5.6), gridspec_kw=dict(wspace=0.22))
panel_sex_by_years(axs[0]); panel_porn(axs[1]); panel_want_more(axs[2])
for a_, l_ in zip(axs, "ABC"):
    t = a_.get_title(loc="left"); a_.set_title(""); panel_title(a_, l_, t.split("   ", 1)[1])
header(fig, "In marriage, sex falls, his porn use climbs, and most men keep wanting more",
       "Sex per month by years married, Britain (A); sex and porn per month by relationship length, Aella's survey "
       "(B); share who'd like sex more often by years married, Britain (C)", y=0.92)
footnote(fig, f"A and C: Natsal-3 (Britain 2010-12), married respondents with a known year of marriage (n = "
              f"{int(ym[(ym.outcome == 'sex_per_month')].n.sum()):,}), weighted; each duration bin adjusted to the same "
              "age mix, so the lines show years married rather than ageing; shaded bands are 95% intervals.\nA: occasions "
              "in the last 4 weeks. C: would like sex 'much' or 'a bit' more often, asked of those who had sex in the past "
              "year; single men for comparison. B: redrawn from Aella ('Monogamous men in long-term\nrelationships aren't "
              "doin too hot', aella.substack.com, 2023); values read off her chart. A different sample from A and C, so "
              "compare shapes, not levels.", y=0.0)
NATSAL_YM = (f"Source: Natsal-3 (Britain 2010-12), married respondents with a known year of marriage (n = "
             f"{int(ym[(ym.outcome == 'sex_per_month')].n.sum()):,}), weighted; each duration bin adjusted to the same "
             "age mix, so the lines show years married rather than ageing. Shaded bands are 95% intervals.")
_sm = ym[(ym.outcome == "sex_per_month") & (ym.sex == "men")].set_index("years_married").adj
_wm = ym[(ym.outcome == "want_more") & (ym.sex == "men")].set_index("years_married").adj
single(fig, axs[0], "married_sex_falls",
       f"Married men's sex falls from {_sm.loc[0]:.1f} to {_sm.loc[5.5]:.1f} times a month by years 5-6, then levels off",
       "Sex per month by years married, men and women, age-adjusted. Britain, Natsal-3.",
       NATSAL_YM + " Occasions of sex in the last 4 weeks.", size=(8.5, 6.4),
       panel_title="Sex per month, by years married")
single(fig, axs[1], "porn_climbs", "As sex fades over a relationship, his porn use climbs",
       "Sex and porn use per month by years together, men and women in relationships. Aella's relationships survey.",
       "Source: redrawn from Aella ('Monogamous men in long-term relationships aren't doin too hot', aella.substack.com, "
       "2023); values read off her chart. Her sample is mostly her own followers, so treat levels as indicative.",
       size=(8.5, 6.4), xlab_room=0.95, panel_title="Times a month, by years together")
single(fig, axs[2], "wants_more_by_years",
       f"Most married men want more sex at every stage of marriage ({_wm.loc[5.5]:.0%} by years 5-6); fewer and fewer "
       "women do",
       "Share who'd like sex more often, by years married, age-adjusted. Britain, Natsal-3; single men for comparison.",
       NATSAL_YM + " Would like sex 'much' or 'a bit' more often, asked of those who had sex in the past year.",
       size=(8.5, 6.4), panel_title="Would like sex more often, by years married")
save(fig, "married_sex_porn_want")

# =============================================================== 5. sex-life satisfaction
sat = read("aella_satisfaction_digitised.csv")
fig, (ax, ax2) = plt.subplots(1, 2, figsize=(14.5, 5.2), gridspec_kw=dict(width_ratios=[1.45, 1], wspace=0.22))

DIV = ["#d7261e", "#e8796f", "#f2b8b0", "#e7e5e0", "#8fa9cf", "#4a6ea3", "#1f3a68"]
x = np.arange(7)
ax.bar(x, sat.pct, width=0.72, color=DIV)
for xi, v in zip(x, sat.pct):
    ax.text(xi, v + 0.5, f"{v:.0f}%", ha="center", fontsize=10.5, fontweight="bold", color=INK)
ax.set_xticks(x, ["-3\nstrongly\ndisagree", "-2", "-1", "0\nneutral", "+1", "+2", "+3\nstrongly\nagree"],
              fontsize=9.5)
ax.yaxis.set_major_formatter(ppt); ax.set_ylim(0, 25)
ax.set_ylabel("share of men")
panel_title(ax, "A", "“I'm satisfied with my sex life”")

groups = [("Neutral or\ndissatisfied\n(0 and under)", sat.pct[sat.agreement <= 0].sum(), RED),
          ("Satisfied\n(+1 or +2;\n5-6 of 7)", sat.pct[sat.agreement.isin([1, 2])].sum(), MUTE),
          ("Fully satisfied\n(+3; 7 of 7)", sat.pct[sat.agreement == 3].sum(), MUTE)]
x = np.arange(3)
ax2.bar(x, [g[1] for g in groups], width=0.62, color=[g[2] for g in groups])
for xi, (_, v, _) in zip(x, groups):
    ax2.text(xi, v + 1, f"{v:.0f}%", ha="center", fontsize=13, fontweight="bold", color=INK)
ax2.set_xticks(x, [g[0] for g in groups], fontsize=9.5)
ax2.yaxis.set_major_formatter(ppt); ax2.set_ylim(0, 70)
panel_title(ax2, "B", "Grouped")

header(fig, "Six in ten long-partnered men are neutral or unhappy about their sex life",
       "Straight, monogamous men in relationships of 12+ years, agreement on a -3 to +3 scale", y=0.92)
footnote(fig, "Redrawn from Aella's relationships survey (n = 3,720 men; 'Monogamous men in long-term relationships "
              "aren't doin too hot', aella.substack.com, 2023). Values read off her chart, to within about 0.2 points.\n"
              "Her sample is mostly her own followers, who skew liberal and sexually open, so treat levels as indicative.",
         y=-0.02)
SAT_FOOT = ("Source: redrawn from Aella's relationships survey (n = 3,720 men; 'Monogamous men in long-term "
            "relationships aren't doin too hot', aella.substack.com, 2023). Values read off her chart, to within about "
            "0.2 points. Her sample is mostly her own followers, who skew liberal and sexually open, so treat levels as "
            "indicative.")
single(fig, ax, "satisfaction_scale",
       f"Only {sat.pct[sat.agreement == 3].sum():.0f}% of long-partnered men fully agree they're satisfied with their sex life",
       "Straight, monogamous men in relationships of 12+ years: agreement with “I'm satisfied with my sex life” on a -3 "
       "to +3 scale.", SAT_FOOT, size=(8.5, 6.4), xlab_room=0.95)
single(fig, ax2, "satisfaction_grouped",
       f"{groups[0][1]:.0f}% of long-partnered men are neutral or unhappy about their sex life",
       "Straight, monogamous men in relationships of 12+ years: “I'm satisfied with my sex life”, grouped.", SAT_FOOT,
       size=(7.5, 6.4), xlab_room=0.95, panel_title="“I'm satisfied with my sex life”, grouped")
save(fig, "sex_satisfaction")

# =============================================================== 6. men's lifetime partner distribution
dist = read("bodycount_distribution.csv").set_index("stat").value
cut = read("bodycount_crosscuts.csv")
fig, axes = plt.subplots(1, 3, figsize=(18.5, 5.8), gridspec_kw=dict(width_ratios=[1.15, 0.8, 1.1], wspace=0.62))

ax = axes[0]
qs = [10, 20, 30, 40, 50, 60, 70, 80, 90, 95]
vals = [dist[f"p{q}"] for q in qs]
x = np.arange(len(qs))
ax.bar(x, vals, width=0.68, color=NAVY)
for xi, v in zip(x, vals):
    ax.text(xi, v + 1.2, f"{v:.0f}", ha="center", fontsize=10, fontweight="bold", color=INK)
mean = dist["mean_capped"]
ax.axhline(mean, color=RED, lw=1.6, ls=(0, (4, 3)))
ax.text(-0.4, mean + 9, f"mean {mean:.0f}\n{dist['share_below_mean']:.0%} of men\nare below it",
        color=INK, fontsize=9.5, fontweight="bold", ha="left", va="bottom")
ax.set_xticks(x, [f"{q}th" if q != 50 else "median" for q in qs], fontsize=9)
ax.set_ylim(0, 80); ax.set_ylabel("lifetime female partners")
ax.set_xlabel("percentile of men")
panel_title(ax, "A", "The median man: 6. The 90th percentile: 40")

ax = axes[1]
x = np.arange(5)
shares = [dist[f"fifth{q}_share"] for q in range(1, 6)]
means = [dist[f"fifth{q}_mean"] for q in range(1, 6)]
ax.bar(x, shares, width=0.66, color=[MUTE] * 4 + [RED])
for xi, s_, m_ in zip(x, shares, means):
    ax.text(xi, s_ + 0.015, f"{s_:.0%}", ha="center", fontsize=11, fontweight="bold", color=INK)
    ax.text(xi, s_ + 0.06, f"avg {m_:.0f}", ha="center", fontsize=8.5, color=INK2)
ax.set_xticks(x, ["bottom\nfifth", "2nd", "middle", "4th", "top\nfifth"], fontsize=9)
ax.yaxis.set_major_formatter(pct); ax.set_ylim(0, 0.85); ax.set_xlim(-0.6, 4.6)
ax.set_ylabel("share of all partners men report")
panel_title(ax, "B", f"The top fifth: {shares[-1]:.0%} of the total")

ax = axes[2]
c = cut.iloc[::-1].reset_index(drop=True)
y = np.arange(len(c))
for yi, r_ in zip(y, c.itertuples()):
    hot = r_.family == "appetite"
    col = RED if hot else NAVY
    ax.plot([r_.median_men, r_.top_decile], [yi, yi], color=GRID_C, lw=2.6, zorder=1)
    ax.plot(r_.median_men, yi, "o", ms=8, color=GRAY, zorder=3)
    ax.plot(r_.top_decile, yi, "o", ms=9.5, color=col, zorder=3)
    lo_, hi_ = sorted([r_.median_men, r_.top_decile])
    ax.text(hi_ + 0.025, yi, f"{r_.ratio:.1f}x", va="center", fontsize=9, fontweight="bold",
            color=RED if hot else INK)
ax.set_yticks(y, [t if "Looks" not in t else f"{t} (n={n_})" for t, n_ in zip(c.trait, c.n_top_decile)], fontsize=9.5)
ax.grid(axis="y", visible=False); ax.grid(axis="x", visible=True)
ax.xaxis.set_major_formatter(pct); ax.set_xlim(0, 0.88)
ax.set_xlabel("share of men with this trait")
ax.text(0.0, len(c) + 0.15, "● median men (4-10 partners)", color=GRAY, fontsize=9.5, fontweight="bold")
ax.text(0.0, len(c) - 0.45, "● top 10% (40+)", color=NAVY, fontsize=9.5, fontweight="bold")
ax.set_ylim(-0.7, len(c) + 0.7)
panel_title(ax, "C", "Who the top 10% are: cheaters and buyers, not elites")

header(fig, f"The typical man has had {dist['p50']:.0f} partners; the top fifth average {means[-1]:.0f}",
       "Lifetime female partners, US men aged 40-60: percentiles (A), each fifth's share of the total (B), and "
       "how the top 10% differ from the typical man (C)", y=0.92)
footnote(fig, "GSS 1989-2022, men 40-60 (n = 5,435; older, so counts are close to lifetime), survey-weighted. Partner "
              "counts are self-reported; the mean and B cap answers at 300 so a few implausibly large ones don't dominate.\n"
              "B ranks men by count and splits them into fifths. C: each trait's rate among men at the 40th-60th percentile "
              "(4-10 partners) vs the top 10% (40+); ratios are top / median. Looks were rated only in 2016-22.", y=0.0)
BC_FOOT = ("Source: GSS 1989-2022, men 40-60 (n = 5,435; older, so counts are close to lifetime), survey-weighted. "
           "Partner counts are self-reported; the mean and shares cap answers at 300 so a few implausibly large ones "
           "don't dominate.")
single(fig, axes[0], "bodycount_percentiles",
       f"The median man has had {dist['p50']:.0f} female partners; the 90th percentile, {dist['p90']:.0f}",
       f"Lifetime female partners by percentile, US men aged 40-60. The mean, {mean:.0f}, is above "
       f"{dist['share_below_mean']:.0%} of men.", BC_FOOT, size=(8.5, 6.4),
       panel_title="Lifetime female partners, by percentile of men")
single(fig, axes[1], "bodycount_fifths", f"The top fifth of men account for {shares[-1]:.0%} of all partners men report",
       "Each fifth of US men aged 40-60, ranked by lifetime female partners: its share of the total, and its average.",
       BC_FOOT, size=(7, 6.4), left=0.13, panel_title="Share of all reported partners")
single(fig, axes[2], "bodycount_top10_traits", "The top 10% of men by partner count are cheaters and buyers, not elites",
       "How common each trait is among men with 40+ lifetime female partners (the top 10%) vs men with 4-10 (the "
       "median). US men aged 40-60.",
       BC_FOOT + " Ratios are top / median. Looks were rated only in 2016-22.", size=(8.5, 6.6), left=0.3,
       panel_title="Who the top 10% are")
save(fig, "bodycount_distribution")

# =============================================================== 7. concentration: partners and sex
from matplotlib.patches import Polygon  # noqa: E402

conc = read("concentration.csv")
fig, axes = plt.subplots(1, 2, figsize=(15, 6.6), gridspec_kw=dict(wspace=0.12))


def flow(ax, d, unit, vol_label, people_label):
    small, big = d.iloc[0], d.iloc[1]
    ps, pb = small.top, big.top
    vs, vb = small.share_volume, big.share_volume
    people = [ps, pb - ps, 1 - pb]
    vols = [vs, vb - vs, 1 - vb]
    cols = [RED, NAVY, MUTE]
    X0, X1, W = 0.0, 1.6, 0.42
    top0 = top1 = 1.0
    for h0, h1, colr in zip(people, vols, cols):
        b0, b1 = top0 - h0, top1 - h1
        ax.add_patch(Polygon([(X0 + W, top0), (X1, top1), (X1, b1), (X0 + W, b0)], closed=True, color=colr,
                             alpha=0.16, lw=0))
        ax.bar(X0 + W / 2, h0, bottom=b0, width=W, color=colr, edgecolor=P["SURFACE"], lw=1.2)
        ax.bar(X1 + W / 2, h1, bottom=b1, width=W, color=colr, edgecolor=P["SURFACE"], lw=1.2)
        top0, top1 = b0, b1
    # people labels (left)
    mult_s, mult_b = small.mean_top / small.median_all, big.mean_top / big.median_all
    ax.text(X0 - 0.05, 1 - ps / 2, f"top {ps:.0%}", ha="right", va="center", fontsize=10.5, fontweight="bold", color=INK)
    ax.text(X0 - 0.05, 1 - ps - (pb - ps) / 2, f"next {pb - ps:.0%}", ha="right", va="center", fontsize=10,
            color=INK2)
    ax.text(X0 - 0.05, (1 - pb) / 2, f"other {1 - pb:.0%}", ha="right", va="center", fontsize=10, color=INK2)
    # volume labels (inside + right)
    ax.text(X1 + W / 2, 1 - vs / 2, f"{vs:.0%}", ha="center", va="center", fontsize=15, fontweight="bold",
            color="white")
    ax.text(X1 + W / 2, 1 - vs - (vb - vs) / 2, f"{vb - vs:.0%}", ha="center", va="center", fontsize=12,
            fontweight="bold", color="white")
    ax.text(X1 + W / 2, (1 - vb) / 2, f"{1 - vb:.0%}", ha="center", va="center", fontsize=12, fontweight="bold",
            color=INK)
    ax.text(X1 + W + 0.08, 1 - vs / 2,
            f"top {ps:.0%}: {vs:.0%} of all {unit}\navg {small.mean_top:.0f} = {mult_s:.0f}x the median ({small.median_all:.0f})",
            ha="left", va="center", fontsize=9.5, fontweight="bold", color=INK)
    ax.text(X1 + W + 0.08, 1 - vs - (vb - vs) / 2,
            f"top {pb:.0%} together: {vb:.0%}\navg {big.mean_top:.0f} = {mult_b:.0f}x the median",
            ha="left", va="center", fontsize=9.5, color=INK)
    ax.set_xticks([X0 + W / 2, X1 + W / 2], [people_label, vol_label], fontsize=10)
    ax.set_xlim(-0.75, 3.75); ax.set_ylim(0, 1.0)
    ax.set_yticks([]); ax.grid(False)


flow(axes[0], conc[conc.measure == "lifetime female partners"].sort_values("top"), "partners",
     "share of all\nfemale partners", "share of\nmen")
panel_title(axes[0], "A", "Lifetime partners: the top 10% of men report over half")
flow(axes[1], conc[conc.measure == "sex in the last 4 weeks"].sort_values("top"), "sex",
     "share of all sex\nhad last month", "share of\npeople")
panel_title(axes[1], "B", "Sex last month: the top 10% have over 40% of it")

header(fig, "A small minority accounts for a big share of the sex",
       "Men ranked by lifetime female partners, US (A); everyone ranked by how often they had sex in the last 4 weeks, "
       "Britain (B)", y=0.92)
nA = int(conc[conc.measure == "lifetime female partners"].n.iloc[0])
nB = int(conc[conc.measure == "sex in the last 4 weeks"].n.iloc[0])
footnote(fig, f"A: GSS 1989-2022, men 40-60 (n = {nA:,}), survey-weighted, partner counts capped at 300 (uncapped, "
              "the top 10% and 5% hold 57% and 43%). B: Natsal-3 (Britain 2010-12), all respondents 16-74\n"
              f"(n = {nB:,}), weighted; occasions of sex in the last 4 weeks. Each person's own report counts, so a "
              "couple's sex appears once for each partner; men and women give nearly the same shares.",
         y=0.0)
_cA = conc[conc.measure == "lifetime female partners"].sort_values("top").iloc[1]
_cB = conc[conc.measure == "sex in the last 4 weeks"].sort_values("top").iloc[1]
single(fig, axes[0], "concentration_partners",
       f"The top {_cA.top:.0%} of men report {_cA.share_volume:.0%} of all female partners",
       "US men aged 40-60 ranked by lifetime female partners, and their share of all the partners men report.",
       f"Source: GSS 1989-2022, men 40-60 (n = {nA:,}), survey-weighted, partner counts capped at 300 (uncapped, the "
       "top 10% and 5% hold 57% and 43%).", size=(8.5, 6.6), left=0.06,
       panel_title="Lifetime female partners")
single(fig, axes[1], "concentration_sex",
       f"The top {_cB.top:.0%} of people have {_cB.share_volume:.0%} of all the sex",
       "Everyone in Britain aged 16-74 ranked by how often they had sex in the last 4 weeks, and their share of all of it.",
       f"Source: Natsal-3 (Britain 2010-12), all respondents 16-74 (n = {nB:,}), weighted; occasions of sex in the "
       "last 4 weeks. Each person's own report counts, so a couple's sex appears once for each partner; men and women "
       "give nearly the same shares.", size=(8.5, 6.6), left=0.06, panel_title="Sex in the last 4 weeks")
save(fig, "concentration")

# =============================================================== 8. who has the most sex: top band vs median band
fr = read("sexfreq_top_vs_median.csv")
ORDER = ["Lifetime partners", "Partners in the last year", "Bachelor's degree+", "Currently married",
         "Income percentile", "Job prestige percentile", "Height (inches)", "Looks rating (1-5)"]
fig, axes = plt.subplots(2, 4, figsize=(16.5, 8.8), gridspec_kw=dict(wspace=0.38, hspace=0.5))
fig.subplots_adjust(top=0.80)
GRP = [("about once a week", GRAY, -0.14), ("more than 3 times a week", NAVY, 0.14)]
for ax, (i, trait) in zip(axes.flat, enumerate(ORDER)):
    d = fr[fr.trait == trait]
    kind = d.kind.iloc[0]
    fmt = (lambda v: f"{v:.0%}") if kind == "share" else (lambda v: f"{v:.1f}" if v < 10 or "inches" in trait
                                                         or "1-5" in trait else f"{v:.0f}")
    for j, sx in enumerate(["men", "women"]):
        for grp, colr, dx in GRP:
            r_ = d[(d.sex == sx) & (d.group == grp)].iloc[0]
            ax.plot([j + dx, j + dx], [r_.lo, r_.hi], color=colr, lw=1.6, alpha=0.6)
            ax.plot(j + dx, r_.value, "o", ms=9, color=colr, zorder=3)
            ax.text(j + dx + (0.1 if dx > 0 else -0.1), r_.value, fmt(r_.value), va="center",
                    ha="left" if dx > 0 else "right", fontsize=9, fontweight="bold" if dx > 0 else "normal",
                    color=INK if dx > 0 else INK2)
    ax.set_xticks([0, 1], ["men", "women"], fontsize=9.5)
    ax.set_xlim(-0.65, 1.65)
    if kind == "share":
        ax.yaxis.set_major_formatter(pct)
    lo, hi = d.lo.min(), d.hi.max(); pad = (hi - lo) * 0.18
    ax.set_ylim(max(0, lo - pad) if kind != "mean" or "inches" not in trait else lo - pad, hi + pad)
    n_top = int(d[d.group == GRP[1][0]].n.min())
    title = trait + (f"  (2022 only, n={n_top})" if "inches" in trait else f"  (2016-22)" if "1-5" in trait else "")
    ax.set_title(f"{chr(65 + i)}   {title}", loc="left", fontsize=10.5, fontweight="bold", color=INK, pad=8)
fig.text(0.01, 0.875, "●  about once a week (the median)", color=GRAY, fontsize=10.5, fontweight="bold")
fig.text(0.25, 0.875, "●  more than 3 times a week (top ~7%)", color=NAVY, fontsize=10.5, fontweight="bold")
header(fig, "The people having the most sex aren't the elite: fewer degrees, less money, twice the partners",
       "US adults 25-60 having sex more than 3 times a week, against those having it about once a week, "
       "compared at the same age", y=0.89)
footnote(fig, "GSS 1989-2022, survey-weighted. 'More than 3 times a week' is the survey's top frequency band: 8% of men "
              "and 6% of women, so this is the top ~7%, not a finer top 3-5%. The top band is 4 years younger,\n"
              "so every value is regression-adjusted to the same age mix (lines: 95% intervals). Income and prestige "
              "are percentiles within year and sex. Lifetime partners are opposite-sex, capped at 300; last-year "
              "partners score\nthe 5-10, 11-20 and 21-100 bands at 7.5, 15.5 and 60.5. Height was asked only in "
              "2022 and looks only in 2016-22, so those two rest on small samples.", y=0.02)


def _fv(trait, sex, grp):
    return fr[(fr.trait == trait) & (fr.sex == sex) & (fr.group == grp)].value.iloc[0]


TOPB, MEDB = GRP[1][0], GRP[0][0]
MS_FOOT = ("Source: GSS 1989-2022, survey-weighted. 'More than 3 times a week' is the survey's top frequency band (8% "
           "of men and 6% of women); the top band is 4 years younger, so every value is regression-adjusted to the "
           "same age mix (lines: 95% intervals). Income and prestige are percentiles within year and sex. Lifetime "
           "partners are opposite-sex, capped at 300.")
MS_SUB = "US adults 25-60 having sex more than 3 times a week vs about once a week, compared at the same age."
MS_TITLES = {
    "Lifetime partners": lambda t, m, tw, mw: f"The people having the most sex have about twice the lifetime partners: "
                                              f"{t:.0f} vs {m:.0f} for men",
    "Partners in the last year": lambda t, m, tw, mw: f"Men having the most sex had {t:.1f} partners last year, vs "
                                                      f"{m:.1f} for the median",
    "Bachelor's degree+": lambda t, m, tw, mw: f"The people having the most sex are less likely to have a degree: "
                                               f"{t:.0%} vs {m:.0%}",
    "Currently married": lambda t, m, tw, mw: f"The people having the most sex are less often married: {t:.0%} vs "
                                              f"{m:.0%} of men",
    "Income percentile": lambda t, m, tw, mw: f"The people having the most sex earn less: men at the {t:.0f}th income "
                                              f"percentile vs the {m:.0f}th",
    "Job prestige percentile": lambda t, m, tw, mw: f"The people having the most sex have lower-prestige jobs: "
                                                    f"{tw:.0f}th vs {mw:.0f}th percentile for women",
    "Height (inches)": lambda t, m, tw, mw: f"Men having the most sex are barely taller: {t:.1f} vs {m:.1f} inches",
    "Looks rating (1-5)": lambda t, m, tw, mw: f"Looks barely differ for the people having the most sex: {t:.1f} vs "
                                               f"{m:.1f} of 5 for men",
}
MS_EXTRA = {"Partners in the last year": " Last-year partners score the 5-10, 11-20 and 21-100 bands at 7.5, 15.5 and "
                                         "60.5.",
            "Height (inches)": " Height was asked only in 2022, so this rests on a small sample.",
            "Looks rating (1-5)": " Looks (interviewer-rated) were asked only in 2016-22, so this rests on a small "
                                  "sample."}
for ax_, trait in zip(axes.flat, ORDER):
    single(fig, ax_, "most_sex_" + trait.split(" (")[0].lower().replace("'", "").replace("+", "").replace(" ", "_"),
           MS_TITLES[trait](_fv(trait, "men", TOPB), _fv(trait, "men", MEDB), _fv(trait, "women", TOPB),
                            _fv(trait, "women", MEDB)),
           MS_SUB, MS_FOOT + MS_EXTRA.get(trait, ""), size=(7, 6.6), left=0.14,
           legend_items=[("about once a week (the median)", GRAY), ("more than 3 times a week (top ~7%)", NAVY)])
save(fig, "most_sex_profile")

# =============================================================== 9. men by segment: all vs BA+ vs single BA+
sg = read("sexfreq_segments_men.csv")
SEGS = ["All men 25-60", "BA+ men 25-60", "Single BA+ men 20-35"]
ORDER9 = ["Lifetime partners", "Partners in the last year", "Income percentile", "Job prestige percentile",
          "Currently married", "Height (inches)", "Looks rating (1-5)"]
MIN_N = 20
fig, axes = plt.subplots(2, 4, figsize=(17.5, 9.0), gridspec_kw=dict(wspace=0.36, hspace=0.62))
fig.subplots_adjust(top=0.80)
for ax, (i, trait) in zip(axes.flat, enumerate(ORDER9)):
    d = sg[sg.trait == trait]
    kind = d.kind.iloc[0]
    fmt = (lambda v: f"{v:.0%}") if kind == "share" else (
        lambda v: f"{v:.1f}" if ("inches" in trait or "1-5" in trait or v < 10) else f"{v:.0f}")
    shown = d[d.segment.isin([s_ for s_ in SEGS if (d[(d.segment == s_) & (d.group == "top band")].n >= MIN_N).any()])]
    for j, seg in enumerate(SEGS):
        dd = d[d.segment == seg]
        if dd.empty:
            ax.text(j, 0.5, "n/a\n(all single)", transform=ax.get_xaxis_transform(), ha="center", va="center",
                    fontsize=8.5, color=MUTED)
            continue
        n_top = int(dd[dd.group == "top band"].n.iloc[0])
        if n_top < MIN_N:
            ax.text(j, 0.5, f"too few\n({n_top} top-band\nmen)", transform=ax.get_xaxis_transform(), ha="center",
                    va="center", fontsize=8.5, color=MUTED)
            continue
        for grp, colr, dx in [("median band", GRAY, -0.15), ("top band", NAVY, 0.15)]:
            r_ = dd[dd.group == grp].iloc[0]
            ax.plot([j + dx, j + dx], [r_.lo, r_.hi], color=colr, lw=1.6, alpha=0.6)
            ax.plot(j + dx, r_.value, "o", ms=8.5, color=colr, zorder=3)
            ax.text(j + dx + (0.09 if dx > 0 else -0.09), r_.value, fmt(r_.value), va="center",
                    ha="left" if dx > 0 else "right", fontsize=8.5, fontweight="bold" if dx > 0 else "normal",
                    color=INK if dx > 0 else INK2)
    ax.set_xticks(range(3), ["All men\n25-60", "BA+ men\n25-60", "Single BA+\nmen 20-35"], fontsize=8.8)
    ax.set_xlim(-0.6, 2.6)
    if kind == "share":
        ax.yaxis.set_major_formatter(pct)
    if len(shown):
        lo, hi = shown.lo.min(), shown.hi.max(); pad = (hi - lo) * 0.2
        ax.set_ylim(lo - pad if "inches" in trait or "1-5" in trait else max(0, lo - pad), hi + pad)
    ax.set_title(f"{chr(65 + i)}   {trait}", loc="left", fontsize=10.5, fontweight="bold", color=INK, pad=8)
last = axes.flat[-1]
last.axis("off")
mb = sg.drop_duplicates(["segment", "group"]).set_index(["segment", "group"])
lines = ["Comparison bands (each segment's own):"]
LAB = {4: "about once a week", 3: "2-3 times a month", 6: "more than 3 times a week"}
for seg in SEGS:
    m_, t_ = mb.loc[(seg, "median band")], mb.loc[(seg, "top band")]
    lines.append(f"{seg}: median = {LAB[int(m_.band)]};\n   top = {LAB[int(t_.band)]} ({t_.band_share:.0%} of men)")
last.text(0.0, 0.95, "\n".join(lines), fontsize=9, color=INK2, va="top", ha="left", linespacing=1.5,
          transform=last.transAxes)
fig.text(0.01, 0.875, "●  median band", color=GRAY, fontsize=10.5, fontweight="bold")
fig.text(0.12, 0.875, "●  top band (more than 3 times a week)", color=NAVY, fontsize=10.5, fontweight="bold")
header(fig, "Among single college men, the ones having the most sex aren't worse off; in the general population they are",
       "Men having sex more than 3 times a week vs their segment's median, compared at the same age: all men, "
       "college graduates, and single college graduates 20-35", y=0.89)
footnote(fig, "GSS 1989-2022, men, survey-weighted, regression-adjusted to each segment's age mix (lines: 95% "
              "intervals). Single = never married, divorced or separated. Income and prestige are percentiles "
              "within year among men.\nLifetime partners capped at 300. Height (2022 only) and looks (2016-22) "
              f"are not drawn where fewer than {MIN_N} top-band men have them. Single BA+ men's looks point the "
              "same way (4.1 vs 3.0 of 5), but on 4 men.", y=0.02)
save(fig, "most_sex_by_segment")

# =============================================================== 10. men's cheating: volume, age x cohort, age x income
op_df = read("cheating_outside_partners.csv").set_index("stat")
op = op_df.value
dv = read("cheating_divorce.csv")
ac = read("cheating_by_age.csv")


def stacked_flow(ax, left, right, cols, left_labels, right_notes, left_title, right_title):
    X0, X1, W = 0.0, 1.6, 0.42
    t0 = t1 = 1.0
    for h0, h1, colr, ll, rn in zip(left, right, cols, left_labels, right_notes):
        b0, b1 = t0 - h0, t1 - h1
        ax.add_patch(Polygon([(X0 + W, t0), (X1, t1), (X1, b1), (X0 + W, b0)], closed=True, color=colr, alpha=0.16,
                             lw=0))
        ax.bar(X0 + W / 2, h0, bottom=b0, width=W, color=colr, edgecolor=P["SURFACE"], lw=1.2)
        ax.bar(X1 + W / 2, h1, bottom=b1, width=W, color=colr, edgecolor=P["SURFACE"], lw=1.2)
        ax.text(X0 - 0.05, (t0 + b0) / 2, ll, ha="right", va="center", fontsize=9.5, color=INK)
        ax.text(X1 + W / 2, (t1 + b1) / 2, f"{h1:.0%}", ha="center", va="center", fontsize=12, fontweight="bold",
                color="white" if colr != MUTE else INK)
        ax.text(X1 + W + 0.07, (t1 + b1) / 2, rn, ha="left", va="center", fontsize=9, color=INK2)
        t0, t1 = b0, b1
    ax.set_xticks([X0 + W / 2, X1 + W / 2], [left_title, right_title], fontsize=9.5)
    ax.set_xlim(-1.25, 3.3); ax.set_ylim(0, 1); ax.set_yticks([]); ax.grid(False)


fig, axes = plt.subplots(1, 3, figsize=(18.5, 6.4), gridspec_kw=dict(width_ratios=[1.25, 1, 1], wspace=0.3))
one, top20 = op["share_cheaters_exactly_one"], 0.20
held_one, held_top = op["partners_held_by_one_partner_cheaters"], op["partners_held_by_top20"]
stacked_flow(axes[0], [top20, 1 - top20 - one, one], [held_top, 1 - held_top - held_one, held_one], [RED, NAVY, MUTE],
             ["top 20%\n(the serial\ncheaters)", "the rest", f"exactly one\noutside partner\n({one:.0%})"],
             ["", "", ""], "share of\ncheating husbands", "share of all\noutside partners")
dm = dv[dv.sex == "men"].set_index("group").ever_divorced
axes[0].text(1.6 + 0.42 + 0.07, 0.5, f"Cheaters' marriages\nend twice as often:\n{dm['cheated']:.0%} of cheating men\n"
             f"have divorced vs\n{dm['faithful']:.0%} of faithful men", fontsize=9.5, color=INK, fontweight="bold",
             va="center")
panel_title(axes[0], "A", "Half of cheating husbands have one outside partner")

COH_COL = {"born 1930-44": "#c9c7c1", "born 1945-59": "#8a8984", "born 1960-74": pb.NAVY_RAMP[1],
           "born 1975-89": NAVY}
INC_COL = {"bottom third": "#8a8984", "middle third": pb.NAVY_RAMP[0], "top third": NAVY}
AGES = ["25-34", "35-44", "45-54", "55-64"]
for ax, split, colmap, letter, title in [(axes[1], "cohort", COH_COL, "B", "Within the younger generations it climbs with age"),
                                         (axes[2], "income", INC_COL, "C", "...and in every income third, through the 40s")]:
    for grp, colr in colmap.items():
        d = ac[(ac.split == split) & (ac.group == grp)].copy()
        d["x"] = d.age_band.map({a: i for i, a in enumerate(AGES)})
        d = d.sort_values("x")
        ax.fill_between(d.x, d.lo, d.hi, color=colr, alpha=0.12, lw=0)
        ax.plot(d.x, d.ever_cheated, color=colr, lw=2.6, marker="o", ms=6)
        ax.text(d.x.iloc[-1] + 0.1, d.ever_cheated.iloc[-1], grp, fontsize=9, fontweight="bold", va="center",
                color=INK if colr in (NAVY, pb.NAVY_RAMP[1]) else INK2)
    ax.set_xticks(range(4), AGES); ax.set_xlim(-0.3, 4.4)
    ax.set_ylim(0, 0.4); ax.yaxis.set_major_formatter(pct)
    ax.set_xlabel("age"); ax.set_ylabel("ever cheated while married")
    panel_title(ax, letter, title)

header(fig, "Most cheating husbands gain a single partner, and cheating climbs with age at every income",
       "How outside partners are spread across married men who had one last year (A); share of ever-married men who "
       "have ever cheated, by age (B, C)", y=0.92)
footnote(fig, f"GSS, men, survey-weighted. A: currently married men 25-60, 1988-2022; outside partners = partners in "
              f"the last year minus the wife ({op['share_married_men_with_outside_partner']:.1%} had any; n = "
              f"{int(op_df.n['share_cheaters_exactly_one'])} men with an outside partner); divorce: ever-married men 25-70, 1991-2022.\nB, C: ever-married men 25-64, "
              "1991-2022 (shaded: 95% intervals; cells under 60 men dropped); income thirds ranked within survey year. "
              "'Ever cheated' is undated, so it also rises simply\nwith more years married; the cohort and income splits "
              "rule out generation and earnings, not that. The two older generations are flat with age but sit higher: "
              "cheating has fallen over time.", y=0.0)
CH_FOOT = ("Source: GSS 1991-2022, ever-married men 25-64, survey-weighted (shaded: 95% intervals; cells under 60 men "
           "dropped). 'Ever cheated' is undated, so it also rises simply with more years married; the splits rule out "
           "generation and earnings, not that.")
single(fig, axes[0], "cheating_one_partner",
       f"{one:.0%} of cheating husbands have one outside partner; the top 20% hold {held_top:.0%} of them all",
       "How outside partners are spread across married US men who had one in the last year.",
       f"Source: GSS, currently married men 25-60, 1988-2022, survey-weighted; outside partners = partners in the last "
       f"year minus the wife ({op['share_married_men_with_outside_partner']:.1%} had any; n = "
       f"{int(op_df.n['share_cheaters_exactly_one'])} men with an outside partner). Divorce: ever-married men 25-70, "
       "1991-2022.", size=(8.5, 6.6), left=0.06, panel_title="Married men with an outside partner last year")
single(fig, axes[1], "cheating_by_age_cohort",
       "Among younger generations of husbands, having ever cheated climbs with age",
       "Share of ever-married US men who have ever cheated while married, by age and birth cohort.",
       CH_FOOT + " The two older generations are flat with age but sit higher: cheating has fallen over time.",
       size=(8, 6.4), panel_title="Ever cheated while married, by birth cohort")
single(fig, axes[2], "cheating_by_age_income",
       "Having ever cheated climbs with age in every income third, through the 40s",
       "Share of ever-married US men who have ever cheated while married, by age and income third.",
       CH_FOOT + " Income thirds ranked within survey year.", size=(8, 6.4),
       panel_title="Ever cheated while married, by income third")
save(fig, "cheating_men")

# =============================================================== 11. women's cheating as mate switching
ov = read("natsal_next_began_before_end.csv")
tr = read("mate_switch_trading_up.csv")
fig, axes = plt.subplots(1, 3, figsize=(16.5, 5.8), gridspec_kw=dict(wspace=0.3))


def pair_bars(ax, df, val, letter, title, ylab, ymax):
    x = np.arange(2)
    for i, (grp, dx) in enumerate([("cheated", -0.2), ("faithful", 0.2)]):
        d = df[df.group == grp].set_index("sex").loc[["women", "men"]]
        cols = [RED if (grp == "cheated") else MUTE, NAVY if grp == "cheated" else MUTE]
        ax.bar(x + dx, d[val], width=0.38, color=cols)
        errbars(ax, x + dx, d[val], d.lo, d.hi)
        for xi, v, hi in zip(x + dx, d[val], d.hi):
            ax.text(xi, hi + ymax * 0.02, f"{v:.0%}", ha="center", fontsize=10.5, fontweight="bold", color=INK)
        for xi in x + dx:
            ax.text(xi, ymax * 0.02, grp, ha="center", fontsize=8, rotation=90, va="bottom",
                    color="white" if grp == "cheated" else INK2)
    ax.set_xticks(x, ["women", "men"], fontsize=10)
    ax.set_ylim(0, ymax); ax.yaxis.set_major_formatter(pct); ax.set_ylabel(ylab)
    panel_title(ax, letter, title)


pair_bars(axes[0], dv, "ever_divorced", "A", "Cheating goes with the marriage ending", "ever divorced", 0.85)

ax = axes[1]
x = np.arange(2)
d = ov[ov.subset == "all ended marriages"].set_index("sex").loc[["women", "men"]]
ax.bar(x, d.began_before_end, width=0.5, color=[RED, NAVY])
errbars(ax, x, d.began_before_end, d.lo, d.hi)
for xi, v, hi in zip(x, d.began_before_end, d.hi):
    ax.text(xi, hi + 0.012, f"{v:.0%}", ha="center", fontsize=11, fontweight="bold", color=INK)
ax.set_xticks(x, ["women", "men"], fontsize=10); ax.set_ylim(0, 0.5); ax.yaxis.set_major_formatter(pct)
ax.set_ylabel("next relationship began before the marriage ended")
panel_title(ax, "B", "A third of the time, he was already there")

pair_bars(axes[2], tr, "new_spouse_ba", "C", "A modest step up in the next husband, women only",
          "remarried: current spouse has a degree", 0.45)

header(fig, "Women's cheating looks like mate switching: the marriage ends, and often the next man is already there",
       "Divorce among people who have cheated vs not (A); next relationship already underway (B); the new spouse's "
       "education after a remarriage (C)", y=0.92)
w_ov = ov.set_index(["sex", "subset"]).began_before_end
footnote(fig, "A, C: GSS 1991-2022, ever-married people 25-70, survey-weighted, bootstrap 95% intervals; cheating "
              "(EVSTRAY) is undated, so these are associations, not sequences. C compares the current spouse of people "
              "remarried after a\ndivorce; the women's gap (28% vs 23%) has overlapping intervals. B: Natsal-3 (Britain "
              f"2010-12), people whose last marriage ended (n = {int(d.n.sum()):,}), year-level timing. Where "
              f"unfaithfulness was cited, women's overlap was {w_ov[('women', 'ended by unfaithfulness')]:.0%}\n"
              f"against {w_ov[('women', 'ended for other reasons')]:.0%} otherwise; the checklist doesn't say whose "
              "unfaithfulness it was, so it is usually the husband's when a woman cites it.", y=0.0)
save(fig, "cheating_women_switching")

# =============================================================== 12. rich high-count men: faithful or not
ar = read("top_decile_archetypes.csv")
LAB = {"cheater": "Cheater\n(ever cheated\nwhile married)", "never married": "Never\nmarried",
       "faithful, divorced": "Faithful,\nbut divorced", "faithful, never divorced": "Faithful,\nnever divorced"}
cut, n_rt = ar.cutoff.iloc[0], int(ar.n_rich_top.sum())
fig, axes = plt.subplots(1, 2, figsize=(15, 5.9), gridspec_kw=dict(wspace=0.32))
y = np.arange(len(ar))[::-1]


def pair_share(ax, other, other_lab, red_arch, xmax):
    for yi, r in zip(y, ar.itertuples()):
        ax.barh(yi + 0.19, r.share_rich_top, height=0.36, color=RED if r.archetype == red_arch else NAVY)
        ax.barh(yi - 0.19, getattr(r, f"share_{other}"), height=0.36, color=MUTE)
        ax.text(r.share_rich_top + 0.008, yi + 0.19, f"{r.share_rich_top:.0%}  (n={r.n_rich_top})", va="center",
                fontsize=10, fontweight="bold", color=INK)
        ax.text(getattr(r, f"share_{other}") + 0.008, yi - 0.19, f"{getattr(r, f'share_{other}'):.0%}", va="center",
                fontsize=9.5, color=INK2)
    ax.set_yticks(y, [LAB[a] for a in ar.archetype], fontsize=9.5)
    ax.set_xlim(0, xmax); ax.xaxis.set_major_formatter(pct); ax.grid(axis="y", visible=False)
    ax.set_xlabel("share of the group")
    ax.text(xmax, y[1] + 0.19, f"■ rich men with {cut:.0f}+ partners", color=NAVY, fontsize=9.5, fontweight="bold",
            ha="right", va="center")
    ax.text(xmax, y[1] - 0.19, "■ " + other_lab, color=INK2, fontsize=9.5, fontweight="bold", ha="right", va="center")


ch = ar.set_index("archetype")
pair_share(axes[0], "rich_rest", f"rich men with fewer partners", "cheater", 0.75)
panel_title(axes[0], "A", f"Vs equally rich men: cheaters {ch.loc['cheater', 'share_rich_top'] / ch.loc['cheater', 'share_rich_rest']:.1f}x as common")
pair_share(axes[1], "all_top", f"all men with {cut:.0f}+ partners", "never married", 0.75)
panel_title(axes[1], "B", "Vs all men with that many partners: bachelors vanish")

header(fig, f"Rich men with {cut:.0f}+ partners nearly all marry: a third cheated, a third are faithful, never-divorced husbands",
       f"Men 25-65 in the top 10% of own income with {cut:.0f}+ lifetime female partners (about "
       f"{ar.rich_top_share_of_men.iloc[0]:.0%} of men, n = {n_rt}), by marital and fidelity history. US, GSS 1989-2024",
       y=0.92)
footnote(fig, f"GSS 1989-2024, men 25-65, weighted. {cut:.0f}+ partners = top 10% of men by lifetime female partners "
              "(weighted 90th percentile). Rich = top 10% of own income, ranked within each survey year. Cheater = "
              "ever had sex with someone other than his\nwife while married. Divorced = currently or ever divorced. "
              "GSS 2010-2024 alone has only 36 such men, with the same pattern (cheaters 27% vs 14% of equally rich "
              "men, never married 6%,\nfaithful and never divorced 53%). Fidelity is self-reported, so cheating is "
              "probably undercounted.", y=0.0)
AR_FOOT = (f"Source: GSS 1989-2024, men 25-65, weighted. {cut:.0f}+ partners = top 10% of men by lifetime female "
           "partners. Rich = top 10% of own income, ranked within each survey year. Cheater = ever had sex with someone "
           "other than his wife while married. Divorced = currently or ever divorced. Fidelity is self-reported, so "
           "cheating is probably undercounted.")
AR_SUB = (f"Men 25-65 in the top 10% of own income with {cut:.0f}+ lifetime female partners (about "
          f"{ar.rich_top_share_of_men.iloc[0]:.0%} of men, n = {n_rt}), by marital and fidelity history. US.")
single(fig, axes[0], "rich_30plus_cheaters",
       f"Rich men with {cut:.0f}+ partners are "
       f"{ch.loc['cheater', 'share_rich_top'] / ch.loc['cheater', 'share_rich_rest']:.1f}x as likely to have cheated as "
       "equally rich men", AR_SUB, AR_FOOT, size=(8.5, 6.6), left=0.17,
       panel_title=f"vs rich men with fewer partners")
single(fig, axes[1], "rich_30plus_marry",
       f"Rich men with {cut:.0f}+ partners almost all marry: {ch.loc['never married', 'share_rich_top']:.0%} never "
       f"have, vs {ch.loc['never married', 'share_all_top']:.0%} of all men with that many",
       AR_SUB, AR_FOOT, size=(8.5, 6.6), left=0.17, panel_title=f"vs all men with {cut:.0f}+ partners")
save(fig, "top_decile_archetypes")


# =============================================================== 13. orgasm by couple type (Frederick et al. 2018)
# One panel: Frederick's distribution, with two independent surveys alongside.
fo = read("frederick_orgasm.csv")
ga = read("garcia2014_orgasm.csv").set_index("group")
nt = read("natsal_orgasm_trouble.csv")
nt = nt[nt.n.notna()].set_index("group")
LABO = {"heterosexual women": "Women with men", "lesbian women": "Women with women", "gay men": "Men with men",
        "heterosexual men": "Men with women"}
fig, ax = plt.subplots(figsize=(14, 5.6))
y = np.arange(len(fo))[::-1] * 1.1
SEG = [("never", "never", pb.GRAYS[2]), ("rarely", "rarely", pb.GRAYS[1]), ("half", "half the time", pb.GRAYS[0]),
       ("usually", "usually", "#8fa9cf"), ("always", "always", NAVY)]
C1, C2, C3 = 108, 126, 144
for yi, r in zip(y, fo.itertuples()):
    left = 0
    for col, _, c in SEG:
        v = getattr(r, col)
        ax.barh(yi, v, left=left, height=0.66, color=c, edgecolor=P["SURFACE"], lw=0.8)
        if v >= 6:
            ax.text(left + v / 2, yi, f"{v}", ha="center", va="center", fontsize=9.5, color="white",
                    fontweight="bold" if col == "always" else "normal")
        left += v
    hl = r.group == "heterosexual women"
    ax.text(C1, yi, f"{r.usually_always_text}%", va="center", ha="center", fontsize=13, fontweight="bold",
            color=RED if hl else INK)
    ax.text(C2, yi, f"{ga.loc[r.group, 'pct_of_time']:.0f}%", va="center", ha="center", fontsize=11.5,
            fontweight="bold", color=INK)
    ax.text(C3, yi, f"{nt.loc[r.group, 'orgasm_trouble']:.0%}", va="center", ha="center", fontsize=11.5,
            fontweight="bold", color=INK)
top = y[0] + 0.55
for xc, lab in [(C1, "usually or\nalways"), (C2, "% of the time,\nsingles"), (C3, "3+ months of\norgasm trouble")]:
    ax.text(xc, top, lab, fontsize=9, color=INK2, ha="center", va="bottom", linespacing=1.2)
for xc, lab in [(C1, "Frederick 2018"), (C2, "Garcia 2014"), (C3, "Natsal-3, UK")]:
    ax.text(xc, top + 0.62, lab, fontsize=9.5, color=INK, fontweight="bold", ha="center", va="bottom")
ax.set_yticks(y, [f"{LABO[g]}\n(n = {n:,})" for g, n in zip(fo.group, fo.n)], fontsize=10.5)
ax.set_xlim(0, 152); ax.set_xticks([0, 25, 50, 75, 100], ["0%", "25%", "50%", "75%", "100%"])
ax.grid(axis="y", visible=False)
x0 = 0
for col, lab, c in SEG:
    ax.text(x0, top, "■", color=c, fontsize=11, va="bottom")
    ax.text(x0 + 2.4, top + 0.01, lab, color=INK2, fontsize=9, va="bottom")
    x0 += 12 if col != "half" else 17
ax.set_xlabel("Frederick 2018: how often you orgasm when sexually intimate (past month, % of group)", x=0.33)
ax.set_ylim(y[-1] - 0.85, top + 1.0)
for xc in [C1 - 8, C2 - 9, C3 - 9]:
    ax.axvline(xc, color=P["GRID"], lw=0.8, ymax=0.97)

header(fig, "Women orgasm far less often with men: 65% usually do, vs 86% with women and about 90% of men",
       "Own orgasm frequency by couple type. Three surveys agree on the order: women with men are the outlier, and "
       "men with men sit a little below men with women", y=0.93)
footnote(fig, "Sources: Frederick, St. John, Garcia & Lloyd (2018), Archives of Sexual Behavior 47:273-288, online "
              "sample of 52,588 US adults 18-65 in relationships, values as printed (Figure 1; totals from the text). "
              "Garcia,\nLloyd, Wallen & Fisher (2014), J Sex Med 11:2645-52: mean % of the time 6,151 US singles orgasm "
              "with a familiar partner. Natsal-3 (UK probability sample, 2010-12):\nno orgasm or a long time to orgasm "
              "despite arousal for 3+ months in the past year, by sex of most recent partner (n = 124 women and 135 men "
              "with a same-sex partner; lower is better).\nShares are of people, not encounters: 65% of heterosexual women "
              "usually or always orgasm. Groups by self-identified orientation (Natsal: partner's sex).", y=0.0)
save(fig, "orgasm_by_couple_type")

# --------------------------------------------------------------- 13b. usually-or-always only: one outlier, one cluster
fig, ax = plt.subplots(figsize=(10, 6.2))
order = ["heterosexual women", "lesbian women", "gay men", "heterosexual men"]
fu = fo.set_index("group").loc[order]
xs = [0, 1.6, 2.6, 3.6]
cols = [RED, NAVY, NAVY, NAVY]
ax.bar(xs, fu.usually_always_text, width=0.72, color=cols)
for xi, v in zip(xs, fu.usually_always_text):
    ax.text(xi, v + 1.5, f"{v}%", ha="center", fontsize=15, fontweight="bold", color=INK)
ax.set_xticks(xs, [LABO[g].replace(" with ", "\nwith ") for g in order], fontsize=11)
lo_, hi_ = fu.usually_always_text.iloc[1:].min(), fu.usually_always_text.max()
yb = 107
ax.plot([1.6 - 0.36, 3.6 + 0.36], [yb, yb], color=INK2, lw=1.2)
for xe in [1.6 - 0.36, 3.6 + 0.36]:
    ax.plot([xe, xe], [yb, yb - 2.5], color=INK2, lw=1.2)
ax.text(2.6, yb + 1.8, f"Everyone else: {lo_}-{hi_}%", ha="center", fontsize=12, fontweight="bold", color=INK)
ax.set_ylim(0, 118); ax.set_yticks([0, 25, 50, 75, 100]); ax.yaxis.set_major_formatter(ppt)
ax.set_xlim(-0.7, 4.3); ax.grid(axis="x", visible=False)
ax.set_ylabel("usually or always orgasm when sexually intimate")
header(fig, "Women with men are the outlier: 65% usually orgasm, everyone else ~90%",
       "Share who usually or always orgasm when sexually intimate (past month), by couple type. US adults 18-65 in "
       "relationships", y=0.93)
footnote(fig, "Source: Frederick, St. John, Garcia & Lloyd (2018), Archives of Sexual Behavior 47:273-288, online sample "
              "of 52,588 US adults 18-65 in relationships (NBCNews.com),\nnot a probability survey; values as printed in "
              "the text. Groups by self-identified orientation: 'women with men' are heterosexual women, and so on. "
              "Shares are of\npeople, not of encounters. The same order holds in Garcia et al. (2014; US singles) and "
              "Natsal-3 (UK probability sample).", y=0.0)
save(fig, "orgasm_usually_always")


# --------------------------------------------------------------- 13c. orgasms per session: delivered vs possible
oc = read("orgasm_capacity.csv")
fig, ax = plt.subplots(figsize=(13, 5.4))
yv = np.arange(len(oc))[::-1]
COLS = {"Women, sex with a man": RED, "Multi-orgasmic women, typical session": NAVY}
for yi, r in zip(yv, oc.itertuples()):
    if r.kind == "ceiling":
        ax.barh(yi, r.value - 0.1, left=0.1, height=0.58, color="none", edgecolor=MUTED, hatch="///", lw=1.0)
        txt = f"up to {r.value:.0f} (claimed, not a measured average)"
    else:
        ax.barh(yi, r.value - 0.1, left=0.1, height=0.58, color=COLS.get(r.item, MUTE))
        txt = f"about {r.value:.0f}"
        if r.kind == "partnered":
            ax.errorbar(r.value, yi, xerr=[[r.value - r.lo], [r.hi - r.value]], fmt="none", ecolor=INK2,
                        elinewidth=1.1, capsize=4)
            txt = f"{r.value:.2f}  ({r.lo:.2f}-{r.hi:.2f})"
    ax.text((r.hi if r.kind == "partnered" else r.value) * 1.1, yi, txt, va="center", fontsize=12.5 if r.kind != "ceiling" else 11,
            fontweight="bold", color=INK)
ax.set_xscale("log"); ax.set_xlim(0.1, 400)
ax.set_xticks([0.1, 0.25, 0.5, 1, 2, 5, 10, 20, 50], ["0.1", "0.25", "0.5", "1", "2", "5", "10", "20", "50"])
ax.minorticks_off()
ax.set_yticks(yv, ["Women, sex with a man", "Women, sex with a woman", "Men, sex with a woman",
                   "Multi-orgasmic women,\ntypical session", "Claimed ceiling,\nwith a vibrator"], fontsize=11)
ax.grid(axis="y", visible=False)
ax.set_xlabel("orgasms per session (log scale)")
w_, m_ = oc.value.iloc[0], oc.value.iloc[3]
ax.annotate("", xy=(m_, 1.42), xytext=(w_, 1.42), arrowprops=dict(arrowstyle="<->", color=INK2, lw=1.0))
lo_, hi_ = oc.lo.iloc[0], oc.hi.iloc[0]
ax.text(np.sqrt(w_ * m_), 1.55, f"{m_ / w_:.0f}x  ({m_ / hi_:.1f}-{m_ / lo_:.1f}x)", ha="center", va="bottom", fontsize=11, fontweight="bold", color=INK)
header(fig, f"With a man, women average about {w_:.1f} orgasms a session; women who have multiples typically have 3",
       "Expected orgasms per sexual encounter by partner type (US), against what multi-orgasmic women report for a "
       "typical session and the often-quoted ceiling", y=0.9)
footnote(fig, "Sources: Frederick et al. (2018), Archives of Sexual Behavior, 52,588 US adults: how often each group "
              "orgasms when sexually intimate. Bars score never 0, rarely 0.1, about half 0.5, usually 0.65,\n"
              "always 0.9; whiskers run from a harsh scoring (always 0.8, usually 0.4) to a generous one (always 1, "
              "usually 0.8). Asked directly, women with men put it at 62% of the time (Garcia et al. 2014).\n"
              "These are the chance of at least one orgasm, so multiples are not counted (11% of British women report "
              "multiple orgasms per session, YouGov 2022). Multi-orgasmic women: Gerard et al. (2020),\n"
              "Journal of Sex Research, 419 women who identify as multi-orgasmic, typical total as summarised in "
              "Psychology Today. Ceiling: Sherfey (1972), a theoretical claim of up to 50 in a session with a\n"
              "vibrator; in Davis et al. (1996), most women using a vibrator counted 1-2. About half of women report "
              "ever having multiple orgasms (Herbenick et al. 2018, US probability sample, 47%).", y=0.0)
save(fig, "orgasm_capacity")

# =============================================================== 14. what drives women's orgasm trouble (Natsal-3)
dr = read("natsal_orgasm_drivers.csv").sort_values("OR")
bp = read("natsal_bmi_problems.csv")
fig, (ax, bx) = plt.subplots(1, 2, figsize=(16, 6.4), gridspec_kw=dict(width_ratios=[1.25, 1], wspace=0.42))
PARTNER = {"sfrlikes2", "sfrpdf2", "sfrint2", "sfrem2"}
HEALTH = {"health", "depr", "diab"}
y = np.arange(len(dr))
for yi, r in zip(y, dr.itertuples()):
    c = RED if r.factor in PARTNER else (NAVY if r.factor in HEALTH else pb.GRAYS[0])
    ax.plot([r.lo, r.hi], [yi, yi], color=c, lw=2, alpha=0.55, solid_capstyle="round")
    ax.plot(r.OR, yi, "o", color=c, ms=8.5, zorder=3)
    ax.text(3.35, yi, f"{r.OR:.1f}x", va="center", fontsize=10.5, fontweight="bold", color=INK)
ax.axvline(1, color=INK2, lw=1)
lab = [f"{r.label}" + ("" if pd.isna(r.prevalence) else f"  ({r.prevalence:.0%})") for r in dr.itertuples()]
ax.set_yticks(y, lab, fontsize=10)
ax.set_xscale("log"); ax.set_xlim(0.5, 3.3)
ax.set_xticks([0.5, 0.75, 1, 1.5, 2, 3], ["0.5x", "0.75x", "1x", "1.5x", "2x", "3x"])
ax.minorticks_off(); ax.grid(axis="y", visible=False)
ax.set_xlabel("odds of orgasm trouble, all factors together (95% CI)")
ax.text(0.52, len(dr) - 0.35, "partner fit", color=RED, fontsize=10, fontweight="bold")
ax.text(0.52, len(dr) - 0.95, "health", color=NAVY, fontsize=10, fontweight="bold")
ax.set_ylim(-0.6, len(dr) + 0.1)
panel_title(ax, "A", "Among women having sex: partner fit and health")

w = bp[(bp.sex == "women") & bp.OR.isna()].set_index("bmi_class").loc[["under 18.5", "18.5-25", "25-30", "30-35", "35+"]]
xb = np.arange(len(w))
LINES = [("nosex_or_org", "No sex, or\norgasm trouble", RED, "-", 2.8),
         ("nosex", "No sex in\nthe past year", pb.GRAYS[1], "--", 2),
         ("depr", "Depression", NAVY, "-", 2),
         ("org_active", "Orgasm trouble, if\nsexually active", pb.GRAYS[0], ":", 2)]
ends = {}
for k, l, c, ls, lw_ in LINES:
    bx.plot(xb, w[k], color=c, lw=lw_, ls=ls, marker="o", ms=5)
    ends[k] = w[k].iloc[-1]
    bx.text(-0.15, w[k].iloc[0], f"{w[k].iloc[0]:.0%}", color=INK2, fontsize=9, va="center", ha="right")
order = sorted(ends, key=ends.get, reverse=True); ypos, prev = {}, None
for k in order:  # nudge end labels apart
    ypos[k] = prev = ends[k] if prev is None else min(ends[k], prev - 0.045)
for k, l, c, ls, lw_ in LINES:
    bx.text(len(w) - 0.82, ypos[k], f"{l}: {ends[k]:.0%}", color=INK, fontsize=9.5, fontweight="bold", va="center",
            linespacing=1.15)
bx.set_xticks(xb, list(w.index)); bx.set_xlabel("BMI")
bx.set_xlim(-0.65, len(w) + 0.9); bx.set_ylim(0, 0.45); bx.yaxis.set_major_formatter(pct)
bx.set_ylabel("share of all women 25-64")
panel_title(bx, "B", "Weight's cost: more women with no sex at all")

oo = bp[bp.OR.notna()].set_index(["sex", "bmi_class"])
o = lambda s, y_: oo.loc[(s, f"obese OR, age-adjusted: {y_}"), "OR"]
header(fig, "Women's orgasm trouble tracks the partner and her health; weight's cost is having no sex at all",
       "UK women: what predicts 3+ months of no or slow orgasm among the sexually active (A), and how sex life varies "
       "with BMI once women having no sex are counted (B)", y=0.93)
footnote(fig, "Source: Natsal-3 (UK probability sample, 2010-12), weighted. Orgasm trouble = no orgasm or a long time "
              "to orgasm despite arousal for 3+ months in the past year (16% of sexually active women). A: one logistic\n"
              f"model, all factors at once, sexually active women in a relationship (n = {int(dr.n.iloc[0]):,}); in "
              "brackets, the share of women with each factor. Associations, not proven causes. BMI is left out of A: "
              "among women still\nhaving sex it shows nothing, because heavier women with problems more often stop having "
              "sex, and its other costs run through health and depression. B: all women 25-64. Obese vs not, age-"
              "adjusted\nodds: no sex in the past year "
              f"{o('women', 'nosex'):.1f}x, no sex or orgasm trouble {o('women', 'nosex_or_org'):.2f}x, depression "
              f"{o('women', 'depr'):.1f}x, orgasm trouble among the sexually active {o('women', 'org_active'):.2f}x "
              f"(not significant). Men: obesity also raises orgasm trouble ({o('men', 'org_active'):.1f}x).", y=0.0)
OT_FOOT = ("Source: Natsal-3 (UK probability sample, 2010-12), weighted. Orgasm trouble = no orgasm or a long time to "
           "orgasm despite arousal for 3+ months in the past year (16% of sexually active women).")
single(fig, ax, "orgasm_trouble_odds", "Women's orgasm trouble tracks partner fit and her health",
       "What predicts 3+ months of no or slow orgasm among sexually active UK women in a relationship; in brackets, "
       "the share of women with each factor.",
       OT_FOOT + f" One logistic model, all factors at once (n = {int(dr.n.iloc[0]):,}). Associations, not proven "
       "causes. BMI is left out: among women still having sex it shows nothing, because heavier women with problems "
       "more often stop having sex.", size=(9.5, 6.8), left=0.4, panel_title="Odds of orgasm trouble")
single(fig, bx, "orgasm_trouble_bmi",
       f"Weight's cost for women is having no sex at all: {ends['nosex']:.0%} of the heaviest had none last year",
       "Sex life, orgasm trouble and depression by BMI, all UK women 25-64, counting women who had no sex.",
       OT_FOOT + f" Obese vs not, age-adjusted odds: no sex in the past year {o('women', 'nosex'):.1f}x, no sex or "
       f"orgasm trouble {o('women', 'nosex_or_org'):.2f}x, depression {o('women', 'depr'):.1f}x, orgasm trouble among "
       f"the sexually active {o('women', 'org_active'):.2f}x (not significant).", size=(8.5, 6.6),
       panel_title="Share of all women 25-64, by BMI")
save(fig, "orgasm_trouble_drivers")


# =============================================================== 15. how long sex lasts, by couple type
bd = read("blair2014_duration.csv")
st = read("sex_duration_studies.csv")
fig, (ax, bx) = plt.subplots(1, 2, figsize=(16.5, 6.4), gridspec_kw=dict(width_ratios=[1, 1.15], wspace=0.22))
BANDS = [("lt10", "<10 min", pb.GRAYS[2]), ("m10_15", "10-15", pb.GRAYS[1]), ("m15_30", "15-30", pb.GRAYS[0]),
         ("m30_45", "30-45", "#8fa9cf"), ("m45_60", "45-60", "#4a6ea3"), ("h1_2", "1-2 h", NAVY),
         ("h2plus", "2 h+", INK)]
LABD = {"heterosexual women": "Women with men", "lesbian women": "Women with women", "gay men": "Men with men",
        "heterosexual men": "Men with women"}
y = np.arange(len(bd))[::-1]
for yi, r in zip(y, bd.itertuples()):
    left = 0
    for col, _, c in BANDS:
        v = getattr(r, col)
        ax.barh(yi, v, left=left, height=0.62, color=c, edgecolor=P["SURFACE"], lw=0.8)
        if v >= 7:
            ax.text(left + v / 2, yi, f"{v:.0f}", ha="center", va="center", fontsize=9.5, color="white")
        left += v
    over30 = r.m30_45 + r.m45_60 + r.h1_2 + r.h2plus
    ax.text(103, yi, f"{over30:.0f}%", va="center", fontsize=12, fontweight="bold",
            color=RED if r.group == "lesbian women" else INK)
ax.text(103, y[0] + 0.45, "30 min\nor more", fontsize=9, color=INK2, va="bottom", linespacing=1.15)
ax.set_yticks(y, [f"{LABD[g]}\n(n = {n})" for g, n in zip(bd.group, bd.n)], fontsize=10.5)
ax.set_xlim(0, 100); ax.set_xticks([0, 25, 50, 75, 100], ["0%", "25%", "50%", "75%", "100%"])
ax.grid(axis="y", visible=False)
x0 = 0
for col, lab, c in BANDS:
    ax.text(x0, y[0] + 0.45, "■", color=c, fontsize=11, va="bottom")
    ax.text(x0 + 3.2, y[0] + 0.46, lab, color=INK2, fontsize=9, va="bottom")
    x0 += 12.3 if col != "lt10" else 14.5
ax.set_ylim(-0.55, y[0] + 1.0)
ax.set_xlabel("how long the average sexual encounter lasts (% of group)")
panel_title(ax, "A", "Lesbian couples' encounters run longest")

KC = {"ielt": (pb.GRAYS[1], "Intercourse only, penetration to ejaculation"),
      "mf": (NAVY, "Whole encounter, man and woman"), "ff": (RED, "Whole encounter, woman and woman")}
yy, ticks, labs = 0, [], []
for kind in ["ff", "mf", "ielt"]:
    g = st[st.kind.eq(kind)].iloc[::-1]
    c, head = KC[kind]
    for r in g.itertuples():
        if r.lo == r.hi:
            bx.plot(r.lo, yy, "o", color=c, ms=9, zorder=3)
            txt = f"{r.lo:g}"
        else:
            bx.plot([r.lo, r.hi], [yy, yy], color=c, lw=7, solid_capstyle="butt", alpha=0.9)
            txt = f"{r.lo:g}-{r.hi:g}"
        bx.text(max(r.hi, r.lo) + 1.6, yy, txt, va="center", fontsize=9.5, fontweight="bold", color=INK)
        bx.text(max(r.hi, r.lo) + 1.6 + 1.5 * len(txt) + 1.5, yy, r.label, va="center", fontsize=9.2, color=INK2)
        yy += 1
    bx.text(0.5, yy - 0.15, head, fontsize=10, fontweight="bold", color=c if kind != "ielt" else INK2, ha="left")
    yy += 1.1
bx.set_yticks([])
bx.set_xlim(0, 112); bx.set_xticks([0, 10, 20, 30, 40, 50, 60])
bx.set_ylim(-0.7, yy - 0.5); bx.grid(axis="y", visible=False)
bx.set_xlabel("minutes")
panel_title(bx, "B", "Every study agrees: about twice as long")

header(fig, "Sex between women lasts about twice as long: 30-60 minutes, against 15-30 for a man and a woman",
       "Length of the average sexual encounter by couple type (A), and the estimates across studies (B). Intercourse "
       "itself, penetration to ejaculation, is about 5 minutes", y=0.93)
footnote(fig, "Sources: A: Blair & Pukall (2014), Canadian Journal of Human Sexuality 23(2):123-136, online sample of "
              "822 people in relationships (US and Canada), Figure 4, digitised (about +/-0.5 points). Groups by "
              "relationship type.\nB: Waldinger et al. (2005), J Sex Med 2:492-497, stopwatch-timed intercourse, median "
              "of 500 couples. Richters et al. (2006), IPG survey, Miller & Byers (2004), Nagao et al. (2014) and Cohen "
              "& Byers (2014) as\nreported in Blair & Pukall's review; Blair & Pukall medians from A (the band holding "
              "the 50th percentile). Whole-encounter times include kissing, foreplay and oral sex; self-reported "
              "and rounded. Blair &\nPukall's women with women also had sex less often, and their sexual satisfaction "
              "did not differ from other couples' (p = .91).", y=0.0)
save(fig, "sex_duration")

# --------------------------------------------------------------- 15b. the study estimates alone, as vertical bars
SHORT = {"Waldinger": "Waldinger 2005\nstopwatch,\nmedian", "Richters": "Richters 2006\nAustralia,\nmeans",
         "IPG": "IPG survey", "Miller": "Miller & Byers\n2004, mean", "Blair": "Blair & Pukall\n2014, median",
         "Nagao": "Nagao 2014\nJapan, median", "Cohen": "Cohen & Byers\n2014, mean"}
GROUPS = [("ielt", pb.GRAYS[1], "Intercourse only"), ("mf", NAVY, "Man and woman:\nwhole encounter"),
          ("ff", RED, "Woman and woman:\nwhole encounter")]
fig, ax = plt.subplots(figsize=(13, 6.6))
x, ticks, labs = 0.0, [], []
for kind, c, head in GROUPS:
    g = st[st.kind.eq(kind)].assign(mid=lambda t: (t.lo + t.hi) / 2).sort_values("mid")
    x0 = x
    for r in g.itertuples():
        ax.bar(x, r.mid, width=0.72, color=c, zorder=2)
        if r.lo != r.hi:
            ax.errorbar(x, r.mid, yerr=[[r.mid - r.lo], [r.hi - r.mid]], fmt="none", ecolor=INK2, elinewidth=1.1,
                        capsize=4, zorder=3)
        txt = f"{r.lo:g}" if r.lo == r.hi else f"{r.lo:g}-{r.hi:g}"
        ax.text(x, r.hi + 1.5, txt, ha="center", va="bottom", fontsize=12, fontweight="bold", color=INK)
        ticks.append(x); labs.append(SHORT[next(k for k in SHORT if r.label.startswith(k))])
        x += 1
    ax.text((x0 + x - 1) / 2, 67.5, head, ha="center", va="bottom", fontsize=11, fontweight="bold",
            color=INK if kind != "ielt" else INK2, linespacing=1.2)
    x += 0.6
ax.set_xticks(ticks, labs, fontsize=9.2, color=INK2, linespacing=1.15)
ax.tick_params(axis="x", length=0)
ax.set_xlim(-0.7, x - 0.9); ax.set_ylim(0, 74); ax.set_yticks([0, 10, 20, 30, 40, 50, 60])
ax.set_ylabel("minutes"); ax.grid(axis="x", visible=False)
header(fig, "Sex between women lasts about twice as long: 30-60 minutes, against 15-30 for a man and a woman",
       "Estimates of how long sex lasts, across studies. Bars are the reported value, or the middle of a reported "
       "range (whiskers); intercourse itself is about 5 minutes", y=0.9)
footnote(fig, "Sources: Waldinger et al. (2005), J Sex Med 2:492-497, stopwatch-timed intercourse (penetration to "
              "ejaculation), median of 500 couples in 5 countries. Richters et al. (2006), the IPG female sexuality "
              "survey,\nMiller & Byers (2004), Nagao et al. (2014) and Cohen & Byers (2014) as reported in Blair & "
              "Pukall (2014)'s review, Canadian Journal of Human Sexuality 23(2):123-136; Blair & Pukall's own values "
              "are the\nmedian band of their Figure 4 (online sample of 822 people in relationships). Whole-encounter "
              "times include kissing, foreplay and oral sex; self-reported and rounded.", y=0.0)
save(fig, "sex_duration_studies")
```

### `gss_partners_gay_straight.py`

```python
"""GSS: lifetime sex partners for gay vs straight men, by income quintile, education and age.

Run:  .venv/bin/python notebooks/gss_partners_gay_straight.py

Data: notebooks/us_public_data/GSS_stata/gss7224_r3a.dta (GSS 1972-2024 cumulative, R3a).
  sexornt   asked 2008-2024; 1 gay, 2 bisexual, 3 heterosexual (bisexual men dropped)
  numwomen, nummen  female / male sex partners since 18; 989 = "989 or more"; 990+ are
            non-answers ("many", "1 or more, number unknown", refused) and are dropped
  partners = numwomen + nummen
  coninc    family income; bucketed into weighted quintiles within each survey year among the
            men in the sample (gay and straight together, so both share the same cut points)
  wtssps    person post-stratification weight, rescaled to mean 1 within each year
Medians and means, each with 80% bootstrap intervals. Means are taken after capping answers at
the pooled 99th percentile (200), so a handful of "989"s don't decide the result; the raw means
and upper percentiles (p80/p90) are printed too. The top-10% income bucket holds only ~19 gay men,
so the top quintile is the finest income cut the sample supports.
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
GSS = HERE / "us_public_data" / "GSS_stata" / "gss7224_r3a.dta"
OUT = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"   # _wm copies
RAW = OUT / "Unwatermarked graphs"                                      # unmarked originals
STEM = "gss_partners_gay_straight"

GROUPS = {3: ("Straight men", pb.NAVY), 1: ("Gay men", pb.RED)}
Q_LABELS = ["Bottom\n20%", "2nd", "Middle", "4th", "Top\n20%"]
AGES = dict(bins=[18, 30, 40, 50, 60, 90], labels=["18–29", "30–39", "40–49", "50–59", "60+"])
B = 2000
CAP = 200  # pooled 99th percentile of partners among these men
rng = np.random.default_rng(0)

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
RED_TINT = "#ea918d"  # pb.RED mixed 50/50 with SURFACE: the lighter (median) step for gay men


def load():
    cols = ["year", "sex", "sexornt", "numwomen", "nummen", "coninc", "degree", "age", "wtssps"]
    d = pd.read_stata(GSS, columns=cols, convert_categoricals=False)
    d = d[(d.sex == 1) & d.sexornt.isin(GROUPS) & d.age.between(18, 89) & d.wtssps.notna()
          & (d.numwomen <= 989) & (d.nummen <= 989) & d.coninc.notna()].copy()
    d["partners"] = d.numwomen + d.nummen
    d["w"] = d.wtssps / d.groupby("year").wtssps.transform("mean")
    d["q"] = d.groupby("year", group_keys=False).apply(lambda g: weighted_bucket(g, 5))
    d["ba"] = d.degree >= 3
    # BA+ men split at the within-year weighted income median of BA+ men
    ba = d[d.ba]
    d.loc[d.ba, "ba_half"] = ba.groupby("year", group_keys=False).apply(lambda g: weighted_bucket(g, 2))
    d["age_grp"] = pd.cut(d.age, AGES["bins"], right=False, labels=AGES["labels"])
    return d


def weighted_bucket(g, k):
    """Weighted within-year income bucket 1..k; tied incomes (bracket midpoints) share a bucket."""
    order = g.sort_values("coninc")
    cum = order.w.cumsum() / order.w.sum()
    mid = cum - order.w / order.w.sum() / 2
    tie_mid = mid.groupby(order.coninc).transform("mean")
    return np.clip((tie_mid * k).astype(int) + 1, 1, k).reindex(g.index)


def wpct(x, w, q):
    o = np.argsort(x)
    return x[o][np.searchsorted(np.cumsum(w[o]) / w.sum(), q)]


def wmedian(x, w):
    return wpct(x, w, 0.5)


def summarize(g):
    x, w = g.partners.to_numpy(), g.w.to_numpy()
    xc = np.minimum(x, CAP)
    idx = rng.integers(0, len(x), (B, len(x)))
    med_lo, med_hi = np.percentile([wmedian(x[i], w[i]) for i in idx], [10, 90])
    mean_lo, mean_hi = np.percentile([np.average(xc[i], weights=w[i]) for i in idx], [10, 90])
    return pd.Series(dict(n=len(g), median=wmedian(x, w), median_lo=med_lo, median_hi=med_hi,
                          mean=np.average(xc, weights=w), mean_lo=mean_lo, mean_hi=mean_hi,
                          mean_raw=np.average(x, weights=w), p80=wpct(x, w, 0.8),
                          p90=wpct(x, w, 0.9), share20=np.average(x >= 20, weights=w)))


def table(d, by, levels):
    rows = []
    for o in GROUPS:
        for lev in levels:
            g = d[(d.sexornt == o) & (d[by] == lev)]
            rows.append(dict(panel=by, level=lev, group=GROUPS[o][0], **summarize(g)))
    return pd.DataFrame(rows)


# Bar order within each cluster: straight median, straight mean, gay median, gay mean.
# Hue = orientation; the lighter step is the median, the full step the mean.
BARS = [("Straight men", "median", "Straight men · median", pb.NAVY_RAMP[0]),
        ("Straight men", "mean", "Straight men · mean", pb.NAVY),
        ("Gay men", "median", "Gay men · median", RED_TINT),
        ("Gay men", "mean", "Gay men · mean", pb.RED)]
FOOT = ("GSS 2008–2024, men 18–89 (n = {g:.0f} gay, {h:,.0f} straight; bisexual men excluded). "
        "Partners = female + male partners since 18, survey-weighted.\nMeans cap answers at "
        f"{CAP} (the 99th percentile) so a few \"989\"s don't decide them; uncapped means are "
        "{gr:.0f} gay vs {hr:.0f} straight.\nn under each label is gay men; "
        "cells this small are noisy, so read the pattern, not single bars.")


def bars(t, labels, title, subtitle, foot):
    fig, ax = plt.subplots(figsize=(12, 6.75))
    x = np.arange(len(labels))
    width = 0.19
    for j, (group, stat, name, color) in enumerate(BARS):
        s = t[t.group == group]
        # pair the two stats of a group, with a wider gap between groups
        xs = x + (j - 1.5) * width + (0.03 if j >= 2 else -0.03)
        ax.bar(xs, s[stat], width - 0.02, color=color, label=name, zorder=2)
        for xi, v in zip(xs, s[stat]):
            ax.text(xi, v + 0.8, f"{v:.0f}", ha="center", va="bottom", fontsize=9.5,
                    color=INK)
    gay = t[t.group == "Gay men"]
    ax.set_xticks(x, [f"{l}\nn={int(n)}" for l, n in zip(labels, gay.n)], fontsize=10.5,
                  color=INK2)
    ax.set_ylabel("Sex partners since age 18", color=INK2, fontsize=11)
    ax.tick_params(axis="y", labelsize=10)
    ax.set_ylim(0, t[["median", "mean"]].to_numpy().max() * 1.12)
    ax.legend(loc="upper left", ncol=4, frameon=False, fontsize=10.5, bbox_to_anchor=(0, 1.1),
              handlelength=1.2, columnspacing=1.6)
    fig.text(0.07, 0.965, title, fontsize=17, fontweight="bold", color=INK, va="top")
    fig.text(0.07, 0.905, subtitle, fontsize=12, color=INK2, va="top")
    fig.text(0.07, 0.015, foot, fontsize=8.5, color=MUTED, va="bottom")
    fig.subplots_adjust(left=0.07, right=0.99, top=0.8, bottom=0.19)
    return fig


def save(fig, stem):
    RAW.mkdir(parents=True, exist_ok=True)
    png = RAW / f"{stem}.png"
    fig.savefig(png, dpi=200, facecolor=SURFACE)
    wm = OUT / f"{stem}_wm.png"
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7",
                    str(png), str(wm)], check=True)
    print(f"wrote {png}\n      {wm}")


def main():
    d = load()
    tq = table(d, "q", [1, 2, 3, 4, 5])
    edu = d.assign(edu=np.where(~d.ba, 0, d.ba_half))
    te = table(edu, "edu", [0, 1, 2])
    ta = table(d, "age_grp", AGES["labels"])
    overall = table(d.assign(all=1), "all", [1])
    t = pd.concat([overall, tq, te, ta])
    with pd.option_context("display.width", 140, "display.max_rows", 100):
        print(t.round(2).to_string(index=False))

    OUT.mkdir(parents=True, exist_ok=True)
    t.to_csv(OUT / "Sex" / f"{STEM}.csv", index=False)
    g, h = overall.set_index("group").loc["Gay men"], overall.set_index("group").loc["Straight men"]
    foot = FOOT.format(g=g.n, h=h.n, gr=g.mean_raw, hr=h.mean_raw)
    het_q = tq[tq.group == "Straight men"]
    save(bars(tq, Q_LABELS,
              "Gay men report 2–4× the partners of straight men at every income level",
              f"Straight men barely move with family income: median {het_q['median'].min():.0f}–"
              f"{het_q['median'].max():.0f}, mean {het_q['mean'].min():.0f}–{het_q['mean'].max():.0f} "
              "in every quintile. Quintiles are within survey year.",
              foot), f"{STEM}_by_income")
    het_a, gay_a = ta[ta.group == "Straight men"], ta[ta.group == "Gay men"]
    save(bars(ta, AGES["labels"],
              "Under 30, gay and straight medians are nearly equal; past 40, gay men pull far ahead",
              f"Median partners for 18–29s: {gay_a['median'].iloc[0]:.0f} gay vs "
              f"{het_a['median'].iloc[0]:.0f} straight. From 40 on: "
              f"{gay_a['median'].iloc[2:].min():.0f}–{gay_a['median'].iloc[2:].max():.0f} vs "
              f"{het_a['median'].iloc[2:].min():.0f}–{het_a['median'].iloc[2:].max():.0f}. "
              "One cross-section can't separate aging from cohort.",
              foot), f"{STEM}_by_age")


if __name__ == "__main__":
    main()
```

### `sexfreq_married_single_chart.py`

```python
"""Married vs. still-single sex frequency at 35-45, by lifetime-partner quintile, adjusted for education and income.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/sexfreq/sexfreq_married_single_chart.py
Data: gss_sexfreq.parquet and natsal_sexfreq.parquet, built by sexfreq_data.py.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Sex/ and the original to Unwatermarked graphs/Sex/:
  sexfreq_married_single.png   (+ sexfreq_married_single.csv next to the _wm copy: every cell and contrast)

Claim tested: among 35-45-year-olds, people still single have more sex than the married once education, income and
lifetime-partner quintile are held fixed; main cut = men in the top partner quintile.
Model (per sex, one WLS fit): times/yr ~ (marital group x partner quintile) + degree + log own income (+ no-income flag)
+ age + survey-year dummies; cells are standardized to the sex's whole 35-45 sample (sexfreq_model.adjusted_means).
Quintiles are weighted, within sex, over the pooled 35-45 sample; tied counts share a quintile, so sizes are uneven.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

from sexfreq_model import adjusted_means, contrast, dummies, weighted_quintile

HERE = Path(__file__).resolve().parent
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT, RAW = SN / "Sex", SN / "Unwatermarked graphs" / "Sex"
NAME = "sexfreq_married_single"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID = pb.INK, pb.INK2, pb.MUTED, pb.GRID
AGES = (35, 45)
GROUP_COL = {"married": pb.NAVY, "never": pb.GRAYS[0]}
WEEKS = 52.18

FOOTNOTE = (
    "Sources: General Social Survey 1989–2022 (US; partner counts not asked in 2024), weighted (wtssps). Natsal-3 2010–12 "
    "(Britain), weighted. Ages {a0}–{a1}. Points are regression-adjusted means with 95% CIs: one weighted least-squares\nmodel "
    "per sex with marital group × partner quintile, degree, log own income (plus a no-income flag), age and survey year, "
    "each cell standardized to the same education/income/age mix. GSS \"times a year\" are midpoints of 7 past-year bands\n"
    "(0, 2, 12, 30, 52, 130, 208); the top band is open-ended. Natsal = occasions of heterosexual sex in the last 4 weeks, "
    "× 13. Partner quintiles are weighted within sex; GSS counts partners since 18, Natsal opposite-sex partners over life.\n"
    "\"Never married\" includes people living with a partner; Natsal lets that be split out, the GSS does not. "
    "Married 5+ years: GSS only asked age at marriage in 1989–94, so that row uses those years for both groups."
)


def gss_frame():
    g = pd.read_parquet(HERE / "gss_sexfreq.parquet")
    d = g[g.age.between(*AGES) & g.partners.notna() & g.degree.notna() & (g.year <= 2022)].copy()
    d["grp"] = np.select([d.marital == 1, d.marital == 5], ["married", "never"], "prev")
    d["inc0"] = np.log1p(d.inc_own.fillna(0))
    d["noinc"] = d.inc_own.isna().astype(float)
    d["q"] = 0
    for f in (0, 1):
        m = d.female == f
        d.loc[m, "q"] = weighted_quintile(d.loc[m, "partners"], d.loc[m, "w"])
    return d


def gss_controls(s, fam=False):
    cs = [dummies(s.degree, "deg"), s[["inc0", "noinc"]], pd.DataFrame({"age": s.age - 40}), dummies(s.year, "y")]
    if fam:
        cs.append(pd.DataFrame({"lfam": np.log1p(s.inc_fam)}))
    return pd.concat(cs, axis=1)


def natsal_frame():
    n = pd.read_parquet(HERE / "natsal_sexfreq.parquet")
    d = n[n.age.between(*AGES) & n.hetlife.notna() & n.marstat.isin([1, 2, 4, 5, 6])].copy()
    d["grp"] = np.select([d.marstat == 2, d.marstat == 1], ["married", "never"], "prev")
    d["times"] = d.sex4wks * 365 / 28
    d["q"] = 0
    for f in (0, 1):
        m = d.female == f
        d.loc[m, "q"] = weighted_quintile(d.loc[m, "hetlife"], d.loc[m, "w"])
    return d


def natsal_controls(s):
    return pd.concat([dummies(s.educ3.fillna(9), "e"), dummies(s.income.fillna(9), "i"),
                      pd.DataFrame({"age": s.age - 40})], axis=1)


def fit(s, ctrl, y="times"):
    s = s.copy()
    s["cell"] = s.grp + "_" + s.q.astype(int).astype(str)
    return adjusted_means(s, y, "cell", ctrl.loc[s.index])


def top_diff(res, single="never"):
    m, se = contrast(res, "married_5", f"{single}_5")
    return dict(diff=m, lo=m - 1.96 * se, hi=m + 1.96 * se, n_married=int(res.loc["married_5", "n"]),
                n_single=int(res.loc[f"{single}_5", "n"]),
                married=res.loc["married_5", "adj"], single=res.loc[f"{single}_5", "adj"])


def robustness(g, n):
    """Top-quintile men, married minus single, under each specification. Negative = singles have more sex."""
    rows = []
    gm = g[g.female == 0]
    rows.append(("GSS main: married vs never married", top_diff(fit(gm, gss_controls(gm)))))
    s = gm.copy()
    s["grp"] = np.where(s.grp == "married", "married", "never")
    rows.append(("GSS: vs all not married (incl. divorced)", top_diff(fit(s, gss_controls(s)))))
    s = gm[gm.inc_fam.notna()]
    rows.append(("GSS: also control family income", top_diff(fit(s, gss_controls(s, fam=True)))))
    s = gm[gm.sexornt.isna() | (gm.sexornt == 3)]
    rows.append(("GSS: excluding gay/bisexual (2008+ asked)", top_diff(fit(s, gss_controls(s)))))
    s = gm[gm.year >= 2000]
    rows.append(("GSS: 2000–2022 only", top_diff(fit(s, gss_controls(s)))))
    s = gm[(gm.year <= 1994) & ((gm.grp != "married") | (gm.dur >= 5))]
    rows.append(("GSS 1989–94: married 5+ years only", top_diff(fit(s, gss_controls(s)))))
    nm = n[n.female == 0]
    rows.append(("Natsal (UK): married vs never married", top_diff(fit(nm, natsal_controls(nm)))))
    s = nm[(nm.grp != "married") | (nm.dur >= 5)]
    rows.append(("Natsal: married 5+ years only", top_diff(fit(s, natsal_controls(s)))))
    s = nm.copy()
    s["grp"] = np.where((s.grp == "never") & (s.partnerhh == 1), "cohab", s.grp)
    s["grp"] = np.where(s.grp == "never", "single", s.grp)
    r = fit(s, natsal_controls(s))
    rows.append(("Natsal: vs never married, not living with a partner", top_diff(r, "single")))
    rows.append(("Natsal: vs never married, cohabiting", top_diff(r, "cohab")))
    return pd.DataFrame([dict(spec=k, **v) for k, v in rows])


def draw_quintiles(ax, res, title, ymax, highlight=True):
    qs = np.arange(1, 6)
    for k, (grp, lab) in enumerate([("married", "Married"), ("never", "Never married")]):
        x = qs + (-0.13 if grp == "married" else 0.13)
        r = res.loc[[f"{grp}_{q}" for q in qs]]
        for xi, (cell, row) in zip(x, r.iterrows()):
            top = highlight and cell == "never_5"
            col = pb.RED if top else GROUP_COL[grp]
            ax.plot([xi, xi], [row.lo, row.hi], color=col, lw=1.6, solid_capstyle="round", zorder=2)
            ax.plot([xi], [row.adj], "o", ms=7.5, color=col, mec=pb.SURFACE, mew=1.2, zorder=3)
            ax.text(xi, max(row.lo, 0) - 3, f"{row.n:.0f}", fontsize=7.5, color=MUTED, ha="center", va="top")
    ax.set_xticks(qs)
    ax.set_xlim(0.5, 5.6)
    ax.set_ylim(-11, ymax)
    yt = np.arange(0, ymax + 1, 25)
    ax.set_yticks(yt)
    ax.set_yticklabels([f"{v:.0f}" for v in yt])
    ax.spines["left"].set_visible(False)
    ax.set_title(title, loc="left", fontsize=12.5, fontweight="bold", pad=10)


def main():
    g, n = gss_frame(), natsal_frame()
    res = {f: fit(g[g.female == f], gss_controls(g[g.female == f])) for f in (0, 1)}
    cuts = {f: g[g.female == f].groupby("q").partners.agg(["min", "max"]).astype(int) for f in (0, 1)}
    rob = robustness(g, n)
    print(res[0].round(1).to_string(), "\n", res[1].round(1).to_string())
    print(rob.round(1).to_string())

    fig = plt.figure(figsize=(14, 11.2))
    gs = fig.add_gridspec(1, 2, left=0.06, right=0.975, top=0.835, bottom=0.53, wspace=0.14)
    a, b = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])
    c = fig.add_axes([0.335, 0.16, 0.42, 0.25])

    main_row = rob.iloc[0]
    uk = rob[rob.spec.str.startswith("Natsal (UK)")].iloc[0]
    fig.text(0.06, 0.955, "High-body-count men: no reliable sign that staying single means more sex",
             fontsize=19, fontweight="bold", ha="left")
    fig.text(0.06, 0.92, f"Sex in the past year at ages {AGES[0]}–{AGES[1]}, adjusted for education, own income, age and "
             f"survey year. Top partner quintile, US: married men {main_row.married:.0f} times a year, never-married "
             f"{main_row.single:.0f}.", fontsize=11.5, color=INK2, ha="left")
    fig.text(0.06, 0.896, f"Britain leans the claim's way (single {uk.single:.0f} vs married {uk.married:.0f}), but on "
             f"{uk.n_single} single men, with a CI crossing zero. In every other cell the married have more. "
             "Gray numbers = sample sizes.", fontsize=11.5, color=INK2, ha="left")

    for ax, f, lab in [(a, 0, "A  Men, US (GSS)"), (b, 1, "B  Women, US (GSS)")]:
        draw_quintiles(ax, res[f], lab, 112, highlight=f == 0)
        ct = cuts[f]
        span = lambda q: (f"{ct.loc[q, 'min']}+" if q == 5 else str(ct.loc[q, "min"]) if ct.loc[q, "min"] == ct.loc[q, "max"]
                          else f"{ct.loc[q, 'min']}–{ct.loc[q, 'max']}")
        ax.set_xticklabels([f"{['Fewest', '2nd', '3rd', '4th', 'Most'][q - 1]}\n{span(q)}" for q in range(1, 6)],
                           fontsize=9.5)
        ax.set_xlabel("Lifetime partner quintile (partners since 18)", color=INK2, fontsize=10)
    a.set_ylabel("Times a year (adjusted)", color=INK2)
    rm = res[0]
    a.text(1.13, rm.loc["married_1", "adj"] + 5, "Married", color=pb.NAVY, fontsize=10.5, fontweight="bold")
    a.text(1.24, rm.loc["never_1", "adj"], "Never\nmarried", color=INK2, fontsize=10.5, fontweight="bold",
           va="center", ha="left")
    r5 = rm.loc["never_5"]
    a.annotate(f"Never-married,\nmost partners: {r5.adj:.0f}/yr", xy=(5.13, r5.adj), xytext=(4.25, 100),
               fontsize=10, color=INK, fontweight="bold", ha="right", va="center",
               arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))

    # C: forest of the top-quintile-men contrast under each specification
    rob = rob.iloc[::-1].reset_index(drop=True)
    y = np.arange(len(rob))
    c.axvline(0, color=INK2, lw=1.1)
    for i, r in rob.iterrows():
        main_ = r.spec.startswith("GSS main")
        col = pb.RED if main_ else (pb.NAVY if r.spec.startswith("GSS") else pb.GRAYS[1])
        c.plot([max(r.lo, -80), min(r.hi, 80)], [i, i], color=col, lw=2.0 if main_ else 1.6, solid_capstyle="round")
        c.plot([r["diff"]], [i], "o", ms=8 if main_ else 6.5, color=col, mec=pb.SURFACE, mew=1.2, zorder=3)
        c.text(1.03, i, f"{r['diff']:+.0f}   ({r.married:.0f} vs {r.single:.0f};  n = {r.n_married} / {r.n_single})",
               fontsize=9.5, color=INK, va="center", fontweight="bold" if main_ else "normal", transform=c.get_yaxis_transform())
    c.set_yticks(y)
    c.set_yticklabels(rob.spec, fontsize=10)
    c.set_xlim(-80, 80)
    c.set_xticks(range(-75, 76, 25))
    c.set_ylim(-0.7, len(rob) - 0.3)
    c.grid(axis="y", visible=False)
    c.spines["left"].set_visible(False)
    c.tick_params(axis="y", length=0)
    c.text(-3, len(rob) - 0.45, "◀ singles have more sex", fontsize=9.5, color=INK2, ha="right", va="bottom")
    c.text(3, len(rob) - 0.45, "married have more sex ▶", fontsize=9.5, color=INK2, ha="left", va="bottom")
    c.text(1.03, len(rob) - 0.45, "difference  (married vs single;  n)", fontsize=9.5, color=INK2,
           va="bottom", transform=c.get_yaxis_transform())
    c.set_xlabel("Adjusted difference in sex per year, married minus single, men in the top partner quintile "
                 "(95% CI)", color=INK2, fontsize=10)
    fig.text(0.06, 0.448, "C  The top-quintile men comparison, re-run ten ways", fontsize=12.5, fontweight="bold",
             ha="left")

    fig.text(0.06, 0.018, FOOTNOTE.format(a0=AGES[0], a1=AGES[1]), fontsize=8.2, color=MUTED, ha="left",
             va="bottom", linespacing=1.45)

    # Panel C alone, for "SaRGCJ single graphs" (the Sex and relationships post), methods: sex-dynamics
    import pb_singles
    c.set_title("Married minus single, ten specifications", loc="left", fontsize=12, fontweight="bold", pad=26)
    pb_singles.SARGCJ.export(
        fig, c, "sargcj_married_vs_single_ten_ways",
        "Men with the most partners: re-run ten ways, no reliable sign that staying single means more sex",
        f"Adjusted difference in sex per year, married minus single, US and British men {AGES[0]}–{AGES[1]} in the "
        f"top lifetime-partner quintile. Main GSS cut: married {main_row.married:.0f} vs never-married "
        f"{main_row.single:.0f} times a year.",
        f"Sources: GSS and Natsal-3 (Britain 2010-12), ages {AGES[0]}–{AGES[1]}, weighted. One weighted least-squares "
        "fit per specification: times a year on marital group x partner quintile, degree, log own income, age and "
        "survey year, standardized to the whole 35-45 sample; 95% intervals. Quintiles are of lifetime partners since "
        "18, within sex.", size=(11, 6.8), left=0.3, right=0.58, title_room=0.75)
    c.set_title("", loc="left")

    OUT.mkdir(parents=True, exist_ok=True)
    RAW.mkdir(parents=True, exist_ok=True)
    plain = {f: pd.DataFrame(res[f].to_dict()) for f in (0, 1)}  # drop the model attrs, which concat can't compare
    cells = pd.concat({("GSS", "men"): plain[0], ("GSS", "women"): plain[1]}).reset_index()
    cells.columns = ["survey", "sex", "cell"] + list(res[0].columns)
    pd.concat([cells, rob.assign(survey="contrast", sex="men")], ignore_index=True).to_csv(OUT / f"{NAME}.csv",
                                                                                          index=False)
    orig, wm = RAW / f"{NAME}.png", OUT / f"{NAME}_wm.png"
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```

### `sexless_marriage_chart.py`

```python
"""Is a sexless marriage a separate failure mode from divorce? Split risk, marital quality and persistence by age.

Data:
  NSFH Wave 1 (1987-88) married respondents with a 1-7 marriage rating and a past-month sex count (E705), followed to
  Wave 2 (1992-94) via NSFH1 union status MUT1UTRA (DS0007); widowhood dropped. Weight AWEIGHT. Controls: age
  (roster M2BP01), current-marriage length (interview month minus latest marriage date M96M / M103T0xM), children under
  18 in the household (roster ages), self-rated health (E207), and the 1-7 rating (E701). Persistence: Wave 2 past-month
  sex count (MT608) among couples still together.
  GSS 2006, 2008 and 2010 panels (notebooks/us_public_data/gss_panel): married at wave 1, sex in the past 12 months
  (SEXFREQ = 0 is none), split = divorced or separated at wave 2 or 3 (2-4 years on); widowhood dropped. Weight
  WTPANNR12 (the 2010 panel has no three-wave weight). Controls: age and age squared, then marital happiness (HAPMAR).
Odds ratios are weighted logits (statsmodels GLM, weights scaled to mean 1) with 95% intervals.
Run:  uv run --with pandas,statsmodels,matplotlib,pillow,fonttools python notebooks/marital_happiness/sexless_marriage_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf
from matplotlib.patches import Patch

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NSFH1 = DATA / "nsfh" / "wave1" / "ICPSR_06041" / "DS0001" / "06041-0001-Data.dta"
NSFH2 = DATA / "nsfh" / "wave2" / "ICPSR_06906"
GSS_PANELS = ["GSS_2006_Panel_Stata/GSS_panel06w123_R6a - Stata.dta",
              "GSS_2008_Panel_stata/GSS_panel08w123_R6 - stata.dta",
              "GSS_2010_Panel_stata/GSS_panel2010w123_R6 - stata.dta"]
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes" / "Marriage"
OUT = NOTES.parent / "Unwatermarked graphs" / "Marriage" / "sexless_marriage.png"

AGE_EDGES, AGES = [0, 35, 45, 55, 65, 120], ["Under 35", "35–44", "45–54", "55–64", "65+"]


def wpct(x, w):
    return np.average(x, weights=w) * 100


def odds_ratio(formula, df):
    fit = smf.glm(formula, df, family=sm.families.Binomial(), var_weights=df.w).fit()
    lo, hi = np.exp(fit.conf_int().loc["nosex"])
    return np.exp(fit.params["nosex"]), lo, hi


# NSFH Wave 1 -> Wave 2
roster = [f"M2BP{i:02d}" for i in range(2, 16)]
n1 = pd.read_stata(NSFH1, convert_categoricals=False,
                   columns=["MCASEID", "MMONTH", "MYEAR", "M96M", "M103T02M", "M103T03M", "M2BP01", "E701", "E705",
                            "E207", "AWEIGHT"] + roster)
n1 = n1[n1.E701.between(1, 7) & n1.E705.between(0, 95)].copy()
married_on = n1[["M96M", "M103T02M", "M103T03M"]].where(lambda x: x < 9000).max(axis=1)
n1["dur"] = (n1.MYEAR * 12 + n1.MMONTH - married_on) / 12
n1["age"] = n1.M2BP01
n1["agesq"] = n1.age ** 2
n1["kids"] = (n1[roster] < 18).sum(axis=1)
n1["health"] = n1.E207.where(n1.E207.between(1, 5))
n1["nosex"] = (n1.E705 == 0).astype(int)
w2 = pd.read_stata(NSFH2 / "DS0004" / "06906-0004-Data.dta", convert_categoricals=False,
                   columns=["CASEID", "MCASEID", "MT608"])
w2 = w2.merge(pd.read_stata(NSFH2 / "DS0007" / "06906-0007-Data.dta", convert_categoricals=False,
                            columns=["CASEID", "MUT1UTRA"]))
n1 = n1.merge(w2, on="MCASEID")
n1 = n1[n1.MUT1UTRA.isin([3, 4, 7, 8])].copy()  # marriage to separation / divorce / still intact / reunited
n1["split"] = n1.MUT1UTRA.isin([3, 4]).astype(int)
n1["w"] = n1.AWEIGHT / n1.AWEIGHT.mean()
n1["ab"] = pd.cut(n1.age, AGE_EDGES, right=False, labels=AGES)

# GSS panels, wave 1 -> waves 2-3
frames = []
for f in GSS_PANELS:
    frames.append(pd.read_stata(DATA / "gss_panel" / f, convert_categoricals=False,
                                columns=["age_1", "marital_1", "marital_2", "marital_3", "sexfreq_1", "hapmar_1",
                                         "wtpannr12"]))
g = pd.concat(frames)
g = g[(g.marital_1 == 1) & g.sexfreq_1.between(0, 6)].copy()
later = g[["marital_2", "marital_3"]]
g = g[later.notna().any(axis=1) & ~later.isin([2]).any(axis=1)].copy()
g["split"] = g[["marital_2", "marital_3"]].isin([3, 4]).any(axis=1).astype(int)
g["nosex"] = (g.sexfreq_1 == 0).astype(int)
g["age"] = g.age_1
g["agesq"] = g.age ** 2
g["w"] = g.wtpannr12.fillna(1)
g["w"] /= g.w.mean()

# A: split rate by age, sexless vs not (NSFH)
split_by_age = {s: [wpct(n1.split[(n1.ab == a) & (n1.nosex == s)], n1.w[(n1.ab == a) & (n1.nosex == s)])
                    for a in AGES] for s in (0, 1)}
n_sexless = [int(((n1.ab == a) & (n1.nosex == 1)).sum()) for a in AGES]
share_sexless = [wpct(n1.nosex[n1.ab == a], n1.w[n1.ab == a]) for a in AGES]

# B: odds ratios, raw then adjusted
nf = n1.dropna(subset=["dur", "health"])
gf = g.dropna(subset=["age", "hapmar_1"])
ORS = [("NSFH: no sex in past month, split within ~5 yrs", [
           ("Raw", odds_ratio("split ~ nosex", nf)),
           ("+ age, marriage length,\n   kids, health", odds_ratio("split ~ nosex + age + agesq + dur + kids + C(health)", nf)),
           ("+ marriage rating", odds_ratio("split ~ nosex + age + agesq + dur + kids + C(health) + C(E701)", nf))]),
       ("GSS panels: no sex in past year, split within 2–4 yrs", [
           ("Raw", odds_ratio("split ~ nosex", gf)),
           ("+ age", odds_ratio("split ~ nosex + age + agesq", gf)),
           ("+ marital happiness", odds_ratio("split ~ nosex + age + agesq + C(hapmar_1)", gf))])]

# C: share rating the marriage 4 or lower, by age (NSFH)
low_by_age = {s: [wpct(n1.E701[(n1.ab == a) & (n1.nosex == s)] <= 4, n1.w[(n1.ab == a) & (n1.nosex == s)])
                  for a in AGES] for s in (0, 1)}

# D: still sexless ~5 years later, couples still together (NSFH)
stay = n1[(n1.split == 0) & n1.MT608.between(0, 95)]
persist = {s: [wpct(stay.MT608[(stay.ab == a) & (stay.nosex == s)] == 0, stay.w[(stay.ab == a) & (stay.nosex == s)])
               for a in AGES] for s in (0, 1)}

pb.apply()
fig = plt.figure(figsize=(14, 11))
gs = fig.add_gridspec(2, 2, width_ratios=[1, 1], left=0.06, right=0.97, top=0.84, bottom=0.13, wspace=0.28,
                      hspace=0.5)
axA, axB = fig.add_subplot(gs[0, 0]), fig.add_subplot(gs[0, 1])
axC, axD = fig.add_subplot(gs[1, 0]), fig.add_subplot(gs[1, 1])
SEXLESS, ACTIVE = pb.RED, pb.NAVY
x = np.arange(len(AGES))


def paired_bars(ax, data, ylim, fmt="{:.0f}%"):
    for i, (s, color) in enumerate([(0, ACTIVE), (1, SEXLESS)]):
        ax.bar(x + (i - 0.5) * 0.38, data[s], width=0.36, color=color)
        for xi, v in zip(x, data[s]):
            ax.text(xi + (i - 0.5) * 0.38, v + ylim * 0.012, fmt.format(v), ha="center", va="bottom", fontsize=9,
                    fontweight="bold", color=pb.INK)
    ax.set_xticks(x, AGES)
    ax.set_ylim(0, ylim)
    ax.set_yticks([])
    for s_ in ax.spines.values():
        s_.set_visible(False)


LEGEND = [Patch(color=ACTIVE, label="Had sex in the past month"), Patch(color=SEXLESS, label="No sex in the past month")]

paired_bars(axA, split_by_age, 40)
for xi, n, sh in zip(x, n_sexless, share_sexless):
    axA.text(xi, -5.2, f"{sh:.0f}% sexless\n(n = {n})", ha="center", va="top", fontsize=8.5, color=pb.INK2,
             linespacing=1.1)
axA.legend(handles=LEGEND, loc="upper right", fontsize=9, frameon=False)
axA.set_xlabel("Age at the first interview", color=pb.INK2, labelpad=44)
axA.set_title("A  Share split within ~5 years, by age (NSFH)", loc="left", fontsize=12, fontweight="bold", pad=10)

yb, labels, y0 = [], [], 0
for block, rows in ORS:
    axB.text(0.01, y0 + 0.15, block, fontsize=10, fontweight="bold", color=pb.INK2, va="bottom",
             transform=axB.get_yaxis_transform(), bbox=dict(facecolor=pb.SURFACE, edgecolor="none", pad=1.5))
    for label, (orr, lo, hi) in rows:
        y0 -= 1
        color = pb.RED if label.startswith("+ age") else pb.NAVY
        axB.plot([lo, hi], [y0, y0], color=color, lw=2.2, solid_capstyle="round")
        axB.scatter([orr], [y0], s=60, color=color, zorder=3, edgecolor=pb.SURFACE, linewidth=1.2)
        axB.text(hi * 1.08, y0, f"{orr:.1f}×", va="center", fontsize=9.5, fontweight="bold", color=pb.INK)
        yb.append(y0)
        labels.append(label)
    y0 -= 0.9
axB.axvline(1, color=pb.INK2, lw=0.8)
axB.set_xscale("log")
axB.set_xlim(0.5, 9)
axB.set_xticks([0.5, 1, 2, 4, 8], ["0.5×", "1×", "2×", "4×", "8×"])
axB.minorticks_off()
axB.set_yticks(yb, labels, fontsize=9.5)
axB.set_ylim(y0 + 0.4, 0.9)
axB.grid(axis="x")
axB.set_xlabel("Odds of splitting, sexless vs not (95% interval)", color=pb.INK2)
axB.set_title("B  Hold age fixed and the sexless penalty appears", loc="left", fontsize=12, fontweight="bold", pad=10)

paired_bars(axC, low_by_age, 55)
axC.legend(handles=LEGEND, loc="upper right", fontsize=9, frameon=False)
axC.set_xlabel("Age at the first interview", color=pb.INK2)
axC.set_title("C  Rate the marriage 4 or lower out of 7 (NSFH)", loc="left", fontsize=12, fontweight="bold", pad=10)

paired_bars(axD, persist, 100)
axD.legend(handles=[Patch(color=ACTIVE, label="Had sex at the first interview"),
                    Patch(color=SEXLESS, label="Sexless at the first interview")],
           loc="upper left", fontsize=9, frameon=False)
axD.set_xlabel("Age at the first interview", color=pb.INK2)
axD.set_title("D  No sex in the past month ~5 years later, couples still together", loc="left", fontsize=12,
              fontweight="bold", pad=10)

young = (n1.age < 45)
young_rates = [wpct(n1.split[young & (n1.nosex == s)], n1.w[young & (n1.nosex == s)]) for s in (1, 0)]
fig.text(0.06, 0.955, "A dead bedroom isn't harmless: under 45 it roughly doubles the chance of splitting",
         fontsize=16, fontweight="bold", color=pb.INK)
fig.text(0.06, 0.915, f"Overall it looks like baseline risk only because most sexless marriages are older ones, which "
         f"rarely end. Under 45: {young_rates[0]:.0f}% of sexless couples split within ~5 years vs {young_rates[1]:.0f}% "
         "of the rest", fontsize=11, color=pb.INK2)
fig.text(0.06, 0.015, f"Source: National Survey of Families and Households, 1987–88 married respondents followed to "
         f"1992–94 (n = {len(n1):,});\nGSS 2006, 2008 and 2010 panels, married at wave 1 and followed 2–4 years "
         f"(n = {len(g):,}). Weighted; widowhood excluded.\nB: weighted logistic regressions; NSFH controls are age and "
         "age squared, years in the current marriage, children under 18 at home and self-rated health, then the 1–7 "
         "marriage rating;\nGSS controls are age and age squared, then marital happiness. Young sexless cells are small: "
         "A's under-45 sexless bars rest on 66–83 people each.",
         fontsize=9, color=pb.MUTED, linespacing=1.4)

# Single-panel versions for "SaRGCJ single graphs" (the Sex and relationships post), methods: sex-dynamics
import pb_singles  # noqa: E402

S = pb_singles.SARGCJ
NSFH_FOOT = (f"Source: National Survey of Families and Households, 1987–88 married respondents followed to 1992–94 "
             f"(n = {len(n1):,}), weighted; widowhood excluded. Sexless = no sex in the past month.")
S.export(fig, axA, "sargcj_sexless_split_by_age",
         f"Under 45, sexless couples split about twice as often: {young_rates[0]:.0f}% vs {young_rates[1]:.0f}% "
         "within ~5 years",
         "Share of married couples who split within ~5 years, by age and whether they had sex in the past month. US.",
         NSFH_FOOT + " Young sexless cells are small: the under-45 sexless bars rest on 66–83 people each.",
         size=(8.5, 6.8), xlab_room=1.25, panel_title="Split within ~5 years, by age")
S.export(fig, axB, "sargcj_sexless_split_odds", "Hold age fixed and a sexless marriage's odds of splitting more than double",
         "Odds of splitting for sexless vs other married couples, raw and with controls, in two US panel surveys.",
         f"Sources: NSFH 1987–88 followed to 1992–94 (n = {len(n1):,}); GSS 2006, 2008 and 2010 panels, married at "
         f"wave 1 and followed 2–4 years (n = {len(g):,}). Weighted logistic regressions; NSFH controls are age and age "
         "squared, years in the current marriage, children under 18 at home and self-rated health, then the 1–7 "
         "marriage rating; GSS controls are age and age squared, then marital happiness.",
         size=(9, 6.8), left=0.27, panel_title="Odds of splitting, sexless vs not")
S.export(fig, axC, "sargcj_sexless_low_rating",
         "Sexless spouses are far likelier to rate their marriage 4 or lower out of 7, at every age",
         "Share of married people rating their marriage 4 or lower on a 1–7 scale, by age and whether they had sex in "
         "the past month. US.", NSFH_FOOT, size=(8.5, 6.4), panel_title="Rate the marriage 4 or lower out of 7")
S.export(fig, axD, "sargcj_sexless_persists",
         f"From 35 on, a dead bedroom rarely revives: {persist[1][1]:.0f}–{max(persist[1]):.0f}% of sexless couples "
         "are still sexless ~5 years later",
         "Share with no sex in the past month at the second interview, couples still together, by age and whether "
         "they were sexless at the first. US.", NSFH_FOOT, size=(8.5, 6.4),
         panel_title="No sex in the past month ~5 years later")

NOTES.mkdir(parents=True, exist_ok=True)
OUT.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(OUT),
                str(NOTES / (OUT.stem + "_wm.png"))], check=True)
print("split", {s: np.round(v, 1) for s, v in split_by_age.items()}, "n sexless", n_sexless,
      "share", np.round(share_sexless, 1))
for block, rows in ORS:
    print(block, [(label.replace("\n", " "), np.round(v, 2)) for label, v in rows])
print("low", {s: np.round(v, 1) for s, v in low_by_age.items()})
print("persist", {s: np.round(v, 1) for s, v in persist.items()}, "young", np.round(young_rates, 1))
```

### `nsfh_marriage_ledger_chart.py`

```python
"""Marriage quality the honest way: NSFH problem ledger, both spouses' ratings, whether ratings predict splits,
and how people who split feel afterwards.

Data: notebooks/us_public_data/nsfh/wave2/ICPSR_06906 (NSFH Wave 2, 1992-94; self-enumerated questionnaires of the
main respondent DS0004 and spouse DS0005; weight MUFINW93 and NSFH1 union status MUT1UTRA from DS0007),
nsfh/wave1/ICPSR_06041 (Wave 1, 1987-88; weight AWEIGHT) and nsfh/wave3 (2001-03 marriage history and status file).
Waves link on MCASEID (= Wave 3 case id).
A, B, C: currently married main respondents (answered the married-couple section, MT601).
D: Wave 2 respondents who had separated from their Wave 1 partner (MT313F).
C: share split by the next wave, by the respondent's own rating, for two windows: the Wave 1 marriage to Wave 2
   (about 5 years, MUT1UTRA) and the Wave 2 marriage to Wave 3 (about 9 years, from the marriage history); widowhood
   dropped. "Serious trouble" = rates the marriage 4 or lower, puts the chance of separating at even or higher, or
   expects to be happier separated. Only about half of Wave 2 was re-interviewed at Wave 3 and dropouts skew toward
   the unstable, so that window's rates run low. The stacked bar is the Wave 2 cross-section of ratings.
The spouse file (DS0005) links to the main respondent on MCASEID; its CASEID is its own row index.
Run:  uv run --with pandas,pyreadstat,matplotlib,pillow,fonttools python notebooks/marital_happiness/nsfh_marriage_ledger_chart.py
"""
import re
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import pyreadstat

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
W2 = HERE.parent / "us_public_data" / "nsfh" / "wave2" / "ICPSR_06906"
W1 = HERE.parent / "us_public_data" / "nsfh" / "wave1" / "ICPSR_06041"
W3 = HERE.parent / "us_public_data" / "nsfh" / "wave3"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes" / "Marriage"
OUT = NOTES.parent / "Unwatermarked graphs" / "Marriage" / "nsfh_marriage_ledger.png"


def w2(ds, cols):
    return pd.read_stata(W2 / f"DS{ds}" / f"06906-{ds}-Data.dta", convert_categoricals=False, columns=cols)


ITEMS = ["MT601", "MT620G", "MT624", "MT627", "MT608", "MT614C", "MT615"]
resp = w2("0004", ["CASEID", "MCASEID", "MT313F"] + ITEMS).merge(w2("0007", ["CASEID", "MUFINW93"]))
spouse = w2("0005", ["MCASEID", "CT601"])
mar = resp[resp.MT601.between(1, 7)].merge(spouse, on="MCASEID", how="left")


def share(df, mask, valid):
    d = df[valid]
    return np.average(mask[valid], weights=d.MUFINW93) * 100


# A: problem ledger
LEDGER = [("Thought the marriage was in trouble, past year", mar.MT624 == 1, mar.MT624.isin([1, 2])),
          ("No sex in the past month", mar.MT608 == 0, mar.MT608 < 99),
          ("Rates the marriage 4 or lower out of 7", mar.MT601 <= 4, mar.MT601.between(1, 7)),
          ("Chance of separating: even or higher", mar.MT627 >= 3, mar.MT627.between(1, 5)),
          ("Would be happier separated", mar.MT620G >= 4, mar.MT620G.between(1, 5)),
          ("Heated arguments often or always", mar.MT614C >= 4, mar.MT614C.between(1, 5)),
          ("Physical fight in the past year", mar.MT615 == 1, mar.MT615.isin([1, 2]))]
all_valid = np.logical_and.reduce([v for _, _, v in LEDGER])
any_flag = np.logical_or.reduce([m for _, m, _ in LEDGER])
serious = (mar.MT601 <= 4) | (mar.MT627 >= 3) | (mar.MT620G >= 4)
ledger = [(label, share(mar, m, v)) for label, m, v in LEDGER]
ledger_any = share(mar, any_flag, all_valid)
ledger_serious = share(mar, serious, all_valid)

# B: both spouses' 1-7 ratings
cpl = mar[mar.CT601.between(1, 7)]
lo, hi = np.minimum(cpl.MT601, cpl.CT601), np.maximum(cpl.MT601, cpl.CT601)
COUPLE = [("Both happy (6–7)", lo >= 6), ("One happy, one not", (hi >= 6) & (lo <= 5)), ("Neither (both ≤5)", hi <= 5)]
couple = [(label, np.average(m, weights=cpl.MUFINW93) * 100) for label, m in COUPLE]
both7 = np.average(lo == 7, weights=cpl.MUFINW93) * 100

# C: own rating -> split by the next wave
def split_rate(df, mask, wt):
    return np.average(df.split[mask], weights=df[wt][mask]) * 100


BUCKETS = [("1–3", 0, 3), ("4", 4, 4), ("5", 5, 5), ("6", 6, 6), ("7", 7, 7)]

# Wave 1 -> Wave 2
w1 = pd.read_stata(W1 / "DS0001" / "06041-0001-Data.dta", convert_categoricals=False,
                   columns=["MCASEID", "E701", "E713D", "E718", "AWEIGHT"])
w1 = w1[w1.E701.between(1, 7)].merge(w2("0004", ["CASEID", "MCASEID"]).merge(w2("0007", ["CASEID", "MUT1UTRA"])))
w1 = w1[w1.MUT1UTRA.isin([3, 4, 7, 8])]  # marriage to separation / divorce / still intact / reunited
w1["split"] = w1.MUT1UTRA.isin([3, 4])
w1["serious"] = (w1.E701 <= 4) | w1.E718.between(3, 5) | w1.E713D.between(4, 5)

# Wave 2 -> Wave 3
mh, _ = pyreadstat.read_sav(W3 / "marhist111605.sav")
st, _ = pyreadstat.read_sav(W3 / "statusfile_010307.sav", usecols=["caseid", "r2intyr", "r2intmo", "r3intyr_", "r3intmo_"])
st["cm2"] = st.r2intyr * 12 + st.r2intmo
st["cm3"] = (st.r3intyr_ - 1900) * 12 + st.r3intmo_
mh = mh.merge(st, left_on="case", right_on="caseid")
slots = sorted({m.group(1) for c in mh.columns if (m := re.match(r"howend(\d+)", c))})


def w3_outcome(r):
    for k in slots:
        md, how, end = r[f"mardat{k}"], r[f"howend{k}"], r[f"enddat{k}"]
        if pd.isna(md) or md >= 9999 or pd.isna(how) or md > r.cm2:
            continue
        if how == 8 or (0 < end < 9999 and end > r.cm2):
            if how == 8 or end > r.cm3:
                return "intact"
            return {2: "split", 3: "split", 4: "widowed"}.get(how)
    return None


mh["w3"] = mh.apply(w3_outcome, axis=1)
fol = mar.merge(mh[["case", "w3"]].rename(columns={"case": "MCASEID"}))
fol = fol[fol.w3.isin(["intact", "split"])]
fol["split"] = fol.w3 == "split"
fol["serious"] = (fol.MT601 <= 4) | fol.MT627.between(3, 5) | fol.MT620G.between(4, 5)
WINDOWS = [("1987–88 → 1992–94", w1, "E701", "AWEIGHT", pb.NAVY),
           ("1992–94 → 2001–03", fol, "MT601", "MUFINW93", pb.GRAYS[0])]
split_tab = {}
for name, d, col, wt, _ in WINDOWS:
    rows_ = [split_rate(d, d[col].between(a, b), wt) for _, a, b in BUCKETS]
    rows_ += [split_rate(d, d.serious, wt), split_rate(d, ~d.serious, wt)]
    split_tab[name] = rows_
split_all = {name: np.average(d.split, weights=d[wt]) * 100 for name, d, _, wt, _ in WINDOWS}
C_LABELS = [label for label, _, _ in BUCKETS] + ["Serious\ntrouble", "Everyone\nelse"]
bucket_share = [np.average(mar.MT601.between(a, b), weights=mar.MUFINW93) * 100 for _, a, b in BUCKETS]

# D: separated since Wave 1, happiness vs before
sep = resp[resp.MT313F.between(1, 5)]
AFTER = ["Much worse", "Worse", "Same", "Better", "Much better"]
after = [np.average(sep.MT313F == k, weights=sep.MUFINW93) * 100 for k in range(1, 6)]

pb.apply()
fig = plt.figure(figsize=(14, 8.8))
gs = fig.add_gridspec(2, 2, width_ratios=[1.15, 1], height_ratios=[1.7, 0.6], left=0.04, right=0.97, top=0.84,
                      bottom=0.19, wspace=0.18, hspace=0.42)
axA = fig.add_subplot(gs[0, 0])
gsC = gs[0, 1].subgridspec(2, 1, height_ratios=[1, 0.16], hspace=0.62)
axC, axS = fig.add_subplot(gsC[0]), fig.add_subplot(gsC[1])
axB, axD = fig.add_subplot(gs[1, 0]), fig.add_subplot(gs[1, 1])


def clean(ax):
    ax.set_xticks([])
    for s in ax.spines.values():
        s.set_visible(False)


rows = ledger + [("Any of the above", ledger_any), ("Serious: rates ≤4, split likely, or happier apart", ledger_serious)]
y = np.arange(len(rows))[::-1].astype(float)
y[-2:] -= 0.4
for yi, (label, v) in zip(y, rows):
    color = pb.RED if label.startswith("Any") else (pb.GRAYS[2] if label.startswith("Serious") else pb.NAVY)
    axA.barh(yi, v, height=0.68, color=color)
    axA.text(v + 0.8, yi, f"{v:.0f}%", va="center", fontsize=10, fontweight="bold", color=pb.INK)
    axA.text(-1.5, yi, label, va="center", ha="right", fontsize=10, color=pb.INK,
             fontweight="bold" if label.startswith(("Any", "Serious")) else "normal")
axA.set_xlim(0, 50)
axA.set_yticks([])
clean(axA)
axA.set_position([0.33, *axA.get_position().bounds[1:]])
posA = axA.get_position()
axA.set_position([0.33, posA.y0, 0.20, posA.height])
fig.text(0.04, posA.y1 + 0.022, "A  Share of married people reporting each problem", fontsize=12, fontweight="bold",
         color=pb.INK)

COUPLE_COLORS = [(pb.NAVY, "white"), ("#dcdad4", pb.INK), (pb.RED, "white")]
left = 0
for (label, v), (color, txt) in zip(couple, COUPLE_COLORS):
    axB.barh(0, v, left=left, height=0.5, color=color, edgecolor=pb.SURFACE, linewidth=1.5)
    axB.text(left + v / 2, 0, f"{v:.0f}%", ha="center", va="center", fontsize=12, fontweight="bold", color=txt)
    axB.text(left + v / 2, -0.32, label, ha="center", va="bottom", fontsize=10, color=pb.INK2)
    left += v
axB.set_xlim(0, 100)
axB.set_ylim(0.6, -0.9)
axB.set_yticks([])
clean(axB)
axB.text(0, 0.32, f"Both spouses rate it 7 of 7: {both7:.0f}%", va="top", fontsize=10, color=pb.INK2)
axB.set_title(f"B  Couples where both spouses rated the marriage (n = {len(cpl):,})", loc="left", fontsize=12,
              fontweight="bold", pad=10)
posB = axB.get_position()
axB.set_position([0.04, posB.y0, 0.49, posB.height])

x = np.array([0, 1, 2, 3, 4, 5.6, 6.6])
for i, (name, *_, color) in enumerate(WINDOWS):
    vals = split_tab[name]
    axC.bar(x + (i - 0.5) * 0.38, vals, width=0.36, color=color, label=name)
    for xi, v in zip(x, vals):
        axC.text(xi + (i - 0.5) * 0.38, v + 0.6, f"{v:.0f}", ha="center", va="bottom", fontsize=9,
                 fontweight="bold", color=pb.INK)
axC.axvline(4.8, color=pb.GRID if hasattr(pb, "GRID") else "#e4e3df", lw=1)
axC.set_xticks(x, C_LABELS)
axC.set_xlabel("Own rating of the marriage, 1 (very unhappy) to 7 (very happy)", color=pb.INK2, x=0.36)
axC.set_ylim(0, 30)
axC.set_yticks([])
for s_ in axC.spines.values():
    s_.set_visible(False)
axC.set_ylim(0, 36)
axC.legend(loc="upper left", bbox_to_anchor=(0.36, 1.0), fontsize=9, frameon=False,
           title="% split by the next interview", title_fontsize=9, alignment="left")
axC.set_title("C  Did they see it coming? Share whose marriage ended", loc="left", fontsize=12,
              fontweight="bold", pad=10)

left = 0
for (label, _, _), v, color in zip(BUCKETS, bucket_share, [pb.GRAYS[1], pb.GRAYS[0], pb.NAVY_RAMP[0],
                                                            pb.NAVY_RAMP[1], pb.NAVY]):
    axS.barh(0, v, left=left, height=1, color=color, edgecolor=pb.SURFACE, linewidth=1.5)
    axS.text(left + v / 2, 0, f"{v:.0f}%", ha="center", va="center", fontsize=9, fontweight="bold",
             color=pb.INK if color == pb.NAVY_RAMP[0] else "white")
    axS.text(left + v / 2, 0.62, label, ha="center", va="top", fontsize=8.5, color=pb.INK2)
    left += v
axS.set_xlim(0, 100)
axS.set_ylim(0.5, -0.5)
axS.set_yticks([])
clean(axS)
axS.set_title(f"Share giving each rating, 1992–94; {ledger_serious:.0f}% are in serious trouble",
              loc="left", fontsize=10, color=pb.INK2, pad=4)

AFTER_COLORS = [(pb.RED, "white"), ("#e59a95", pb.INK), ("#dcdad4", pb.INK), (pb.NAVY_RAMP[0], pb.INK),
                (pb.NAVY, "white")]
left = 0
for label, v, (color, txt) in zip(AFTER, after, AFTER_COLORS):
    axD.barh(0, v, left=left, height=0.5, color=color, edgecolor=pb.SURFACE, linewidth=1.5)
    if v >= 6:
        axD.text(left + v / 2, 0, f"{v:.0f}%", ha="center", va="center", fontsize=11, fontweight="bold", color=txt)
    else:
        axD.text(left, 0.32, f"{label}: {v:.0f}%", ha="left", va="top", fontsize=10, color=pb.INK2)
    if v >= 8:
        axD.text(left + v / 2, -0.32, label, ha="center", va="bottom", fontsize=10, color=pb.INK2)
    left += v
axD.set_xlim(0, 100)
axD.set_ylim(0.75, -0.9)
axD.set_yticks([])
clean(axD)
axD.set_title(f"D  Separated since 1987–88: overall happiness vs before (n = {len(sep):,})", loc="left",
              fontsize=12, fontweight="bold", pad=10)

fig.text(0.04, 0.955, f"About {ledger_serious:.0f}% of marriages are in serious trouble, and the people in them know it",
         fontsize=16, fontweight="bold", color=pb.INK)
fig.text(0.04, 0.915, f"National Survey of Families and Households, married couples 1987–94, followed to 1992–2003. "
         f"Low ratings predicted splits; {after[3] + after[4]:.0f}% of those who left say they're happier",
         fontsize=11, color=pb.INK2)
fig.text(0.04, 0.02, f"Source: NSFH Waves 1–3, private self-administered questionnaires, weighted. A, B and the "
         f"stacked bar: Wave 2, n = {len(mar):,} married respondents, all ages (no sex in the past month rises with age).\n"
         "Serious trouble = rates the marriage ≤4, puts the chance of separating at even or higher, or expects to be "
         "happier apart.\n"
         f"C: n = {len(w1):,} marriages followed ~5 years ({split_all[WINDOWS[0][0]]:.0f}% split) and {len(fol):,} "
         f"followed ~9 years ({split_all[WINDOWS[1][0]]:.0f}% split), widowhood excluded. Only half of Wave 2 was "
         "re-interviewed in 2001–03 and unstable couples dropped out more, so that window runs low.\n"
         "D asks people who had separated since Wave 1 how happy they are now compared with before.",
         fontsize=9, color=pb.MUTED, linespacing=1.4)

# Panel B alone, for "SaRGCJ single graphs" (the Sex and relationships post), methods: sex-dynamics
import pb_singles  # noqa: E402

pb_singles.SARGCJ.export(
    fig, axB, "sargcj_couple_ratings",
    f"In only {couple[0][1]:.0f}% of marriages are both spouses happy; in {couple[1][1]:.0f}% one of them isn't",
    "US married couples where both spouses rated the marriage from 1 (very unhappy) to 7 (very happy), 1992–94.",
    f"Source: National Survey of Families and Households, Wave 2 (1992–94), private self-administered questionnaires "
    f"of both spouses, weighted; n = {len(cpl):,} couples, all ages. Happy = rates the marriage 6 or 7.",
    size=(8.5, 4.6), left=0.06, right=0.94, title_room=0.5, xlab_room=0.35,
    panel_title="Both spouses' ratings of the marriage")

NOTES.mkdir(parents=True, exist_ok=True)
OUT.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(OUT),
                str(NOTES / (OUT.stem + "_wm.png"))], check=True)
print(ledger, ledger_any, ledger_serious, couple, both7, split_tab, split_all, bucket_share, after, sep="\n")
```
