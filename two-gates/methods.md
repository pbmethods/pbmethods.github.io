# What raises a child's odds of a degree or elite success, under strict and fairer evidence gates

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-24.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/two-gates/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `grade.py`

```text
Grade each intervention under two sets of evidence gates, for well-off (PMC) and low-income (POOR) children.

The rules were written and committed before this script (runs/2026-12-21-two-gates-regrade/task-card.md, commit eb83eaa;
the clarifications were added after the estimates were read, so those are not blind). Inputs: estimates.csv (one row per published estimate, in percentage points)
and unproven.csv (interventions with no estimate on a graded endpoint). Endpoints: E1 = any bachelor's degree; E2 = elite
outcome (highly selective college, top-1% income, or running a business).

NEW gates. Qualified = design A (lottery, cutoff, within-family) or B (similar by construction, balance checked), N >= 500
with an SE, and not run by the developer. Verdicts: works = 2+ independent studies above zero and nothing contradicting;
promising = exactly one; mixed = a positive plus a contradiction; harmful; no effect = the 95% interval rules out a
worthwhile gain (3 points for E1; for E2, 2 points for elite-college enrolment and 1 point otherwise); else unproven.
A contradiction is another study that is not significantly positive and whose 95% interval excludes the positive estimate;
only like effects are compared (an offer with an offer, attending with attending). A significantly negative estimate, even from the
same study, also contradicts.

OLD gates. Bachelor's degrees only, design A only, N >= 500 with an SE, and pre-registered or matched by another team's
result of the same kind (positive with positive, null with null). As in the first run, embryo selection counts as matched because
its genetic link was replicated by a second team; the new gates count its shared model as one study.
```

### `two_gates_chart.py`

```text
Draw the verdict grid from grade.py: each intervention under the old gates and, by family type, under the new ones.

The number in a cell is the largest qualified estimate that is significantly above zero, in percentage points. Studies
differ in what "one dose" is (a seat, an offer, $1,000 of aid), so numbers show rough size and should not be ranked. A dagger marks a
verdict resting on results for all families, not split by income. All rules are in grade.py.
```

## Results

### `estimates.csv`

| intervention | label | study | row | segment | endpoint | design | n | est | se | lo | hi | prereg | independent | se_source | locator | effect_of | link_replicated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| embryo | Embryo selection (5 embryos; modeled) | Embryo model (Okbay 2022; Howe 2022) | chain | GENERAL | E1 | A | 178000 | 3.430 | 0.330 |  |  | 0 | 1 | model | pmc_filter_results.csv es_ivf5_ea4; sibling genetics from two teams feed ONE embryo model | model | 1 |
| selective_hs | Test-in public high school | Dobbie-Fryer 2014 | Stuyvesant | GENERAL | E1 | A | 9558 | -1.600 | 2.100 |  |  | 0 | 1 | paper | p.70 text; Table 2 sample | offer | 0 |
| selective_hs | Test-in public high school | Dobbie-Fryer 2014 | Bronx Science | GENERAL | E1 | A | 18709 | -0.700 | 1.800 |  |  | 0 | 1 | paper | p.70 text | offer | 0 |
| selective_hs | Test-in public high school | Abdulkadiroglu 2014 | Boston | GENERAL | E1 | A | 5900 | 1.300 | 2.600 |  |  | 0 | 1 | paper | prior run C6 | offer | 0 |
| selective_hs | Test-in public high school | Clark-Del Bono 2016 | Aberdeen men and women pooled | GENERAL | E1 | A | 4469 | 8.400 | 3.200 |  |  | 0 | 1 | derived | Table 1; inverse-variance pool of 16.2 (5.1) and 3.3 (4.1) | attending | 0 |
| selective_hs | Test-in public high school | Kanninen 2023 | Finland | GENERAL | E1 | A | 12968 | 3.600 | 1.600 |  |  | 0 | 1 | paper | Table 4 | offer | 0 |
| selective_hs | Test-in public high school | Dalla-Zuanna 2025 | Oslo pulled in | GENERAL | E1 | A | 6908 | -7.300 | 12.900 |  |  | 0 | 1 | paper | Table 4b | attending | 0 |
| selective_hs | Test-in public high school | Dalla-Zuanna 2025 | Oslo crowded out | GENERAL | E1 | A | 6908 | 27.700 | 13.100 |  |  | 0 | 1 | paper | Table 4b | attending | 0 |
| later_start | Starting school a year later | Fredriksson-Ockert 2005 | academic parents 1960s | PMC | E1 | A | 334851 | 2.580 | 0.400 |  |  | 0 | 1 | paper | prior run C7 | offer | 0 |
| later_start | Starting school a year later | Fredriksson-Ockert 2005 | academic parents 1970s | PMC | E1 | A | 334851 | -2.680 | 0.330 |  |  | 0 | 1 | paper | prior run | offer | 0 |
| later_start | Starting school a year later | Dhuey 2017 | high-SES tercile | PMC | E1 | A | 16923 | 0.100 | 1.300 |  |  | 0 | 1 | paper | Table 5 | offer | 0 |
| later_start | Starting school a year later | Dhuey 2017 | all | GENERAL | E1 | A | 16923 | 1.100 | 0.700 |  |  | 0 | 1 | paper | Table 5 | offer | 0 |
| later_start | Starting school a year later | Dobkin-Ferreira 2010 | California | GENERAL | E1 | A | 691000 | 0.000 | 0.360 |  |  | 0 | 1 | paper | Table 6A | offer | 0 |
| later_start | Starting school a year later | Dobkin-Ferreira 2010 | Texas | GENERAL | E1 | A | 767000 | 0.280 | 0.260 |  |  | 0 | 1 | paper | Table 6B | offer | 0 |
| small_class | Smaller classes (7 fewer pupils) | Dynarski 2013 STAR | all | GENERAL | E1 | A | 11000 | 0.900 | 0.800 |  |  | 0 | 1 | paper | Table 4 | attending | 0 |
| small_class | Smaller classes (7 fewer pupils) | Fredriksson 2013 | all x7 | GENERAL | E1 | A | 30818 | 3.500 | 2.800 |  |  | 0 | 1 | paper | Table 4 per-pupil 0.5 (0.4) x 7 | attending | 0 |
| small_class | Smaller classes (7 fewer pupils) | Fredriksson 2013 | high-income x7 | PMC | E1 | A | 30818 | 6.300 | 3.500 |  |  | 0 | 1 | paper | Table 4 per-pupil 0.9 (0.5) x 7 | attending | 0 |
| grants | Need-based college grants | Angrist 2022 | Nebraska | POOR | E1 | A | 3639 | 8.100 | 1.600 |  |  | 0 | 1 | paper | prior run C22 | offer | 0 |
| grants | Need-based college grants | Castleman-Long 2016 | Florida | POOR | E1 | A | 6917 | 4.600 | 2.000 |  |  | 0 | 1 | paper | prior run C30 | offer | 0 |
| grants | Need-based college grants | Denning 2019 | Texas Pell per $1000 | POOR | E1 | A | 37227 | 5.100 | 1.500 |  |  | 0 | 1 | paper | IZA 11792 Table 4C | per $1000 | 0 |
| grants | Need-based college grants | Wisconsin trial (Anderson 2020; Carlson 2019) | offer 6 years | POOR | E1 | A | 16810 | 1.400 | 1.200 |  |  | 0 | 1 | derived | What Works Clearinghouse study 90125: 63.63% vs 62.20%, not significant; SE assumes 1800 treated and no clustering (would stop contradicting Nebraska above 3.4, Florida above 1.6); registered 2018, ten years after launch; full papers not readable | offer | 0 |
| advising | Intensive college advising | Barr-Castleman 2021 | Bottom Line 5yr | POOR | E1 | A | 2422 | 7.600 | 2.200 |  |  | 0 | 1 | paper | EdWP 21-481 Table 3 | attending | 0 |
| charter | Charter school (lottery) | Cohodes-Pineda 2024 | urban | POOR | E1 | A | 11608 | 4.200 | 2.100 |  |  | 0 | 1 | paper | Pineda 2025 Table 2.3 | attending | 0 |
| charter | Charter school (lottery) | Cohodes-Pineda 2024 | nonurban | PMC | E1 | A | 3158 | 11.900 | 3.700 |  |  | 0 | 1 | paper | Pineda 2025 Table 2.3 (13% subsidized lunch) | attending | 0 |
| charter | Charter school (lottery) | Place-Gleason 2019 | federal | GENERAL | E1 | A | 2466 | -4 | 3.800 |  |  | 0 | 1 | derived | NCEE 2019-4005 Table B.1, bachelor's degree outcome, effect of attending the charter, p=0.288 | attending | 0 |
| small_hs | New small high schools replacing failing ones (NYC) | Unterman-Shih 2026 | all | POOR | E1 | A | 14646 | 2.500 | 1.250 |  |  | 0 | 1 | derived | Figure 1 significant at 5% | attending | 0 |
| choice | Lottery out of a low-rated high school | Deming 2014 | low-rated | POOR | E1 | A | 795 | 14.900 | 5.500 |  |  | 0 | 1 | paper | Table 3 col 5 | attending | 0 |
| fouryear | Just clearing the bar for a 4-year college | Goodman 2017 | low income | POOR | E1 | A | 51248 | 1.500 | 0.400 |  |  | 0 | 1 | paper | Table 4B reduced form | offer | 0 |
| fouryear | Just clearing the bar for a 4-year college | Goodman 2017 | all | GENERAL | E1 | A | 144676 | 0.900 | 0.300 |  |  | 0 | 1 | paper | Table 4A reduced form | offer | 0 |
| fouryear | Just clearing the bar for a 4-year college | Zimmerman 2014 | all | GENERAL | E1 | A | 6542 | 5.700 | 3.760 |  |  | 0 | 1 | derived | p.731 p=0.13 | offer | 0 |
| percent_plan | Guaranteed flagship admission (top 10%) | Black 2023 | pulled in | GENERAL | E1 | B | 201167 | 3.700 | 1.000 |  |  | 0 | 1 | paper | CSHE 2.2020 Table 3; pre-trend Fig 10 | offer | 0 |
| headstart | Head Start | Bailey 2021 | ATET | POOR | E1 | B | 22480000 | 12 | 3.100 | 6.700 | 19 | 0 | 1 | paper | Table 1 bootstrap CI; pre-trend tested | attending | 0 |
| headstart | Head Start | Pages 2019 | sibling FE | POOR | E1 | A | 1251 | -1.600 | 2.800 |  |  | 0 | 1 | paper | EdWP 19-27 Table S11 | attending | 0 |
| asap | CUNY-style community college support | MDRC Ohio 2025 | 8 years | POOR | E1 | A | 1501 | 6.200 | 1.800 |  |  | 0 | 1 | derived | 17.6% vs 11.4%; binomial SE | offer | 0 |
| asap | CUNY-style community college support | MDRC CUNY 2026 | 14 years | POOR | E1 | A | 896 | -2.500 | 3.170 |  |  | 0 | 1 | paper | Technical Table A.7 semester 28 | offer | 0 |
| prek | Boston public pre-K | Gray-Lobe 2023 | all | POOR | E1 | A | 3281 | 3.500 | 3.300 |  |  | 0 | 1 | paper | prior run Table 3 | offer | 0 |
| promise | Free college tuition (Kalamazoo) | Bartik 2021 | all | GENERAL | E1 | B | 500 | 7.900 | 5.200 |  |  | 0 | 1 | derived | prior run; sig at 13%; N floor entered, not re-read | offer | 0 |
| abecedarian | Abecedarian (full-time care ages 0-5) | Campbell 2012 | all | POOR | E1 | A | 101 | 17 | 6.800 |  |  | 0 | 1 | derived | prior run; 23% vs 6% | offer | 0 |
| ivy | Attending an Ivy-type college | Chetty 2023 | waitlist top 1% | GENERAL | E2 | B | 500 | 5.010 | 1.310 |  |  | 0 | 1 | paper | Table IV col 1 (predicted top 1%); actual income at 33: +5.0 (2.4) Fig VIIIa. N not printed; floor entered, SE 0.7 on the raw effect implies thousands | attending | 0 |
| ivy | Attending an Ivy-type college | Zimmerman 2019 | all admits top 1% | GENERAL | E2 | A | 77045 | 2.100 | 0.500 |  |  | 0 | 1 | paper | Table 5A row All | offer | 0 |
| selective_hs | Test-in public high school | Dobbie-Fryer 2014 | Stuyvesant 1400+ | GENERAL | E2 | A | 10732 | 1.800 | 1.800 |  |  | 0 | 1 | paper | Table 2E public middle | offer | 0 |
| selective_hs | Test-in public high school | Dobbie-Fryer 2014 | Bronx Science 1400+ | GENERAL | E2 | A | 20907 | -1.700 | 0.900 |  |  | 0 | 1 | paper | Table 2E public middle | offer | 0 |
| selective_hs | Test-in public high school | Dobbie-Fryer 2014 | Brooklyn Tech 1400+ | GENERAL | E2 | A | 30094 | -0.400 | 0.500 |  |  | 0 | 1 | paper | Table 2E public middle | offer | 0 |
| selective_hs | Test-in public high school | Barrow 2020 | poorest areas | POOR | E2 | A | 5998 | -6.000 | 2.500 |  |  | 0 | 1 | paper | Table 4 col 8 | offer | 0 |
| selective_hs | Test-in public high school | Barrow 2020 | richest areas | PMC | E2 | A | 5998 | -1.400 | 3.900 |  |  | 0 | 1 | paper | Table 4 col 8 | offer | 0 |
| charter | Charter school (lottery) | Cohodes-Pineda 2024 | nonurban | PMC | E2 | A | 3158 | 7.800 | 3.400 |  |  | 0 | 1 | paper | Pineda Table 2.3 BA highly competitive | attending | 0 |
| charter | Charter school (lottery) | Cohodes-Pineda 2024 | urban | POOR | E2 | A | 11608 | 2.300 | 1.400 |  |  | 0 | 1 | paper | Pineda Table 2.3 BA highly competitive | attending | 0 |
| charter | Charter school (lottery) | Place-Gleason 2019 | federal | GENERAL | E2 | A | 2822 | 3 | 2.100 |  |  | 0 | 1 | derived | Table B.1 attendance p=0.151 | attending | 0 |
| small_hs | New small high schools replacing failing ones (NYC) | Unterman-Shih 2026 | most competitive | POOR | E2 | A | 16496 | 0.800 | 0.240 |  |  | 0 | 1 | derived | Table 1 p=0.001 | attending | 0 |
| entrepreneur | Raised by an entrepreneur (vs born to one) | Lindquist 2012 | adoptive parent | GENERAL | E2 | A | 3941 | 8.400 | 1.400 |  |  | 0 | 1 | paper | IZA 6740 Table 3 col 1 adoptees | attending | 0 |
| feeder | Ivy feeder private high school | Chetty 2023 | HS fixed effects | PMC | E2 | C | 500 | 5.200 |  |  |  | 0 | 1 | none | authors: not causal; N floor, design C so not used | attending | 0 |
| startup | Elite college (founding a startup) | PitchBook 2025 | per graduate | GENERAL | E2 | C | 500 |  |  |  |  | 0 | 1 | none | raw counts; design C so not used | attending | 0 |

_Every 1th row of 52 shown; full file: [estimates.csv](estimates.csv)._

### `verdicts.csv`

| intervention | label | segment | endpoint | old | new | studies | own_segment | best | estimates |
|---|---|---|---|---|---|---|---|---|---|
| embryo | Embryo selection (5 embryos; modeled) | PMC | E1 | passes: works | promising | 1 | False | 3.430 | Embryo model (Okbay 2022; Howe 2022) [chain] +3.4 |
| embryo | Embryo selection (5 embryos; modeled) | POOR | E1 | passes: works | promising | 1 | False | 3.430 | Embryo model (Okbay 2022; Howe 2022) [chain] +3.4 |
| selective_hs | Test-in public high school | PMC | E1 | passes: mixed | mixed | 5 | False | 27.700 | Dobbie-Fryer 2014 [Stuyvesant] -1.6; Dobbie-Fryer 2014 [Bronx Science] -0.7; Abdulkadiroglu 2014 [Boston] +1.3; Clark-Del Bono 2016 [Aberdeen men and women pooled] +8.4; Kanninen 2023 [Finland] +3.6; Dalla-Zuanna 2025 [Oslo pulled in] -7.3; Dalla-Zuanna 2025 [Oslo crowded out] +27.7 |
| selective_hs | Test-in public high school | POOR | E1 | passes: mixed | mixed | 5 | False | 27.700 | Dobbie-Fryer 2014 [Stuyvesant] -1.6; Dobbie-Fryer 2014 [Bronx Science] -0.7; Abdulkadiroglu 2014 [Boston] +1.3; Clark-Del Bono 2016 [Aberdeen men and women pooled] +8.4; Kanninen 2023 [Finland] +3.6; Dalla-Zuanna 2025 [Oslo pulled in] -7.3; Dalla-Zuanna 2025 [Oslo crowded out] +27.7 |
| later_start | Starting school a year later | PMC | E1 | passes: no effect | mixed | 3 | True | 2.580 | Fredriksson-Ockert 2005 [academic parents 1960s] +2.6; Fredriksson-Ockert 2005 [academic parents 1970s] -2.7; Dhuey 2017 [high-SES tercile] +0.1; Dobkin-Ferreira 2010 [California] +0.0; Dobkin-Ferreira 2010 [Texas] +0.3 |
| later_start | Starting school a year later | POOR | E1 | passes: no effect | no effect | 2 | False |  | Dhuey 2017 [all] +1.1; Dobkin-Ferreira 2010 [California] +0.0; Dobkin-Ferreira 2010 [Texas] +0.3 |
| small_class | Smaller classes (7 fewer pupils) | PMC | E1 | passes: no effect | no effect | 2 | True |  | Dynarski 2013 STAR [all] +0.9; Fredriksson 2013 [high-income x7] +6.3 |
| small_class | Smaller classes (7 fewer pupils) | POOR | E1 | passes: no effect | no effect | 2 | False |  | Dynarski 2013 STAR [all] +0.9; Fredriksson 2013 [all x7] +3.5 |
| grants | Need-based college grants | POOR | E1 | passes: works | mixed | 4 | True | 8.100 | Angrist 2022 [Nebraska] +8.1; Castleman-Long 2016 [Florida] +4.6; Denning 2019 [Texas Pell per $1000] +5.1; Wisconsin trial (Anderson 2020; Carlson 2019) [offer 6 years] +1.4 |
| advising | Intensive college advising | POOR | E1 | fails | promising | 1 | True | 7.600 | Barr-Castleman 2021 [Bottom Line 5yr] +7.6 |
| charter | Charter school (lottery) | PMC | E1 | fails | mixed | 2 | True | 11.900 | Cohodes-Pineda 2024 [nonurban] +11.9; Place-Gleason 2019 [federal] -4.0 |
| charter | Charter school (lottery) | POOR | E1 | fails | mixed | 2 | True | 4.200 | Cohodes-Pineda 2024 [urban] +4.2; Place-Gleason 2019 [federal] -4.0 |
| small_hs | New small high schools replacing failing ones (NYC) | POOR | E1 | fails | promising | 1 | True | 2.500 | Unterman-Shih 2026 [all] +2.5 |
| choice | Lottery out of a low-rated high school | POOR | E1 | fails | promising | 1 | True | 14.900 | Deming 2014 [low-rated] +14.9 |
| fouryear | Just clearing the bar for a 4-year college | PMC | E1 | fails | promising | 2 | False | 0.900 | Goodman 2017 [all] +0.9; Zimmerman 2014 [all] +5.7 |
| fouryear | Just clearing the bar for a 4-year college | POOR | E1 | fails | promising | 2 | True | 1.500 | Goodman 2017 [low income] +1.5; Zimmerman 2014 [all] +5.7 |
| percent_plan | Guaranteed flagship admission (top 10%) | PMC | E1 | fails | promising | 1 | False | 3.700 | Black 2023 [pulled in] +3.7 |
| percent_plan | Guaranteed flagship admission (top 10%) | POOR | E1 | fails | promising | 1 | False | 3.700 | Black 2023 [pulled in] +3.7 |
| headstart | Head Start | POOR | E1 | fails | mixed | 2 | True | 12.000 | Bailey 2021 [ATET] +12.0; Pages 2019 [sibling FE] -1.6 |
| asap | CUNY-style community college support | POOR | E1 | fails | mixed | 2 | True | 6.200 | MDRC Ohio 2025 [8 years] +6.2; MDRC CUNY 2026 [14 years] -2.5 |
| prek | Boston public pre-K | POOR | E1 | fails | unproven | 1 | True |  | Gray-Lobe 2023 [all] +3.5 |
| promise | Free college tuition (Kalamazoo) | PMC | E1 | fails | unproven | 1 | False |  | Bartik 2021 [all] +7.9 |
| promise | Free college tuition (Kalamazoo) | POOR | E1 | fails | unproven | 1 | False |  | Bartik 2021 [all] +7.9 |
| abecedarian | Abecedarian (full-time care ages 0-5) | POOR | E1 | fails | unproven | 1 | True |  | Campbell 2012 [all] +17.0 |
| ivy | Attending an Ivy-type college | PMC | E2 | not counted | works | 2 | False | 5.010 | Chetty 2023 [waitlist top 1%] +5.0; Zimmerman 2019 [all admits top 1%] +2.1 |
| ivy | Attending an Ivy-type college | POOR | E2 | not counted | works | 2 | False | 5.010 | Chetty 2023 [waitlist top 1%] +5.0; Zimmerman 2019 [all admits top 1%] +2.1 |
| selective_hs | Test-in public high school | PMC | E2 | not counted | no effect | 2 | True |  | Dobbie-Fryer 2014 [Stuyvesant 1400+] +1.8; Dobbie-Fryer 2014 [Bronx Science 1400+] -1.7; Dobbie-Fryer 2014 [Brooklyn Tech 1400+] -0.4; Barrow 2020 [richest areas] -1.4 |
| selective_hs | Test-in public high school | POOR | E2 | not counted | harmful | 2 | True |  | Dobbie-Fryer 2014 [Stuyvesant 1400+] +1.8; Dobbie-Fryer 2014 [Bronx Science 1400+] -1.7; Dobbie-Fryer 2014 [Brooklyn Tech 1400+] -0.4; Barrow 2020 [poorest areas] -6.0 |
| charter | Charter school (lottery) | PMC | E2 | not counted | mixed | 2 | True | 7.800 | Cohodes-Pineda 2024 [nonurban] +7.8; Place-Gleason 2019 [federal] +3.0 |
| charter | Charter school (lottery) | POOR | E2 | not counted | unproven | 2 | True |  | Cohodes-Pineda 2024 [urban] +2.3; Place-Gleason 2019 [federal] +3.0 |
| small_hs | New small high schools replacing failing ones (NYC) | POOR | E2 | not counted | promising | 1 | True | 0.800 | Unterman-Shih 2026 [most competitive] +0.8 |
| entrepreneur | Raised by an entrepreneur (vs born to one) | PMC | E2 | not counted | promising | 1 | False | 8.400 | Lindquist 2012 [adoptive parent] +8.4 |
| entrepreneur | Raised by an entrepreneur (vs born to one) | POOR | E2 | not counted | promising | 1 | False | 8.400 | Lindquist 2012 [adoptive parent] +8.4 |
| feeder | Ivy feeder private high school | PMC | E2 | not counted | unproven | 1 | True |  | Chetty 2023 [HS fixed effects] +5.2 |
| startup | Elite college (founding a startup) | PMC | E2 | not counted | unproven | 1 | False |  | PitchBook 2025 [per graduate] +nan |
| startup | Elite college (founding a startup) | POOR | E2 | not counted | unproven | 1 | False |  | PitchBook 2025 [per graduate] +nan |

### `sensitivity.csv`

| test | intervention | segment | endpoint | base | changed_to |
|---|---|---|---|---|---|
| only studies of that segment | embryo | PMC | E1 | promising | no estimate |
| only studies of that segment | embryo | POOR | E1 | promising | no estimate |
| only studies of that segment | selective_hs | PMC | E1 | mixed | no estimate |
| only studies of that segment | selective_hs | POOR | E1 | mixed | no estimate |
| only studies of that segment | later_start | POOR | E1 | no effect | no estimate |
| only studies of that segment | small_class | PMC | E1 | no effect | unproven |
| only studies of that segment | small_class | POOR | E1 | no effect | no estimate |
| only studies of that segment | charter | PMC | E1 | mixed | promising |
| only studies of that segment | charter | POOR | E1 | mixed | promising |
| only studies of that segment | fouryear | PMC | E1 | promising | no estimate |
| only studies of that segment | percent_plan | PMC | E1 | promising | no estimate |
| only studies of that segment | percent_plan | POOR | E1 | promising | no estimate |
| only studies of that segment | promise | PMC | E1 | unproven | no estimate |
| only studies of that segment | promise | POOR | E1 | unproven | no estimate |
| only studies of that segment | ivy | PMC | E2 | works | no estimate |
| only studies of that segment | ivy | POOR | E2 | works | no estimate |
| only studies of that segment | selective_hs | PMC | E2 | no effect | unproven |
| only studies of that segment | charter | PMC | E2 | mixed | promising |
| only studies of that segment | entrepreneur | PMC | E2 | promising | no estimate |
| only studies of that segment | entrepreneur | POOR | E2 | promising | no estimate |
| only studies of that segment | startup | PMC | E2 | unproven | no estimate |
| only studies of that segment | startup | POOR | E2 | unproven | no estimate |
| drop design B | percent_plan | PMC | E1 | promising | no estimate |
| drop design B | percent_plan | POOR | E1 | promising | no estimate |
| drop design B | headstart | POOR | E1 | mixed | unproven |
| drop design B | promise | PMC | E1 | unproven | no estimate |
| drop design B | promise | POOR | E1 | unproven | no estimate |
| drop design B | ivy | PMC | E2 | works | promising |
| drop design B | ivy | POOR | E2 | works | promising |
| drop derived SEs | grants | POOR | E1 | mixed | works |
| drop derived SEs | charter | PMC | E1 | mixed | promising |
| drop derived SEs | charter | POOR | E1 | mixed | promising |
| drop derived SEs | small_hs | POOR | E1 | promising | no estimate |
| drop derived SEs | asap | POOR | E1 | mixed | unproven |
| drop derived SEs | promise | PMC | E1 | unproven | no estimate |
| drop derived SEs | promise | POOR | E1 | unproven | no estimate |
| drop derived SEs | abecedarian | POOR | E1 | unproven | no estimate |
| drop derived SEs | charter | PMC | E2 | mixed | promising |
| drop derived SEs | small_hs | POOR | E2 | promising | no estimate |
| Florida low-income subgroup counted as significant | fouryear | POOR | E1 | promising | works |
| Stuyvesant high scorers counted | selective_hs | PMC | E2 | no effect | promising |
| Stuyvesant high scorers counted | selective_hs | POOR | E2 | harmful | mixed |
| Chile split by high school, men only | ivy | POOR | E2 | works | promising |
| Chile women only | ivy | PMC | E2 | works | promising |
| Chile women only | ivy | POOR | E2 | works | promising |
| Chile women only, contradictions across effect types | ivy | PMC | E2 | works | mixed |
| Chile women only, contradictions across effect types | ivy | POOR | E2 | works | mixed |
| embryo genetics counted as two studies | embryo | PMC | E1 | promising | works |
| embryo genetics counted as two studies | embryo | POOR | E1 | promising | works |
| federal charter trial treated as a different program | charter | PMC | E1 | mixed | promising |
| federal charter trial treated as a different program | charter | POOR | E1 | mixed | promising |
| federal charter trial treated as a different program | charter | PMC | E2 | mixed | promising |
| ignore Wisconsin grant trial | grants | POOR | E1 | mixed | works |

_Every 1th row of 53 shown; full file: [sensitivity.csv](sensitivity.csv)._

### `unproven.csv`

| label | segment | endpoint | old | new | reason |
|---|---|---|---|---|---|
| SAT/ACT prep | BOTH | E1+E2 | fails | unproven | no qualifying study of degrees or admissions |
| Growth-mindset lessons | BOTH | E1 | fails | unproven | no follow-up past the school year |
| Music lessons | BOTH | E1 | fails | unproven | immediate test scores only |
| Chess lessons | BOTH | E1 | fails | unproven | followed for one year only |
| Brain training | BOTH | E1 | fails | unproven | immediate test scores only |
| Montessori pre-K | BOTH | E1 | fails | unproven | followed to the end of kindergarten only |
| Gifted programs | BOTH | E1 | fails | unproven | test scores only |
| Breastfeeding promotion | BOTH | E1 | fails | unproven | IQ at 16 null; no degree outcome |
| Better neighborhoods | BOTH | E1 | fails | unproven | income or college attendance only; no degree outcome |
| Universal pre-K | PMC | E1 | fails | unproven | trend comparisons without a usable degree estimate |
| High-dosage tutoring | POOR | E1 | fails | unproven | test scores at the end of the year only |
| Paying kids to read | POOR | E1 | fails | unproven | test scores in the same year only |
| Home environment (Korean adoptees) | BOTH | E1 | fails | not graded | full paper could not be opened; not graded |
| Perry Preschool | POOR | E1 | fails | unproven | about 123 children, below the 500 minimum; no degree effect found |
| Nurse-Family Partnership | POOR | E1 | fails | unproven | no qualifying degree estimate found; not reviewed exhaustively |
| Cash transfers and tax credits | POOR | E1 | fails | unproven | no qualifying degree estimate found; not reviewed exhaustively |
| Food stamps in childhood | POOR | E1 | fails | unproven | no qualifying degree estimate found; not reviewed exhaustively |

## Notes and caveats

- **The fairer gates are not blind.** They were proposed after the first results were known, because the old gates could not
  count Ivy admission at all. They were fixed in writing before the new search. Later clarifications came after the estimates
  had been read, and four changes came after an independent review, with all verdicts known. One of those moved embryo
  selection from "works" to "promising"; another moved Ivy-type colleges for low-income children from "mixed" to "works".
- **"Works" is a rule, not a guarantee.** It means two independent qualified studies agree and none contradicts them.
- **Embryo selection is modeled.** Two teams' sibling studies agree on the genetics, but both feed one embryo model, so the
  fairer gates count one study. Counting two would make it "works". No one has tracked selected children to a degree.
- **"Attending an Ivy-type college" mixes two settings:** Ivy-Plus waitlists in the US and elite programs in Chile. Neither
  verdict rests on a study of one income group. The US study's most precise figure (+5.0) is predicted from early employers;
  actual top-1% income at 33 also shows +5.0 (SE 2.4). Chile's overall gain is +2.1 points, but +5.4 for men from private high
  schools, +0.8 for other men and +0.6 for women (the last two not significant). Using only Chile's men by school type, the
  low-income verdict drops to "promising". The US authors report little difference by parental income.
- **Charter schools are graded as one program.** The Massachusetts lottery finds +11.9 points for suburban schools. A federal
  lottery of 31 charter middle schools finds none. Counted as a separate program, the Massachusetts result is "promising".
- **Grants** would be "works" without the Wisconsin trial. Its full papers could not be read, so it counts against grants on
  the strength of the US government's What Works Clearinghouse, which rates it sound: 63.6% against 62.2% finished a
  bachelor's degree within six years, not significant (16,810 students). Its standard error is our estimate and assumes simple random
  assignment of 1,800 students; the verdict would change if the true value were above about 3.4. The old gates pass grants,
  because three other teams found gains and the old rules had no test for contradicting studies. The trial was registered
  in 2018, ten years after it began, so it does not count as pre-registered.
- **An independent AI review (Gemini) sent this back twice.** The first round changed three verdicts and the second changed one.
  The final fixes were not reviewed again.
- **Standard errors were derived** from p-values, significance stars or group sizes for ten rows (marked in estimates.csv).
- **"Promising" for well-off children on college access** rests on students at the margin of admission, who are not typical
  of professional families.
- **Not graded, because the full paper could not be opened:** Sacerdote's Korean-adoptee study, Bleemer's California admissions
  study, the published Cal Grant study, and KIPP's long-run lottery report (press accounts say no degree effect from middle
  school alone). Nurse-Family Partnership, cash transfers and food stamps
  were not reviewed in full.
- **"Harmful" for test-in schools rests on one study** (Chicago, students from the poorest areas, enrolment at selective
  colleges). Counting Stuyvesant's high scorers would make it "mixed".
- **Sample size for the Ivy waitlist study is not printed in the paper.** It was passed on the 500-person gate because its
  standard errors imply thousands of applicants.
- **Selective colleges and average pay:** a Texas study (Mountjoy and Hickman) finds the average earnings premium fades to
  about zero. The "works" verdict is about reaching the top 1%, not average income.
- **The New York row is about new small schools, not small classes.** The city closed large, failing high schools and opened
  over 100 new ones with about 100 students per grade, new staff, a required academic plan and often outside funding. Seats
  were assigned by lottery when a school was oversubscribed, so winners and losers had both chosen to apply. But size, staff,
  funding and classmates changed together, so the study cannot say that smallness caused the gain. It found no effect on
  employment or earnings, and larger degree gains among students already proficient in math. Small classes are graded
  separately, as "no effect" on degrees.
- **The four-year college row covers students right at the admission cutoff.** Georgia set minimum SAT scores of 430 reading
  and 400 math; the study compares students just above and just below, using first scores because many retake the test. Scores
  did not bunch at the line and backgrounds were similar on both sides. Clearing the bar raised degrees 0.9 points (1.5 for
  low-income students), a small number because only about 2 in 100 students changed where they enrolled. For those who did, the
  gain was about 41 points (95% interval about 15 to 67). Part of that is mechanical, since two-year colleges mostly do not
  grant bachelor's degrees. A similar Florida study found +5.7 points, not statistically significant.
- **Sizes are not comparable.** Some are per seat attended, some per offer, one per $1,000 of aid.
- **Head Start's +12 is scaled up, not measured.** The study finds +1.7 points for everyone in counties that got the program and
  divides by the 15% who attended. It also implies a bigger gain in finishing college (+12) than in attending it (+5). Treat it as weak.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `grade.py`

```python
"""Grade each intervention under two sets of evidence gates, for well-off (PMC) and low-income (POOR) children.

The rules were written and committed before this script (runs/2026-12-21-two-gates-regrade/task-card.md, commit eb83eaa;
the clarifications were added after the estimates were read, so those are not blind). Inputs: estimates.csv (one row per published estimate, in percentage points)
and unproven.csv (interventions with no estimate on a graded endpoint). Endpoints: E1 = any bachelor's degree; E2 = elite
outcome (highly selective college, top-1% income, or running a business).

NEW gates. Qualified = design A (lottery, cutoff, within-family) or B (similar by construction, balance checked), N >= 500
with an SE, and not run by the developer. Verdicts: works = 2+ independent studies above zero and nothing contradicting;
promising = exactly one; mixed = a positive plus a contradiction; harmful; no effect = the 95% interval rules out a
worthwhile gain (3 points for E1; for E2, 2 points for elite-college enrolment and 1 point otherwise); else unproven.
A contradiction is another study that is not significantly positive and whose 95% interval excludes the positive estimate;
only like effects are compared (an offer with an offer, attending with attending). A significantly negative estimate, even from the
same study, also contradicts.

OLD gates. Bachelor's degrees only, design A only, N >= 500 with an SE, and pre-registered or matched by another team's
result of the same kind (positive with positive, null with null). As in the first run, embryo selection counts as matched because
its genetic link was replicated by a second team; the new gates count its shared model as one study.
"""
from pathlib import Path
import pandas as pd

HERE = Path(__file__).parent
SWE = {"E1": 3.0, "E2": 2.0}   # every E2 "no effect" candidate in the table is an elite-college enrolment outcome


def load():
    d = pd.read_csv(HERE / "estimates.csv")
    d["lo"] = d.lo.fillna(d.est - 1.96 * d.se)
    d["hi"] = d.hi.fillna(d.est + 1.96 * d.se)
    return d


def pick(d, seg):
    """Rows that speak to a segment; a study's own segment estimate replaces its overall one."""
    d = d[d.segment.isin([seg, "GENERAL"])]
    own = set(d[d.segment == seg].study)
    return d[(d.segment == seg) | ~d.study.isin(own)]


def new_verdict(d, endpoint):
    q = d[d.design.isin(["A", "B"]) & (d.n >= 500) & d.se.notna() & (d.independent == 1)]
    pos, neg = q[q.lo > 0], q[q.hi < 0]
    if len(pos):
        rest = q[~(q.lo > 0)]
        contra = len(neg) > 0 or any(((rest.study != p.study) & (rest.effect_of == p.effect_of) & ((rest.hi < p.est) | (rest.lo > p.est))).any() for p in pos.itertuples())
        return "mixed" if contra else "works" if pos.study.nunique() >= 2 else "promising"
    if len(neg):
        return "harmful"
    return "no effect" if (q.hi < SWE[endpoint]).any() else "unproven"


def old_verdict(d, endpoint):
    if endpoint != "E1":
        return "not counted"
    q = d[(d.design == "A") & (d.n >= 500) & d.se.notna() & (d.independent == 1)]
    kind = q.apply(lambda r: "pos" if r.lo > 0 else "neg" if r.hi < 0 else "null", axis=1) if len(q) else pd.Series(dtype=str)
    ok = set()
    for k in ("pos", "null", "neg"):
        s = q[kind == k]
        if s.study.nunique() >= 2 or (s.prereg == 1).any() or (s.link_replicated == 1).any():
            ok.add(k)
    return {frozenset(): "fails", frozenset({"pos"}): "passes: works", frozenset({"null"}): "passes: no effect"}.get(
        frozenset(ok), "passes: mixed")


def grade(d):
    out = []
    for (key, ep), g in d.groupby(["intervention", "endpoint"], sort=False):
        for seg in ("PMC", "POOR"):
            s = pick(g, seg)
            if len(s):
                pos = s[(s.lo > 0) & s.design.isin(["A", "B"]) & (s.n >= 500)]
                out.append(dict(intervention=key, label=g.label.iloc[0], segment=seg, endpoint=ep,
                                old=old_verdict(s, ep), new=new_verdict(s, ep), studies=s.study.nunique(),
                                own_segment=bool((s.segment == seg).any()),
                                best=pos.est.max() if len(pos) else None,
                                estimates="; ".join(f"{r.study} [{r.row}] {r.est:+.1f}" for r in s.itertuples())))
    return pd.DataFrame(out)


def sensitivity(d):
    base = grade(d).set_index(["intervention", "segment", "endpoint"]).new
    fiu = d.copy()
    m = fiu.study == "Zimmerman 2014"
    fiu.loc[m, ["est", "se", "lo", "hi", "segment"]] = [5.4, 2.6, 5.4 - 1.96 * 2.6, 5.4 + 1.96 * 2.6, "POOR"]
    stuy = pd.concat([d, d[d.row == "Stuyvesant 1400+"].assign(est=5.1, se=2.5, lo=0.2, hi=10.0, n=3797)])
    z = d[d.study == "Zimmerman 2019"]
    men = pd.concat([d[d.study != "Zimmerman 2019"],
                     z.assign(row="men, private high school", segment="PMC", n=19507, est=5.4, se=1.3, lo=2.9, hi=7.9),
                     z.assign(row="men, other high schools", segment="POOR", n=21412, est=0.8, se=0.8, lo=-0.8, hi=2.4)])
    women = pd.concat([d[d.study != "Zimmerman 2019"], z.assign(row="women", n=19581, est=0.6, se=0.6, lo=-0.6, hi=1.8)])
    howe = pd.concat([d, d[d.intervention == "embryo"].assign(study="Howe rescaled", est=3.27, se=0.36, lo=2.6, hi=4.0)])
    tests = {"only studies of that segment": d[d.segment != "GENERAL"],
             "drop design B": d[d.design != "B"],
             "drop derived SEs": d[d.se_source != "derived"],
             "Florida low-income subgroup counted as significant": fiu,
             "Stuyvesant high scorers counted": stuy,
             "Chile split by high school, men only": men,
             "Chile women only": women,
             "Chile women only, contradictions across effect types": women.assign(effect_of="any"),
             "embryo genetics counted as two studies": howe,
             "federal charter trial treated as a different program": d[d.study != "Place-Gleason 2019"],
             "ignore Wisconsin grant trial": d[~d.study.str.startswith("Wisconsin")],
             "contradictions across offer and attendance effects": d.assign(effect_of="any")}
    rows = []
    for name, x in tests.items():
        v = grade(x).set_index(["intervention", "segment", "endpoint"]).new.reindex(base.index).fillna("no estimate")
        rows += [dict(test=name, intervention=i[0], segment=i[1], endpoint=i[2], base=base[i], changed_to=v[i])
                 for i in base.index if v[i] != base[i]]
    return pd.DataFrame(rows)


if __name__ == "__main__":
    d = load()
    g = grade(d)
    g.to_csv(HERE / "verdicts.csv", index=False)
    s = sensitivity(d)
    s.to_csv(HERE / "sensitivity.csv", index=False)
    pd.set_option("display.width", 250, "display.max_colwidth", 45, "display.max_rows", 200)
    print(g.drop(columns=["estimates", "label"]).to_string())
    print(s.to_string())
```

### `two_gates_chart.py`

```python
"""Draw the verdict grid from grade.py: each intervention under the old gates and, by family type, under the new ones.

The number in a cell is the largest qualified estimate that is significantly above zero, in percentage points. Studies
differ in what "one dose" is (a seat, an offer, $1,000 of aid), so numbers show rough size and should not be ranked. A dagger marks a
verdict resting on results for all families, not split by income. All rules are in grade.py.
"""
import subprocess, sys
from pathlib import Path
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch
sys.path.insert(0, str(Path.home() / "_watermark"))
sys.path.insert(0, str(Path(__file__).parent))
import pb_style as pb
import grade as G

OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
STYLE = {"works": (pb.RED, "white"), "promising": (pb.NAVY, "white"), "mixed": (pb.MUTE, pb.INK), "harmful": (pb.GRAYS[2], "white"),
         "no effect": ("#eeece8", pb.INK), "unproven": (pb.SURFACE, pb.INK2)}
OLD = {"passes: works": "works", "passes: mixed": "mixed", "passes: no effect": "no effect", "fails": "fails",
       "not counted": "not counted"}
E1 = ["embryo", "advising", "choice", "small_hs", "fouryear", "percent_plan", "grants", "charter", "headstart", "asap",
      "selective_hs", "later_start", "small_class", "prek", "promise", "abecedarian"]
E2 = ["ivy", "entrepreneur", "small_hs", "charter", "selective_hs", "feeder", "startup"]
X = {"old": 6.15, "PMC": 8.35, "POOR": 10.55}


def cell(ax, x, y, word, num=None, dagger=False):
    fill, ink = STYLE.get(word, (None, pb.MUTED))
    if fill:
        ax.add_patch(FancyBboxPatch((x - .95, y - .36), 1.9, .72, boxstyle="round,pad=0,rounding_size=.12", fc=fill,
                                    ec=pb.MUTE if word == "unproven" else fill, lw=.8))
    t = word.capitalize() + (f" +{num:.1f}" if num is not None and word in ("works", "promising") else "")
    ax.text(x, y, t + ("†" if dagger else ""), ha="center", va="center", color=ink, fontsize=10.5,
            fontweight="bold" if word in ("works", "promising", "harmful") else "normal")


def main():
    pb.apply()
    g = G.grade(G.load()).set_index(["intervention", "endpoint", "segment"]).sort_index()
    fig = plt.figure(figsize=(11, 14.2))
    ax = fig.add_axes([.03, .095, .94, .79]); ax.axis("off")
    y = 0
    for k, t in (("old", "Old gates"), ("PMC", "New gates:\nwell-off kids"), ("POOR", "New gates:\nlow-income kids")):
        ax.text(X[k], y, t, ha="center", va="bottom", fontsize=11, fontweight="bold", linespacing=1.15)
    for ep, keys, head in (("E1", E1, "A  Finishing a bachelor's degree"),
                           ("E2", E2, "B  Elite outcomes: a top college, top 1% income, or running a business")):
        ax.text(0, y + (.05 if ep == "E1" else .55), head if ep == "E1" else head, fontsize=13, fontweight="bold", va="bottom" if ep == "E1" else "center")
        y += .75 if ep == "E1" else 1.4
        for k in keys:
            sub = g.loc[(k, ep)]
            ax.text(0, y, sub.label.iloc[0], va="center", fontsize=11.5)
            cell(ax, X["old"], y, OLD[sub.old.iloc[0]])
            for s in ("PMC", "POOR"):
                if s in sub.index:
                    r = sub.loc[s]
                    cell(ax, X[s], y, r.new, None if r.best != r.best else r.best, not r.own_segment)
                else:
                    ax.text(X[s], y, "not tested", ha="center", va="center", fontsize=10, color=pb.MUTED)
            y += .88
        if ep == "E1":
            ax.text(0, y, "SAT prep, tutoring, Montessori, music, chess and 12 others", va="center", fontsize=11.5)
            for s in X:
                cell(ax, X[s], y, "fails" if s == "old" else "unproven")
            y += .88
    ax.set_xlim(0, 11.6); ax.set_ylim(y - .3, -.9)
    fig.text(.03, .972, "Under fairer rules only one thing earns a \"works\":\nattending an Ivy-type college", fontsize=19,
             fontweight="bold", va="top", linespacing=1.2)
    fig.text(.03, .918, "Verdicts under strict evidence rules and a fairer set, applied the same way to rich and poor kids. Numbers: largest "
             "significant gain, in points.", fontsize=11, color=pb.INK2, va="top")
    fig.text(.03, .083,
             "Works = two or more independent good studies agree and none contradicts. Promising = one good study. Mixed = good studies disagree. No effect = a useful gain is ruled out.\n"
             "Old gates: lottery, cutoff or sibling studies of degrees only, replicated or pre-registered. New gates also accept well-matched comparisons and elite outcomes.\n"
             "† Uses results for all families, not split by income. Embryo selection is modeled from sibling genetics, not measured in selected children. Gains are per seat, offer or $1,000 of aid, so\n"
             "don't rank them. The Ivy verdict combines US Ivy-Plus waitlists with Chile's elite programs, where the gain went to men from private high schools.\n"
             "Sources: 36 studies, plus startup counts from PitchBook, on the methods page.",
             fontsize=8, color=pb.MUTED, va="top", linespacing=1.4)
    raw, wm = OUT / "Unwatermarked graphs/two_gates.png", OUT / "two_gates_wm.png"
    fig.savefig(raw, dpi=190)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)


if __name__ == "__main__":
    main()
```
