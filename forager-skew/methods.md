# How many forager men left children, and what the mtDNA:Y gap is made of (individual-based simulation)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-27.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/forager-skew/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `survey.py`

```text
Pool two endpoints across societies: childless share of men and women aged 45+, and the hunting-offspring correlation.
Run: uv run --with numpy,pandas,openpyxl,scipy python survey.py   Writes survey_childless.csv, survey_hunting.csv, survey.json

Childlessness: individual records from Ross et al. 2023 (github.com/ctross/reproductive_skew); rs = surviving offspring (some
groups may report births). Rules set before the refit: forager peoples; 12+ men aged 45+; one sample per people (largest usable);
drop samples that list only parents or couples; flag samples whose zeros look like missing data. The Matsigenka and Mestizo
files are not used, as their terms ask.
Hunting: Zr from the von Rueden & Jaeggi 2016 dataset, one per people: surviving offspring if given, else fertility; plus the
Batek (Kraft 2018), which came later. Random-effects (DerSimonian-Laird) pooling for both, childlessness on the logit scale.
```

### `survey_hunting.py`

```text
Pool hunting-offspring correlations, one value per people (mean of its surviving-offspring effects, else fertility; Ache
studies weighted by n). Batek from Kraft 2018 Table 1: slopes -.20 (SE .13, n 21) and -.17 (.15, n 19), turned into r = z/sqrt(z^2+df)
and averaged. Run after survey.py: uv run --with numpy,pandas,openpyxl python survey_hunting.py
```

### `model2.py`

```text
Version 2 of model.py. Changes, all off when ub = 0, fb = 1.25 and std = 0 (then results match model.py exactly):
 - ub: share of men who stay out of the marriage market for life (sterile, ill, disabled, excluded, unlucky); ubq: how strongly this
   falls on low-status men (correlation). Added because model.py left 7% of older men without surviving children against 16.5% observed.
 - fb: children reaching 15 per woman per period, now varied to match observed family sizes.
 - std: status and fertility traits are re-standardised every generation, so inherited advantage cannot drift upward.
 - extra outputs for people who lived through every period, with 65% child survival (children alive when parents are interviewed).
Individual-based model of forager reproduction with Y and mtDNA genealogies.

Discrete generations of N men and N women reaching age 15, living in D bands. Each generation:
 1. Dispersal: each woman/man moves to a random band with probability mf / mm.
 2. Mortality: men face one pre-marital period, then both sexes face K=3 childbearing periods (~9 years each).
    Women die at rate b per period; men at 1-exp(-(h+v)), h = natural hazard, v = violent hazard = h*sv/(1-sv), where
    sv is the violent share of adult male deaths. A share `cl` of violence is clustered: each band's hazard is
    multiplied by a gamma draw.
 3. Marriage: each period a woman without a living husband (or divorced, prob dv) picks a living man in her band with
    weight exp(s*q) * kap**(current wives): s = pull of male status q, kap = tolerance of polygyny (0 = monogamy while
    single men remain).
  4. Births that survive to 15: Poisson with a lognormal maternal multiplier (CV cvf), 4% of women sterile.
    A share epp of children are sired by a man other than the husband, drawn by status.
 4b. Status also raises surviving children per wife: multiplier exp(bm*q - bm^2/2) (provisioning, kin support).
 5. Band replacement: with probability eps a band dies out and is refounded by half of another band. A share cap of
    its women survive and stay (capture); its men do not. Founders leave as brothers' groups with probability lin.
 6. Next generation: N/D sons and daughters per band drawn from that band's surviving children (local regulation).
    Status passes father to son with correlation rm, maternal multiplier mother to daughter with correlation rf.

Outputs: share of men/women with >=1 child reaching adulthood in the next generation, polygyny, status-RS correlation,
father-son RS correlation, and Ne of Y and mtDNA = mean pairwise coalescence time, found by tracing real genealogies.
```

### `ensemble.py`

```text
Draw parameters from the literature priors and run the model. usage: ensemble.py N_DRAWS OUT.csv SEED [n D G]
```

### `ensemble2.py`

```text
Priors and runner for model2.py. usage: ensemble2.py N OUT.csv SEED [n D G]
```

### `analyze.py`

```text
Weight the prior ensemble by the calibration targets, add the non-demographic factors, condition on the observed ratio.
Writes summary.json, posterior_draws.csv, sensitivity.csv.
```

### `analyze2.py`

```text
Weight the model2 ensemble by the surveyed endpoints; test overfitting. Writes refit.csv, summary2.json, posterior_draws2.csv.
Run after survey.py, survey_hunting.py, ensemble2.py: uv run --with numba,numpy,pandas,scipy,openpyxl python analyze2.py
```

### `scenarios2.py`

```text
Named worlds with the refitted model2, 6 runs each. Base values are medians of the refit's posterior draws.
uv run --with numba,numpy,pandas,scipy python scenarios2.py
```

### `shapley2.py`

```text
Shapley split of log(Ne ratio) over demographic mechanisms, on draws consistent with the observed ratio.
Each draw: one random order of switching mechanisms on, plus its reverse. Refit version (model2; the mating group now includes men outside the market). usage: shapley2.py N_DRAWS SIM_SEED
The draws and orders are the same for every SIM_SEED, so two seeds are exact replicates: their covariance across draws is
the real spread between parameter sets, with run noise removed.
```

### `split2.py`

```text
Accounting of log(2.5). Shapley contributions from replicate runs of the same 60 parameter sets; the spread between parameter
sets is the mean covariance between replicates (run noise cancels). Range = mean +/- 1.645 sd. The endpoints' own uncertainty comes
from bootstrapping the 60 sets. Where the covariance is not clearly above zero, share_lo/hi use the 95th percentile bootstrap
spread instead, so a range is an upper bound rather than zero-width (resolved = False). Shares are of log(2.5).
```

### `robust2.py`

```text
Shares at double the population (more bands), and with family-size spread also fitted. uv run --with numba,numpy,pandas,scipy,openpyxl python robust2.py
```

### `test_model2.py`

```text
Checks on model2: identical to model.py when the new parts are off; new parts behave as arithmetic says. Exit 1 on failure.
```

### `dispersal.py`

```text
Does men staying put raise or lower the whole-population mtDNA:Y ratio? Depends on band extinction and refounding.
```

### `forager_skew_chart.py`

```text
How many forager men left children, and what the mtDNA:Y gap is made of.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/forager_skew_chart.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (summary2.json, scenarios2.csv, split2.csv). Build order: survey.py, survey_hunting.py,
ensemble2.py 1400 prior2.csv 21, analyze2.py, scenarios2.py, shapley2.py 60 1 (and 2, 3), split2.py; simulator in model2.py.

Question. Women's effective population size, read from mtDNA, was about 2.5 times men's, read from the Y chromosome,
between 150,000 and 12,000 years ago (Karmin et al. 2015; Poznik et al. 2013 get 2.1). How many men had to miss out on
children to produce that?

Model. An individual-based simulation of men and women living in bands. Men die at natural plus violent rates; women choose
(or are given) husbands by status, with a limit on extra wives; some men, more often low-status ones, stay out of the marriage
market for life; couples divorce, remarry and have children, more per wife for high-status men; status passes from father to son
and fertility from mother to daughter; people move between bands; bands die out and are refounded. The simulation records real
family trees and measures how far back pairs of Y and mtDNA lines meet, which is what the DNA measures.

Fit. 1,400 parameter sets were drawn from ranges in the literature and weighted toward:
- men aged 45+ with no surviving child: 16.5%, pooled over 10 forager peoples (492 men; individual records in Ross et al. 2023);
  women 7.7% (516 women);
- hunting skill versus number of children: r = .22, pooled over 7 forager peoples (1,067 men; von Rueden & Jaeggi 2016 data plus
  Kraft et al. 2018), allowing for noise in measured skill;
- polygyny (target 11% of married men), women's family size, and parent-child correlations in family size (target .08).
They were then multiplied by generation length, selection on Y and mtDNA, clock error and single-tree luck, and weighted by fit to
the observed 2.5 (90% range 1.8-3.5). Dropping any one people from either pool leaves men's share at 61-62%,
and other choices of samples at 61-63%. The childlessness records set men's share; the hunting data agree but barely move it.

Panel A. Share of people reaching age 15 who had at least one child who also reached 15, in a population of constant size. The top
row is the fitted model with its 90% interval; other rows are named what-if worlds (typical fitted values except as labelled; 6 runs
each). Women's share barely differs between rows, because a passed-over man's would-be wife marries someone else.
Panel B. The contributions to the logarithm of the ratio, as multipliers: Shapley averages for the simulated mechanisms (three
replicates of 60 parameter sets) and fitted means for the genetic ones. The Y-selection bar is an assumed x1-3 range updated by
the fit: its size has never been measured directly.
Writes forager_skew_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
```

### `forager_fit_charts.py`

```text
Two charts of the forager simulation's fit: (1) the endpoints it was matched to, group by group, with sources; (2) the plausible
ranges, the central estimate and what makes up the mtDNA:Y gap.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/fertility/forager_fit_charts.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (survey_childless.csv, survey_hunting.csv, survey.json, summary2.json, split2.csv, prior2.csv,
posterior_draws2.csv, sample_swaps.csv). The model and fit are described in forager_skew_chart.py.

Chart 1, panel A. Men aged 45+ with no surviving child, from the individual records pooled by Ross et al. 2023; the name beside each people is
the ethnographer who supplied the records. Whiskers are 95% Wilson intervals. Hollow dots are other samples of the same people, not used.
Pooled value: random effects on the logit scale. Panel B. Correlation between hunting skill and number of children, one value per people
(average of its surviving-offspring effects, or fertility if that is all there is); 95% intervals from Fisher's z with n - 3. Pooled value:
random effects over seven forager peoples. Panel C. Every quantity the fit was weighted toward, with the fitted model's median and 90%
range. The hunting target is compared after allowing for noise in measured skill (reliability .3-1), so the model's correlation with true
status is higher.
Chart 2, panel A. Distribution of men's and women's shares over 400 draws from the fitted model, smoothed (bandwidth widened
to hide duplicate draws); medians and 90% ranges from the full
weighted set. Panel B. Factors that multiply to the gap: Shapley averages for simulated mechanisms (three replicates of 60 parameter sets),
fitted means for the rest; whiskers are 90% ranges. Dashed whiskers: run noise is too large to pin the range down.
Writes forager_endpoints_wm.png and forager_gap_breakdown_wm.png to ~/Desktop/Recent Projects/Substack Notes/, originals to Unwatermarked graphs/.
```

## Results

### `survey_childless.csv`

| people | sample | use | core | note | mn | m0 | m_pct | m_mean | m_I | wn | w0 | w_pct | w_mean | w_I |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ache | Hill-Ache | 1 | 1 |  | 173 | 31 | 17.900 | 4.210 | 0.560 | 120 | 2 | 1.700 | 5.420 | 0.190 |
| Hiwi | Hill-Hiwi | 1 | 1 |  | 19 | 3 | 15.800 | 2.680 | 0.460 | 28 | 1 | 3.600 | 3.390 | 0.380 |
| !Kung | HowellDraper-Kung | 1 | 1 | women's sterility from disease | 54 | 9 | 16.700 | 2.700 | 0.580 | 76 | 13 | 17.100 | 2.220 | 0.630 |
| !Kung | Marshall-Kung | 0 | 1 | same people | 43 | 6 | 14.000 | 2.230 | 0.480 | 57 | 6 | 10.500 | 2.190 | 0.370 |
| Hadza | BlurtonJones-Hadza | 1 | 1 |  | 93 | 17 | 18.300 | 5.100 | 0.700 | 15 | 0 | 0.000 | 7.000 | 0.140 |
| Hadza | Wood-Hadza | 0 | 1 | 23% of women 45+ at zero vs 0% in other Hadza samples: zeros look like missing data | 105 | 25 | 23.800 | 3.100 | 0.870 | 131 | 30 | 22.900 | 3.150 | 0.640 |
| Hadza | Marlowe-Hadza | 0 | 1 | same people | 37 | 3 | 8.100 | 4.620 | 0.440 | 33 | 0 | 0.000 | 3.360 | 0.210 |
| Hadza | Apicella-Hadza | 0 | 1 | same people; no childless adults 40+; 14 men | 14 | 0 | 0.000 | 6.070 | 0.140 | 10 | 0 | 0.000 | 4.700 | 0.190 |
| Aka | Hewlett-Aka | 1 | 1 |  | 40 | 5 | 12.500 | 3.750 | 0.410 | 39 | 3 | 7.700 | 3.560 | 0.240 |
| BaYaka | Boyette-Bayaka | 0 | 0 | couples: men's and women's records identical | 12 | 0 | 0.000 | 3.500 | 0.300 | 12 | 0 | 0.000 | 3.500 | 0.300 |
| Agta | Headland-SIAAgta | 1 | 1 |  | 43 | 6 | 14.000 | 3.720 | 0.470 | 172 | 8 | 4.700 | 3.640 | 0.380 |
| Agta | Page-Agta1 | 0 | 1 | same people. Slightly more men 45+ than Headland (47 vs 43), so the largest-sample rule should have picked it; Headland was used by mistake. Swaps are in sample_swaps.py | 47 | 1 | 2.100 | 5.230 | 0.210 | 37 | 2 | 5.400 | 5.140 | 0.220 |
| Agta | Page-Agta0 | 0 | 1 | same people; 20 men | 20 | 1 | 5.000 | 4.850 | 0.330 | 11 | 0 | 0.000 | 6.360 | 0.090 |
| Pume | Kramer-Pume | 1 | 1 |  | 18 | 1 | 5.600 | 4.280 | 0.330 | 16 | 1 | 6.200 | 4.060 | 0.100 |
| Alyawarra | Denham-Alyawarra | 1 | 1 |  | 24 | 0 | 0.000 | 4.540 | 0.370 | 18 | 0 | 0.000 | 4.720 | 0.350 |
| Wanindiljaugwa | Rose-Wanindiljaugwa | 1 | 1 |  | 16 | 0 | 0.000 | 3.620 | 0.540 | 16 | 0 | 0.000 | 3.000 | 0.240 |
| Ojibwa | Rogers-Ojibwa | 1 | 1 | genealogy | 12 | 1 | 8.300 | 3.420 | 0.750 | 16 | 5 | 31.200 | 2.120 | 0.880 |
| Meriam | Smith-Meriam | 1 | 0 | modern islanders, part horticultural | 31 | 9 | 29.000 | 3.230 | 1.120 | 62 | 26 | 41.900 | 2.000 | 1.600 |
| Toba | Valeggia-WesternToba | 1 | 0 | settled | 72 | 5 | 6.900 | 5.510 | 0.340 | 74 | 10 | 13.500 | 5.470 | 0.470 |
| Lamalera | Nolin-Lamalera | 1 | 0 | settled whalers | 161 | 7 | 4.300 | 4.570 | 0.230 | 197 | 32 | 16.200 | 4.160 | 0.370 |
| Tsimane | GurvenEtAl-Tsimane | 1 | 0 | horticultural | 401 | 36 | 9.000 | 5.780 | 0.380 | 371 | 24 | 6.500 | 5.870 | 0.300 |
| Xavante | Salzano-Xavante | 1 | 0 | horticultural | 62 | 4 | 6.500 | 3.600 | 0.930 | 44 | 1 | 2.300 | 3.590 | 0.310 |

### `survey_hunting.csv`

| people | Zr | n | forager | k |
|---|---|---|---|---|
| Batek | -0.317 | 21 | 1 | 2 |
| Kubo | -0.102 | 12 | 0 | 1 |
| Ache | 0.163 | 361 | 1 | 3 |
| !Kung | 0.201 | 26 | 1 | 1 |
| Lamalera | 0.208 | 364 | 1 | 2 |
| Dolgan/Nganasan | 0.309 | 142 | 1 | 1 |
| Tsimane | 0.319 | 116 | 0 | 2 |
| Meriam | 0.324 | 98 | 1 | 2 |
| Hadza | 0.378 | 55 | 1 | 3 |
| Piro | 0.482 | 16 | 0 | 1 |
| Achuar | 0.725 | 27 | 0 | 1 |

### `refit.csv`

| fit | ess | share_men | share_women | m0 | w0 | r_stat45 | half_gap | mI | wI | polyg | ub | R_demog |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| neither endpoint | 604 | [0.5, 0.594, 0.66] | [0.701, 0.737, 0.766] | [0.089, 0.182, 0.31] | [0.056, 0.075, 0.106] | [0.26, 0.506, 0.69] | [1.403, 2.053, 3.66] | [0.522, 0.784, 1.265] | [0.316, 0.413, 0.574] | [0.092, 0.169, 0.307] | [0.01, 0.116, 0.273] | [0.69, 1.62, 4.24] |
| childlessness only | 409 | [0.527, 0.606, 0.657] | [0.703, 0.738, 0.766] | [0.117, 0.168, 0.255] | [0.056, 0.075, 0.107] | [0.278, 0.497, 0.671] | [1.43, 1.98, 3.256] | [0.554, 0.732, 1.081] | [0.316, 0.411, 0.575] | [0.097, 0.158, 0.272] | [0.013, 0.101, 0.207] | [0.68, 1.59, 3.8] |
| hunting only | 285 | [0.512, 0.608, 0.676] | [0.707, 0.741, 0.768] | [0.076, 0.165, 0.297] | [0.055, 0.073, 0.107] | [0.229, 0.377, 0.548] | [1.31, 1.649, 2.39] | [0.467, 0.667, 1.021] | [0.308, 0.389, 0.557] | [0.087, 0.163, 0.294] | [0.008, 0.108, 0.272] | [0.65, 1.49, 3.72] |
| BOTH (main) | 209 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.235, 0.382, 0.549] | [1.322, 1.65, 2.264] | [0.536, 0.657, 0.904] | [0.313, 0.389, 0.557] | [0.099, 0.158, 0.269] | [0.024, 0.107, 0.206] | [0.65, 1.47, 3.72] |
| both, childless target 9% | 102 | [0.575, 0.64, 0.702] | [0.714, 0.742, 0.769] | [0.068, 0.109, 0.168] | [0.055, 0.071, 0.104] | [0.226, 0.372, 0.519] | [1.306, 1.561, 1.98] | [0.449, 0.554, 0.734] | [0.307, 0.38, 0.541] | [0.07, 0.131, 0.223] | [0.004, 0.038, 0.114] | [0.52, 1.36, 3.07] |
| both, childless target 24% | 216 | [0.504, 0.579, 0.64] | [0.703, 0.739, 0.765] | [0.143, 0.213, 0.302] | [0.056, 0.076, 0.109] | [0.235, 0.381, 0.564] | [1.376, 1.741, 2.528] | [0.602, 0.782, 1.064] | [0.309, 0.402, 0.559] | [0.112, 0.19, 0.312] | [0.069, 0.166, 0.275] | [0.72, 1.63, 4.12] |
| both, hunting all peoples | 248 | [0.539, 0.615, 0.658] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.074, 0.107] | [0.256, 0.408, 0.58] | [1.416, 1.716, 2.413] | [0.54, 0.672, 0.914] | [0.313, 0.391, 0.558] | [0.097, 0.158, 0.27] | [0.021, 0.105, 0.206] | [0.67, 1.55, 3.78] |
| both, status seen exactly | 60 | [0.534, 0.614, 0.666] | [0.702, 0.739, 0.769] | [0.116, 0.166, 0.249] | [0.056, 0.073, 0.11] | [0.159, 0.278, 0.385] | [1.237, 1.434, 1.675] | [0.522, 0.633, 0.852] | [0.314, 0.387, 0.55] | [0.107, 0.162, 0.26] | [0.039, 0.111, 0.222] | [0.63, 1.38, 3.0] |
| childless without Ache | 201 | [0.545, 0.617, 0.662] | [0.707, 0.741, 0.768] | [0.106, 0.154, 0.23] | [0.056, 0.073, 0.107] | [0.232, 0.382, 0.547] | [1.322, 1.633, 2.253] | [0.522, 0.644, 0.87] | [0.313, 0.388, 0.553] | [0.097, 0.157, 0.264] | [0.017, 0.101, 0.192] | [0.65, 1.47, 3.72] |
| childless without Hiwi | 208 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.113, 0.163, 0.245] | [0.056, 0.073, 0.108] | [0.235, 0.382, 0.548] | [1.322, 1.65, 2.264] | [0.536, 0.657, 0.904] | [0.313, 0.389, 0.557] | [0.099, 0.158, 0.269] | [0.023, 0.107, 0.206] | [0.65, 1.47, 3.72] |
| childless without !Kung | 208 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.112, 0.162, 0.244] | [0.056, 0.073, 0.108] | [0.235, 0.382, 0.548] | [1.322, 1.65, 2.264] | [0.536, 0.657, 0.902] | [0.313, 0.389, 0.557] | [0.098, 0.158, 0.269] | [0.023, 0.107, 0.206] | [0.65, 1.47, 3.72] |
| childless without Hadza | 204 | [0.544, 0.617, 0.661] | [0.706, 0.741, 0.768] | [0.107, 0.159, 0.24] | [0.056, 0.073, 0.108] | [0.232, 0.382, 0.547] | [1.322, 1.645, 2.256] | [0.526, 0.648, 0.883] | [0.313, 0.388, 0.556] | [0.097, 0.158, 0.269] | [0.02, 0.104, 0.199] | [0.65, 1.47, 3.72] |
| childless without Aka | 211 | [0.539, 0.614, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.25] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.652, 2.283] | [0.536, 0.664, 0.908] | [0.312, 0.391, 0.557] | [0.099, 0.16, 0.271] | [0.026, 0.108, 0.208] | [0.66, 1.49, 3.72] |
| childless without Agta | 210 | [0.539, 0.614, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.248] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.65, 2.283] | [0.536, 0.662, 0.906] | [0.312, 0.389, 0.557] | [0.099, 0.16, 0.27] | [0.025, 0.108, 0.208] | [0.66, 1.49, 3.72] |
| childless without Pume | 211 | [0.539, 0.614, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.249] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.65, 2.283] | [0.536, 0.664, 0.907] | [0.312, 0.391, 0.557] | [0.099, 0.16, 0.271] | [0.026, 0.108, 0.208] | [0.66, 1.49, 3.72] |
| childless without Alyawarra | 211 | [0.539, 0.614, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.249] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.65, 2.283] | [0.536, 0.664, 0.906] | [0.312, 0.391, 0.557] | [0.099, 0.16, 0.271] | [0.026, 0.108, 0.208] | [0.66, 1.49, 3.72] |
| childless without Wanindiljaugwa | 210 | [0.539, 0.614, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.248] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.65, 2.283] | [0.536, 0.662, 0.906] | [0.312, 0.39, 0.557] | [0.099, 0.16, 0.27] | [0.026, 0.108, 0.208] | [0.66, 1.49, 3.72] |
| childless without Ojibwa | 210 | [0.539, 0.615, 0.658] | [0.706, 0.741, 0.768] | [0.116, 0.165, 0.248] | [0.056, 0.074, 0.108] | [0.235, 0.382, 0.55] | [1.322, 1.65, 2.283] | [0.536, 0.66, 0.906] | [0.312, 0.389, 0.557] | [0.099, 0.16, 0.27] | [0.025, 0.107, 0.206] | [0.66, 1.48, 3.72] |
| hunting without Batek | 209 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.235, 0.382, 0.549] | [1.322, 1.65, 2.264] | [0.536, 0.657, 0.904] | [0.313, 0.389, 0.557] | [0.099, 0.158, 0.269] | [0.024, 0.107, 0.206] | [0.65, 1.47, 3.72] |
| hunting without Ache | 233 | [0.539, 0.615, 0.658] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.074, 0.108] | [0.243, 0.395, 0.568] | [1.389, 1.685, 2.362] | [0.538, 0.665, 0.909] | [0.313, 0.391, 0.558] | [0.097, 0.158, 0.27] | [0.023, 0.107, 0.206] | [0.67, 1.51, 3.78] |
| hunting without !Kung | 211 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.238, 0.382, 0.551] | [1.322, 1.65, 2.283] | [0.536, 0.657, 0.904] | [0.313, 0.389, 0.557] | [0.099, 0.158, 0.27] | [0.023, 0.107, 0.206] | [0.65, 1.48, 3.72] |
| hunting without Lamalera | 215 | [0.539, 0.615, 0.658] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.238, 0.385, 0.555] | [1.353, 1.656, 2.294] | [0.536, 0.659, 0.906] | [0.313, 0.39, 0.557] | [0.098, 0.158, 0.27] | [0.023, 0.107, 0.206] | [0.66, 1.49, 3.72] |
| hunting without Dolgan/Nganasan | 188 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.226, 0.372, 0.535] | [1.314, 1.614, 2.206] | [0.528, 0.652, 0.891] | [0.313, 0.389, 0.557] | [0.099, 0.16, 0.269] | [0.026, 0.108, 0.206] | [0.65, 1.47, 3.72] |
| hunting without Meriam | 190 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.226, 0.372, 0.535] | [1.314, 1.615, 2.219] | [0.528, 0.652, 0.892] | [0.312, 0.389, 0.557] | [0.099, 0.16, 0.269] | [0.026, 0.107, 0.206] | [0.65, 1.47, 3.72] |
| hunting without Hadza | 191 | [0.539, 0.615, 0.659] | [0.706, 0.741, 0.768] | [0.115, 0.164, 0.245] | [0.056, 0.073, 0.108] | [0.227, 0.373, 0.538] | [1.314, 1.615, 2.225] | [0.535, 0.652, 0.893] | [0.312, 0.389, 0.557] | [0.099, 0.16, 0.269] | [0.026, 0.107, 0.206] | [0.65, 1.47, 3.72] |

### `split2.csv`

| added | log | sem | factor | share | share_lo | share_hi | resolved | lo_5 | lo_95 | hi_5 | hi_95 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| base | -0.004 | 0.008 | 0.996 | -0.004 | -0.036 | 0.028 | False | -0.034 | 0.010 | -0.018 | 0.032 |
| dispersal | -0.030 | 0.017 | 0.970 | -0.033 | -0.192 | 0.126 | True | -0.237 | -0.122 | 0.034 | 0.194 |
| groups | 0.048 | 0.017 | 1.049 | 0.052 | -0.105 | 0.210 | True | -0.152 | -0.039 | 0.131 | 0.268 |
| inherit | 0.148 | 0.030 | 1.159 | 0.161 | -0.218 | 0.540 | True | -0.278 | -0.144 | 0.437 | 0.633 |
| skew | 0.517 | 0.034 | 1.678 | 0.565 | 0.152 | 0.977 | True | 0.092 | 0.229 | 0.859 | 1.082 |
| violence | -0.001 | 0.013 | 0.999 | -0.001 | -0.084 | 0.082 | False | -0.087 | 0.022 | -0.022 | 0.083 |
| movement+groups | 0.014 | 0.019 | 1.014 | 0.015 | -0.170 | 0.200 | False | -0.179 | 0.035 | -0.000 | 0.204 |
| skew+violence | 0.517 | 0.036 | 1.677 | 0.564 | 0.138 | 0.990 | True | 0.076 | 0.218 | 0.864 | 1.092 |
| ysel | 0.650 | 0.000 | 1.916 | 0.709 | 0.128 | 1.155 | True |  |  |  |  |
| mtsel | -0.237 | 0.000 | 0.789 | -0.259 | -0.521 | -0.024 | True |  |  |  |  |
| gen | -0.218 | 0.000 | 0.804 | -0.238 | -0.319 | -0.160 | True |  |  |  |  |
| clock | 0.026 | 0.000 | 1.026 | 0.028 | -0.273 | 0.328 | True |  |  |  |  |
| luck | 0.034 | 0.000 | 1.035 | 0.037 | -0.306 | 0.380 | True |  |  |  |  |

### `scenarios2.csv`

| world | share_men | share_women | m0 | w0 | half_gap | polyg | mI | wI | pre_dead |
|---|---|---|---|---|---|---|---|---|---|
| Typical forager | 0.630 | 0.753 | 0.160 | 0.071 | 1.658 | 0.141 | 0.628 | 0.369 | 0.150 |
| Violence 45% of men's deaths | 0.584 | 0.753 | 0.143 | 0.072 | 1.622 | 0.190 | 0.605 | 0.369 | 0.219 |
| Violence 70% | 0.488 | 0.751 | 0.123 | 0.075 | 1.555 | 0.300 | 0.665 | 0.380 | 0.356 |
| Violence 70% + loose limits on wives | 0.434 | 0.753 | 0.188 | 0.071 | 2.729 | 0.391 | 0.973 | 0.369 | 0.356 |
| Violence 70% + no limit on wives | 0.261 | 0.757 | 0.477 | 0.064 | 12.651 | 0.547 | 3.839 | 0.346 | 0.356 |
| Peace + no limit on wives | 0.298 | 0.758 | 0.585 | 0.059 | 24.020 | 0.485 | 5.950 | 0.329 | 0.150 |
| Monogamy, no status effects, no exclusion | 0.688 | 0.669 | 0.080 | 0.200 | 1.006 | 0.000 | 0.400 | 0.613 | 0.150 |

### `dispersal.csv`

| ep | li | both move | mild | strict |
|---|---|---|---|---|
| 0.000 | 0.000 | 1.440 | 0.990 | 0.560 |
| 0.010 | 0.200 | 1.580 | 1.190 | 0.770 |
| 0.050 | 0.200 | 1.630 | 1.660 | 1.620 |
| 0.050 | 0.600 | 1.690 | 1.600 | 1.730 |
| 0.100 | 0.600 | 1.850 | 2.270 | 2.500 |

### `sample_swaps.csv`

| choice | childless_men | lo | hi | peoples | hunting_r | men | men_lo | men_hi | women |
|---|---|---|---|---|---|---|---|---|---|
| main | 16.500 | 13.400 | 20.100 | 10 | 0.221 | 0.615 | 0.539 | 0.659 | 0.741 |
| Page Agta (what the rule picks) | 15.100 | 11.400 | 19.700 | 10 | 0.221 | 0.619 | 0.548 | 0.665 | 0.741 |
| Page Agta + Marlowe Hadza | 13.200 | 9.500 | 18.200 | 10 | 0.221 | 0.625 | 0.559 | 0.672 | 0.742 |
| Wood Hadza | 17.600 | 14.100 | 21.700 | 10 | 0.221 | 0.610 | 0.534 | 0.658 | 0.741 |
| + Meriam and Lamalera, as in the hunting pool | 14.200 | 10.100 | 19.500 | 12 | 0.221 | 0.622 | 0.551 | 0.666 | 0.742 |
| all 15 peoples | 12.300 | 9.100 | 16.400 | 15 | 0.221 | 0.628 | 0.564 | 0.675 | 0.742 |
| hunting without Meriam and Lamalera | 16.500 | 13.400 | 20.100 | 10 | 0.203 | 0.615 | 0.539 | 0.659 | 0.741 |
| excluded men capped at 15% | 16.500 | 13.400 | 20.100 | 10 | 0.221 | 0.622 | 0.566 | 0.663 | 0.742 |

## Notes and caveats

# Caveats: forager reproductive skew

- **It is a simulation.** The 54-66% range for men covers uncertainty in the inputs, not in the model's form.
- **Revised.** An earlier version of this page gave 66% of men (60-70). It left only 7% of men who lived through adulthood without a
  surviving child. Records from 10 forager peoples show 16.5% (13-20), so the model was refitted.
- **The DNA gap does not measure how many men bred.** Fitting the model to it moves the men's share by under a point. The share
  comes from ethnography.
- **Why some men stay childless is not modeled.** The refit adds a share of men who never enter the marriage market, more often low-status
  ones. That matches the counts but does not say whether the cause is illness, sterility, exclusion or bad luck.
- **Childlessness data vary.** Most samples count living children; some may count births, and some may miss childless men or record
  unknowns as zero. One sample per people is used. Other samples of the same peoples run from 0% to 24% childless men. Swapping them in, or adding settled
  peoples, moves the pooled figure between 12% and 18% and men's share between 61% and 63%. The Agta sample used is not the largest
  available, contrary to the stated rule; the largest gives 15.1% and 62%.
- **The two sources are not independent proof.** The childlessness records set men's share; the hunting data agree but barely move it. The
  hunting pool counts the Meriam and Lamalera as foragers and the childlessness pool does not. Neither source tests the women's figure.
- **Hunting data are small and mostly reputation-based.** The Batek and Kubo show no advantage for better hunters.
- **The split in panel B is loose.** Mating differences are about 57% of the (log) gap, with a 90% range of roughly 15-100%, measured
  against strict monogamy where every man can marry. Selection on the Y is an assumed x1-3 range, never measured directly. With no
  selection on either locus, all demography together covers about 106% of the gap (43-158%).
- **Family sizes are slightly too unequal in the model.** The spread (variance over mean squared) for older men is .66 against a median of
  .51 in the records. Fitting that too moves men's share to 62%.
- **Men staying in their home band** can raise or lower the gap, depending on how often bands died out, which is unknown.
- **Assumed without data:** band extinction rate, wife capture, divorce, extra-pair paternity, size of Y and mtDNA selection.
- **Modern foragers may understate past skew.** The violence rows test that for violence. X-chromosome versus autosome diversity
  implies a female:male ratio of effective sizes near 3 in Africans and near 1 in Europeans. That is not a head count, the two conflict,
  and more than skew affects the measure.
- **Men's spread relative to women's** is 1.65x in the model (1.3-2.2). The surveyed peoples run from 0.9x to 5.0x (median 1.5x), so the model does
  not reproduce the most unequal ones (Hadza, Pumé, Aché).
- **Inherited success may be understated.** The target father-son correlation in family size was .08; the fit reaches .057 (and .029 for
  mother-daughter).
- **Denominator:** people who reached 15, in a population of constant size. Children beyond two per adult are removed at random, standing in
  for the heavier child mortality a flat population needs.
- **Violent deaths are modeled for men only**, though Hiwi women were killed as often as men.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `survey.py`

```python
"""Pool two endpoints across societies: childless share of men and women aged 45+, and the hunting-offspring correlation.
Run: uv run --with numpy,pandas,openpyxl,scipy python survey.py   Writes survey_childless.csv, survey_hunting.csv, survey.json

Childlessness: individual records from Ross et al. 2023 (github.com/ctross/reproductive_skew); rs = surviving offspring (some
groups may report births). Rules set before the refit: forager peoples; 12+ men aged 45+; one sample per people (largest usable);
drop samples that list only parents or couples; flag samples whose zeros look like missing data. The Matsigenka and Mestizo
files are not used, as their terms ask.
Hunting: Zr from the von Rueden & Jaeggi 2016 dataset, one per people: surviving offspring if given, else fertility; plus the
Batek (Kraft 2018), which came later. Random-effects (DerSimonian-Laird) pooling for both, childlessness on the logit scale."""
import json, os
import numpy as np, pandas as pd
D = os.path.expanduser("~/src/revimg/notebooks/us_public_data/ross_reproductive_skew/")
B = D + "raw/Data/Individual-Level Human Data Sets/"
S = [  # people, file, use, note
    ("Ache", "Hill-Ache", 1, ""), ("Hiwi", "Hill-Hiwi", 1, ""), ("!Kung", "HowellDraper-Kung", 1, "women's sterility from disease"),
    ("!Kung", "Marshall-Kung", 0, "same people"), ("Hadza", "BlurtonJones-Hadza", 1, ""), ("Hadza", "Wood-Hadza", 0, "23% of women 45+ at zero vs 0% in other Hadza samples: zeros look like missing data"),
    ("Hadza", "Marlowe-Hadza", 0, "same people"), ("Hadza", "Apicella-Hadza", 0, "same people; no childless adults 40+; 14 men"),
    ("Aka", "Hewlett-Aka", 1, ""), ("BaYaka", "Boyette-Bayaka", 0, "couples: men's and women's records identical"),
    ("Agta", "Headland-SIAAgta", 1, ""), ("Agta", "Page-Agta1", 0, "same people. Slightly more men 45+ than Headland (47 vs 43), so the largest-sample rule should have picked it; Headland was used by mistake. Swaps are in sample_swaps.py"), ("Agta", "Page-Agta0", 0, "same people; 20 men"),
    ("Pume", "Kramer-Pume", 1, ""), ("Alyawarra", "Denham-Alyawarra", 1, ""), ("Wanindiljaugwa", "Rose-Wanindiljaugwa", 1, ""),
    ("Ojibwa", "Rogers-Ojibwa", 1, "genealogy"), ("Meriam", "Smith-Meriam", 1, "modern islanders, part horticultural"),
    ("Toba", "Valeggia-WesternToba", 1, "settled"), ("Lamalera", "Nolin-Lamalera", 1, "settled whalers"),
    ("Tsimane", "GurvenEtAl-Tsimane", 1, "horticultural"), ("Xavante", "Salzano-Xavante", 1, "horticultural")]
CORE = ["Ache", "Hiwi", "!Kung", "Hadza", "Aka", "Agta", "Pume", "Alyawarra", "Wanindiljaugwa", "Ojibwa"]


def load(f, sex):
    d = pd.read_csv(f"{B}{sex}s/{f}-{sex}.csv"); d.columns = [c.strip().lower() for c in d.columns]
    r = [c for c in d.columns if c.startswith("rs")][0]
    return d[["age", r]].rename(columns={r: "rs"}).dropna()


def dl(y, v):
    y, v = np.asarray(y, float), np.asarray(v, float); w = 1 / v; m = (w * y).sum() / w.sum(); Q = (w * (y - m) ** 2).sum()
    t2 = max(0, (Q - len(y) + 1) / (w.sum() - (w ** 2).sum() / w.sum())); w = 1 / (v + t2); m = (w * y).sum() / w.sum()
    return m, w.sum() ** -.5, t2 ** .5


ex = lambda x: 1 / (1 + np.exp(-x))
def pool0(d, s):
    k, n = d[f"{s}0"], d[f"{s}n"]; p = (k + .5) / (n + 1)
    m, se, t = dl(np.log(p / (1 - p)), 1 / (k + .5) + 1 / (n - k + .5))
    return dict(groups=len(d), n=int(n.sum()), pooled=ex(m), lo=ex(m - 1.96 * se), hi=ex(m + 1.96 * se), logit=m, se=se, tau=t,
                new_lo=ex(m - 1.645 * (se**2 + t**2) ** .5), new_hi=ex(m + 1.645 * (se**2 + t**2) ** .5))


if __name__ == "__main__":
    R = []
    for p, f, u, note in S:
        r = dict(people=p, sample=f, use=u, core=int(p in CORE), note=note)
        for s, x in (("m", "Male"), ("w", "Female")):
            d = load(f, x); d = d[d.age >= 45]
            r |= {f"{s}n": len(d), f"{s}0": int((d.rs == 0).sum()), f"{s}_pct": round(100 * (d.rs == 0).mean(), 1), f"{s}_mean": round(d.rs.mean(), 2), f"{s}_I": round(d.rs.var() / d.rs.mean() ** 2, 2)}
        R.append(r)
    R = pd.DataFrame(R); R.to_csv("survey_childless.csv", index=False)
    print(R.drop(columns="note").to_string(index=False))
    U = R[(R.use == 1) & (R.mn >= 12)]; C = U[U.core == 1]; J = {}
    for nm, d in {"core foragers": C, "all listed": U, "core, best-documented (Ache, Hiwi, !Kung, Hadza, Aka, Agta)": C[C.people.isin(CORE[:6])]}.items():
        for s in "mw":
            J[f"{nm} | {s}"] = q = pool0(d, s); print(nm, s, {k: round(v, 3) for k, v in q.items()})
        J[f"{nm} | I"] = i = dict(men=float(d.m_I.median()), women=float(d.w_I.median()), men_mean_children=float(d.m_mean.median()), women_mean_children=float(d.w_mean.median())); print("   medians", i)
    for p in C.people:
        q = pool0(C[C.people != p], "m"); print(f"  without {p:15s} men {q['pooled']:.3f}")
    alt = R[(R.people == "Hadza") | (R.people == "Agta")]
    for f in alt[alt.use == 0]["sample"]:
        p = R.loc[R["sample"] == f, "people"].iloc[0]; q = pool0(pd.concat([C[C.people != p], R[R["sample"] == f]]), "m"); print(f"  {f} instead: men {q['pooled']:.3f}")
    # hunting
    v = pd.read_excel(D + "vonrueden_jaeggi_2016_dataset_copy.xlsx"); h = v[v.StatusType.eq("Hunting") & v.ReproductiveSuccessMeasure.isin(["Surviving Offspring", "Fertility"])]
    print(h[["Population", "DependentVariable", "IndependentVariable", "SubsistenceType", "N", "Zr", "ReproductiveSuccessMeasure"]].round(3).to_string(index=False))
    h.to_csv("survey_hunting_raw.csv", index=False)
    json.dump(J, open("survey.json", "w"), indent=1, default=float)
```

### `survey_hunting.py`

```python
"""Pool hunting-offspring correlations, one value per people (mean of its surviving-offspring effects, else fertility; Ache
studies weighted by n). Batek from Kraft 2018 Table 1: slopes -.20 (SE .13, n 21) and -.17 (.15, n 19), turned into r = z/sqrt(z^2+df)
and averaged. Run after survey.py: uv run --with numpy,pandas,openpyxl python survey_hunting.py"""
import json
import numpy as np, pandas as pd
from survey import dl
h = pd.read_csv("survey_hunting_raw.csv"); h["people"] = h.Population.str.replace(r"\s*\(.*", "", regex=True).str.strip(" '")
rows = []
for p, g in h.groupby("people"):
    s = g[g.ReproductiveSuccessMeasure == "Surviving Offspring"]; s = s if len(s) else g
    n = s.groupby("Population").N.max().sum()
    rows.append(dict(people=p, Zr=np.average(s.Zr, weights=s.N), n=n, forager=int((g.SubsistenceType == "Foraging").all()), k=len(s)))
b = np.mean([np.arctanh(z / np.sqrt(z * z + n - 3)) for z, n in ((-.20 / .13, 21), (-.17 / .15, 19))])
rows.append(dict(people="Batek", Zr=b, n=21, forager=1, k=2)); t = pd.DataFrame(rows).sort_values("Zr"); t.round(3).to_csv("survey_hunting.csv", index=False); print(t.round(3).to_string(index=False))
J = json.load(open("survey.json"))
def go(nm, d):
    m, se, tau = dl(d.Zr, 1 / (d.n - 3).clip(lower=5)); J[nm] = dict(groups=len(d), n=int(d.n.sum()), z=m, se=se, tau=tau, r=float(np.tanh(m)), lo=float(np.tanh(m - 1.96 * se)), hi=float(np.tanh(m + 1.96 * se)))
    print(nm, {k: round(v, 3) for k, v in J[nm].items()})
go("hunting, all peoples", t); go("hunting, foragers", t[t.forager == 1])
for p in t[t.forager == 1].people: go(f"hunting, foragers without {p}", t[(t.forager == 1) & (t.people != p)])
json.dump(J, open("survey.json", "w"), indent=1, default=float)
```

### `model2.py`

```python
"""Version 2 of model.py. Changes, all off when ub = 0, fb = 1.25 and std = 0 (then results match model.py exactly):
 - ub: share of men who stay out of the marriage market for life (sterile, ill, disabled, excluded, unlucky); ubq: how strongly this
   falls on low-status men (correlation). Added because model.py left 7% of older men without surviving children against 16.5% observed.
 - fb: children reaching 15 per woman per period, now varied to match observed family sizes.
 - std: status and fertility traits are re-standardised every generation, so inherited advantage cannot drift upward.
 - extra outputs for people who lived through every period, with 65% child survival (children alive when parents are interviewed).
Individual-based model of forager reproduction with Y and mtDNA genealogies.

Discrete generations of N men and N women reaching age 15, living in D bands. Each generation:
 1. Dispersal: each woman/man moves to a random band with probability mf / mm.
 2. Mortality: men face one pre-marital period, then both sexes face K=3 childbearing periods (~9 years each).
    Women die at rate b per period; men at 1-exp(-(h+v)), h = natural hazard, v = violent hazard = h*sv/(1-sv), where
    sv is the violent share of adult male deaths. A share `cl` of violence is clustered: each band's hazard is
    multiplied by a gamma draw.
 3. Marriage: each period a woman without a living husband (or divorced, prob dv) picks a living man in her band with
    weight exp(s*q) * kap**(current wives): s = pull of male status q, kap = tolerance of polygyny (0 = monogamy while
    single men remain).
  4. Births that survive to 15: Poisson with a lognormal maternal multiplier (CV cvf), 4% of women sterile.
    A share epp of children are sired by a man other than the husband, drawn by status.
 4b. Status also raises surviving children per wife: multiplier exp(bm*q - bm^2/2) (provisioning, kin support).
 5. Band replacement: with probability eps a band dies out and is refounded by half of another band. A share cap of
    its women survive and stay (capture); its men do not. Founders leave as brothers' groups with probability lin.
 6. Next generation: N/D sons and daughters per band drawn from that band's surviving children (local regulation).
    Status passes father to son with correlation rm, maternal multiplier mother to daughter with correlation rf.

Outputs: share of men/women with >=1 child reaching adulthood in the next generation, polygyny, status-RS correlation,
father-son RS correlation, and Ne of Y and mtDNA = mean pairwise coalescence time, found by tracing real genealogies.
"""
import math
import numpy as np
from numba import njit

NAMES = ["s", "kap", "dv", "epp", "sv", "cl", "h", "cvf", "rm", "rf", "eps", "cap", "lin", "mf", "mm", "bm", "ub", "ubq", "fb", "std"]


@njit(cache=True, nogil=True)
def pick(w, n):
    t = 0.0
    for i in range(n):
        t += w[i]
    if t <= 0:
        return -1
    u = np.random.random() * t
    for i in range(n):
        u -= w[i]
        if u <= 0:
            return i
    return n - 1


@njit(cache=True, nogil=True)
def bandsort(b, D):
    """Indices grouped by band, in random order within band (counting sort of a shuffle)."""
    N = len(b)
    c = np.zeros(D + 1, np.int64)
    for i in range(N):
        c[b[i] + 1] += 1
    c = np.cumsum(c)
    o = np.empty(N, np.int64)
    for i in np.random.permutation(N):
        o[c[b[i]]] = i
        c[b[i]] += 1
    return o


@njit(cache=True, nogil=True)
def ncut(u):
    """Upper-tail normal quantile by bisection."""
    a, b = -8.0, 8.0
    for _ in range(60):
        c = (a + b) / 2
        if 0.5 * math.erfc(c / 1.4142135623730951) > u:
            a = c
        else:
            b = c
    return a


@njit(cache=True, nogil=True)
def run(p, n, D, G, burn, seed, npairs, sw=-1, mm2=0.0, mf2=1.0):
    """Returns stats vector (see STATS) for parameter vector p.
    If sw >= 0, dispersal switches to mm2/mf2 at generation sw and coalescence is measured within bands at the end
    (Guyon et al. 2024 scenario 1); otherwise pairs come from the whole population, as in Karmin's global sample."""
    np.random.seed(seed)
    s, kap, dv, epp, sv, cl, h, cvf, rm, rf, eps, cap, lin, mf, mm, bm_, ub, ubq, fb, std = p
    N, K = n * D, 3
    qm, qf = np.random.normal(0, 1, N), np.random.normal(0, 1, N)
    pm, pf = np.zeros((G, N), np.int32), np.zeros((G, N), np.int32)
    fa_prev = np.arange(N).astype(np.int32)                    # each man's father, for grouping brothers
    pr_prev, prf_prev = np.zeros(N), np.zeros(N)
    sg = np.sqrt(np.log(1 + cvf ** 2))
    v = h * sv / (1 - sv)
    M = 60 * n
    # children of band b: [sex, b, x]; sex 0 = sons, 1 = daughters
    cf, cm = np.zeros((2, D, M), np.int32), np.zeros((2, D, M), np.int32)
    nc = np.zeros((2, D), np.int64)
    acc = np.zeros(32)
    ucut = ncut(ub) if ub > 0 else 99.0
    w, idx = np.zeros(N), np.zeros(N, np.int32)
    for g in range(G):
        if g == sw:
            mm, mf = mm2, mf2
        bm, bf = np.zeros(N, np.int32), np.zeros(N, np.int32)
        for i in range(N):
            bm[i] = np.random.randint(D) if np.random.random() < mm else i // n
            bf[i] = np.random.randint(D) if np.random.random() < mf else i // n
        hz = np.empty(D)
        for b in range(D):
            hz[b] = h + v * ((1 - cl) + cl * np.random.gamma(0.5, 2.0))
        alive, falive = np.ones(N, np.bool_), np.ones(N, np.bool_)
        wives, ever, maxw = np.zeros(N, np.int32), np.zeros(N, np.int32), np.zeros(N, np.int32)
        hus = -np.ones(N, np.int32)
        prm, prf = np.zeros(N), np.zeros(N)   # children produced
        xm, xf = np.zeros(N), np.zeros(N)     # expected children, for the interview-age counts
        outm = np.zeros(N, np.bool_)
        if ub > 0:
            for i in range(N):
                outm[i] = -ubq * qm[i] + np.sqrt(1 - ubq * ubq) * np.random.normal() > ucut
        pull = np.exp(s * qm)
        nc[:] = 0
        for i in range(N):                    # pre-marital period, men only (they marry later)
            if np.random.random() < 1 - np.exp(-hz[bm[i]]):
                alive[i] = False
        predead = N - alive.sum()
        ordm, ordf = bandsort(bm, D), bandsort(bf, D)
        for k in range(K):
            for i in range(N):
                if k > 0 and alive[i] and np.random.random() < 1 - np.exp(-hz[bm[i]]):
                    alive[i] = False
            for j in range(N):
                if falive[j] and np.random.random() < 1 - np.exp(-h * (0.5 if k == 0 else 1.0)):
                    falive[j] = False
                    if hus[j] >= 0:
                        wives[hus[j]] -= 1
                        hus[j] = -1
                if falive[j] and hus[j] >= 0 and (not alive[hus[j]] or np.random.random() < dv):
                    wives[hus[j]] -= 1
                    hus[j] = -1
            im = jf = 0
            if g >= burn and k > 0:             # polygyny as a census would see it: living husbands
                mar = pol = 0
                for i in range(N):
                    if alive[i] and wives[i] >= 1:
                        mar += 1
                        pol += wives[i] >= 2
                acc[3] += pol / max(1, mar) / (K - 1)
            for b in range(D):
                c = 0
                while im < N and bm[ordm[im]] == b:
                    if alive[ordm[im]] and not outm[ordm[im]]:
                        idx[c] = ordm[im]
                        c += 1
                    im += 1
                while jf < N and bf[ordf[jf]] == b:
                    j = ordf[jf]
                    jf += 1
                    if c == 0 or not falive[j]:
                        continue
                    if hus[j] < 0:
                        for x in range(c):
                            i = idx[x]
                            w[x] = pull[i] if wives[i] == 0 else pull[i] * kap ** wives[i]
                        x = pick(w, c)
                        if x < 0:             # strict monogamy and no single man left
                            continue
                        i = idx[x]
                        hus[j] = i
                        wives[i] += 1
                        ever[i] += 1
                        maxw[i] = max(maxw[i], wives[i])
                    lam = 0.0 if j % 25 == 24 else fb * np.exp(sg * qf[j] - sg * sg / 2 + bm_ * qm[hus[j]] - bm_ * bm_ / 2)
                    xm[hus[j]] += lam
                    xf[j] += lam
                    for _ in range(np.random.poisson(lam)):
                        f = hus[j]
                        if epp > 0 and np.random.random() < epp:
                            for x in range(c):
                                w[x] = pull[idx[x]]
                            f = idx[pick(w, c)]
                        sx = np.random.randint(2)
                        if nc[sx, b] < M:
                            cf[sx, b, nc[sx, b]] = f
                            cm[sx, b, nc[sx, b]] = j
                            nc[sx, b] += 1
                        prm[f] += 1
                        prf[j] += 1
        # next generation
        nqm, nqf = np.empty(N), np.empty(N)
        rsm, rsf = np.zeros(N), np.zeros(N)
        for b in range(D):
            empty = nc[0, b] == 0 or nc[1, b] == 0
            dead = empty or (eps > 0 and np.random.random() < eps)
            src = b
            clan = False
            if dead:
                while True:
                    src = np.random.randint(D)
                    if nc[0, src] > 0 and nc[1, src] > 0 and (src != b or D == 1):
                        break
                clan = np.random.random() < lin
            for sx in range(2):
                m = nc[sx, src]
                pool = np.random.permutation(m)
                lim = m
                if dead:
                    lim = max(1, m // 2)      # founders are half the source band's children
                    if clan and sx == 0:      # a clan split: boys leave grouped by paternal grandfather
                        key = np.empty(m)
                        lab = np.random.random(N)
                        for x in range(m):
                            key[x] = lab[fa_prev[cf[0, src, x]]] + 1e-7 * np.random.random()
                        pool = np.argsort(key)
                sub = pool[:lim][np.random.permutation(lim)]
                own = np.random.permutation(max(1, nc[sx, b]))
                for x in range(n):
                    use, y = src, (sub[x] if x < lim else sub[np.random.randint(lim)])
                    if dead and not empty and sx == 1 and np.random.random() < cap:
                        use, y = b, (own[x] if x < nc[1, b] else np.random.randint(nc[1, b]))
                    f, j = cf[sx, use, y], cm[sx, use, y]
                    rsm[f] += 1
                    rsf[j] += 1
                    if sx == 0:
                        pm[g, b * n + x] = f
                        nqm[b * n + x] = rm * qm[f] + np.sqrt(1 - rm * rm) * np.random.normal()
                    else:
                        pf[g, b * n + x] = j
                        nqf[b * n + x] = rf * qf[j] + np.sqrt(1 - rf * rf) * np.random.normal()
        if g >= burn:
            acc[0] += 1
            acc[1] += np.mean(rsm > 0)
            acc[2] += np.mean(rsf > 0)
            acc[4] += np.mean(ever == 0)
            # completed fertility among those who lived through every period (what ethnographers record)
            a = prm[alive]
            c2 = prf[falive]
            if len(a) > 5 and len(c2) > 5 and a.mean() > 0:
                # rescale from children surviving to 15 to live births: 57% survive (Gurven & Kaplan 2007)
                acc[5] += a.var() / a.mean() ** 2 - (1 - 0.57) / a.mean()
                acc[6] += c2.var() / c2.mean() ** 2 - (1 - 0.57) / c2.mean()
                q = qm[alive]
                if q.std() > 0 and a.std() > 0:
                    acc[7] += np.corrcoef(q, a)[0, 1]
                acc[11] += 1
                acc[12] += np.mean(a == 0)
            acc[8] += predead / N
            if std > 0 and len(a) > 5 and len(c2) > 5:
                im_, if_ = np.zeros(N), np.zeros(N)
                for i in range(N):
                    im_[i] = prm[i] + np.random.poisson(xm[i] * 0.14)
                    if_[i] = prf[i] + np.random.poisson(xf[i] * 0.14)
                a2, f2, q2 = im_[alive], if_[falive], qm[alive]
                if a2.std() > 0 and a2.mean() > 0 and f2.mean() > 0:
                    acc[20] += 1
                    acc[21] += np.mean(a2 == 0)
                    acc[22] += np.mean(f2 == 0)
                    acc[23] += a2.var() / a2.mean() ** 2
                    acc[24] += f2.var() / f2.mean() ** 2
                    acc[25] += a2.mean()
                    acc[26] += f2.mean()
                    acc[27] += np.corrcoef(q2, a2)[0, 1]
                    md = np.median(q2)
                    acc[28] += a2[q2 >= md].sum()
                    acc[29] += a2[q2 < md].sum()
            fs = 0.0
            if g > burn:
                x, y = pr_prev[pm[g - 1]][alive], prm[alive]
                if len(x) > 5 and x.std() > 0 and y.std() > 0:
                    fs = np.corrcoef(x, y)[0, 1]
            acc[9] += fs
            if g > burn:
                x, y = prf_prev[pf[g - 1]][falive], prf[falive]
                if len(x) > 5 and x.std() > 0 and y.std() > 0:
                    acc[14] += np.corrcoef(x, y)[0, 1]
            acc[10] += rsm.var() / rsm.mean() ** 2
            acc[13] += rsf.var() / rsf.mean() ** 2
        pr_prev = prm
        prf_prev = prf
        fa_prev = pm[g].copy()
        if std > 0:
            nqm = (nqm - nqm.mean()) / nqm.std()
            nqf = (nqf - nqf.mean()) / nqf.std()
        qm, qf = nqm, nqf
    # mean pairwise coalescence time from the recorded genealogies
    T = np.zeros(2)
    cens = np.zeros(2)
    for a in range(2):
        P = pm if a == 0 else pf
        for _ in range(npairs):
            t0 = np.random.randint(G // 3, G)
            i, j = np.random.randint(N), np.random.randint(N)
            while j == i:
                j = np.random.randint(N)
            if sw >= 0:                       # newest generation, two people from the same band
                t0 = G - 1
                j = (i // n) * n + np.random.randint(n)
                while j == i:
                    j = (i // n) * n + np.random.randint(n)
            t = 0
            g = t0
            while i != j and g >= 0:
                i, j = P[g, i], P[g, j]
                g -= 1
                t += 1
            cens[a] += i != j
            T[a] += t
    out = np.zeros(24)
    k = acc[0]
    out[:16] = np.array([T[0] / npairs, T[1] / npairs, acc[1] / k, acc[2] / k, acc[3] / k, acc[4] / k,
                       acc[5] / max(1, acc[11]), acc[6] / max(1, acc[11]), acc[7] / max(1, acc[11]), acc[8] / k,
                       acc[9] / k, acc[10] / k, cens.max() / npairs, acc[12] / max(1, acc[11]), acc[13] / k, acc[14] / k])
    z = max(1, acc[20])
    for i in range(7):
        out[16 + i] = acc[21 + i] / z
    out[23] = acc[28] / max(1, acc[29])
    return out


STATS = ["neY", "neMt", "share_men", "share_women", "polyg", "never_wed", "Im", "If", "r_status", "pre_dead",
         "r_father_son", "Im_kept", "censored", "childless_old_men", "If_kept", "r_mother_dau",
         "m0", "w0", "mI", "wI", "mMean", "wMean", "r_stat45", "half_gap"]
```

### `ensemble.py`

```python
"""Draw parameters from the literature priors and run the model. usage: ensemble.py N_DRAWS OUT.csv SEED [n D G]"""
import sys
from multiprocessing import Pool
import numpy as np
import pandas as pd
import model as m

U = lambda r, a, b: r.uniform(a, b)
L = lambda r, a, b: float(np.exp(r.uniform(np.log(a), np.log(b))))
PRIOR = dict(  # see assumptions.md for sources
    s=(U, 0, 2.0), kap=(L, .003, .4), dv=(U, .05, .6), epp=(U, 0, .10), sv=(L, .04, .55), cl=(U, 0, 1), h=(U, .11, .18),
    cvf=(U, 0, .45), rm=(U, 0, .9), rf=(U, 0, .9), eps=(L, .002, .10), cap=(U, 0, .8), lin=(U, 0, .6), mf=(U, .2, .9),
    mm=(U, .1, .8), bm=(U, 0, .45))


def one(a):
    p, seed, n, D, G = a
    return m.run(np.array([p[k] for k in m.NAMES], float), n, D, G, 200, seed, 4000)


def runall(ps, n=25, D=12, G=6000, seed=1, procs=7):
    with Pool(procs) as pool:
        o = pool.map(one, [(p, seed * 100003 + i, n, D, G) for i, p in enumerate(ps)], chunksize=8)
    d = pd.DataFrame(ps).join(pd.DataFrame(np.array(o), columns=m.STATS))
    d["R"] = d.neMt / d.neY
    return d


def draw(N, seed):
    r = np.random.default_rng(seed)
    return [{k: f(r, a, b) for k, (f, a, b) in PRIOR.items()} for _ in range(N)]


if __name__ == "__main__":
    N, out, seed = int(sys.argv[1]), sys.argv[2], int(sys.argv[3])
    dims = [int(x) for x in sys.argv[4:7]] or [25, 12, 6000]
    runall(draw(N, seed), *dims, seed=seed).to_csv(out, index=False)
```

### `ensemble2.py`

```python
"""Priors and runner for model2.py. usage: ensemble2.py N OUT.csv SEED [n D G]"""
import sys
from multiprocessing import Pool
import numpy as np, pandas as pd
import model2 as m, ensemble as e
PRIOR = {**e.PRIOR, "ub": (e.U, 0, .30), "ubq": (e.U, 0, .9), "fb": (e.U, .85, 1.4), "std": (e.U, 1, 1)}


def one(a):
    p, seed, n, D, G = a
    return m.run(np.array([p[k] for k in m.NAMES], float), n, D, G, 200, seed, 4000)


def runall(ps, n=25, D=12, G=6000, seed=1, procs=7):
    with Pool(procs) as pool:
        o = pool.map(one, [(p, seed * 100003 + i, n, D, G) for i, p in enumerate(ps)], chunksize=8)
    return pd.DataFrame(ps).join(pd.DataFrame(np.array(o), columns=m.STATS))


if __name__ == "__main__":
    N, out, seed = int(sys.argv[1]), sys.argv[2], int(sys.argv[3]); r = np.random.default_rng(seed)
    ps = [{k: f(r, a, b) for k, (f, a, b) in PRIOR.items()} for _ in range(N)]
    dims = [int(x) for x in sys.argv[4:7]] or [25, 12, 6000]
    runall(ps, *dims, seed=seed).to_csv(out, index=False)
```

### `analyze.py`

```python
"""Weight the prior ensemble by the calibration targets, add the non-demographic factors, condition on the observed ratio.
Writes summary.json, posterior_draws.csv, sensitivity.csv."""
import json
import sys
import numpy as np
import pandas as pd
import ensemble as e

M = 300_000
OBS_MU, OBS_SD = np.log(2.5), np.log(3.5 / 2.5) / 1.645
r = np.random.default_rng(5)
P = list(e.PRIOR)
LOGP = [k for k, v in e.PRIOR.items() if v[0] is e.L]


def feats(d):
    X = d[P].copy()
    for k in LOGP:
        X[k] = np.log(X[k])
    X = (X - X.mean()) / X.std()
    X["Im_kept"], X["If_kept"] = np.log(d.Im_kept), np.log(d.If_kept)
    X["fs"], X["md"] = d.r_father_son, d.r_mother_dau
    A = X.values
    q = [A] + [A[:, [i]] * A[:, i:] for i in range(A.shape[1])]
    return np.column_stack([np.ones(len(A))] + q)


def ridge(X, y, lam=20.0):
    m, s = X[:, 1:].mean(0), X[:, 1:].std(0) + 1e-12
    Z = (X[:, 1:] - m) / s
    b = np.linalg.solve(Z.T @ Z + lam * np.eye(Z.shape[1]), Z.T @ (y - y.mean()))
    return lambda Q: y.mean() + (Q[:, 1:] - m) / s @ b


def smooth(d, y):
    """Smoothed values and 10-fold CV R2; a single run's coalescence times are noisy."""
    X, cv = feats(d), np.zeros(len(d))
    f = r.permutation(len(d)) % 10
    for k in range(10):
        cv[f == k] = ridge(X[f != k], y[f != k])(X[f == k])
    return ridge(X, y)(X), 1 - np.var(y - cv) / np.var(y), np.std(y - cv)


def norm(x, m, s):
    return np.exp(-0.5 * ((x - m) / s) ** 2)


def calib(d):
    w = norm(np.log(d.polyg + 1e-3), np.log(.11), .6)
    rel = np.linspace(.3, 1, 15)                 # status is measured with error: true r = observed / sqrt(reliability)
    w = w * np.mean([norm(d.r_status * np.sqrt(x), .18, .07) for x in rel], axis=0)
    return (w * norm(d.r_father_son, .08, .08) * norm(d.r_mother_dau, .08, .08)).values


def q(x, w=None):
    x = np.asarray(x, float)
    if w is None:
        w = np.ones(len(x))
    o = np.argsort(x); c = np.cumsum(w[o]) / w.sum()
    return [round(float(x[o][np.searchsorted(c, p)]), 3) for p in (.05, .5, .95)]


def main(src="prior.csv", tag="", variant=""):
    d = pd.read_csv(src)
    lR, r2, resid = smooth(d, np.log(d.neMt / d.neY).values)
    d["R_s"] = np.exp(lR)
    w = calib(d)
    S = {"n": len(d), "ess_calib": round(w.sum() ** 2 / (w ** 2).sum()), "emulator_cv_r2": round(r2, 3),
         "single_run_noise_sd": round(resid, 3)}
    if variant == "maleline":      # strong inheritance in men (father-son r near .2), little in women
        w = w / norm(d.r_father_son, .08, .08).values * norm(d.r_father_son, .20, .05).values * norm(d.r_mother_dau, 0, .03).values
    if variant == "violent":       # violence behind over 30% of adult men's deaths
        w = w * (d.sv > .30).values
    S["ess_calib"] = round(w.sum() ** 2 / (w ** 2).sum())
    d["w"] = w
    i = r.choice(len(d), M, p=w / w.sum())
    lu = lambda a, b: r.uniform(np.log(a), np.log(b), M)
    F = {"gen": lu(.74, .87), "ysel": lu(1, 3), "mtsel": lu(.6, 1), "clock": r.normal(0, np.log(1.33) / 1.645, M),
         "luck": r.normal(0, .20, M)}
    if variant == "noysel":        # no selection on either single-parent locus
        F["ysel"] = F["mtsel"] = np.zeros(M)
    tot = lR[i] + sum(F.values())
    wo = norm(tot, OBS_MU, OBS_SD)
    S["ess_obs"] = round(wo.sum() ** 2 / (wo ** 2).sum())
    g = d.iloc[i].reset_index(drop=True)
    g["br"] = g.share_men / g.share_women
    for name, x in dict(share_men=g.share_men, share_women=g.share_women, men_per_woman=g.br, R_demog=np.exp(lR[i]),
                        R_total=np.exp(tot), polyg=g.polyg, r_status=g.r_status, r_father_son=g.r_father_son,
                        r_mother_dau=g.r_mother_dau, never_wed=g.never_wed, pre_dead=g.pre_dead, Im=g.Im, If=g.If,
                        ImIf=g.Im / g.If, childless_old_men=g.childless_old_men, sv=g.sv, eps=g.eps, rm=g.rm,
                        ysel=np.exp(F["ysel"]), mtsel=np.exp(F["mtsel"]), nongen=np.exp(tot - lR[i])).items():
        S[name] = {"before": q(x), "after": q(x, wo)}
    S["direct_skew"] = {"before": q((g.Im_kept + .5) / (g.If_kept + .5)), "after": q((g.Im_kept + .5) / (g.If_kept + .5), wo)}
    S["P_men_below_40pct_after"] = float((wo * (g.share_men < .4)).sum() / wo.sum())
    S["P_ratio_below_half_after"] = float((wo * (g.br < .5)).sum() / wo.sum())
    # demographic share of log(total raising the ratio)
    S["demog_share_of_log_ratio"] = q((lR[i] / OBS_MU), wo)
    S["direct_skew_share_of_log_ratio"] = q(np.log((g.Im_kept + .5) / (g.If_kept + .5)) / OBS_MU, wo)
    S["factor_shares"] = {k: q(v / OBS_MU, wo) for k, v in F.items()}
    S["mean_log_after"] = {k: round(float((wo * v).sum() / wo.sum()), 3) for k, v in {**F, "demog": lR[i], "total": tot}.items()}
    # sensitivity: rank correlation and low/high-decile means
    rows = []
    X = pd.concat([g[P], pd.DataFrame({k: np.exp(v) for k, v in F.items()})], axis=1)
    for k in X:
        lo, hi = np.quantile(X[k], [.1, .9])
        a, b = X[k] <= lo, X[k] >= hi
        rows.append(dict(input=k, low=lo, high=hi, ratio_low=np.exp(tot[a].mean()), ratio_high=np.exp(tot[b].mean()),
                         men_low=g.share_men[a].mean(), men_high=g.share_men[b].mean(),
                         rank_r_ratio=pd.Series(tot).corr(X[k], method="spearman"),
                         rank_r_men=g.share_men.corr(X[k], method="spearman")))
    s = pd.DataFrame(rows).sort_values("rank_r_ratio", key=abs, ascending=False)
    s.round(3).to_csv(f"sensitivity{tag}.csv", index=False)
    j = r.choice(M, 400, p=wo / wo.sum())
    g.loc[j, P].to_csv(f"posterior_draws{tag}.csv", index=False)
    json.dump(S, open(f"summary{tag}.json", "w"), indent=1)
    for k, v in S.items():
        print(f"{k:28s}", v)
    print(s.round(2).to_string(index=False))


if __name__ == "__main__":
    main(*sys.argv[1:])
```

### `analyze2.py`

```python
"""Weight the model2 ensemble by the surveyed endpoints; test overfitting. Writes refit.csv, summary2.json, posterior_draws2.csv.
Run after survey.py, survey_hunting.py, ensemble2.py: uv run --with numba,numpy,pandas,scipy,openpyxl python analyze2.py"""
import json, sys
import numpy as np, pandas as pd
import analyze as A, ensemble as e
from survey import pool0
from ensemble2 import PRIOR
A.P = P = [k for k in PRIOR if k != "std"]; norm, q = A.norm, A.q
lg = lambda p: np.log((p + .002) / (1 - p + .002))
d = pd.read_csv("prior2.csv"); J = json.load(open("survey.json")); H, C = pd.read_csv("survey_hunting.csv"), pd.read_csv("survey_childless.csv")
C = C[(C.use == 1) & (C.core == 1) & (C.mn >= 12)]
from survey import dl
hz = lambda t: dl(t.Zr, 1 / (t.n - 3).clip(lower=5))[0]
base = lambda: (norm(np.log(d.polyg + 1e-3), np.log(.11), .6) * norm(d.r_father_son, .08, .08) * norm(d.r_mother_dau, .08, .08) * norm(d.wMean, 3.6, .5) * norm(lg(d.w0), -2.49, .5)).values
T0 = lambda m=J["core foragers | m"]["logit"], sd=.35: norm(lg(d.m0), m, sd).values
rel = np.linspace(.3, 1, 15)
TH = lambda r=J["hunting, foragers"]["r"], sd=.07: np.mean([norm(d.r_stat45 * np.sqrt(x), r, sd) for x in rel], axis=0)
lR, r2, noise = A.smooth(d.assign(neMt=d.neMt, neY=d.neY), np.log(d.neMt / d.neY).values)
F = {"neither endpoint": base(), "childlessness only": base() * T0(), "hunting only": base() * TH(), "BOTH (main)": base() * T0() * TH(),
     "both, childless target 9%": base() * T0(lg(.09)) * TH(), "both, childless target 24%": base() * T0(lg(.24)) * TH(),
     "both, hunting all peoples": base() * T0() * TH(J["hunting, all peoples"]["r"]), "both, status seen exactly": base() * T0() * norm(d.r_stat45, .22, .07).values}
F |= {f"childless without {p}": base() * T0(pool0(C[C.people != p], "m")["logit"]) * TH() for p in C.people}
f = H[H.forager == 1]; F |= {f"hunting without {p}": base() * T0() * TH(float(np.tanh(hz(f[f.people != p])))) for p in f.people}
rows = []
for k, w in F.items():
    r = {"fit": k, "ess": round(w.sum() ** 2 / (w ** 2).sum())}
    for c in ("share_men", "share_women", "m0", "w0", "r_stat45", "half_gap", "mI", "wI", "polyg", "ub"): r[c] = q(d[c], w)
    r["R_demog"] = [round(float(np.exp(x)), 2) for x in q(lR, w)]; rows.append(r)
t = pd.DataFrame(rows); t.to_csv("refit.csv", index=False); pd.set_option("display.width", 300, "display.max_colwidth", 40)
show = t.copy()
for c in show.columns[2:]: show[c] = show[c].map(lambda x: f"{x[1]:.2f} ({x[0]:.2f}-{x[2]:.2f})")
print(show.drop(columns=["w0", "polyg", "ub"]).to_string(index=False)); print("emulator CV R2", round(r2, 3), "noise", round(noise, 3))
M, r = 300_000, np.random.default_rng(6); w = F["BOTH (main)"]; i = r.choice(len(d), M, p=w / w.sum()); lu = lambda a, b: r.uniform(np.log(a), np.log(b), M)
G = {"gen": lu(.74, .87), "ysel": lu(1, 3), "mtsel": lu(.6, 1), "clock": r.normal(0, np.log(1.33) / 1.645, M), "luck": r.normal(0, .20, M)}
S = {"n": len(d), "ess": rows[3]["ess"], "emulator_cv_r2": round(r2, 3)}; g = d.iloc[i].reset_index(drop=True)
for tag, sel in (("", 1), ("_noysel", 0)):
    tot = lR[i] + sum(v * (sel if k in ("ysel", "mtsel") else 1) for k, v in G.items()); wo = norm(tot, A.OBS_MU, A.OBS_SD)
    for c in ("share_men", "share_women", "polyg", "m0", "w0", "half_gap", "mI", "wI", "r_father_son", "r_mother_dau", "ub", "never_wed", "pre_dead"): S[c + tag] = {"before": q(g[c]), "after": q(g[c], wo)}
    S["R_demog" + tag] = {"before": q(np.exp(lR[i])), "after": q(np.exp(lR[i]), wo)}; S["R_total" + tag] = {"before": q(np.exp(tot)), "after": q(np.exp(tot), wo)}
    S["demog_share" + tag] = q(lR[i] / A.OBS_MU, wo)
    S["direct_skew" + tag] = {"after": q((g.Im_kept + .5) / (g.If_kept + .5), wo)}
    S["P_men_below_40pct" + tag] = float((wo * (g.share_men < .4)).sum() / wo.sum())
    if sel:
        S["mean_log_after"] = {k: round(float((wo * v).sum() / wo.sum()), 3) for k, v in {**G, "demog": lR[i]}.items()}
        S["factor_shares"] = {k: q(v / A.OBS_MU, wo) for k, v in G.items()}
        g.loc[r.choice(M, 400, p=wo / wo.sum()), P + ["std"]].to_csv("posterior_draws2.csv", index=False)
json.dump(S, open("summary2.json", "w"), indent=1)
for k, v in S.items(): print(f"{k:24s}", v)
```

### `scenarios2.py`

```python
"""Named worlds with the refitted model2, 6 runs each. Base values are medians of the refit's posterior draws.
uv run --with numba,numpy,pandas,scipy python scenarios2.py"""
import pandas as pd, ensemble2 as e
if __name__ == "__main__":
    T = pd.read_csv("posterior_draws2.csv").median().to_dict()
    W = {"Typical forager": {}, "Violence 45% of men's deaths": dict(sv=.45), "Violence 70%": dict(sv=.70), "Violence 70% + loose limits on wives": dict(sv=.70, kap=.4, s=max(1.2, T["s"])),
         "Violence 70% + no limit on wives": dict(sv=.70, kap=1., s=2.), "Peace + no limit on wives": dict(kap=1., s=2.), "Monogamy, no status effects, no exclusion": dict(s=0., kap=0., epp=0., rm=0., bm=0., ub=0.)}
    k = [n for n in W for _ in range(6)]; d = e.runall([{**T, **W[n]} for n in k], G=4000, seed=78); d["world"] = k
    g = d.groupby("world", sort=False)[["share_men", "share_women", "m0", "w0", "half_gap", "polyg", "mI", "wI", "pre_dead"]].mean(); g.to_csv("scenarios2.csv"); print(g.round(2).to_string())
```

### `shapley2.py`

```python
"""Shapley split of log(Ne ratio) over demographic mechanisms, on draws consistent with the observed ratio.
Each draw: one random order of switching mechanisms on, plus its reverse. Refit version (model2; the mating group now includes men outside the market). usage: shapley2.py N_DRAWS SIM_SEED
The draws and orders are the same for every SIM_SEED, so two seeds are exact replicates: their covariance across draws is
the real spread between parameter sets, with run noise removed."""
import sys
import numpy as np, pandas as pd
import ensemble2 as e

OFF = {"skew": dict(s=0., kap=0., dv=0., epp=0., bm=0., ub=0.), "violence": dict(sv=0.), "inherit": dict(rm=0., rf=0.),
       "groups": dict(eps=0., cap=0., lin=0.), "dispersal": None}

if __name__ == "__main__":
    n, seed = int(sys.argv[1]), int(sys.argv[2])
    r = np.random.default_rng(11)
    P = pd.read_csv("posterior_draws2.csv").sample(n, random_state=11).to_dict("records")
    jobs, meta = [], []
    for i, p in enumerate(P):
        o = list(r.permutation(list(OFF)))
        for rev, order in enumerate((o, o[::-1])):
            for k in range(6):
                on, q = set(order[:k]), dict(p)
                for f, z in OFF.items():
                    if f not in on:
                        q.update(z if z is not None else dict(mf=(p["mf"] + p["mm"]) / 2, mm=(p["mf"] + p["mm"]) / 2))
                jobs.append(q); meta.append((i, rev, k, order[k - 1] if k else "base"))
    d = e.runall(jobs, seed=seed + 50)
    m = pd.DataFrame(meta, columns=["draw", "rev", "k", "added"])
    m["lR"] = np.log(d.neMt / d.neY); m["share_men"], m["share_women"] = d.share_men, d.share_women
    m["dl"] = np.where(m.k == 0, m.lR, m.groupby(["draw", "rev"]).lR.diff())
    m["dmen"] = m.groupby(["draw", "rev"]).share_men.diff()
    m.to_csv(f"refit_shapley_{seed}.csv", index=False)
    g = m.groupby("added").dl.agg(["mean", "sem"]); g["factor"] = np.exp(g["mean"]); print(g.round(3)); print(m.groupby("added").dmen.mean().round(3))
```

### `split2.py`

```python
"""Accounting of log(2.5). Shapley contributions from replicate runs of the same 60 parameter sets; the spread between parameter
sets is the mean covariance between replicates (run noise cancels). Range = mean +/- 1.645 sd. The endpoints' own uncertainty comes
from bootstrapping the 60 sets. Where the covariance is not clearly above zero, share_lo/hi use the 95th percentile bootstrap
spread instead, so a range is an upper bound rather than zero-width (resolved = False). Shares are of log(2.5)."""
import glob
import json
import numpy as np
import pandas as pd
L = np.log(2.5)
r = np.random.default_rng(4)
d = []
for f in sorted(glob.glob("refit_shapley_*.csv")):
    x = pd.read_csv(f).groupby(["draw", "added"]).dl.mean().unstack()
    x["movement+groups"] = x["groups"] + x["dispersal"] + x["base"]
    x["skew+violence"] = x["skew"] + x["violence"]
    d.append(x)
R = len(d)


def sd(A):                                   # A: draws x replicates
    C = np.cov(A.T)
    return (C.sum() - np.trace(C)) / (R * (R - 1))


rows = []
for k in d[0]:
    A = np.column_stack([x[k].values for x in d])
    m, v = A.mean(), sd(A)
    b = [(A[i].mean(), sd(A[i])) for i in (r.integers(len(A), size=len(A)) for _ in range(2000))]
    bv = np.array([z[1] for z in b])
    ok = np.percentile(bv, 5) > 0
    s = np.sqrt(v if ok else np.percentile(bv, 95))
    lo = [(z[0] - 1.645 * np.sqrt(max(z[1], 0))) / L for z in b]; hi = [(z[0] + 1.645 * np.sqrt(max(z[1], 0))) / L for z in b]
    rows.append((k, m, A.mean(1).std(ddof=1) / len(A) ** .5, np.exp(m), m / L, (m - 1.645 * s) / L, (m + 1.645 * s) / L, ok,
                 *np.percentile(lo, [5, 95]), *np.percentile(hi, [5, 95])))
S = json.load(open("summary2.json"))
for k in ("ysel", "mtsel", "gen", "clock", "luck"):
    m, s = S["mean_log_after"][k], S["factor_shares"][k]
    rows.append((k, m, 0, np.exp(m), m / L, s[0], s[2], True) + (np.nan,) * 4)
t = pd.DataFrame(rows, columns=["added", "log", "sem", "factor", "share", "share_lo", "share_hi", "resolved", "lo_5", "lo_95", "hi_5",
                                "hi_95"]).set_index("added").round(3)
t.to_csv("split2.csv"); print(R, "replicates"); print(t.to_string())
```

### `robust2.py`

```python
"""Shares at double the population (more bands), and with family-size spread also fitted. uv run --with numba,numpy,pandas,scipy,openpyxl python robust2.py"""
import io, contextlib
import numpy as np, pandas as pd, ensemble2 as e
if __name__ == "__main__":
    with contextlib.redirect_stdout(io.StringIO()):
        import analyze2 as z
    w = z.F["BOTH (main)"]
    for nm, x in {"main": 1, "+ men's spread .505 (sd log .25)": z.norm(np.log(z.d.mI), np.log(.505), .25).values,
                  "+ both sexes' spread": z.norm(np.log(z.d.mI), np.log(.505), .25).values * z.norm(np.log(z.d.wI), np.log(.295), .4).values}.items():
        v = w * x; print(f"{nm:34s} ess {v.sum()**2/(v**2).sum():.0f}", "men", z.q(z.d.share_men, v), "women", z.q(z.d.share_women, v), "m0", z.q(z.d.m0, v), "gap", z.q(z.d.half_gap, v), "mI", z.q(z.d.mI, v), "R", np.round(np.exp(z.q(z.lR, v)), 2))
    p = pd.read_csv("posterior_draws2.csv").sample(42, random_state=3).to_dict("records")
    for D in (12, 24): a = e.runall(p, D=D, G=900, seed=5); print("bands", D, a[["share_men", "share_women", "m0", "w0", "half_gap", "mI"]].median().round(3).to_dict())
```

### `test_model2.py`

```python
"""Checks on model2: identical to model.py when the new parts are off; new parts behave as arithmetic says. Exit 1 on failure."""
import sys, numpy as np, model as a, model2 as b, scenarios as s
P = lambda **k: np.array([{**s.T, "ub": 0., "ubq": .5, "fb": 1.25, "std": 0., **k}[x] for x in b.NAMES], float)
R = lambda p, seed=3, G=1500: dict(zip(b.STATS, b.run(p, 25, 12, G, 100, seed, 2000)))
bad = 0
def ok(n, c, d=""):
    global bad; bad += not c; print("PASS" if c else "FAIL", n, d)
o = a.run(np.array([s.T[k] for k in a.NAMES], float), 25, 12, 1500, 100, 3, 2000); n = b.run(P(), 25, 12, 1500, 100, 3, 2000)
ok("identical to model.py when off", np.allclose(o, n[:16]), f"max diff {np.abs(o - n[:16]).max():.1e}")
x, y = R(P(std=1.)), R(P(std=1., ub=.2, ubq=0.))
ok("20% random exclusion: childless at least 20%, at most 20% plus the old rate among the rest", .19 < y["m0"] < .2 + .8 * x["m0"] + .01, f"m0 {x['m0']:.3f} -> {y['m0']:.3f}")
z = R(P(std=1., ub=.2, ubq=.8)); ok("exclusion of low-status men raises status gap", z["half_gap"] > y["half_gap"], f"{y['half_gap']:.2f} -> {z['half_gap']:.2f}")
f = R(P(std=1., fb=.9)); ok("lower fb lowers family size in step", abs(f["wMean"] / x["wMean"] - .72) < .03, f"{f['wMean'] / x['wMean']:.3f}")
ok("women's share barely moves with exclusion", abs(y["share_women"] - x["share_women"]) < .03, f"{x['share_women']:.3f} {y['share_women']:.3f}")
n0 = R(P(std=1., s=0., kap=0., sv=0., epp=0., rm=0., rf=0., bm=0., eps=0., cvf=0.), G=4000); ok("neutral-ish case ratio near 1", .6 < n0["neMt"] / n0["neY"] < 1.4, f"{n0['neMt']/n0['neY']:.2f}")
sys.exit(bad > 0)
```

### `dispersal.py`

```python
"""Does men staying put raise or lower the whole-population mtDNA:Y ratio? Depends on band extinction and refounding."""
import numpy as np, pandas as pd
import ensemble as e
from scenarios import T
if __name__ == "__main__":
    jobs = [({**T, "eps": ep, "lin": li, "mm": mm, "mf": mf}, (lab, ep, li)) for lab, mm, mf in (("both move", .45, .45), ("mild", .1, .8), ("strict", .02, .9))
            for ep, li in ((0., 0.), (.01, .2), (.05, .2), (.05, .6), (.1, .6)) for _ in range(8)]
    d = e.runall([j[0] for j in jobs], seed=91)
    d["res"], d["ep"], d["li"] = zip(*[j[1] for j in jobs])
    g = np.exp(np.log(d.R).groupby([d.ep, d.li, d.res]).mean()).unstack()[["both move", "mild", "strict"]]
    g.round(2).to_csv("dispersal.csv"); print(g.round(2))
```

### `forager_skew_chart.py`

```python
"""How many forager men left children, and what the mtDNA:Y gap is made of.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/forager_skew_chart.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (summary2.json, scenarios2.csv, split2.csv). Build order: survey.py, survey_hunting.py,
ensemble2.py 1400 prior2.csv 21, analyze2.py, scenarios2.py, shapley2.py 60 1 (and 2, 3), split2.py; simulator in model2.py.

Question. Women's effective population size, read from mtDNA, was about 2.5 times men's, read from the Y chromosome,
between 150,000 and 12,000 years ago (Karmin et al. 2015; Poznik et al. 2013 get 2.1). How many men had to miss out on
children to produce that?

Model. An individual-based simulation of men and women living in bands. Men die at natural plus violent rates; women choose
(or are given) husbands by status, with a limit on extra wives; some men, more often low-status ones, stay out of the marriage
market for life; couples divorce, remarry and have children, more per wife for high-status men; status passes from father to son
and fertility from mother to daughter; people move between bands; bands die out and are refounded. The simulation records real
family trees and measures how far back pairs of Y and mtDNA lines meet, which is what the DNA measures.

Fit. 1,400 parameter sets were drawn from ranges in the literature and weighted toward:
- men aged 45+ with no surviving child: 16.5%, pooled over 10 forager peoples (492 men; individual records in Ross et al. 2023);
  women 7.7% (516 women);
- hunting skill versus number of children: r = .22, pooled over 7 forager peoples (1,067 men; von Rueden & Jaeggi 2016 data plus
  Kraft et al. 2018), allowing for noise in measured skill;
- polygyny (target 11% of married men), women's family size, and parent-child correlations in family size (target .08).
They were then multiplied by generation length, selection on Y and mtDNA, clock error and single-tree luck, and weighted by fit to
the observed 2.5 (90% range 1.8-3.5). Dropping any one people from either pool leaves men's share at 61-62%,
and other choices of samples at 61-63%. The childlessness records set men's share; the hunting data agree but barely move it.

Panel A. Share of people reaching age 15 who had at least one child who also reached 15, in a population of constant size. The top
row is the fitted model with its 90% interval; other rows are named what-if worlds (typical fitted values except as labelled; 6 runs
each). Women's share barely differs between rows, because a passed-over man's would-be wife marries someone else.
Panel B. The contributions to the logarithm of the ratio, as multipliers: Shapley averages for the simulated mechanisms (three
replicates of 60 parameter sets) and fitted means for the genetic ones. The Y-selection bar is an assumed x1-3 range updated by
the fit: its size has never been measured directly.
Writes forager_skew_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
"""
import json
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

ROOT = Path(__file__).resolve().parents[2]
RUN = ROOT / "runs/2026-12-27-y-mtdna-skew-mc"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "forager_skew"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()


def main():
    S = json.load(open(RUN / "summary2.json"))
    sc = pd.read_csv(RUN / "scenarios2.csv").set_index("world")
    sp = pd.read_csv(RUN / "split2.csv").set_index("added").log
    m, w = S["share_men"]["after"], S["share_women"]["after"]

    fig = plt.figure(figsize=(12.5, 8))
    fig.text(.03, .955, "In simulation, about six in ten adult forager men left surviving children", fontsize=21, fontweight="bold", va="center")
    fig.text(.03, .905, "Simulated forager bands, fitted to ethnography and to the ~2.5× gap between women's and men's DNA lines, "
             "150,000–12,000 years ago", fontsize=12, color=pb.INK2, va="center")

    ax = fig.add_axes([.235, .2, .36, .6])
    rows = [("Best estimate", m[1], w[1])] + [
        (lab, sc.share_men[k], sc.share_women[k]) for lab, k in [
            ("Violence at Hiwi/Aché levels\n(45% of men's deaths)", "Violence 45% of men's deaths"),
            ("Constant war\n(70% of men's deaths)", "Violence 70%"),
            ("Constant war,\nloose limits on wives", "Violence 70% + loose limits on wives"),
            ("Constant war,\nno limit on wives", "Violence 70% + no limit on wives")]]
    ax.axvspan(20, 40, color=pb.GRID, zorder=0, lw=0)
    ax.text(30, -.72, "“20–40%\nof men”\nclaim", ha="center", va="center", fontsize=10, color=pb.INK2)
    for y, (lab, a, b) in enumerate(rows):
        c = pb.RED if y == 0 else pb.GRAYS[1]
        ax.plot([a * 100, b * 100], [y, y], color=pb.MUTE, lw=2, zorder=1)
        ax.scatter(b * 100, y, s=130, color=pb.NAVY, zorder=3)
        ax.scatter(a * 100, y, s=130, color=c, zorder=3)
        ax.text(a * 100 - 3, y, f"{int(a * 100 + .5)}%", ha="right", va="center", fontsize=12, fontweight="bold")
        ax.text(b * 100 + 3, y, f"{int(b * 100 + .5)}%", ha="left", va="center", fontsize=12, fontweight="bold")
        ax.text(-3, y, lab, ha="right", va="center", fontsize=11, fontweight="bold" if y == 0 else "normal", color=pb.INK)
    ax.text(m[1] * 100 + 1, -.27, "Men", ha="right", fontsize=11, fontweight="bold")
    ax.text(w[1] * 100 - 1, -.27, "Women", ha="left", fontsize=11, fontweight="bold")
    ax.text((m[1] + w[1]) * 50, .3, f"90% ranges: men {m[0]*100:.0f}–{m[2]*100:.0f}, women {w[0]*100:.0f}–{w[2]*100:.0f}",
            ha="center", va="center", fontsize=9, color=pb.INK2)
    ax.set(xlim=(0, 90), ylim=(len(rows) - .5, -1), yticks=[], xticks=range(0, 81, 20))
    ax.set_xticklabels([f"{x}%" for x in range(0, 81, 20)])
    ax.grid(axis="y", visible=False); ax.grid(axis="x", visible=True)
    fig.text(.03, .835, "A  Share of adults with a child who survived to 15", fontsize=13, fontweight="bold")

    bx = fig.add_axes([.775, .2, .195, .6])
    B = [("Mating: status, extra\nwives, unmarried men", sp["skew"]), ("Violent deaths", sp["violence"]),
         ("Success inherited\ndown family lines", sp["inherit"]),
         ("Bands dying out,\nfounders, movement", sp["groups"] + sp["dispersal"] + sp["base"]),
         ("Selection on the Y\n(assumed range)", sp["ysel"]), ("Selection on\nmtDNA", sp["mtsel"]),
         ("Men's longer\ngenerations", sp["gen"]), ("Clock error, luck", sp["clock"] + sp["luck"])]
    for y, (lab, v) in enumerate(B):
        bx.barh(y, v, height=.6, color=pb.NAVY if v >= 0 else pb.GRAYS[0])
        bx.text(v + (.03 if v >= 0 else -.03), y, f"×{np.exp(v):.2f}", va="center", ha="left" if v >= 0 else "right",
                fontsize=11, fontweight="bold")
        bx.text(-.62, y, lab, ha="right", va="center", fontsize=10.5)
    bx.axvline(0, color=pb.MUTED, lw=1)
    bx.set(xlim=(-.58, 1.05), ylim=(len(B) - .5, -1), yticks=[], xticks=[]); bx.grid(False)
    fig.text(.63, .835, "B  What multiplies up to the DNA gap", fontsize=13, fontweight="bold")

    fig.text(.03, .035, "The DNA gap barely constrains how many men bred: records of childless older men set the estimate. Panel B is "
             "loose: mating differences could be 15–100% of the gap, and\nselection on the Y is assumed, not measured. Adults = people who reached 15. Rows below the first are what-if "
             "worlds, not estimates. Sources: Karmin 2015; Ross 2023; von Rueden & Jaeggi 2016;\nKraft 2018; Gurven & Kaplan 2007; "
             "Hill 2007; Wilson Sayres 2014; Wang 2023; Blum 2006.", fontsize=8.8, color=pb.MUTED, va="bottom", linespacing=1.5)
    raw = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    fig.savefig(raw, dpi=160); plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(NOTES / f"{NAME}_wm.png")], check=True)


if __name__ == "__main__":
    main()
```

### `forager_fit_charts.py`

```python
"""Two charts of the forager simulation's fit: (1) the endpoints it was matched to, group by group, with sources; (2) the plausible
ranges, the central estimate and what makes up the mtDNA:Y gap.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/fertility/forager_fit_charts.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (survey_childless.csv, survey_hunting.csv, survey.json, summary2.json, split2.csv, prior2.csv,
posterior_draws2.csv, sample_swaps.csv). The model and fit are described in forager_skew_chart.py.

Chart 1, panel A. Men aged 45+ with no surviving child, from the individual records pooled by Ross et al. 2023; the name beside each people is
the ethnographer who supplied the records. Whiskers are 95% Wilson intervals. Hollow dots are other samples of the same people, not used.
Pooled value: random effects on the logit scale. Panel B. Correlation between hunting skill and number of children, one value per people
(average of its surviving-offspring effects, or fertility if that is all there is); 95% intervals from Fisher's z with n - 3. Pooled value:
random effects over seven forager peoples. Panel C. Every quantity the fit was weighted toward, with the fitted model's median and 90%
range. The hunting target is compared after allowing for noise in measured skill (reliability .3-1), so the model's correlation with true
status is higher.
Chart 2, panel A. Distribution of men's and women's shares over 400 draws from the fitted model, smoothed (bandwidth widened
to hide duplicate draws); medians and 90% ranges from the full
weighted set. Panel B. Factors that multiply to the gap: Shapley averages for simulated mechanisms (three replicates of 60 parameter sets),
fitted means for the rest; whiskers are 90% ranges. Dashed whiskers: run noise is too large to pin the range down.
Writes forager_endpoints_wm.png and forager_gap_breakdown_wm.png to ~/Desktop/Recent Projects/Substack Notes/, originals to Unwatermarked graphs/.
"""
import json
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

RUN = Path(__file__).resolve().parents[2] / "runs/2026-12-27-y-mtdna-skew-mc"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
J, S = json.load(open(RUN / "survey.json")), json.load(open(RUN / "summary2.json"))
NICE = {"Ache": "Aché", "Pume": "Pumé"}
D = pd.read_csv(RUN / "posterior_draws2.csv")[["s", "kap"]].merge(pd.read_csv(RUN / "prior2.csv"), on=["s", "kap"], how="left")


def save(fig, name):
    raw = NOTES / "Unwatermarked graphs" / f"{name}.png"
    fig.savefig(raw, dpi=160); plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(NOTES / f"{name}_wm.png")], check=True)


def wilson(k, n, z=1.96):
    p = k / n; c = (p + z * z / 2 / n) / (1 + z * z / n); h = z * np.sqrt(p * (1 - p) / n + z * z / 4 / n / n) / (1 + z * z / n)
    return c - h, c + h


def forest(ax, rows, pooled, xt, fmt, value, nx, gap=.17):
    """rows: (people, source, n, est, lo, hi, [other estimates])"""
    for y, (p, src, n, e, lo, hi, other) in enumerate(rows):
        ax.plot([lo, hi], [y, y], color=pb.MUTE, lw=2, zorder=1, solid_capstyle="round")
        ax.scatter(e, y, s=80, color=pb.NAVY, zorder=3)
        for o in other: ax.scatter(o, y, s=42, facecolor=pb.SURFACE, edgecolor=pb.MUTED, lw=1.3, zorder=2)
        ax.text(-.03, y - .17, p, transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11.5, fontweight="bold")
        ax.text(-.03, y + .23, src, transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=8.6, color=pb.INK2)
        ax.text(nx, y, f"{n:,}", transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=10, color=pb.INK2)
        ax.text(nx + gap, y, value(e), transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11, fontweight="bold")
    y = len(rows) + .25; e, lo, hi, n, lab = pooled
    ax.axhline(y - .75, color=pb.GRID, lw=1); ax.axvspan(lo, hi, color=pb.GRID, alpha=.55, lw=0, zorder=0)
    ax.fill([lo, e, hi, e], [y, y - .25, y, y + .25], color=pb.RED, zorder=3, lw=0)
    ax.text(-.03, y, lab, transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11.5, fontweight="bold")
    ax.text(nx, y, f"{n:,}", transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=10, color=pb.INK2)
    ax.text(nx + gap, y, value(e), transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11, fontweight="bold")
    ax.text(nx, -.85, "Men", transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=9, color=pb.INK2)
    ax.set(ylim=(y + .6, -1), yticks=[], xticks=xt); ax.set_xticklabels([fmt(x) for x in xt]); ax.grid(axis="y", visible=False); ax.grid(axis="x", visible=True)


def endpoints():
    c = pd.read_csv(RUN / "survey_childless.csv"); h = pd.read_csv(RUN / "survey_hunting.csv")
    fig = plt.figure(figsize=(14, 12.6))
    fig.text(.03, .968, "What the forager simulation was matched to, and where it comes from", fontsize=22, fontweight="bold", va="center")
    fig.text(.03, .938, "Two key endpoints, each pooled across many peoples so that no single ethnography decides the answer; the rest are below",
             fontsize=12.5, color=pb.INK2, va="center")
    who = {"Ache": "Hill", "Hiwi": "Hill", "!Kung": "Howell & Draper", "Hadza": "Blurton Jones", "Aka": "Hewlett", "Agta": "Headland", "Pume": "Kramer",
           "Alyawarra": "Denham", "Wanindiljaugwa": "Rose", "Ojibwa": "Rogers"}
    u = c[(c.use == 1) & (c.core == 1)].sort_values(["mn"], ascending=False); rows = []
    for _, r in u.iterrows():
        o = c[(c.people == r.people) & (c.use == 0)]
        rows.append((NICE.get(r.people, r.people), who[r.people] + "’s records", r.mn, r.m0 / r.mn * 100, *(100 * np.array(wilson(r.m0, r.mn))), list(o.m0 / o.mn * 100)))
    p = J["core foragers | m"]
    ax = fig.add_axes([.145, .42, .245, .455]); ax.set_xlim(-1, 45)
    forest(ax, rows, (p["pooled"] * 100, p["lo"] * 100, p["hi"] * 100, p["n"], "Pooled"), range(0, 41, 10), lambda x: f"{x}%", lambda e: f"{int(e + .5)}%" if e != p["pooled"] * 100 else f"{e:.1f}%", 1.09)
    fig.text(.03, .9, "A  Men aged 45+ with no surviving child", fontsize=14, fontweight="bold")
    src = {"Ache": "Kaplan & Hill 1985;\nHill & Hurtado 1996", "Lamalera": "Alvard & Gillespie 2004", "Dolgan/Nganasan": "Ziker et al. 2016", "Meriam": "Smith et al. 2003",
           "Hadza": "Marlowe 1999, 2000; Apicella 2014", "!Kung": "Wiessner 2002", "Batek": "Kraft et al. 2018"}
    f = h[h.forager == 1].sort_values("n", ascending=False); rows = []
    for _, r in f.iterrows():
        se = 1.96 / np.sqrt(r.n - 3)
        rows.append((NICE.get(r.people, r.people), src[r.people].replace("\n", " "), int(r.n), *np.tanh([r.Zr, r.Zr - se, r.Zr + se]), []))
    q = J["hunting, foragers"]; ax = fig.add_axes([.665, .42, .21, .455]); ax.set_xlim(-.72, .72); ax.axvline(0, color=pb.MUTED, lw=1)
    forest(ax, rows, (q["r"], q["lo"], q["hi"], q["n"], "Pooled"), [-.5, 0, .5], lambda x: f"{x:+.1f}".replace("-", "−") if x else "0", lambda e: f"{e:+.2f}".replace("-", "−"), 1.16, .24)
    fig.text(.515, .9, "B  Correlation of hunting skill with number of children", fontsize=14, fontweight="bold")
    # C: table
    fig.text(.03, .362, "C  Everything the fit was weighted toward", fontsize=14, fontweight="bold")
    X = [.03, .325, .475, .67]; y0 = .334
    for x, t in zip(X, ["Endpoint", "Literature target", "Fitted model (90% range)", "Source"]): fig.text(x, y0, t, fontsize=10, color=pb.INK2)
    pct = lambda k: "{1:.1f}%  ({0:.0f}–{2:.0f})".format(*[100 * v for v in S[k]["after"]]); r2 = lambda k: "{1:.2f}  ({0:.2f}–{2:.2f})".format(*S[k]["after"])
    fam, st = D.wMean.quantile([.05, .5, .95]).values, D.r_stat45.quantile([.05, .5, .95]).values
    T = [("Childless men, 45+", f"{p['pooled']*100:.1f}%", pct("m0"), "Ross et al. 2023 records, 10 forager peoples (panel A)"),
         ("Childless women, 45+", f"{J['core foragers | w']['pooled']*100:.1f}%", pct("w0"), "Ross et al. 2023 records, same 10 peoples, 516 women"),
         ("Hunting skill vs children", f"r = {q['r']:.2f} (noisy measure)", "{1:.2f}  ({0:.2f}–{2:.2f}) with true status".format(*st), "von Rueden & Jaeggi 2016 dataset; Kraft et al. 2018 (panel B)"),
         ("Married men with 2+ wives at a time", "11%", pct("polyg"), "Marlowe’s forager sample (median 10%, mean 14%), via Ross 2023"),
         ("Surviving children per woman, 45+", "3.6", "{1:.1f}  ({0:.1f}–{2:.1f})".format(*fam), "Ross et al. 2023 records, median of the 10 peoples"),
         ("Father–son family-size correlation", "r = 0.08", r2("r_father_son"), "British, Icelandic, French-Canadian studies; !Kung in Blum 2006"),
         ("Mother–daughter family-size correlation", "r = 0.08", r2("r_mother_dau"), "!Kung women, in Blum 2006"),
         ("Women’s ÷ men’s effective population, DNA", "2.5  (1.8–3.5)", "{1:.1f}  ({0:.1f}–{2:.1f})".format(*S["R_total"]["after"]), "Karmin et al. 2015; cross-checked with Poznik et al. 2013")]
    for i, row in enumerate(T):
        y = y0 - .027 * (i + 1)
        fig.add_artist(plt.Line2D([.03, .97], [y + .0185] * 2, color=pb.GRID, lw=1))
        for j, (x, t) in enumerate(zip(X, row)): fig.text(x, y, t, fontsize=11 if j < 3 else 10, fontweight="bold" if j == 0 else "normal", color=pb.INK if j < 3 else pb.INK2)
    fig.text(.03, .022, "Dots: each people’s estimate, with 95% range. Hollow dots: other samples of the same people, not used; swapping them in moves the pooled childless figure to 13–18%. Red diamonds and gray bands:\n"
             "pooled estimate and 95% range. Panel A data all come through Ross et al. 2023. The childlessness records largely set the model’s answer; the hunting data barely move it. Most hunting studies use\n"
             "reputation, not measured returns. Family-size correlations are the weakest source: small effects from mostly non-forager populations, partly read in extracts.", fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.5)
    save(fig, "forager_endpoints")


def breakdown():
    sp = pd.read_csv(RUN / "split2.csv").set_index("added"); sw = pd.read_csv(RUN / "sample_swaps.csv"); L = np.log(2.5)
    fig = plt.figure(figsize=(14, 9.6))
    fig.text(.03, .955, "About 61% of forager men left surviving children; mating may explain half the DNA gap", fontsize=20, fontweight="bold", va="center")
    fig.text(.03, .915, "Fitted simulation of forager bands, 150,000–12,000 years ago: central estimates and 90% ranges", fontsize=12.5, color=pb.INK2, va="center")
    fig.text(.03, .855, "A  Adults with a child who survived to 15", fontsize=14, fontweight="bold")
    ax = fig.add_axes([.03, .2, .37, .6]); g = np.linspace(15, 85, 700); top = 0
    for k, col, lab in (("share_men", pb.RED, "Men"), ("share_women", pb.NAVY, "Women")):
        v = D[k].values * 100; bw = 1.9 * v.std() * len(v) ** -.2; f = np.exp(-.5 * ((g[:, None] - v) / bw) ** 2).mean(1) / bw / np.sqrt(2 * np.pi)
        lo, mid, hi = [100 * z for z in S[k]["after"]]; m = (g >= lo) & (g <= hi)
        ax.fill_between(g, f, color=col, alpha=.18, lw=0); ax.fill_between(g[m], f[m], color=col, alpha=.55, lw=0); ax.plot(g, f, color=col, lw=2)
        h = np.interp(mid, g, f); ax.plot([mid, mid], [0, h], color=pb.SURFACE, lw=2); top = max(top, f.max())
        x = mid - 2 if lab == "Men" else mid + 1.5
        ax.text(x, f.max() * 1.05 + .042, lab, ha="center", fontsize=13, fontweight="bold")
        ax.text(x, f.max() * 1.05 + .021, f"{mid:.0f}%", ha="center", fontsize=19, fontweight="bold")
        ax.text(x, f.max() * 1.05 + .006, f"range {lo:.0f}–{hi:.0f}%", ha="center", fontsize=10.5, color=pb.INK2)
    H = top * 1.05 + .062
    ax.axvspan(20, 40, color=pb.GRID, lw=0, zorder=0); ax.text(30, H * .9, "“20–40%\nof men” claim", ha="center", va="center", fontsize=11, color=pb.INK2)
    ax.set(xlim=(15, 85), ylim=(0, H), yticks=[], xticks=range(20, 81, 10)); ax.set_xticklabels([f"{x}%" for x in range(20, 81, 10)]); ax.grid(axis="y", visible=False)
    fig.text(.03, .118, f"Other samples or definitions of “forager” move the men’s figure\nonly between {sw.men.min()*100:.0f}% and {sw.men.max()*100:.0f}%.", fontsize=10.5, color=pb.INK2)
    fig.text(.46, .855, "B  What multiplies up to the 2.5× gap between women’s and men’s DNA lines", fontsize=14, fontweight="bold")
    ax = fig.add_axes([.635, .2, .235, .6])
    B = [("Mating differences", "status, extra wives, unmarried men", "skew"), ("Success inherited down family lines", "sons and daughters of large families", "inherit"),
         ("Band turnover and movement", "bands dying out, founders, who moves", "movement+groups"), ("Violent deaths of men", "", "violence"),
         ("Selection on the Y", "assumed ×1–3, never measured", "ysel"), ("Selection on mtDNA", "assumed ×0.6–1", "mtsel"), ("Men’s longer generations", "", "gen"),
         ("DNA clock error", "", "clock"), ("Luck of a single family tree", "", "luck")]
    yy = [0, 1, 2, 3, 4.5, 5.5, 6.5, 7.5, 8.5]
    for y, (lab, sub, k) in zip(yy, B):
        r = sp.loc[k]; c = pb.RED if k == "skew" else (pb.NAVY if y < 4 else pb.GRAYS[0])
        ax.barh(y, r.log, height=.5, color=c, zorder=2)
        ax.plot([r.share_lo * L, r.share_hi * L], [y, y], color=pb.INK, lw=1.6, ls="-" if r.resolved else (0, (2, 2)), zorder=3)
        if r.resolved: [ax.plot([v * L] * 2, [y - .11, y + .11], color=pb.INK, lw=1.6, zorder=3) for v in (r.share_lo, r.share_hi)]
        t = ax.get_yaxis_transform()
        ax.text(-.04, y - (.16 if sub else 0), lab, transform=t, ha="right", va="center", fontsize=11.5, fontweight="bold")
        if sub: ax.text(-.04, y + .22, sub, transform=t, ha="right", va="center", fontsize=9, color=pb.INK2)
        ax.text(1.17, y, f"×{np.exp(r.log):.2f}", transform=t, ha="right", va="center", fontsize=12, fontweight="bold")
        ax.text(1.38, y, f"{np.sign(r.share) * int(abs(r.share) * 100 + .5):+.0f}%".replace("-", "−").replace("+0%", "0%").replace("−0%", "0%"), transform=t, ha="right", va="center", fontsize=11, color=pb.INK2)
    ax.text(1.17, -.85, "Factor", transform=ax.get_yaxis_transform(), ha="right", fontsize=9.5, color=pb.INK2); ax.text(1.38, -.85, "Share", transform=ax.get_yaxis_transform(), ha="right", fontsize=9.5, color=pb.INK2)
    ax.axvline(0, color=pb.MUTED, lw=1.2, zorder=1); T = [.6, 1, 1.5, 2.5]
    ax.set(ylim=(9.1, -1.05), xlim=(np.log(.52), np.log(3.1)), yticks=[], xticks=np.log(T)); ax.set_xticklabels(["×0.6", "×1", "×1.5", "×2.5"]); ax.grid(axis="y", visible=False)
    a, b = S["R_demog_noysel"]["after"], sp.loc[[x[2] for x in B], "log"].sum()
    fig.text(.46, .118, f"Rows multiply to ×{np.exp(b):.1f}, before rounding.\nIf there was no selection on either, demography alone gives ×{a[1]:.1f} ({a[0]:.1f}–{a[2]:.1f}).", fontsize=10.5, color=pb.INK2)
    fig.text(.03, .03, "Adults = people who reached 15, in a population of constant size. Panel A: shading darkens inside the 90% range; white line = median. Panel B: share = part of the log of the gap, so shares below zero shrink it.\n"
             "Lines are 90% ranges; dashed = simulation noise is too large to pin the range down. Mating is measured against strict monogamy in which every man can marry. The DNA gap barely changes panel A.\n"
             "Sources: Karmin 2015; Ross 2023; von Rueden & Jaeggi 2016; Kraft 2018; Gurven & Kaplan 2007; Hill 2007; Wilson Sayres 2014; Wang 2023; Blum 2006.", fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.5)
    save(fig, "forager_gap_breakdown")


if __name__ == "__main__":
    endpoints()
    breakdown()
```
