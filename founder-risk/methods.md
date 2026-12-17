# What a VC-backed startup is worth to its founder: replicating and stress-testing Hall & Woodward (2010)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-17.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/founder-risk/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `hw_data.py`

```text
Hall & Woodward (2010, AER 100:1163-94) inputs, transcribed from the paper.

Table 2: joint distribution of venture lifetime (years) and the individual entrepreneur's exit value
(millions of 2006 dollars, pre-tax), percent probability by cell. The printed "All" row/column of the
second panel is a typesetting slip (it repeats the first panel's sums); the 99 cells themselves sum to ~100.
Figure 4: share of total exit value contributed by each exit-value bin.
Table 3 / Table 4: their published certainty equivalents (targets for replication).
```

### `model.py`

```text
Replication of Hall & Woodward (2010) founder dynamic program, plus counterfactuals.

Model (their eqs. 7-11): CRRA utility u(c) = c^(1-g)/(1-g), time preference = return on savings r = 5%.
A founder starts with liquid assets A0, is paid an after-tax venture salary w at the end of each year,
cannot borrow (c_t <= A_t), and faces hazard pi_t of exit at the end of year t. At exit she receives
after-tax cash X (drawn from the exit-value distribution for that lifetime) and then earns the safe
after-tax outside salary w* forever, so her value is U(W*(A)), W*(A) = A + w*/r, with
U(W) = (1+r)/r * u(r W / (1+r)). The certainty equivalent of the opportunity is W_0(A0) - W*(A0):
what a person on the outside salary with the same assets would pay to become this founder.

Exit distribution: H&W Table 2 (individual founder exit value x venture lifetime). Within each value bin
we put a log-uniform distribution (5 nodes); the open $1B+ bin is Pareto from $1B with mean TOP_MEAN.
TOP_MEAN is not published; it is the only free parameter and is calibrated so the risk-neutral
certainty equivalent equals H&W's $5.8M (Table 3, gamma=0, $300k). All other risk-averse cells of
Table 3 are then out-of-sample checks of the replication.

Counterfactual hooks (see scenarios.py): exit tax schedule (e.g. QSBS), equity pooling across founders,
outside salary, starting assets, lifetime stretch, and a pre-VC funnel stage.
```

### `calibrate.py`

```text
Calibrate the replication's free scale so risk-neutral CE = $5.8M, then compare to all of H&W Table 3.
```

### `test_model.py`

```text
Verification and limiting cases for model.py (run: uv run --with numpy,scipy,pytest pytest -q test_model.py).
```

### `scenarios.py`

```text
Counterfactuals on the replicated Hall & Woodward model. Writes results.csv and sensitivity.csv.

Every scenario is a certainty equivalent ($M): what a person on the safe outside job (with the same savings)
would pay to swap into the founder's position at the first VC round. Central gamma = 2 (H&W base); the
chart's whiskers span gamma = 1 to 3.
```

### `triangulate.py`

```text
Two routes to mean pre-tax, undiscounted exit cash per VC-backed founder.
```

### `founder_bands.py`

```text
Share of VC-backed founders ending in each exit-cash band (pre-tax, per individual founder).

H&W era: Hall & Woodward (2010) Table 2 marginal (hw_data.py), 2006 dollars. Within each published bin the
value is log-uniform (the 0-3 bin from $0.25M); the $1B+ bin is Pareto from $1B (all cuts here sit below it,
so its shape doesn't matter). Cuts at $1M, $5M, $10M fall inside published bins and rely on the log-uniform
assumption; $100M is a published bin edge, so the $100M+ share is exact from Table 2.

"Today's dollars": thresholds deflated by CPI-U 2006->2026 (x1.65), i.e. $10M today = $6.1M in 2006.
2020s-adjusted: every positive payout scaled by 0.4 (range 0.2-0.6), the midpoint of the top-down
triangulation in triangulate.py (2010s exit dollars per newly funded company x founder share), read in
today's dollars. The share getting nothing is held at 75%: the haircut lowers payout sizes, not the odds of
a zero (an assumption; the true 2020s zero share is not measured here).
Writes founder_bands.csv.
```

### `founder_risk_chart.py`

```text
Chart: what a VC-backed startup is worth to its founder, and what changes that (Hall & Woodward 2010 replication).

Panel A: the founder's payout lottery at the first VC round: share of founders by pre-tax exit-cash band in 2026
dollars (founder_bands.csv from founder_bands.py), from Hall & Woodward (2010) Table 2 (22,004 US VC-backed
companies first funded 1987-2008; 2006 dollars x1.65 CPI) and a 2020s-adjusted version with every payout scaled
by 0.4 (see founder_bands.py and triangulate.py). Annotation: share of all founder payout dollars going to the
$100M+ band (H&W distribution, model.py).

Panel B: certainty-equivalent value of founding (results.csv from scenarios.py): the lump sum a person on a
safe $300k/yr (pretax) job with the same savings would pay to swap into the founder's position at the first VC
round, after the below-market venture salary ($150k), 25% exit tax (2006 CA+federal; 2026 rows say otherwise),
5% discounting and no borrowing against the stake. Dot: CRRA risk aversion 2 (H&W's base case); whisker:
risk aversion 1 to 3. Scenario definitions and the model are in scenarios.py and model.py; caveats in
CAVEATS.md. Last step: house watermark (style 7), which also rebuilds the methods page.
```

### `trajectories.py`

```text
Ten-year net worth: stay in a $300k FAANG job vs try a VC-backed startup for 2 years, then go back if it fails.

All values real 2026 dollars, after tax. Monte Carlo (400k founders, seed 20261217) over Hall & Woodward (2010)
Table 2: individual founder exit cash x venture lifetime, 22,004 US VC-backed companies first funded 1987-2008.

Household (both paths): family of four in SF or NYC.
- Job: $300k pretax. 2026 federal + California income tax and payroll taxes leave ~$187k (37.5% average,
  ~48% marginal); after 401(k) and health-premium deductions the paycheck is ~$157k. Spending ~$182k
  (rent $85k, childcare/school for two kids $50k, everything else $47k). Net saving is ~$5k/yr, counting the
  401(k): the job builds almost nothing beyond the return on what you start with.
- Start: $200k of savings, invested at 5% real.

Stay: the job for 10 years.

Try: found a VC-backed startup at year 0 on a $150k salary (~$102k after tax), same spending, drawing down savings
(floored at zero: spending is cut, never borrowed).
- Fail (H&W exit value $0, 75%): you can tell within QUIT_YEARS (2) whether it has traction, so you quit at
  min(failure date, 2 years) and go back to the same job. This is the attempt's premise; in H&W's data many
  zero-value companies linger for years, so it assumes founders read the signal and walk away.
- Any positive outcome: stay until the exit date in Table 2, then take the job (or don't; it doesn't matter above
  $10M). Exit cash after 2026 federal + CA tax with QSBS (federal exclusion 0/50/75/100% at <3/3/4/5+ years held,
  $15M cap; CA taxes all of it). A company that has not exited by year 10 counts as $0 cash at year 10.
- Values: log-uniform within Table 2 bins (the 0-3 bin from $0.25M), $1B+ bin Pareto alpha 3 from $1B, times
  CPI-U 2006->2026 (1.65). Lifetimes uniform within bins; "10+" is 10 + exponential(mean 3).
- 2020s-adjusted: payouts x0.4 and lifetimes x1.75 (triangulate.py, CAVEATS.md).

Post-economic: $10M+, so 4% of it ($400k/yr, taxed as capital gains and dividends) beats the $300k salary.
Writes attempt_summary.csv and attempt_ccdf.csv.
```

### `convexity_chart.py`

```text
Chart: ten-year net worth, stay in a $300k FAANG job vs try a VC-backed startup for 2 years then go back.

Data: attempt_summary.csv and attempt_ccdf.csv from trajectories.py (Monte Carlo over Hall & Woodward 2010
Table 2; family of four in SF/NYC whose spending eats the job's take-home; failed founders quit at 2 years and
return to the job; exit cash after 2026 federal + California tax with QSBS; 2026 dollars). One panel: chance of
being worth at least $X after 10 years, log-log, for staying, trying (H&W era) and trying (2020s-adjusted:
payouts x0.4, exits 1.75x slower). Last step: house watermark (style 7), which rebuilds the methods page.
```

## Results

### `replication.csv`

| top_mean | k | gamma | outside_k | assets_m | hw | ours | diff |
|---|---|---|---|---|---|---|---|
| 1500.000 | 0.837 | 0 | 300 | 0.100 | 5.800 | 5.800 | 0.000 |
| 1500.000 | 0.837 | 0 | 300 | 1 | 5.800 | 5.800 | 0.000 |
| 1500.000 | 0.837 | 0 | 300 | 5 | 5.800 | 5.800 | 0.000 |
| 1500.000 | 0.837 | 0 | 300 | 20 | 5.800 | 5.800 | 0.000 |
| 1500.000 | 0.837 | 0 | 600 | 0.100 | 5.100 | 5.070 | -0.030 |
| 1500.000 | 0.837 | 0 | 600 | 1 | 5.100 | 5.070 | -0.030 |
| 1500.000 | 0.837 | 0 | 600 | 5 | 5.100 | 5.070 | -0.030 |
| 1500.000 | 0.837 | 0 | 600 | 20 | 5.100 | 5.070 | -0.030 |
| 1500.000 | 0.837 | 0 | 2000 | 0.100 | 2.300 | 1.890 | -0.410 |
| 1500.000 | 0.837 | 0 | 2000 | 1 | 2.300 | 1.890 | -0.410 |
| 1500.000 | 0.837 | 0 | 2000 | 5 | 2.300 | 1.890 | -0.410 |
| 1500.000 | 0.837 | 0 | 2000 | 20 | 2.300 | 1.890 | -0.410 |
| 1500.000 | 0.837 | 0.900 | 300 | 0.100 | 0.600 | 0.620 | 0.020 |
| 1500.000 | 0.837 | 0.900 | 300 | 1 | 0.900 | 0.870 | -0.030 |
| 1500.000 | 0.837 | 0.900 | 300 | 5 | 1.200 | 1.290 | 0.090 |
| 1500.000 | 0.837 | 0.900 | 300 | 20 | 1.800 | 2.090 | 0.290 |
| 1500.000 | 0.837 | 0.900 | 600 | 0.100 | -0.200 | -0.310 | -0.110 |
| 1500.000 | 0.837 | 0.900 | 600 | 1 | 0.300 | 0.280 | -0.020 |
| 1500.000 | 0.837 | 0.900 | 600 | 5 | 0.700 | 0.750 | 0.050 |
| 1500.000 | 0.837 | 0.900 | 600 | 20 | 1.200 | 1.450 | 0.250 |
| 1500.000 | 0.837 | 0.900 | 2000 | 0.100 | -5.800 | -6.420 | -0.620 |
| 1500.000 | 0.837 | 0.900 | 2000 | 1 | -4.000 | -4.490 | -0.490 |
| 1500.000 | 0.837 | 0.900 | 2000 | 5 | -2.100 | -2.440 | -0.340 |
| 1500.000 | 0.837 | 0.900 | 2000 | 20 | -1.600 | -1.500 | 0.100 |
| 1500.000 | 0.837 | 2 | 300 | 0.100 | -0.100 | -0.230 | -0.130 |
| 1500.000 | 0.837 | 2 | 300 | 1 | 0.200 | 0.090 | -0.110 |
| 1500.000 | 0.837 | 2 | 300 | 5 | 0.500 | 0.380 | -0.120 |
| 1500.000 | 0.837 | 2 | 300 | 20 | 1.100 | 1.000 | -0.100 |
| 1500.000 | 0.837 | 2 | 600 | 0.100 | -1.800 | -2.100 | -0.300 |
| 1500.000 | 0.837 | 2 | 600 | 1 | -0.600 | -0.850 | -0.250 |
| 1500.000 | 0.837 | 2 | 600 | 5 | -0.100 | -0.240 | -0.140 |
| 1500.000 | 0.837 | 2 | 600 | 20 | 0.500 | 0.330 | -0.170 |
| 1500.000 | 0.837 | 2 | 2000 | 0.100 | -13.900 | -14.620 | -0.720 |
| 1500.000 | 0.837 | 2 | 2000 | 1 | -8.900 | -10.090 | -1.190 |
| 1500.000 | 0.837 | 2 | 2000 | 5 | -3.700 | -4.670 | -0.970 |
| 1500.000 | 0.837 | 2 | 2000 | 20 | -2.200 | -2.750 | -0.550 |
| 3000.000 | 0.679 | 0 | 300 | 0.100 | 5.800 | 5.800 | 0.000 |
| 3000.000 | 0.679 | 0 | 300 | 1 | 5.800 | 5.800 | 0.000 |
| 3000.000 | 0.679 | 0 | 300 | 5 | 5.800 | 5.800 | 0.000 |
| 3000.000 | 0.679 | 0 | 300 | 20 | 5.800 | 5.800 | 0.000 |
| 3000.000 | 0.679 | 0 | 600 | 0.100 | 5.100 | 5.070 | -0.030 |
| 3000.000 | 0.679 | 0 | 600 | 1 | 5.100 | 5.070 | -0.030 |
| 3000.000 | 0.679 | 0 | 600 | 5 | 5.100 | 5.070 | -0.030 |
| 3000.000 | 0.679 | 0 | 600 | 20 | 5.100 | 5.070 | -0.030 |
| 3000.000 | 0.679 | 0 | 2000 | 0.100 | 2.300 | 1.890 | -0.410 |
| 3000.000 | 0.679 | 0 | 2000 | 1 | 2.300 | 1.890 | -0.410 |
| 3000.000 | 0.679 | 0 | 2000 | 5 | 2.300 | 1.890 | -0.410 |
| 3000.000 | 0.679 | 0 | 2000 | 20 | 2.300 | 1.890 | -0.410 |
| 3000.000 | 0.679 | 0.900 | 300 | 0.100 | 0.600 | 0.500 | -0.100 |
| 3000.000 | 0.679 | 0.900 | 300 | 1 | 0.900 | 0.730 | -0.170 |
| 3000.000 | 0.679 | 0.900 | 300 | 5 | 1.200 | 1.100 | -0.100 |
| 3000.000 | 0.679 | 0.900 | 300 | 20 | 1.800 | 1.780 | -0.020 |
| 3000.000 | 0.679 | 0.900 | 600 | 0.100 | -0.200 | -0.450 | -0.250 |
| 3000.000 | 0.679 | 0.900 | 600 | 1 | 0.300 | 0.110 | -0.190 |
| 3000.000 | 0.679 | 0.900 | 600 | 5 | 0.700 | 0.530 | -0.170 |
| 3000.000 | 0.679 | 0.900 | 600 | 20 | 1.200 | 1.130 | -0.070 |
| 3000.000 | 0.679 | 0.900 | 2000 | 0.100 | -5.800 | -6.620 | -0.820 |
| 3000.000 | 0.679 | 0.900 | 2000 | 1 | -4.000 | -4.720 | -0.720 |
| 3000.000 | 0.679 | 0.900 | 2000 | 5 | -2.100 | -2.730 | -0.630 |
| 3000.000 | 0.679 | 0.900 | 2000 | 20 | -1.600 | -1.860 | -0.260 |
| 3000.000 | 0.679 | 2 | 300 | 0.100 | -0.100 | -0.260 | -0.160 |
| 3000.000 | 0.679 | 2 | 300 | 1 | 0.200 | 0.060 | -0.140 |
| 3000.000 | 0.679 | 2 | 300 | 5 | 0.500 | 0.310 | -0.190 |
| 3000.000 | 0.679 | 2 | 300 | 20 | 1.100 | 0.860 | -0.240 |
| 3000.000 | 0.679 | 2 | 600 | 0.100 | -1.800 | -2.120 | -0.320 |
| 3000.000 | 0.679 | 2 | 600 | 1 | -0.600 | -0.890 | -0.290 |
| 3000.000 | 0.679 | 2 | 600 | 5 | -0.100 | -0.320 | -0.220 |
| 3000.000 | 0.679 | 2 | 600 | 20 | 0.500 | 0.170 | -0.330 |
| 3000.000 | 0.679 | 2 | 2000 | 0.100 | -13.900 | -14.640 | -0.740 |
| 3000.000 | 0.679 | 2 | 2000 | 1 | -8.900 | -10.130 | -1.230 |
| 3000.000 | 0.679 | 2 | 2000 | 5 | -3.700 | -4.780 | -1.080 |
| 3000.000 | 0.679 | 2 | 2000 | 20 | -2.200 | -2.950 | -0.750 |

_Every 1th row of 72 shown; full file: [replication.csv](replication.csv)._

### `results.csv`

| key | label | assets | ce_g1 | ce_g2 | ce_g3 | ce_rn |
|---|---|---|---|---|---|---|
| rn | Expected value (risk-neutral), $1M saved | 1000000.000 | 5.800 | 5.800 | 5.800 | 5.800 |
| base | H&W founder: $1M saved, $300k job | 1000000.000 | 0.731 | 0.091 | -0.112 | 5.800 |
| a100k | Same, only $100k saved | 100000.000 | 0.471 | -0.233 | -0.522 | 5.800 |
| a5m | Same, $5M saved first | 5000000.000 | 1.139 | 0.380 | 0.107 | 5.800 |
| job600 | Outside offer $600k, $1M saved | 1000000.000 | 0.106 | -0.848 | -1.380 | 5.075 |
| tax26 | 2026 exit taxes, no QSBS (37.1%) | 1000000.000 | 0.628 | 0.061 | -0.126 | 4.794 |
| qsbs | 2026 taxes with QSBS ($15M cap) | 1000000.000 | 0.753 | 0.110 | -0.101 | 5.193 |
| pool | Pool 20% of equity with 30 founders | 1000000.000 | 1.722 | 0.993 | 0.678 | 5.756 |
| pool_stress | Pool 20%, correlated cohort + 2-yr payout lag | 1000000.000 | 1.559 | 0.826 | 0.519 | 5.638 |
| pool_qsbs | Pool 20% + QSBS | 1000000.000 | 1.895 | 1.130 | 0.782 | 5.472 |
| slow | Exits take 1.75x as long (2020s pace) | 1000000.000 | 0.359 | -0.184 | -0.355 | 4.830 |
| haircut | Payouts 40% of H&W era (more funded cos per exit $) | 1000000.000 | 0.266 | -0.062 | -0.188 | 2.059 |
| modern | 2020s combined: slow exits, QSBS, $1M saved | 1000000.000 | 0.376 | -0.169 | -0.347 | 4.296 |
| prevc_q20 | Count the pre-VC year: 20% raise a VC round (illustrative) | 1000000.000 | -0.055 | -0.169 | -0.208 | 0.920 |
| prevc_q40 | Count the pre-VC year: 40% raise a VC round (illustrative) | 1000000.000 | 0.079 | -0.153 | -0.231 | 2.025 |

### `sensitivity.csv`

| input | low | high | out_low | out_high | base |
|---|---|---|---|---|---|
| gamma | 1 | 3 | 0.731 | -0.112 | 0.091 |
| assets $M | 0.100 | 5 | -0.233 | 0.380 | 0.091 |
| top-bin mean $M (recalibrated k) | 1500 | 3000 | 0.091 | 0.056 | 0.091 |
| exit tax | 0.371 | 0.000 | 0.061 | 0.140 | 0.091 |
| lifetime stretch | 1.000 | 1.750 | 0.091 | -0.184 | 0.091 |
| payout scale | 0.400 | 1.500 | -0.062 | 0.160 | 0.091 |
| venture salary $k pretax | 100 | 200 | -0.060 | 0.218 | 0.091 |
| pool share alpha (30 founders) | 0.100 | 0.300 | 0.598 | 1.329 | 0.091 |
| pool size (alpha .2) | 10 | 100 | 0.804 | 1.134 | 0.091 |

### `founder_bands.csv`

| model | Nothing | Under $1M | $1M–$5M | $5M–$10M | $10M–$100M | $100M or more | >=$1M | >=$5M | >=$10M | >=$100M |
|---|---|---|---|---|---|---|---|---|---|---|
| hw_2006usd | 0.749 | 0.035 | 0.053 | 0.038 | 0.102 | 0.023 | 0.215 | 0.162 | 0.125 | 0.023 |
| hw_today_usd | 0.749 | 0.023 | 0.041 | 0.034 | 0.115 | 0.038 | 0.228 | 0.187 | 0.153 | 0.038 |
| adj_0.6 | 0.749 | 0.036 | 0.053 | 0.038 | 0.101 | 0.023 | 0.215 | 0.162 | 0.124 | 0.023 |
| adj_0.4 | 0.749 | 0.046 | 0.065 | 0.039 | 0.086 | 0.016 | 0.205 | 0.140 | 0.101 | 0.016 |
| adj_0.2 | 0.749 | 0.064 | 0.086 | 0.034 | 0.059 | 0.008 | 0.187 | 0.101 | 0.067 | 0.008 |

### `attempt_summary.csv`

| model | fz | stay_job | median_attempt | p25 | p_ge_1m | p_ge_10m | p_ge_100m | p_below_stay | mean_attempt |
|---|---|---|---|---|---|---|---|---|---|
| hw | 0.303 | 641346 | 311632 | 311632 | 0.209 | 0.134 | 0.030 | 0.779 | 16044859 |
| adj | 0.310 | 641346 | 311632 | 170653 | 0.142 | 0.070 | 0.010 | 0.849 | 5216304 |
| hw_perfect | 0.000 | 641346 | 311632 | 311632 | 0.211 | 0.141 | 0.032 | 0.777 | 16983725 |
| adj_perfect | 0.000 | 641346 | 311632 | 311632 | 0.145 | 0.075 | 0.011 | 0.847 | 5889688 |
| hw_stay_always | 0.000 | 641346 | 204275 | 108137 | 0.211 | 0.141 | 0.032 | 0.778 | 16897963 |
| hw_quit3 | 0.296 | 641346 | 204275 | 204275 | 0.210 | 0.137 | 0.031 | 0.778 | 16097182 |
| hw_noisy | 0.495 | 641346 | 311632 | 204275 | 0.206 | 0.128 | 0.027 | 0.781 | 14809600 |
| hw_clean | 0.131 | 641346 | 311632 | 311632 | 0.209 | 0.138 | 0.031 | 0.779 | 16322247 |
| hw_v0 | 0.304 | 641346 | 311632 | 311632 | 0.186 | 0.124 | 0.029 | 0.804 | 15200208 |
| hw_h0 | 0.304 | 641346 | 311632 | 311632 | 0.209 | 0.136 | 0.030 | 0.778 | 16224395 |

### `attempt_ccdf.csv`

| net_worth | p_hw | p_adj | p_hw_perfect | p_adj_perfect |
|---|---|---|---|---|
| 10000 | 0.980 | 0.932 | 0.976 | 0.920 |
| 13308 | 0.980 | 0.932 | 0.976 | 0.920 |
| 17710 | 0.980 | 0.932 | 0.976 | 0.920 |
| 23567 | 0.980 | 0.932 | 0.976 | 0.920 |
| 31363 | 0.980 | 0.932 | 0.976 | 0.920 |
| 41737 | 0.980 | 0.932 | 0.976 | 0.920 |
| 55543 | 0.980 | 0.932 | 0.976 | 0.920 |
| 73915 | 0.980 | 0.932 | 0.976 | 0.920 |
| 98364 | 0.980 | 0.932 | 0.976 | 0.920 |
| 130900 | 0.980 | 0.932 | 0.976 | 0.920 |
| 174198 | 0.846 | 0.748 | 0.976 | 0.919 |
| 231819 | 0.810 | 0.724 | 0.976 | 0.918 |
| 308498 | 0.810 | 0.721 | 0.976 | 0.915 |
| 410541 | 0.290 | 0.197 | 0.290 | 0.198 |
| 546338 | 0.225 | 0.154 | 0.226 | 0.156 |
| 727052 | 0.218 | 0.148 | 0.220 | 0.151 |
| 967543 | 0.210 | 0.142 | 0.212 | 0.145 |
| 1287581 | 0.202 | 0.136 | 0.205 | 0.140 |
| 1713479 | 0.195 | 0.131 | 0.198 | 0.135 |
| 2280254 | 0.187 | 0.124 | 0.191 | 0.129 |
| 3034503 | 0.180 | 0.114 | 0.184 | 0.120 |
| 4038239 | 0.172 | 0.104 | 0.177 | 0.110 |
| 5373984 | 0.163 | 0.094 | 0.169 | 0.099 |
| 7151560 | 0.150 | 0.083 | 0.156 | 0.088 |
| 9517111 | 0.136 | 0.072 | 0.143 | 0.077 |
| 12665126 | 0.122 | 0.062 | 0.129 | 0.066 |
| 16854424 | 0.107 | 0.052 | 0.113 | 0.055 |
| 22429433 | 0.090 | 0.041 | 0.097 | 0.044 |
| 29848511 | 0.075 | 0.032 | 0.081 | 0.035 |
| 39721629 | 0.063 | 0.025 | 0.068 | 0.028 |
| 52860520 | 0.051 | 0.019 | 0.055 | 0.021 |
| 70345418 | 0.040 | 0.014 | 0.043 | 0.016 |
| 93613870 | 0.032 | 0.011 | 0.034 | 0.012 |
| 124578925 | 0.024 | 0.008 | 0.025 | 0.009 |
| 165786422 | 0.018 | 0.006 | 0.019 | 0.007 |
| 220624298 | 0.014 | 0.004 | 0.014 | 0.005 |
| 293601130 | 0.010 | 0.003 | 0.010 | 0.004 |
| 390716816 | 0.008 | 0.002 | 0.008 | 0.003 |
| 519955869 | 0.006 | 0.001 | 0.006 | 0.002 |
| 691943869 | 0.004 | 0.001 | 0.004 | 0.001 |
| 920821067 | 0.003 | 0.000 | 0.003 | 0.000 |
| 1225404943 | 0.002 | 0.000 | 0.002 | 0.000 |
| 1630737316 | 0.001 | 0.000 | 0.001 | 0.000 |

_Every 7th row of 300 shown; full file: [attempt_ccdf.csv](attempt_ccdf.csv)._

## Notes and caveats

# Caveats: what a VC-backed startup is worth to its founder

## What this is
A replication of Hall & Woodward (2010, *AER* 100(3): 1163–94), "The Burden of the Nondiversifiable Risk of
Entrepreneurship," rebuilt from the joint distribution of founder exit cash and venture lifetime they publish
(Table 2), then extended with scenarios they did not run. The certainty equivalent is the lump sum a person on
the safe outside job, with the same savings, would pay up front to swap into the founder's seat at the first
VC round.

## Replication quality
- Table 2 reproduces their Figure 2 marginal exactly (the printed "All" totals of Table 2's second panel are a
  typesetting slip; the cells sum to 100%).
- The paper does not publish the within-bin exit values or the mean of the open-ended $1B+ bin. We put a
  log-uniform distribution inside each bin, a Pareto tail with mean $1.5B above $1B, and scale all positive exits
  by 0.837 so the risk-neutral value equals their $5.8M. This one calibration parameter is the replication's
  free choice; doubling the top-bin mean (and recalibrating) moves the base case by $0.04M.
- With that calibration, every $300k and $600k cell of their Table 3 is reproduced within $0.33M; their base
  case (risk aversion 2, $1M saved, $300k job) comes out at $0.09M against their $0.2M. Cells with a $2M outside
  salary are off by up to $1.2M (we time exits at year ends; they appear to time them mid-year), so we do not
  chart high-salary cases.

## Assumptions inherited from Hall & Woodward
- **The founder cannot diversify, borrow, or sell any stake before exit.** This drives everything. Secondary
  sales to later-round investors are more common now than in 1987–2008, which would raise the value.
- **Risk aversion is constant relative risk aversion of 2 over lifetime wealth.** At 2, a billion-dollar outcome
  is worth barely more than a hundred-million one. The whiskers show 1 to 3; at 1 (log utility) the base case is
  worth $0.73M, and at 0 (risk neutral) $5.8M. Which number applies to you is a fact about you.
- **The outside job is perfectly safe and pays the same before and after**: no layoffs, no raises, no option
  value from having founded, no career penalty or boost for failed founders. The evidence on founders' later
  earnings is mixed.
- **No non-money benefits**: autonomy, status and the enjoyment of building are excluded, as is founder
  overconfidence about one's own odds. Both would raise the value a real founder perceives.
- **The value is conditional on having already raised a VC round.** The founders who tried and never raised
  are not in the data. An illustrative extra year of unpaid pre-VC work, with a 20–40% chance of raising,
  turns the base case negative at risk aversion 2 and 3 (about −$0.15M to −$0.23M) and to roughly zero at 1 (results.csv rows `prevc_*`; the raise
  probability is assumed, not measured).
- Exit cash is after a flat 25% tax (2006 federal + California long-term gains). The venture salary is $150k
  pretax, and 5% is both the discount rate and the return on savings.

## Our scenarios (not in the paper)
- **2026 taxes**: 20% federal + 3.8% NIIT + 13.3% California = 37.1% without QSBS. With QSBS, gains up to
  $15M are federally exempt for stock issued after July 4, 2025 and held 5 years. California does not
  conform, so the first $15M is taxed at 13.3%. Tax rules on exits move the risk-averse value very little,
  because taxes bite only in the states where the founder is already rich.
- **Equity pooling**: the founder swaps 20% of their stake for 20%/30 of each of 30 other founders' stakes.
  Other founders' outcomes are drawn independently from the same distribution, and pool cash is assumed to
  arrive at the founder's own exit. The stress version adds a shared cohort shock (all members x0.3 or x1.7,
  50/50) and a 2-year payout lag; it keeps most of the gain. Not modeled: pooling weakens the founder's
  incentive (20% less upside), adverse selection into pools, and the legal and tax treatment of swapped shares.
- **Slower exits**: every lifetime is stretched 1.75x. That moves H&W's median of just over 4 years toward
  PitchBook's 8.1 years from first VC round to exit in 2024. That figure counts only realized exits, so it is
  not like-for-like with H&W's, which include failures.
- **Payout haircut (40%)**: in a top-down cross-check, US VC exit value in the 2010s ($1,049B over 2010–19,
  PitchBook-NVCA) divided by about 3,000–3,700 companies newly VC-funded per year, times a founding-team share
  at exit of 10–20% (Carta: 16% after Series C, 11% after Series D), over about 2 founders, gives $1–4M per
  founder. H&W's calibrated mean is $10M (pre-tax, undiscounted). The gap is a finding, not a fit: far more
  companies raise a first round per dollar of exits now. Exit-value data also omit undisclosed acquisitions,
  which biases the top-down figure down. Treat 0.4 as a midpoint, not a measurement.

## What the chart does not say
- It does not say startups are bad for the economy or for investors; it says founders bear risk that
  diversified investors don't, and they are not paid much for bearing it.
- It does not apply to founders who are rich already, or who are nearly risk-neutral: for them the same bet is
  worth millions.

## Panel A: founder exit-cash bands
- Bands are pre-tax exit cash per founder from the startup alone (not net worth), converted from 2006 to 2026
  dollars with CPI-U (x1.65). $100M (2006) is a published bin edge, but the $1M, $5M, $10M and 2026-dollar
  cuts fall inside H&W's bins, so they rely on our log-uniform within-bin assumption.
- H&W era, 2026 dollars: 23% get $1M+, 15% get $10M+, 3.8% get $100M+. In 2006 dollars as published: 22%, 12%, 2.3%.
- 2020s-adjusted: every positive payout x0.4 (range 0.2-0.6): 20% get $1M+, 10% (7-12%) get $10M+, 1.6% (0.8-2.3%)
  get $100M+. The 75% share getting nothing is held fixed; the adjustment changes payout sizes, not the odds of a
  zero, and the true 2020s zero share is not measured here (founder_bands.py, founder_bands.csv).

## Second chart: stay in the job vs try a startup for 2 years (trajectories.py, convexity_chart.py)
- Household, fully loaded: family of four in SF/NYC. Job $300k pretax with a $24.5k 401(k) contribution, a 50%
  match ($12.25k) and a $6.5k family health premium: the paycheck is ~$170k after 2026 federal + CA + payroll tax.
  Spending outside health ~$182k (rent $85k, two kids $50k, everything else $47k), so cash runs ~$12k/yr short
  while ~$37k/yr goes into the 401(k): net worth +$25k/yr. $200k start, 5% real return (all figures in 2026
  dollars). Staying ends year 10 at ~$641k, mostly the 401(k), which is not spendable before 59 1/2.
- Founder: $150k salary with health premium, no 401(k): ~$98k cash, ~$84k/yr drawn from savings (floored at zero).
- Year-2 rule, as an imperfect signal rather than foresight. At 2 years a traction signal (a follow-on round, or
  revenue that would get one) fires for 85% of companies that will eventually pay founders something and for ~30% of
  those that will pay nothing, calibrated so ~45% of surviving companies show it. Basis: about half of VC-backed
  issuers raise a follow-on within 2 years and follow-ons predict exits (Yimfor); Carta Series A->B within 2 years
  ranged 28% (2018) to 41% (2020) to 9-15% (2022 cohorts), ~50% eventually. Signal-positive zeros linger until they
  die or year 4 (CB Insights: median 20-22 months from last raise to shutdown, ~1 in 4 "walking dead" 3+ years).
  Signal-negative founders quit at 2 years, back to the job, keeping their vested half of a 4-year/1-year-cliff
  stake; if the company still wins, they get half the payout less 30% for the damage of losing a founder.
- In H&W's own data only ~26% of eventual zeros are dead by year 2 (Table 2), so a 2-year stop-loss is a decision
  rule applied by the founder, not the market's natural clock. It is principled only to the extent the signal is
  informative; the results are insensitive to how informative within the plausible range.
- Results at year 10: $10M+ 13.4% (H&W payouts), 7.0% (2020s-adjusted: payouts x0.4, exits 1.75x slower). Perfect
  foresight would give 14.1% / 7.5%; never quitting gives 14.1% but a worse downside (median $204k). Without the vested
  stake 12.4%; with a noisier signal (catches 70% of winners) 12.8%; quitting at 3 years 13.7%. No-traction outcome:
  ~$310k (quit at 2) to ~$170k (lingered to year 4) vs $641k staying.
- "Post-economic" is $10M because 4% of it ($400k/yr, taxed as investment income) beats the $300k salary.
- Not modeled: job raises and RSU growth, a spouse's income, other routes to $10M (early employees at hypergrowth
  companies, finance, private businesses), and founders who never raise a VC round.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `hw_data.py`

```python
"""Hall & Woodward (2010, AER 100:1163-94) inputs, transcribed from the paper.

Table 2: joint distribution of venture lifetime (years) and the individual entrepreneur's exit value
(millions of 2006 dollars, pre-tax), percent probability by cell. The printed "All" row/column of the
second panel is a typesetting slip (it repeats the first panel's sums); the 99 cells themselves sum to ~100.
Figure 4: share of total exit value contributed by each exit-value bin.
Table 3 / Table 4: their published certainty equivalents (targets for replication).
"""
import numpy as np

VALUE_BINS = [(0, 0), (0, 3), (3, 6), (6, 12), (12, 20), (20, 50), (50, 100),
              (100, 200), (200, 500), (500, 1000), (1000, None)]
LIFE_BINS = ["0-1", "1-2", "2-3", "3-4", "4-5", "5-6", "6-7", "7-9", "10+"]

TABLE2 = np.array([
    # 0-1     1-2     2-3     3-4     4-5      5-6      6-7      7-9      10+
    [6.37,   12.85,  11.69,  10.44,  8.58,    6.38,    4.99,    6.63,    7.01],      # 0
    [0.189,  0.681,  0.733,  0.829,  0.816,   0.778,   0.621,   0.854,   0.834],     # 0-3
    [0.131,  0.411,  0.402,  0.472,  0.427,   0.426,   0.331,   0.416,   0.381],     # 3-6
    [0.180,  0.489,  0.519,  0.573,  0.477,   0.457,   0.352,   0.471,   0.391],     # 6-12
    [0.132,  0.406,  0.408,  0.431,  0.366,   0.312,   0.232,   0.318,   0.262],     # 12-20
    [0.238,  0.642,  0.624,  0.607,  0.554,   0.433,   0.371,   0.397,   0.294],     # 20-50
    [0.131,  0.414,  0.363,  0.310,  0.254,   0.190,   0.167,   0.168,   0.112],     # 50-100
    [0.061,  0.267,  0.231,  0.226,  0.143,   0.084,   0.059,   0.083,   0.061],     # 100-200
    [0.036,  0.159,  0.141,  0.159,  0.082,   0.044,   0.016,   0.023,   0.032],     # 200-500
    [0.0058, 0.0559, 0.0341, 0.0848, 0.01098, 0.00513, 0.00389, 0.00203, 0.00246],   # 500-1000
    [0.00141, 0.04510, 0.03115, 0.07951, 0.00975, 0.01593, 0.0, 0.0, 0.0],           # 1000+
]) / 100.0

# Figure 4, fraction of total exit value by value bin (same bin order)
FIG4_VALUE_SHARE = np.array([0.0, 0.0, 0.0, 0.010, 0.018, 0.042, 0.057, 0.170, 0.195, 0.225, 0.283])

# Figure 2 marginal (printed), for checking our marginal
FIG2_MARGINAL = np.array([0.7493, 0.0633, 0.0340, 0.0391, 0.0287, 0.0416, 0.0211, 0.0121, 0.0069, 0.0021, 0.0018])

# Map lifetime bins to the year (end of year t) at which exit cash arrives, with weights.
# "7-9" spread over years 8-9; "10+" spread evenly over years 10-16 (Figure 8 runs to 17).
LIFE_TO_YEARS = {
    "0-1": {1: 1.0}, "1-2": {2: 1.0}, "2-3": {3: 1.0}, "3-4": {4: 1.0}, "4-5": {5: 1.0},
    "5-6": {6: 1.0}, "6-7": {7: 1.0}, "7-9": {8: 0.5, 9: 0.5},
    "10+": {y: 1 / 7 for y in range(10, 17)},
}

# Pretax -> after-tax salaries (2006 TAXSIM, CA), from section III.A
AFTER_TAX = {150: 111_220, 300: 194_126, 600: 367_212, 2000: 1_128_001}

TABLE3 = {  # (gamma, outside pretax $k) -> CE in $M at assets 0.1, 1, 5, 20 ($M)
    (0, 300): [5.8, 5.8, 5.8, 5.8], (0, 600): [5.1, 5.1, 5.1, 5.1], (0, 2000): [2.3, 2.3, 2.3, 2.3],
    (0.9, 300): [0.6, 0.9, 1.2, 1.8], (0.9, 600): [-0.2, 0.3, 0.7, 1.2], (0.9, 2000): [-5.8, -4.0, -2.1, -1.6],
    (2, 300): [-0.1, 0.2, 0.5, 1.1], (2, 600): [-1.8, -0.6, -0.1, 0.5], (2, 2000): [-13.9, -8.9, -3.7, -2.2],
}
ASSETS_M = [0.1, 1, 5, 20]
```

### `model.py`

```python
"""Replication of Hall & Woodward (2010) founder dynamic program, plus counterfactuals.

Model (their eqs. 7-11): CRRA utility u(c) = c^(1-g)/(1-g), time preference = return on savings r = 5%.
A founder starts with liquid assets A0, is paid an after-tax venture salary w at the end of each year,
cannot borrow (c_t <= A_t), and faces hazard pi_t of exit at the end of year t. At exit she receives
after-tax cash X (drawn from the exit-value distribution for that lifetime) and then earns the safe
after-tax outside salary w* forever, so her value is U(W*(A)), W*(A) = A + w*/r, with
U(W) = (1+r)/r * u(r W / (1+r)). The certainty equivalent of the opportunity is W_0(A0) - W*(A0):
what a person on the outside salary with the same assets would pay to become this founder.

Exit distribution: H&W Table 2 (individual founder exit value x venture lifetime). Within each value bin
we put a log-uniform distribution (5 nodes); the open $1B+ bin is Pareto from $1B with mean TOP_MEAN.
TOP_MEAN is not published; it is the only free parameter and is calibrated so the risk-neutral
certainty equivalent equals H&W's $5.8M (Table 3, gamma=0, $300k). All other risk-averse cells of
Table 3 are then out-of-sample checks of the replication.

Counterfactual hooks (see scenarios.py): exit tax schedule (e.g. QSBS), equity pooling across founders,
outside salary, starting assets, lifetime stretch, and a pre-VC funnel stage.
"""
import numpy as np
from hw_data import TABLE2, VALUE_BINS, LIFE_BINS, LIFE_TO_YEARS, AFTER_TAX

R = 0.05
T_MAX = 16


def crra(c, g):
    c = np.maximum(c, 1e-9)
    if g == 0:
        return c
    if abs(g - 1) < 1e-12:
        return np.log(c)
    return c ** (1 - g) / (1 - g)


def crra_inv(u, g):
    if g == 0:
        return u
    if abs(g - 1) < 1e-12:
        return np.exp(u)
    return (u * (1 - g)) ** (1 / (1 - g))


def U_of_W(W, g, r=R):
    return (1 + r) / r * crra(r * W / (1 + r), g)


def W_of_U(Uv, g, r=R):
    return crra_inv(Uv * r / (1 + r), g) * (1 + r) / r


def bin_nodes(lo, hi, top_mean, n=5, n_top=25):
    """Support points (in $M, pre-tax) and within-bin weights for one value bin."""
    if hi == 0:
        return np.array([0.0]), np.array([1.0])
    if hi is None:  # Pareto tail from lo with given mean
        alpha = top_mean / (top_mean - lo)
        q = (np.arange(n_top) + 0.5) / n_top
        x = lo * (1 - q) ** (-1 / alpha)
        x = x * top_mean / x.mean()  # exact mean after discretization
        return x, np.full(n_top, 1 / n_top)
    lo_ = max(lo, 0.25)  # 0-3 bin: log-uniform from $0.25M
    q = (np.arange(n) + 0.5) / n
    x = np.exp(np.log(lo_) + q * (np.log(hi) - np.log(lo_)))
    return x, np.full(n, 1 / n)


def exit_distribution(top_mean=1300.0, life_stretch=1.0, value_scale=1.0):
    """Per exit year t: (probability of exiting at t, support X in $M pre-tax, conditional weights)."""
    years = {}
    for j, lb in enumerate(LIFE_BINS):
        for yr, wy in LIFE_TO_YEARS[lb].items():
            t = int(round(yr * life_stretch)) if life_stretch != 1.0 else yr
            t = max(1, min(t, T_MAX))
            for i, (lo, hi) in enumerate(VALUE_BINS):
                p = TABLE2[i, j] * wy
                if p <= 0:
                    continue
                x, w = bin_nodes(lo, hi, top_mean)
                years.setdefault(t, ([], []))
                years[t][0].append(x * value_scale)
                years[t][1].append(w * p)
    out = {}
    tot = sum(np.concatenate(v[1]).sum() for v in years.values())
    for t, (xs, ws) in sorted(years.items()):
        x = np.concatenate(xs); w = np.concatenate(ws) / tot
        out[t] = (w.sum(), x, w / w.sum())
    return out


def tax_flat(rate):
    return lambda x_dollars: x_dollars * (1 - rate)


def tax_qsbs(cap=15e6, rate_in=0.133, rate_over=0.371):
    """QSBS: federal 0% on gains up to the cap (CA still taxes at 13.3%); above the cap fed 23.8% + CA 13.3%."""
    def f(x):
        below = np.minimum(x, cap)
        above = np.maximum(x - cap, 0)
        return below * (1 - rate_in) + above * (1 - rate_over)
    return f


def solve(g, A0, w_venture=AFTER_TAX[150], w_star=AFTER_TAX[300], dist=None, tax=tax_flat(0.25),
          pool=None, r=R, n_grid=260, n_c=160, return_path=False):
    """Certainty-equivalent value ($) of the founder opportunity, H&W eq. (9) by backward induction.

    pool: optional function mapping pre-tax own exit X ($M) array -> (support, weights) of the founder's
          total pre-tax payoff, used for equity-pooling counterfactuals.
    """
    if dist is None:
        dist = exit_distribution()
    years = sorted(dist)
    # hazards conditional on survival
    surv = 1.0
    haz = {}
    for t in range(1, T_MAX + 1):
        p = dist[t][0] if t in dist else 0.0
        haz[t] = min(1.0, p / surv) if surv > 1e-12 else 1.0
        surv -= p
    haz[T_MAX] = 1.0

    # post-exit value of assets a (array) plus exit cash X (array): E U(W*(a + X))
    def exit_EU(a, t):
        _, x, w = dist[t] if t in dist else (0, np.array([0.0]), np.array([1.0]))
        if pool is not None:
            x, w = pool(x, w)
        cash = tax(x * 1e6)
        Wst = (a[..., None] + cash) + w_star / r
        if g == 0:
            return (Wst * w).sum(-1)  # in W units directly (risk neutral)
        return (U_of_W(Wst, g, r) * w).sum(-1)

    amax = max(A0 * 1.05, 2e5) + w_venture * 2
    grid = np.concatenate([[0.0], np.geomspace(1e3, amax, n_grid - 1)])
    fracs = np.linspace(0.0, 1.0, n_c + 1)[1:]  # consumption share of current assets
    V_next = None  # value in U units on grid for t+1
    policy = {}
    for t in range(T_MAX, 0, -1):
        # choose c_t in (0, A_t]; next assets before exit cash: (A-c)(1+r); salary w added if no exit
        A = grid[:, None]
        c = np.maximum(fracs[None, :] * A, 1.0)
        a_next = np.maximum(A - c, 0) * (1 + r)
        h = haz[t]
        cont_exit = exit_EU(a_next, t) if h > 0 else 0.0
        if t < T_MAX and h < 1:
            an = a_next + w_venture
            cont_stay = np.interp(an, grid, V_next[0], right=np.nan)
            # extrapolate beyond grid in W space (slope ~1)
            over = an > grid[-1]
            if over.any():
                cont_stay = np.where(over, V_next[1](an), cont_stay)
        else:
            cont_stay = 0.0
        if g == 0:
            val = c + (h * cont_exit + (1 - h) * cont_stay) / (1 + r)
            # risk-neutral: consumption timing irrelevant; value in $ of PV
        else:
            val = crra(c, g) + (h * cont_exit + (1 - h) * cont_stay) / (1 + r)
        k = np.nanargmax(val, axis=1)
        Vt = val[np.arange(len(grid)), k]
        policy[t] = c[np.arange(len(grid)), k]
        # store as U values on grid; build extrapolator via W space
        if g == 0:
            Wt = Vt  # PV of consumption = wealth equivalent * r/(1+r) * (1+r)/r ... see note below
            V_next = (Vt, (lambda Wt=Wt: (lambda a: Wt[-1] + (a - grid[-1])))())
        else:
            Wt = W_of_U(Vt, g, r)
            V_next = (Vt, (lambda Wt=Wt: (lambda a: U_of_W(Wt[-1] + (a - grid[-1]), g, r)))())
    # value at t=1 entry with A0
    if g == 0:
        # Risk neutral: Vt is PV of consumption stream; outside option PV = A0 + w*/r (same timing conv.)
        V0 = np.interp(A0, grid, V_next[0])
        return V0 - (A0 + w_star / r)
    U0 = np.interp(A0, grid, V_next[0])
    W0 = W_of_U(U0, g, r)
    return W0 - (A0 + w_star / r)


def risk_neutral_ce(dist=None, w_venture=AFTER_TAX[150], w_star=AFTER_TAX[300], tax=tax_flat(0.25), r=R, pool=None):
    """Closed form for gamma=0: E[PV after-tax exit] - E[PV of salary gap while in venture]."""
    if dist is None:
        dist = exit_distribution()
    ev = 0.0; gap = 0.0
    for t, (p, x, w) in dist.items():
        if pool is not None:
            x, w = pool(x, w)
        ev += p * (tax(x * 1e6) * w).sum() / (1 + r) ** t
        # salary gap paid end of years 1..t-1 in venture (exit year: H&W eq. 9 gives no salary that year),
        # versus outside w* paid end of years 1..inf: compare streams
        venture_pv = w_venture * sum(1 / (1 + r) ** s for s in range(1, t))
        outside_pv_until_t = w_star * sum(1 / (1 + r) ** s for s in range(1, t + 1))
        gap += p * (outside_pv_until_t - venture_pv)
    return ev - gap
```

### `calibrate.py`

```python
"""Calibrate the replication's free scale so risk-neutral CE = $5.8M, then compare to all of H&W Table 3."""
import numpy as np, json, sys
from scipy.optimize import brentq
from model import exit_distribution, risk_neutral_ce, solve
from hw_data import TABLE3, ASSETS_M, AFTER_TAX

def calibrate(top_mean):
    f = lambda k: risk_neutral_ce(exit_distribution(top_mean=top_mean, value_scale=k)) / 1e6 - 5.8
    return brentq(f, 0.3, 1.5)

rows = []
for top_mean in [1500.0, 3000.0]:
    k = calibrate(top_mean)
    d = exit_distribution(top_mean=top_mean, value_scale=k)
    for (g, wk), target in TABLE3.items():
        for A, tgt in zip(ASSETS_M, target):
            ce = solve(g, A * 1e6, w_star=AFTER_TAX[wk], dist=d) / 1e6
            rows.append(dict(top_mean=top_mean, k=round(k, 4), gamma=g, outside_k=wk, assets_m=A, hw=tgt, ours=round(ce, 2), diff=round(ce - tgt, 2)))
import csv
with open("replication.csv", "w", newline="") as fh:
    wtr = csv.DictWriter(fh, fieldnames=rows[0].keys()); wtr.writeheader(); wtr.writerows(rows)
for r in rows: print(r)
```

### `test_model.py`

```python
"""Verification and limiting cases for model.py (run: uv run --with numpy,scipy,pytest pytest -q test_model.py)."""
import numpy as np
from model import exit_distribution, solve, risk_neutral_ce, tax_flat, AFTER_TAX
from hw_data import TABLE2, FIG2_MARGINAL

D = exit_distribution(top_mean=1500, value_scale=0.8371)

def test_table2_normalized_and_matches_fig2():
    assert abs(TABLE2.sum() - 1) < 1e-3
    assert np.allclose(TABLE2.sum(1) / TABLE2.sum(), FIG2_MARGINAL, atol=1e-4)

def test_distribution_probabilities_sum_to_one():
    assert abs(sum(p for p, _, _ in D.values()) - 1) < 1e-9

def test_dp_risk_neutral_equals_closed_form():
    for A in [1e5, 1e6, 5e6]:
        assert abs(solve(0, A, dist=D) - risk_neutral_ce(D)) < 1e3

def test_zero_exit_zero_gap_closed_form():
    # all exits worth 0 and venture salary = outside salary: CE = -w* E[(1+r)^-t] (no salary in exit year, H&W eq. 9)
    d0 = {t: (p, np.array([0.0]), np.array([1.0])) for t, (p, _, _) in D.items()}
    w = AFTER_TAX[300]
    expect = -w * sum(p / 1.05 ** t for t, (p, _, _) in d0.items())
    assert abs(solve(0, 1e6, w_venture=w, dist=d0) - expect) < 1e3
    # risk aversion cannot help when there is no risk except timing
    assert solve(2, 1e6, w_venture=w, dist=d0) <= expect + 2e4

def test_huge_assets_approach_risk_neutral():
    rn = risk_neutral_ce(D)
    # valid range: float precision of gamma=2 utility degrades past ~$1B of assets (see notebook.md)
    ces = [solve(2, A, dist=D) for A in [2e7, 1e8, 5e8]]
    assert ces[0] < ces[1] < ces[2] < rn and ces[2] > 0.5 * rn

def test_monotone_in_assets_and_risk_aversion():
    ces = [solve(2, A, dist=D) for A in [1e5, 1e6, 5e6]]
    assert ces[0] < ces[1] < ces[2]
    assert solve(1, 1e6, dist=D) > solve(2, 1e6, dist=D) > solve(3, 1e6, dist=D)

def test_tax_zero_raises_value():
    assert solve(2, 1e6, dist=D, tax=tax_flat(0.0)) > solve(2, 1e6, dist=D, tax=tax_flat(0.25))
```

### `scenarios.py`

```python
"""Counterfactuals on the replicated Hall & Woodward model. Writes results.csv and sensitivity.csv.

Every scenario is a certainty equivalent ($M): what a person on the safe outside job (with the same savings)
would pay to swap into the founder's position at the first VC round. Central gamma = 2 (H&W base); the
chart's whiskers span gamma = 1 to 3.
"""
import numpy as np, csv
from model import exit_distribution, solve, risk_neutral_ce, tax_flat, tax_qsbs, U_of_W, W_of_U, AFTER_TAX, R

TOP, K = 1500.0, 0.8371          # calibration from calibrate.py (risk-neutral CE = $5.8M)
BASE = exit_distribution(top_mean=TOP, value_scale=K)
W600 = AFTER_TAX[600]
TAX26 = tax_flat(0.371)          # 2026 CA founder, no QSBS: 20% fed LTCG + 3.8% NIIT + 13.3% CA
QSBS = tax_qsbs(cap=15e6, rate_in=0.133, rate_over=0.371)
rng = np.random.default_rng(20261212)

# unconditional marginal of pre-tax exit values, for pooling draws
_px = np.concatenate([x for _, x, _ in BASE.values()])
_pw = np.concatenate([p * w for p, _, w in BASE.values()])
_pw = _pw / _pw.sum()

def make_pool(alpha, n_members, n_q=40, n_sim=200_000):
    """Founder swaps share alpha of own equity for alpha/n of each of n other founders' (iid, idiosyncratic)."""
    draws = rng.choice(_px, size=(n_sim, n_members), p=_pw).mean(1)
    q = np.quantile(draws, (np.arange(n_q) + 0.5) / n_q)
    q = q * draws.mean() / q.mean()  # keep the mean exact
    def pool(x, w):
        tot = (1 - alpha) * x[:, None] + alpha * q[None, :]
        return tot.ravel(), (w[:, None] * np.full(n_q, 1 / n_q)[None, :]).ravel()
    return pool

def pre_vc_stage(g, A0, q_raise, burn=100_000, **kw):
    """Illustrative funnel: one unpaid pre-VC year living on `burn` from savings; then raise a VC round with
    prob q (enter the H&W position) or go back to the job. Wealth-equivalent accounting at t=1, discounted
    to t=0; the first year's consumption is not re-optimized (static approximation)."""
    A1 = (A0 - burn) * (1 + R)
    W_vc = solve(g, A1, **kw) + A1 + AFTER_TAX[300] / R
    W_job = A1 + AFTER_TAX[300] / R
    if g == 0:
        W1 = q_raise * W_vc + (1 - q_raise) * W_job
    else:
        W1 = W_of_U(q_raise * U_of_W(W_vc, g) + (1 - q_raise) * U_of_W(W_job, g), g)
    return burn + W1 / (1 + R) - (A0 + AFTER_TAX[300] / R)

def make_pool_stressed(alpha, n_members, cohort_spread=0.7, delay_years=2, n_q=40, n_sim=200_000):
    """Pool with a common cohort shock (members' values all x(1-spread) or x(1+spread), 50/50: e.g. a
    2000-01 bust cohort vs a boom cohort) and pool proceeds arriving `delay_years` after own exit."""
    shock = np.where(rng.random(n_sim) < 0.5, 1 - cohort_spread, 1 + cohort_spread)
    draws = rng.choice(_px, size=(n_sim, n_members), p=_pw).mean(1) * shock / (1.05 ** delay_years)
    q = np.quantile(draws, (np.arange(n_q) + 0.5) / n_q)
    q = q * draws.mean() / q.mean()
    def pool(x, w):
        tot = (1 - alpha) * x[:, None] + alpha * q[None, :]
        return tot.ravel(), (w[:, None] * np.full(n_q, 1 / n_q)[None, :]).ravel()
    return pool

POOL = make_pool(0.2, 30)
SCEN = [
    # key, label, kwargs for solve, assets
    ("rn", "Expected value (risk-neutral), $1M saved", dict(dist=BASE), 1e6, "rn"),
    ("base", "H&W founder: $1M saved, $300k job", dict(dist=BASE), 1e6, None),
    ("a100k", "Same, only $100k saved", dict(dist=BASE), 1e5, None),
    ("a5m", "Same, $5M saved first", dict(dist=BASE), 5e6, None),
    ("job600", "Outside offer $600k, $1M saved", dict(dist=BASE, w_star=W600), 1e6, None),
    ("tax26", "2026 exit taxes, no QSBS (37.1%)", dict(dist=BASE, tax=TAX26), 1e6, None),
    ("qsbs", "2026 taxes with QSBS ($15M cap)", dict(dist=BASE, tax=QSBS), 1e6, None),
    ("pool", "Pool 20% of equity with 30 founders", dict(dist=BASE, pool=POOL), 1e6, None),
    ("pool_stress", "Pool 20%, correlated cohort + 2-yr payout lag", dict(dist=BASE, pool=make_pool_stressed(0.2, 30)), 1e6, None),
    ("pool_qsbs", "Pool 20% + QSBS", dict(dist=BASE, pool=POOL, tax=QSBS), 1e6, None),
    ("slow", "Exits take 1.75x as long (2020s pace)", dict(dist=exit_distribution(TOP, life_stretch=1.75, value_scale=K)), 1e6, None),
    ("haircut", "Payouts 40% of H&W era (more funded cos per exit $)", dict(dist=exit_distribution(TOP, value_scale=K * 0.4)), 1e6, None),
    ("modern", "2020s combined: slow exits, QSBS, $1M saved", dict(dist=exit_distribution(TOP, life_stretch=1.75, value_scale=K), tax=QSBS), 1e6, None),
]

rows = []
for key, label, kw, A, kind in SCEN:
    rec = dict(key=key, label=label, assets=A)
    for g in [1, 2, 3]:
        if kind == "rn":
            v = risk_neutral_ce(**{k: v for k, v in kw.items() if k in ("dist", "w_star", "tax", "pool")})
        else:
            v = solve(g, A, **kw)
        rec[f"ce_g{g}"] = round(v / 1e6, 3)
    rec["ce_rn"] = round(risk_neutral_ce(**{k: v for k, v in kw.items() if k in ("dist", "w_star", "tax", "pool")}) / 1e6, 3)
    rows.append(rec); print(rec)

for q in [0.2, 0.4]:
    rec = dict(key=f"prevc_q{int(q*100)}", label=f"Count the pre-VC year: {int(q*100)}% raise a VC round (illustrative)", assets=1e6)
    for g in [1, 2, 3]:
        rec[f"ce_g{g}"] = round(pre_vc_stage(g, 1e6, q, dist=BASE) / 1e6, 3)
    rec["ce_rn"] = round(pre_vc_stage(0, 1e6, q, dist=BASE) / 1e6, 3)
    rows.append(rec); print(rec)

with open("results.csv", "w", newline="") as fh:
    w = csv.DictWriter(fh, fieldnames=["key", "label", "assets", "ce_g1", "ce_g2", "ce_g3", "ce_rn"]); w.writeheader(); w.writerows(rows)

# one-at-a-time sensitivity around the base (gamma=2, $1M)
base = solve(2, 1e6, dist=BASE)
sens = []
def add(name, lo_lbl, hi_lbl, lo_v, hi_v):
    sens.append(dict(input=name, low=lo_lbl, high=hi_lbl, out_low=round(lo_v / 1e6, 3), out_high=round(hi_v / 1e6, 3), base=round(base / 1e6, 3)))
add("gamma", 1, 3, solve(1, 1e6, dist=BASE), solve(3, 1e6, dist=BASE))
add("assets $M", 0.1, 5, solve(2, 1e5, dist=BASE), solve(2, 5e6, dist=BASE))
add("top-bin mean $M (recalibrated k)", 1500, 3000, base, solve(2, 1e6, dist=exit_distribution(3000, value_scale=0.6791)))
add("exit tax", 0.371, 0.0, solve(2, 1e6, dist=BASE, tax=TAX26), solve(2, 1e6, dist=BASE, tax=tax_flat(0.0)))
add("lifetime stretch", 1.0, 1.75, base, solve(2, 1e6, dist=exit_distribution(TOP, life_stretch=1.75, value_scale=K)))
add("payout scale", 0.4, 1.5, solve(2, 1e6, dist=exit_distribution(TOP, value_scale=K * 0.4)), solve(2, 1e6, dist=exit_distribution(TOP, value_scale=K * 1.5)))
add("venture salary $k pretax", 100, 200, solve(2, 1e6, dist=BASE, w_venture=80_000), solve(2, 1e6, dist=BASE, w_venture=142_000))
add("pool share alpha (30 founders)", 0.1, 0.3, solve(2, 1e6, dist=BASE, pool=make_pool(0.1, 30)), solve(2, 1e6, dist=BASE, pool=make_pool(0.3, 30)))
add("pool size (alpha .2)", 10, 100, solve(2, 1e6, dist=BASE, pool=make_pool(0.2, 10)), solve(2, 1e6, dist=BASE, pool=make_pool(0.2, 100)))
with open("sensitivity.csv", "w", newline="") as fh:
    w = csv.DictWriter(fh, fieldnames=list(sens[0])); w.writeheader(); w.writerows(sens)
for s in sens: print(s)
```

### `triangulate.py`

```python
"""Two routes to mean pre-tax, undiscounted exit cash per VC-backed founder."""
import numpy as np
from model import exit_distribution
d = exit_distribution(top_mean=1500, value_scale=0.8371)
mean_A = sum(p * (x * w).sum() for p, x, w in d.values())
pzero = sum(p * w[x == 0].sum() for p, x, w in d.values())
# share of expected value from founders getting >= $100M
big = sum(p * (x * w)[x >= 100 * 0.8371].sum() for p, x, w in d.values()) / mean_A
pbig = sum(p * w[x >= 100 * 0.8371].sum() for p, x, w in d.values())
print(f"Route A (H&W 1987-2008, calibrated): mean ${mean_A:.1f}M/founder; P(zero)={pzero:.3f}; P(>=$100M bin)={pbig:.4f} carries {big:.2f} of value")

# Route B: 2010s top-down (PitchBook-NVCA). Low/high per factor.
exit_value_per_yr = (1049 / 10, 1049 / 10)        # $B/yr, 2010-2019 sum $1,049B
new_cos_per_yr = (3700, 3000)                     # first financings/yr (record pre-2021: 3,704)
founder_share = (0.10, 0.20)                      # founding team share of exit value (Carta: 16.1% post-C, 10.9% post-D)
founders_per_co = (2.5, 1.8)
lo = exit_value_per_yr[0] * 1e3 / new_cos_per_yr[0] * founder_share[0] / founders_per_co[0]
hi = exit_value_per_yr[1] * 1e3 / new_cos_per_yr[1] * founder_share[1] / founders_per_co[1]
print(f"Route B (2010s top-down): ${lo:.1f}M - ${hi:.1f}M per founder; ratio to Route A: {lo/mean_A:.2f}-{hi/mean_A:.2f}")
# 2010-2024 incl. 2021 boom (approx annual sums; 2020-2024 values are approximate, see estimates.md)
tot = 1049 + 290 + 750 + 70 + 60 + 150
lo2 = tot / 15 * 1e3 / 4500 * 0.10 / 2.5; hi2 = tot / 15 * 1e3 / 3000 * 0.20 / 1.8
print(f"Route B' (2010-2024, approx): ${lo2:.1f}M - ${hi2:.1f}M per founder")
```

### `founder_bands.py`

```python
"""Share of VC-backed founders ending in each exit-cash band (pre-tax, per individual founder).

H&W era: Hall & Woodward (2010) Table 2 marginal (hw_data.py), 2006 dollars. Within each published bin the
value is log-uniform (the 0-3 bin from $0.25M); the $1B+ bin is Pareto from $1B (all cuts here sit below it,
so its shape doesn't matter). Cuts at $1M, $5M, $10M fall inside published bins and rely on the log-uniform
assumption; $100M is a published bin edge, so the $100M+ share is exact from Table 2.

"Today's dollars": thresholds deflated by CPI-U 2006->2026 (x1.65), i.e. $10M today = $6.1M in 2006.
2020s-adjusted: every positive payout scaled by 0.4 (range 0.2-0.6), the midpoint of the top-down
triangulation in triangulate.py (2010s exit dollars per newly funded company x founder share), read in
today's dollars. The share getting nothing is held at 75%: the haircut lowers payout sizes, not the odds of
a zero (an assumption; the true 2020s zero share is not measured here).
Writes founder_bands.csv.
"""
import csv
import numpy as np
from hw_data import TABLE2, VALUE_BINS

CPI = 1.65
marg = TABLE2.sum(1) / TABLE2.sum()

def share_above(c):
    """P(exit cash >= c), c in H&W 2006 $M."""
    tot = 0.0
    for p, (lo, hi) in zip(marg, VALUE_BINS):
        if hi == 0:
            continue
        if hi is None:
            tot += p * (1.0 if c <= lo else (lo / c) ** 3)  # Pareto alpha=3 (mean $1.5B)
            continue
        lo_ = max(lo, 0.25)
        if c <= lo_:
            tot += p
        elif c < hi:
            tot += p * (np.log(hi) - np.log(c)) / (np.log(hi) - np.log(lo_))
    return tot

CUTS = [1, 5, 10, 100]
LABELS = ["Nothing", "Under $1M", "$1M–$5M", "$5M–$10M", "$10M–$100M", "$100M or more"]

def bands(scale, deflate):
    """scale: payout multiplier; deflate: divide today's-dollar thresholds by CPI to get 2006 $."""
    above = [share_above(c / (deflate * scale)) for c in CUTS]
    pos = 1 - marg[0]
    out = [marg[0], pos - above[0], above[0] - above[1], above[1] - above[2], above[2] - above[3], above[3]]
    return out, above

rows = []
for name, scale, defl in [("hw_2006usd", 1, 1), ("hw_today_usd", 1, CPI), ("adj_0.6", 0.6, CPI),
                          ("adj_0.4", 0.4, CPI), ("adj_0.2", 0.2, CPI)]:
    b, above = bands(scale, defl)
    rows.append(dict(model=name, **{l: round(v, 4) for l, v in zip(LABELS, b)},
                     **{f">=${c}M": round(a, 4) for c, a in zip(CUTS, above)}))
with open("founder_bands.csv", "w", newline="") as fh:
    w = csv.DictWriter(fh, fieldnames=list(rows[0])); w.writeheader(); w.writerows(rows)
for r in rows:
    print(r)
```

### `founder_risk_chart.py`

```python
"""Chart: what a VC-backed startup is worth to its founder, and what changes that (Hall & Woodward 2010 replication).

Panel A: the founder's payout lottery at the first VC round: share of founders by pre-tax exit-cash band in 2026
dollars (founder_bands.csv from founder_bands.py), from Hall & Woodward (2010) Table 2 (22,004 US VC-backed
companies first funded 1987-2008; 2006 dollars x1.65 CPI) and a 2020s-adjusted version with every payout scaled
by 0.4 (see founder_bands.py and triangulate.py). Annotation: share of all founder payout dollars going to the
$100M+ band (H&W distribution, model.py).

Panel B: certainty-equivalent value of founding (results.csv from scenarios.py): the lump sum a person on a
safe $300k/yr (pretax) job with the same savings would pay to swap into the founder's position at the first VC
round, after the below-market venture salary ($150k), 25% exit tax (2006 CA+federal; 2026 rows say otherwise),
5% discounting and no borrowing against the stake. Dot: CRRA risk aversion 2 (H&W's base case); whisker:
risk aversion 1 to 3. Scenario definitions and the model are in scenarios.py and model.py; caveats in
CAVEATS.md. Last step: house watermark (style 7), which also rebuilds the methods page.
"""
import csv, subprocess, sys
from pathlib import Path
import numpy as np
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb
HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE))
from model import exit_distribution

OUT_DIR = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUT_DIR / "Unwatermarked graphs/founder_risk.png"
WM = OUT_DIR / "founder_risk_wm.png"

pb.apply()
plt.rcParams["text.parse_math"] = False
res = {r["key"]: r for r in csv.DictReader(open(HERE / "results.csv"))}

# ---- panel A data: founder exit-cash bands in today's dollars (founder_bands.csv from founder_bands.py)
fb = {r["model"]: r for r in csv.DictReader(open(HERE / "founder_bands.csv"))}
BAND_LABELS = ["Nothing", "Under $1M", "$1M–$5M", "$5M–$10M", "$10M–$100M", "$100M or more"]
share_hw = [float(fb["hw_today_usd"][l]) for l in BAND_LABELS]
share_adj = [float(fb["adj_0.4"][l]) for l in BAND_LABELS]
# share of all payout dollars going to $100M+ (today's $) founders, H&W distribution
K, CPI = 0.8371, 1.65
d = exit_distribution(top_mean=1500, value_scale=K)
px = np.concatenate([x for _, x, _ in d.values()]) / K * CPI
pw = np.concatenate([p * w for p, _, w in d.values()])
val = np.concatenate([x for _, x, _ in d.values()])
top_val_share = (pw * val)[px >= 100].sum() / (pw * val).sum()

fig = plt.figure(figsize=(13.5, 8.2))
fig.patch.set_facecolor(pb.SURFACE)
gs = fig.add_gridspec(1, 2, width_ratios=[0.50, 1.0], left=0.035, right=0.975, top=0.75, bottom=0.155, wspace=0.75)

fig.text(0.035, 0.955, "A VC-backed startup is worth almost nothing extra to a typical founder",
         fontsize=21, fontweight=700, color=pb.INK, ha="left")
fig.text(0.035, 0.91, "3 in 4 founders get nothing and only 1 in 7 to 1 in 10 clears $10M, so for anyone who can't diversify the bet "
         "is worth about as much as a\n$300k job. Insuring the downside by pooling equity with other founders adds more "
         "value than saving an extra $4M first.", fontsize=12.5, color=pb.INK2, ha="left", va="top", linespacing=1.4)

# ---- Panel A
ax = fig.add_subplot(gs[0])
nb = len(BAND_LABELS)
y = np.arange(nb)[::-1] * 1.25
h = 0.36
ax.barh(y + h / 2, share_hw, height=h, color=pb.NAVY)
ax.barh(y - h / 2, share_adj, height=h, color=pb.MUTED)
def pct(v):
    return f"{v:.0%}" if v >= 0.095 else f"{v:.1%}"
for yi, f, v in zip(y, share_hw, share_adj):
    ax.text(f + 0.015, yi + h / 2, pct(f), va="center", fontsize=11, fontweight=700, color=pb.INK)
    ax.text(v + 0.015, yi - h / 2, pct(v), va="center", fontsize=11, fontweight=700, color=pb.INK)
ax.set_yticks([])
for yi, lbl in zip(y, BAND_LABELS):
    ax.text(0, yi + h + 0.06, lbl, fontsize=11.5, fontweight=700, color=pb.INK, va="bottom", ha="left")
ax.text(0.30, y[-1] - 0.02, f"← in H&W's data they collect\n    {top_val_share:.0%} of all founder payout $", fontsize=10.5,
        color=pb.INK2, va="center", ha="left")
ax.set_ylim(y[-1] - 0.7, y[0] + 1.0)
ax.set_xlim(0, 1.0)
ax.xaxis.set_visible(False)
for s_ in ax.spines.values():
    s_.set_visible(False)
ax.tick_params(axis="y", length=0)
fig.text(ax.get_position().x0, ax.get_position().y1 + 0.056, "A  The lottery: exit cash per founder", fontsize=13.5, fontweight=700, color=pb.INK, va="bottom")
fig.text(ax.get_position().x0, ax.get_position().y1 + 0.004, "■\n", color=pb.NAVY, fontsize=11, va="bottom")
fig.text(ax.get_position().x0 + 0.012, ax.get_position().y1 + 0.004, "Hall & Woodward, 1987–2008\n", color=pb.INK2, fontsize=10.5, va="bottom")
fig.text(ax.get_position().x0, ax.get_position().y1 + 0.004, "\n■", color=pb.MUTED, fontsize=11, va="bottom")
fig.text(ax.get_position().x0 + 0.012, ax.get_position().y1 + 0.004, "\n2020s-adjusted (payouts x0.4).  Pre-tax, 2026 $", color=pb.INK2, fontsize=10.5, va="bottom")

# ---- Panel B
bx = fig.add_subplot(gs[1])
rows = [
    ("Hall & Woodward base case", None, None),
    ("$1M saved, gave up a $300k job", "base", "navy"),
    ("Your situation", None, None),
    ("Only $100k saved", "a100k", "gray"),
    ("Saved $5M first", "a5m", "gray"),
    ("Gave up a $600k job instead", "job600", "gray"),
    ("Today's market (each vs. base)", None, None),
    ("Exits take 1.75x as long (2020s pace)", "slow", "gray"),
    ("Payouts 40% of 1987–2008 level", "haircut", "gray"),
    ("2026 taxes with QSBS exclusion", "qsbs", "gray"),
    ("Insurance", None, None),
    ("Pool 20% of equity with 30 founders", "pool", "red"),
    ("Same, bad-cohort risk + 2-yr payout lag", "pool_stress", "red"),
]
n = len(rows)
ypos = []
yy = n
for lbl, key, c in rows:
    yy -= 1 if key else (0.75 if yy != n else 0)
    ypos.append(yy)
colmap = {"navy": pb.NAVY, "gray": pb.GRAYS[1], "red": pb.RED}
bx.axvline(0, color=pb.INK2, lw=1.1, zorder=1)
for (lbl, key, c), yv in zip(rows, ypos):
    if key is None:
        bx.text(-0.02, yv - 0.05, lbl, fontsize=11.5, fontweight=700, color=pb.INK2, va="center", ha="right",
                transform=bx.get_yaxis_transform())
        continue
    r = res[key]
    g1, g2, g3 = float(r["ce_g1"]), float(r["ce_g2"]), float(r["ce_g3"])
    col = colmap[c]
    bx.plot([g3, g1], [yv, yv], color=col, lw=2.4, solid_capstyle="round", alpha=0.45, zorder=2)
    bx.scatter([g2], [yv], s=95, color=col, zorder=3, edgecolor=pb.SURFACE, linewidth=1.2)
    bx.text(max(g1, g2) + 0.06, yv, f"{'+' if g2 >= 0 else '−'}${abs(g2):.2f}M", va="center", fontsize=11.5, fontweight=700, color=pb.INK)
    bx.text(-0.02, yv, lbl, fontsize=11.5, color=pb.INK, va="center", ha="right", transform=bx.get_yaxis_transform())
bx.set_xlim(-1.5, 2.3)
bx.set_ylim(min(ypos) - 0.6, max(ypos) + 0.4)
bx.set_yticks([])
bx.set_xticks([-1, -0.5, 0, 0.5, 1, 1.5, 2], ["−$1M", "−$0.5M", "0", "+$0.5M", "+$1M", "+$1.5M", "+$2M"], fontsize=11)
bx.grid(axis="x", color=pb.GRID, lw=0.8)
bx.set_axisbelow(True)
for s_ in bx.spines.values():
    s_.set_visible(False)
bx.tick_params(axis="x", length=0)
fig.text(bx.get_position().x0 - 0.215, bx.get_position().y1 + 0.056, "B  What founding is worth vs. staying in the job", fontsize=13.5, fontweight=700, color=pb.INK, va="bottom")
fig.text(bx.get_position().x0 - 0.215, bx.get_position().y1 + 0.004, "Cash you'd pay up front to swap the job for the founder seat (certainty equivalent).\n"
        "Dot: risk aversion 2, the paper's base case. Line: risk aversion 1 to 3.", fontsize=10.5,
        color=pb.INK2, va="bottom", linespacing=1.35)
bx.text(2.3, ypos[0] - 0.05, "Expected value if you could diversify: +$5.8M →", fontsize=10.5, color=pb.INK2, ha="right", va="center")
bx.set_xlabel("← take the job is better          founding is better →", fontsize=10.5, color=pb.MUTED, labelpad=8)

fig.text(0.035, 0.018, "Source: Hall & Woodward (2010), \"The Burden of the Nondiversifiable Risk of Entrepreneurship,\" AER 100(3), "
         "22,004 US VC-backed companies first funded 1987–2008; replication of their dynamic program\n"
         "(their base case: $150k venture salary, $300k outside job, 5% discounting, no borrowing, 25% exit tax). Scenarios and pooling "
         "are our extensions. Pooling assumes other founders' outcomes are mostly independent.\n"
         "Panel A, 2020s-adjusted: H&W payouts x0.4 (from a top-down check of 2010s exit dollars per funded company), share getting nothing held at 75%.",
         fontsize=9.2, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)

RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, dpi=150, facecolor=pb.SURFACE)
print("wrote", RAW)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", WM)
```

### `trajectories.py`

```python
"""Ten-year net worth: stay in a $300k FAANG job vs try a VC-backed startup for 2 years, then go back if it fails.

All values real 2026 dollars, after tax. Monte Carlo (400k founders, seed 20261217) over Hall & Woodward (2010)
Table 2: individual founder exit cash x venture lifetime, 22,004 US VC-backed companies first funded 1987-2008.

Household (both paths): family of four in SF or NYC.
- Job: $300k pretax. 2026 federal + California income tax and payroll taxes leave ~$187k (37.5% average,
  ~48% marginal); after 401(k) and health-premium deductions the paycheck is ~$157k. Spending ~$182k
  (rent $85k, childcare/school for two kids $50k, everything else $47k). Net saving is ~$5k/yr, counting the
  401(k): the job builds almost nothing beyond the return on what you start with.
- Start: $200k of savings, invested at 5% real.

Stay: the job for 10 years.

Try: found a VC-backed startup at year 0 on a $150k salary (~$102k after tax), same spending, drawing down savings
(floored at zero: spending is cut, never borrowed).
- Fail (H&W exit value $0, 75%): you can tell within QUIT_YEARS (2) whether it has traction, so you quit at
  min(failure date, 2 years) and go back to the same job. This is the attempt's premise; in H&W's data many
  zero-value companies linger for years, so it assumes founders read the signal and walk away.
- Any positive outcome: stay until the exit date in Table 2, then take the job (or don't; it doesn't matter above
  $10M). Exit cash after 2026 federal + CA tax with QSBS (federal exclusion 0/50/75/100% at <3/3/4/5+ years held,
  $15M cap; CA taxes all of it). A company that has not exited by year 10 counts as $0 cash at year 10.
- Values: log-uniform within Table 2 bins (the 0-3 bin from $0.25M), $1B+ bin Pareto alpha 3 from $1B, times
  CPI-U 2006->2026 (1.65). Lifetimes uniform within bins; "10+" is 10 + exponential(mean 3).
- 2020s-adjusted: payouts x0.4 and lifetimes x1.75 (triangulate.py, CAVEATS.md).

Post-economic: $10M+, so 4% of it ($400k/yr, taxed as capital gains and dividends) beats the $300k salary.
Writes attempt_summary.csv and attempt_ccdf.csv.
"""
import csv
import numpy as np
from hw_data import TABLE2, VALUE_BINS

RNG = np.random.default_rng(20261217)
N = 400_000
YEARS = 10
R = 0.05
CPI = 1.65
JOB_CASH, JOB_401K = 170_339, 36_750      # paycheck after tax, 401(k) and health premium; 401(k) $24.5k + 50% match
FOUNDER_CASH = 98_229                      # $150k, health premium, no 401(k)
SPEND, A0 = 182_000, 200_000
JOB_SAVE = JOB_CASH + JOB_401K - SPEND     # net worth added per job year (~$25k, mostly 401(k))
FOUNDER_SAVE = FOUNDER_CASH - SPEND        # ~ -$84k per founder year
QUIT_YEARS = 2
LIFE_BOUNDS = [(0, 1), (1, 2), (2, 3), (3, 4), (4, 5), (5, 6), (6, 7), (7, 9), (10, None)]


def draw(scale=1.0, stretch=1.0, n=N):
    p = TABLE2.ravel() / TABLE2.sum()
    cell = RNG.choice(p.size, size=n, p=p)
    vi, li = np.divmod(cell, TABLE2.shape[1])
    x = np.zeros(n)
    for i, (lo, hi) in enumerate(VALUE_BINS):
        m = vi == i
        if hi == 0 or not m.any():
            continue
        if hi is None:
            x[m] = lo * (1 - RNG.random(m.sum())) ** (-1 / 3)
        else:
            lo_ = max(lo, 0.25)
            x[m] = np.exp(RNG.uniform(np.log(lo_), np.log(hi), m.sum()))
    t = np.zeros(n)
    for j, (lo, hi) in enumerate(LIFE_BOUNDS):
        m = li == j
        t[m] = RNG.uniform(lo, hi, m.sum()) if hi else lo + RNG.exponential(3, m.sum())
    return x * 1e6 * CPI * scale, t * stretch


def after_tax(gain, held):
    excl = np.select([held >= 5, held >= 4, held >= 3], [1.0, 0.75, 0.5], 0.0)
    below = np.minimum(gain, 15e6)
    above = np.maximum(gain - 15e6, 0)
    return below * (1 - 0.133 - 0.238 * (1 - excl)) + above * (1 - 0.371)


def stay():
    w = A0
    for _ in range(YEARS):
        w = w * (1 + R) + JOB_SAVE
    return w


def attempt(scale=1.0, stretch=1.0, quit_years=QUIT_YEARS, tw=1.0, signal_rate=None, v=0.5, h=0.3, zombie_cap=4.0):
    """Try a startup; at quit_years judge traction from an imperfect signal.

    Companies resolved before quit_years (died or exited) resolve as in H&W. For the rest, a traction signal
    (e.g. a follow-on round raised within ~2 years) fires with prob tw for eventual winners and fz for eventual
    zeros; fz is set so the signal fires for `signal_rate` of companies still alive at quit_years
    (tw=1, signal_rate=None means perfect foresight: zeros always quit, winners always stay).
    - signal: stay. Winners stay to exit. Zeros (false positives) linger until they die or zombie_cap years.
    - no signal: quit at quit_years, back to the job, keep vested share v of the stake; if the company still
      wins, the payout is v * (1 - h) * X, h = damage from losing a founder.
    """
    x, t = draw(scale, stretch)
    win = x > 0
    alive = t >= quit_years
    if signal_rate is None:
        fz = 0.0
    else:
        pw_, pz_ = (win & alive).mean(), (~win & alive).mean()
        fz = float(np.clip((signal_rate * (pw_ + pz_) - tw * pw_) / pz_, 0, 1))
    sig = np.where(win, RNG.random(N) < tw, RNG.random(N) < fz)
    stays = ~alive | sig
    end = np.where(win, np.where(stays, t, quit_years), np.where(stays, np.minimum(t, zombie_cap), quit_years))
    end = np.where(~alive, t, end)
    cash_amt = np.where(win, after_tax(np.where(stays, x, v * (1 - h) * x), t), 0.0)
    end_year = np.ceil(np.maximum(end, 1e-9)).astype(int)
    exit_year = np.ceil(np.maximum(t, 1e-9)).astype(int)
    W = np.full(N, float(A0))
    for y in range(1, YEARS + 1):
        flow = np.where(end_year >= y, FOUNDER_SAVE, JOB_SAVE)
        W = np.maximum(W * (1 + R) + flow, 0) + np.where(exit_year == y, cash_amt, 0)
    attempt.fz = fz
    return W


if __name__ == "__main__":
    s = stay()
    print(f"stay in job, year {YEARS}: ${s/1e3:.0f}k")
    rows, curves = [], {}
    grid = np.geomspace(1e4, 2e9, 300)
    SPECS = [("hw", dict(tw=0.85, signal_rate=0.45)), ("adj", dict(scale=0.4, stretch=1.75, tw=0.85, signal_rate=0.45)),
             ("hw_perfect", dict()), ("adj_perfect", dict(scale=0.4, stretch=1.75)),
             ("hw_stay_always", dict(quit_years=99)), ("hw_quit3", dict(quit_years=3, tw=0.85, signal_rate=0.45)),
             ("hw_noisy", dict(tw=0.7, signal_rate=0.55)), ("hw_clean", dict(tw=0.95, signal_rate=0.35)),
             ("hw_v0", dict(tw=0.85, signal_rate=0.45, v=0.0)), ("hw_h0", dict(tw=0.85, signal_rate=0.45, h=0.0))]
    for name, kw in SPECS:
        W = attempt(**kw)
        rows.append(dict(model=name, fz=round(attempt.fz, 3), stay_job=round(s), median_attempt=round(np.median(W)),
                         p25=round(np.quantile(W, 0.25)), p_ge_1m=round((W >= 1e6).mean(), 4),
                         p_ge_10m=round((W >= 10e6).mean(), 4), p_ge_100m=round((W >= 100e6).mean(), 4),
                         p_below_stay=round((W < s).mean(), 4), mean_attempt=round(W.mean())))
        Ws = np.sort(W)
        curves[name] = 1 - np.searchsorted(Ws, grid, side="left") / N
        print(rows[-1])
    with open("attempt_summary.csv", "w", newline="") as fh:
        w = csv.DictWriter(fh, fieldnames=list(rows[0])); w.writeheader(); w.writerows(rows)
    with open("attempt_ccdf.csv", "w", newline="") as fh:
        w = csv.writer(fh); keys = ["hw", "adj", "hw_perfect", "adj_perfect"]
        w.writerow(["net_worth"] + [f"p_{k_}" for k_ in keys])
        for i, g in enumerate(grid):
            w.writerow([round(g)] + [round(curves[k_][i], 5) for k_ in keys])
```

### `convexity_chart.py`

```python
"""Chart: ten-year net worth, stay in a $300k FAANG job vs try a VC-backed startup for 2 years then go back.

Data: attempt_summary.csv and attempt_ccdf.csv from trajectories.py (Monte Carlo over Hall & Woodward 2010
Table 2; family of four in SF/NYC whose spending eats the job's take-home; failed founders quit at 2 years and
return to the job; exit cash after 2026 federal + California tax with QSBS; 2026 dollars). One panel: chance of
being worth at least $X after 10 years, log-log, for staying, trying (H&W era) and trying (2020s-adjusted:
payouts x0.4, exits 1.75x slower). Last step: house watermark (style 7), which rebuilds the methods page.
"""
import csv, subprocess, sys
from pathlib import Path
import numpy as np
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.ticker import FixedLocator, NullLocator

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb
HERE = Path(__file__).resolve().parent
OUT_DIR = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUT_DIR / "Unwatermarked graphs/founder_convexity.png"
WM = OUT_DIR / "founder_convexity_wm.png"

pb.apply()
plt.rcParams["text.parse_math"] = False
S = {r["model"]: r for r in csv.DictReader(open(HERE / "attempt_summary.csv"))}
C = list(csv.DictReader(open(HERE / "attempt_ccdf.csv")))
g = np.array([float(r["net_worth"]) for r in C])
hw, adj = S["hw"], S["adj"]
stay = float(hw["stay_job"])
p10, p10a = float(hw["p_ge_10m"]), float(adj["p_ge_10m"])


def k(v):
    return f"${v/1e6:.1f}M" if v >= 1e6 else f"${v/1e3:.0f}k"


fig, ax = plt.subplots(figsize=(11.5, 8.4))
fig.patch.set_facecolor(pb.SURFACE)
fig.subplots_adjust(left=0.10, right=0.95, top=0.70, bottom=0.23)
fig.text(0.04, 0.955, "Two years on a startup buys a 1-in-7 to 1-in-14 shot", fontsize=21, fontweight=700, color=pb.INK)
fig.text(0.04, 0.913, "at never needing a salary again", fontsize=21, fontweight=700, color=pb.INK)
fig.text(0.04, 0.868, f"A $300k FAANG job in SF or NYC leaves a family about {k(stay)} after 10 years, mostly its 401(k).\n"
         f"Try a VC-backed startup for 2 years instead: if there's no traction, go back to the job and end with "
         f"$170k–$310k.\nIf it works, {p10:.0%} of founders ({p10a:.0%} at today's slower, smaller exits) end with $10M+, "
         "enough to out-earn the salary.", fontsize=12.5, color=pb.INK2, va="top", linespacing=1.4)

ax.set_xscale("log"); ax.set_yscale("log")
ax.axvline(10e6, color=pb.RED, lw=1.4, ls=(0, (5, 3)), zorder=1)
ax.plot(g, np.maximum([float(r["p_adj"]) for r in C], 1e-4), color=pb.GRAYS[0], lw=2.6, zorder=2)
ax.plot(g, np.maximum([float(r["p_hw"]) for r in C], 1e-4), color=pb.GRAYS[2], lw=2.6, zorder=3)
ax.plot([1e4, stay, stay], [1, 1, 1e-4], color=pb.NAVY, lw=3.2, zorder=4)
for p, dy in [(p10, 1.13), (p10a, 0.82)]:
    ax.scatter([10e6], [p], s=80, color=pb.RED, zorder=5, edgecolor=pb.SURFACE, lw=1.2)
    ax.text(12.5e6, p * dy, f"{p:.0%}", fontsize=13, fontweight=700, color=pb.INK, va="center")

ax.text(stay * 1.12, 0.55, f"Stay in the job:\nalways about {k(stay)}", fontsize=11.5, fontweight=700, color=pb.INK, va="center")
ax.text(1.15e4, 0.06, "Try a startup, no traction, go back:\nabout $170k–$310k (3 in 4 founders)", fontsize=11, color=pb.INK, va="center")
ax.text(4.0e7, 0.15, "Try a startup,\nHall & Woodward payouts", fontsize=11, color=pb.INK, va="center")
ax.text(1.35e7, 0.0042, "Try a startup,\n2020s-adjusted", fontsize=11, color=pb.INK, va="center")
ax.text(10e6 * 0.88, 0.0016, "Post-economic: $10M\nat 4% = $400k/yr passive,\nabove the $300k salary",
        fontsize=10.5, color=pb.INK2, ha="right", va="center")

ax.set_xlim(1e4, 2e9); ax.set_ylim(1e-3, 1.2)
xt = [1e4, 1e5, 1e6, 1e7, 1e8, 1e9]
ax.xaxis.set_major_locator(FixedLocator(xt)); ax.xaxis.set_minor_locator(NullLocator())
ax.set_xticklabels(["$10k", "$100k", "$1M", "$10M", "$100M", "$1B"], fontsize=11.5)
yt = [1, 0.3, 0.1, 0.03, 0.01, 0.003, 0.001]
ax.yaxis.set_major_locator(FixedLocator(yt)); ax.yaxis.set_minor_locator(NullLocator())
ax.set_yticklabels(["100%", "30%", "10%", "3%", "1%", "0.3%", "0.1%"], fontsize=11.5)
ax.grid(color=pb.GRID, lw=0.8)
for s_ in ax.spines.values():
    s_.set_visible(False)
ax.tick_params(length=0)
ax.set_xlabel("Net worth after 10 years, at least …", fontsize=11.5, color=pb.INK2, labelpad=8)
ax.set_ylabel("Share of people", fontsize=11.5, color=pb.INK2)
fig.text(0.04, 0.735, "Chance of ending year 10 worth at least $X (log-log: a power-law tail is a straight line)",
         fontsize=13, fontweight=700, color=pb.INK)

fig.text(0.04, 0.025, "Simulation on Hall & Woodward (2010, AER) founder payouts, 22,004 US VC-backed companies 1987–2008, 2026 dollars, 5% real return. "
         "Family of four, fully loaded:\n$300k job pays ~$170k cash after tax, 401(k) and health premium, plus $37k/yr into the 401(k) with match; "
         "~$182k/yr spending; $200k start. Founder: $150k salary.\nAt year 2, a traction signal (e.g. a follow-on round) "
         "decides stay or quit; it catches 85% of eventual winners and 30% of eventual zeros, which linger to year 4.\n"
         "Quitters keep half their stake (vested). Exit cash after tax with QSBS. 2020s-adjusted: payouts x0.4, exits 1.75x slower. "
         "Only founders who raise VC.", fontsize=9.2, color=pb.MUTED, va="bottom", linespacing=1.45)

RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, dpi=150, facecolor=pb.SURFACE)
print("wrote", RAW)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", WM)
```
