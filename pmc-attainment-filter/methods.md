# What PMC parents can do to raise degree odds, under a strict study-quality filter

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-21.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/pmc-attainment-filter/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `attainment_cost_model.py`

```text
Dollars per child per percentage point (pp) of added probability of a bachelor's degree (BA).

Hereditarian side: embryo selection on a polygenic score (PGS), priced as Herasight's fee, with and without the
cost of IVF. Environmental side: every intervention we could find with (a) a measured causal effect on BA
completion, (b) a measured effect on test scores only (BA imputed, labeled), or (c) a measured null on
cognition/achievement (parent-level enrichment: music, chess, brain training, paying for books, baby videos,
baby sign, bilingualism).

Metric. cost per treated child (USD 2025, CPI-U annual mean, FRED CPIAUCSL) / effect on P(BA) in pp.
Each row gets three values:
  optimistic  = low cost  / upper 95% bound of the effect
  central     = mid cost  / point estimate
  pessimistic = high cost / lower 95% bound of the effect (unbounded if that bound is <= 0)
Embryo-selection rows are Monte Carlo (20,000 draws, seed 20261218) over the inputs in EMBRYO, reporting the
5th / 50th / 95th percentiles of $/pp.

Embryo selection model (revised after review round 1, 2026-12-18).
  Embryos are transferred one at a time in descending PGS order until a live birth; each transfer of a euploid
  embryo gives a live birth with probability q, independent of the score. So the child born is the k-th ranked of
  N embryos with probability q (1-q)^(k-1) / (1 - (1-q)^N), and
    expected PGS gain of the child born (population-SD units)
      = sqrt(w) * g * sum_k q (1-q)^(k-1) E[Z_(k:N)] / (1 - (1-q)^N)
    w = within-family (segregation) share of PGS variance = (1 - r_m)/2, r_m = mate-pair PGS correlation
        (0 under random mating; 0.175 for the EA PGI, Okbay et al. 2022), so w in [0.41, 0.50]
    g = embryo-genotyping accuracy factor; E[Z_(k:N)] = expected k-th largest of N iid N(0,1).
  If all N fail (probability (1-q)^N) the couple starts a new batch, so expected batches = 1 / (1 - (1-q)^N) and
  expected transfers per birth = 1/q. Gain per birth is the same in every batch.
  gain in education liability (SD) = beta_w * expected PGS gain
    beta_w = within-family (sibling) effect of 1 population-SD of PGS on educational attainment, in SD:
      0.154  Herasight CogPGT, 4,642 UK Biobank sibling pairs (Wolfram et al., Herasight validation paper)
      0.193-0.222  EA4 PGI: sqrt(population R2 0.12-0.16) * direct/population ratio 0.556 (Okbay et al. 2022)
  dP(BA) = Phi(Phi^-1(p0) + gain) - p0   (liability-threshold; p0 = the child's baseline chance of a BA)
  Structural alternative (sensitivity): linear, dP = gain * sqrt(p0 (1 - p0)).
  Cost, couple already doing IVF: fee + PGT-A x batches (retrievals and transfers would happen anyway).
  Cost, fertile couple: fee + batches x (retrievals per batch x (IVF cycle + PGT-A)) + (1/q) x frozen transfer.
  Joint least-favorable scenario: every input at its least favorable bound, with and without a 0.64 portability
  factor for non-European ancestry (Herasight ABCD African American subset).

Imputing BA from test-score gains (rows marked "imputed"): pp of BA per 1 SD of test-score gain, range
3 (assumed; allows fade-out) / 5.3 (Project STAR: 0.9 pp BA from a 0.17 SD K-3 gain, Dynarski et al. 2013) /
10.4 (CNLSY observational 16 pp college attendance per SD x 0.65 BA-per-attendance ratio, Boston pre-K).
Attendance-only results (MTO) are converted to BA with the BA/attendance ratio 0.33 (STAR) to 0.65 (Boston).

All sources, page/table locations and quotes: runs/2026-12-18-attainment-cost-duel/ (citations.txt,
evidence-table.md, claims.md); local full texts in papers/attainment_duel/.
```

### `pmc_filter_model.py`

```text
What can professional / upper-middle-class (PMC) parents buy that raises their child's chance of a bachelor's
degree, counting only studies that pass a strict quality filter? Effects in percentage points (pp) of P(degree),
prices in USD 2025 per child per pp.

Question and filter were fixed before the search (runs/2026-12-18-pmc-attainment-filter/task-card.md). A study
counts only if it passes all five gates:
  G1 design      randomized trial (incl. admission lotteries), regression discontinuity, or within-family design;
                 a meta-analysis only if it pools such designs and reports a publication-bias-adjusted estimate
  G2 credibility pre-registered (outcome matching the registration) OR independently replicated by another team
  G3 power       analysed N >= 500 children (or >= 30 clusters), effect reported with SE or 95% CI
  G4 persistence educational attainment, or a test given >= 2 years after the intervention ends (fade-out)
  G5 independence not evaluated by the program's developer or seller unless independently replicated
Applicability: A = estimated for advantaged children; B = general population; C = low-income only. Rows here are
A or B. C results (college grants, Abecedarian) are listed separately in the chart's footnote and never ranked
against PMC options.

Rows (effect, 95% CI, gate status):
  Passes all five
    Embryo selection, EA4 route. Within-family effect of the EA4 polygenic index on education,
      beta_w = sqrt(population R2 0.12-0.16) x direct/population ratio. Ratio 0.556 (SE 0.020; Okbay et al. 2022,
      sibling/trio GWAS) replicated by an independent within-sibship GWAS consortium: shrinkage of EA estimates
      47% (95% CI 41-52%), ratio 0.53 (Howe et al. 2022, 178k siblings). beta_w range 0.183 / 0.207 / 0.222.
      Gain of the child actually born, costs and Monte Carlo exactly as in attainment_cost_model.py (rank-ordered
      transfer until live birth, assortative-mating-adjusted within-family variance, liability-threshold mapping
      at a PMC baseline P(BA) 0.4-0.8). This is a modeled effect: no study has followed selected children to a
      degree. The EA4 route assumes a predictor of EA4 quality; Herasight sells its own predictor.
    Embryo selection, Herasight route (user-exempted from G2/G5: vendor-authored, not replicated): beta_w fixed at
      0.154, Herasight CogPGT on 4,642 UK Biobank sibling pairs.
    Winning a seat at an elite exam school (sharp RD; Dobbie & Fryer 2014, AEJ Applied, Figure 2): 4-year college
      graduation, Stuyvesant -1.6 pp (SE 2.1), Bronx Science -0.7 pp (SE 1.8). Replicated by an independent team
      (Abdulkadiroglu, Angrist & Pathak 2014, Econometrica: 4-year college attendance +1.3 pp, SE 2.6). Public,
      tuition-free, so there is nothing to price; the interval bounds what it could do.
    Breastfeeding promotion (PROBIT cluster RCT, 31 sites, registered NCT01561612 before the 16-year follow-up;
      Yang et al. 2018, PLoS Med, Table 2): global cognitive score at 16, +1.0 (95% CI -1.0, 3.1) on an IQ-like
      scale (SD 15). G5 graded pass at review round 1: the academic trial team sells nothing; the test vendor's
      employees supplied the outcome battery, not the intervention. No price (promotion programme).
    Selective schools, register / whole-cohort RDs with degree outcomes (scope extension, review round 4):
      Aberdeen 1950s cohort (Clark & Del Bono 2016, Table 1, 2SLS): degree men +16.2 pp (SE 5.08), women +3.32
      (4.09); self-reported at 45-51, 64% response. Finland (Kanninen et al. 2023, working paper, Table 4):
      university bachelor's by 35 +3.6 pp (1.6), polytechnic degree -1.1 (1.7), income n.s. Oslo merit reform
      (Dalla-Zuanna, Liu & Salvanes 2025, rule x cutoff IV): high-GPA students pulled into competitive schools,
      university completion -7.3 pp (12.9). Two independent positives and three independent nulls: each passes
      G2 by its own replication, so the selective-school evidence is mixed, not absent (Oslo is positive for
      crowded-out students; see below). Admission is earned by
      grades or tests and the schools are public, so nothing is priced.
    US school-entry age and class size (scope extension; re-graded to pass at review round 5, details below).
  Fails one or more gates (named on the chart)
    US school-entry age (scope extension): census RD (Dobkin & Ferreira 2010, Table 6A, California, reduced form of
      being assigned to start older): college degree 0.0000 (SE 0.0036); Florida NSC-linked births (Dhuey et al.
      2017, Table 5), September vs August, BA for the high-SES tercile +0.1 pp (1.3). Both fail G2 (no replicating
      result on the degree outcome). Re-graded at review round 5: the two are independent nulls on US degrees
      (Dhuey overall +1.1, SE 0.7, CI includes zero), so both pass G2 as replicated nulls and sit in panel A.
    Class size (re-graded round 5): Sweden P(BA) per extra pupil -0.005 (0.004) and Norway years of schooling
      -0.0077 (0.0079) are independent nulls, so both pass G2. Charted as Sweden's effect of one fewer pupil.
    Oslo also reports crowded-out compliers (lower-GPA students who lost a competitive seat under the reform): the
      effect of attending a competitive school on their university completion is +27.7 pp (13.1). The authors:
      "being crowded out from the competitive schools has a large and significant negative impact". So Oslo is
      positive for crowded-out, lower-SES students and null for the high-GPA, higher-SES students pulled in
      (corrected at review round 6; an earlier draft had this sign reversed).
    Starting school a year later (Fredriksson & Ockert 2005, IZA DP 1659, Table 7, Sweden 1960-69 cohorts,
      children of academic parents, IV on birth-month-assigned starting age): P(university degree >= 2 years)
      +2.58 pp (SE 0.40). G2 fails: Norway and the US find about zero. (Norway's null passes G2 against the US nulls; round 6.) The Norwegian test (Black, Devereux & Salvanes 2008/2011,
      Table 4) finds years of education +0.009 (SE 0.022) men, +0.038 (0.023) women, and -0.062 (0.028) for
      men with family fixed effects; the same Swedish table gives -2.68 pp (0.33) for academic-parent children born
      in the 1970s (authors: schooling not finished). The instrument moves relative age within a class; a
      parent's discretionary delay may differ. Priced as one extra year of 4-year-old center care, 2025:
      $12,165-12,555 national averages across Child Care Aware's three methods; $25,000 high-cost-metro bound
      (assumption). Excludes the child's year of later labour-market entry.
    Small classes K-3 (Project STAR; Dynarski, Hyman & Schanzenbach 2013): BA +0.9 pp (SE 0.8). G2: single
      trial, not pre-registered; re-analyses of the same data are not replications.
    Growth-mindset intervention: bias-corrected meta-analysis, PET d = 0.01 (95% CI -0.03, 0.05)
      (Macnamara & Burgoyne 2023, 63 studies). G4: outcomes within the school year. Yeager et al. 2019 (Nature,
      pre-registered) higher-achieving students: GPA +0.01 (95% CI -0.03, 0.06), developer-analysed.
    Chess lessons (Jerrim et al. 2017, pre-registered ISRCTN33648117, 100 schools): KS2 maths 0.001 SD (SE 0.077).
      G4: tested one year after lessons ended.
    Music lessons (Sala & Gobet 2020, active controls): g = 0.056 (95% CI -0.069, 0.182); randomized-only
      bias-adjusted -0.034 to 0.009. G4: mostly immediate post-tests.
    Working-memory training (Sala & Gobet 2020 PBR, active controls, far transfer): g = 0.032 (95% CI -0.073,
      0.138); selection-model -0.002. G4.
    Gifted / talented program (Bui, Craig & Imberman 2014, RD arm): 7th-grade math -0.037 SD (SE 0.074). G2, G4.
    Public Montessori pre-K (Lillard et al. 2025, PNAS, pre-registered lottery, N = 588): end-of-kindergarten
      reading g = 0.297 (raw 0.367, SE 0.152). G4: measured while about half still enrolled; effects smaller
      for families earning $75k+. Not priced.

Test-score effects are converted to pp of P(BA) with the imputation in attainment_cost_model.py (3 / 5.3 / 10.4 pp
per SD: the lower CI bound uses 10.4 if negative, else 3; the upper bound uses 10.4). That conversion leans in the
interventions' favour. IQ-scale scores are divided by 15 first.
Price columns: central = mid cost / point estimate, shown only when the 95% CI excludes zero; otherwise
best case = low cost / upper 95% bound ("even at the top of its interval"). Free programmes show no price.

Sources, page/table locations and verbatim quotes: runs/2026-12-18-pmc-attainment-filter/ (evidence-table.md,
excerpts.md, claims.md, citations.txt); full texts in papers/attainment_duel/.
```

### `test_pmc_filter_model.py`

```text
Tests for pmc_filter_model.py: conversions, price rules, embryo routes and state restoration.
```

### `pmc_filter_chart.py`

```text
Chart: effect on a child's chance of a bachelor's degree, for interventions open to professional /
upper-middle-class parents, counting only studies that pass a five-gate quality filter. Reads pmc_filter_results.csv
written by pmc_filter_model.py (run that first); method, sources and the filter are in that script's docstring and in
CAVEATS_pmc_filter.md.

Forest plot: dot = point estimate (embryo rows: Monte Carlo median), line = 95% CI (embryo rows: 5th-95th
percentile). Solid dot = interval excludes zero; hollow = includes zero. Test-score and IQ effects are converted to
degree points (imputed, generous to the intervention). Right column: price per point where the interval excludes
zero; "free" for public programs; otherwise "no detectable effect".

Writes ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/pmc_attainment_filter.png and the watermarked
~/Desktop/Recent Projects/Substack Notes/pmc_attainment_filter_wm.png.
```

## Results

### `pmc_filter_results.csv`

| key | group | label | gate | applicability | source | eff_lo | eff_mid | eff_hi | ci_excludes_zero | imputed | cost_mid | price_kind | price | price_lo | price_hi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| es_ivf5_ea4 | pass | Embryo selection: couple already doing IVF, 5 embryos | passes all five (modeled) | B | Okbay et al. 2022; Howe et al. 2022 | 2.787 | 3.425 | 4.099 | True | modeled | 39070.000 | central | 11440.000 | 8553 | 15400.000 |
| es_ivf3_ea4 | pass | Embryo selection: couple already doing IVF, 3 embryos | passes all five (modeled) | B | Okbay et al. 2022; Howe et al. 2022 | 1.551 | 1.919 | 2.374 | True | modeled | 39330.000 | central | 20490.000 | 15030.000 | 27840.000 |
| es_fertile6_ea4 | pass | Embryo selection: fertile couple pays for IVF, 2 cycles / 6 embryos | passes all five (modeled) | B | Okbay et al. 2022; Howe et al. 2022 | 3.276 | 4.021 | 4.747 | True | modeled | 94520.000 | central | 23560.000 | 18920.000 | 29880.000 |
| es_fertile3_ea4 | pass | Embryo selection: fertile couple pays for IVF, 1 cycle / 3 embryos | passes all five (modeled) | B | Okbay et al. 2022; Howe et al. 2022 | 1.551 | 1.919 | 2.374 | True | modeled | 72360.000 | central | 37780.000 | 28530.000 | 49380.000 |
| es_ivf5_herasight | exempt | Embryo selection: couple already doing IVF, 5 embryos | user-exempted vendor estimate (modeled) | B | Wolfram et al. 2025 (Herasight) | 2.127 | 2.596 | 3.072 | True | modeled | 39010.000 | central | 15090.000 | 11420.000 | 20050.000 |
| es_ivf3_herasight | exempt | Embryo selection: couple already doing IVF, 3 embryos | user-exempted vendor estimate (modeled) | B | Wolfram et al. 2025 (Herasight) | 1.181 | 1.452 | 1.782 | True | modeled | 39260.000 | central | 27050.000 | 20020.000 | 36420.000 |
| es_fertile6_herasight | exempt | Embryo selection: fertile couple pays for IVF, 2 cycles / 6 embryos | user-exempted vendor estimate (modeled) | B | Wolfram et al. 2025 (Herasight) | 2.503 | 3.049 | 3.554 | True | modeled | 94460.000 | central | 31060.000 | 25190.000 | 39070.000 |
| es_fertile3_herasight | exempt | Embryo selection: fertile couple pays for IVF, 1 cycle / 3 embryos | user-exempted vendor estimate (modeled) | B | Wolfram et al. 2025 (Herasight) | 1.181 | 1.452 | 1.782 | True | modeled | 72330.000 | central | 49850.000 | 38030.000 | 64700.000 |
| exam_stuy | pass | Win a seat at Stuyvesant (elite exam school, NYC) | passes all five | B | Dobbie & Fryer 2014 | -5.716 | -1.600 | 2.516 | False | False | 0 | free |  |  |  |
| exam_bxs | pass | Win a seat at Bronx Science (elite exam school) | passes all five | B | Dobbie & Fryer 2014 | -4.228 | -0.700 | 2.828 | False | False | 0 | free |  |  |  |
| aberdeen_m | pass | Elite secondary school, Aberdeen 1950s cohort (men) | passes all five | B | Clark & Del Bono 2016 | 6.243 | 16.200 | 26.160 | True | False | 0 | free |  |  |  |
| aberdeen_f | pass | Elite secondary school, Aberdeen 1950s cohort (women) | passes all five | B | Clark & Del Bono 2016 | -4.696 | 3.320 | 11.340 | False | False | 0 | free |  |  |  |
| finland_sel | pass | Selective upper-secondary school, Finland | passes all five | B | Kanninen, Kortelainen & Tervonen 2023 | 0.464 | 3.600 | 6.736 | True | False | 0 | free |  |  |  |
| oslo_sel | pass | Competitive high school, Oslo (high-GPA, higher-SES pulled in) | passes all five | B | Dalla-Zuanna, Liu & Salvanes 2025 | -32.580 | -7.300 | 17.980 | False | False | 0 | free |  |  |  |
| classsize_se | pass | One fewer pupil per class, grades 4-6 (Sweden registers) | passes all five | B | Fredriksson, Oeckert & Oosterbeek 2013; Leuven & Lokken 2020 | -0.284 | 0.500 | 1.284 | False | False |  | not priced |  |  |  |
| entry_us | pass | Assigned to start school older (US census: CA) | passes all five | B | Dobkin & Ferreira 2010 | -0.706 | 0 | 0.706 | False | False |  | not priced |  |  |  |
| entry_fl_hi | pass | September vs August birth, Florida, high-SES tercile | passes all five | A | Dhuey, Figlio, Karbownik & Roth 2017 | -2.448 | 0.100 | 2.648 | False | False |  | not priced |  |  |  |
| redshirt | fail | Start school a year later (Sweden, academic parents) | G2: Norway and US ~0 | A | Fredriksson & Ockert 2005; Black et al. 2011 | 1.796 | 2.580 | 3.364 | True | False | 12560.000 | central | 4866 | 3616 | 13920.000 |
| star | fail | Small classes, K-3 (Project STAR) | G2: one trial, not pre-registered | B | Dynarski et al. 2013 | -0.668 | 0.900 | 2.468 | False | False | 17720.000 | best case | 7178 |  |  |
| mindset | fail | Growth-mindset lessons | G4: no follow-up past the year | B | Macnamara & Burgoyne 2023 | -0.312 | 0.053 | 0.520 | False | True | 5 | best case | 5.769 |  |  |
| chess | fail | Chess lessons | G4: tested 1 year after | B | Jerrim et al. 2017 | -1.559 | 0.005 | 1.580 | False | True | 300 | best case | 63.290 |  |  |
| music | fail | Music lessons | G4: immediate post-tests | B | Sala & Gobet 2020 | -0.718 | 0.297 | 1.893 | False | True | 4000 | best case | 1057 |  |  |
| wm | fail | Working-memory / brain training | G4: immediate post-tests | B | Sala & Gobet 2020 | -0.759 | 0.170 | 1.435 | False | True | 1000 | best case | 209 |  |  |
| probit | pass | Breastfeeding promotion (IQ at 16) | passes all five | B | Yang et al. 2018 | -0.693 | 0.353 | 2.149 | False | True |  | not priced |  |  |  |
| gifted | fail | Gifted and talented program | G2, G4 | B | Bui, Craig & Imberman 2014 | -1.893 | -0.196 | 1.124 | False | True | 0 | free |  |  |  |
| montessori | fail | Public Montessori pre-K | G4: end of kindergarten only | B | Lillard et al. 2025 | 0.168 | 1.574 | 5.596 | True | True |  | not priced |  |  |  |

## Notes and caveats

# Caveats: PMC parents and degree odds under a strict quality filter

- **The filter was fixed before the search** (task card, 2026-12-18), and applied to both sides. Gates: G1 design
  (randomized, lottery, discontinuity or within-family; meta-analyses only with a bias-adjusted estimate), G2
  pre-registered or independently replicated, G3 at least 500 children with an SE or CI, G4 degrees or tests at
  least 2 years after the intervention, G5 not run by the seller. Many classic studies fail G2 or G4 because they
  predate pre-registration or never followed children up. Failing a gate means "not strong enough to count", not
  "shown to be false".
- **Embryo selection is modeled, not measured.** The rows that pass the filter use the EA4 educational-attainment
  score's within-family effect (Okbay et al. 2022; independently corroborated by the Howe et al. 2022 sibling
  GWAS: 47% shrinkage vs Okbay's 44%). No study has followed selected embryos to adulthood. The EA4 route also
  assumes a predictor of EA4 quality is what the parent buys. Herasight's own validated predictor is weaker
  (0.154 SD within family). Its figures ($15k-50k a point) appear in the footnote, exempted from G2/G5 at the
  user's request because it is vendor-authored and unreplicated.
- **Assortative mating, transfer failure, embryo counts, IVF prices and the liability mapping** carry over from
  the predecessor model (see CAVEATS.md). They are unchanged here, and the same sensitivity results apply.
- **Grading changed at review round 1.** Okbay/Howe were re-labelled general population (no SES split). Norway's
  school-start study was failed on G2 at round 1; at round 6 it passes, because the US studies are replicating nulls. Chetty & Hendren
  were failed on G4 (income only). PROBIT and DOMInO were passed on G5: the academic teams sell nothing. PROBIT
  therefore sits in panel A as a null.
- **Starting school a year later is the one positive environmental result, and it fails G2.** The Swedish
  estimate (+2.6 points on a 2-year-plus university degree, children of academic parents, 1960s cohorts) is
  precise. But:
  - The same table shows -2.7 points for the 1970s cohorts. The authors attribute this to schooling not yet
    being finished.
  - The independent Norwegian study found close to zero effect on years of education. With family fixed
    effects it found a small negative effect for men. Neither country replicates the other, so both fail G2.
  - The US does not replicate it either. The census regression discontinuity (Dobkin & Ferreira 2010) finds
    no effect on college degrees (California 0.0000, SE 0.0036). It finds slightly lower high-school completion
    for children assigned to start older. A Florida study linked to college records (Dhuey et al. 2017) finds
    +0.1 points (SE 1.3) on degrees for the high-SES tercile.
  - The instrument is the starting age assigned by birth month, not a parent's choice to hold a child back.
  - Much of the effect may be relative age within the class, which is positional: if every parent delays,
    it vanishes.
  - The price ($12.2-25k for a year of preschool) excludes the year of working life the child gives up. The
    Swedish paper finds no significant earnings gain for the 1950s and 1960s cohorts.
- **Selective schools are mixed, not null.** Register and whole-cohort discontinuity studies with measured
  degrees find positives in Aberdeen in the 1950s (men +16 points, self-reported by 64% of the cohort at ages
  45-51) and in Finland (+3.6 points on university bachelor's degrees, a working paper, with polytechnic degrees
  -1.1 and no income gain, so partly a switch of degree type). They find nulls in NYC and Boston. In Oslo, high-GPA (and
  more often high-SES) students pulled into competitive schools show -7.3 (SE 12.9). For lower-GPA students who
  lost a seat, attending the competitive school raised university completion by +27.7 (SE 13.1). That makes Oslo
  positive for them and null for the advantaged group. (Corrected at review round 6; an earlier draft had the sign
  reversed.) Admission is earned by grades or tests at public
  schools, so this is not something parents buy. The title says "buy" for that reason.
- **Class size in full registers (both pass G2 as replicated nulls):** Sweden shows no significant effect overall per extra pupil (years -0.031,
  SE 0.021; significant for women). Norway shows a precise zero (-0.0077, SE 0.0079), including for children of
  top-quartile fathers.
- **Exam schools are the cleanest null.** They pass every gate, and both teams find no effect on college. But the
  marginal students are not all affluent: 39% of Stuyvesant applicants were on free lunch. Results for students
  from private middle schools are also null.
- **Neighbourhoods are not on the chart.** For above-median-income families, Chetty & Hendren find each year in a
  better area moves adult income about 4.7% of the way toward the destination's level. But:
  - They report no degree outcome split by income.
  - Within a metro area, the observed quality of a county barely predicts its causal effect for children of
    75th-percentile parents (correlation 0.044).
  - The Australian replication (Deutscher 2020, Table 3) splits exposure by age. For richer families it finds
    0.003 (SE 0.009) per year at ages 2-11 and 0.045 (SE 0.004) per year at ages 12-24.
  - So the effect is real on income but can't be priced in degree points, or reliably bought by choosing a
    county.
- **Embryo ranges are model ranges, not confidence intervals:** the 5th-95th percentiles of the Monte Carlo
  over the model's inputs. Embryo cost and transfer inputs are carried from the predecessor model, whose run was
  escalated. Its live-birth rate and embryo-yield inputs come from abstracts only.
- **Test-score conversions favour the interventions.** Montessori, PROBIT, music, brain training, chess, mindset
  and gifted rows convert test or IQ effects to degree points. The upper bound uses the largest conversion
  (10.4 points per SD), so their intervals are wider than the evidence alone would give.
- **Montessori is positive but unproven.** The pre-registered lottery found better kindergarten reading. But:
  - Only 20% of applicants consented, and consent differed between the groups.
  - Effects were smaller for families earning $75k+.
  - It has no follow-up past kindergarten.
- **Prenatal DHA (DOMInO) is not on the chart.** It showed no effect at 18 months or at 4 years. We could not open
  the 7-year IQ results in full text (403).
- **Not found at all:** a qualifying study of private school for non-poor children, test prep, tutoring for
  typical students, baby videos, baby sign, or bilingual rearing. The baby studies have 40-92 children; the
  bilingual evidence is observational, and after bias correction it shows no advantage.
- **Low-income programs are a different population.** They are shown only in the footnote, never ranked:
  - The Nebraska scholarship trial (+8.1 points) is large and precise but not pre-registered.
  - A large grant trial (Wisconsin, 48,804 students) found about +1.5 points, not significant. Corrected 2026-12-21: this page
    first called it pre-registered, but it was registered in 2018, ten years after it began.
    We have this from its abstract only; NBER blocked the full text.
  - The user calls these programs "damage prevention". This run did not test that label.
- **2025 prices**, CPI-U adjusted, are as in the predecessor model.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `attainment_cost_model.py`

```python
"""Dollars per child per percentage point (pp) of added probability of a bachelor's degree (BA).

Hereditarian side: embryo selection on a polygenic score (PGS), priced as Herasight's fee, with and without the
cost of IVF. Environmental side: every intervention we could find with (a) a measured causal effect on BA
completion, (b) a measured effect on test scores only (BA imputed, labeled), or (c) a measured null on
cognition/achievement (parent-level enrichment: music, chess, brain training, paying for books, baby videos,
baby sign, bilingualism).

Metric. cost per treated child (USD 2025, CPI-U annual mean, FRED CPIAUCSL) / effect on P(BA) in pp.
Each row gets three values:
  optimistic  = low cost  / upper 95% bound of the effect
  central     = mid cost  / point estimate
  pessimistic = high cost / lower 95% bound of the effect (unbounded if that bound is <= 0)
Embryo-selection rows are Monte Carlo (20,000 draws, seed 20261218) over the inputs in EMBRYO, reporting the
5th / 50th / 95th percentiles of $/pp.

Embryo selection model (revised after review round 1, 2026-12-18).
  Embryos are transferred one at a time in descending PGS order until a live birth; each transfer of a euploid
  embryo gives a live birth with probability q, independent of the score. So the child born is the k-th ranked of
  N embryos with probability q (1-q)^(k-1) / (1 - (1-q)^N), and
    expected PGS gain of the child born (population-SD units)
      = sqrt(w) * g * sum_k q (1-q)^(k-1) E[Z_(k:N)] / (1 - (1-q)^N)
    w = within-family (segregation) share of PGS variance = (1 - r_m)/2, r_m = mate-pair PGS correlation
        (0 under random mating; 0.175 for the EA PGI, Okbay et al. 2022), so w in [0.41, 0.50]
    g = embryo-genotyping accuracy factor; E[Z_(k:N)] = expected k-th largest of N iid N(0,1).
  If all N fail (probability (1-q)^N) the couple starts a new batch, so expected batches = 1 / (1 - (1-q)^N) and
  expected transfers per birth = 1/q. Gain per birth is the same in every batch.
  gain in education liability (SD) = beta_w * expected PGS gain
    beta_w = within-family (sibling) effect of 1 population-SD of PGS on educational attainment, in SD:
      0.154  Herasight CogPGT, 4,642 UK Biobank sibling pairs (Wolfram et al., Herasight validation paper)
      0.193-0.222  EA4 PGI: sqrt(population R2 0.12-0.16) * direct/population ratio 0.556 (Okbay et al. 2022)
  dP(BA) = Phi(Phi^-1(p0) + gain) - p0   (liability-threshold; p0 = the child's baseline chance of a BA)
  Structural alternative (sensitivity): linear, dP = gain * sqrt(p0 (1 - p0)).
  Cost, couple already doing IVF: fee + PGT-A x batches (retrievals and transfers would happen anyway).
  Cost, fertile couple: fee + batches x (retrievals per batch x (IVF cycle + PGT-A)) + (1/q) x frozen transfer.
  Joint least-favorable scenario: every input at its least favorable bound, with and without a 0.64 portability
  factor for non-European ancestry (Herasight ABCD African American subset).

Imputing BA from test-score gains (rows marked "imputed"): pp of BA per 1 SD of test-score gain, range
3 (assumed; allows fade-out) / 5.3 (Project STAR: 0.9 pp BA from a 0.17 SD K-3 gain, Dynarski et al. 2013) /
10.4 (CNLSY observational 16 pp college attendance per SD x 0.65 BA-per-attendance ratio, Boston pre-K).
Attendance-only results (MTO) are converted to BA with the BA/attendance ratio 0.33 (STAR) to 0.65 (Boston).

All sources, page/table locations and quotes: runs/2026-12-18-attainment-cost-duel/ (citations.txt,
evidence-table.md, claims.md); local full texts in papers/attainment_duel/.
"""
import json
import math
import sys
from pathlib import Path

import numpy as np
from scipy import integrate, stats

HERE = Path(__file__).parent
SEED = 20261218

# CPI-U annual means, FRED CPIAUCSL (notebooks/us_public_data/fred/CPIAUCSL.csv); 2025 = 11-month mean
CPI = {1998: 163.008, 2000: 172.192, 2008: 215.254, 2009: 214.565, 2010: 218.076, 2012: 229.586, 2014: 236.715,
       2019: 255.653, 2020: 258.856, 2024: 313.698, 2025: 321.962}


def usd2025(x, year):
    return x * CPI[2025] / CPI[year]


def e_max_normal(n):
    """Expected maximum of n iid standard normals (exact numerical integral)."""
    if n == 1:
        return 0.0
    f = lambda x: x * n * stats.norm.pdf(x) * stats.norm.cdf(x) ** (n - 1)
    return integrate.quad(f, -10, 10)[0]


def d_pba(gain_sd, p0, form="liability"):
    if form == "liability":
        return stats.norm.cdf(stats.norm.ppf(p0) + gain_sd) - p0
    return gain_sd * math.sqrt(p0 * (1 - p0))


# ---------------------------------------------------------------- embryo selection
# (low, central, high); Monte Carlo draws triangular(low, central, high)
EMBRYO = {
    "beta_w": (0.154, 0.18, 0.222),          # SD of education per population-SD PGS, within family
    "g_accuracy": (0.90, 0.95, 1.00),        # embryo genotype/PGS accuracy factor (assumed)
    "w_within": (0.4125, 0.46, 0.50),        # within-family share of PGS variance, (1 - r_m)/2, r_m 0-0.175
    "q_birth": (0.45, 0.50, 0.65),           # live birth per euploid transfer (STAR trial: 50% ongoing preg.)
    "p0": (0.40, 0.60, 0.80),                # baseline P(BA) of a child of IVF-using parents (assumed)
    "fee": (25_000, 35_000, 50_000),         # Herasight fee, 2025-26 USD (MIT Tech Review 2025: "can reach $50,000";
                                             # secondary reports: $25k one batch, $50k several batches)
    "pgta": (0, 3_000, 5_000),               # biopsy + PGT-A per batch if not already part of the patient's IVF
    "ivf_cycle": (15_000, 20_000, 25_000),   # one retrieval incl. medication (ASRM/KFF/FertilityIQ ranges)
    "pgta_cycle": (3_000, 4_000, 6_000),     # PGT-A + biopsy per retrieval for a fertile couple
    "fet": (3_000, 4_500, 6_400),            # one frozen embryo transfer
}
# direction in which each input is least favorable to embryo selection (higher $/pp)
LEAST_FAVORABLE = {"beta_w": 0, "g_accuracy": 0, "w_within": 0, "q_birth": 0, "p0": 2, "fee": 2, "pgta": 2,
                   "ivf_cycle": 2, "pgta_cycle": 2, "fet": 2}
EMBRYO_SCENARIOS = [
    # key, label, euploid embryos N per batch, IVF retrievals per batch paid for selection (0 = already doing IVF)
    ("es_ivf3", "Embryo selection, couple already doing IVF (3 embryos)", 3, 0),
    ("es_ivf5", "Embryo selection, couple already doing IVF (5 embryos)", 5, 0),
    ("es_fertile3", "Embryo selection incl. IVF, fertile couple (1 cycle, 3 embryos)", 3, 1),
    ("es_fertile6", "Embryo selection incl. IVF, fertile couple (2 cycles, 6 embryos)", 6, 2),
]


def e_order_normal(k, n):
    """Expected k-th largest of n iid standard normals (k = 1 is the maximum)."""
    if n == 1:
        return 0.0
    c = math.factorial(n) / (math.factorial(k - 1) * math.factorial(n - k))
    f = lambda x: x * c * stats.norm.pdf(x) * stats.norm.sf(x) ** (k - 1) * stats.norm.cdf(x) ** (n - k)
    return integrate.quad(f, -10, 10)[0]


def e_born(n, q):
    """Expected standardized score of the child born under rank-ordered transfer with live-birth prob q."""
    q = np.asarray(q, dtype=float)
    num = sum(q * (1 - q) ** (k - 1) * e_order_normal(k, n) for k in range(1, n + 1))
    return num / (1 - (1 - q) ** n)


def tri(rng, lo, mid, hi, n):
    if lo == hi:
        return np.full(n, lo)
    return rng.triangular(lo, mid, hi, n)


def embryo_cost(p, n_emb, cycles):
    batches = 1 / (1 - (1 - p["q_birth"]) ** n_emb)
    if cycles == 0:
        return p["fee"] + batches * p["pgta"]
    return p["fee"] + batches * cycles * (p["ivf_cycle"] + p["pgta_cycle"]) + p["fet"] / p["q_birth"]


def embryo_gain(p, n_emb):
    return p["beta_w"] * p["g_accuracy"] * np.sqrt(p["w_within"]) * e_born(n_emb, p["q_birth"])


def embryo_point(n_embryos, cycles, form="liability", override=None, base="central", portability=1.0):
    p = {k: v[1] for k, v in EMBRYO.items()}
    if base == "least_favorable":
        p = {k: EMBRYO[k][LEAST_FAVORABLE[k]] for k in EMBRYO}
    if override:
        p.update(override)
    gain = float(embryo_gain(p, n_embryos)) * portability
    dp = 100 * d_pba(gain, p["p0"], form)
    return float(embryo_cost(p, n_embryos, cycles)), dp, gain


def embryo_mc(n_embryos, cycles, n=20_000, form="liability"):
    rng = np.random.default_rng(SEED)
    d = {k: tri(rng, *v, n) for k, v in EMBRYO.items()}
    gain = embryo_gain(d, n_embryos)
    if form == "liability":
        dp = 100 * (stats.norm.cdf(stats.norm.ppf(d["p0"]) + gain) - d["p0"])
    else:
        dp = 100 * gain * np.sqrt(d["p0"] * (1 - d["p0"]))
    cost = embryo_cost(d, n_embryos, cycles)
    cpp = cost / dp
    return {"cost": np.percentile(cost, [5, 50, 95]), "dp": np.percentile(dp, [5, 50, 95]),
            "cpp": np.percentile(cpp, [5, 50, 95]), "gain_sd": np.percentile(gain, [5, 50, 95])}


# ---------------------------------------------------------------- environmental interventions
# effect: ("ba", est_pp, se_pp)                       measured effect on BA, pp
#         ("attend", est_pp, se_pp)                   measured effect on college attendance -> BA via ratio
#         ("sd", est_sd, lo95_sd, hi95_sd)            measured test-score / cognitive effect -> BA via mapping
#         ("none",)                                   null with no usable interval
# cost: (low, mid, high, dollar_year) per treated child
# Notes on bases: MTO = ITT attendance effect per child assigned; cost = counseling $1,789 per family assigned
#   (2012$, CHK 2016) / 1.5-3 children per family (CHK assume 2). Saga = TOT effect per participant, pooled
#   studies 1-2 (0.282, SE 0.059 -> 95% CI 0.166-0.398), cost per participant. SAT coaching = Briggs (2009)
#   cross-study range of coaching effects (13-48 combined points, SD ~210), widened to 0.03-0.25 SD; not a CI.
BA_PER_SD = (3.0, 5.3, 10.4)
BA_PER_ATTEND = (0.33, 0.49, 0.65)

ENV = [
    # key, group, label, effect, cost, who, source
    ("fsag", "aid", "Need-based grant, $1,300/yr (Florida FSAG)", ("ba", 4.6, 2.0), (1_300, 2_600, 5_200, 2000),
     "low-income FAFSA filers near the cutoff", "Castleman & Long 2016"),
    ("kzoo", "aid", "Free college tuition (Kalamazoo Promise)", ("ba", 7.9, 5.2), (17_620, 17_620, 17_620, 2012),
     "all graduates of one urban district", "Bartik, Hershbein & Lachowska 2021"),
    ("abc", "early", "Full-time care and preschool, ages 0-5 (Abecedarian)", ("ba", 17.0, 6.8),
     (90_000, 92_570, 92_570, 2014), "poor Black families, N=101", "Campbell et al. 2012; Garcia et al. 2020"),
    ("bostonpk", "early", "One year of public pre-K (Boston)", ("ba", 3.5, 3.3), (6_500, 13_000, 13_000, 2020),
     "Boston lottery applicants", "Gray-Lobe, Pathak & Walters 2023"),
    ("star", "school", "Small classes, K-3 (Project STAR)", ("ba", 0.9, 0.8), (12_000, 12_000, 12_000, 2010),
     "Tennessee pupils", "Dynarski, Hyman & Schanzenbach 2013"),
    ("mto", "school", "Voucher + counseling to leave public housing (MTO) [imputed]", ("attend", 2.509, 1.143),
     (596, 895, 1_193, 2012), "public-housing families, kids <13", "Chetty, Hendren & Katz 2016"),
    ("saga", "school", "High-dosage math tutoring, 1 year (Saga) [imputed]", ("sd", 0.282, 0.166, 0.398),
     (3_200, 3_500, 4_800, 2019), "Chicago 9th-10th graders", "Guryan et al. 2023"),
    ("satprep", "school", "Commercial SAT coaching [imputed]", ("sd", 0.14, 0.03, 0.25), (800, 1_200, 2_000, 2009),
     "SAT takers", "Briggs 2009 (NACAC)"),
    ("music", "parent", "Music lessons", ("sd", 0.056, -0.069, 0.182), (2_000, 4_000, 8_000, 2025),
     "children, active-control RCTs", "Sala & Gobet 2020"),
    ("chess", "parent", "Chess instruction", ("sd", 0.01, -0.18, 0.19), (100, 300, 1_000, 2025),
     "English primary pupils, 100 schools", "Jerrim et al. 2017"),
    ("brain", "parent", "Working-memory / brain training", ("sd", 0.001, -0.107, 0.109), (300, 1_000, 1_500, 2025),
     "typically developing children", "Sala & Gobet 2020 (PBR)"),
    ("books", "parent", "Paying kids $2 per book read", ("sd", 0.012, -0.123, 0.147), (97, 97, 97, 2008),
     "Dallas 2nd graders", "Fryer 2011"),
    ("babyvideo", "parent", "Baby videos (Baby Einstein-type DVDs)", ("none",), (15, 30, 100, 2025),
     "12-18 month olds, N=72", "DeLoache et al. 2010"),
    ("babysign", "parent", "Baby sign language", ("none",), (0, 100, 300, 2025),
     "infants, N=40", "Kirk et al. 2013"),
    ("bilingual", "parent", "Raising a child bilingual", ("none",), (0, 5_000, 30_000, 2025),
     "children (executive function only)", "Gunnerud et al. 2020; Lehtonen et al. 2018"),
]


def env_row(r):
    key, group, label, eff, cost, who, src = r
    c_lo, c_mid, c_hi = (usd2025(x, cost[3]) for x in cost[:3])
    kind = eff[0]
    if kind == "ba":
        est, se = eff[1], eff[2]
        e_lo, e_mid, e_hi = est - 1.96 * se, est, est + 1.96 * se
    elif kind == "attend":
        est, se = eff[1], eff[2]
        e_lo = (est - 1.96 * se) * BA_PER_ATTEND[0]
        e_mid = est * BA_PER_ATTEND[1]
        e_hi = (est + 1.96 * se) * BA_PER_ATTEND[2]
    elif kind == "sd":
        est, lo, hi = eff[1], eff[2], eff[3]
        e_lo = lo * (BA_PER_SD[0] if lo > 0 else BA_PER_SD[2])
        e_mid = est * BA_PER_SD[1]
        e_hi = hi * BA_PER_SD[2]
    else:
        e_lo = e_mid = e_hi = float("nan")

    def cpp(c, e):
        if e != e:  # nan
            return float("nan")
        return c / e if e > 0 else float("inf")

    return dict(key=key, group=group, label=label, who=who, source=src, effect_kind=kind,
                ci_includes_zero=bool(e_lo <= 0) if e_lo == e_lo else None,
                cost_lo=c_lo, cost_mid=c_mid, cost_hi=c_hi, eff_lo=e_lo, eff_mid=e_mid, eff_hi=e_hi,
                cpp_opt=cpp(c_lo, e_hi), cpp_mid=cpp(c_mid, e_mid), cpp_pess=cpp(c_hi, e_lo))


def run():
    rows = []
    for key, label, n_emb, cycles in EMBRYO_SCENARIOS:
        mc = embryo_mc(n_emb, cycles)
        rows.append(dict(key=key, group="genes", label=label, who="children of IVF patients / fertile couples",
                         source="Wolfram et al. (Herasight) 2025; Okbay et al. 2022", effect_kind="ba_model",
                         ci_includes_zero=False,
                         cost_lo=mc["cost"][0], cost_mid=mc["cost"][1], cost_hi=mc["cost"][2],
                         eff_lo=mc["dp"][0], eff_mid=mc["dp"][1], eff_hi=mc["dp"][2],
                         cpp_opt=mc["cpp"][0], cpp_mid=mc["cpp"][1], cpp_pess=mc["cpp"][2]))
    rows += [env_row(r) for r in ENV]
    return rows


def sensitivity():
    """One-at-a-time sensitivity of the central $/pp, plus structural and joint least-favorable runs."""
    out = []
    for key, label, n_emb, cycles in EMBRYO_SCENARIOS:
        base_c, base_dp, _ = embryo_point(n_emb, cycles)
        base = base_c / base_dp
        for k, (lo, mid, hi) in EMBRYO.items():
            vals = []
            for v in (lo, hi):
                c, dp, _ = embryo_point(n_emb, cycles, override={k: v})
                vals.append(c / dp)
            out.append(dict(scenario=key, input=k, low=lo, high=hi, out_at_low=vals[0], out_at_high=vals[1],
                            central=base))
        for nn in (2, 10):
            c, dp, _ = embryo_point(nn, cycles)
            out.append(dict(scenario=key, input=f"n_embryos={nn}", low=nn, high=nn, out_at_low=c / dp,
                            out_at_high=c / dp, central=base))
        c, dp, _ = embryo_point(n_emb, cycles, form="linear")
        out.append(dict(scenario=key, input="structural: linear probability", low="", high="",
                        out_at_low=c / dp, out_at_high=c / dp, central=base))
        for port, lab in ((1.0, "joint least favorable"), (0.64, "joint least favorable + non-European (x0.64)")):
            c, dp, _ = embryo_point(n_emb, cycles, base="least_favorable", portability=port)
            out.append(dict(scenario=key, input=lab, low="", high="", out_at_low=c / dp, out_at_high=c / dp,
                            central=base))
    return out


if __name__ == "__main__":
    import pandas as pd
    rows = run()
    df = pd.DataFrame(rows)
    df.to_csv(HERE / "attainment_cost_per_point.csv", index=False, float_format="%.4g")
    pd.DataFrame(sensitivity()).to_csv(HERE / "attainment_cost_sensitivity.csv", index=False, float_format="%.4g")
    pd.set_option("display.width", 250)
    print(df[["label", "cost_mid", "eff_lo", "eff_mid", "eff_hi", "cpp_opt", "cpp_mid", "cpp_pess"]]
          .round(1).to_string())
    print(pd.DataFrame(sensitivity()).round(0).to_string())
```

### `pmc_filter_model.py`

```python
"""What can professional / upper-middle-class (PMC) parents buy that raises their child's chance of a bachelor's
degree, counting only studies that pass a strict quality filter? Effects in percentage points (pp) of P(degree),
prices in USD 2025 per child per pp.

Question and filter were fixed before the search (runs/2026-12-18-pmc-attainment-filter/task-card.md). A study
counts only if it passes all five gates:
  G1 design      randomized trial (incl. admission lotteries), regression discontinuity, or within-family design;
                 a meta-analysis only if it pools such designs and reports a publication-bias-adjusted estimate
  G2 credibility pre-registered (outcome matching the registration) OR independently replicated by another team
  G3 power       analysed N >= 500 children (or >= 30 clusters), effect reported with SE or 95% CI
  G4 persistence educational attainment, or a test given >= 2 years after the intervention ends (fade-out)
  G5 independence not evaluated by the program's developer or seller unless independently replicated
Applicability: A = estimated for advantaged children; B = general population; C = low-income only. Rows here are
A or B. C results (college grants, Abecedarian) are listed separately in the chart's footnote and never ranked
against PMC options.

Rows (effect, 95% CI, gate status):
  Passes all five
    Embryo selection, EA4 route. Within-family effect of the EA4 polygenic index on education,
      beta_w = sqrt(population R2 0.12-0.16) x direct/population ratio. Ratio 0.556 (SE 0.020; Okbay et al. 2022,
      sibling/trio GWAS) replicated by an independent within-sibship GWAS consortium: shrinkage of EA estimates
      47% (95% CI 41-52%), ratio 0.53 (Howe et al. 2022, 178k siblings). beta_w range 0.183 / 0.207 / 0.222.
      Gain of the child actually born, costs and Monte Carlo exactly as in attainment_cost_model.py (rank-ordered
      transfer until live birth, assortative-mating-adjusted within-family variance, liability-threshold mapping
      at a PMC baseline P(BA) 0.4-0.8). This is a modeled effect: no study has followed selected children to a
      degree. The EA4 route assumes a predictor of EA4 quality; Herasight sells its own predictor.
    Embryo selection, Herasight route (user-exempted from G2/G5: vendor-authored, not replicated): beta_w fixed at
      0.154, Herasight CogPGT on 4,642 UK Biobank sibling pairs.
    Winning a seat at an elite exam school (sharp RD; Dobbie & Fryer 2014, AEJ Applied, Figure 2): 4-year college
      graduation, Stuyvesant -1.6 pp (SE 2.1), Bronx Science -0.7 pp (SE 1.8). Replicated by an independent team
      (Abdulkadiroglu, Angrist & Pathak 2014, Econometrica: 4-year college attendance +1.3 pp, SE 2.6). Public,
      tuition-free, so there is nothing to price; the interval bounds what it could do.
    Breastfeeding promotion (PROBIT cluster RCT, 31 sites, registered NCT01561612 before the 16-year follow-up;
      Yang et al. 2018, PLoS Med, Table 2): global cognitive score at 16, +1.0 (95% CI -1.0, 3.1) on an IQ-like
      scale (SD 15). G5 graded pass at review round 1: the academic trial team sells nothing; the test vendor's
      employees supplied the outcome battery, not the intervention. No price (promotion programme).
    Selective schools, register / whole-cohort RDs with degree outcomes (scope extension, review round 4):
      Aberdeen 1950s cohort (Clark & Del Bono 2016, Table 1, 2SLS): degree men +16.2 pp (SE 5.08), women +3.32
      (4.09); self-reported at 45-51, 64% response. Finland (Kanninen et al. 2023, working paper, Table 4):
      university bachelor's by 35 +3.6 pp (1.6), polytechnic degree -1.1 (1.7), income n.s. Oslo merit reform
      (Dalla-Zuanna, Liu & Salvanes 2025, rule x cutoff IV): high-GPA students pulled into competitive schools,
      university completion -7.3 pp (12.9). Two independent positives and three independent nulls: each passes
      G2 by its own replication, so the selective-school evidence is mixed, not absent (Oslo is positive for
      crowded-out students; see below). Admission is earned by
      grades or tests and the schools are public, so nothing is priced.
    US school-entry age and class size (scope extension; re-graded to pass at review round 5, details below).
  Fails one or more gates (named on the chart)
    US school-entry age (scope extension): census RD (Dobkin & Ferreira 2010, Table 6A, California, reduced form of
      being assigned to start older): college degree 0.0000 (SE 0.0036); Florida NSC-linked births (Dhuey et al.
      2017, Table 5), September vs August, BA for the high-SES tercile +0.1 pp (1.3). Both fail G2 (no replicating
      result on the degree outcome). Re-graded at review round 5: the two are independent nulls on US degrees
      (Dhuey overall +1.1, SE 0.7, CI includes zero), so both pass G2 as replicated nulls and sit in panel A.
    Class size (re-graded round 5): Sweden P(BA) per extra pupil -0.005 (0.004) and Norway years of schooling
      -0.0077 (0.0079) are independent nulls, so both pass G2. Charted as Sweden's effect of one fewer pupil.
    Oslo also reports crowded-out compliers (lower-GPA students who lost a competitive seat under the reform): the
      effect of attending a competitive school on their university completion is +27.7 pp (13.1). The authors:
      "being crowded out from the competitive schools has a large and significant negative impact". So Oslo is
      positive for crowded-out, lower-SES students and null for the high-GPA, higher-SES students pulled in
      (corrected at review round 6; an earlier draft had this sign reversed).
    Starting school a year later (Fredriksson & Ockert 2005, IZA DP 1659, Table 7, Sweden 1960-69 cohorts,
      children of academic parents, IV on birth-month-assigned starting age): P(university degree >= 2 years)
      +2.58 pp (SE 0.40). G2 fails: Norway and the US find about zero. (Norway's null passes G2 against the US nulls; round 6.) The Norwegian test (Black, Devereux & Salvanes 2008/2011,
      Table 4) finds years of education +0.009 (SE 0.022) men, +0.038 (0.023) women, and -0.062 (0.028) for
      men with family fixed effects; the same Swedish table gives -2.68 pp (0.33) for academic-parent children born
      in the 1970s (authors: schooling not finished). The instrument moves relative age within a class; a
      parent's discretionary delay may differ. Priced as one extra year of 4-year-old center care, 2025:
      $12,165-12,555 national averages across Child Care Aware's three methods; $25,000 high-cost-metro bound
      (assumption). Excludes the child's year of later labour-market entry.
    Small classes K-3 (Project STAR; Dynarski, Hyman & Schanzenbach 2013): BA +0.9 pp (SE 0.8). G2: single
      trial, not pre-registered; re-analyses of the same data are not replications.
    Growth-mindset intervention: bias-corrected meta-analysis, PET d = 0.01 (95% CI -0.03, 0.05)
      (Macnamara & Burgoyne 2023, 63 studies). G4: outcomes within the school year. Yeager et al. 2019 (Nature,
      pre-registered) higher-achieving students: GPA +0.01 (95% CI -0.03, 0.06), developer-analysed.
    Chess lessons (Jerrim et al. 2017, pre-registered ISRCTN33648117, 100 schools): KS2 maths 0.001 SD (SE 0.077).
      G4: tested one year after lessons ended.
    Music lessons (Sala & Gobet 2020, active controls): g = 0.056 (95% CI -0.069, 0.182); randomized-only
      bias-adjusted -0.034 to 0.009. G4: mostly immediate post-tests.
    Working-memory training (Sala & Gobet 2020 PBR, active controls, far transfer): g = 0.032 (95% CI -0.073,
      0.138); selection-model -0.002. G4.
    Gifted / talented program (Bui, Craig & Imberman 2014, RD arm): 7th-grade math -0.037 SD (SE 0.074). G2, G4.
    Public Montessori pre-K (Lillard et al. 2025, PNAS, pre-registered lottery, N = 588): end-of-kindergarten
      reading g = 0.297 (raw 0.367, SE 0.152). G4: measured while about half still enrolled; effects smaller
      for families earning $75k+. Not priced.

Test-score effects are converted to pp of P(BA) with the imputation in attainment_cost_model.py (3 / 5.3 / 10.4 pp
per SD: the lower CI bound uses 10.4 if negative, else 3; the upper bound uses 10.4). That conversion leans in the
interventions' favour. IQ-scale scores are divided by 15 first.
Price columns: central = mid cost / point estimate, shown only when the 95% CI excludes zero; otherwise
best case = low cost / upper 95% bound ("even at the top of its interval"). Free programmes show no price.

Sources, page/table locations and verbatim quotes: runs/2026-12-18-pmc-attainment-filter/ (evidence-table.md,
excerpts.md, claims.md, citations.txt); full texts in papers/attainment_duel/.
"""
from pathlib import Path

import numpy as np
import pandas as pd

import attainment_cost_model as acm

HERE = Path(__file__).parent

BETA_EA4 = (0.183, 0.207, 0.222)
BETA_HERASIGHT = (0.154, 0.154, 0.154)

# key, group, label, gate note, applicability, effect, cost (lo, mid, hi, year) or None, source
ROWS = [
    ("exam_stuy", "pass", "Win a seat at Stuyvesant (elite exam school, NYC)", "passes all five", "B",
     ("ba", -1.6, 2.1), "free", "Dobbie & Fryer 2014"),
    ("exam_bxs", "pass", "Win a seat at Bronx Science (elite exam school)", "passes all five", "B",
     ("ba", -0.7, 1.8), "free", "Dobbie & Fryer 2014"),
    ("aberdeen_m", "pass", "Elite secondary school, Aberdeen 1950s cohort (men)", "passes all five", "B",
     ("ba", 16.2, 5.08), "free", "Clark & Del Bono 2016"),
    ("aberdeen_f", "pass", "Elite secondary school, Aberdeen 1950s cohort (women)", "passes all five", "B",
     ("ba", 3.32, 4.09), "free", "Clark & Del Bono 2016"),
    ("finland_sel", "pass", "Selective upper-secondary school, Finland", "passes all five", "B",
     ("ba", 3.6, 1.6), "free", "Kanninen, Kortelainen & Tervonen 2023"),
    ("oslo_sel", "pass", "Competitive high school, Oslo (high-GPA, higher-SES pulled in)", "passes all five", "B",
     ("ba", -7.3, 12.9), "free", "Dalla-Zuanna, Liu & Salvanes 2025"),
    ("classsize_se", "pass", "One fewer pupil per class, grades 4-6 (Sweden registers)", "passes all five", "B",
     ("ba", 0.5, 0.4), None, "Fredriksson, Oeckert & Oosterbeek 2013; Leuven & Lokken 2020"),
    ("entry_us", "pass", "Assigned to start school older (US census: CA)", "passes all five", "B",
     ("ba", 0.0, 0.36), None, "Dobkin & Ferreira 2010"),
    ("entry_fl_hi", "pass", "September vs August birth, Florida, high-SES tercile", "passes all five", "A",
     ("ba", 0.1, 1.3), None, "Dhuey, Figlio, Karbownik & Roth 2017"),
    ("redshirt", "fail", "Start school a year later (Sweden, academic parents)",
     "G2: Norway and US ~0", "A", ("ba", 2.58, 0.40), (12_165, 12_555, 25_000, 2025),
     "Fredriksson & Ockert 2005; Black et al. 2011"),
    ("star", "fail", "Small classes, K-3 (Project STAR)", "G2: one trial, not pre-registered", "B",
     ("ba", 0.9, 0.8), (12_000, 12_000, 12_000, 2010), "Dynarski et al. 2013"),
    ("mindset", "fail", "Growth-mindset lessons", "G4: no follow-up past the year", "B",
     ("sd", 0.01, -0.03, 0.05), (3, 5, 10, 2025), "Macnamara & Burgoyne 2023"),
    ("chess", "fail", "Chess lessons", "G4: tested 1 year after", "B",
     ("sd", 0.001, 0.001 - 1.96 * 0.077, 0.001 + 1.96 * 0.077), (100, 300, 1_000, 2025), "Jerrim et al. 2017"),
    ("music", "fail", "Music lessons", "G4: immediate post-tests", "B",
     ("sd", 0.056, -0.069, 0.182), (2_000, 4_000, 8_000, 2025), "Sala & Gobet 2020"),
    ("wm", "fail", "Working-memory / brain training", "G4: immediate post-tests", "B",
     ("sd", 0.032, -0.073, 0.138), (300, 1_000, 1_500, 2025), "Sala & Gobet 2020"),
    ("probit", "pass", "Breastfeeding promotion (IQ at 16)", "passes all five", "B",
     ("sd", 1.0 / 15, -1.0 / 15, 3.1 / 15), None, "Yang et al. 2018"),
    ("gifted", "fail", "Gifted and talented program", "G2, G4", "B",
     ("sd", -0.037, -0.037 - 1.96 * 0.074, -0.037 + 1.96 * 0.074), "free", "Bui, Craig & Imberman 2014"),
    ("montessori", "fail", "Public Montessori pre-K", "G4: end of kindergarten only", "B",
     ("sd", 0.297, 0.297 * (1 - 1.96 * 0.152 / 0.367), 0.297 * (1 + 1.96 * 0.152 / 0.367)), None,
     "Lillard et al. 2025"),
]

EMBRYO_ROWS = [  # key, label, embryos, retrievals
    ("es_ivf5", "couple already doing IVF, 5 embryos", 5, 0),
    ("es_ivf3", "couple already doing IVF, 3 embryos", 3, 0),
    ("es_fertile6", "fertile couple pays for IVF, 2 cycles / 6 embryos", 6, 2),
    ("es_fertile3", "fertile couple pays for IVF, 1 cycle / 3 embryos", 3, 1),
]


def embryo_rows(beta, route):
    old = acm.EMBRYO["beta_w"]
    acm.EMBRYO["beta_w"] = beta
    try:
        out = []
        for key, label, n_emb, cycles in EMBRYO_ROWS:
            mc = acm.embryo_mc(n_emb, cycles)
            out.append(dict(key=f"{key}_{route}", group="pass" if route == "ea4" else "exempt",
                            label=f"Embryo selection: {label}",
                            gate=("passes all five (modeled)" if route == "ea4"
                                  else "user-exempted vendor estimate (modeled)"),
                            applicability="B", source=("Okbay et al. 2022; Howe et al. 2022" if route == "ea4"
                                                       else "Wolfram et al. 2025 (Herasight)"),
                            eff_lo=mc["dp"][0], eff_mid=mc["dp"][1], eff_hi=mc["dp"][2],
                            ci_excludes_zero=True, imputed="modeled", cost_mid=mc["cost"][1],
                            price_kind="central", price=mc["cpp"][1], price_lo=mc["cpp"][0],
                            price_hi=mc["cpp"][2]))
        return out
    finally:
        acm.EMBRYO["beta_w"] = old


def effect_pp(eff):
    if eff[0] == "ba":
        est, se = eff[1], eff[2]
        return est - 1.96 * se, est, est + 1.96 * se
    est, lo, hi = eff[1], eff[2], eff[3]
    s_lo, s_mid, s_hi = acm.BA_PER_SD
    return lo * (s_lo if lo > 0 else s_hi), est * s_mid, hi * s_hi


def env_row(r):
    key, group, label, gate, appl, eff, cost, src = r
    lo, mid, hi = effect_pp(eff)
    d = dict(key=key, group=group, label=label, gate=gate, applicability=appl, source=src,
             eff_lo=lo, eff_mid=mid, eff_hi=hi, ci_excludes_zero=bool(lo > 0), imputed=eff[0] == "sd",
             cost_mid=np.nan, price_kind="", price=np.nan, price_lo=np.nan, price_hi=np.nan)
    if cost == "free":
        d["price_kind"] = "free"
        d["cost_mid"] = 0.0
    elif cost is None:
        d["price_kind"] = "not priced"
    else:
        c_lo, c_mid, c_hi = (acm.usd2025(x, cost[3]) for x in cost[:3])
        d["cost_mid"] = c_mid
        if lo > 0:
            d.update(price_kind="central", price=c_mid / mid, price_lo=c_lo / hi, price_hi=c_hi / lo)
        elif hi > 0:
            d.update(price_kind="best case", price=c_lo / hi)
        else:
            d.update(price_kind="no benefit in CI")
    return d


def run():
    rows = embryo_rows(BETA_EA4, "ea4") + embryo_rows(BETA_HERASIGHT, "herasight")
    rows += [env_row(r) for r in ROWS]
    return pd.DataFrame(rows)


if __name__ == "__main__":
    df = run()
    df.to_csv(HERE / "pmc_filter_results.csv", index=False, float_format="%.4g")
    pd.set_option("display.width", 250)
    print(df[["key", "group", "eff_lo", "eff_mid", "eff_hi", "price_kind", "price", "price_lo", "price_hi"]]
          .round(2).to_string())
```

### `test_pmc_filter_model.py`

```python
"""Tests for pmc_filter_model.py: conversions, price rules, embryo routes and state restoration."""
import math

import attainment_cost_model as acm
import pmc_filter_model as m


def test_ba_interval_symmetric():
    lo, mid, hi = m.effect_pp(("ba", 2.58, 0.40))
    assert math.isclose(mid, 2.58) and math.isclose(hi - mid, mid - lo) and math.isclose(hi - mid, 0.784)


def test_sd_conversion_generous_bounds():
    lo, mid, hi = m.effect_pp(("sd", 0.1, -0.1, 0.3))
    assert math.isclose(lo, -0.1 * acm.BA_PER_SD[2])   # negative bound scaled by the largest factor
    assert math.isclose(mid, 0.1 * acm.BA_PER_SD[1])
    assert math.isclose(hi, 0.3 * acm.BA_PER_SD[2])


def test_price_rules():
    df = m.run().set_index("key")
    r = df.loc["redshirt"]
    assert r.price_kind == "central" and math.isclose(r.price, 12_555 / 2.58, rel_tol=1e-9)
    assert df.loc["exam_stuy", "price_kind"] == "free"
    assert df.loc["chess", "price_kind"] == "best case"          # CI includes zero
    assert df.loc["probit", "price_kind"] == "not priced"


def test_embryo_routes_and_restore():
    before = acm.EMBRYO["beta_w"]
    df = m.run().set_index("key")
    assert acm.EMBRYO["beta_w"] == before
    for s in ("es_ivf5", "es_ivf3", "es_fertile6", "es_fertile3"):
        assert df.loc[f"{s}_ea4", "eff_mid"] > df.loc[f"{s}_herasight", "eff_mid"]
        assert df.loc[f"{s}_ea4", "price"] < df.loc[f"{s}_herasight", "price"]


def test_limiting_case_zero_beta():
    old = acm.EMBRYO["beta_w"]
    try:
        rows = m.embryo_rows((0.0, 0.0, 0.0), "ea4")
    finally:
        acm.EMBRYO["beta_w"] = old
    assert all(abs(r["eff_mid"]) < 1e-12 for r in rows)
```

### `pmc_filter_chart.py`

```python
"""Chart: effect on a child's chance of a bachelor's degree, for interventions open to professional /
upper-middle-class parents, counting only studies that pass a five-gate quality filter. Reads pmc_filter_results.csv
written by pmc_filter_model.py (run that first); method, sources and the filter are in that script's docstring and in
CAVEATS_pmc_filter.md.

Forest plot: dot = point estimate (embryo rows: Monte Carlo median), line = 95% CI (embryo rows: 5th-95th
percentile). Solid dot = interval excludes zero; hollow = includes zero. Test-score and IQ effects are converted to
degree points (imputed, generous to the intervention). Right column: price per point where the interval excludes
zero; "free" for public programs; otherwise "no detectable effect".

Writes ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/pmc_attainment_filter.png and the watermarked
~/Desktop/Recent Projects/Substack Notes/pmc_attainment_filter_wm.png.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
XMIN, XMAX = -10, 26

GROUPS = [
    ("A  Passes all five quality gates", [
        ("es_ivf5_ea4", "Embryo selection, IVF couple, 5 embryos", "modeled, sibling GWAS", pb.RED),
        ("es_ivf3_ea4", "Embryo selection, IVF couple, 3 embryos", "modeled, sibling GWAS", pb.RED),
        ("es_fertile6_ea4", "Embryo selection + IVF, 2 cycles, 6 embryos", "modeled, sibling GWAS", pb.RED),
        ("es_fertile3_ea4", "Embryo selection + IVF, 1 cycle, 3 embryos", "modeled, sibling GWAS", pb.RED),
        ("exam_stuy", "Win a seat at Stuyvesant (elite exam school)", "measured degrees", pb.NAVY),
        ("exam_bxs", "Win a seat at Bronx Science (elite exam school)", "measured degrees", pb.NAVY),
        ("aberdeen_m", "Elite school, Aberdeen 1950s (men)", "measured degrees", pb.NAVY),
        ("aberdeen_f", "Elite school, Aberdeen 1950s (women)", "measured degrees", pb.NAVY),
        ("finland_sel", "Selective high school, Finland", "measured degrees", pb.NAVY),
        ("oslo_sel", "Competitive high school, Oslo (high GPA)", "measured degrees", pb.NAVY),
        ("entry_us", "Start school older (US census RD)", "measured degrees", pb.NAVY),
        ("entry_fl_hi", "Start school older (Florida, high SES)", "measured degrees", pb.NAVY),
        ("classsize_se", "One fewer pupil per class (Sweden)", "measured degrees", pb.NAVY),
        ("probit", "Breastfeeding promotion (IQ at 16)", "16-year follow-up", pb.NAVY),
    ]),
    ("B  Fails at least one gate (named)", [
        ("redshirt", "Start school a year later (Sweden)", "G2: Norway, US ~0", pb.GRAYS[2]),
        ("star", "Small classes, K-3 (Project STAR)", "G2: one trial", pb.GRAYS[2]),
        ("montessori", "Public Montessori pre-K", "G4: end of K only", pb.GRAYS[1]),
        ("music", "Music lessons", "G4: no follow-up", pb.GRAYS[1]),
        ("wm", "Brain / working-memory training", "G4: no follow-up", pb.GRAYS[1]),
        ("chess", "Chess lessons", "G4: 1-yr follow-up", pb.GRAYS[1]),
        ("mindset", "Growth-mindset lessons", "G4: same school year", pb.GRAYS[1]),
        ("gifted", "Gifted and talented program", "G2, G4", pb.GRAYS[1]),
    ]),
]
IMPUTED_NOTE = {"montessori", "probit", "music", "wm", "chess", "mindset", "gifted"}


def k(x):
    return f"${x / 1000:.0f}k" if x >= 10_000 else f"${x / 1000:.1f}k"


def price_text(r):
    if r.price_kind == "central":
        return f"{k(r.price)} a point"
    if r.price_kind == "free":
        return "free; no effect" if r.eff_lo <= 0 else "free"
    if r.ci_excludes_zero:
        return "not priced"
    return "none detected"


def main():
    pb.apply()
    df = pd.read_csv(HERE / "pmc_filter_results.csv").set_index("key")
    n_rows = sum(len(g[1]) for g in GROUPS)
    fig = plt.figure(figsize=(12, 10.4))
    ax = fig.add_axes([0.385, 0.245, 0.335, 0.57])
    y = 0
    yticks, ylabels = [], []
    for title, rows in GROUPS:
        y += 0.9
        ax.annotate(title, xy=(0, -y + 0.1), xycoords=("figure fraction", "data"), xytext=(0.03, -y + 0.1),
                    textcoords=("figure fraction", "data"), fontsize=10.5, fontweight="bold", color=pb.INK,
                    va="center")
        y += 0.75
        for key, label, tested, color in rows:
            r = df.loc[key]
            yy = -y
            solid = bool(r.ci_excludes_zero) and not str(r.gate).startswith("G4")
            ax.plot([max(r.eff_lo, XMIN), min(r.eff_hi, XMAX)], [yy, yy], color=color, lw=2.2,
                    solid_capstyle="butt", zorder=2)
            ax.scatter([r.eff_mid], [yy], s=58, zorder=3, color=color if solid else pb.SURFACE,
                       edgecolor=color, linewidths=1.8)
            star = "*" if key in IMPUTED_NOTE else ""
            ax.annotate(label + star, xy=(0, yy), xycoords=("figure fraction", "data"), xytext=(0.045, yy),
                        textcoords=("figure fraction", "data"), fontsize=9.6, color=pb.INK, va="center")
            ax.annotate(tested, xy=(0, yy), xycoords=("figure fraction", "data"), xytext=(0.738, yy),
                        textcoords=("figure fraction", "data"), fontsize=8.6, color=pb.INK2, va="center")
            ax.annotate(price_text(r), xy=(0, yy), xycoords=("figure fraction", "data"), xytext=(0.878, yy),
                        textcoords=("figure fraction", "data"), fontsize=9.4, color=pb.INK, va="center",
                        fontweight="bold" if r.price_kind == "central" else "normal")
            y += 1
    ax.set_ylim(-y + 0.3, 0.2)
    ax.set_xlim(XMIN, XMAX)
    ax.axvline(0, color=pb.INK2, lw=0.9, zorder=1)
    ax.set_yticks([])
    ax.set_xticks(range(-10, 27, 5))
    ax.set_xticklabels([f"{v:+d}" if v else "0" for v in range(-10, 27, 5)])
    ax.grid(axis="x", color=pb.GRID, lw=0.6)
    ax.grid(axis="y", visible=False)
    for s in ax.spines.values():
        s.set_visible(False)
    ax.set_xlabel("Change in chance of a bachelor's degree, percentage points (95% interval; embryo rows: 5-95% model range)", fontsize=9.6,
                  color=pb.INK2)
    top = 0.835
    fig.text(0.738, top, "Evidence", fontsize=9, color=pb.INK2, fontweight="bold")
    fig.text(0.878, top, "Price per point", fontsize=9, color=pb.INK2, fontweight="bold")

    fig.text(0.03, 0.955, "Under a strict study filter, embryo selection is the only thing PMC parents can buy "
             "that moves degree odds", fontsize=14.5, fontweight="bold", color=pb.INK)
    fig.text(0.03, 0.905,
             "Effect on a child's chance of a bachelor's degree. Counted only: randomized, lottery, discontinuity or "
             "sibling designs; pre-registered or\nindependently replicated; 500+ children; degrees or tests 2+ years "
             "later; not run by the seller. Embryo rows are modeled from sibling data (EA4 score).\nSelective schools are mixed: positive in Aberdeen, Finland and for lower-GPA Oslo students; null in NYC, Boston and for high-GPA Oslo students. Admission is earned, not bought.",
             fontsize=10, color=pb.INK2, va="top", linespacing=1.35)
    foot = (
        "Solid dot: interval excludes zero and the effect was measured 2+ years later. Hollow: otherwise. * Test-score or IQ effect converted to degree "
        "points at 3-10.4 points per SD (generous to the program).\n"
        "Embryo rows: Monte Carlo medians and 5-95% ranges (not confidence intervals), PMC baseline 40-80% chance of a degree. Herasight's "
        "own score (vendor study, exempted at the user's request)\ngives $15k-50k a point. Starting school later: "
        "+2.6 points for children of academic parents born in the 1960s, but -2.7 for the 1970s cohorts; priced as\n"
        "a year of preschool ($12.2-25k), excluding the year of earnings the child gives up.\n"
        "Low-income programs (different population, not ranked): Nebraska scholarship trial +8.1 points (SE 1.6, "
        "not pre-registered); large Wisconsin\ngrant trial about +1.5, not significant (abstract only); "
        "Florida grant discontinuity +4.6 (SE 2.0). Grant aid passes as two independent positives, so it is mixed like selective schools; Abecedarian +17\n(101 children, not replicated). Paying kids per book read (Dallas): no effect, tested the same year.\n"
        "Sources: Okbay 2022; Howe 2022; Dobbie & Fryer 2014; Abdulkadiroglu, Angrist & Pathak 2014; Fredriksson & "
        "Ockert 2005; Black, Devereux & Salvanes 2011; Dynarski 2013;\nLillard 2025; Yang 2018; Sala & Gobet "
        "2020 (x2); Jerrim 2017; Macnamara & Burgoyne 2023; Bui, Craig & Imberman 2014; Angrist, Autor & Pallais "
        "2022; Carlson 2019;\nCastleman & Long 2016; Campbell 2012; Fryer 2011; Clark & Del Bono 2016; Kanninen et al. 2023 (working paper); "
        "Dalla-Zuanna, Liu & Salvanes 2025;\nDobkin & Ferreira 2010; Dhuey et al. 2017; Fredriksson, Oeckert & Oosterbeek 2013; Leuven & Lokken 2020.\nOslo row is high-GPA students pulled in (runs to -33, clipped); "
        "for lower-GPA students who lost a seat, attending raised completion +28 (SE 13). Selective-school admission is by grades or test, at public schools.")
    fig.text(0.03, 0.160, foot, fontsize=7.6, color=pb.MUTED, va="top", linespacing=1.35)

    out = NOTES / "Unwatermarked graphs" / "pmc_attainment_filter.png"
    wm = NOTES / "pmc_attainment_filter_wm.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm)


if __name__ == "__main__":
    main()
```
