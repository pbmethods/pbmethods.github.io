# Pro-natal income tax cut for top earners: GDP added vs the government's net gain

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/pronatal-gdp/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `build_pairs.py`

```text
Build parent-child pairs from the PSID SHELF extract, per plan.md.
Person-year rows -> parent measures (family income over all RP/SP years at ages 25-64, pooled across the father's
and mother's units; short windows around the child's age 15; parental net worth) and child measures (own-unit
family income and own earnings at several age windows; net worth at 40-55). Writes pairs.parquet and a profile.
```

### `estimate.py`

```text
Pre-registered estimates (plan.md). Statistic: rho = weighted Pearson correlation of probit(weighted within-cohort
rank) of parent and child measures; also the rank-rank slope and log-log elasticity. Family-clustered bootstrap, 500
reps. Every pre-registered variant is run and written to estimates.csv, whatever it shows.
```

### `tail_and_grandparents.py`

```text
Pre-registered tests 7 (tail vs Gaussian copula) and 8 (grandparents vs rho^2), on the primary sample/spec.
```

### `hypergamy_fiscal_chart.py`

```text
Fiscal side of the "let the bottom half of men opt out" thought experiment.

Panel A: annual revenue swing — bottom-half men (25-64, by personal income) earn nothing vs the
top 5% of earners lifting taxable income 10% — once in income-tax-only terms, once in all-federal
terms, once with the transfers opted-out men newly draw.
Panel B: forward lifetime net fiscal NPV (age 22 to death, 3% real) for a man held at a given
percentile of male earnings, under three conventions for charging public spending.

Inputs: ACS 2024 1-year PUMS (notebooks/us_public_data/acs_sexratio, built by sexratio_fetch.py).
Run:  uv run --with polars,pyarrow,matplotlib,pillow,fonttools python notebooks/hypergamy_fiscal_chart.py
Writes hypergamy_fiscal_wm.png to ~/Desktop/Recent Projects/Substack Notes/Sex Marriage recession/ and the
unwatermarked original to Substack Notes/Unwatermarked graphs/Sex Marriage recession/.
```

### `scf_targets.py`

```text
SCF 2022 calibration targets: mean net worth and capital income by household normal-income percentile, ages 45-54
and 55-64 (ranked within each age band). Five implicates: weights / 5. Writes scf_targets.csv.
```

### `wealth.py`

```text
Capital accumulation for a couple at income percentile p (man and woman each at within-sex percentile p).

Wealth W: saves s(p) of gross earnings at ages 25-64, earns 5% real total return, of which a taxable yield y(p) is
realised each year (realised gains + interest/dividends + half of pass-through business income, SCF 2022 ratio to
net worth); federal tax on it at tau_f(p), state 5%; from 65 consumes 3% of wealth a year. At the second death
(the woman's expected death age), federal estate tax 40% on wealth above $30M (two $15M exemptions, 2026 law).
s(p) is solved so that wealth at 60 matches SCF 2022 mean net worth for households aged 55-64 in the same income
band. Validation (not fitted): SCF mean wealth at 65-74; the top-1% share of income tax (IRS ~40%); estate tax
revenue (~$30B a year).
Unrealised gains compound untaxed and are stepped up at death; they reach the Treasury only through the estate tax.
```

### `spillover.py`

```text
Innovation spillovers: expected fiscal value (PV at birth) per child, by parents' income percentile, beyond the
child's own taxes. Two independent routes (do not add them; they overlap):

Route R (researchers): P(child becomes an R&D researcher | parent p) x PV over ages 25-64 of
    R&D spending per researcher-year x social benefit per $1 (Jones & Summers 2020: ~$5 conservative)
    x share of the benefit that is marginal to one extra researcher (haircut) x tax share of GDP.
    P(researcher | p) = inventor rate(p) / population mean inventor rate x researcher share of workers (~1%).
    Inventor rate by parent percentile: Bell, Chetty, Jaravel, Petkova & Van Reenen (2019): 0.8 per 1,000 below the
    median, 8 per 1,000 for the top 1%, +22% from p95 to p99 (curve between anchors is interpolated: assumed).
Route F (founders): self-made billionaire wealth per birth x 1/capture share (Nordhaus 2004: innovators capture
    ~2.2% of the surplus) x share of that surplus that shows up as measured GDP x tax share, realised around age 50,
    scaled by the same relative risk by parent income as inventors.
```

### `model.py`

```text
Lifetime net fiscal impact of cutting a parent's federal income tax by 1/6 per child (zero at 6+).

Unit: a couple at household-income percentile p (a man and a woman each at within-sex earnings percentile p:
assortative-matching approximation). Taxes and the fiscal value of children come from npv_man() in
notebooks/hypergamy_fiscal_chart.py (2024 law, 3% real, NPV at the parents' age 22).
  Cost  = PV at 22 of the couple's federal income tax x min(kids born so far, 6)/6, summed over ages 22-64,
          with births at ages A1(p) = 25 (p0) -> 31 (p100), every 2.5 years; expected over the completed-fertility
          distribution at p (SIPP 2025, ages 45-54, household-income decile), after the behavioral response.
  Benefit = induced births x expected lifetime net fiscal value of a child of a p-parent (Gaussian-copula
          mobility: Chetty rho=0.355, Clark rho=0.75; mean of a son and a daughter; own childhood charged; the
          child's own income tax reduced by the policy at the child's percentile), discounted to parents' age 22.
  Response: completed fertility n' = n (1 - s)^-eta, s = PV of the marginal child's tax cut / PV full cost of a
          child (USDA 2015 direct cost by income third in 2024 $ + mother's child penalty 2.5 x her annual earnings).
Run: uv run --with polars,pyarrow,pandas,scipy,matplotlib,fonttools python model.py
```

### `tail_gdp.py`

```text
Top-tail persistence and GDP added, for the settled design (3rd+ child, while 0-22, 20% floor, p80+ eligible,
wealth model, central spillovers, r-g 0, eta 1).

Question 1 (user): is persistence much stronger at the very top than the PSID rho 0.483, which rests on the middle of
the distribution? Scenarios for the copula correlation as a function of the PARENT's percentile:
  flat 0.483       PSID primary estimate, everywhere
  tail to 0.74     0.483 below p90, rising linearly to 0.74 at p99.5 (PSID latent / Clark surname persistence)
  tail to 0.90     0.483 below p90, rising to 0.90 at p99.5 (Bjorklund, Roine & Waldenstrom 2012: IGE ~0.9 for
                   the Swedish top 0.1%; an elasticity, used here as a rank correlation: an upper bound)
  flat 0.74        latent persistence everywhere (reference)
Question 2: GDP. Extra kids per cohort (from the model) x expected lifetime pretax earnings of each kid, given the
parent's percentile, on a fine child grid with a Pareto tail above p99 (alpha 1.7; 1.5 and 2.0 as sensitivity).
Earnings: npv_man's lifetime quantiles (LIFE_Y, prime-age male), age profile 22-64, women at FEMALE_RATIO; mean of
son and daughter. With r-g 0 and a stationary population, one cohort's lifetime total equals the steady-state
annual flow. GDP ~ earnings / 0.6 assumes capital grows alongside labor (long run); earnings alone is the floor.
Sanity row: the same earnings function applied to a whole base cohort (4.2M people) should land near US wage and
salary income (~$11-12T, BEA 2024).
```

### `pronatal_gdp_chart.py`

```text
Pro-natal income tax cut for top earners: how much bigger the top of the income distribution and the economy get,
and how little of that shows up as the government's net fiscal gain.

Policy: from the 3rd child, each child aged 0-22 takes 20% off the parents' federal income tax (labor and capital
income), so the parents always pay at least 20%. Only couples at or above the 80th percentile of lifetime income
qualify. Fertility response: completed fertility n' = n (1 - s)^-1, s = the next child's tax cut as a share of its
full cost (USDA spending + 2.5 years of the mother's earnings). Result: ~475k extra births per yearly cohort
(+11% of a 4.2M cohort), almost all to top-quintile parents (runs/2026-12-10-pronatal-tax-cut/model.py).

Where the extra children end up: Gaussian copula on income ranks. Two persistence scenarios:
- PSID: rho 0.483 everywhere, the pre-registered estimate from PSID 1968-2021 (parents' family income over all
  observed years vs the child's family income at 35-50; runs/2026-12-10-psid-mobility).
- Stronger at the top: 0.483 below the 90th percentile, rising linearly to 0.74 at the top 1% (the latent persistence
  implied by the PSID grandparent test, and Clark's surname estimates). A third scenario, rising to 0.90 (Bjorklund,
  Roine & Waldenstrom 2012: income elasticity ~0.9 for the Swedish top 0.1%), is in tail_gdp.csv, not drawn.
Panel A counts the extra adults above today's dollar thresholds for the top 10%, 1% and 0.1% of a cohort, as a share
of the people above those lines today.

GDP: each extra child's expected lifetime pretax labor earnings, given the parents' percentile, on a fine child grid
(lifetime earnings quantiles from hypergamy_fiscal_chart.py, Pareto tail above p99 with alpha 1.7, women at their
within-sex earnings ratio, ages 22-64). Panel B spreads that over the children's ages from a policy start with births
at the full response rate from year 1: year t adds every extra cohort aged 22-64. Shown as a share of the same model's
earnings for today's population ($13.9T a year; US wages and salaries are ~$12-13T), which equals the share of GDP
if capital grows in step with labor (the long-run case). Panel C converts the plateau to dollars on today's $29T GDP
and sets it next to the government's net fiscal gain per year at the plateau: the extra children's lifetime taxes
minus spending on them, plus innovation spillovers, minus the cut paid for them (r - g = 0, so one cohort's lifetime
total is the steady-state annual flow; tail_gdp.py).

Not included: the extra children's own children (persistence compounds across generations), general-equilibrium
effects on top pay, and the share of top incomes that is positional (fixed seats and slots), which would make the
GDP gain smaller than the earnings counted here.
Chart data are written to pronatal_gdp_chart.csv next to this script.
```

## Results

### `pronatal_gdp_chart.csv`

| scenario | metric | value |
|---|---|---|
| flat 0.483 | extra adults above today's top 10% line, % of today's group | 36.650 |
| flat 0.483 | extra adults above today's top 1% line, % of today's group | 61.270 |
| flat 0.483 | extra adults above today's top 0.1% line, % of today's group | 81.400 |
| flat 0.483 | GDP added at plateau, % of today | 28.230 |
| flat 0.483 | GDP added at plateau, $T/yr | 8.243 |
| flat 0.483 | government net fiscal gain, $T/yr | 0.264 |
| tail to 0.74 | extra adults above today's top 10% line, % of today's group | 53.180 |
| tail to 0.74 | extra adults above today's top 1% line, % of today's group | 110.000 |
| tail to 0.74 | extra adults above today's top 0.1% line, % of today's group | 131.000 |
| tail to 0.74 | GDP added at plateau, % of today | 38.000 |
| tail to 0.74 | GDP added at plateau, $T/yr | 11.096 |
| tail to 0.74 | government net fiscal gain, $T/yr | 0.702 |

### `tail_gdp.csv`

| scenario | extra_kids_k | benefit_B | cut_extra_B | net_user_B | top1_child_value_M | extra_adults_top10_k | extra_top10_pct_of_cohort_group | extra_adults_top1_k | extra_top1_pct_of_cohort_group | extra_adults_top0.1_k | extra_top0.1_pct_of_cohort_group | earn_T_a1.5 | earn_T_a1.7 | earn_T_a2.0 | gdp_T_a1.7 | P_top1_given_parent_top1 | P_top0.1_given_parent_top1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| flat 0.483 | 474.700 | 632 | 367.900 | 264.100 | 2.626 | 153.900 | 36.650 | 25.730 | 61.270 | 3.419 | 81.400 | 4.345 | 3.924 | 3.615 | 6.540 | 0.108 | 0.017 |
| tail to 0.74 | 474.700 | 1069 | 367.900 | 701.500 | 5.202 | 223.400 | 53.180 | 46.200 | 110 | 5.501 | 131 | 5.771 | 5.282 | 4.880 | 8.803 | 0.266 | 0.039 |
| tail to 0.90 | 474.700 | 1506 | 367.900 | 1138 | 8.119 | 273.500 | 65.110 | 69.360 | 165.100 | 4.676 | 111.300 | 6.410 | 6.044 | 5.708 | 10.070 | 0.492 | 0.038 |
| flat 0.74 | 474.700 | 1177 | 367.900 | 809.400 | 5.202 | 248.600 | 59.180 | 46.730 | 111.300 | 5.072 | 120.800 | 5.918 | 5.475 | 5.107 | 9.126 | 0.266 | 0.039 |

### `estimates.csv`

| group | variant | n | families | rho | rho_lo | rho_hi | rank_slope | ige |
|---|---|---|---|---|---|---|---|---|
| primary | PRIMARY: P all years (>=8), child fam income 35-50 | 4855 | 2820 | 0.483 | 0.452 | 0.513 | 0.483 | 0.422 |
| calibration | Chetty-like: P 5 yrs around child 15, child 28-32 | 7325 | 4053 | 0.430 | 0.403 | 0.458 | 0.426 | 0.371 |
| 1 parent window | parent window 1 yr | 4983 | 2917 | 0.426 | 0.394 | 0.454 | 0.432 | 0.269 |
| 1 parent window | parent window 3 yr | 4969 | 2904 | 0.443 | 0.413 | 0.473 | 0.447 | 0.367 |
| 1 parent window | parent window 5 yr | 4921 | 2869 | 0.455 | 0.426 | 0.487 | 0.458 | 0.400 |
| 1 parent window | parent window 10 yr | 4781 | 2762 | 0.470 | 0.438 | 0.500 | 0.470 | 0.376 |
| 1 parent window | parent window 15 yr | 4546 | 2590 | 0.478 | 0.445 | 0.509 | 0.477 | 0.400 |
| 1 parent window | parent window all yrs (>=8) | 4855 | 2820 | 0.483 | 0.451 | 0.512 | 0.483 | 0.422 |
| 1 parent window | same sample (>=15 parent yrs), window 1 | 4546 | 2590 | 0.429 | 0.396 | 0.460 | 0.436 | 0.265 |
| 1 parent window | same sample (>=15 parent yrs), window 5 | 4546 | 2590 | 0.456 | 0.421 | 0.490 | 0.457 | 0.406 |
| 1 parent window | same sample (>=15 parent yrs), window 15 | 4546 | 2590 | 0.478 | 0.443 | 0.511 | 0.477 | 0.400 |
| 1 parent window | same sample (>=15 parent yrs), all yrs | 4546 | 2590 | 0.486 | 0.454 | 0.513 | 0.484 | 0.434 |
| 2 child window | child ages 28-32 | 7245 | 3989 | 0.459 | 0.431 | 0.481 | 0.448 | 0.400 |
| 2 child window | child ages 30-39 | 6360 | 3578 | 0.502 | 0.476 | 0.526 | 0.492 | 0.428 |
| 2 child window | child ages 35-50 | 4855 | 2820 | 0.483 | 0.452 | 0.513 | 0.483 | 0.422 |
| 2 child window | child ages 40-55 | 3393 | 2018 | 0.480 | 0.444 | 0.513 | 0.485 | 0.402 |
| 3 cohort | cohort 1950s, child 35-50 | 2064 | 1250 | 0.471 | 0.427 | 0.508 | 0.476 | 0.333 |
| 3 cohort | cohort 1960s, child 35-50 | 1359 | 933 | 0.482 | 0.422 | 0.539 | 0.480 | 0.445 |
| 3 cohort | cohort 1970s, child 35-50 | 1432 | 1114 | 0.499 | 0.448 | 0.545 | 0.495 | 0.575 |
| 3 cohort | cohort 1980-85, child 30-39 | 991 | 827 | 0.546 | 0.493 | 0.598 | 0.538 | 0.619 |
| 3 cohort | cohort 1950s, child 30-39 (comparable to 1980s) | 2258 | 1306 | 0.457 | 0.410 | 0.495 | 0.449 | 0.313 |
| 3 cohort | cohort 1960s, child 30-39 (comparable to 1980s) | 1548 | 1071 | 0.497 | 0.445 | 0.545 | 0.486 | 0.401 |
| 3 cohort | cohort 1970s, child 30-39 (comparable to 1980s) | 1563 | 1194 | 0.535 | 0.487 | 0.579 | 0.523 | 0.545 |
| 4 measure | child own earnings 35-50 | 4855 | 2820 | 0.344 | 0.306 | 0.377 | 0.343 | 0.410 |
| 4 measure | sons | 2140 | 1601 | 0.463 | 0.415 | 0.503 | 0.468 | 0.445 |
| 4 measure | daughters | 2715 | 1934 | 0.501 | 0.463 | 0.534 | 0.496 | 0.405 |
| 4 measure | sons own earnings | 2140 | 1601 | 0.439 | 0.394 | 0.480 | 0.447 | 0.492 |
| 4 measure | net worth: parents 1984-99 vs child 40-55 | 3936 | 2300 | 0.465 | 0.433 | 0.498 | 0.479 | 0.450 |
| 4 measure | parent income vs child net worth 40-55 | 3910 | 2280 | 0.437 | 0.400 | 0.468 | 0.441 | 0.912 |
| 5 weights | unweighted | 4856 | 2820 | 0.512 | 0.490 | 0.536 | 0.524 | 0.517 |
| 5 weights | SRC sample only, weighted | 2851 | 1621 | 0.452 | 0.412 | 0.486 | 0.449 | 0.376 |
| 5 weights | both parents linked | 4451 | 2514 | 0.473 | 0.442 | 0.503 | 0.473 | 0.405 |
| 5 weights | one parent linked | 404 | 313 | 0.392 | 0.219 | 0.523 | 0.387 | 0.548 |
| 6 age adjust | age-and-year adjusted incomes | 4855 | 2820 | 0.480 | 0.451 | 0.506 | 0.480 | 0.499 |

## Notes and caveats

# Caveats: pro-natal income tax cut, GDP added

- **Positional incomes.** Some top pay comes from winning a fixed number of seats and slots (elite colleges, partner
  and CEO roles). Where that holds, extra top-family children push others down the ranks instead of adding output.
  The chart counts their earnings at today's dollar levels, so it is an upper bound for that share.
- **Pay effects.** Many more highly paid workers would likely lower top pay somewhat. Not modelled.
- **Capital.** GDP is read as the same share as labor earnings, which assumes capital grows alongside labor (the
  long-run case). Labor earnings alone are about 60% of the dollar figures in panel C.
- **Persistence at the very top is uncertain.** The PSID estimate (0.48) rests mostly on the middle of the
  distribution; PSID has about 15 top-1% families, and they lean less persistent than the model. The "stronger at the
  top" scenario (to 0.74) follows the PSID grandparent test and Clark's surname data. A Swedish top-0.1% estimate
  (~0.9 elasticity) would push it higher (tail_gdp.csv).
- **Top 0.1% counts are a floor.** The model's highest parent group is the top 1% as a whole.
- **One generation.** The extra children's own children are not counted; with persistence compounding, the long-run
  effect would be larger, and the plateau in panel B would keep rising.
- **Timing.** Panel B assumes the full fertility response from year 1. A slower take-up shifts the curve right.
- **Government's gain** is the net fiscal effect with no discounting (r - g = 0), after paying the cut on the extra
  children only; the cut on 3rd+ children families would have had anyway is not charged (see the run's
  floor_sweep.csv for that accounting).

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `build_pairs.py`

```python
"""Build parent-child pairs from the PSID SHELF extract, per plan.md.
Person-year rows -> parent measures (family income over all RP/SP years at ages 25-64, pooled across the father's
and mother's units; short windows around the child's age 15; parental net worth) and child measures (own-unit
family income and own earnings at several age windows; net worth at 40-55). Writes pairs.parquet and a profile."""
from pathlib import Path
import numpy as np
import pandas as pd

D = Path(__file__).resolve().parents[2] / "notebooks/us_public_data"
cols = ["ID", "YEAR", "REL", "FUID", "DEMO_BIRTH_YEAR", "DEMO_SEX", "REL_PAR_BF_ID", "REL_PAR_BM_ID", "FINC_TOT_RD",
        "EARN_TOT_RD_RP", "EARN_TOT_RD_SP", "WLTH_TOT_NET_RD", "IW"]
d = pd.read_parquet(D / "psid_slim.parquet", columns=cols)
d = d[d.REL.notna()].copy()
d["age"] = d.YEAR - 1 - d.DEMO_BIRTH_YEAR  # income refers to the prior calendar year
d["own_earn"] = np.where(d.REL == 1, d.EARN_TOT_RD_RP, np.where(d.REL == 2, d.EARN_TOT_RD_SP, np.nan))
samp = pd.read_parquet(D / "psid_marriage_slim.parquet", columns=["ID", "SAMPLE"]).drop_duplicates("ID")
head = d[d.REL.isin([1, 2])].copy()
# age adjustment (variant 6): divide by the mean family income of head/spouse units at that 5-year age bin and wave
head["abin"] = (head.age // 5) * 5
head["finc_adj"] = head.FINC_TOT_RD / head.groupby(["YEAR", "abin"]).FINC_TOT_RD.transform("mean")

# ---- profile (data-preflight) ----
prof = []
prof.append(f"person-years with REL: {len(d):,}; persons {d.ID.nunique():,}; head/spouse person-years {len(head):,}")
fy = head.drop_duplicates(["YEAR", "FUID"])
top = fy.groupby("YEAR").FINC_TOT_RD.agg(["count", "median", "max", lambda s: (s == s.max()).sum()])
top.columns = ["units", "median", "max", "n_at_max"]
prof.append("family units per wave, real median, max, n at max (topcode check):\n" + top.round(0).to_string())
prof.append(f"negative family income unit-years: {(fy.FINC_TOT_RD < 0).sum()}; zero: {(fy.FINC_TOT_RD == 0).sum()}")

# ---- parent series: one value per (parent, year) ----
def series(pid_col):
    kids = d.drop_duplicates("ID")[["ID", pid_col, "DEMO_BIRTH_YEAR"]].dropna()
    kids.columns = ["child", "pid", "cby"]
    p = head[(head.age >= 25) & (head.age <= 64)][["ID", "YEAR", "FUID", "FINC_TOT_RD", "finc_adj", "WLTH_TOT_NET_RD", "age"]]
    return kids.merge(p, left_on="pid", right_on="ID").drop(columns="ID")

ps = pd.concat([series("REL_PAR_BF_ID").assign(who="f"), series("REL_PAR_BM_ID").assign(who="m")])
ps = ps.drop_duplicates(["child", "YEAR", "FUID"])  # both parents in one unit counts once
py = ps.groupby(["child", "YEAR", "cby"], as_index=False).agg(finc=("FINC_TOT_RD", "mean"), finc_adj=("finc_adj", "mean"),
                                                             wlth=("WLTH_TOT_NET_RD", "mean"), page=("age", "mean"))
py["cage"] = py.YEAR - 1 - py.cby
py["dist15"] = (py.cage - 15).abs()


def parent_measures(g):
    out = {"P_all": g.finc.mean(), "P_n": g.finc.notna().sum(), "P_adj": g.finc_adj.mean()}
    s = g.sort_values(["dist15", "YEAR"]).finc.dropna()
    for k in (1, 3, 5, 10, 15):
        out[f"P_k{k}"] = s.iloc[:k].mean() if len(s) >= k else np.nan
    w = g[(g.YEAR.isin([1984, 1989, 1994, 1999])) & (g.page >= 35) & (g.page <= 70)].wlth.dropna()
    out["PW"] = w.mean() if len(w) else np.nan
    out["PW_n"] = len(w)
    return pd.Series(out)


P = py.groupby("child")[["finc", "finc_adj", "wlth", "page", "dist15", "YEAR"]].apply(parent_measures).reset_index()

# ---- child measures ----
c = head[["ID", "YEAR", "age", "FINC_TOT_RD", "finc_adj", "own_earn", "WLTH_TOT_NET_RD", "IW"]]
C = d.drop_duplicates("ID")[["ID", "DEMO_BIRTH_YEAR", "DEMO_SEX", "REL_PAR_BF_ID", "REL_PAR_BM_ID"]].merge(samp, on="ID", how="left")
for lo, hi in [(28, 32), (30, 39), (35, 50), (40, 55)]:
    w = c[(c.age >= lo) & (c.age <= hi)].groupby("ID").agg(
        **{f"C_{lo}_{hi}": ("FINC_TOT_RD", "mean"), f"Cn_{lo}_{hi}": ("FINC_TOT_RD", "count"),
           f"E_{lo}_{hi}": ("own_earn", "mean"), f"W_{lo}_{hi}": ("IW", lambda s: s[s > 0].mean())})
    C = C.merge(w, left_on="ID", right_index=True, how="left")
ca = c[(c.age >= 35) & (c.age <= 50)].groupby("ID").finc_adj.mean().rename("C_adj")
C = C.merge(ca, left_on="ID", right_index=True, how="left")
cw = c[(c.age >= 40) & (c.age <= 55)].groupby("ID").WLTH_TOT_NET_RD.agg(["mean", "count"])
cw.columns = ["CW", "CW_n"]
C = C.merge(cw, left_on="ID", right_index=True, how="left")
pairs = C.merge(P, left_on="ID", right_on="child", how="inner")
pairs["family"] = pairs.REL_PAR_BF_ID.fillna(-pairs.REL_PAR_BM_ID)
pairs["both_parents"] = pairs.REL_PAR_BF_ID.notna() & pairs.REL_PAR_BM_ID.notna()
pairs.to_parquet("pairs.parquet", index=False)

prof.append(f"children with any parent income years: {len(pairs):,}")
for lo, hi in [(28, 32), (30, 39), (35, 50), (40, 55)]:
    ok = pairs[f"C_{lo}_{hi}"].notna()
    prof.append(f"  child {lo}-{hi}: with C {ok.sum():,}; primary-eligible (P_n>=8, Cn>=4, born 1950-85): "
                f"{(ok & (pairs.P_n >= 8) & (pairs[f'Cn_{lo}_{hi}'] >= 4) & pairs.DEMO_BIRTH_YEAR.between(1950, 1985)).sum():,}")
prof.append("primary-eligible by birth decade:\n" + pairs[(pairs.P_n >= 8) & (pairs.Cn_35_50 >= 4)].groupby(
    (pairs.DEMO_BIRTH_YEAR // 10) * 10).size().to_string())
prof.append("parent years distribution (P_n) quantiles: " + str(pairs.P_n.quantile([.1, .25, .5, .75, .9]).to_dict()))
prof.append("sample codes among pairs:\n" + pairs.SAMPLE.value_counts(dropna=False).to_string())
prof.append("raw rows (5 random primary-eligible pairs):\n" + pairs[(pairs.P_n >= 8) & (pairs.Cn_35_50 >= 4)].sample(
    5, random_state=1)[["ID", "DEMO_BIRTH_YEAR", "DEMO_SEX", "P_all", "P_n", "C_35_50", "Cn_35_50", "E_35_50", "PW", "CW"]].round(0).to_string())
Path("data-profile.md").write_text("# Data profile (build_pairs.py)\n\n```\n" + "\n\n".join(prof) + "\n```\n")
print("\n\n".join(prof[2:]))
```

### `estimate.py`

```python
"""Pre-registered estimates (plan.md). Statistic: rho = weighted Pearson correlation of probit(weighted within-cohort
rank) of parent and child measures; also the rank-rank slope and log-log elasticity. Family-clustered bootstrap, 500
reps. Every pre-registered variant is run and written to estimates.csv, whatever it shows."""
import numpy as np
import pandas as pd
from scipy.stats import norm

rng = np.random.default_rng(20261210)
pairs = pd.read_parquet("pairs.parquet")
pairs["decade"] = (pairs.DEMO_BIRTH_YEAR // 10) * 10
B = 500


def wrank(x, w, grp):
    r = np.empty(len(x))
    for g in np.unique(grp):
        i = np.where(grp == g)[0]
        o = i[np.argsort(x[i], kind="mergesort")]
        cw = np.cumsum(w[o])
        r[o] = (cw - w[o] / 2) / cw[-1]
    return r


def stats(px, cx, w, grp):
    rp, rc = wrank(px, w, grp), wrank(cx, w, grp)
    zp, zc = norm.ppf(rp), norm.ppf(rc)

    def wcorr(a, b):
        ma, mb = np.average(a, weights=w), np.average(b, weights=w)
        return np.average((a - ma) * (b - mb), weights=w) / np.sqrt(np.average((a - ma) ** 2, weights=w) * np.average((b - mb) ** 2, weights=w))

    def wslope(y, x, ww):
        mx, my = np.average(x, weights=ww), np.average(y, weights=ww)
        return np.average((x - mx) * (y - my), weights=ww) / np.average((x - mx) ** 2, weights=ww)
    pos = (px > 0) & (cx > 0)
    return wcorr(zp, zc), wslope(rc, rp, w), wslope(np.log(cx[pos]), np.log(px[pos]), w[pos])


def run(name, df, pcol, ccol, wcol, group="variant", unweighted=False, boot=True):
    df = df[df[pcol].notna() & df[ccol].notna()].copy()
    if not unweighted:
        df = df[df[wcol] > 0]
    w = np.ones(len(df)) if unweighted else df[wcol].to_numpy(float)
    px, cx, grp = df[pcol].to_numpy(float), df[ccol].to_numpy(float), df.decade.to_numpy()
    rho, slope, ige = stats(px, cx, w, grp)
    lo = hi = np.nan
    if boot:
        fam = df.family.to_numpy()
        uf = np.unique(fam)
        idx_by = pd.Series(np.arange(len(df))).groupby(fam).apply(np.array).to_dict()
        bs = []
        for _ in range(B):
            pick = rng.choice(uf, len(uf))
            ii = np.concatenate([idx_by[f] for f in pick])
            bs.append(stats(px[ii], cx[ii], w[ii], grp[ii])[0])
        lo, hi = np.percentile(bs, [2.5, 97.5])
    row = dict(group=group, variant=name, n=len(df), families=df.family.nunique(), rho=rho, rho_lo=lo, rho_hi=hi,
               rank_slope=slope, ige=ige)
    print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in row.items()}, flush=True)
    return row


base = pairs[pairs.DEMO_BIRTH_YEAR.between(1950, 1985) & (pairs.P_n >= 8)]
prim = base[base.Cn_35_50 >= 4]
rows = [run("PRIMARY: P all years (>=8), child fam income 35-50", prim, "P_all", "C_35_50", "W_35_50", "primary")]
# 9 / calibration: Chetty-like
cal = pairs[pairs.DEMO_BIRTH_YEAR.between(1950, 1985) & (pairs.Cn_28_32 >= 2)]
rows.append(run("Chetty-like: P 5 yrs around child 15, child 28-32", cal, "P_k5", "C_28_32", "W_28_32", "calibration"))
# 1 parent window
pw = pairs[pairs.DEMO_BIRTH_YEAR.between(1950, 1985) & (pairs.Cn_35_50 >= 4)]
for k in (1, 3, 5, 10, 15):
    rows.append(run(f"parent window {k} yr", pw, f"P_k{k}", "C_35_50", "W_35_50", "1 parent window"))
rows.append(run("parent window all yrs (>=8)", prim, "P_all", "C_35_50", "W_35_50", "1 parent window"))
same = pw[pw.P_k15.notna()]
for k in (1, 5, 15):
    rows.append(run(f"same sample (>=15 parent yrs), window {k}", same, f"P_k{k}", "C_35_50", "W_35_50", "1 parent window"))
rows.append(run("same sample (>=15 parent yrs), all yrs", same, "P_all", "C_35_50", "W_35_50", "1 parent window"))
# 2 child age window
for lo_, hi_ in [(28, 32), (30, 39), (35, 50), (40, 55)]:
    rows.append(run(f"child ages {lo_}-{hi_}", base[base[f"Cn_{lo_}_{hi_}"] >= (2 if hi_ - lo_ < 6 else 4)],
                    "P_all", f"C_{lo_}_{hi_}", f"W_{lo_}_{hi_}", "2 child window"))
# 3 cohorts
for dec in (1950, 1960, 1970):
    rows.append(run(f"cohort {dec}s, child 35-50", prim[prim.decade == dec], "P_all", "C_35_50", "W_35_50", "3 cohort"))
c80 = base[(base.DEMO_BIRTH_YEAR >= 1980) & (base.Cn_30_39 >= 4)]
rows.append(run("cohort 1980-85, child 30-39", c80, "P_all", "C_30_39", "W_30_39", "3 cohort"))
for dec in (1950, 1960, 1970):
    sub = base[(base.decade == dec) & (base.Cn_30_39 >= 4)]
    rows.append(run(f"cohort {dec}s, child 30-39 (comparable to 1980s)", sub, "P_all", "C_30_39", "W_30_39", "3 cohort"))
# 4 measures
rows.append(run("child own earnings 35-50", prim, "P_all", "E_35_50", "W_35_50", "4 measure"))
rows.append(run("sons", prim[prim.DEMO_SEX == 1], "P_all", "C_35_50", "W_35_50", "4 measure"))
rows.append(run("daughters", prim[prim.DEMO_SEX == 2], "P_all", "C_35_50", "W_35_50", "4 measure"))
rows.append(run("sons own earnings", prim[prim.DEMO_SEX == 1], "P_all", "E_35_50", "W_35_50", "4 measure"))
wl = pairs[pairs.DEMO_BIRTH_YEAR.between(1950, 1985) & (pairs.PW_n >= 1) & (pairs.CW_n >= 2)]
rows.append(run("net worth: parents 1984-99 vs child 40-55", wl, "PW", "CW", "W_40_55", "4 measure"))
rows.append(run("parent income vs child net worth 40-55", wl[wl.P_n >= 8], "P_all", "CW", "W_40_55", "4 measure"))
# 5 weights/sample
rows.append(run("unweighted", prim, "P_all", "C_35_50", "W_35_50", "5 weights", unweighted=True))
rows.append(run("SRC sample only, weighted", prim[prim.SAMPLE == 1], "P_all", "C_35_50", "W_35_50", "5 weights"))
rows.append(run("both parents linked", prim[prim.both_parents], "P_all", "C_35_50", "W_35_50", "5 weights"))
rows.append(run("one parent linked", prim[~prim.both_parents], "P_all", "C_35_50", "W_35_50", "5 weights"))
# 6 age adjustment
rows.append(run("age-and-year adjusted incomes", prim, "P_adj", "C_adj", "W_35_50", "6 age adjust"))
pd.DataFrame(rows).round(4).to_csv("estimates.csv", index=False)
```

### `tail_and_grandparents.py`

```python
"""Pre-registered tests 7 (tail vs Gaussian copula) and 8 (grandparents vs rho^2), on the primary sample/spec."""
import numpy as np
import pandas as pd
from scipy.stats import norm, multivariate_normal
from estimate import wrank, pairs, B, rng

prim = pairs[pairs.DEMO_BIRTH_YEAR.between(1950, 1985) & (pairs.P_n >= 8) & (pairs.Cn_35_50 >= 4)
             & pairs.C_35_50.notna() & (pairs.W_35_50 > 0)].copy()
w = prim.W_35_50.to_numpy()
prim["rp"] = wrank(prim.P_all.to_numpy(), w, prim.decade.to_numpy())
prim["rc"] = wrank(prim.C_35_50.to_numpy(), w, prim.decade.to_numpy())
RHO = 0.483


def copula_cond(rho, p_lo, c_lo):
    """P(child rank > c_lo | parent rank > p_lo) under a Gaussian copula."""
    a, b = norm.ppf(p_lo), norm.ppf(c_lo)
    joint = multivariate_normal([0, 0], [[1, rho], [rho, 1]]).cdf([-a, -b])  # P(Zp > a, Zc > b) by symmetry
    return joint / (1 - p_lo)


out = ["## Tail test (child family income 35-50 vs parents' all-years family income)"]
for p_lo in (0.99, 0.95, 0.90, 0.80):
    s = prim[prim.rp > p_lo]
    for c_lo in (0.90, 0.80, 0.50):
        emp = np.average(s.rc > c_lo, weights=s.W_35_50)
        # bootstrap CI by family
        fams = s.family.unique()
        bs = []
        for _ in range(B):
            pick = rng.choice(fams, len(fams))
            ss = s.set_index("family").loc[pick]
            bs.append(np.average(ss.rc > c_lo, weights=ss.W_35_50))
        lo, hi = np.percentile(bs, [2.5, 97.5])
        out.append(f"parents top {100 - p_lo * 100:.0f}% (n={len(s)}, families {len(fams)}): child top {100 - c_lo * 100:.0f}% "
                   f"= {emp:.2f} [{lo:.2f}, {hi:.2f}]  copula at rho {RHO}: {copula_cond(RHO, p_lo, c_lo):.2f}"
                   f"  at 0.355: {copula_cond(0.355, p_lo, c_lo):.2f}  at 0.75: {copula_cond(0.75, p_lo, c_lo):.2f}")
prim["pv"] = np.minimum((prim.rp * 20).astype(int), 19)
mv = prim.groupby("pv").apply(lambda g: pd.Series({"n": len(g), "mean_child_rank": np.average(g.rc, weights=g.W_35_50)}),
                              include_groups=False)
zs = norm.ppf((mv.index + 0.5) / 20)
sim = np.random.default_rng(1).standard_normal((400000, 2))
zp = sim[:, 0]
zc = RHO * zp + np.sqrt(1 - RHO ** 2) * sim[:, 1]
cop = [norm.cdf(zc[(norm.cdf(zp) >= v / 20) & (norm.cdf(zp) < (v + 1) / 20)]).mean() for v in mv.index]
mv["copula_rho_0.483"] = cop
out.append("\n## Mean child rank by parent ventile (copula comparison)\n" + mv.round(3).to_string())

# ---- grandparents ----
g = pairs.set_index("ID")
trip = []
for _, r in pairs[pairs.C_30_39.notna() & (pairs.Cn_30_39 >= 3) & (pairs.W_30_39 > 0)].iterrows():
    for par in (r.REL_PAR_BF_ID, r.REL_PAR_BM_ID):
        if pd.notna(par) and par in g.index:
            pr = g.loc[par]
            if isinstance(pr, pd.DataFrame):
                pr = pr.iloc[0]
            if pd.notna(pr.P_all) and pr.P_n >= 5 and pd.notna(pr.C_35_50) and pr.Cn_35_50 >= 3:
                trip.append(dict(child=r.ID, cdec=r.decade, w=r.W_30_39, gp=pr.P_all, par=pr.C_35_50,
                                 parP=r.P_all, kid=r.C_30_39, gfam=pr.family))
                break
t = pd.DataFrame(trip).dropna()
ww = t.w.to_numpy()
for col in ("gp", "par", "kid"):
    t["z_" + col] = norm.ppf(wrank(t[col].to_numpy(), ww, np.zeros(len(t))))


def gstats(t):
    c = np.corrcoef(np.vstack([t.z_gp, t.z_par, t.z_kid]))  # unweighted within triplets
    X = np.column_stack([np.ones(len(t)), t.z_par, t.z_gp])
    beta = np.linalg.lstsq(X, t.z_kid, rcond=None)[0]
    return c[0, 1], c[1, 2], c[0, 2], beta[2]


r_gp, r_pk, r_gk, bg = gstats(t)
gf = t.gfam.unique()
bs = [gstats(t.set_index("gfam").loc[rng.choice(gf, len(gf))].reset_index()) for _ in range(B)]
bs = np.array(bs)
diff = bs[:, 2] - bs[:, 0] * bs[:, 1]
out.append(f"\n## Grandparent test (n={len(t)} grandchildren, {len(gf)} grandparent families; grandchild ages 30-39, "
           f"parent 35-50, grandparents' family income)\n"
           f"r(grandparent, parent) = {r_gp:.3f}; r(parent, grandchild) = {r_pk:.3f}; product = {r_gp * r_pk:.3f}\n"
           f"r(grandparent, grandchild) = {r_gk:.3f}; excess over product = {r_gk - r_gp * r_pk:.3f} "
           f"[{np.percentile(diff, 2.5):.3f}, {np.percentile(diff, 97.5):.3f}]\n"
           f"grandparent coefficient controlling for parent = {bg:.3f} [{np.percentile(bs[:, 3], 2.5):.3f}, {np.percentile(bs[:, 3], 97.5):.3f}]")
# exploratory (not pre-registered): latent-status AR(1) reading, y = lambda*h + e, h_t = beta*h_{t-1} + u.
# Then r(gp,par) = r(par,kid) = lambda^2*beta and r(gp,kid) = lambda^2*beta^2, so beta = r(gp,kid)/geomean(r1,r2).
lat = bs[:, 2] / np.sqrt(bs[:, 0] * bs[:, 1])
out.append(f"EXPLORATORY latent persistence beta = {r_gk / np.sqrt(r_gp * r_pk):.3f} "
           f"[{np.percentile(lat, 2.5):.3f}, {np.percentile(lat, 97.5):.3f}]; reliability lambda^2 = "
           f"{np.sqrt(r_gp * r_pk) / (r_gk / np.sqrt(r_gp * r_pk)):.3f}. Also consistent with a direct grandparent effect "
           f"(wealth, networks) or with noisier measurement of the middle generation; the data do not separate these.")
txt = "\n".join(out)
open("tail_and_grandparents.md", "w").write("# Tail and grandparent tests\n\n```\n" + txt + "\n```\n")
print(txt)
```

### `hypergamy_fiscal_chart.py`

```python
"""Fiscal side of the "let the bottom half of men opt out" thought experiment.

Panel A: annual revenue swing — bottom-half men (25-64, by personal income) earn nothing vs the
top 5% of earners lifting taxable income 10% — once in income-tax-only terms, once in all-federal
terms, once with the transfers opted-out men newly draw.
Panel B: forward lifetime net fiscal NPV (age 22 to death, 3% real) for a man held at a given
percentile of male earnings, under three conventions for charging public spending.

Inputs: ACS 2024 1-year PUMS (notebooks/us_public_data/acs_sexratio, built by sexratio_fetch.py).
Run:  uv run --with polars,pyarrow,matplotlib,pillow,fonttools python notebooks/hypergamy_fiscal_chart.py
Writes hypergamy_fiscal_wm.png to ~/Desktop/Recent Projects/Substack Notes/Sex Marriage recession/ and the
unwatermarked original to Substack Notes/Unwatermarked graphs/Sex Marriage recession/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import polars as pl

HERE = Path(__file__).resolve().parent
PQ = HERE / "us_public_data" / "acs_sexratio" / "pq" / "acs1_2024"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = Path("Sex Marriage recession")
OUT = NOTES / "Unwatermarked graphs" / SUB  # original; the _wm copy goes to NOTES / SUB
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
BLUE, ORANGE = pb.NAVY, pb.RED  # panel B: baseline convention / with his own childhood
GRIND, GRIND_ALPHA = pb.RED, .45  # panel A: the top-5% grind comparison (income tax solid, other taxes tinted)
# Panel A segments: taxes lost (grays, dark -> light), spending saved (navy, dark -> light), children
SEG_COLORS = [*pb.GRAYS[::-1], *pb.NAVY_RAMP[::-1], pb.MUTE]

# ---- 2024 tax law ---------------------------------------------------------------------------
STD = 14_600
BRACKETS = [(0, .10), (11_600, .12), (47_150, .22), (100_525, .24), (191_950, .32), (243_725, .35),
            (609_350, .37)]  # single filer
SS_BASE = 168_600


def income_tax(y):
    t = np.maximum(np.asarray(y, float) - STD, 0)
    out = np.zeros_like(t)
    for i, (lo, r) in enumerate(BRACKETS):
        hi = BRACKETS[i + 1][0] if i + 1 < len(BRACKETS) else np.inf
        out += r * np.clip(t - lo, 0, hi - lo)
    return out


def payroll_tax(y):  # both halves: the employer half is borne by the worker
    y = np.maximum(np.asarray(y, float), 0)
    return .124 * np.minimum(y, SS_BASE) + .029 * y + .009 * np.maximum(y - 200_000, 0)


def state_local_rate(pct):  # ITEP Who Pays (7th ed., 2024), effective state+local rate by income group
    return np.interp(pct, [10, 30, 50, 70, 87.5, 97, 99.5], [.114, .101, .096, .090, .084, .077, .072])


def acs():
    return (pl.scan_parquet(PQ / "*.parquet")
            .select(["SEX", "AGEP", "PINCP", "PWGTP"])
            .with_columns(pl.col("AGEP").cast(pl.Int32), pl.col("PINCP").cast(pl.Float64).fill_null(0),
                          pl.col("PWGTP").cast(pl.Float64))
            .filter(pl.col("AGEP") >= 18).collect().to_pandas())


def wquant(x, w, q):
    o = np.argsort(x)
    c = np.cumsum(w[o]) / w.sum()
    return np.interp(q, c, x[o])


# ---- Panel A: "they just disappear" vs "the top 5% grind" -----------------------------------------
def men_by_age(df, lo_pct, hi_pct):
    """ACS men 25-64 whose personal income is in [lo_pct, hi_pct) of men 25-64: count by single year of age."""
    men = df[(df.SEX == "1") & df.AGEP.between(25, 64)]
    inc, w = men.PINCP.clip(lower=0).values, men.PWGTP.values
    lo, hi = wquant(inc, w, lo_pct / 100), wquant(inc, w, hi_pct / 100) if hi_pct < 100 else np.inf
    sel = men[(inc >= lo) & (inc < hi)] if lo_pct > 0 else men[inc < hi]
    return sel.groupby("AGEP").PWGTP.sum()


def bottom_half_cells(df, bins=25):
    """ACS men 25-64 below the male median, grouped by age x income-percentile cell: (age, pct, income, weight)."""
    men = df[(df.SEX == "1") & df.AGEP.between(25, 64)]
    inc, w = men.PINCP.clip(lower=0).values, men.PWGTP.values
    o = np.argsort(inc, kind="stable")
    pct = np.empty(len(inc))
    pct[o] = 100 * (np.cumsum(w[o]) - w[o] / 2) / w.sum()
    low = men.assign(inc=inc, pct=pct, w=w)[pct < 50]
    low = low.assign(cell=(low.pct // (50 / bins)).astype(int))
    g = low.groupby(["AGEP", "cell"]).apply(
        lambda x: pd.Series({"pct": np.average(x.pct, weights=x.w), "inc": np.average(x.inc, weights=x.w),
                             "w": x.w.sum()}), include_groups=False).reset_index()
    return g


def disappear_parts(cells, public):
    """If every bottom-half man vanished today: NPV of what is lost (taxes, negative) and saved (spending, positive).
    Each man keeps today's income, moved along the male age-earnings profile until 65 (no regression to the mean)."""
    tot = {}
    for r in cells.itertuples():
        c = npv_man(r.pct, public, a0=r.AGEP, components=True, base=r.inc / age_mult(r.AGEP))
        for k, v in c.items():
            tot[k] = tot.get(k, 0) + r.w * v
    return {"Income tax": -tot["it"], "Payroll tax": -tot["pt"], "State & local tax": -tot["sl"],
            "Social Security & Medicare": tot["ss"] + tot["medicare"], "Medicaid, ACA, SNAP": tot["mt"],
            "Services (per-head cost)": tot["public"]}


# The top 5% is calibrated to IRS returns, not ACS: ACS top-codes incomes and leaves out most capital income,
# which is where the top 5%'s 61% of income tax comes from (IRS SOI 2022: 38.3% of AGI, 61.0% of tax).
FY24_INCOME_TAX = 2.43e12  # CBO, individual income tax receipts
AVG_RATE_ALL = .145  # IRS 2022, income tax / AGI, all returns
TOP5_TAX = .610 * FY24_INCOME_TAX
TOP5_AGI = .383 * FY24_INCOME_TAX / AVG_RATE_ALL
TOP5_STATE_RATE = .075  # ITEP, top 5%


def grind_annual(k):
    """Extra taxes per year if the top 5% lift AGI by k: income tax in proportion (the 6%-for-10% framing),
    plus 3.8% Medicare/NIIT and state & local tax on the extra income."""
    return k * TOP5_TAX + k * TOP5_AGI * (.038 + TOP5_STATE_RATE)


# Bottom-half men's births per 1,000 per year by 5-year age band: PSID 2005-21 (own earnings below the
# age-band median, household heads and spouses), scaled by 0.84 so the PSID male TFR (~1.92) matches the
# national ~1.62. Implied bottom-half male TFR ~1.4 vs ~1.8 for the top half.
BOTTOM_ASFR = {20: 61.6, 25: 88.6, 30: 90.8, 35: 59.8, 40: 27.1, 45: 5.5, 50: 1.9, 55: 0}
ASFR_SCALE = 1.62 / 1.92
CHILD_RANK = (33, .34)  # Chetty et al. 2014: child income rank ≈ 33 + 0.34 × parent rank


def forgone_children(cells, public):
    """NPV today of the net fiscal cost of the children bottom-half men would still have fathered:
    each child's birth-to-death NPV (own childhood included, half sons, half daughters), discounted from birth."""
    total = 0
    for r in cells.itertuples():
        child_pct = CHILD_RANK[0] + CHILD_RANK[1] * r.pct
        at_birth = np.mean([npv_man(child_pct, public, child=True, female=f) for f in (False, True)]) * (1 + R) ** -22
        births = sum(BOTTOM_ASFR[(x // 5) * 5] / 1000 * ASFR_SCALE * (1 + R) ** -(x - r.AGEP)
                     for x in range(int(r.AGEP), 60))
        total += r.w * births * -at_birth
    return total


def grind_total(ages, k):
    """NPV of the extra taxes over the remaining careers (to 65) of top-5% men, by their ACS age mix:
    (federal income tax, everything else)."""
    shares = ages / ages.sum()
    annuity = sum(sh * sum((1 + R) ** -t for t in range(65 - a)) for a, sh in shares.items())
    return k * TOP5_TAX * annuity, (grind_annual(k) - k * TOP5_TAX) * annuity


# ---- Panel B: lifetime NPV ---------------------------------------------------------------------
# Lifetime male earnings quantiles (prime-age annual average, 2024 $). ACS men 35-54 above the median;
# the bottom is compressed vs a single-year cross-section because lifetime ranks average out
# transitory zero-income years (Guvenen et al. 2022 lifetime-earnings dispersion).
LIFE_Q = np.array([5, 10, 25, 50, 75, 90, 95, 99])
LIFE_Y = np.array([12_000, 20_000, 36_000, 62_000, 105_000, 180_000, 255_000, 610_000])
AGE_PROFILE = {22: .55, 25: .77, 35: 1.0, 45: 1.08, 55: .93}  # ACS male medians by age band / 35-44
LE_Q = [1, 10, 25, 50, 75, 90, 99]
LE_AGE = [73, 77, 80, 82.5, 84.5, 86, 87]  # Chetty et al. 2016, men's expected age at death at 40
R = .03

# Public spending charged per adult per year (2024 $), on top of modelled transfers:
# K-12 (~$17k x 13 yrs) + child Medicaid/CHIP and other child spending (~$3k x 18 yrs), carried to age 22 at 3%
CHILDHOOD_AT_22 = sum(17_000 * 1.03 ** (22 - a) for a in range(5, 18)) + sum(3_000 * 1.03 ** (22 - a) for a in range(18))
CONVENTIONS = [  # label, public spending per adult-year, own childhood charged?, color, linestyle
    ("Transfers only (CBO / Auerbach–Kotlikoff style)", 0, False, BLUE, ":"),
    ("+ state/local & non-defense services, average cost", 6_000, False, BLUE, "--"),
    ("All public spending per head, incl. defense & debt interest", 11_500, False, BLUE, "-"),
    ("… plus his own childhood (school, child health)", 11_500, True, ORANGE, "-"),
]


def age_mult(a):
    ks = sorted(AGE_PROFILE)
    return AGE_PROFILE[max(k for k in ks if k <= a)]


# Women's income at the same within-sex percentile, as a share of men's (ACS 2024, ages 35-54), and their
# longer lives (Chetty et al. 2016: ~5 years at most income ranks)
FEMALE_Q, FEMALE_RATIO, FEMALE_EXTRA_YEARS = [25, 40, 50, 60, 75], [.42, .60, .66, .68, .71], 5


def npv_man(pct, public=0.0, child=False, components=False, a0=22, mult=1.0, base=None, female=False, health_g=0.0,
            other_rev=0.0):
    """Forward NPV at age a0 of a man at earnings percentile pct (earnings scaled by mult).
    base: his prime-age (35-44) earnings; defaults to the lifetime-earnings quantile for pct.
    other_rev: federal revenue not modelled by tax (corporate, customs, excise, estate, other) as a share of his
    income (earnings, then Social Security), i.e. allocated in proportion to income."""
    base = (np.exp(np.interp(pct, LIFE_Q, np.log(LIFE_Y))) if base is None else base) * mult
    death = np.interp(pct, LE_Q, LE_AGE)
    if female:
        base *= np.interp(pct, FEMALE_Q, FEMALE_RATIO)
        death += FEMALE_EXTRA_YEARS
    ages = np.arange(a0, max(int(np.ceil(death)), a0 + 1))
    earn = np.array([base * age_mult(a) if a < 65 else 0 for a in ages])
    disc = (1 + R) ** -(ages - a0)
    it, pt, sl = income_tax(earn), payroll_tax(earn), state_local_rate(pct) * earn
    # Social Security: PIA on 35-year AIME, 2024 bend points, claimed at 67
    aime = min(base, SS_BASE) * np.mean([age_mult(a) for a in range(30, 65)]) / 12
    pia = .9 * min(aime, 1_174) + .32 * np.clip(aime - 1_174, 0, 7_078 - 1_174) + .15 * max(aime - 7_078, 0)
    ss = np.where(ages >= 67, 12 * pia, 0)
    sl = sl + other_rev * (earn + ss)  # booked with state & local tax: neither is federal income or payroll
    taxes = it + pt + sl
    medicare = np.where(ages >= 85, 22_000, np.where(ages >= 75, 16_000, np.where(ages >= 65, 9_000, 0)))
    # means-tested: Medicaid/ACA/SNAP by working-age earnings; Medicaid long-term care for the poor in old age
    mt = np.where(ages < 65, np.interp(earn, [0, 21_000, 40_000, 60_000], [5_000, 3_500, 800, 0]),
                  np.interp(pct, [0, 30, 50], [5_000, 1_500, 0]))
    # health spending (Medicare, Medicaid/ACA) growing faster than wages, from today
    hg = (1 + health_g) ** (ages - a0)
    medicare, mt = medicare * hg, mt * hg
    spend = ss + medicare + mt + public
    net = (taxes - spend) * disc
    child_cost = CHILDHOOD_AT_22 if child and a0 == 22 else 0
    if components:
        return dict(taxes=(taxes * disc).sum(), it=(it * disc).sum(), pt=(pt * disc).sum(), sl=(sl * disc).sum(), ss=(ss * disc).sum(), medicare=(medicare * disc).sum(),
                    mt=(mt * disc).sum(), public=(public * disc).sum(), child=child_cost, net=net.sum() - child_cost)
    return net.sum() - child_cost


def multiple_pct(public, child, k):
    """Lowest percentile whose lifetime taxes reach k times the spending on him (NPV)."""
    ps = np.linspace(50, 99.9, 1000)
    for p in ps:
        c = npv_man(p, public, child, components=True)
        if c["taxes"] >= k * (c["ss"] + c["medicare"] + c["mt"] + c["public"] + c["child"]):
            return p
    return np.nan


def breakeven(public, child, health_g=0.0):
    ps = np.linspace(1, 99.5, 400)
    v = np.array([npv_man(p, public, child, health_g=health_g) for p in ps])
    return ps[np.argmax(v > 0)]


def main():
    df = acs()
    cells, top_ages = bottom_half_cells(df), men_by_age(df, 95, 100)
    print(f"bottom-half men 25-64: {cells.w.sum()/1e6:.1f}M; top-5%: {top_ages.sum()/1e6:.1f}M")
    parts = [disappear_parts(cells, pub) for _, pub, ch, _, _ in CONVENTIONS if not ch]
    parts = parts[:2]  # transfers only; + services (headline)
    kids = dict(parts[1], **{"Their future children (net)": forgone_children(cells, CONVENTIONS[1][1])})
    parts = [dict(pt, **{"Their future children (net)": 0}) for pt in parts] + [kids]
    gone = [(lab, sum(pt.values()) / 1e12) for lab, pt in zip(["t", "s", "k"], parts)]
    print("disappear parts $T:", [{k[:12]: round(v / 1e12, 1) for k, v in pt.items()} for pt in parts])
    grind = [(k, *(v / 1e12 for v in grind_total(top_ages, k))) for k in (.05, .10, .20)]
    print("disappear $T:", [(l[:20], round(v, 1)) for l, v in gone], "grind $T:", [(k, round(it + other, 2)) for k, it, other in grind])
    ps = np.linspace(2, 99, 300)
    curves = [(lab, [npv_man(p, pub, ch) / 1e3 for p in ps], col, ls, breakeven(pub, ch), (pub, ch))
              for lab, pub, ch, col, ls in CONVENTIONS if ls == "-"]  # panel B: average-cost conventions only
    for lab, _, _, _, be, _ in curves:
        print(f"{lab}: breakeven p{be:.0f}")

    fig, (a1, a2) = plt.subplots(1, 2, figsize=(14, 6.4), gridspec_kw=dict(width_ratios=[1, 1.25], wspace=.32))

    # Panel A ------------------------------------------------------------------------------------
    short = ["Transfers only", "+ state/local & non-defense\nservices (headline)", "+ the children they'd\nstill have had"]
    rows = [f"Bottom-half men vanish\n{lab}" for lab in short] + [f"Top-5% men earn {k:.0%} more" for k, *_ in grind]
    y = -np.arange(len(rows), dtype=float)
    y[3:] -= .6
    for yi, pt, (_, net), hl in zip(y, parts, gone, [False, True, False]):
        lo = hi = 0
        for (k, v), col in zip(pt.items(), SEG_COLORS):
            v /= 1e12
            if v < 0:
                a1.barh(yi, v, .62, left=lo, color=col, alpha=1 if hl else .6)
                if hl:
                    a1.text(lo + v / 2, yi, f"−{abs(v):.1f}", ha="center", va="center", fontsize=8.5,
                            color=SURFACE if col != SEG_COLORS[2] else INK)
                lo += v
            elif v > 0:
                a1.barh(yi, v, .62, left=hi, color=col, alpha=1 if hl else .6)
                if hl and v > 3:
                    a1.text(hi + v / 2, yi, f"+{v:.1f}", ha="center", va="center", fontsize=8.5,
                            color=SURFACE if col in SEG_COLORS[3:5] else INK)
                hi += v
        a1.plot(net, yi, "D", color=INK, ms=7, zorder=5)
        a1.text(hi + .4, yi, f"net +${net:.1f}T", va="center", ha="left", fontsize=10.5, color=INK,
                fontweight="bold" if hl else "normal")
    for yi, (k, it, other) in zip(y[3:], grind):
        al = 1 if k == .10 else .55
        a1.barh(yi, it, .62, color=GRIND, alpha=al)
        a1.barh(yi, other, .62, left=it, color=GRIND, alpha=al * GRIND_ALPHA)
        if it > 1.5:
            a1.text(it / 2, yi, f"+{it:.1f}", ha="center", va="center", fontsize=8.5, color=SURFACE)
        a1.text(it + other + .4, yi, f"+${it + other:.1f}T", va="center", ha="left", fontsize=10.5, color=INK)
    from matplotlib.patches import Patch
    from matplotlib.lines import Line2D
    handles = [Patch(color=c, label=("Lost: " if i < 3 else "Saved: ") + k) for i, (k, c) in enumerate(zip(parts[0], SEG_COLORS))]
    handles.append(Line2D([], [], marker="D", color=INK, ls="", ms=7, label="Net"))
    handles += [Patch(color=GRIND, label="Gained: income tax"), Patch(color=GRIND, alpha=GRIND_ALPHA, label="Gained: Medicare/NIIT, state tax")]
    a1.legend(handles=handles, loc="upper center", bbox_to_anchor=(.42, -.08), ncol=2, fontsize=8.6, frameon=False,
              columnspacing=1.2, handlelength=1.1, labelcolor=INK)
    a1.set_yticks(y, rows, fontsize=9.5)
    a1.axvline(0, color=INK, lw=.8)
    a1.set_xlim(min(sum(v for v in pt.values() if v < 0) for pt in parts) / 1e12 * 1.08,
                max(sum(v for v in pt.values() if v > 0) for pt in parts) / 1e12 * 1.3)
    a1.xaxis.set_major_formatter(lambda t, _: ("−" if t < 0 else "+" if t > 0 else "") + f"${abs(t):.0f}T")
    a1.tick_params(colors=MUTED, labelsize=10)
    a1.tick_params(axis="y", length=0, labelcolor=INK)
    a1.xaxis.grid(True, color=GRID, lw=.6)
    a1.yaxis.grid(False)
    a1.set_title("A. Fiscal gain to everyone else, NPV today", loc="left", fontsize=13, color=INK,
                 fontweight="bold", pad=12)

    # Panel B ------------------------------------------------------------------------------------
    for lab, v, col, ls, be, _ in curves:
        a2.plot(ps, v, color=col, ls=ls, lw=2.2, label=f"{lab}\nbreakeven ≈ p{be:.0f}")
        a2.plot([be], [0], "o", color=col, ms=6, zorder=5)
    two_x = multiple_pct(11_500, True, 2)
    v2 = npv_man(two_x, 11_500, True) / 1e3
    a2.plot([two_x], [v2], "o", color=ORANGE, ms=7, mfc=SURFACE, mew=2, zorder=6)
    a2.annotate(f"Pays 2× what he costs ≈ p{two_x:.0f}\n(~${np.exp(np.interp(two_x, LIFE_Q, np.log(LIFE_Y))) / 1e3:.0f}k/yr at prime age)",
                xy=(two_x, v2), xytext=(82, 2_400), fontsize=9.5, color=INK, ha="center", multialignment="center",
                arrowprops=dict(arrowstyle="-", color=MUTED, lw=.8))
    a2.axhline(0, color=INK, lw=.8)
    a2.axvspan(0, 50, color="#f0efec", zorder=0)
    a2.text(25, 1_500, "bottom half\nof men", ha="center", fontsize=10, color=MUTED)
    a2.set_xscale("function", functions=(lambda x: -np.log(100.5 - x), lambda u: 100.5 - np.exp(-u)))
    a2.set_xticks([25, 50, 75, 90, 95, 99], ["p25", "p50", "p75", "p90", "p95", "p99"])
    a2.set_xlim(2, 99.3)
    a2.set_ylim(-1_000, 5_500)
    a2.set_yticks(range(-1_000, 5_001, 1_000), [("−" if t < 0 else "") + f"${abs(t) / 1e3:g}M" if t else "0"
                                               for t in range(-1_000, 5_001, 1_000)])
    a2.grid(axis="y", color=GRID, lw=.6)
    a2.tick_params(colors=MUTED, labelsize=10)
    a2.set_xlabel("Man's lifetime-earnings percentile (log-odds scale)", color=MUTED, fontsize=10)
    a2.set_title("B. Lifetime net fiscal contribution from age 22, NPV per man", loc="left", fontsize=13,
                 color=INK, fontweight="bold", pad=12)
    a2.legend(loc="upper left", fontsize=8.6, frameon=True, facecolor=SURFACE, edgecolor="none", framealpha=.95,
               labelcolor=INK, borderaxespad=.2)

    fig.suptitle(f"If below-median men vanished, the books gain ~${gone[1][1]:.0f}T — {gone[1][1] / (grind[1][1] + grind[1][2]):.0f}x a 10% grind at the top",
                 x=.01, ha="left", fontsize=17, fontweight="bold", color=INK, y=1.02)
    fig.text(.01, -.18, "\n".join([
        "Baseline assumption: the bottom half of men (25–64, below the median personal income, ACS 2024) disappear today. "
        "Their future taxes and all future spending on them stop; nobody else's earnings change.",
        "A: gain = −(sum of their forward NPVs at current age); each man keeps today's income along the male age-earnings "
        "profile, with no regression to the mean. Defense and debt interest are not counted: they don't shrink when people vanish.",
        "Children: future births at bottom-half male fertility (PSID 2005–21, scaled to US male TFR: ≈1.4 lifetime, 0.32 still to come per man today), each child's "
        "birth-to-death NPV at rank 33 + 0.34 × father's (Chetty et al. 2014),",
        "half sons, half daughters (women: ACS income at the same percentile, +5 years of life). Assumes their partners don't have those children with other men.",
        "Top 5%: IRS 2022 (61% of income tax, "
        "38% of AGI); +k income adds k of their income tax, plus 3.8% Medicare/NIIT and 7.5% state tax on the extra income,",
        "over top-5% men's remaining careers to 65 (they average 48, so fewer years left than the bottom half).",
        "B: 2024 tax law, single filer, both payroll halves, ITEP state/local rates; Social Security from the benefit "
        "formula; Medicare by age; Medicaid/ACA/SNAP by earnings;",
        f"life expectancy by income (Chetty et al. 2016). Red line adds ~${CHILDHOOD_AT_22/1e3:.0f}k of his own "
        "childhood spending carried to age 22. 3% real discount, no wage growth. Excludes corporate tax, disability, "
        "child credits."]),
        fontsize=8.3, color=MUTED, ha="left", va="top")

    OUT.mkdir(parents=True, exist_ok=True)
    out = OUT / "hypergamy_fiscal.png"
    fig.savefig(out, dpi=200, bbox_inches="tight", facecolor=SURFACE)
    print("wrote", out)
    wm = NOTES / SUB / (out.stem + "_wm.png")
    wm.parent.mkdir(parents=True, exist_ok=True)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)


if __name__ == "__main__":
    main()
```

### `scf_targets.py`

```python
"""SCF 2022 calibration targets: mean net worth and capital income by household normal-income percentile, ages 45-54
and 55-64 (ranked within each age band). Five implicates: weights / 5. Writes scf_targets.csv."""
from pathlib import Path
import numpy as np
import pandas as pd

F = Path.home() / "src/revimg/notebooks/us_public_data/rscfp2022.dta"
d = pd.read_stata(F, columns=["y1", "wgt", "age", "networth", "norminc", "wageinc", "kginc", "intdivinc", "bussefarminc"])
d["w"] = d.wgt / 5
d["capinc"] = d.kginc + d.intdivinc
rows = []
for lo, hi in [(45, 54), (55, 64), (65, 74)]:
    g = d[d.age.between(lo, hi)].copy()
    o = g.norminc.rank(method="first")
    g = g.sort_values("norminc")
    cw = g.w.cumsum() - g.w / 2
    g["pct"] = cw / g.w.sum() * 100
    for a, b in [(0, 50), (50, 75), (75, 90), (90, 95), (95, 99), (99, 100), (99.9, 100)]:
        x = g[(g.pct >= a) & (g.pct < b)]
        wm = lambda c: np.average(x[c], weights=x.w)
        rows.append(dict(ages=f"{lo}-{hi}", band=f"p{a}-{b}", n=len(x) // 5, networth=wm("networth"),
                         median_nw=x.networth.iloc[np.searchsorted(x.w.cumsum(), x.w.sum() / 2)],
                         wage=wm("wageinc"), capinc=wm("capinc"), bus=wm("bussefarminc"), norminc=wm("norminc")))
t = pd.DataFrame(rows)
t["cap_yield"] = t.capinc / t.networth
t.to_csv("scf_targets.csv", index=False)
pd.set_option("display.width", 200)
print(t.round(3).to_string())
```

### `wealth.py`

```python
"""Capital accumulation for a couple at income percentile p (man and woman each at within-sex percentile p).

Wealth W: saves s(p) of gross earnings at ages 25-64, earns 5% real total return, of which a taxable yield y(p) is
realised each year (realised gains + interest/dividends + half of pass-through business income, SCF 2022 ratio to
net worth); federal tax on it at tau_f(p), state 5%; from 65 consumes 3% of wealth a year. At the second death
(the woman's expected death age), federal estate tax 40% on wealth above $30M (two $15M exemptions, 2026 law).
s(p) is solved so that wealth at 60 matches SCF 2022 mean net worth for households aged 55-64 in the same income
band. Validation (not fitted): SCF mean wealth at 65-74; the top-1% share of income tax (IRS ~40%); estate tax
revenue (~$30B a year).
Unrealised gains compound untaxed and are stepped up at death; they reach the Treasury only through the estate tax.
"""
from pathlib import Path
import sys

import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE))
import model as m  # noqa: E402

fc = m.fc
R_TOT, CONSUME, STATE_K, ESTATE_RATE, EXEMPT = 0.05, 0.03, 0.05, 0.40, 30e6
BAND_P = [25, 62.5, 82.5, 92.5, 97, 99.5]  # band midpoints: p0-50, 50-75, 75-90, 90-95, 95-99, 99-100
T = pd.read_csv(HERE / "scf_targets.csv")
_t55 = T[T.ages == "55-64"].set_index("band")
_t65 = T[T.ages == "65-74"].set_index("band")
BANDS = ["p0-50", "p50-75", "p75-90", "p90-95", "p95-99", "p99-100"]
TARGET60 = np.array([_t55.loc[b, "networth"] for b in BANDS])
TARGET70 = np.array([_t65.loc[b, "networth"] for b in BANDS])
YIELD = np.array([(_t55.loc[b, "capinc"] + 0.5 * _t55.loc[b, "bus"]) / _t55.loc[b, "networth"] for b in BANDS])
TAU_F_P, TAU_F = [0, 50, 75, 90, 95, 99.5], [0.0, 0.10, 0.15, 0.18, 0.22, 0.25]  # federal rate on that income: assumed


def couple_earn(p):
    ages = np.arange(22, 110)
    out = np.zeros(len(ages))
    for female in (False, True):
        base = np.exp(np.interp(p, fc.LIFE_Q, np.log(fc.LIFE_Y)))
        if female:
            base *= np.interp(p, fc.FEMALE_Q, fc.FEMALE_RATIO)
        out += np.array([base * fc.age_mult(a) if a < 65 else 0 for a in ages])
    return ages, out


def death_age(p):  # second death: the woman
    return np.interp(p, fc.LE_Q, fc.LE_AGE) + fc.FEMALE_EXTRA_YEARS


def path(p, s, y=None):
    """Wealth, realised taxable capital income, federal and state capital tax by age 22..death, and estate tax."""
    ages, earn = couple_earn(p)
    y = np.interp(p, BAND_P, YIELD) if y is None else y
    tf = np.interp(p, TAU_F_P, TAU_F)
    d = death_age(p)
    W, rows = 0.0, []
    for a, e in zip(ages, earn):
        if a > d:
            break
        inc = y * W
        fed, st = tf * inc, STATE_K * inc
        cons = CONSUME * W if a >= 65 else 0.0
        rows.append((a, W, inc, fed, st))
        W = W * (1 + R_TOT) - fed - st - cons + (s * e if 25 <= a < 65 else 0.0)
    estate = ESTATE_RATE * max(W - EXEMPT, 0.0)
    df = pd.DataFrame(rows, columns=["age", "W", "capinc", "fed", "state"])
    return df, estate, d


def solve_s(p, target):
    lo, hi = 0.0, 3.0
    for _ in range(60):
        mid = (lo + hi) / 2
        w60 = path(p, mid)[0].set_index("age").W.get(60, 0)
        lo, hi = (mid, hi) if w60 < target else (lo, mid)
    return (lo + hi) / 2


S_BAND = np.array([solve_s(p, t) for p, t in zip(BAND_P, TARGET60)])


def s_of(p):
    return float(np.interp(p, BAND_P, S_BAND))


# Collections calibration (applied after the SCF wealth fit): effective capital tax and estate tax actually collected
# are far below statutory (deferral, step-up, losses, trusts, charity, valuation discounts). Scaled so steady-state
# federal income tax (labor + capital) is ~$2.5T and estate tax ~$30B a year.
K_CAP, K_EST = 1.0, 1.0
_CACHE = {}


def capital_taxes(p):
    """Couple's capital tax by age (fed, state) and estate tax (collections-calibrated), with death age."""
    key = round(float(p), 3)
    if key not in _CACHE:
        df, estate, d = path(p, s_of(p))
        df = df.assign(fed=df.fed * K_CAP, state=df.state * K_CAP)
        _CACHE[key] = (df, estate * K_EST, d)
    return _CACHE[key]


def _calibrate():
    global K_CAP, K_EST
    ps = m.PS
    saved, m.WEALTH = m.WEALTH, False  # calibrate against labor-only income tax
    try:
        lab = np.array([m.couple(p)[1].sum() for p in ps]).mean() * 2.1e6
    finally:
        m.WEALTH = saved
    cap = np.array([path(p, s_of(p))[0].fed.sum() for p in ps]).mean() * 2.1e6
    est = np.array([path(p, s_of(p))[1] for p in ps]).mean() * 2.1e6
    K_CAP = (2.5e12 - lab) / cap
    K_EST = 30e9 / est
    _CACHE.clear()


_calibrate()


if __name__ == "__main__":
    print("savings rate of gross earnings solved per band (s>1 = wealth beyond what earnings can fund):")
    for b, p, s, t60, t70 in zip(BANDS, BAND_P, S_BAND, TARGET60, TARGET70):
        df, estate, d = path(p, s)
        w = df.set_index("age").W
        _, earn = couple_earn(p)
        print(f"  {b:8s} p{p:<5} s={s:5.2f} prime earnings ${earn[13]/1e3:,.0f}k | W60 model ${w.get(60)/1e6:6.2f}M "
              f"target ${t60/1e6:6.2f}M | W70 model ${w.get(70)/1e6:6.2f}M SCF ${t70/1e6:6.2f}M (not fitted) | "
              f"yield {np.interp(p, BAND_P, YIELD):.3f} | estate tax ${estate/1e6:.1f}M at {d:.0f}")
    # validation: cross-sectional income tax share of top 1% (labor + capital), and estate tax revenue
    ps = m.PS
    lab = np.array([m.couple(p)[1][:43].sum() for p in ps])  # lifetime labor fed income tax, undiscounted
    print(f"collections calibration: capital tax x{K_CAP:.2f}, estate tax x{K_EST:.3f}")
    cap = np.array([capital_taxes(p)[0].fed.sum() for p in ps])
    est = np.array([capital_taxes(p)[1] for p in ps])
    tot = lab + cap
    print(f"\nlifetime federal income tax share of top 1% couples: labor only {lab[-1]/lab.sum():.1%}, "
          f"labor+capital {tot[-1]/tot.sum():.1%}  (IRS cross-section ~40%)")
    print(f"capital share of all federal income tax: {cap.sum()/tot.sum():.1%}")
    print(f"implied annual totals (2.1M couples per cohort, steady state): income tax ${tot.mean()*2.1e6/1e12:.2f}T, "
          f"estate tax ${est.mean()*2.1e6/1e9:.0f}B (actual ~$30B)")
```

### `spillover.py`

```python
"""Innovation spillovers: expected fiscal value (PV at birth) per child, by parents' income percentile, beyond the
child's own taxes. Two independent routes (do not add them; they overlap):

Route R (researchers): P(child becomes an R&D researcher | parent p) x PV over ages 25-64 of
    R&D spending per researcher-year x social benefit per $1 (Jones & Summers 2020: ~$5 conservative)
    x share of the benefit that is marginal to one extra researcher (haircut) x tax share of GDP.
    P(researcher | p) = inventor rate(p) / population mean inventor rate x researcher share of workers (~1%).
    Inventor rate by parent percentile: Bell, Chetty, Jaravel, Petkova & Van Reenen (2019): 0.8 per 1,000 below the
    median, 8 per 1,000 for the top 1%, +22% from p95 to p99 (curve between anchors is interpolated: assumed).
Route F (founders): self-made billionaire wealth per birth x 1/capture share (Nordhaus 2004: innovators capture
    ~2.2% of the surplus) x share of that surplus that shows up as measured GDP x tax share, realised around age 50,
    scaled by the same relative risk by parent income as inventors.
"""
import numpy as np

TAX_SHARE_GDP = 0.27  # US federal + state + local tax revenue / GDP: assumed round figure

# Bell et al. anchors (per 1,000 children); points between anchors are an assumed smooth curve
INV_P = [0, 25, 50, 75, 90, 95, 99, 99.5, 100]
INV_R = [0.6, 0.7, 0.8, 1.4, 2.6, 4.6, 5.6, 8.0, 8.0]

PARAMS = dict(  # central, low, high
    rd_per_researcher=(500_000, 400_000, 600_000),  # US R&D ~$890B (NSF 2022) / ~1.7M FTE researchers: assumed
    benefit_per_dollar=(5.0, 5.0, 10.0),  # Jones & Summers 2020: '$5 conservative', $10-20 with corrections
    marginal_haircut=(0.5, 0.25, 1.0),  # extra researcher adds less than the average (crowding, budgets): assumed
    researcher_share=(0.01, 0.008, 0.012),  # FTE researchers / workers: assumed
    selfmade_wealth=(3.5e12, 2.5e12, 4.5e12),  # US self-made billionaire wealth (Forbes 2024 ~$5.7T total): assumed share
    births_covered=(2.0e8, 2.2e8, 1.8e8),  # birth cohorts ~1935-1990 that produced them
    capture_share=(0.022, 0.033, 0.013),  # Nordhaus 2004 full text: 2.2% central, range 1.3%-3.3%
    gdp_share_of_surplus=(0.9, 0.5, 1.0),  # Nordhaus measures the surplus via nonfarm-business MFP, i.e. in measured output
)


def inventor_rate(p):
    return np.interp(p, INV_P, INV_R) / 1000


def relative_risk(ps):
    grid = np.arange(0.5, 100, 1.0)
    return inventor_rate(ps) / inventor_rate(grid).mean()


def researcher_route(ps, r=0.03, case=0):
    g = {k: v[case] for k, v in PARAMS.items()}
    ages = np.arange(25, 65)
    pv_career = (g["rd_per_researcher"] * g["benefit_per_dollar"] * g["marginal_haircut"] * TAX_SHARE_GDP
                 * (1 + r) ** -ages.astype(float)).sum()
    return relative_risk(ps) * g["researcher_share"] * pv_career, pv_career


def founder_route(ps, r=0.03, case=0):
    g = {k: v[case] for k, v in PARAMS.items()}
    per_birth = (g["selfmade_wealth"] / g["births_covered"] / g["capture_share"] * g["gdp_share_of_surplus"]
                 * TAX_SHARE_GDP * (1 + r) ** -50.0)
    return relative_risk(ps) * per_birth, per_birth


if __name__ == "__main__":
    ps = np.array([25.5, 50.5, 75.5, 90.5, 95.5, 99.5])
    print("population mean inventor rate per 1,000:", round(inventor_rate(np.arange(0.5, 100, 1.0)).mean() * 1000, 2))
    for case, lab in [(0, "central"), (1, "low"), (2, "high")]:
        rr, career = researcher_route(ps, case=case)
        fr, pb = founder_route(ps, case=case)
        print(f"{lab:8s} researcher career PV at birth ${career/1e6:.1f}M; founder fiscal PV per average birth ${pb/1e3:.0f}k")
        print("   parent pct:", list(ps))
        print("   researchers $k/child:", [round(x / 1e3) for x in rr])
        print("   founders    $k/child:", [round(x / 1e3) for x in fr])
```

### `model.py`

```python
"""Lifetime net fiscal impact of cutting a parent's federal income tax by 1/6 per child (zero at 6+).

Unit: a couple at household-income percentile p (a man and a woman each at within-sex earnings percentile p:
assortative-matching approximation). Taxes and the fiscal value of children come from npv_man() in
notebooks/hypergamy_fiscal_chart.py (2024 law, 3% real, NPV at the parents' age 22).
  Cost  = PV at 22 of the couple's federal income tax x min(kids born so far, 6)/6, summed over ages 22-64,
          with births at ages A1(p) = 25 (p0) -> 31 (p100), every 2.5 years; expected over the completed-fertility
          distribution at p (SIPP 2025, ages 45-54, household-income decile), after the behavioral response.
  Benefit = induced births x expected lifetime net fiscal value of a child of a p-parent (Gaussian-copula
          mobility: Chetty rho=0.355, Clark rho=0.75; mean of a son and a daughter; own childhood charged; the
          child's own income tax reduced by the policy at the child's percentile), discounted to parents' age 22.
  Response: completed fertility n' = n (1 - s)^-eta, s = PV of the marginal child's tax cut / PV full cost of a
          child (USDA 2015 direct cost by income third in 2024 $ + mother's child penalty 2.5 x her annual earnings).
Run: uv run --with polars,pyarrow,pandas,scipy,matplotlib,fonttools python model.py
"""
import sys
from pathlib import Path

import numpy as np
import pandas as pd
from scipy.stats import norm

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(Path.home() / "src/revimg/notebooks"))
import hypergamy_fiscal_chart as fc  # noqa: E402

R = fc.R
PS = np.arange(0.5, 100, 1.0)  # parent and child percentiles (1-pt grid)
FERT = pd.read_csv(HERE / "fert_by_income.csv").query("rank == 'r_hh' and sex == 'all'")
KCOLS = [f"k{j}" for j in range(7)]
# smooth to deciles (two ventiles each), then interpolate to the 1-pt grid
_dec = FERT.assign(d=(FERT.pct // 10)).groupby("d")[KCOLS].apply(lambda x: x.mean())
_dec = _dec.div(_dec.sum(axis=1), axis=0)
DIST = np.array([[np.interp(p, _dec.index * 10 + 5, _dec[c]) for c in KCOLS] for p in PS])
DIST /= DIST.sum(axis=1, keepdims=True)
COUPLES_PER_YEAR = 2.1e6  # ~4.2M people per single-year cohort at 22 / 2
DESIGN = 'share'  # 'share': 1/(6-START) of tax per child; 'value': credit = THETA x E[child value | p]
THETA = 0.5
ELIG_P = 0.0  # only couples at or above this lifetime income percentile qualify
FLOOR = 0.0  # 'share' design: parents always pay at least this share of their income tax (cut maxes at 1-FLOOR)
VSCHED = np.zeros(100)  # E[child value at birth | parent p], set by run() for the value design
ANNUITY23 = sum(1.03 ** -t for t in range(23))  # at the 3% base rate
CAP = None  # max $ off per eligible child per year (None = uncapped)
WINDOW = None  # None: cut lasts for life after each birth; 23: only while the child is 0-22
START = 0  # children before the cut begins: cut = (min(k,6) - START)/(6 - START); 0 = the proposed policy
PRICE_FLOOR = 0.3  # money can't offset more than 70% of a child's cost (pregnancy, time): assumed
CONVENTIONS = {"services only ($6k)": 6_000, "all spending per head ($11.5k)": 11_500, "transfers only ($0)": 0}
MOBILITY = {"Chetty (rho 0.355)": 2 * np.sin(np.pi * 0.341 / 6), "Clark (rho 0.75)": 0.75}


def set_rate(r):
    """Change the real discount rate everywhere (this module and the fiscal model)."""
    global R
    R = r
    fc.R = r


def tax_by_age(p, female):
    base = np.exp(np.interp(p, fc.LIFE_Q, np.log(fc.LIFE_Y)))
    if female:
        base *= np.interp(p, fc.FEMALE_Q, fc.FEMALE_RATIO)
    ages = np.arange(22, 65)
    earn = np.array([base * fc.age_mult(a) for a in ages])
    return ages, fc.income_tax(earn), base


WEALTH = False  # True: add capital-income tax from the SCF-calibrated wealth path (wealth.py), to death


def couple(p, irs_scale=1.0):
    ages, tm, _ = tax_by_age(p, False)
    _, tw, wbase = tax_by_age(p, True)
    tax = (tm + tw) * (irs_scale(p) if callable(irs_scale) else irs_scale)
    if WEALTH:
        import wealth
        cap, _, _ = wealth.capital_taxes(p)
        full = np.arange(22, int(cap.age.max()) + 1)
        lab = np.zeros(len(full))
        lab[: len(ages)] = tax
        capfed = np.zeros(len(full))
        capfed[(cap.age - 22).astype(int).values] = cap.fed.values
        return full, lab + capfed, wbase
    return ages, tax, wbase


# IRS calibration: model income tax lacks capital income and the top tail (p99 earnings capped at $610k). Rescale by
# band so shares match IRS SOI 2022 (top 1% 40.4%, top 5% 61.0%, top 10% ~72%, top 25% ~87%, top 50% ~97.7%; via
# Tax Foundation; top-5% from the IRS figure in hypergamy_fiscal_chart.py) and the under-65 total is ~$2.2T.
BANDS = [0, 50, 75, 90, 95, 99, 100]
IRS_SHARE = [.023, .107, .15, .11, .206, .404]
IRS_TOTAL = 2.2e12


def _irs_mult():
    ann = np.array([couple(p)[1].mean() for p in PS])  # mean annual couple tax 22-64
    national = ann * 43 * COUPLES_PER_YEAR / len(PS)
    mult = {}
    for b in range(6):
        m = (PS >= BANDS[b]) & (PS < BANDS[b + 1])
        mult[b] = IRS_SHARE[b] * IRS_TOTAL / national[m].sum()
    return mult


def irs_scale_fn():
    mult = _irs_mult()
    return lambda p: mult[min(np.searchsorted(BANDS, p, side="right") - 1, 5)]


def first_birth_age(p):
    return np.interp(p, [0, 100], [25, 31])


def pv_cut(p, k, irs_scale=1.0):
    """PV at 22 of the couple's tax cut with k children. Each child of birth order START+1..6 takes 1/(6-START) off
    the parents' income tax: from its birth on (WINDOW None), or only while it is aged 0..WINDOW-1."""
    if not k or p < ELIG_P:
        return 0.0
    ages, tax, _ = couple(p, irs_scale)
    births = first_birth_age(p) + 2.5 * np.arange(k)
    active = ages[:, None] >= births[None, :]
    if WINDOW is not None:
        active &= ages[:, None] < births[None, :] + WINDOW
    order = np.arange(k)
    eligible = (order >= START) & (order < 6)
    n_el = (active & eligible[None, :]).sum(axis=1)
    if DESIGN == "value":  # credit worth THETA x expected child value (PV at birth), spread over ages 0-22
        per_year = THETA * max(np.interp(p, PS, VSCHED), 0.0) / ANNUITY23
        cut = np.minimum(tax, n_el * per_year)
        return (cut * (1 + R) ** -(ages - 22)).sum()
    cut = tax * np.minimum(n_el / (6 - START), 1.0) * (1 - FLOOR)
    if CAP is not None:
        cut = np.minimum(cut, n_el * CAP)
    return (cut * (1 + R) ** -(ages - 22)).sum()


def pv_tax(p, irs_scale=1.0):
    ages, tax, _ = couple(p, irs_scale)
    return (tax * (1 + R) ** -(ages - 22)).sum()


def child_cost_at_birth(p):
    direct = np.interp(p, [16.7, 50, 83.3], [174_690, 233_610, 372_210]) * 1.33  # USDA 2015 $, CPI to 2024
    _, _, wbase = couple(p)
    return direct + 2.5 * wbase


def shift(dist, d):
    """Move every family below 6 kids up by d (fractional mix of floor/ceil), capped at 6."""
    out = np.zeros(7)
    lo, fr = int(np.floor(d)), d - np.floor(d)
    for k, w in enumerate(dist):
        if k == 6:
            out[6] += w
            continue
        out[min(k + lo, 6)] += w * (1 - fr)
        out[min(k + lo + 1, 6)] += w * fr
    return out


def marginal_s(i, irs_scale=1.0):
    """Mean over families below 6 of (PV at birth of the next child's tax cut) / (PV full cost of a child)."""
    p, dist = PS[i], DIST[i]
    cuts = [pv_cut(p, k, irs_scale) for k in range(8)]
    s = []
    for k in range(6):
        birth = first_birth_age(p) + 2.5 * k
        s.append((cuts[k + 1] - cuts[k]) * (1 + R) ** (birth - 22) / child_cost_at_birth(p))
    return np.average(s, weights=dist[:6]), cuts


def child_value_at_birth(public, rho, cut_share, irs_scale=1.0):
    """E[NPV at birth of a child] for each parent percentile: mean of son and daughter, policy cut on own tax.
    irs_scale: the same income-tax calibration as the parents (a callable of the child's percentile)."""
    vals = []
    for c in PS:
        v = 0
        k = irs_scale(c) if callable(irs_scale) else irs_scale
        for f in (False, True):
            comp = fc.npv_man(c, public, child=True, components=True, female=f)
            v += (comp["net"] + comp["it"] * (k - 1) - comp["it"] * k * cut_share(c)) / 2
        if WEALTH:  # half of the household's capital and estate taxes at the child's percentile
            import wealth
            cap, est, d = wealth.capital_taxes(c)
            disc = (1 + R) ** -(cap.age.values - 22.0)
            v += 0.5 * (((cap.fed + cap.state).values * disc).sum() + est * (1 + R) ** -(d - 22)
                        - (cap.fed.values * disc).sum() * cut_share(c))
        vals.append(v * (1 + R) ** -22)
    vals = np.array(vals)
    zp, zc = norm.ppf(PS / 100), norm.ppf(PS / 100)
    s = np.sqrt(1 - rho ** 2)
    trans = norm.pdf((zc[None, :] - rho * zp[:, None]) / s) / norm.pdf(zc)[None, :]  # density on the rank grid
    trans /= trans.sum(axis=1, keepdims=True)
    return trans @ vals


def run(eta=None, public=6_000, rho=MOBILITY["Chetty (rho 0.355)"], irs_scale=1.0, fixed_dn=None, dn_scale=None,
        floor=None, own_cut=True, child_irs=True, spill=None):
    global PRICE_FLOOR, VSCHED
    if DESIGN == "value":
        VSCHED = child_value_at_birth(public, rho, lambda c: 0, irs_scale if child_irs else 1.0)
        if spill is not None:
            VSCHED = VSCHED + spill(PS)
    if floor is not None:
        PRICE_FLOOR = floor
    rows = []
    for i, p in enumerate(PS):
        s, cuts = marginal_s(i, irs_scale)
        n0 = DIST[i] @ np.arange(7)
        if fixed_dn is not None:
            dn_target = fixed_dn
        elif dn_scale is not None:
            dn_target = dn_scale * n0
        else:
            dn_target = n0 * (max(1 - s, PRICE_FLOOR) ** -eta - 1)
        d = dn_target / max(1 - DIST[i][6], 1e-9)
        new = shift(DIST[i], d)
        dn = new @ np.arange(7) - n0
        cost = new @ np.array(cuts[:7])
        cost_static = DIST[i] @ np.array(cuts[:7])
        rows.append(dict(p=p, s=s, n0=n0, dn=dn, cost=cost, cost_static=cost_static, pv_tax=pv_tax(p, irs_scale),
                         birth_age=first_birth_age(p) + 2.5 * n0))
    df = pd.DataFrame(rows)
    share = np.interp  # cut share of own tax at the child's percentile, from this policy world
    cs = (df.cost / df.pv_tax).fillna(0).values
    v = child_value_at_birth(public, rho, (lambda c: share(c, df.p, cs)) if own_cut else (lambda c: 0),
                             irs_scale if child_irs else 1.0)
    if spill is not None:  # innovation spillover per child (PV at birth), by parent percentile: spillover.py
        v = v + spill(PS)
    df["child_value_birth"] = v
    df["benefit"] = df.dn * v * (1 + R) ** -(df.birth_age - 22)
    df["net"] = df.benefit - df.cost
    return df


def summarize(df):
    return dict(dn=df.dn.mean(), cost=df.cost.mean(), cost_static=df.cost_static.mean(), benefit=df.benefit.mean(),
                net=df.net.mean(), top10_net=df[df.p > 90].net.mean(), top10_dn=df[df.p > 90].dn.mean(),
                cost_per_induced=(df.cost.mean() - 0) / max(df.dn.mean(), 1e-9),
                national_net_T=df.net.mean() * COUPLES_PER_YEAR / 1e12)


def breakeven_dn(public, rho, irs_scale=1.0, top=90):
    """Induced kids per couple (uniform, above percentile `top`) at which those couples' net fiscal impact is zero."""
    f = lambda d: run(public=public, rho=rho, irs_scale=irs_scale, fixed_dn=d).pipe(lambda x: x[x.p > top]).net.mean()
    if f(5.9) < 0:
        return np.nan
    lo, hi = 0.0, 5.9
    for _ in range(25):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if f(mid) < 0 else (lo, mid)
    return (lo + hi) / 2


if __name__ == "__main__":
    irs = irs_scale_fn()
    out = []
    for tax_lab, sc in [("model taxes", 1.0), ("IRS-calibrated", irs)]:
        for conv, pub in CONVENTIONS.items():
            for mob, rho in MOBILITY.items():
                for lab, kw in [("eta 0 (no response)", dict(eta=0)), ("eta 0.25", dict(eta=.25)),
                                ("eta 0.5", dict(eta=.5)), ("eta 1", dict(eta=1)),
                                ("eta 4 (period est. as permanent)", dict(eta=4)), ("+4 kids every family", dict(fixed_dn=4))]:
                    sm = summarize(run(public=pub, rho=rho, irs_scale=sc, **kw))
                    out.append(dict(taxes=tax_lab, convention=conv, mobility=mob, response=lab, **sm))
                be = breakeven_dn(pub, rho, sc)
                out.append(dict(taxes=tax_lab, convention=conv, mobility=mob, response="break-even dn, top decile",
                                top10_dn=be))
                print(tax_lab, conv, mob, "break-even top-decile dn:", be, flush=True)
    res = pd.DataFrame(out)
    res.to_csv(HERE / "results.csv", index=False)
    pd.set_option("display.width", 250)
    show = res.assign(**{c: (res[c] / 1e3).round() for c in ["cost", "benefit", "net", "top10_net", "cost_per_induced"]})
    print(show[["taxes", "convention", "mobility", "response", "dn", "top10_dn", "cost", "benefit", "net", "top10_net",
                "cost_per_induced", "national_net_T"]].round(2).to_string())
```

### `tail_gdp.py`

```python
"""Top-tail persistence and GDP added, for the settled design (3rd+ child, while 0-22, 20% floor, p80+ eligible,
wealth model, central spillovers, r-g 0, eta 1).

Question 1 (user): is persistence much stronger at the very top than the PSID rho 0.483, which rests on the middle of
the distribution? Scenarios for the copula correlation as a function of the PARENT's percentile:
  flat 0.483       PSID primary estimate, everywhere
  tail to 0.74     0.483 below p90, rising linearly to 0.74 at p99.5 (PSID latent / Clark surname persistence)
  tail to 0.90     0.483 below p90, rising to 0.90 at p99.5 (Bjorklund, Roine & Waldenstrom 2012: IGE ~0.9 for
                   the Swedish top 0.1%; an elasticity, used here as a rank correlation: an upper bound)
  flat 0.74        latent persistence everywhere (reference)
Question 2: GDP. Extra kids per cohort (from the model) x expected lifetime pretax earnings of each kid, given the
parent's percentile, on a fine child grid with a Pareto tail above p99 (alpha 1.7; 1.5 and 2.0 as sensitivity).
Earnings: npv_man's lifetime quantiles (LIFE_Y, prime-age male), age profile 22-64, women at FEMALE_RATIO; mean of
son and daughter. With r-g 0 and a stationary population, one cohort's lifetime total equals the steady-state
annual flow. GDP ~ earnings / 0.6 assumes capital grows alongside labor (long run); earnings alone is the floor.
Sanity row: the same earnings function applied to a whole base cohort (4.2M people) should land near US wage and
salary income (~$11-12T, BEA 2024)."""
import numpy as np
import pandas as pd
from scipy.stats import norm

import model as m
import spillover as sp
import hypergamy_fiscal_chart as fc

m.WEALTH, m.START, m.WINDOW, m.ELIG_P, m.FLOOR = True, 2, 23, 80, 0.2
m.set_rate(0.0)
N = m.COUPLES_PER_YEAR
SCHED = {
    "flat 0.483": lambda p: np.full_like(p, 0.483),
    "tail to 0.74": lambda p: np.interp(p, [90, 99.5], [0.483, 0.74]),
    "tail to 0.90": lambda p: np.interp(p, [90, 99.5], [0.483, 0.90]),
    "flat 0.74": lambda p: np.full_like(p, 0.74),
}
_orig = m.child_value_at_birth
RHO_P = None  # current schedule, evaluated on m.PS


def cv_sched(public, rho, cut_share, irs_scale=1.0):
    """model.child_value_at_birth with a parent-percentile-specific rho (ignores the rho argument)."""
    vals_mat = _orig(public, 0.0, cut_share, irs_scale)  # rho 0: every row = mean child value; need the vector
    # recover the per-child-percentile value vector by calling with an identity-like transition is not exposed,
    # so recompute it here exactly as model.child_value_at_birth does
    vals = []
    for c in m.PS:
        v = 0
        k = irs_scale(c) if callable(irs_scale) else irs_scale
        for f in (False, True):
            comp = fc.npv_man(c, public, child=True, components=True, female=f)
            v += (comp["net"] + comp["it"] * (k - 1) - comp["it"] * k * cut_share(c)) / 2
        if m.WEALTH:
            import wealth
            cap, est, d = wealth.capital_taxes(c)
            disc = (1 + m.R) ** -(cap.age.values - 22.0)
            v += 0.5 * (((cap.fed + cap.state).values * disc).sum() + est * (1 + m.R) ** -(d - 22)
                        - (cap.fed.values * disc).sum() * cut_share(c))
        vals.append(v * (1 + m.R) ** -22)
    vals = np.array(vals)
    assert np.isclose(vals.mean(), vals_mat.mean(), rtol=1e-6)
    z = norm.ppf(m.PS / 100)
    r = RHO_P[:, None]
    trans = norm.pdf((z[None, :] - r * z[:, None]) / np.sqrt(1 - r ** 2)) / norm.pdf(z)[None, :]
    trans /= trans.sum(axis=1, keepdims=True)
    return trans @ vals


m.child_value_at_birth = cv_sched

# fine child grid for earnings and tail counts
ZC = np.arange(-6, 6, 0.002)
WC = norm.pdf(ZC) * 0.002
UC = norm.cdf(ZC) * 100
LIFE_MULT = sum(fc.age_mult(a) for a in range(22, 65))


def lifetime_earn(u, alpha):
    y99 = np.exp(np.interp(99, fc.LIFE_Q, np.log(fc.LIFE_Y)))
    base = np.exp(np.interp(np.minimum(u, 99), fc.LIFE_Q, np.log(fc.LIFE_Y)))
    tail = y99 * (1.0 / np.maximum(100 - u, 1e-12)) ** (1 / alpha)  # (1%/(100-u)%)^(1/alpha)
    base = np.where(u > 99, tail, base)
    fem = np.interp(u, fc.FEMALE_Q, fc.FEMALE_RATIO)
    return base * LIFE_MULT * (1 + fem) / 2


def kid_dist(p, rho):
    zp = norm.ppf(p / 100)
    d = norm.pdf((ZC - rho * zp) / np.sqrt(1 - rho ** 2)) / norm.pdf(ZC) * WC
    return d / d.sum()


rows = []
spill = lambda ps: sp.researcher_route(ps, r=0.0)[0]
for name, f in SCHED.items():
    RHO_P = f(m.PS)
    df = m.run(eta=1, public=6000, rho=0.483, spill=spill)
    extra = df.dn.values * N / 100  # extra kids per parent-percentile bucket per cohort
    D = np.array([kid_dist(p, r) for p, r in zip(m.PS, RHO_P)])  # parent bucket x fine child grid
    kids_on_grid = extra @ D
    row = dict(scenario=name, extra_kids_k=extra.sum() / 1e3,
               benefit_B=df.benefit.mean() * N / 1e9, cut_extra_B=(df.cost - df.cost_static).mean() * N / 1e9,
               net_user_B=(df.benefit - (df.cost - df.cost_static)).mean() * N / 1e9,
               top1_child_value_M=df.child_value_birth.values[-1] / 1e6)
    for lab, cut in (("top10", 90), ("top1", 99), ("top0.1", 99.9)):
        row[f"extra_adults_{lab}_k"] = kids_on_grid[UC > cut].sum() / 1e3
        row[f"extra_{lab}_pct_of_cohort_group"] = 100 * kids_on_grid[UC > cut].sum() / (4.2e6 * (100 - cut) / 100)
    for a in (1.5, 1.7, 2.0):
        row[f"earn_T_a{a}"] = kids_on_grid @ lifetime_earn(UC, a) / 1e12
    row["gdp_T_a1.7"] = row["earn_T_a1.7"] / 0.6
    # top-1% parents: chance a child is top 1% / top 0.1%
    d99 = kid_dist(99.5, RHO_P[-1])
    row["P_top1_given_parent_top1"] = d99[UC > 99].sum()
    row["P_top0.1_given_parent_top1"] = d99[UC > 99.9].sum()
    rows.append(row)
    print({k: round(v, 3) if isinstance(v, float) else v for k, v in row.items()}, flush=True)

base_cohort = 4.2e6 * (WC @ lifetime_earn(UC, 1.7)) / 1e12
print(f"sanity: base cohort lifetime earnings (= steady-state annual wages) ${base_cohort:.1f}T")
t = pd.DataFrame(rows)
t.to_csv("tail_gdp.csv", index=False, float_format="%.4g")
m.child_value_at_birth = _orig
m.set_rate(0.03); m.WEALTH, m.START, m.WINDOW, m.FLOOR, m.ELIG_P = False, 0, None, 0.0, 0.0
```

### `pronatal_gdp_chart.py`

```python
"""Pro-natal income tax cut for top earners: how much bigger the top of the income distribution and the economy get,
and how little of that shows up as the government's net fiscal gain.

Policy: from the 3rd child, each child aged 0-22 takes 20% off the parents' federal income tax (labor and capital
income), so the parents always pay at least 20%. Only couples at or above the 80th percentile of lifetime income
qualify. Fertility response: completed fertility n' = n (1 - s)^-1, s = the next child's tax cut as a share of its
full cost (USDA spending + 2.5 years of the mother's earnings). Result: ~475k extra births per yearly cohort
(+11% of a 4.2M cohort), almost all to top-quintile parents (runs/2026-12-10-pronatal-tax-cut/model.py).

Where the extra children end up: Gaussian copula on income ranks. Two persistence scenarios:
- PSID: rho 0.483 everywhere, the pre-registered estimate from PSID 1968-2021 (parents' family income over all
  observed years vs the child's family income at 35-50; runs/2026-12-10-psid-mobility).
- Stronger at the top: 0.483 below the 90th percentile, rising linearly to 0.74 at the top 1% (the latent persistence
  implied by the PSID grandparent test, and Clark's surname estimates). A third scenario, rising to 0.90 (Bjorklund,
  Roine & Waldenstrom 2012: income elasticity ~0.9 for the Swedish top 0.1%), is in tail_gdp.csv, not drawn.
Panel A counts the extra adults above today's dollar thresholds for the top 10%, 1% and 0.1% of a cohort, as a share
of the people above those lines today.

GDP: each extra child's expected lifetime pretax labor earnings, given the parents' percentile, on a fine child grid
(lifetime earnings quantiles from hypergamy_fiscal_chart.py, Pareto tail above p99 with alpha 1.7, women at their
within-sex earnings ratio, ages 22-64). Panel B spreads that over the children's ages from a policy start with births
at the full response rate from year 1: year t adds every extra cohort aged 22-64. Shown as a share of the same model's
earnings for today's population ($13.9T a year; US wages and salaries are ~$12-13T), which equals the share of GDP
if capital grows in step with labor (the long-run case). Panel C converts the plateau to dollars on today's $29T GDP
and sets it next to the government's net fiscal gain per year at the plateau: the extra children's lifetime taxes
minus spending on them, plus innovation spillovers, minus the cut paid for them (r - g = 0, so one cohort's lifetime
total is the steady-state annual flow; tail_gdp.py).

Not included: the extra children's own children (persistence compounds across generations), general-equilibrium
effects on top pay, and the share of top incomes that is positional (fixed seats and slots), which would make the
GDP gain smaller than the earnings counted here.
Chart data are written to pronatal_gdp_chart.csv next to this script."""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
RUN = HERE.parent / "runs" / "2026-12-10-pronatal-tax-cut"
sys.path.insert(0, str(HERE))
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import hypergamy_fiscal_chart as fc  # noqa: E402

NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT = NOTES / "Unwatermarked graphs" / "pronatal_gdp.png"
WM = NOTES / "pronatal_gdp_wm.png"
BASE_EARN_T, GDP_T = 13.9, 29.2  # model earnings of today's population (tail_gdp.py sanity row); US GDP 2024

t = pd.read_csv(RUN / "tail_gdp.csv").set_index("scenario")
SC = {"flat 0.483": ("PSID persistence (0.48)", pb.NAVY), "tail to 0.74": ("Stronger at the top (to 0.74)", pb.GRAYS[1])}

# B: path over years since the policy starts
years = np.arange(0, 91)
ages = np.arange(22, 65)
prof = np.array([fc.age_mult(a) for a in ages])
prof /= prof.sum()
paths = {}
for k in SC:
    per_cohort = t.loc[k, "earn_T_a1.7"]  # $T over the extra children's working lives, one birth cohort
    paths[k] = np.array([per_cohort * prof[(ages <= y - 1)].sum() for y in years]) / BASE_EARN_T * 100
plateau = {k: paths[k][-1] for k in SC}
rows = []
for k in SC:
    for lab, col in (("top 10%", "top10"), ("top 1%", "top1"), ("top 0.1%", "top0.1")):
        rows.append(dict(scenario=k, metric=f"extra adults above today's {lab} line, % of today's group",
                         value=t.loc[k, f"extra_{col}_pct_of_cohort_group"]))
    rows += [dict(scenario=k, metric="GDP added at plateau, % of today", value=plateau[k]),
             dict(scenario=k, metric="GDP added at plateau, $T/yr", value=plateau[k] / 100 * GDP_T),
             dict(scenario=k, metric="government net fiscal gain, $T/yr", value=t.loc[k, "net_user_B"] / 1e3)]
pd.DataFrame(rows).round(3).to_csv(HERE / "pronatal_gdp_chart.csv", index=False)
for y in (25, 45, 65):
    print(y, {k: round(paths[k][y], 1) for k in SC})

pb.apply()
fig, axes = plt.subplots(1, 3, figsize=(15, 6.2), gridspec_kw=dict(width_ratios=[1.05, 1.25, 0.8]))
fig.subplots_adjust(left=0.055, right=0.975, top=0.73, bottom=0.17, wspace=0.38)

# A
ax = axes[0]
groups = ["Top 10%", "Top 1%", "Top 0.1%"]
cols = ["top10", "top1", "top0.1"]
yy = np.arange(3)[::-1]
h = 0.36
for j, (k, (lab, c)) in enumerate(SC.items()):
    v = [t.loc[k, f"extra_{cc}_pct_of_cohort_group"] for cc in cols]
    ax.barh(yy + (h / 2 if j == 0 else -h / 2), v, height=h, color=c)
    for yi, vi in zip(yy, v):
        ax.text(vi + 3, yi + (h / 2 if j == 0 else -h / 2), f"+{vi:.0f}%", va="center", fontsize=10,
                fontweight="bold", color=pb.INK)
for j, (k, (lab, c)) in enumerate(SC.items()):
    ax.text(3, yy[1] + (h / 2 if j == 0 else -h / 2), lab.split(" (")[0], va="center", fontsize=9.5,
            fontweight="bold", color="white")
ax.axvline(100, color=pb.MUTED, lw=1, ls=(0, (3, 3)))
ax.text(101, 2.62, "doubled", fontsize=9.5, color=pb.INK2, va="center")
ax.set_yticks(yy)
ax.set_yticklabels(groups)
ax.set_xlim(0, 165)
ax.set_ylim(-0.6, 2.75)
ax.xaxis.set_major_formatter(lambda v, _: f"+{v:.0f}%" if v else "0")
ax.grid(axis="x")
ax.tick_params(axis="y", length=0)
ax.set_title("A  Extra adults above today's income lines", loc="left", fontweight="bold", fontsize=12.5)
ax.set_xlabel("Per birth cohort, as a share of the people above the line today")

# B
ax = axes[1]
for k, (lab, c) in SC.items():
    ax.plot(years, paths[k], color=c, lw=3 if k == "flat 0.483" else 2.4)
    ax.annotate(f"{lab}\n+{plateau[k]:.0f}%", (years[-1], paths[k][-1]), xytext=(-4, 10 if k != "flat 0.483" else -42),
                textcoords="offset points", ha="right", fontsize=10, fontweight="bold", color=pb.INK)
ax.axvspan(0, 22, color=pb.GRID, alpha=0.6, lw=0)
ax.text(11, 41, "Extra kids\nstill growing up", ha="center", va="top", fontsize=9.5, color=pb.INK2)
ax.set_xlim(0, 90)
ax.set_ylim(0, 45)
ax.yaxis.set_major_formatter(lambda v, _: f"+{v:.0f}%" if v else "0")
ax.grid(axis="y")
ax.set_xlabel("Years after the policy starts")
ax.set_title("B  How much bigger the economy gets", loc="left", fontweight="bold", fontsize=12.5)

# C
ax = axes[2]
x0 = np.arange(2)
gdp = [plateau[k] / 100 * GDP_T for k in SC]
gov = [t.loc[k, "net_user_B"] / 1e3 for k in SC]
w = 0.36
ax.bar(x0 - w / 2, gdp, width=w, color=[c for _, c in SC.values()])
ax.bar(x0 + w / 2, gov, width=w, color=pb.RED)
for xi, g, v in zip(x0, gdp, gov):
    ax.text(xi - w / 2, g + 0.2, f"${g:.1f}T", ha="center", fontsize=10, fontweight="bold", color=pb.INK)
    ax.text(xi + w / 2, v + 0.2, f"${v:.2f}T", ha="center", fontsize=10, fontweight="bold", color=pb.INK)
ax.text(x0[0] - w / 2, gdp[0] / 2, "GDP\nadded", ha="center", va="center", fontsize=9.5, color="white", fontweight="bold")
ax.annotate("Government's\nnet gain", (x0[0] + w / 2 + 0.05, gov[0] + 0.3), xytext=(x0[0] + 0.5, 3.6),
            ha="center", fontsize=9.5, color=pb.INK2, arrowprops=dict(arrowstyle="-", color=pb.MUTED, lw=1))
ax.set_xticks(x0)
ax.set_xticklabels(["PSID\npersistence", "Stronger at\nthe top"])
ax.set_ylim(0, 12.5)
ax.yaxis.set_major_formatter(lambda v, _: f"${v:.0f}T" if v else "$0")
ax.grid(axis="y")
ax.tick_params(axis="x", length=0)
ax.set_title("C  Per year, once it plateaus", loc="left", fontweight="bold", fontsize=12.5)

fig.text(0.055, 0.94, f"A tax cut for bigger families at the top could make the economy a quarter to a third larger",
         fontsize=16, fontweight="bold", color=pb.INK)
fig.text(0.055, 0.885, "From the 3rd child, each child aged 0–22 takes 20% off the parents' federal income tax (they always "
         "pay at least 20%); couples at the 80th income percentile and up qualify.\nAbout 475k extra births a year, mostly "
         "to top-earning parents, whose kids earn ~2.5x the average. The government nets only a small slice of the gain "
         "in taxes.", fontsize=10.5, color=pb.INK2, va="top")
fig.text(0.055, 0.035, "Persistence: Gaussian copula on income ranks; PSID 1968–2021 estimate 0.48, or rising to 0.74 at "
         "the top 1% (PSID grandparent test, Clark). Earnings: lifetime earnings by percentile with a Pareto top tail; GDP "
         "share assumes capital grows with labor.\nIgnores the extra kids' own children, effects on top pay, and "
         "positional top incomes (fixed seats and slots), which would shrink the gain. Government gain: lifetime taxes "
         "minus spending, minus the cut, 2024 dollars, not discounted.", fontsize=8.3, color=pb.MUTED, va="bottom")
OUT.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(OUT), str(WM)], check=True)
print(WM)
```
