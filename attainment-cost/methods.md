# What a point of college-degree odds costs: embryo selection vs schooling, aid and enrichment

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-18.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/attainment-cost/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `test_attainment_cost_model.py`

```text
Verification and limiting cases for model.py. Run: uv run --with pandas,scipy,numpy,pytest pytest -q test_attainment_cost_model.py
```

### `attainment_cost_chart.py`

```text
Chart: dollars per child per percentage point of added chance of a bachelor's degree, embryo selection vs
environmental interventions. Reads attainment_cost_per_point.csv written by attainment_cost_model.py (run that
first); the method, sources and assumptions are in that script's docstring and in CAVEATS.md.

Each row: dot = central estimate (embryo rows: Monte Carlo median; other rows: mid cost / point estimate of the
effect). Line = optimistic to pessimistic (embryo rows: 5th-95th percentile of the Monte Carlo; other rows: low
cost / top of the effect's 95% CI to high cost / bottom of the CI). An arrow to the right edge means the bottom of
the 95% CI is zero or below, so the cost per point is unbounded; those rows get a hollow dot. Every row with an
interval is drawn the same way. Rows with no interval on cognition or achievement (baby videos, baby sign,
bilingualism) are labeled, not priced.

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/attainment_cost_per_point.png
and the watermarked copy to ~/Desktop/Recent Projects/Substack Notes/attainment_cost_per_point_wm.png.
```

## Results

### `attainment_cost_per_point.csv`

| key | group | label | who | source | effect_kind | ci_includes_zero | cost_lo | cost_mid | cost_hi | eff_lo | eff_mid | eff_hi | cpp_opt | cpp_mid | cpp_pess |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| es_ivf3 | genes | Embryo selection, couple already doing IVF (3 embryos) | children of IVF patients / fertile couples | Wolfram et al. (Herasight) 2025; Okbay et al. 2022 | ba_model | False | 31290.000 | 39330.000 | 48790.000 | 1.375 | 1.742 | 2.207 | 16240.000 | 22580.000 | 31200.000 |
| es_ivf5 | genes | Embryo selection, couple already doing IVF (5 embryos) | children of IVF patients / fertile couples | Wolfram et al. (Herasight) 2025; Okbay et al. 2022 | ba_model | False | 31070.000 | 39070.000 | 48500.000 | 2.473 | 3.107 | 3.829 | 9230 | 12610.000 | 17240.000 |
| es_fertile3 | genes | Embryo selection incl. IVF, fertile couple (1 cycle, 3 embryos) | children of IVF patients / fertile couples | Wolfram et al. (Herasight) 2025; Okbay et al. 2022 | ba_model | False | 63060.000 | 72360.000 | 82690.000 | 1.375 | 1.742 | 2.207 | 30880.000 | 41540.000 | 55450.000 |
| es_fertile6 | genes | Embryo selection incl. IVF, fertile couple (2 cycles, 6 embryos) | children of IVF patients / fertile couples | Wolfram et al. (Herasight) 2025; Okbay et al. 2022 | ba_model | False | 83540.000 | 94520.000 | 106100.000 | 2.914 | 3.645 | 4.446 | 20350.000 | 25970.000 | 33540.000 |
| fsag | aid | Need-based grant, $1,300/yr (Florida FSAG) | low-income FAFSA filers near the cutoff | Castleman & Long 2016 | ba | False | 2431 | 4861 | 9723 | 0.680 | 4.600 | 8.520 | 285.300 | 1057 | 14300.000 |
| kzoo | aid | Free college tuition (Kalamazoo Promise) | all graduates of one urban district | Bartik, Hershbein & Lachowska 2021 | ba | True | 24710.000 | 24710.000 | 24710.000 | -2.292 | 7.900 | 18.090 | 1366 | 3128 | inf |
| abc | early | Full-time care and preschool, ages 0-5 (Abecedarian) | poor Black families, N=101 | Campbell et al. 2012; Garcia et al. 2020 | ba | False | 122400.000 | 125900.000 | 125900.000 | 3.672 | 17 | 30.330 | 4036 | 7406 | 34290.000 |
| bostonpk | early | One year of public pre-K (Boston) | Boston lottery applicants | Gray-Lobe, Pathak & Walters 2023 | ba | True | 8085 | 16170.000 | 16170.000 | -2.968 | 3.500 | 9.968 | 811.100 | 4620 | inf |
| star | school | Small classes, K-3 (Project STAR) | Tennessee pupils | Dynarski, Hyman & Schanzenbach 2013 | ba | True | 17720.000 | 17720.000 | 17720.000 | -0.668 | 0.900 | 2.468 | 7178 | 19690.000 | inf |
| mto | school | Voucher + counseling to leave public housing (MTO) [imputed] | public-housing families, kids <13 | Chetty, Hendren & Katz 2016 | attend | False | 835.800 | 1255 | 1673 | 0.089 | 1.229 | 3.087 | 270.700 | 1021 | 18870.000 |
| saga | school | High-dosage math tutoring, 1 year (Saga) [imputed] | Chicago 9th-10th graders | Guryan et al. 2023 | sd | False | 4030 | 4408 | 6045 | 0.498 | 1.495 | 4.139 | 973.600 | 2949 | 12140.000 |
| satprep | school | Commercial SAT coaching [imputed] | SAT takers | Briggs 2009 (NACAC) | sd | False | 1200 | 1801 | 3001 | 0.090 | 0.742 | 2.600 | 461.700 | 2427 | 33350.000 |
| music | parent | Music lessons | children, active-control RCTs | Sala & Gobet 2020 | sd | True | 2000 | 4000 | 8000 | -0.718 | 0.297 | 1.893 | 1057 | 13480.000 | inf |
| chess | parent | Chess instruction | English primary pupils, 100 schools | Jerrim et al. 2017 | sd | True | 100 | 300 | 1000 | -1.872 | 0.053 | 1.976 | 50.610 | 5660 | inf |
| brain | parent | Working-memory / brain training | typically developing children | Sala & Gobet 2020 (PBR) | sd | True | 300 | 1000 | 1500 | -1.113 | 0.005 | 1.134 | 264.600 | 188700.000 | inf |
| books | parent | Paying kids $2 per book read | Dallas 2nd graders | Fryer 2011 | sd | True | 145.100 | 145.100 | 145.100 | -1.279 | 0.064 | 1.529 | 94.900 | 2281 | inf |
| babyvideo | parent | Baby videos (Baby Einstein-type DVDs) | 12-18 month olds, N=72 | DeLoache et al. 2010 | none |  | 15 | 30 | 100 |  |  |  |  |  |  |
| babysign | parent | Baby sign language | infants, N=40 | Kirk et al. 2013 | none |  | 0 | 100 | 300 |  |  |  |  |  |  |
| bilingual | parent | Raising a child bilingual | children (executive function only) | Gunnerud et al. 2020; Lehtonen et al. 2018 | none |  | 0 | 5000 | 3e+04 |  |  |  |  |  |  |

### `attainment_cost_sensitivity.csv`

| scenario | input | low | high | out_at_low | out_at_high | central |
|---|---|---|---|---|---|---|
| es_ivf3 | beta_w | 0.154 | 0.222 | 27770.000 | 19310.000 | 23780.000 |
| es_ivf3 | g_accuracy | 0.900 | 1.000 | 25090.000 | 22600.000 | 23780.000 |
| es_ivf3 | w_within | 0.412 | 0.500 | 25100.000 | 22810.000 | 23780.000 |
| es_ivf3 | q_birth | 0.450 | 0.650 | 27170.000 | 17010.000 | 23780.000 |
| es_ivf3 | p0 | 0.400 | 0.800 | 23530.000 | 33220.000 | 23780.000 |
| es_ivf3 | fee | 25000 | 50000 | 17590.000 | 33060.000 | 23780.000 |
| es_ivf3 | pgta | 0 | 5000 | 21660.000 | 25190.000 | 23780.000 |
| es_ivf3 | ivf_cycle | 15000 | 25000 | 23780.000 | 23780.000 | 23780.000 |
| es_ivf3 | pgta_cycle | 3000 | 6000 | 23780.000 | 23780.000 | 23780.000 |
| es_ivf3 | fet | 3000 | 6400 | 23780.000 | 23780.000 | 23780.000 |
| es_ivf3 | n_embryos=2 | 2 | 2 | 46410.000 | 46410.000 | 23780.000 |
| es_ivf3 | n_embryos=10 | 10 | 10 | 7724 | 7724 | 23780.000 |
| es_ivf3 | structural: linear probability |  |  | 18650.000 | 18650.000 | 23780.000 |
| es_ivf3 | joint least favorable |  |  | 71370.000 | 71370.000 | 23780.000 |
| es_ivf3 | joint least favorable + non-European (x0.64) |  |  | 111000.000 | 111000.000 | 23780.000 |
| es_ivf5 | beta_w | 0.154 | 0.222 | 15230.000 | 10610.000 | 13050.000 |
| es_ivf5 | g_accuracy | 0.900 | 1.000 | 13770.000 | 12400.000 | 13050.000 |
| es_ivf5 | w_within | 0.412 | 0.500 | 13770.000 | 12520.000 | 13050.000 |
| es_ivf5 | q_birth | 0.450 | 0.650 | 14560.000 | 10150.000 | 13050.000 |
| es_ivf5 | p0 | 0.400 | 0.800 | 12800.000 | 18410.000 | 13050.000 |
| es_ivf5 | fee | 25000 | 50000 | 9624 | 18190.000 | 13050.000 |
| es_ivf5 | pgta | 0 | 5000 | 11990.000 | 13760.000 | 13050.000 |
| es_ivf5 | ivf_cycle | 15000 | 25000 | 13050.000 | 13050.000 | 13050.000 |
| es_ivf5 | pgta_cycle | 3000 | 6000 | 13050.000 | 13050.000 | 13050.000 |
| es_ivf5 | fet | 3000 | 6400 | 13050.000 | 13050.000 | 13050.000 |
| es_ivf5 | n_embryos=2 | 2 | 2 | 46410.000 | 46410.000 | 13050.000 |
| es_ivf5 | n_embryos=10 | 10 | 10 | 7724 | 7724 | 13050.000 |
| es_ivf5 | structural: linear probability |  |  | 10180.000 | 10180.000 | 13050.000 |
| es_ivf5 | joint least favorable |  |  | 38400.000 | 38400.000 | 13050.000 |
| es_ivf5 | joint least favorable + non-European (x0.64) |  |  | 59510.000 | 59510.000 | 13050.000 |
| es_fertile3 | beta_w | 0.154 | 0.222 | 51620.000 | 35890.000 | 44200.000 |
| es_fertile3 | g_accuracy | 0.900 | 1.000 | 46640.000 | 42000.000 | 44200.000 |
| es_fertile3 | w_within | 0.412 | 0.500 | 46660.000 | 42410.000 | 44200.000 |
| es_fertile3 | q_birth | 0.450 | 0.650 | 51940.000 | 29890.000 | 44200.000 |
| es_fertile3 | p0 | 0.400 | 0.800 | 43730.000 | 61750.000 | 44200.000 |
| es_fertile3 | fee | 25000 | 50000 | 38010.000 | 53480.000 | 44200.000 |
| es_fertile3 | pgta | 0 | 5000 | 44200.000 | 44200.000 | 44200.000 |
| es_fertile3 | ivf_cycle | 15000 | 25000 | 40660.000 | 47740.000 | 44200.000 |
| es_fertile3 | pgta_cycle | 3000 | 6000 | 43490.000 | 45610.000 | 44200.000 |
| es_fertile3 | fet | 3000 | 6400 | 42340.000 | 46550.000 | 44200.000 |
| es_fertile3 | n_embryos=2 | 2 | 2 | 90450.000 | 90450.000 | 44200.000 |
| es_fertile3 | n_embryos=10 | 10 | 10 | 13830.000 | 13830.000 | 44200.000 |
| es_fertile3 | structural: linear probability |  |  | 34660.000 | 34660.000 | 44200.000 |
| es_fertile3 | joint least favorable |  |  | 129300.000 | 129300.000 | 44200.000 |
| es_fertile3 | joint least favorable + non-European (x0.64) |  |  | 201100.000 | 201100.000 | 44200.000 |
| es_fertile6 | beta_w | 0.154 | 0.222 | 31400.000 | 21900.000 | 26920.000 |
| es_fertile6 | g_accuracy | 0.900 | 1.000 | 28390.000 | 25590.000 | 26920.000 |
| es_fertile6 | w_within | 0.412 | 0.500 | 28410.000 | 25840.000 | 26920.000 |
| es_fertile6 | q_birth | 0.450 | 0.650 | 30180.000 | 21020.000 | 26920.000 |
| es_fertile6 | p0 | 0.400 | 0.800 | 26310.000 | 38140.000 | 26920.000 |
| es_fertile6 | fee | 25000 | 50000 | 24020.000 | 31270.000 | 26920.000 |
| es_fertile6 | pgta | 0 | 5000 | 26920.000 | 26920.000 | 26920.000 |
| es_fertile6 | ivf_cycle | 15000 | 25000 | 23970.000 | 29870.000 | 26920.000 |
| es_fertile6 | pgta_cycle | 3000 | 6000 | 26330.000 | 28100.000 | 26920.000 |
| es_fertile6 | fet | 3000 | 6400 | 26050.000 | 28020.000 | 26920.000 |
| es_fertile6 | n_embryos=2 | 2 | 2 | 128500.000 | 128500.000 | 26920.000 |
| es_fertile6 | n_embryos=10 | 10 | 10 | 18710.000 | 18710.000 | 26920.000 |
| es_fertile6 | structural: linear probability |  |  | 20960.000 | 20960.000 | 26920.000 |
| es_fertile6 | joint least favorable |  |  | 74750.000 | 74750.000 | 26920.000 |
| es_fertile6 | joint least favorable + non-European (x0.64) |  |  | 115700.000 | 115700.000 | 26920.000 |

_Every 1th row of 60 shown; full file: [attainment_cost_sensitivity.csv](attainment_cost_sensitivity.csv)._

## Notes and caveats

# Caveats: what a point of college-degree odds costs

- **The populations differ, and that drives much of the comparison.** Every program with a measured effect on
  degrees was tested on students whose odds of a degree were low (6–33% in the control groups): low-income
  Florida aid applicants, one urban district, Boston lottery applicants, 101 poor Black children (Abecedarian),
  public-housing families. Effects at that margin do not carry over to a child whose odds are already 60%, and
  most of these programs (need-based aid, housing vouchers, public pre-K) cannot be bought by a family for its own
  child. The embryo-selection effect is estimated in UK Biobank siblings of European ancestry and applies across
  the income range (Herasight reports no interaction with family income in ABCD), but its accuracy falls in other
  ancestries (about 64% of the correlation in African American children in ABCD).
- **Most environmental intervals include zero.** Only the Florida grant (4.6 points, SE 2.0), Abecedarian (17
  points, N = 101) and the housing voucher's college-going effect at ages 18–20 (2.5 points, SE 1.1) exclude zero.
  The voucher's effect is gone by age 21 (0.4 points, SE 1.5) and was never measured as degrees, so its degree
  effect may be zero. Kalamazoo (7.9, significant only at 13%), Boston pre-K (3.5, SE 3.3) and STAR (0.9, SE 0.8)
  cannot rule out zero.
- **The embryo-selection effect comes mostly from the company selling it.** The 0.154 SD within-family effect on
  education is from Herasight's own validation paper and has not been independently replicated. The upper end of
  the range (0.19–0.22) is a second, independent route: the EA4 polygenic index's population R² (12–16%) times
  its direct-to-population ratio (0.556), from Okbay et al. (2022). Both are within-family estimates, so they are
  not inflated by family environment, population structure or parental genetic nurture.
- **UK Biobank's education measure is coarse.** It maps qualifications to years (a degree counts as 20), so the
  effect on degree attainment is approximated by a liability-threshold model on that scale. A linear-probability
  version of the same effect gives a 22% lower cost per point (sensitivity table).
- **Herasight does not publish a price.** The fee range ($25,000–50,000) comes from press reports (MIT Technology
  Review, October 2025: pricing "can reach $50,000"; other reports: $25,000 for one batch, $50,000 for several
  batches over five years). IVF costs are typical US figures, not quotes. Embryos left over after the first child
  can go to later children, but they are the lower-ranked ones, so they add little selection gain; the model
  charges everything to one child.
- **The child born is often not the top-ranked embryo.** A euploid transfer gives a live birth only about half the
  time (STAR trial: 50% ongoing pregnancy per transfer), and couples move to the next-ranked embryo after a
  failure. With 3 embryos the expected gain is 43% of the top embryo's; with 5, 57%. An earlier draft
  assumed the top embryo was always born, which made embryo selection look 1.6–2.4 times cheaper per point.
- **Assortative mating shrinks the spread between embryos.** Parents who match on education also match on its
  polygenic score (mate-pair correlation 0.175 for the EA score, Okbay et al. 2022), which cuts the within-family
  share of score variance from 50% to about 41%. The model allows 41–50%.
- **Under the least favorable value of every input at once**, embryo selection costs $38,000 (5 embryos) to
  $129,000 (fertile couple, 3 embryos) per point, and $60,000–201,000 for non-European ancestry. On that
  setting it is more expensive per point than every environmental central estimate except brain training
  ($189,000, a near-zero effect), which falls inside the non-European range.
- **The embryo count is the biggest lever.** Women under 35 need about 15 mature eggs (roughly one retrieval) to
  bank 3 euploid embryos, and far more at 38+. Two embryos instead of three roughly doubles the cost per point;
  ten embryos cuts it by about two-thirds.
- **Dollars are not all real resources.** Tuition aid and Promise scholarships are mostly transfers to students
  who would have gone to college anyway; the cost per point here is the payer's cost, which is the metric agreed
  in the debate, not the social cost. Housing-voucher cost is the extra counseling cost relative to public housing
  ($1,789 per family assigned, divided by 1.5–3 children), not what a family would pay to move, and its degree
  effect is inferred from college-going at 18–20, which had vanished by age 21.
- **Saga's interval is the pooled effect on participants** (0.28 SD, SE 0.06, two RCTs); SAT coaching uses
  Briggs's (2009) cross-study range of coaching effects (widened to 0.03–0.25 SD), which is not a confidence
  interval.
- **Imputed rows are not measured degree effects.** Tutoring, SAT coaching and the home-enrichment rows convert a
  test-score effect into degree odds at 3–10 points per SD of test score: 5.3 from Project STAR (0.9 points of BA
  from a 0.17 SD early test gain), 10.4 from the observational CNLSY gradient (16 points of college-going per SD,
  times 0.65 degrees per entrant), and 3 as an assumed low end that allows fade-out. This is generous to these
  rows: it assumes the gains last.
- **Hollow dots are noise around zero.** Every row with an interval is drawn the same way; a hollow dot means
  the 95% interval includes zero, so its central cost per point is not a reliable number. For the home rows the
  point estimates are about zero (music g = 0.06 with active controls; chess 0.01; brain training 0.00; paying
  for books 0.01 SD), so a "cheap" hollow dot there (e.g. chess, books) reflects a tiny cost divided by a
  near-zero, possibly negative, effect. Baby videos, baby sign and
  bilingualism have no usable interval on cognition or achievement, so they are not priced.
- **Not included:** Head Start and charter or choice schools (no degree estimate on a comparable footing), teacher
  quality (no price for a better teacher), and donor-gamete selection (a different intervention). Selection on a
  composite of several scores, or on future predictors, could raise the genetic gain; this uses published
  validated effects only.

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

### `test_attainment_cost_model.py`

```python
"""Verification and limiting cases for model.py. Run: uv run --with pandas,scipy,numpy,pytest pytest -q test_attainment_cost_model.py"""
import math
import numpy as np
from scipy import stats
import attainment_cost_model as m


def test_emax_known_values():
    assert abs(m.e_max_normal(2) - 1 / math.sqrt(math.pi)) < 1e-6      # analytic: 1/sqrt(pi)
    assert m.e_max_normal(1) == 0.0
    assert abs(m.e_max_normal(5) - 1.16296) < 1e-4                      # tabulated order statistic
    assert abs(m.e_max_normal(10) - 1.53875) < 1e-4


def test_one_embryo_means_no_gain():
    c, dp, gain = m.embryo_point(1, 0)
    assert gain == 0 and abs(dp) < 1e-12


def test_order_statistics():
    for n in (2, 3, 5):
        assert abs(sum(m.e_order_normal(k, n) for k in range(1, n + 1))) < 1e-6   # ranks sum to n * mean = 0
        assert abs(m.e_order_normal(1, n) - m.e_max_normal(n)) < 1e-6
        assert abs(m.e_order_normal(n, n) + m.e_max_normal(n)) < 1e-6           # symmetry


def test_e_born_limits():
    assert abs(float(m.e_born(5, 1.0)) - m.e_max_normal(5)) < 1e-6              # every transfer succeeds
    assert abs(float(m.e_born(5, 1e-6))) < 1e-3                                  # ~random embryo
    assert abs(float(m.e_born(3, 0.5)) - (0.5 * 0.846284 - 0.125 * 0.846284) / 0.875) < 1e-4


def test_sequential_transfer_simulation():
    """Brute force: rank embryos, transfer in order, each succeeds with prob q; restart a batch if all fail."""
    rng = np.random.default_rng(7)
    n, q, fam = 3, 0.5, 200_000
    z = np.sort(rng.normal(size=(fam, n)), axis=1)[:, ::-1]
    born = np.full(fam, np.nan)
    batches = np.ones(fam)
    todo = np.ones(fam, bool)
    while todo.any():
        idx = np.where(todo)[0]
        zz = np.sort(rng.normal(size=(idx.size, n)), axis=1)[:, ::-1] if batches[idx[0]] > 1 else z[idx]
        succ = rng.random((idx.size, n)) < q
        first = np.where(succ.any(1), succ.argmax(1), -1)
        ok = first >= 0
        born[idx[ok]] = zz[ok, first[ok]]
        todo[idx[ok]] = False
        batches[idx[~ok]] += 1
    assert abs(born.mean() - float(m.e_born(n, q))) < 0.01
    assert abs(batches.mean() - 1 / (1 - (1 - q) ** n)) < 0.01


def test_zero_beta_means_no_gain():
    c, dp, gain = m.embryo_point(5, 0, override={"beta_w": 0.0})
    assert dp == 0


def test_liability_small_gain_matches_density():
    p0, g = 0.6, 1e-4
    assert abs(m.d_pba(g, p0) - stats.norm.pdf(stats.norm.ppf(p0)) * g) < 1e-8


def test_cpi_identity():
    assert m.usd2025(100, 2025) == 100
    assert m.usd2025(100, 2000) > 180


def test_null_rows_unbounded_pessimistic():
    rows = {r["key"]: r for r in m.run()}
    for k in ("music", "chess", "brain", "books", "kzoo", "bostonpk", "star"):
        assert rows[k]["cpp_pess"] == float("inf")
    assert rows["fsag"]["cpp_pess"] < float("inf")


def test_brute_force_embryo_simulation_matches_closed_form():
    """Second route: simulate parents' PGS, embryos = midparent + Mendelian segregation noise (var 1/2),
    pick the top PGS embryo, regress realized education liability on sibling PGS differences."""
    rng = np.random.default_rng(1)
    fam, n_emb, beta = 200_000, 5, 0.18
    mid = rng.normal(0, math.sqrt(0.5), fam)                           # midparent PGS (var 1/2)
    emb = mid[:, None] + rng.normal(0, math.sqrt(0.5), (fam, n_emb))   # embryo PGS (population var 1)
    gain_pgs = (emb.max(1) - emb[:, 0]).mean()                         # best vs a random embryo
    closed = math.sqrt(0.5) * m.e_max_normal(n_emb)
    assert abs(gain_pgs - closed) / closed < 0.01
    # realized liability: direct effect beta per PGS SD + everything else
    liab_best = beta * emb.max(1) + rng.normal(0, 1, fam)
    liab_rand = beta * emb[:, 0] + rng.normal(0, 1, fam)
    p0 = 0.6
    thr = np.quantile(liab_rand, 1 - p0)
    dp_sim = (liab_best > thr).mean() - (liab_rand > thr).mean()
    # closed form uses liability SD 1; simulated liability SD = sqrt(1 + beta^2) -> scale gain
    dp_closed = m.d_pba(beta * closed / math.sqrt(1 + beta ** 2), p0)
    assert abs(dp_sim - dp_closed) < 0.004
```

### `attainment_cost_chart.py`

```python
"""Chart: dollars per child per percentage point of added chance of a bachelor's degree, embryo selection vs
environmental interventions. Reads attainment_cost_per_point.csv written by attainment_cost_model.py (run that
first); the method, sources and assumptions are in that script's docstring and in CAVEATS.md.

Each row: dot = central estimate (embryo rows: Monte Carlo median; other rows: mid cost / point estimate of the
effect). Line = optimistic to pessimistic (embryo rows: 5th-95th percentile of the Monte Carlo; other rows: low
cost / top of the effect's 95% CI to high cost / bottom of the CI). An arrow to the right edge means the bottom of
the 95% CI is zero or below, so the cost per point is unbounded; those rows get a hollow dot. Every row with an
interval is drawn the same way. Rows with no interval on cognition or achievement (baby videos, baby sign,
bilingualism) are labeled, not priced.

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/attainment_cost_per_point.png
and the watermarked copy to ~/Desktop/Recent Projects/Substack Notes/attainment_cost_per_point_wm.png.
"""
import math
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import matplotlib.ticker as mt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
XMIN, XMAX = 30, 300_000

GROUPS = [
    ("genes", "Genes: choosing among IVF embryos by polygenic score (Herasight)", pb.RED),
    ("measured", "Programs whose effect on degrees was measured", pb.NAVY),
    ("imputed", "Degree effect inferred from college-going or test scores", pb.GRAYS[1]),
    ("parent", "What parents buy at home: effects on test scores indistinguishable from zero", pb.GRAYS[0]),
]
ROWS = {  # key -> (group, short label, tested on)
    "es_ivf5": ("genes", "Already doing IVF, 5 embryos", "UK Biobank siblings"),
    "es_ivf3": ("genes", "Already doing IVF, 3 embryos", "UK Biobank siblings"),
    "es_fertile6": ("genes", "Fertile couple pays for IVF, 2 cycles, 6 embryos", "UK Biobank siblings"),
    "es_fertile3": ("genes", "Fertile couple pays for IVF, 1 cycle, 3 embryos", "UK Biobank siblings"),
    "fsag": ("measured", "Need-based college grant ($1,300 a year)", "Low-income Florida students"),
    "kzoo": ("measured", "Free college tuition (Kalamazoo Promise)", "One urban school district"),
    "bostonpk": ("measured", "One year of public pre-K (Boston)", "Boston lottery applicants"),
    "abc": ("measured", "Full-time care and preschool, ages 0-5", "101 poor Black children"),
    "star": ("measured", "Small classes, K-3 (Project STAR)", "Tennessee pupils"),
    "mto": ("imputed", "Housing voucher to leave public housing", "Public-housing families"),
    "saga": ("imputed", "High-dosage math tutoring, 1 year", "Chicago 9th-10th graders"),
    "satprep": ("imputed", "Commercial SAT coaching", "SAT takers"),
    "books": ("parent", "Paying kids $2 per book read", "Dallas 2nd graders"),
    "chess": ("parent", "Chess lessons", "English primary schools"),
    "brain": ("parent", "Brain / working-memory training", "Meta-analysis, children"),
    "music": ("parent", "Music lessons", "Meta-analysis, children"),
    "babyvideo": ("parent", "Baby videos", "Toddlers, randomized"),
    "babysign": ("parent", "Baby sign language", "Infants, randomized"),
    "bilingual": ("parent", "Raising a child bilingual", "Meta-analysis, children"),
}
NOTE_NAN = {
    "babyvideo": "no words learned from the videos: nothing to price",
    "babysign": "no faster language development: nothing to price",
    "bilingual": "no reliable cognitive advantage: nothing to price",
}


def money(x):
    if x >= 1000:
        return f"${x / 1000:,.0f}k" if x >= 9500 else f"${x / 1000:,.1f}k"
    return f"${x:,.0f}"


def main():
    pb.apply()
    df = pd.read_csv(HERE / "attainment_cost_per_point.csv").set_index("key")
    fig = plt.figure(figsize=(10, 8.6), dpi=200)
    ax = fig.add_axes([0.335, 0.145, 0.47, 0.715])
    ax.set_xscale("log")
    ax.set_xlim(XMIN, XMAX)

    y, ticks = 0, []
    layout = []
    for gkey, gtitle, color in GROUPS:
        layout.append(("header", y, gtitle, color))
        y += 1
        for key, (g, label, who) in ROWS.items():
            if g == gkey:
                layout.append(("row", y, key, color))
                y += 1
        y += 0.45
    n = y
    ax.set_ylim(n - 0.2, -0.8)

    for kind, yy, a, color in layout:
        if kind == "header":
            ax.text(-0.69, yy, a, transform=ax.get_yaxis_transform(), ha="left", va="center",
                    fontsize=8.6, fontweight="bold", color=pb.INK)
            continue
        key = a
        r = df.loc[key]
        g, label, who = ROWS[key]
        ax.text(-0.67, yy, label, transform=ax.get_yaxis_transform(), ha="left", va="center", fontsize=7.6,
                color=pb.INK)
        ax.text(1.02, yy, who, transform=ax.get_yaxis_transform(), ha="left", va="center", fontsize=6.9,
                color=pb.INK2)
        if key in NOTE_NAN:
            ax.text(XMIN * 1.15, yy, NOTE_NAN[key], ha="left", va="center", fontsize=7, color=pb.MUTED,
                    style="italic")
            continue
        lo, mid, hi = r.cpp_opt, r.cpp_mid, r.cpp_pess
        unbounded = not math.isfinite(hi) or hi > XMAX
        right = XMAX if unbounded else hi
        ax.plot([lo, right], [yy, yy], color=color, lw=2.4 if g == "genes" else 1.8, solid_capstyle="butt",
                alpha=0.85)
        if unbounded:
            ax.annotate("", xy=(XMAX, yy), xytext=(XMAX * 0.72, yy),
                        arrowprops=dict(arrowstyle="-|>", color=color, lw=1.4))
        hollow = bool(r.ci_includes_zero)
        ax.plot([mid], [yy], "o", ms=6.2 if g == "genes" else 5.4, color=pb.SURFACE if hollow else color,
                mec=color if hollow else pb.SURFACE, mew=1.3 if hollow else 0.8, zorder=5)
        ax.text(mid, yy - 0.36, money(mid), ha="center", va="bottom", fontsize=7.2, fontweight="bold",
                color=pb.INK)

    ax.xaxis.set_major_locator(mt.FixedLocator([100, 1_000, 10_000, 100_000]))
    ax.xaxis.set_major_formatter(mt.FuncFormatter(lambda v, _: {100: "$100", 1_000: "$1,000", 10_000: "$10,000",
                                                                100_000: "$100,000"}.get(int(v), "")))
    ax.xaxis.set_minor_locator(mt.NullLocator())
    ax.set_yticks([])
    ax.tick_params(axis="x", labelsize=7.6, colors=pb.INK2, length=0, pad=4)
    ax.grid(axis="x", color=pb.GRID, lw=0.6)
    ax.grid(axis="y", visible=False)
    for s in ax.spines.values():
        s.set_visible(False)
    ax.set_xlabel("Cost per child for each 1-point rise in the chance of a bachelor's degree (2025 dollars, log scale)",
                  fontsize=7.6, color=pb.INK2, labelpad=6)
    ax.text(1.02, -0.62, "Tested on", transform=ax.get_yaxis_transform(), ha="left", va="center", fontsize=7,
            fontweight="bold", color=pb.INK2)
    ax.text(XMAX, -0.62, "arrow = 95% interval\nincludes zero effect ", ha="right", va="center", fontsize=6.4,
            color=pb.MUTED)

    fig.text(0.02, 0.955, "Embryo selection buys degree odds at \\$13,000–42,000 a point. Aid for poor students is "
             "cheaper; music and chess show no effect", fontsize=10.6, fontweight="bold", color=pb.INK, ha="left")
    fig.text(0.02, 0.918, "Cost per child for each 1-point rise in the chance of earning a bachelor's degree. Of the "
             "programs with measured degree effects, only a \\$1,300 college grant and\nAbecedarian day care, both for "
             "poor children, clearly exceed zero (hollow dot = 95% interval includes zero). Dot = central estimate, "
             "line = plausible range", fontsize=7.6, color=pb.INK2, ha="left", va="top", linespacing=1.45)
    foot = ("Embryo rows: within-family effect of the polygenic score on education 0.15–0.22 SD per SD (Herasight "
            "sibling validation; EA4, Okbay 2022); embryos transferred best-first until a birth (50% per transfer, "
            "45–65%),\nso the child born is not always the top-ranked embryo; embryo scores vary 41–50% as much as the "
            "population's; liability-threshold model at a 60% baseline chance of a degree (40–80%); Herasight fee "
            "\\$25–50k, IVF cycle \\$15–25k.\nProgram rows: published causal estimates (RCTs, lotteries, regression "
            "discontinuity, difference-in-differences). Housing vouchers: college-going at 18–20 times 0.33–0.65 "
            "degrees per entrant, counseling cost per child.\nTutoring, SAT coaching and home rows: test-score effect "
            "times 3–10 points of degree chance per SD. Arrow = bottom of the 95% interval is zero or less. Costs in "
            "2025 dollars (CPI-U). Sources and conversions: methods page.")
    fig.text(0.02, 0.012, foot, fontsize=5.7, color=pb.MUTED, ha="left", va="bottom", linespacing=1.5)

    out = NOTES / "Unwatermarked graphs" / "attainment_cost_per_point.png"
    wm = NOTES / "attainment_cost_per_point_wm.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm)


if __name__ == "__main__":
    main()
```
