# How many forager men left children, and what the mtDNA:Y gap is made of (individual-based simulation)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-27.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/forager-skew/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `model.py`

```text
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

### `analyze.py`

```text
Weight the prior ensemble by the calibration targets, add the non-demographic factors, condition on the observed ratio.
Writes summary.json, posterior_draws.csv, sensitivity.csv.
```

### `shapley.py`

```text
Shapley split of log(Ne ratio) over demographic mechanisms, on draws consistent with the observed ratio.
Each draw: one random order of switching mechanisms on, plus its reverse. usage: shapley.py N_DRAWS SIM_SEED
The draws and orders are the same for every SIM_SEED, so two seeds are exact replicates: their covariance across draws is
the real spread between parameter sets, with run noise removed.
```

### `split.py`

```text
Accounting of log(2.5). Shapley contributions from 6 replicate runs of the same 60 parameter sets; the spread between parameter
sets is the mean covariance between replicates (run noise cancels). Range = mean +/- 1.645 sd. The endpoints' own uncertainty comes
from bootstrapping the 60 sets. Where the covariance is not clearly above zero, share_lo/hi use the 95th percentile bootstrap
spread instead, so a range is an upper bound rather than zero-width (resolved = False). Shares are of log(2.5).
```

### `scenarios.py`

```text
What would it take for men to breed at half women's rate? Named worlds, 6 replicates each. python scenarios.py
```

### `test_model.py`

```text
Limiting cases and validation. Each case is one function so they run in parallel: python test_model.py
```

### `dispersal.py`

```text
Does men staying put raise or lower the whole-population mtDNA:Y ratio? Depends on band extinction and refounding.
```

### `status_check.py`

```text
Does the fitted model reproduce published gaps in children between high- and low-status men, and where do the
childless go? Re-runs the simulator on fitted parameter sets with every person's outcome recorded (the random stream is
untouched, so results match model.py exactly; asserted below).
Run: uv run --with numba,numpy,pandas,scipy python status_check.py

Counts per person reaching 15:
  born  = any live birth (children reaching 15 plus unseen deaths, at 57% survival to 15, Gurven & Kaplan 2007)
  to15  = any child reaching 15 at the model's raw fertility, which is that of modern, growing foragers
  kept  = any child left after random thinning to a constant population (the published 66% / 75%)
```

### `status_forced.py`

```text
Force status effects up to and past the four-group hunter chart (better hunters' children / worse hunters' = 1.56-2.35).
Run: uv run --with numba,numpy,pandas,scipy python status_forced.py
```

### `forager_skew_chart.py`

```text
How many forager men left children, and what the mtDNA:Y gap is made of.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/forager_skew_chart.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (summary.json, scenarios.csv, split.csv), built in order by ensemble.py, analyze.py,
shapley.py, split.py, scenarios.py and dispersal.py (run_all.py runs them all) on the simulator in model.py.

Question. Women's effective population size, read from mtDNA, was about 2.5 times men's, read from the Y chromosome,
between 150,000 and 12,000 years ago (Karmin et al. 2015; Poznik et al. 2013 get 2.1). How many men had to miss out on
children to produce that?

Model. An individual-based simulation of men and women living in bands. Men die at natural plus violent rates; women choose
(or are given) husbands by status, with a limit on extra wives; couples divorce, remarry and have children, more
per wife for high-status men; status passes
from father to son and fertility from mother to daughter; people move between bands; bands die out and are refounded. The
simulation records real family trees and measures how far back pairs of Y and mtDNA lines meet, which is what the DNA
measures. 1,400 parameter sets were drawn from ranges in the literature and weighted toward forager polygyny (target 11% of
married men, between Marlowe's median of 10% and mean of 14%), the status-children correlation (von Rueden & Jaeggi 2016) and
parent-child correlations in family size (target .08; the fit reaches .045 for father-son and .028 for mother-daughter, so the
share credited to inheritance may be low), then multiplied by generation length, selection on Y and mtDNA, clock error and single-tree luck, and weighted by
fit to the observed 2.5 (90% range 1.8-3.5).

Panel A. Share of people reaching age 15 who had at least one child who also reached 15. The top row is the fitted model
with its 90% interval; other rows are named what-if worlds (typical forager values except as labelled; 6 runs each). Women's
share barely differs between rows with polygyny, because a killed or passed-over man's would-be wife marries someone else.
Panel B. The contributions to the logarithm of the ratio, as multipliers: Shapley averages for the simulated mechanisms (six
replicates of 60 parameter sets) and fitted means for the genetic ones. The Y-selection bar is an assumed x1-3 range updated by
the fit: its size has never been measured directly.
Writes forager_skew_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
```

## Results

### `split.csv`

| added | log | sem | factor | share | share_lo | share_hi | resolved | lo_5 | lo_95 | hi_5 | hi_95 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| base | 0.002 | 0.008 | 1.002 | 0.002 | -0.081 | 0.086 | False | -0.086 | 0.011 | -0.002 | 0.087 |
| dispersal | -0.023 | 0.009 | 0.978 | -0.025 | -0.098 | 0.048 | False | -0.101 | -0.015 | -0.037 | 0.051 |
| groups | 0.078 | 0.013 | 1.081 | 0.085 | -0.038 | 0.207 | True | -0.070 | 0.012 | 0.139 | 0.260 |
| inherit | 0.080 | 0.029 | 1.083 | 0.087 | -0.296 | 0.471 | True | -0.385 | -0.200 | 0.359 | 0.567 |
| skew | 0.343 | 0.025 | 1.409 | 0.374 | 0.053 | 0.695 | True | 0.007 | 0.111 | 0.583 | 0.792 |
| violence | 0.036 | 0.009 | 1.036 | 0.039 | 0.018 | 0.060 | False | 0.010 | 0.054 | 0.024 | 0.060 |
| movement+groups | 0.058 | 0.016 | 1.059 | 0.063 | -0.063 | 0.188 | True | -0.123 | 0.042 | 0.095 | 0.241 |
| skew+violence | 0.379 | 0.026 | 1.460 | 0.413 | 0.094 | 0.732 | True | 0.041 | 0.161 | 0.610 | 0.836 |
| ysel | 0.709 | 0.000 | 2.032 | 0.774 | 0.195 | 1.165 | True |  |  |  |  |
| mtsel | -0.225 | 0.000 | 0.799 | -0.246 | -0.515 | -0.021 | True |  |  |  |  |
| gen | -0.217 | 0.000 | 0.805 | -0.237 | -0.319 | -0.160 | True |  |  |  |  |
| clock | 0.041 | 0.000 | 1.042 | 0.045 | -0.252 | 0.342 | True |  |  |  |  |
| luck | 0.054 | 0.000 | 1.055 | 0.059 | -0.279 | 0.400 | True |  |  |  |  |

### `scenarios.csv`

| world | share_men | share_women | polyg | never_wed | pre_dead | Im | If | R | r_father_son | men_per_woman |
|---|---|---|---|---|---|---|---|---|---|---|
| Monogamy, no violence | 0.703 | 0.686 | 0.000 | 0.157 | 0.135 | 0.298 | 0.443 | 0.907 | 0.001 | 1.026 |
| Typical forager | 0.657 | 0.748 | 0.137 | 0.198 | 0.155 | 0.502 | 0.277 | 1.572 | 0.100 | 0.879 |
| Typical, no violence | 0.667 | 0.747 | 0.125 | 0.185 | 0.135 | 0.522 | 0.277 | 1.127 | 0.101 | 0.893 |
| Hiwi/Ache-level violence (45% of adult male deaths) | 0.613 | 0.748 | 0.191 | 0.255 | 0.229 | 0.475 | 0.277 | 1.736 | 0.090 | 0.820 |
| Constant war (70% of adult male deaths) | 0.516 | 0.748 | 0.310 | 0.380 | 0.369 | 0.529 | 0.288 | 2.442 | 0.055 | 0.691 |
| Constant war + open polygyny | 0.453 | 0.750 | 0.418 | 0.454 | 0.369 | 0.856 | 0.272 | 2.992 | 0.116 | 0.605 |
| Constant war + harems (no limit on wives) | 0.269 | 0.753 | 0.554 | 0.675 | 0.369 | 3.778 | 0.243 | 9.374 | 0.121 | 0.357 |
| Peace + harems | 0.307 | 0.753 | 0.489 | 0.629 | 0.155 | 5.957 | 0.226 | 9.243 | 0.124 | 0.407 |

### `sensitivity.csv`

| input | low | high | ratio_low | ratio_high | men_low | men_high | rank_r_ratio | rank_r_men |
|---|---|---|---|---|---|---|---|---|
| ysel | 1.116 | 2.690 | 0.882 | 2.353 | 0.662 | 0.662 | 0.523 | -0.002 |
| rm | 0.084 | 0.776 | 1.207 | 2.734 | 0.669 | 0.660 | 0.363 | -0.041 |
| luck | 0.774 | 1.292 | 1.009 | 2.039 | 0.662 | 0.662 | 0.316 | -0.001 |
| rf | 0.082 | 0.796 | 1.709 | 0.881 | 0.663 | 0.663 | -0.315 | 0.051 |
| clock | 0.802 | 1.248 | 1.063 | 1.940 | 0.662 | 0.662 | 0.270 | -0.002 |
| mtsel | 0.631 | 0.951 | 1.142 | 1.817 | 0.662 | 0.662 | 0.239 | 0.002 |
| s | 0.096 | 1.008 | 1.232 | 1.707 | 0.670 | 0.645 | 0.125 | -0.168 |
| sv | 0.054 | 0.405 | 1.312 | 1.662 | 0.679 | 0.615 | 0.118 | -0.554 |
| eps | 0.003 | 0.069 | 1.531 | 1.724 | 0.676 | 0.644 | 0.100 | -0.378 |
| mm | 0.168 | 0.735 | 1.260 | 1.420 | 0.661 | 0.653 | 0.093 | -0.089 |
| gen | 0.752 | 0.856 | 1.344 | 1.553 | 0.662 | 0.662 | 0.071 | 0.001 |
| cap | 0.074 | 0.720 | 1.401 | 1.520 | 0.650 | 0.665 | 0.056 | 0.108 |
| h | 0.118 | 0.173 | 1.402 | 1.503 | 0.680 | 0.638 | 0.051 | -0.482 |
| cvf | 0.049 | 0.386 | 1.683 | 1.500 | 0.674 | 0.649 | -0.050 | -0.206 |
| kap | 0.004 | 0.168 | 1.288 | 1.426 | 0.672 | 0.650 | 0.040 | -0.185 |
| cl | 0.065 | 0.899 | 1.313 | 1.461 | 0.673 | 0.659 | 0.033 | -0.122 |
| mf | 0.285 | 0.833 | 1.365 | 1.489 | 0.669 | 0.651 | 0.033 | -0.148 |
| lin | 0.081 | 0.551 | 1.415 | 1.389 | 0.668 | 0.671 | -0.027 | 0.030 |
| bm | 0.017 | 0.245 | 1.584 | 1.574 | 0.668 | 0.652 | 0.024 | -0.024 |
| epp | 0.010 | 0.091 | 1.381 | 1.480 | 0.652 | 0.672 | 0.019 | 0.152 |
| dv | 0.100 | 0.533 | 1.425 | 1.486 | 0.663 | 0.666 | -0.008 | 0.008 |

### `robust.csv`

|  | share_men | share_women | polyg | Im | If | r_father_son | R_geomean | R_se_log |
|---|---|---|---|---|---|---|---|---|
| 12x25 | 0.662 | 0.746 | 0.135 | 0.407 | 0.257 | 0.051 | 1.523 | 0.058 |
| 15x40 | 0.668 | 0.747 | 0.125 | 0.379 | 0.257 | 0.057 | 1.601 | 0.058 |

### `dispersal.csv`

| ep | li | both move | mild | strict |
|---|---|---|---|---|
| 0.000 | 0.000 | 1.440 | 0.990 | 0.560 |
| 0.010 | 0.200 | 1.580 | 1.190 | 0.770 |
| 0.050 | 0.200 | 1.630 | 1.660 | 1.620 |
| 0.050 | 0.600 | 1.690 | 1.600 | 1.730 |
| 0.100 | 0.600 | 1.850 | 2.270 | 2.500 |

### `status_forced.csv`

| world | half_1.0 | quart_1.0 | diff | polyg | ever_two_of_wed | men_kept | women_kept | men_old_born | men_old_to15 | m_dead_unwed | m_alive_unwed | top10_share_kept | R |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Status has no effect, monogamy | 0.999 | 1.000 | -0.002 | 0.000 | 0.000 | 0.690 | 0.674 | 0.957 | 0.919 | 0.166 | 0.008 | 0.311 | 0.914 |
| Status has no effect, polygyny allowed | 1.001 | 1.005 | 0.019 | 0.148 | 0.398 | 0.678 | 0.752 | 0.954 | 0.920 | 0.176 | 0.016 | 0.320 | 1.144 |
| Hunter gap ~1.5x | 1.473 | 1.864 | 2.633 | 0.128 | 0.342 | 0.676 | 0.750 | 0.953 | 0.920 | 0.172 | 0.016 | 0.324 | 1.118 |
| Hunter gap ~2x | 1.983 | 3.001 | 4.898 | 0.137 | 0.357 | 0.655 | 0.747 | 0.938 | 0.904 | 0.176 | 0.023 | 0.346 | 1.606 |
| Hunter gap ~2.4x | 2.507 | 4.388 | 7.001 | 0.147 | 0.370 | 0.633 | 0.741 | 0.926 | 0.890 | 0.179 | 0.028 | 0.371 | 1.727 |
| Hunter gap ~2.4x, looser polygyny | 2.759 | 5.193 | 7.512 | 0.200 | 0.461 | 0.608 | 0.746 | 0.887 | 0.851 | 0.195 | 0.053 | 0.384 | 1.928 |
| Same, 45% of men's deaths violent | 2.545 | 4.526 | 8.231 | 0.246 | 0.552 | 0.575 | 0.748 | 0.923 | 0.893 | 0.268 | 0.025 | 0.407 | 2.269 |

## Notes and caveats

# Caveats: forager reproductive skew

- **It is a simulation.** The 60-70% range for men covers uncertainty in the inputs, not in the model's form.
- **The DNA gap does not measure how many men bred.** Fitting the model to it moves the men's share by under a point. The share
  comes from ethnography: polygyny rates, status effects, survival.
- **The split in panel B is loose.** Mating skew and violence are about 41% of the (log) gap, with a 90% range of roughly 10-75%, measured against strict
  monogamy without violence. Selection on the Y is an assumed x1-3 range, never measured directly. Without selection, all demography
  together covers about 82% of the gap; if success ran strongly from father to son, about 95%. The men's share stays near 65% in both.
- **Men staying in their home band** can raise or lower the gap, depending on how often bands died out, which is unknown.
- **Assumed without data:** band extinction rate, wife capture, divorce, extra-pair paternity, size of Y and mtDNA selection.
- **Modern foragers may understate past skew.** The violence rows test that for violence. X-chromosome versus autosome diversity
  implies a female:male ratio of effective sizes near 3 in Africans and near 1 in Europeans. That is not a head count, the two conflict,
  and more than skew affects the measure.
- **Inherited success may be understated.** The target father-son correlation in family size was .08; the fit reaches .045 (and .028 for
  mother-daughter).
- **The Aché do not fit.** Their men's skew was over five times women's (25 women sampled); the model tops out near two.
- **Denominator:** people who reached 15. Counting everyone born, about 38% of males and 43% of females left a child who grew up.
- **Violent deaths are modeled for men only**, though Hiwi women were killed as often as men.
- **Constant population.** The model's raw fertility is that of modern, growing foragers. Children are then thinned at random so numbers
  stay flat (two per adult), standing in for the heavier child mortality a flat population needs. Without that step the shares are
  about 72% of men and 83% of women. Among people who lived through their childbearing years, about 96% of both sexes have a live birth.
- **Status effects.** The fitted model gives men in the top half of status 1.4 times the children of the bottom half (90% range 1.2-1.9),
  below most published hunter comparisons (1.6-2.4). Forcing it to 2.4 lowers men's share only to 61-63%.
- **Childless older men may be undercounted.** In the model about 4% of men who live through adulthood never father a birth. Among Meriam
  men aged 30 and over, 20% of turtle hunters and 41% of other men were childless (Smith et al. 2003), though some were still young.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `model.py`

```python
"""Individual-based model of forager reproduction with Y and mtDNA genealogies.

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
import numpy as np
from numba import njit

NAMES = ["s", "kap", "dv", "epp", "sv", "cl", "h", "cvf", "rm", "rf", "eps", "cap", "lin", "mf", "mm", "bm"]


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
def run(p, n, D, G, burn, seed, npairs, sw=-1, mm2=0.0, mf2=1.0):
    """Returns stats vector (see STATS) for parameter vector p.
    If sw >= 0, dispersal switches to mm2/mf2 at generation sw and coalescence is measured within bands at the end
    (Guyon et al. 2024 scenario 1); otherwise pairs come from the whole population, as in Karmin's global sample."""
    np.random.seed(seed)
    s, kap, dv, epp, sv, cl, h, cvf, rm, rf, eps, cap, lin, mf, mm, bm_ = p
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
    acc = np.zeros(20)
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
                    if alive[ordm[im]]:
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
                    lam = 0.0 if j % 25 == 24 else 1.25 * np.exp(sg * qf[j] - sg * sg / 2 + bm_ * qm[hus[j]] - bm_ * bm_ / 2)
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
    out = np.zeros(16)
    k = acc[0]
    out[:] = np.array([T[0] / npairs, T[1] / npairs, acc[1] / k, acc[2] / k, acc[3] / k, acc[4] / k,
                       acc[5] / max(1, acc[11]), acc[6] / max(1, acc[11]), acc[7] / max(1, acc[11]), acc[8] / k,
                       acc[9] / k, acc[10] / k, cens.max() / npairs, acc[12] / max(1, acc[11]), acc[13] / k, acc[14] / k])
    return out


STATS = ["neY", "neMt", "share_men", "share_women", "polyg", "never_wed", "Im", "If", "r_status", "pre_dead",
         "r_father_son", "Im_kept", "censored", "childless_old_men", "If_kept", "r_mother_dau"]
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

### `shapley.py`

```python
"""Shapley split of log(Ne ratio) over demographic mechanisms, on draws consistent with the observed ratio.
Each draw: one random order of switching mechanisms on, plus its reverse. usage: shapley.py N_DRAWS SIM_SEED
The draws and orders are the same for every SIM_SEED, so two seeds are exact replicates: their covariance across draws is
the real spread between parameter sets, with run noise removed."""
import sys
import numpy as np, pandas as pd
import ensemble as e

OFF = {"skew": dict(s=0., kap=0., dv=0., epp=0., bm=0.), "violence": dict(sv=0.), "inherit": dict(rm=0., rf=0.),
       "groups": dict(eps=0., cap=0., lin=0.), "dispersal": None}

if __name__ == "__main__":
    n, seed = int(sys.argv[1]), int(sys.argv[2])
    r = np.random.default_rng(11)
    P = pd.read_csv("posterior_draws.csv").sample(n, random_state=11).to_dict("records")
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
    m["lR"] = np.log(d.R); m["share_men"], m["share_women"] = d.share_men, d.share_women
    m["dl"] = np.where(m.k == 0, m.lR, m.groupby(["draw", "rev"]).lR.diff())
    m["dmen"] = m.groupby(["draw", "rev"]).share_men.diff()
    m.to_csv(f"shapley_{seed}.csv", index=False)
    g = m.groupby("added").dl.agg(["mean", "sem"]); g["factor"] = np.exp(g["mean"]); print(g.round(3)); print(m.groupby("added").dmen.mean().round(3))
```

### `split.py`

```python
"""Accounting of log(2.5). Shapley contributions from 6 replicate runs of the same 60 parameter sets; the spread between parameter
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
for f in sorted(glob.glob("shapley_*.csv")):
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
S = json.load(open("summary.json"))
for k in ("ysel", "mtsel", "gen", "clock", "luck"):
    m, s = S["mean_log_after"][k], S["factor_shares"][k]
    rows.append((k, m, 0, np.exp(m), m / L, s[0], s[2], True) + (np.nan,) * 4)
t = pd.DataFrame(rows, columns=["added", "log", "sem", "factor", "share", "share_lo", "share_hi", "resolved", "lo_5", "lo_95", "hi_5",
                                "hi_95"]).set_index("added").round(3)
t.to_csv("split.csv"); print(R, "replicates"); print(t.to_string())
```

### `scenarios.py`

```python
"""What would it take for men to breed at half women's rate? Named worlds, 6 replicates each. python scenarios.py"""
import pandas as pd
import ensemble as e

T = dict(s=.9, kap=.03, dv=.3, epp=.04, sv=.14, cl=.5, h=.145, cvf=.25, rm=.4, rf=.3, eps=.01, cap=.4, lin=.2, mf=.55, mm=.45, bm=.2)
W = {
    "Monogamy, no violence": dict(s=0., kap=0., sv=0., epp=0., rm=0., bm=0.),
    "Typical forager": {},
    "Typical, no violence": dict(sv=0.),
    "Hiwi/Ache-level violence (45% of adult male deaths)": dict(sv=.45),
    "Constant war (70% of adult male deaths)": dict(sv=.70),
    "Constant war + open polygyny": dict(sv=.70, kap=.4, s=1.2),
    "Constant war + harems (no limit on wives)": dict(sv=.70, kap=1., s=2.),
    "Peace + harems": dict(sv=.14, kap=1., s=2.),
}
if __name__ == "__main__":
    jobs = [({**T, **v}, k) for k, v in W.items() for _ in range(6)]
    d = e.runall([j[0] for j in jobs], G=5000, seed=77)
    d["world"] = [j[1] for j in jobs]
    d["killed"] = d.pre_dead
    g = d.groupby("world", sort=False)[["share_men", "share_women", "polyg", "never_wed", "pre_dead", "Im", "If", "R", "r_father_son"]].mean()
    g["men_per_woman"] = g.share_men / g.share_women
    g.to_csv("scenarios.csv"); print(g.round(2).to_string())
```

### `test_model.py`

```python
"""Limiting cases and validation. Each case is one function so they run in parallel: python test_model.py"""
import sys
from multiprocessing import Pool
import numpy as np
import model as m

Z = dict(s=0., kap=0., dv=0., epp=0., sv=0., cl=0., h=1e-9, cvf=0., rm=0., rf=0., eps=0., cap=0., lin=0., mf=1., mm=1., bm=0.)


def R(reps=6, n=25, D=12, G=8000, **k):
    q = {**Z, **k}
    o = np.array([m.run(np.array([q[x] for x in m.NAMES], float), n, D, G, 200, i + 7, 4000) for i in range(reps)])
    r = np.log(o[:, 1] / o[:, 0])
    return np.exp(r.mean()), r.std(ddof=1) / reps ** .5, dict(zip(m.STATS, o.mean(0)))


def t_mono():
    r, se, d = R()
    return "strict monogamy, no mortality: ratio 1", r, abs(np.log(r)) < max(.12, 3 * se) and abs(d["share_men"] - d["share_women"]) < .01


def t_theory():
    r, se, d = R(kap=1.)
    th = 300 / (d["Im_kept"] + .5)
    return "Ne(Y) matches N / Var(sons)", d["neY"] / th, abs(np.log(d["neY"] / th)) < .15


def t_ratio_theory():
    r, se, d = R(kap=1.)
    th = (d["Im_kept"] + .5) / (d["If_kept"] + .5)
    return "ratio matches variance ratio", r / th, abs(np.log(r / th)) < .15


def t_random_mating():
    # women pick men at random for life; wives per man ~ Poisson(1): P(no child) = P(no child-bearing wife)
    r, se, d = R(kap=1., reps=2)
    return "random polygyny: never-wed men = 1/e", d["never_wed"], abs(d["never_wed"] - np.exp(-1)) < .012


def t_polyg_up():
    a, b = R(kap=.01, s=1., h=.14)[0], R(kap=1., s=1., h=.14)[0]
    return "more polygyny raises ratio", b / a, b > a


def t_violence():
    # needs kap > 0: under strict monogamy, killing men leaves women unmarried too
    a, b = R(sv=0., h=.14, kap=.3, reps=3)[2], R(sv=.5, h=.14, kap=.3, reps=3)[2]
    th = np.exp(-.14) - np.exp(-.14 / .5)          # extra men dead before marrying, exact
    got = b["pre_dead"] - a["pre_dead"]
    ok = abs(got - th) < .01 and a["share_men"] - b["share_men"] > .02 and abs(a["share_women"] - b["share_women"]) < .01
    return f"violence: extra pre-marital deaths {got:.3f} vs exact {th:.3f}; men's share falls, women's doesn't", a["share_men"] - b["share_men"], ok


def t_inherit():
    a, b = R(s=1.2, kap=.1, rm=0.)[0], R(s=1.2, kap=.1, rm=.8)[0]
    return "inherited status raises ratio", b / a, b / a > 1.15


def t_island():
    # whole-population sampling: T = Ne_total + share_between * (D-1)/(2 m_eff) (island model). Structure RAISES Ne(Y).
    n, D, mm, mf = 25, 12, .02, .9
    r, se, d = R(kap=0., mf=mf, mm=mm)
    T = lambda N, m: N + (D - 1) / D * (D - 1) / (2 * m * (D - 1) / D)
    th = T(n * D / (d["If_kept"] + .5), mf) / T(n * D / (d["Im_kept"] + .5), mm)
    return f"patrilocality, global sample: ratio {r:.2f} vs island theory {th:.2f}", r / th, abs(np.log(r / th)) < .2


def _guyon(seed):
    q = {**Z, "h": 1e-9}
    p = np.array([q[x] for x in m.NAMES], float)
    o = m.run(p, 150, 5, 4000, 100, seed, 3000, 3900, 0.0, 1.0)
    return o[0], o[1], o[m.STATS.index("Im_kept")]


def t_guyon1(res):
    # Guyon 2024 scenario 1: 100 generations of patrilocality with no male migration, sampled within villages.
    y, x, I = np.array(res).T
    r = x.mean() / y.mean()
    se = r * np.sqrt((x.std() / x.mean()) ** 2 + (y.std() / y.mean()) ** 2) / len(x) ** .5
    v = I.mean() + .5
    def theory(growth):
        t = np.arange(1, 101); N0 = 150 / v
        haz = 1 / (N0 * np.exp(growth * (100 - t))) if growth else np.full(100, 1 / N0)
        S = np.concatenate([[1], np.cumprod(1 - haz)])
        T0 = 750 / v
        return (T0 + 5) / (S[:-1].sum() + S[-1] * T0)
    th = theory(0.)
    return (f"Guyon scenario 1 set-up, within-village sample: {r:.2f} (se {se:.2f}) vs theory {th:.2f}; theory with their 1% "
            f"growth {theory(.01):.2f} vs their published 1.29"), r / th, abs(r - th) < 2.5 * se and abs(theory(.01) - 1.29) < .15


CASES = [t_mono, t_theory, t_ratio_theory, t_random_mating, t_polyg_up, t_violence, t_inherit, t_island]


def call(i):
    return CASES[i]()


if __name__ == "__main__":
    with Pool(6) as p:
        g = p.map_async(_guyon, range(48), chunksize=2)
        res = p.map(call, range(len(CASES)), chunksize=1)
        res.append(t_guyon1(g.get()))
    for name, v, ok in res:
        print("PASS" if ok else "FAIL", f"{name}: {v:.3f}")
    sys.exit(0 if all(r[2] for r in res) else 1)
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

### `status_check.py`

```python
"""Does the fitted model reproduce published gaps in children between high- and low-status men, and where do the
childless go? Re-runs the simulator on fitted parameter sets with every person's outcome recorded (the random stream is
untouched, so results match model.py exactly; asserted below).
Run: uv run --with numba,numpy,pandas,scipy python status_check.py

Counts per person reaching 15:
  born  = any live birth (children reaching 15 plus unseen deaths, at 57% survival to 15, Gurven & Kaplan 2007)
  to15  = any child reaching 15 at the model's raw fertility, which is that of modern, growing foragers
  kept  = any child left after random thinning to a constant population (the published 66% / 75%)
"""
import re, sys
from multiprocessing import Pool
import numpy as np, pandas as pd
import model as m, ensemble as e, scenarios as sc

src = open("model.py").read()
def rep(a, b):
    global src
    assert src.count(a) == 1, (src.count(a), a); src = src.replace(a, b)
rep("    acc = np.zeros(20)\n", "    acc = np.zeros(20)\n    RM, RF = np.zeros((G, N, 7)), np.zeros((G, N, 5))\n")
rep("        prm, prf = np.zeros(N), np.zeros(N)   # children produced\n", "        prm, prf = np.zeros(N), np.zeros(N)\n        xm, xf = np.zeros(N), np.zeros(N)\n")
rep("                    for _ in range(np.random.poisson(lam)):", "                    xm[hus[j]] += lam; xf[j] += lam\n                    for _ in range(np.random.poisson(lam)):")
rep("        if g >= burn:\n            acc[0] += 1\n", "        for i in range(N):\n            RM[g, i] = np.array([qm[i], 1.0 * alive[i], ever[i], maxw[i], prm[i], rsm[i], xm[i]])\n"
    "            RF[g, i] = np.array([1.0 * (i % 25 == 24), 1.0 * falive[i], prf[i], rsf[i], xf[i]])\n        if g >= burn:\n            acc[0] += 1\n")
rep("    return out\n\n\nSTATS", "    return out, RM, RF\n\n\nSTATS")
src = src.replace("cache=True, ", "")
ns = {"__name__": "mq"}; exec(compile(src, "mq", "exec"), ns)
N, D, G, B = 25, 12, 300, 60


def one(a):
    p, seed = a
    v = np.array([p[k] for k in m.NAMES], float)
    o, RM, RF = ns["run"](v, N, D, G, B, seed, 50)
    assert np.allclose(o, m.run(v, N, D, G, B, seed, 50), equal_nan=True)
    r = np.random.default_rng(seed); M, F = RM[B:].reshape(-1, 7), RF[B:].reshape(-1, 5)
    q, al, ev, mw, pr, kp, ex = M.T; st, fal, fpr, fkp, fex = F.T; al, fal = al > 0, fal > 0
    bm = pr + r.poisson(ex * .43 / .57); bf = fpr + r.poisson(fex * .43 / .57)
    x = {}
    for n, b, t, k, live in (("men", bm, pr, kp, al), ("women", bf, fpr, fkp, fal)):
        x |= {f"{n}_born": (b > 0).mean(), f"{n}_to15": (t > 0).mean(), f"{n}_kept": (k > 0).mean(), f"{n}_old_born": (b > 0)[live].mean(),
              f"{n}_old_to15": (t > 0)[live].mean(), f"{n}_old_kept": (k > 0)[live].mean(), f"{n}_mean_births_old": b[live].mean(),
              f"{n}_mean_to15_old": t[live].mean(), f"{n}_mean_kept": k.mean()}
    nk, dead1 = kp == 0, (ev == 0) & ~al
    x |= dict(m_dead_unwed=dead1.mean(), m_alive_unwed=((ev == 0) & al).mean(), m_wed_none=((ev > 0) & (pr == 0)).mean(), m_lost=((pr > 0) & nk).mean(),
              f_sterile=(st > 0).mean(), f_died_none=((st == 0) & ~fal & (fpr == 0)).mean(), f_lived_none=((st == 0) & fal & (fpr == 0)).mean(),
              f_lost=((fpr > 0) & (fkp == 0)).mean(), ever_two_wives=(mw >= 2).mean(), ever_two_of_wed=(mw >= 2).sum() / (ev > 0).sum())
    a = al
    for rel in (1., .5):      # status seen perfectly, or through a measure with this reliability
        z = np.sqrt(rel) * q + np.sqrt(1 - rel) * r.normal(size=len(q)); z = z[a]; y = pr[a]
        c = np.quantile(z, [.25, .5, .75]); g = np.searchsorted(c, z); qq = [y[g == i].mean() for i in range(4)]
        t = f"_{rel}"
        x |= {f"q{i+1}{t}": qq[i] / y.mean() for i in range(4)}
        x |= {f"half{t}": y[g >= 2].mean() / y[g < 2].mean(), f"quart{t}": qq[3] / qq[0], f"r{t}": np.corrcoef(z, y)[0, 1]}
    s = np.sort(kp)[::-1]; x["top10_share_kept"] = s[:len(s) // 10].sum() / s.sum()
    x["sd_old"] = pr[a].std()
    return x


if __name__ == "__main__":
    post = pd.read_csv("posterior_draws.csv").sample(280, random_state=1)
    ps = post[m.NAMES].to_dict("records")
    with Pool(7) as pool:
        d = pd.DataFrame(pool.map(one, [(p, 1000 + i) for i, p in enumerate(ps)], chunksize=5))
        W = {**sc.W, "Violence typical, monogamy + status off": dict(s=0., kap=0., epp=0., rm=0., bm=0.)}
        w = pd.DataFrame(pool.map(one, [({**sc.T, **v}, 50 + r) for v in W.values() for r in range(6)]))
    pd.concat([pd.DataFrame(ps), d], axis=1).to_csv("status_check.csv", index=False)
    print(d.quantile([.05, .5, .95]).T.round(3).to_string())
    w["world"] = [k for k in W for _ in range(6)]; w = w.groupby("world", sort=False).mean(); w.to_csv("status_worlds.csv")
    print(w[["men_kept", "women_kept", "men_to15", "women_to15", "m_dead_unwed", "m_alive_unwed", "m_wed_none", "m_lost", "ever_two_of_wed", "half_1.0", "quart_1.0", "top10_share_kept"]].round(2).to_string())
```

### `status_forced.py`

```python
"""Force status effects up to and past the four-group hunter chart (better hunters' children / worse hunters' = 1.56-2.35).
Run: uv run --with numba,numpy,pandas,scipy python status_forced.py"""
from multiprocessing import Pool
import numpy as np, pandas as pd
import status_check as c, scenarios as sc, ensemble as e
W = {"Status has no effect, monogamy": dict(s=0., kap=0., epp=0., rm=0., bm=0.),
     "Status has no effect, polygyny allowed": dict(s=0., bm=0., kap=.12),
     "Hunter gap ~1.5x": dict(s=.6, bm=.1),
     "Hunter gap ~2x": dict(s=.9, bm=.22),
     "Hunter gap ~2.4x": dict(s=1.1, bm=.32),
     "Hunter gap ~2.4x, looser polygyny": dict(s=1.1, bm=.25, kap=.12),
     "Same, 45% of men's deaths violent": dict(s=1.1, bm=.25, kap=.12, sv=.45)}
if __name__ == "__main__":
    P = [{**sc.T, **v} for v in W.values() for _ in range(6)]; k = [n for n in W for _ in range(6)]
    with Pool(7) as p: a = pd.DataFrame(p.map(c.one, [(x, 900 + i) for i, x in enumerate(P)]))
    b = e.runall(P, G=5000, seed=91)
    a["polyg"], a["R"], a["world"] = b.polyg, np.log(b.R), k
    a["diff"] = (a["q4_1.0"] - a["q1_1.0"]) * a.men_mean_to15_old
    g = a.groupby("world", sort=False)[["half_1.0", "quart_1.0", "diff", "polyg", "ever_two_of_wed", "men_kept", "women_kept", "men_old_born", "men_old_to15", "m_dead_unwed", "m_alive_unwed", "top10_share_kept", "R"]].mean()
    g["R"] = np.exp(g.R); g.to_csv("status_forced.csv"); print(g.round(2).to_string())
```

### `forager_skew_chart.py`

```python
"""How many forager men left children, and what the mtDNA:Y gap is made of.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/forager_skew_chart.py
Data: runs/2026-12-27-y-mtdna-skew-mc/ (summary.json, scenarios.csv, split.csv), built in order by ensemble.py, analyze.py,
shapley.py, split.py, scenarios.py and dispersal.py (run_all.py runs them all) on the simulator in model.py.

Question. Women's effective population size, read from mtDNA, was about 2.5 times men's, read from the Y chromosome,
between 150,000 and 12,000 years ago (Karmin et al. 2015; Poznik et al. 2013 get 2.1). How many men had to miss out on
children to produce that?

Model. An individual-based simulation of men and women living in bands. Men die at natural plus violent rates; women choose
(or are given) husbands by status, with a limit on extra wives; couples divorce, remarry and have children, more
per wife for high-status men; status passes
from father to son and fertility from mother to daughter; people move between bands; bands die out and are refounded. The
simulation records real family trees and measures how far back pairs of Y and mtDNA lines meet, which is what the DNA
measures. 1,400 parameter sets were drawn from ranges in the literature and weighted toward forager polygyny (target 11% of
married men, between Marlowe's median of 10% and mean of 14%), the status-children correlation (von Rueden & Jaeggi 2016) and
parent-child correlations in family size (target .08; the fit reaches .045 for father-son and .028 for mother-daughter, so the
share credited to inheritance may be low), then multiplied by generation length, selection on Y and mtDNA, clock error and single-tree luck, and weighted by
fit to the observed 2.5 (90% range 1.8-3.5).

Panel A. Share of people reaching age 15 who had at least one child who also reached 15. The top row is the fitted model
with its 90% interval; other rows are named what-if worlds (typical forager values except as labelled; 6 runs each). Women's
share barely differs between rows with polygyny, because a killed or passed-over man's would-be wife marries someone else.
Panel B. The contributions to the logarithm of the ratio, as multipliers: Shapley averages for the simulated mechanisms (six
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
    S = json.load(open(RUN / "summary.json"))
    sc = pd.read_csv(RUN / "scenarios.csv").set_index("world")
    sp = pd.read_csv(RUN / "split.csv").set_index("added").log
    m, w = S["share_men"]["after"], S["share_women"]["after"]

    fig = plt.figure(figsize=(12.5, 8))
    fig.text(.03, .955, "In simulation, two in three adult forager men left surviving children", fontsize=21, fontweight="bold", va="center")
    fig.text(.03, .905, "Simulated forager bands, fitted to ethnography and to the ~2.5× gap between women's and men's DNA lines, "
             "150,000–12,000 years ago", fontsize=12, color=pb.INK2, va="center")

    ax = fig.add_axes([.235, .2, .36, .6])
    rows = [("Best estimate", m[1], w[1])] + [
        (lab, sc.share_men[k], sc.share_women[k]) for lab, k in [
            ("Violence at Hiwi/Aché levels\n(45% of men's deaths)", "Hiwi/Ache-level violence (45% of adult male deaths)"),
            ("Constant war\n(70% of men's deaths)", "Constant war (70% of adult male deaths)"),
            ("Constant war,\nloose limits on wives", "Constant war + open polygyny"),
            ("Constant war,\nno limit on wives", "Constant war + harems (no limit on wives)")]]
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
    B = [("Mating: status,\nextra wives", sp["skew"]), ("Violent deaths", sp["violence"]),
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

    fig.text(.03, .035, "The DNA gap barely constrains how many men bred: fitting it moves the men's share by under a point. Panel B is "
             "loose: mating and violence could be 10–75% of the gap, and\nselection on the Y is assumed, not measured. Adults = people who reached 15. Rows below the first are what-if "
             "worlds, not estimates. Sources: Karmin 2015; Brown 2009; von Rueden & Jaeggi 2016; Marlowe\nvia Ross 2023; Gurven & Kaplan 2007; "
             "Hill 2007; Wilson Sayres 2014; Wang 2023; Blum 2006.", fontsize=8.8, color=pb.MUTED, va="bottom", linespacing=1.5)
    raw = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    fig.savefig(raw, dpi=160); plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(NOTES / f"{NAME}_wm.png")], check=True)


if __name__ == "__main__":
    main()
```
