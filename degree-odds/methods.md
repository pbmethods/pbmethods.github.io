# What raises a child's odds of finishing college, and what it costs

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-29.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/degree-odds/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `attainment_review.py`

```text
Which interventions raise a child's chance of finishing a bachelor's degree (BA), and what does each extra
percentage point cost? Evidence review with a pass/fail bar fixed before the search (2026-12-29).

Question. For professional-class (PMC) and for low-income families: dollars per child per percentage point (pt) of
added BA completion, with embryo selection judged by the same standard as school programs.

Starting stance. Education research has weak standards and effects usually fade, so everything starts at "unknown".
Controls in observational studies are not trusted to remove selection. A single positive trial is assumed to be
overstated. Sellers' own studies do not count until someone else confirms them.

BA completion must be measured at least five years after high school (added after a 2.2% four-year completion rate in
Milwaukee showed that four years is too early).

Qualified study: randomized trial or admission lottery, regression discontinuity, or within-family comparison; BA
completion measured; at least 500 people analysed; standard error available; evaluator is not the seller.

Verdicts (coded in verdict(), tested in test_attainment_review.py):
  HOLDS UP     two or more independent teams with 95% intervals above zero, and no contrary qualified study
  LEANING YES  exactly one qualified randomized positive with 1,000+ people that survived a search for critiques.
               Treated as probably overstated: priced at the full effect and at half of it
  CONFLICTED   a qualified positive and a qualified study whose interval excludes it. Priced only on the pooled average
  NO EFFECT    a qualified study whose 95% upper bound is under 3 pt, and no qualified positive. If BAs were never
               measured: a large trial or bias-corrected meta-analysis with a test-score upper bound under 0.20 SD
               One precise null is enough; an imprecise, insignificant study does not overturn it
  UNKNOWN      everything else, including lone threshold studies. No price
  MODELED      embryo selection. The genetics is replicated, but no selected child has reached college

Pooling: DerSimonian-Laird random effects. Grants are pooled as points per $1,000, because awards differ several-fold.

Per-point prices are averages for one tested package, for comparison only. Effects saturate (in the Nebraska trial, +12 pt for
students with below-median grades and +4 for the rest), so they must not be multiplied up into larger budgets.

Costs: 2025 dollars by CPI-U, full cost to whoever pays, not discounted. Every row's source is in costs.csv.

Embryo selection model: attainment_cost_model.py (20,000 draws). Embryos are transferred best score first until a
live birth. Gain = within-family effect of the score x accuracy x sqrt(within-family share of score variance) x expected
rank of the child born, turned into BA chances with a normal liability curve at a 40-80% baseline. Two scores:
the academic one (Okbay et al. 2022; sibling shrinkage replicated by Howe et al. 2022) and the vendor's own sibling
estimate (0.154 SD per SD, Herasight, not independently replicated). Fee $25,000-50,000 plus IVF where IVF is only for this.

Every study, number and page is in studies.csv; the search log and evidence table are in the run folder
runs/2026-12-29-attainment-lit-review.
```

### `degree_odds_chart.py`

```text
Chart: points added to the chance of finishing a bachelor's degree by one round of each program, with the price of that
round, for everything whose evidence supports a price, next to a list of what does not. Reads verdicts.csv and embryo.csv from
attainment_review.py (which holds the full method). Filled dot = measured or modeled gain; open dot = half of it.
Gain and price belong to the package that was tested. They must not be scaled into "more money, more points": effects
saturate. In the Nebraska trial itself the scholarship added 12 points for students with below-median grades and 4 for the rest.
Embryo rows use the vendor's own score (the product actually sold).
```

## Results

### `studies.csv`

| key | study | effect | se | n | design | outcome | independent | survived | se_source | locator |
|---|---|---|---|---|---|---|---|---|---|---|
| advising | Barr & Castleman 2021/2025 (Bottom Line) | 7.600 | 2.200 | 2422 | rct | ba | 1 | 1 | paper | EdWP 21-481 Table 3 |
| smallhs | Unterman & Shih 2026 (MDRC) | 2.500 | 1.270 | 14646 | rct | ba | 1 | 1 | upper bound from p<.05 | Figure 1 |
| scholarship | Angrist, Autor & Pallais 2022 (Nebraska) | 8.100 | 1.600 | 3639 | rct | ba | 1 | 1 | paper | QJE Table IV: 0.081 (0.016) |
| grants | Castleman & Long 2016 (Florida) | 4.600 | 2.000 | 6917 | rd | ba | 1 | 1 | paper | prior extraction |
| grants | Wisconsin Scholars trial (WWC 90125) | 1.400 | 1.200 | 16810 | rct | ba | 1 | 1 | derived, assumes 1,800 treated | WWC 90125: 63.63% vs 62.20% at six years; not significant (read) |
| earlycollege | Song et al. 2019 (AIR, 10 schools) | 5.200 | 2.500 | 2458 | rct | ba | 1 | 0 | derived from p=.037 | Appendix; p=.096 without one site and .159 random effects |
| earlycollege | Edmunds et al. (North Carolina) | 0.900 | 2.200 | 1687 | rct | ba | 1 | 1 | paper | SREE paper |
| charter | Cohodes & Pineda 2026 (MA suburban) | 11.900 | 3.700 | 3158 | rct | ba | 1 | 1 | paper | Pineda 2025 Table 2.3 |
| charter | Cohodes & Pineda 2026 (MA urban) | 4.200 | 2.100 | 11608 | rct | ba | 1 | 1 | paper | Pineda 2025 Table 2.3 |
| charter | Place & Gleason 2019 (federal, 31 schools) | -4.000 | 3.800 | 2466 | rct | ba | 1 | 1 | derived from p=.288 | NCEE 2019-4005 Table B.1 |
| selective | Dobbie & Fryer 2014 (Stuyvesant) | -1.600 | 2.100 | 9558 | rd | ba | 1 | 1 | paper | p.70 |
| selective | Dobbie & Fryer 2014 (Bronx Science) | -0.700 | 1.800 | 18709 | rd | ba | 1 | 1 | paper | p.70 |
| selective | Clark & Del Bono 2016 (Aberdeen 1950s) | 8.400 | 3.200 | 4469 | rd | ba | 1 | 1 | derived pool of men and women | Table 1 |
| selective | Kanninen et al. 2023 (Finland) | 3.600 | 1.600 | 12968 | rd | ba | 1 | 1 | paper | Table 4 |
| laterstart | Fredriksson & Ockert 2005 (Sweden, academic parents, 1960s) | 2.580 | 0.400 | 334851 | rd | ba | 1 | 1 | paper | IZA 1659 Table 7 |
| laterstart | Fredriksson & Ockert 2005 (same, 1970s cohorts) | -2.680 | 0.330 | 334851 | rd | ba | 1 | 1 | paper | IZA 1659 |
| laterstart | Dhuey et al. 2017 (Florida, high-SES) | 0.100 | 1.300 | 16923 | rd | ba | 1 | 1 | paper | Table 5 |
| laterstart | Dobkin & Ferreira 2010 (California) | 0.000 | 0.360 | 691000 | rd | ba | 1 | 1 | paper | Table 6A |
| asap | MDRC Ohio 2025 | 6.200 | 1.800 | 1501 | rct | ba | 1 | 1 | derived binomial | 17.6% vs 11.4% |
| asap | MDRC CUNY 2026 | -2.500 | 3.170 | 896 | rct | ba | 1 | 1 | paper | Technical Table A.7 |
| coaching | MAAPS 2023 (11 universities) | -0.000 | 0.900 | 10037 | rct | ba | 1 | 1 | derived | final report p=.692 |
| coaching | Bettinger & Baker 2014 (InsideTrack) | 4.000 | 2.300 | 1350 | rct | ba | 1 | 1 | derived from 90% significance | Table on completion |
| meritaid | Cohodes & Goodman 2014 (Adams, six-year BA) | -2.500 | 0.900 | 88152 | rd | ba | 1 | 1 | paper | six-year completion |
| smallclass | Dynarski et al. 2013 (STAR) | 0.900 | 0.800 | 11000 | rct | ba | 1 | 1 | paper | Table 4 |
| careeracad | Kemple & Willner 2008 (MDRC) | -1.900 | 1.940 | 1428 | rct | ba | 1 | 1 | derived binomial | Exhibit 8 (15.9 vs 17.8) |
| upwardbound | Seftor et al. 2009 (Mathematica) | 0.140 | 2.800 | 2800 | rct | ba | 1 | 1 | derived from p=.96 | Table (21.70 vs 21.56); N is about 2800 assigned |
| voucher | NYC voucher lottery (EdWP 20-221) | 1.400 | 1.600 | 2634 | rct | ba | 1 | 1 | paper | BA table |
| bostonprek | Gray-Lobe, Pathak & Walters 2023 | 3.500 | 3.300 | 3281 | rct | ba | 1 | 1 | paper | Table 3 |
| headstart | Pages et al. 2019 (siblings) | -1.600 | 2.800 | 1251 | family | ba | 1 | 1 | paper | EdWP 19-27 Table S11 |
| headstart | Bailey, Sun & Timpe 2021 (county rollout) | 12.000 | 3.100 | 22480000 | other | ba | 1 | 1 | paper | Table 1; not a qualifying design |
| abecedarian | Campbell et al. 2012 | 17.000 | 6.800 | 101 | rct | ba | 1 | 1 | derived | 23% vs 6% |
| betterhs | Deming et al. 2014 (out of a low-rated school) | 14.900 | 5.500 | 795 | rct | ba | 1 | 1 | paper | Table 3 col 5 |
| fouryear | Goodman, Hurwitz & Smith 2017 (Georgia) | 0.900 | 0.300 | 144676 | rd | ba | 1 | 1 | paper | Table 4A reduced form |
| fouryear | Zimmerman 2014 (Florida) | 5.700 | 3.760 | 6542 | rd | ba | 1 | 1 | derived from p=.13 | p.731 reduced form |
| fouryear | Kozakowski (Massachusetts) | 3.600 | 2.000 | 9602 | rd | ba | 1 | 1 | paper | reduced form |
| selectivecollege | Bleemer 2021 (UC ELC, per enrollee) | 30 |  | 8000 | rd | ba | 1 | 1 | none entered | abstract; about 30 pt for enrollees |
| stateprek | Durkin et al. 2022 (Tennessee, 6th grade math) | -0.178 | 0.050 | 2600 | rct | score | 1 | 1 | approximate from p<.001 | sixth-grade table |
| music | Sala & Gobet 2020 (active controls) | 0.056 | 0.064 | 5000 | meta | score | 1 | 1 | paper interval | 0.056 (-0.069, 0.182) |
| chess | Jerrim et al. 2017 | 0.001 | 0.077 | 4009 | rct | score | 1 | 1 | paper | maths one year later |
| braintraining | Sala & Gobet 2020 (corrected, far transfer) | 0.001 | 0.055 | 5000 | meta | score | 1 | 1 | paper interval | 0.001, SE 0.055 with active controls (re-read) |
| paidreading | Fryer 2011 (Dallas) | 0.012 | 0.069 | 1780 | rct | score | 1 | 1 | paper | same-year tests |
| mindset | Macnamara & Burgoyne 2023 | 0.010 | 0.020 | 97000 | meta | score | 1 | 1 | paper interval | 0.01 (-0.03, 0.05) |
| formula | Verfuerden et al. 2021 (7 trials, LCPUFA term) | -0.140 | 0.112 | 1607 | rct | score | 1 | 1 | abstract interval | -0.14 (-0.36, 0.08) |
| breastfeeding | Yang et al. 2018 (PROBIT, IQ at 16) | 0.067 | 0.071 | 13557 | rct | score | 1 | 1 | paper interval | +1.0 IQ (-1.0, 3.1) / 15 |
| promise | Bartik, Hershbein & Lachowska 2021 (Kalamazoo) | 7.900 | 5.200 | 500 | other | ba | 1 | 1 | paper | before-after comparison; N entered as a floor |
| grants | Denning, Marx & Turner 2019 (Texas Pell) | 3.300 | 0.970 | 37227 | rd | ba | 1 | 1 | scaled from 0.051 (0.015) per $1,000 at five years | IZA 11792 Table 4C and text |
| grants | Eng & Matsudaira 2021 (national Pell, per $1,000) | 0.360 | 0.670 | 1659130 | rd | ba | 1 | 1 | paper | dependent students; any college; six years: 0.0036 (0.0067) |
| meritgen | Scott-Clayton & Zafar 2016 (West Virginia PROMISE) | 4.000 | 2.800 | 8578 | rd | ba | 1 | 1 | paper | Table 3: six years 0.040 (0.028); ten years 0.019 (0.028) |
| paidreading | Fryer 2011 (Dallas, math) | 0.079 | 0.086 | 1780 | rct | score | 1 | 1 | paper | same-year tests; not the outcome the program targeted |
| paidgrades | Fryer 2011 (Chicago, reading) | -0.006 | 0.028 | 10628 | rct | score | 1 | 1 | paper | ninth grade; same-year tests |
| paidgrades | Fryer 2011 (Chicago, math) | -0.010 | 0.023 | 10628 | rct | score | 1 | 1 | paper | ninth grade; same-year tests |

_Every 1th row of 51 shown; full file: [studies.csv](studies.csv)._

### `verdicts.csv`

| key | label | who | buyer | verdict | note | effect | se | cost | price | price_best | price_half | price_high_cost | price_worst | per_1000 | per_1000_se |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| advising | Intensive college advising (Bottom Line) | LOW-INCOME | charity or city | LEANING YES | Closest contrary evidence: MAAPS, 10,037 students, no effect, but college-only advising. Never replicated by another provider. | 7.600 | 2.200 | 8039 | 1058 | 706 | 2116 | 1581 | 3654 |  |  |
| smallhs | New small high schools (New York City) | LOW-INCOME | school district | LEANING YES | Replaced failing schools; a system reform and not something a family buys. No replication on degrees. | 2.500 | 1.270 | 0 | 0 | -1473 | 0 | 3231 | 748000.000 |  |  |
| fouryear | Getting into a 4-year instead of a 2-year college | GENERAL | state and family | UNKNOWN | Three threshold studies all positive but only Georgia clears zero alone. Closest miss. | 2 | 1.226 |  |  |  |  |  |  |  |  |
| grants | Need-based college grants | LOW-INCOME | state or donor | CONFLICTED | Florida and Texas positive; Wisconsin and the national Pell study not significant. The lottery and the largest study are the ones showing no clear gain. |  |  | 1000 | 1395 | 676.900 | 2789 |  | inf | 0.717 | 0.388 |
| scholarship | Full scholarship (Nebraska) | LOW-INCOME | donor | LEANING YES | One large trial, +8.1. No replication found. A cheaper Milwaukee promise showed nothing at four years, too early to settle degrees. | 8.100 | 1.600 | 43810.000 | 5408 | 5408 | 10820.000 | 5408 | 8825 |  |  |
| charter | Charter schools | GENERAL | state | CONFLICTED | Massachusetts suburban +11.9 and urban +4.2 against a federal lottery trial at -4.0. | 4.084 | 3.869 | 0 | 0 | -3236 | 0 | 784.700 | inf |  |  |
| selective | Test-in and selective public high schools | GENERAL | free to family | CONFLICTED | Finland and 1950s Aberdeen positive; Stuyvesant and Bronx Science nothing. | 1.957 | 1.893 |  |  |  |  |  |  |  |  |
| laterstart | Starting school a year later | PMC | family | CONFLICTED | Sweden flips sign between decades; Florida high-SES and California about zero. | -0.011 | 1.304 |  |  |  |  |  |  |  |  |
| asap | CUNY-style community college support | LOW-INCOME | state | CONFLICTED | Ohio +6.2; the original CUNY trial shows nothing by year 14. | 2.241 | 4.332 | 14020.000 | 6255 | 3158 | 12510.000 | 7916 | inf |  |  |
| earlycollege | Early college high school | LOW-INCOME | school district | UNKNOWN | First trial +5.2 weakens when one site is dropped; North Carolina +0.9. | 2.886 | 2.144 |  |  |  |  |  |  |  |  |
| coaching | Coaching once in college | GENERAL | college | NO EFFECT | Early hint of +4 (not significant at 5%) was not repeated in an 11-university trial with an upper bound of 1.8. | 1.440 | 1.920 |  |  |  |  |  |  |  |  |
| meritaid | Taking merit aid at a weaker college | PMC | family | NO EFFECT | Lowers six-year graduation 2.5 points. Avoiding this is free. | -2.500 | 0.900 |  |  |  |  |  |  |  |  |
| smallclass | Smaller classes in K-3 | GENERAL | school district | NO EFFECT | Tennessee trial. Swedish high-income children +0.9 (0.5) per pupil fewer stays unresolved. | 0.900 | 0.800 |  |  |  |  |  |  |  |  |
| careeracad | Career academies | LOW-INCOME | school district | NO EFFECT | Earnings gains but no degree gain. | -1.900 | 1.940 |  |  |  |  |  |  |  |  |
| stateprek | State pre-K (Tennessee) | LOW-INCOME | state | NO EFFECT | Children assigned to it scored lower in sixth grade. |  |  |  |  |  |  |  |  |  |  |
| braintraining | Brain training | GENERAL | family | NO EFFECT | Best counterexample: a 2025 German trial (+15.7 pt academic-track entry; 393 children followed; unreplicated). |  |  |  |  |  |  |  |  |  |  |
| music | Music lessons | GENERAL | family | NO EFFECT | Active-control trials. |  |  |  |  |  |  |  |  |  |  |
| chess | Chess lessons | GENERAL | family | NO EFFECT | 100-school trial. |  |  |  |  |  |  |  |  |  |  |
| paidreading | Paying kids per book read | LOW-INCOME | family | NO EFFECT | Tested the same year only. Reading +0.01 SD rules out a gain of 0.2; math +0.08 does not. |  |  |  |  |  |  |  |  |  |  |
| mindset | Growth-mindset lessons | GENERAL | school | NO EFFECT | Bias-corrected meta-analysis. |  |  |  |  |  |  |  |  |  |  |
| formula | Enriched infant formula (incl. DHA) | GENERAL | family | NO EFFECT | Seven trials followed to age-16 exams. |  |  |  |  |  |  |  |  |  |  |
| breastfeeding | Breastfeeding promotion | GENERAL | health system | UNKNOWN | Misses the no-effect line by a hair (upper bound 0.207 SD against 0.20). |  |  |  |  |  |  |  |  |  |  |
| upwardbound | Upward Bound | LOW-INCOME | federal | UNKNOWN | +0.1 point but too imprecise to exclude 3. A reanalysis disputes the weights. | 0.140 | 2.800 |  |  |  |  |  |  |  |  |
| voucher | Private-school voucher (New York City) | LOW-INCOME | donor | UNKNOWN | No detected effect; could still be up to 4.5. | 1.400 | 1.600 |  |  |  |  |  |  |  |  |
| bostonprek | Public pre-K (Boston) | LOW-INCOME | city | UNKNOWN | Positive on enrollment; degree result not distinguishable from zero. | 3.500 | 3.300 |  |  |  |  |  |  |  |  |
| headstart | Head Start | LOW-INCOME | federal | UNKNOWN | Sibling study -1.6. The famous +12 comes from a county rollout and a 15% take-up rescaling. | -1.600 | 2.800 |  |  |  |  |  |  |  |  |
| abecedarian | Abecedarian (full-time care from birth) | LOW-INCOME | state | UNKNOWN | 101 children. |  |  |  |  |  |  |  |  |  |  |
| betterhs | Escaping a low-rated high school by lottery | LOW-INCOME | school district | UNKNOWN | Large but only 795 students. | 14.900 | 5.500 |  |  |  |  |  |  |  |  |
| selectivecollege | More selective college | LOW-INCOME | family | UNKNOWN | UC threshold study about +30 for disadvantaged entrants; a Michigan trial found no gain after six years. |  |  |  |  |  |  |  |  |  |  |
| sharedreading | Reading aloud and book gifts | GENERAL | family | UNKNOWN | No study follows children to degrees. |  |  |  |  |  |  |  |  |  |  |
| mozart | Baby Mozart | PMC | family | UNKNOWN | No trial in infants with a later school outcome. |  |  |  |  |  |  |  |  |  |  |
| babyvideo | Baby videos | PMC | family | UNKNOWN | 72 infants; no gain in words learned. |  |  |  |  |  |  |  |  |  |  |
| babysign | Baby sign language | PMC | family | UNKNOWN | 40 infants; no lasting outcome measured. |  |  |  |  |  |  |  |  |  |  |
| bilingual | Bilingual upbringing or immersion | GENERAL | family | UNKNOWN | Portland lottery: +0.22 SD reading at grade 8 (343 pupils). Attention benefit vanishes after bias correction. |  |  |  |  |  |  |  |  |  |  |
| privateschool | Private school for affluent children | PMC | family | UNKNOWN | No lottery or threshold study. |  |  |  |  |  |  |  |  |  |  |
| ibap | IB and AP programs | PMC | family | UNKNOWN | AP credit speeds degrees up; six-year completion moves about a point or less. IB: only matched comparisons. |  |  |  |  |  |  |  |  |  |  |
| tutoring | Private or high-dosage tutoring | GENERAL | family or school | UNKNOWN | Raises test scores; degrees never measured. |  |  |  |  |  |  |  |  |  |  |
| satprep | SAT prep and retakes | PMC | family | UNKNOWN | Enrollment only. |  |  |  |  |  |  |  |  |  |  |
| familymoney | More family money | GENERAL | - | UNKNOWN | Lottery wins: +0.6 point college ENTRY per $100k. Swedish wins: no effect on grades or skills. |  |  |  |  |  |  |  |  |  |  |
| adhd | ADHD medication | GENERAL | family | UNKNOWN | No trial with a degree outcome. |  |  |  |  |  |  |  |  |  |  |
| mto | Moving to a better area (MTO) | LOW-INCOME | federal | UNKNOWN | College entry only. |  |  |  |  |  |  |  |  |  |  |
| montessori | Montessori pre-K | GENERAL | family | UNKNOWN | Lottery trial ends in kindergarten. |  |  |  |  |  |  |  |  |  |  |
| nudges | Nudges and texting | LOW-INCOME | state | UNKNOWN | National aid-form campaigns reaching 800000 students raised neither aid nor enrollment (abstract). No degree result found. |  |  |  |  |  |  |  |  |  |  |
| perry | Perry Preschool | LOW-INCOME | state | UNKNOWN | About 120 children. |  |  |  |  |  |  |  |  |  |  |
| ihdp | Infant Health and Development Program | LOW-INCOME | state | UNKNOWN | 985 babies; mixed at age 18 (heavier babies gained and lighter ones did not). No degree outcome. |  |  |  |  |  |  |  |  |  |  |
| homevisit | Nurse home visiting | LOW-INCOME | state | UNKNOWN | No study with a BA result found. |  |  |  |  |  |  |  |  |  |  |
| promise | Free college tuition (promise programs) | GENERAL | state or donor | UNKNOWN | Kalamazoo +7.9 (5.2) from a before-after comparison. Milwaukee trial: zero at four years, when 2.2% of the comparison group had finished. |  |  |  |  |  |  |  |  |  |  |
| schoolspending | Raising school spending generally | GENERAL | state | UNKNOWN | Positive on graduation and college entry in quasi-experiments; authors of the 2024 review warn the average predicts little. BA not pooled. |  |  |  |  |  |  |  |  |  |  |
| meritgen | Merit aid in general | PMC | state | UNKNOWN | West Virginia: +4.0 (2.8) at six years and +1.9 (2.8) at ten, so mostly faster graduation. Too imprecise to call. | 4 | 2.800 |  |  |  |  |  |  |  |  |
| paidgrades | Paying kids for grades | LOW-INCOME | family | NO EFFECT | Chicago ninth graders: no test-score gain the same year. Later outcomes not measured. |  |  |  |  |  |  |  |  |  |  |
| bettersuburb | Moving to a better area (affluent family) | PMC | family | UNKNOWN | No lottery, threshold or sibling study of degrees in affluent families found. |  |  |  |  |  |  |  |  |  |  |

_Every 1th row of 51 shown; full file: [verdicts.csv](verdicts.csv)._

### `costs.csv`

| key | cost_lo | cost_mid | cost_hi | dollar_year | source |
|---|---|---|---|---|---|
| advising | 4000 | 5993 | 8957 | 2016 | Bottom Line 2016 Form 990: $9,906,686 / 4,959 students = $1,998 a year x 3 years (assumed). Low = authors' direct cost; high = all spending / 1,106 high school seniors |
| smallhs | -2572 | 0 | 5644 | 2011 | Bifulco, Unterman & Bloom 2014: winners cost $57,246 vs $59,818 over five years. High = $1,411 a year sticker gap x 4. Start-up grants (about $400,000 a school) not included |
| asap | 5521 | 10934 | 13838 | 2018 | Middle = average of Ohio $8,030 and CUNY $13,838 (MDRC eight-year cost study, net per student; its dollar year is assumed 2018). Low = Ohio direct cost only. Both figures from MDRC summaries, not the full reports |
| charter | -9716 | 0 | 2356 | 2014 | Pineda 2025 Table 2.1: urban +$589 a year; high = 4 years. Suburban charters spend $2429 a year LESS; low = 4 years. Middle set to zero (assumed) |
| scholarship | 32250 | 32250 | 32250 | 2015 | Angrist, Autor & Pallais Table VI: funder cost per winner; dollar year assumed. Most of this replaces money families would have paid |

### `embryo.csv`

| route | scenario | baseline | effect_lo | effect | effect_hi | cost | price_lo | price | price_hi | price_half |
|---|---|---|---|---|---|---|---|---|---|---|
| academic | already doing IVF, 3 embryos | 40-80% | 1.551 | 1.919 | 2.374 | 39330.000 | 15030.000 | 20490.000 | 27840.000 | 40970.000 |
| academic | already doing IVF, 3 embryos | 0.800 | 1.189 | 1.395 | 1.691 | 39260.000 | 20940.000 | 28040.000 | 36900.000 | 56080.000 |
| academic | already doing IVF, 5 embryos | 40-80% | 2.787 | 3.425 | 4.099 | 39070.000 | 8553 | 11440.000 | 15400.000 | 22880.000 |
| academic | already doing IVF, 5 embryos | 0.800 | 2.142 | 2.458 | 2.865 | 39010.000 | 12100.000 | 15850.000 | 20510.000 | 31700.000 |
| academic | IVF only for this, 6 embryos | 40-80% | 3.276 | 4.021 | 4.747 | 94520.000 | 18920.000 | 23560.000 | 29880.000 | 47130.000 |
| academic | IVF only for this, 6 embryos | 0.800 | 2.526 | 2.870 | 3.291 | 94460.000 | 27070.000 | 32870.000 | 39470.000 | 65730.000 |
| vendor | already doing IVF, 3 embryos | 40-80% | 1.181 | 1.452 | 1.782 | 39260.000 | 20020.000 | 27050.000 | 36420.000 | 54100.000 |
| vendor | already doing IVF, 3 embryos | 0.800 | 0.915 | 1.058 | 1.275 | 39330.000 | 27790.000 | 36880.000 | 48470.000 | 73760.000 |
| vendor | already doing IVF, 5 embryos | 40-80% | 2.127 | 2.596 | 3.072 | 39010.000 | 11420.000 | 15090.000 | 20050.000 | 30180.000 |
| vendor | already doing IVF, 5 embryos | 0.800 | 1.659 | 1.873 | 2.163 | 39070.000 | 16020.000 | 20790.000 | 26800.000 | 41580.000 |
| vendor | IVF only for this, 6 embryos | 40-80% | 2.503 | 3.049 | 3.554 | 94460.000 | 25190.000 | 31060.000 | 39070.000 | 62120.000 |
| vendor | IVF only for this, 6 embryos | 0.800 | 1.961 | 2.190 | 2.488 | 94540.000 | 35700.000 | 43020.000 | 51280.000 | 86030.000 |

### `sensitivity.csv`

| item | change | price |
|---|---|---|
| advising | authors' direct cost only | 706 |
| advising | all spending on one intake | 1581 |
| advising | low end of 95% interval | 2445 |
| advising | high end | 674.900 |
| advising | pooled with the MAAPS null | 2274 |
| embryo, 5, already IVF | beta_w = 0.154 | 15230.000 |
| embryo, 5, already IVF | beta_w = 0.222 | 10610.000 |
| embryo, 5, already IVF | g_accuracy = 0.9 | 13770.000 |
| embryo, 5, already IVF | g_accuracy = 1.0 | 12400.000 |
| embryo, 5, already IVF | w_within = 0.4125 | 13770.000 |
| embryo, 5, already IVF | w_within = 0.5 | 12520.000 |
| embryo, 5, already IVF | q_birth = 0.45 | 14560.000 |
| embryo, 5, already IVF | q_birth = 0.65 | 10150.000 |
| embryo, 5, already IVF | p0 = 0.4 | 12800.000 |
| embryo, 5, already IVF | p0 = 0.8 | 18410.000 |
| embryo, 5, already IVF | fee = 25000 | 9624 |
| embryo, 5, already IVF | fee = 50000 | 18190.000 |
| embryo, 5, already IVF | pgta = 0 | 11990.000 |
| embryo, 5, already IVF | pgta = 5000 | 13760.000 |
| embryo, 5, already IVF | ivf_cycle = 15000 | 13050.000 |
| embryo, 5, already IVF | ivf_cycle = 25000 | 13050.000 |
| embryo, 5, already IVF | pgta_cycle = 3000 | 13050.000 |
| embryo, 5, already IVF | pgta_cycle = 6000 | 13050.000 |
| embryo, 5, already IVF | fet = 3000 | 13050.000 |
| embryo, 5, already IVF | fet = 6400 | 13050.000 |
| embryo, 5, already IVF | n_embryos=2 = 2 | 46410.000 |
| embryo, 5, already IVF | n_embryos=2 = 2 | 46410.000 |
| embryo, 5, already IVF | n_embryos=10 = 10 | 7724 |
| embryo, 5, already IVF | n_embryos=10 = 10 | 7724 |
| embryo, 5, already IVF | structural: linear probability | 10180.000 |
| embryo, 5, already IVF | joint least favorable | 38400.000 |
| embryo, 5, already IVF | joint least favorable + non-European (x0.64) | 59510.000 |
| four-year access | post-hoc pool of 3 threshold studies: 2.00 (SE 1.23) pt |  |

## Notes and caveats

# Caveats
- **Gains saturate, so prices do not scale.** Each gain and price belongs to the one package that was tested, at that group's starting rate. "$1,000 a point" does not mean $10,000 buys 10 points. In the Nebraska trial the same scholarship added 12 points for students with below-median grades and 4 for the rest. A child who starts at 80% has only 20 points left to gain. Any per-point figure in the tables is an average for that package and is there only to compare packages.
- **Nothing cleared the top bar.** No intervention, school program or embryo selection, has two independent teams showing more bachelor's degrees with no contrary result.
- **The two populations differ.** Advising and the New York schools were tested on low-income students. Embryo selection is priced for families who can pay for IVF. The dollar figures share a unit, but they are not alternatives for the same child.
- **Who pays differs.** Advising is free to the student and paid for by a charity. Embryo selection is paid by the family.
- **Embryo selection is a model.** The genetic score's effect within families is replicated. No child chosen this way has reached college. The vendor's own score has not been confirmed by an outside team. The US fertility society (ASRM) said in December 2025 that this testing is not ready for clinical use.
- **Free-tuition promises** are left ungraded: Milwaukee's trial found nothing at four years, when almost nobody in either group had finished.
- **Lone positive trials are probably overstated**, so single-trial prices are also shown at half the effect. The embryo price is shown the same way.
- **New York small schools:** their cost study found winners cost slightly less over five years. That leaves out start-up grants. The effect is significant at 5% but its exact error was not published; the one used is the largest that fits.
- **"Unknown" does not mean "does not work".** Most of what professional families buy (private school, tutoring, IB, test prep, Mozart, baby sign, baby videos, bilingual upbringing) has never been tested against finished degrees.
- **"No effect" for home activities** rests on test scores, usually within a year or two, because nobody followed those children to a degree.
- **Best counterexamples to "nothing works at home":** a 2025 German working-memory trial (+15.7 points entering the academic track, 393 children followed) and Portland's language-immersion lottery (+0.22 SD in reading at grade 8, 343 pupils). Neither has been replicated, and neither measured degrees.
- **Assumed inputs:** three years of advising per student, years of grant received, a 40-80% baseline chance of a degree for the embryo model, and some dollar years. All are in costs.csv and grants_per_1000.csv.
- Costs are not discounted. Embryo selection is paid about 18 years before college; at 3% a year that would raise its price by about 70% relative to programs paid at 18.
- The published 2025 version of the advising paper was not accessible in full; the 2021 working paper supplies the figures.
- CUNY-style support is priced at the average of the Ohio and CUNY program costs. Both come from published summaries, not the full cost reports.
- An independent review found two studies missing from an earlier draft (national Pell grants and West Virginia merit aid). Both are now included; no other verdict changed.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `attainment_review.py`

```python
"""Which interventions raise a child's chance of finishing a bachelor's degree (BA), and what does each extra
percentage point cost? Evidence review with a pass/fail bar fixed before the search (2026-12-29).

Question. For professional-class (PMC) and for low-income families: dollars per child per percentage point (pt) of
added BA completion, with embryo selection judged by the same standard as school programs.

Starting stance. Education research has weak standards and effects usually fade, so everything starts at "unknown".
Controls in observational studies are not trusted to remove selection. A single positive trial is assumed to be
overstated. Sellers' own studies do not count until someone else confirms them.

BA completion must be measured at least five years after high school (added after a 2.2% four-year completion rate in
Milwaukee showed that four years is too early).

Qualified study: randomized trial or admission lottery, regression discontinuity, or within-family comparison; BA
completion measured; at least 500 people analysed; standard error available; evaluator is not the seller.

Verdicts (coded in verdict(), tested in test_attainment_review.py):
  HOLDS UP     two or more independent teams with 95% intervals above zero, and no contrary qualified study
  LEANING YES  exactly one qualified randomized positive with 1,000+ people that survived a search for critiques.
               Treated as probably overstated: priced at the full effect and at half of it
  CONFLICTED   a qualified positive and a qualified study whose interval excludes it. Priced only on the pooled average
  NO EFFECT    a qualified study whose 95% upper bound is under 3 pt, and no qualified positive. If BAs were never
               measured: a large trial or bias-corrected meta-analysis with a test-score upper bound under 0.20 SD
               One precise null is enough; an imprecise, insignificant study does not overturn it
  UNKNOWN      everything else, including lone threshold studies. No price
  MODELED      embryo selection. The genetics is replicated, but no selected child has reached college

Pooling: DerSimonian-Laird random effects. Grants are pooled as points per $1,000, because awards differ several-fold.

Per-point prices are averages for one tested package, for comparison only. Effects saturate (in the Nebraska trial, +12 pt for
students with below-median grades and +4 for the rest), so they must not be multiplied up into larger budgets.

Costs: 2025 dollars by CPI-U, full cost to whoever pays, not discounted. Every row's source is in costs.csv.

Embryo selection model: attainment_cost_model.py (20,000 draws). Embryos are transferred best score first until a
live birth. Gain = within-family effect of the score x accuracy x sqrt(within-family share of score variance) x expected
rank of the child born, turned into BA chances with a normal liability curve at a 40-80% baseline. Two scores:
the academic one (Okbay et al. 2022; sibling shrinkage replicated by Howe et al. 2022) and the vendor's own sibling
estimate (0.154 SD per SD, Herasight, not independently replicated). Fee $25,000-50,000 plus IVF where IVF is only for this.

Every study, number and page is in studies.csv; the search log and evidence table are in the run folder
runs/2026-12-29-attainment-lit-review.
"""
import math
import sys
from pathlib import Path

import numpy as np
import pandas as pd

HERE = Path(__file__).parent
sys.path.insert(0, str(HERE.parent / "attainment_cost"))
import attainment_cost_model as acm  # noqa: E402

CPI = {**acm.CPI, 2011: 224.939, 2013: 232.957, 2015: 237.017, 2016: 240.007, 2018: 251.107}  # FRED CPIAUCSL annual means
Z = 1.96
QUALIFYING = {"rct", "rd", "family"}
BETA = {"academic": (0.183, 0.207, 0.222), "vendor": (0.154, 0.154, 0.154)}


def usd2025(x, year):
    return x * CPI[2025] / CPI[int(year)]


def verdict(rows):
    """rows: list of dicts with effect, se, n, design, outcome, independent, survived."""
    ba = [r for r in rows if r["outcome"] == "ba" and r["design"] in QUALIFYING and r["n"] >= 500
          and r["independent"] and r["se"] == r["se"]]
    pos = [r for r in ba if r["effect"] - Z * r["se"] > 0]
    contrary = [r for r in ba if any(r["effect"] + Z * r["se"] < p["effect"] for p in pos if p is not r)
                and not (r in pos and r["effect"] > 0)]
    if pos and contrary:
        return "CONFLICTED"
    if len({r["study"].split("(")[0].strip() for r in pos}) >= 2:
        return "HOLDS UP"
    if len(pos) == 1:
        p = pos[0]
        return "LEANING YES" if p["design"] == "rct" and p["n"] >= 1000 and p["survived"] else "UNKNOWN"
    if ba:
        return "NO EFFECT" if any(r["effect"] + Z * r["se"] < 3 for r in ba) else "UNKNOWN"
    sc = [r for r in rows if r["outcome"] == "score" and r["n"] >= 500 and r["independent"]]
    if sc and any(r["effect"] + Z * r["se"] < 0.20 for r in sc):
        return "NO EFFECT"
    return "UNKNOWN"


def pool(est, se):
    """DerSimonian-Laird random-effects mean and standard error."""
    e, s = np.asarray(est, float), np.asarray(se, float)
    w = 1 / s**2
    fe = (w * e).sum() / w.sum()
    q = (w * (e - fe) ** 2).sum()
    c = w.sum() - (w**2).sum() / w.sum()
    tau2 = max(0.0, (q - (len(e) - 1)) / c) if len(e) > 1 else 0.0
    w = 1 / (s**2 + tau2)
    return float((w * e).sum() / w.sum()), float(w.sum() ** -0.5)


def price(cost, effect):
    """Dollars per point; negative cost means it saves money; no benefit means no finite price."""
    return math.inf if effect <= 0 else cost / effect


def embryo(route, n_emb, cycles, p0=None):
    saved = dict(acm.EMBRYO)
    try:
        acm.EMBRYO["beta_w"] = BETA[route]
        if p0:
            acm.EMBRYO["p0"] = (p0, p0, p0)
        return acm.embryo_mc(n_emb, cycles)
    finally:
        acm.EMBRYO.update(saved)


def build():
    st = pd.read_csv(HERE / "studies.csv")
    cand = pd.read_csv(HERE / "candidates.csv")
    cost = pd.read_csv(HERE / "costs.csv").set_index("key")
    out = []
    for c in cand.to_dict("records"):
        rows = st[st.key == c["key"]].to_dict("records")
        v = verdict(rows)
        r = dict(key=c["key"], label=c["label"], who=c["who"], buyer=c["buyer"], verdict=v, note=c["note"])
        q = [x for x in rows if x["outcome"] == "ba" and x["design"] in QUALIFYING and x["n"] >= 500 and x["se"] == x["se"]]
        if q:
            r["effect"], r["se"] = pool([x["effect"] for x in q], [x["se"] for x in q])
        if c["key"] in cost.index and v in ("LEANING YES", "CONFLICTED"):
            k = cost.loc[c["key"]]
            lo, mid, hi = (usd2025(k[f"cost_{x}"], k.dollar_year) for x in ("lo", "mid", "hi"))
            r.update(cost=mid, price=price(mid, r["effect"]), price_best=price(lo, r["effect"]),
                     price_half=price(mid, r["effect"] / 2), price_high_cost=price(hi, r["effect"]),
                     price_worst=price(hi, r["effect"] - Z * r["se"]))
        if c["key"] == "grants":
            g = pd.read_csv(HERE / "grants_per_1000.csv")
            k1 = [usd2025(a, y) / 1000 for a, y in zip(g.cost, g.dollar_year)]
            m, s = pool(g.effect / k1, g.se / k1)
            r.update(effect=np.nan, se=np.nan, per_1000=m, per_1000_se=s, cost=1000, price=1000 / m, price_half=2000 / m,
                     price_best=1000 / (m + Z * s), price_worst=price(1000, m - Z * s))
        out.append(r)
    emb = []
    for route in BETA:
        for lab, n, cyc in (("already doing IVF, 3 embryos", 3, 0), ("already doing IVF, 5 embryos", 5, 0),
                            ("IVF only for this, 6 embryos", 6, 2)):
            for p0 in (None, 0.8):
                m = embryo(route, n, cyc, p0)
                emb.append(dict(route=route, scenario=lab, baseline=p0 or "40-80%", effect_lo=m["dp"][0], effect=m["dp"][1],
                                effect_hi=m["dp"][2], cost=m["cost"][1], price_lo=m["cpp"][0], price=m["cpp"][1],
                                price_hi=m["cpp"][2], price_half=2 * m["cpp"][1]))
    return pd.DataFrame(out), pd.DataFrame(emb)


def sensitivity():
    """What the headline prices do when one input or rule changes."""
    out = []
    c = pd.read_csv(HERE / "costs.csv").set_index("key").loc["advising"]
    for lab, x in (("authors' direct cost only", c.cost_lo), ("all spending on one intake", c.cost_hi)):
        out.append(dict(item="advising", change=lab, price=usd2025(x, 2016) / 7.6))
    for lab, e in (("low end of 95% interval", 7.6 - Z * 2.2), ("high end", 7.6 + Z * 2.2)):
        out.append(dict(item="advising", change=lab, price=usd2025(c.cost_mid, 2016) / e))
    out.append(dict(item="advising", change="pooled with the MAAPS null", price=price(usd2025(c.cost_mid, 2016), pool([7.6, 0.0], [2.2, 0.9])[0])))
    for r in acm.sensitivity():
        if r["scenario"] == "es_ivf5":
            for side in ("low", "high"):
                if r[side] != "":
                    out.append(dict(item="embryo, 5, already IVF", change=f"{r['input']} = {r[side]}", price=r[f"out_at_{side}"]))
            if r["low"] == "":
                out.append(dict(item="embryo, 5, already IVF", change=r["input"], price=r["out_at_low"]))
    st = pd.read_csv(HERE / "studies.csv")
    f = st[st.key == "fouryear"]
    m, s = pool(f.effect, f.se)
    out.append(dict(item="four-year access", change=f"post-hoc pool of 3 threshold studies: {m:.2f} (SE {s:.2f}) pt", price=float("nan")))
    return pd.DataFrame(out)


if __name__ == "__main__":
    v, e = build()
    v.to_csv(HERE / "verdicts.csv", index=False, float_format="%.4g")
    e.to_csv(HERE / "embryo.csv", index=False, float_format="%.4g")
    s = sensitivity()
    s.to_csv(HERE / "sensitivity.csv", index=False, float_format="%.4g")
    pd.set_option("display.width", 260, "display.max_rows", 200, "display.max_columns", 30, "display.max_colwidth", 60)
    print(v.drop(columns=["note", "buyer", "label"]).round(2).to_string())
    print(e.round(2).to_string())
    print(s.round(2).to_string())
    print(v.verdict.value_counts())
```

### `degree_odds_chart.py`

```python
"""Chart: points added to the chance of finishing a bachelor's degree by one round of each program, with the price of that
round, for everything whose evidence supports a price, next to a list of what does not. Reads verdicts.csv and embryo.csv from
attainment_review.py (which holds the full method). Filled dot = measured or modeled gain; open dot = half of it.
Gain and price belong to the package that was tested. They must not be scaled into "more money, more points": effects
saturate. In the Nebraska trial itself the scholarship added 12 points for students with below-median grades and 4 for the rest.
Embryo rows use the vendor's own score (the product actually sold)."""
import subprocess
import sys
from pathlib import Path

import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import matplotlib  # noqa: E402
matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402
import pb_style as pb  # noqa: E402

pb.apply()
matplotlib.rcParams["text.parse_math"] = False  # keep dollar signs literal
HERE = Path(__file__).parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
v = pd.read_csv(HERE / "verdicts.csv").set_index("key")
e = pd.read_csv(HERE / "embryo.csv")
e = e[(e.route == "vendor") & (e.baseline == "40-80%")].set_index("scenario")


def k(x):
    return "about $0" if x < 50 else f"${round(x, -3):,.0f}"


def row(kind, label, key, note):
    src = (v if kind == "r" else e).loc[key]
    return kind, label, src.effect, src.cost, note


g = v.loc["grants"]
rows = [("h", "Tested on low-income students", None, None, None),
        row("r", "Full college scholarship, Nebraska", "scholarship", "one randomized trial; donor pays"),
        row("r", "Intensive advising, 12th grade through college", "advising", "one randomized trial; charity pays"),
        row("r", "New small high schools, New York", "smallhs", "one lottery study; district pays"),
        row("r", "CUNY-style community college support", "asap", "studies conflict; average shown, could be zero"),
        ("r", "Need-based college grants, first $1,000", g.per_1000, 1000, "studies conflict; average shown, could be zero"),
        ("h", "Families who can pay for IVF", None, None, None),
        row("e", "Embryo selection, already doing IVF (5 embryos)", "already doing IVF, 5 embryos", "modeled; never observed"),
        row("e", "Embryo selection, IVF only for this (6 embryos)", "IVF only for this, 6 embryos", "modeled; never observed")]

fig = plt.figure(figsize=(12, 11.4), dpi=200)
fig.text(0.04, 0.962, "Nothing is proven to raise college completion. These come closest.", fontsize=23, fontweight="bold")
fig.text(0.04, 0.915, "Percentage points added to the chance of finishing a bachelor's degree, and the price of one round per child (2025 dollars).\n"
         "Gains don't stack: spending twice as much won't add twice the points. Proven would mean two independent teams and no good study against.",
         fontsize=12.5, color=pb.INK2, linespacing=1.4)
ax = fig.add_axes([0.40, 0.475, 0.56, 0.42])
for i, (t, lab, gain, cost, note) in enumerate(rows):
    y = -i
    if t == "h":
        ax.text(-0.64, y - 0.12, lab, transform=ax.get_yaxis_transform(), fontsize=13.5, fontweight="bold", va="center")
        continue
    c = pb.RED if t == "e" else pb.NAVY
    ax.text(-0.64, y + 0.15, lab, transform=ax.get_yaxis_transform(), fontsize=12, va="center")
    ax.text(-0.64, y - 0.24, note, transform=ax.get_yaxis_transform(), fontsize=10, color=pb.INK2, va="center")
    ax.plot([gain / 2, gain], [y, y], color=c, lw=2, zorder=2)
    ax.scatter(gain / 2, y, s=85, facecolor=pb.SURFACE, edgecolor=c, lw=2, zorder=3)
    ax.scatter(gain, y, s=95, color=c, zorder=4)
    ax.text(gain + 0.25, y, f"+{gain:.1f} for {k(cost)}", fontsize=11.5, fontweight="bold", va="center")
ax.set_ylim(-len(rows) + 0.45, 0.4)
ax.set_xlim(0, 11)
ax.set_yticks([])
ax.set_xticks([0, 2, 4, 6, 8, 10], ["0", "+2", "+4", "+6", "+8", "+10 points"], fontsize=11)
ax.grid(axis="x", color=pb.GRID, lw=0.8)
ax.set_axisbelow(True)

fig.text(0.04, 0.418, "No price, because the evidence doesn't support one", fontsize=13.5, fontweight="bold")
cols = [
    ("Tested, no gain found", "Degrees measured:\nK-3 class size (Tennessee)\nCoaching once in college\nCareer academies\nMerit aid at a weaker college\n(cut graduation by 2.5 points)\n\n"
     "Only test scores measured:\nMusic lessons, chess\nBrain training\nPaying kids for books, grades\nGrowth mindset\nEnriched baby formula\nState pre-K (Tennessee: scores fell)"),
    ("Studies conflict", "Charter schools: suburban Massachusetts\n+12 points, federal trial -4\n\nSelective public high schools:\nFinland +4, Stuyvesant -2\n\nStarting school a year later:\nSweden flips between decades,\naffluent Florida about 0"),
    ("Not known either way", "Never tested against degrees:\nBaby Mozart, baby videos, baby sign\nBilingual upbringing, reading aloud\nPrivate school, tutoring, IB, test prep\n\n"
     "Tested, too weak to call:\nHead Start, Boston pre-K, Abecedarian\nUpward Bound, vouchers\nEarly college high school\n4-year instead of 2-year college\n(closest miss: three studies, all positive)"),
]
for x, (h, body) in zip((0.04, 0.345, 0.655), cols):
    fig.text(x, 0.385, h, fontsize=12.5, fontweight="bold")
    fig.text(x, 0.372, body, fontsize=11, color=pb.INK2, va="top", linespacing=1.38)
fig.text(0.04, 0.045, "Filled dot: measured or modeled gain. Open dot: half of it, my default guess for anything not yet replicated. Embryo gains assume a 40-80% starting chance.\n"
         "New York: winners cost slightly less over five years, before start-up grants. Embryo gains use the seller's own accuracy estimate, not independently confirmed.\n"
         "Sources: Barr & Castleman; MDRC; Angrist et al.; Castleman & Long; Denning et al.; WWC; Herasight; Okbay et al.; Howe et al. Full list on the methods page.",
         fontsize=9, color=pb.MUTED, linespacing=1.45)
raw = OUT / "Unwatermarked graphs/degree_odds.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(OUT / "degree_odds_wm.png")], check=True)
```
