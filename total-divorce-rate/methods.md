# US total divorce rate, 2008-2024: when it was last around 50%

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-23.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/total-divorce-rate/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `total_divorce_rate_data.py`

```text
Period total divorce rate from the American Community Survey, 2008-2024.

Question: if a new marriage lived its whole life under one year's divorce (and widowhood) rates, what is the chance
it would end in divorce? This is the figure behind "half of marriages end in divorce".

Data: ACS 1-year PUMS person files, 2008-2019 and 2021-2024. 2008 is the first year with the marital-history
questions. 2020 is left out: the Census Bureau released only an experimental file, because the pandemic disrupted
collection. All persons 15+, both sexes, all marriages (first and later), weighted with PWGTP.

Method (multiple-decrement marriage life table, separately for each survey year Y):
  1. Marriage duration d = Y minus year of last marriage (MARHYP), d = 0..60 (60 = 60 or more).
  2. D(d) = people who divorced in the past 12 months (MARHD = 1) and are still divorced (MAR = 3).
     W(d) = people widowed in the past 12 months (MARHW = 1) and still widowed (MAR = 2).
     M(d) = people now married or separated (MAR = 1 or 4).
     People who divorced or were widowed in the past 12 months and have ALREADY remarried report the year of the new
     marriage, so the old marriage's duration is unknown. D(d) and W(d) are scaled up in proportion to include them.
  3. Annual chance of divorce q(d) = D(d) / (M(d) + D(d) + W(d)); widowhood w(d) likewise.
     Duration 0 is halved: an average survey date is mid-year, so only about half the year's weddings are visible.
  4. Start with 1 marriage, apply q(d) and w(d) at each duration, and add up the divorces: the total divorce rate.
Also computed: the same with widowhood switched off (every marriage lasts until divorce); the simple sum of q(d)
(no survivorship, which overstates the risk); first marriages only (MARHT = 1, plus first marriages that ended and were
followed by a remarriage within the year); a version dropping people whose
divorce or marriage-year answer was imputed (FMARHDP, FMARHYP); men and women separately; and the refined divorce rate
(women's divorces per 1,000 married women), used to check against published figures.
Uncertainty: 80 ACS replicate weights, SE = sqrt(4/80 * sum((replicate - estimate)^2)); 95% interval = 1.96 SE.
```

### `divorce_decline_drivers.py`

```text
What drove the fall in the US total divorce rate? ACS 1-year PUMS, 2008-2012 pooled vs 2022-2024 pooled.

Same life table as total_divorce_rate_data.py. Every person at risk is placed in a cell: marriage order (first, second,
third or later; MARHT), age at marriage (<20, 20-22, 23-25, 26-29, 30-34, 35-44, 45+), education (no BA, BA+).
Order of the marriage at risk: someone divorced in the past year who has already remarried reports the NEW marriage's
order, so their ended marriage is order MARHT-1 (MARHT is top-coded at 3, read as 3: ended marriage = second). Their old
marriage's duration is unknown, so divorces in each order are scaled up in proportion.
Decomposition: at each duration, q(d) = sum over cells of share(cell, d) * q(cell, d). Swapping shares or rates between
periods and averaging both orders (Shapley/Kitagawa) splits the change in the total divorce rate into "who is married"
(composition) and "divorce rates within groups". Widowhood rates are swapped as a separate small factor.
This is accounting, not causation. Education is measured at interview, and age at marriage has one-year error.
```

### `total_divorce_rate_chart.py`

```text
Chart: US total divorce rate by year, ACS 2008-2024, against the 50% line.

Reads total_divorce_rate.csv (built by total_divorce_rate_data.py, whose docstring gives the full method). Plots
the `tdr` column: the share of marriages that would end in divorce under that year's divorce and widowhood rates, with
95% intervals from the ACS replicate weights. The last year at or above 50% is marked in red. The vertical axis runs
from 40% to 56%, not from zero. The line is dashed across 2020, when no standard ACS file was released.
```

## Results

### `total_divorce_rate.csv`

| year | n_divorces | tdr | tdr_se | tdr_no_widowhood | tdr_no_widowhood_se | sum_of_rates | sum_of_rates_se | tdr_first | tdr_first_se | tdr_not_imputed | tdr_not_imputed_se | tdr_men | tdr_men_se | tdr_women | tdr_women_se | refined_rate_women | imputed_share_of_divorces |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2008 | 22451 | 0.536 | 0.003 | 0.573 | 0.003 | 0.842 | 0.007 | 0.536 | 0.004 | 0.501 | 0.003 | 0.527 | 0.004 | 0.543 | 0.004 | 20.952 | 0.176 |
| 2009 | 21810 | 0.511 | 0.003 | 0.544 | 0.003 | 0.777 | 0.006 | 0.510 | 0.004 | 0.478 | 0.003 | 0.503 | 0.004 | 0.517 | 0.004 | 19.431 | 0.157 |
| 2010 | 22185 | 0.522 | 0.003 | 0.555 | 0.003 | 0.801 | 0.007 | 0.519 | 0.004 | 0.489 | 0.003 | 0.512 | 0.004 | 0.529 | 0.004 | 19.792 | 0.168 |
| 2011 | 22299 | 0.528 | 0.003 | 0.563 | 0.003 | 0.819 | 0.007 | 0.523 | 0.004 | 0.494 | 0.003 | 0.525 | 0.004 | 0.530 | 0.004 | 19.830 | 0.169 |
| 2012 | 22316 | 0.535 | 0.003 | 0.572 | 0.003 | 0.839 | 0.007 | 0.533 | 0.004 | 0.499 | 0.003 | 0.532 | 0.004 | 0.537 | 0.004 | 19.991 | 0.179 |
| 2013 | 20770 | 0.510 | 0.003 | 0.547 | 0.003 | 0.783 | 0.007 | 0.505 | 0.003 | 0.480 | 0.003 | 0.501 | 0.005 | 0.518 | 0.004 | 18.532 | 0.184 |
| 2014 | 19993 | 0.496 | 0.003 | 0.532 | 0.003 | 0.753 | 0.007 | 0.488 | 0.004 | 0.467 | 0.003 | 0.487 | 0.004 | 0.504 | 0.005 | 17.829 | 0.185 |
| 2015 | 19542 | 0.492 | 0.003 | 0.530 | 0.003 | 0.748 | 0.007 | 0.486 | 0.003 | 0.464 | 0.003 | 0.491 | 0.004 | 0.492 | 0.004 | 17.102 | 0.185 |
| 2016 | 19646 | 0.489 | 0.003 | 0.528 | 0.003 | 0.743 | 0.007 | 0.483 | 0.004 | 0.462 | 0.003 | 0.482 | 0.004 | 0.496 | 0.004 | 17.226 | 0.185 |
| 2017 | 19328 | 0.481 | 0.003 | 0.520 | 0.003 | 0.727 | 0.007 | 0.475 | 0.004 | 0.455 | 0.004 | 0.474 | 0.004 | 0.486 | 0.004 | 16.524 | 0.184 |
| 2018 | 19092 | 0.472 | 0.004 | 0.512 | 0.004 | 0.711 | 0.008 | 0.466 | 0.004 | 0.440 | 0.004 | 0.466 | 0.004 | 0.476 | 0.005 | 15.958 | 0.199 |
| 2019 | 18794 | 0.464 | 0.003 | 0.503 | 0.003 | 0.693 | 0.007 | 0.461 | 0.004 | 0.437 | 0.004 | 0.455 | 0.005 | 0.470 | 0.004 | 15.718 | 0.195 |
| 2021 | 16901 | 0.430 | 0.003 | 0.472 | 0.004 | 0.634 | 0.007 | 0.427 | 0.004 | 0.411 | 0.004 | 0.427 | 0.004 | 0.431 | 0.005 | 14.217 | 0.197 |
| 2022 | 18004 | 0.435 | 0.004 | 0.479 | 0.004 | 0.647 | 0.008 | 0.430 | 0.004 | 0.418 | 0.004 | 0.424 | 0.005 | 0.443 | 0.004 | 14.786 | 0.187 |
| 2023 | 17828 | 0.440 | 0.003 | 0.482 | 0.003 | 0.653 | 0.006 | 0.433 | 0.004 | 0.420 | 0.004 | 0.425 | 0.005 | 0.452 | 0.004 | 14.932 | 0.193 |
| 2024 | 17749 | 0.436 | 0.004 | 0.478 | 0.004 | 0.645 | 0.007 | 0.433 | 0.004 | 0.419 | 0.004 | 0.428 | 0.005 | 0.442 | 0.005 | 14.376 | 0.190 |

### `divorce_rate_by_duration.csv`

| year | duration | divorce_rate |
|---|---|---|
| 2008 | 0 | 0.000 |
| 2008 | 24 | 0.016 |
| 2008 | 48 | 0.005 |
| 2009 | 11 | 0.026 |
| 2009 | 35 | 0.008 |
| 2009 | 59 | 0.002 |
| 2010 | 22 | 0.017 |
| 2010 | 46 | 0.004 |
| 2011 | 9 | 0.029 |
| 2011 | 33 | 0.008 |
| 2011 | 57 | 0.004 |
| 2012 | 20 | 0.019 |
| 2012 | 44 | 0.004 |
| 2013 | 7 | 0.029 |
| 2013 | 31 | 0.011 |
| 2013 | 55 | 0.001 |
| 2014 | 18 | 0.018 |
| 2014 | 42 | 0.005 |
| 2015 | 5 | 0.028 |
| 2015 | 29 | 0.012 |
| 2015 | 53 | 0.003 |
| 2016 | 16 | 0.023 |
| 2016 | 40 | 0.005 |
| 2017 | 3 | 0.021 |
| 2017 | 27 | 0.015 |
| 2017 | 51 | 0.003 |
| 2018 | 14 | 0.021 |
| 2018 | 38 | 0.008 |
| 2019 | 1 | 0.024 |
| 2019 | 25 | 0.015 |
| 2019 | 49 | 0.005 |
| 2021 | 12 | 0.020 |
| 2021 | 36 | 0.007 |
| 2021 | 60 | 0.002 |
| 2022 | 23 | 0.013 |
| 2022 | 47 | 0.004 |
| 2023 | 10 | 0.020 |
| 2023 | 34 | 0.007 |
| 2023 | 58 | 0.001 |
| 2024 | 21 | 0.015 |
| 2024 | 45 | 0.005 |

_Every 24th row of 976 shown; full file: [divorce_rate_by_duration.csv](divorce_rate_by_duration.csv)._

### `divorce_by_marriage_order.csv`

| year | all | first | share_married_first | share_divorces_first | second | share_married_second | share_divorces_second | third_plus | share_married_third_plus | share_divorces_third_plus | remarriages_per_1000_formerly_married | remarriages_per_1000_under55 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2008 | 53.620 | 53.620 | 76.360 | 69.720 | 53.420 | 18.930 | 22.860 | 57.080 | 4.710 | 7.420 | 32.710 | 61.730 |
| 2009 | 51.090 | 51.010 | 76.310 | 69.460 | 51.610 | 18.880 | 23.230 | 55.230 | 4.810 | 7.310 | 31.480 | 60.750 |
| 2010 | 52.170 | 51.880 | 76.420 | 69.310 | 53.250 | 18.830 | 22.980 | 57.570 | 4.750 | 7.710 | 29.310 | 56.790 |
| 2011 | 52.760 | 52.280 | 76.220 | 68.830 | 54.210 | 19.020 | 23.510 | 60.760 | 4.760 | 7.660 | 28.820 | 57.140 |
| 2012 | 53.510 | 53.300 | 76.480 | 69.580 | 54.790 | 18.770 | 23.350 | 55.320 | 4.750 | 7.070 | 29.030 | 57.610 |
| 2013 | 51.020 | 50.510 | 76.640 | 69.660 | 52.180 | 18.530 | 22.770 | 57.000 | 4.830 | 7.580 | 27.460 | 54.690 |
| 2014 | 49.630 | 48.810 | 76.580 | 68.780 | 51.690 | 18.610 | 23.540 | 54.910 | 4.810 | 7.670 | 28.200 | 57.560 |
| 2015 | 49.210 | 48.590 | 76.680 | 69.460 | 50.880 | 18.510 | 22.980 | 54.290 | 4.810 | 7.550 | 27.650 | 57.320 |
| 2016 | 48.940 | 48.270 | 76.850 | 69.660 | 50.090 | 18.370 | 22.590 | 55.250 | 4.790 | 7.760 | 27.160 | 56.650 |
| 2017 | 48.100 | 47.540 | 76.920 | 69.950 | 50.090 | 18.290 | 22.750 | 51.380 | 4.790 | 7.300 | 27.130 | 57.540 |
| 2018 | 47.170 | 46.610 | 76.920 | 69.960 | 49.340 | 18.310 | 22.790 | 52.090 | 4.770 | 7.260 | 25.830 | 56.540 |
| 2019 | 46.380 | 46.100 | 76.910 | 70.700 | 47.580 | 18.290 | 22.260 | 50.130 | 4.800 | 7.040 | 24.630 | 54.600 |
| 2021 | 42.990 | 42.730 | 77.480 | 71.420 | 43.950 | 17.870 | 21.520 | 45.440 | 4.650 | 7.050 | 22.140 | 50.710 |
| 2022 | 43.480 | 43.010 | 77.670 | 70.740 | 45.080 | 17.700 | 22.080 | 47.210 | 4.630 | 7.180 | 23.550 | 54.760 |
| 2023 | 43.960 | 43.260 | 77.820 | 70.990 | 46.920 | 17.550 | 22.180 | 45.780 | 4.630 | 6.840 | 23.920 | 53.970 |
| 2024 | 43.610 | 43.340 | 78.060 | 72.160 | 44.320 | 17.450 | 20.600 | 47.660 | 4.490 | 7.240 | 23.080 | 53.930 |

### `divorce_decline_decomposition.csv`

| split | start | end | composition | rates | widowhood |
|---|---|---|---|---|---|
| all: order | 52.660 | 43.720 | -0.040 | -8.630 | -0.280 |
| all: order+age+BA | 52.660 | 43.720 | -2.980 | -5.690 | -0.280 |
| first: age at marriage | 52.450 | 43.230 | -1.760 | -7.260 | -0.190 |
| first: BA | 52.450 | 43.230 | -1.510 | -7.510 | -0.190 |
| first: age+BA | 52.450 | 43.230 | -2.770 | -6.250 | -0.190 |
| first, 2008-12 to 2017-19: age+BA | 52.450 | 46.760 | -1.940 | -3.720 | -0.020 |

## Notes and caveats

# Caveats

- **A projection from one year's rates, not a forecast or a cohort's record.** The total divorce rate asks what would
  happen to a marriage exposed to one year's divorce and widowhood rates at every duration. Today's newlyweds may do
  better or worse.
- **"Around 50%" depends on the definition.** All marriages, counting widowhood: last above 50% in 2013 (51.0%), and
  2014 (49.6%, 95% interval 49.0-50.3%) cannot be told apart from 50%. If no marriage ended in widowhood: last above
  50% in 2019 (50.3%). First marriages only: also last above 50% in 2013 (50.5%). (Corrected: this page first said 2012,
  because first marriages followed by a remarriage within the year were left out.)
- **Imputed answers matter.** About 16-20% of recent divorces have an imputed divorce or marriage-year answer. Dropping
  those people (and married people with imputed answers) lowers the rate by about 2-4 points: 50.1% in 2008, and
  below 50% in every later year. The decline is the same; the date it crossed 50% is not. The headline
  keeps imputed answers, as the Census Bureau's published counts do.
- **2020 is missing** because no standard 1-year file was released. Part of the 2019-2021 drop may be the pandemic
  (delayed divorces, lower survey response); rates have been roughly flat since.
- **Starts in 2008**, when the ACS first asked about divorce in the past year. It cannot show the peak around 1980.
- Marriage duration is in calendar years (survey year minus year married). Recent divorcees who had already remarried
  have unknown duration for the old marriage and are allocated in proportion.
- Divorce is self-reported. Separations that never become legal divorces are not counted.
- Check: averaging 2010-2012 gives 52.8%; Philip Cohen's published life table for the same years gives 52.7%
  (familyinequality.wordpress.com, 8 June 2016). The 2024 count of women divorcing is 986,508 here, against 986,810
  in NCFMR Family Profile FP-25-31.

# What drove the decline (2008-2012 vs 2022-2024)

- The rate fell 8.9 points (52.7% to 43.7%). Lower divorce rates within first marriages account for 6.3 points, lower
  rates within remarriages for 2.3, less time before widowhood for 0.3, and fewer remarriages in the mix for about 0.
- First marriages alone fell from 52.5% to 43.2%. Later age at marriage and more BA holders account for about 2.8 of
  those 9.2 points; about 6.3 points are lower divorce rates among people of the same age at marriage and education.
- This is accounting, not proof of cause: selection into marriage on unmeasured traits (income, stability,
  religiosity) could be part of the unexplained piece.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `total_divorce_rate_data.py`

```python
"""Period total divorce rate from the American Community Survey, 2008-2024.

Question: if a new marriage lived its whole life under one year's divorce (and widowhood) rates, what is the chance
it would end in divorce? This is the figure behind "half of marriages end in divorce".

Data: ACS 1-year PUMS person files, 2008-2019 and 2021-2024. 2008 is the first year with the marital-history
questions. 2020 is left out: the Census Bureau released only an experimental file, because the pandemic disrupted
collection. All persons 15+, both sexes, all marriages (first and later), weighted with PWGTP.

Method (multiple-decrement marriage life table, separately for each survey year Y):
  1. Marriage duration d = Y minus year of last marriage (MARHYP), d = 0..60 (60 = 60 or more).
  2. D(d) = people who divorced in the past 12 months (MARHD = 1) and are still divorced (MAR = 3).
     W(d) = people widowed in the past 12 months (MARHW = 1) and still widowed (MAR = 2).
     M(d) = people now married or separated (MAR = 1 or 4).
     People who divorced or were widowed in the past 12 months and have ALREADY remarried report the year of the new
     marriage, so the old marriage's duration is unknown. D(d) and W(d) are scaled up in proportion to include them.
  3. Annual chance of divorce q(d) = D(d) / (M(d) + D(d) + W(d)); widowhood w(d) likewise.
     Duration 0 is halved: an average survey date is mid-year, so only about half the year's weddings are visible.
  4. Start with 1 marriage, apply q(d) and w(d) at each duration, and add up the divorces: the total divorce rate.
Also computed: the same with widowhood switched off (every marriage lasts until divorce); the simple sum of q(d)
(no survivorship, which overstates the risk); first marriages only (MARHT = 1, plus first marriages that ended and were
followed by a remarriage within the year); a version dropping people whose
divorce or marriage-year answer was imputed (FMARHDP, FMARHYP); men and women separately; and the refined divorce rate
(women's divorces per 1,000 married women), used to check against published figures.
Uncertainty: 80 ACS replicate weights, SE = sqrt(4/80 * sum((replicate - estimate)^2)); 95% interval = 1.96 SE.
"""
from pathlib import Path
import duckdb, numpy as np, pandas as pd

HERE = Path(__file__).resolve().parent
P = HERE.parent / "us_public_data/acs_full/persons"
YEARS = [y for y in range(2008, 2025) if y != 2020]
W = ["PWGTP"] + [f"PWGTP{i}" for i in range(1, 81)]
K = 60


def life_table(t, remarried=None):
    """t: rows with d, st (M/D/W), re (remarried since) and weight columns. Returns arrays over the 81 weights.
    remarried: where to find people whose ended marriage belongs in t but who have since remarried (default: t itself)."""
    rm = t if remarried is None else remarried
    def by_d(mask):
        return t[mask].groupby("d")[W].sum().reindex(range(K + 1), fill_value=0).to_numpy(float)
    M = by_d(t.st == "M")
    out = {}
    for s, flag in (("D", "div"), ("W", "wid")):
        x = by_d(t.st == s)
        again = rm.loc[(rm.st == "M") & (rm[flag] == 1), W].sum().to_numpy(float)
        out[s] = x * (1 + again / x.sum(0))
    D, Wd = out["D"], out["W"]
    n = M + D + Wd
    q, w = D / n, Wd / n
    q[0] /= 2; w[0] /= 2
    surv = np.vstack([np.ones(81), np.cumprod(1 - q - w, 0)[:-1]])
    return {"tdr": (surv * q).sum(0), "tdr_no_widowhood": 1 - np.prod(1 - q, 0), "sum_of_rates": q.sum(0)}, q[:, 0]


def summarise(v):
    return v[0], np.sqrt(4 / 80 * ((v[1:] - v[0]) ** 2).sum())


def main():
    con = duckdb.connect()
    rows, haz = [], []
    for y in YEARS:
        sums = ", ".join(f"sum({w}) as {w}" for w in W)
        t = con.execute(f"""
            select least({y} - cast(MARHYP as int), {K}) as d, cast(SEX as int) as sex,
              case when cast(MAR as int) in (1,4) then 'M' when cast(MAR as int)=3 then 'D' else 'W' end as st,
              (cast(MARHD as int)=1)::int as div, (cast(MARHW as int)=1)::int as wid,
              (cast(MARHT as int)=1)::int as first, (cast(MARHT as int)<=2)::int as upto2,
              (coalesce(cast(FMARHDP as int),0)=1 or coalesce(cast(FMARHYP as int),0)=1)::int as imputed,
              count(*) as n, {sums}
            from read_parquet('{P}/year={y}/*.parquet')
            where AGEP >= 15 and MARHYP is not null and (cast(MAR as int) in (1,4)
              or (cast(MAR as int)=3 and cast(MARHD as int)=1) or (cast(MAR as int)=2 and cast(MARHW as int)=1))
            group by all""").df()
        assert t.d.min() >= 0
        r = dict(year=y, n_divorces=int(t.loc[t["div"] == 1, "n"].sum()))
        res, q = life_table(t)
        for k, v in res.items():
            r[k], r[k + "_se"] = summarise(v)
        for name, sub in dict(first=t[t["first"] == 1], not_imputed=t[t.imputed == 0], men=t[t.sex == 1],
                              women=t[t.sex == 2]).items():
            # someone who divorced and remarried within the year is now in marriage 2, but the marriage that ended was the first
            rm = t[t.upto2 == 1] if name == "first" else None
            r["tdr_" + name], r[f"tdr_{name}_se"] = summarise(life_table(sub, rm)[0]["tdr"])
        f = t[t.sex == 2]
        r["refined_rate_women"] = 1000 * f.loc[f["div"] == 1, "PWGTP"].sum() / f.loc[f.st == "M", "PWGTP"].sum()
        r["imputed_share_of_divorces"] = t.loc[(t["div"] == 1) & (t.imputed == 1), "PWGTP"].sum() / t.loc[t["div"] == 1, "PWGTP"].sum()
        rows.append(r)
        haz += [dict(year=y, duration=d, divorce_rate=x) for d, x in enumerate(q)]
    df = pd.DataFrame(rows).round(5)
    df.to_csv(HERE / "total_divorce_rate.csv", index=False)
    pd.DataFrame(haz).round(6).to_csv(HERE / "divorce_rate_by_duration.csv", index=False)
    pd.set_option("display.width", 250, "display.max_columns", 40)
    print(df.drop(columns=[c for c in df if c.endswith("_se") and c != "tdr_se"]).round(4).to_string())


if __name__ == "__main__":
    main()
```

### `divorce_decline_drivers.py`

```python
"""What drove the fall in the US total divorce rate? ACS 1-year PUMS, 2008-2012 pooled vs 2022-2024 pooled.

Same life table as total_divorce_rate_data.py. Every person at risk is placed in a cell: marriage order (first, second,
third or later; MARHT), age at marriage (<20, 20-22, 23-25, 26-29, 30-34, 35-44, 45+), education (no BA, BA+).
Order of the marriage at risk: someone divorced in the past year who has already remarried reports the NEW marriage's
order, so their ended marriage is order MARHT-1 (MARHT is top-coded at 3, read as 3: ended marriage = second). Their old
marriage's duration is unknown, so divorces in each order are scaled up in proportion.
Decomposition: at each duration, q(d) = sum over cells of share(cell, d) * q(cell, d). Swapping shares or rates between
periods and averaging both orders (Shapley/Kitagawa) splits the change in the total divorce rate into "who is married"
(composition) and "divorce rates within groups". Widowhood rates are swapped as a separate small factor.
This is accounting, not causation. Education is measured at interview, and age at marriage has one-year error.
"""
from itertools import permutations
from pathlib import Path
import duckdb, numpy as np, pandas as pd
P = Path(__file__).resolve().parent.parent / "us_public_data/acs_full/persons"
HERE = Path(__file__).resolve().parent
K = 60
con = duckdb.connect()


def load(y):
    return con.execute(f"""with a as (select cast(MAR as int) mar, cast(MARHT as int) ord, cast(MARHD as int)=1 dv,
        cast(MARHW as int)=1 wd, cast(MARHM as int)=1 nm, {y}-cast(MARHYP as int) d0, AGEP age, cast(SCHL as int)>=21 ba, PWGTP w
        from read_parquet('{P}/year={y}/*.parquet') where AGEP>=15 and MARHYP is not null)
      select {y} as year, least(d0,{K}) d, ord, ba::int ba, case when age-d0<20 then 0 when age-d0<23 then 1 when age-d0<26 then 2
        when age-d0<30 then 3 when age-d0<35 then 4 when age-d0<45 then 5 else 6 end am,
        sum(w) filter (where mar in (1,4)) M, sum(w) filter (where mar=3 and dv) Dx, sum(w) filter (where mar=2 and wd) W,
        sum(w) filter (where mar in (1,4) and dv) reD, sum(w) filter (where mar in (1,4) and wd) reW,
        sum(w) filter (where mar in (1,4) and nm and ord>1) remar, sum(w) filter (where mar in (2,3)) formerly,
        sum(w) filter (where mar in (1,4) and nm and ord>1 and age<55) remar_u55, sum(w) filter (where mar in (2,3) and age<55) formerly_u55
      from a group by all""").df().fillna(0).rename(columns={"Dx": "D"})


def scaled(t):
    t = t.copy()
    for s in "DW":
        for o in (1, 2, 3):
            m = t.ord == o
            again = t.loc[t.ord == o + 1, "re" + s].sum() + (t.loc[m & (t.ord == 1), "re" + s].sum() if o == 1 else 0)
            t.loc[m, s] *= 1 + again / t.loc[m, s].sum()
    return t


def tdr(q, w):
    q, w = q.copy(), w.copy(); q[0] /= 2; w[0] /= 2
    return 100 * (np.r_[1, np.cumprod(1 - q - w)[:-1]] * q).sum()


def rates(t):
    g = t.groupby("d")[["M", "D", "W"]].sum().reindex(range(K + 1), fill_value=0)
    n = g.sum(axis=1).replace(0, np.nan)
    return (g.D / n).fillna(0).to_numpy(), (g.W / n).fillna(0).to_numpy()


def cells(t, by):
    g = t.groupby(by + ["d"])[["M", "D", "W"]].sum().unstack("d", fill_value=0)
    f = lambda c: g[c].reindex(columns=range(K + 1), fill_value=0)
    return f("M") + f("D") + f("W"), f("D")


def decompose(a, b, by):
    (na, da), (nb, db) = cells(a, by), cells(b, by)
    idx = na.index.union(nb.index)
    na, da, nb, db = [x.reindex(idx, fill_value=0) for x in (na, da, nb, db)]
    s = [n / n.sum() for n in (na, nb)]
    pool = ((da + db) / (na + nb)).fillna(0)
    r = [(x / n).where(n > 0, pool) for x, n in ((da, na), (db, nb))]
    w = [rates(a)[1], rates(b)[1]]
    val = lambda i: tdr((s[i[0]] * r[i[1]]).sum().to_numpy(), w[i[2]])
    out = np.zeros(3)
    for p in permutations(range(3)):
        i = [0, 0, 0]
        for k in p:
            v0 = val(i); i[k] = 1; out[k] += (val(i) - v0) / 6
    return dict(start=val([0, 0, 0]), end=val([1, 1, 1]), composition=out[0], rates=out[1], widowhood=out[2])


T = {y: load(y) for y in range(2008, 2025) if y != 2020}
S = {y: scaled(t) for y, t in T.items()}
rows = []
for y, t in S.items():
    r = dict(year=y, all=tdr(*rates(t)))
    for o, n in ((1, "first"), (2, "second"), (3, "third_plus")):
        r[n] = tdr(*rates(t[t.ord == o]))
        r["share_married_" + n] = 100 * t.loc[t.ord == o, "M"].sum() / t.M.sum()
        r["share_divorces_" + n] = 100 * t.loc[t.ord == o, "D"].sum() / t.D.sum()
    raw = T[y]
    r["remarriages_per_1000_formerly_married"] = 1000 * raw.remar.sum() / (raw.formerly.sum() + raw.remar.sum())
    r["remarriages_per_1000_under55"] = 1000 * raw.remar_u55.sum() / (raw.formerly_u55.sum() + raw.remar_u55.sum())
    rows.append(r)
ts = pd.DataFrame(rows).round(2); ts.to_csv(HERE / "divorce_by_marriage_order.csv", index=False)
pd.set_option("display.width", 250, "display.max_columns", 40); print(ts.T.to_string())
a = pd.concat([S[y] for y in range(2008, 2013)]); b = pd.concat([S[y] for y in (2022, 2023, 2024)])
out = []
f = lambda t: t[t.ord == 1]
for name, x, z, by in [("all: order", a, b, ["ord"]), ("all: order+age+BA", a, b, ["ord", "am", "ba"]),
                       ("first: age at marriage", f(a), f(b), ["am"]), ("first: BA", f(a), f(b), ["ba"]),
                       ("first: age+BA", f(a), f(b), ["am", "ba"]),
                       ("first, 2008-12 to 2017-19: age+BA", f(a), f(pd.concat([S[y] for y in (2017, 2018, 2019)])), ["am", "ba"])]:
    out.append(dict(split=name, **decompose(x, z, by)))
# contribution of each order to the within-order rate change: change one order's rates at a time (average of both bases)
(na, da), (nb, db) = cells(a, ["ord"]), cells(b, ["ord"]); wa, wb = rates(a)[1], rates(b)[1]
tot = {}
for o in (1, 2, 3):
    e = []
    for n, r0, r1, w in ((na, da / na, db / nb, wa), (nb, db / nb, da / na, wb)):
        r0, r1 = r0.fillna(0), r1.fillna(0); m = r0.copy(); m.loc[o] = r1.loc[o]; s = n / n.sum()
        e.append(tdr((s * m).sum().to_numpy(), w) - tdr((s * r0).sum().to_numpy(), w))
    tot[o] = (e[0] - e[1]) / 2
out = pd.DataFrame(out).round(2); out.to_csv(HERE / "divorce_decline_decomposition.csv", index=False)
print(out.to_string()); print("points from each order's own rates", tot)
for lab, m in (("d", None),):
    qa, qb = rates(f(a))[0], rates(f(b))[0]
    for lo, hi in ((1, 4), (5, 9), (10, 14), (15, 19), (20, 29), (30, 39), (40, 59)):
        print("first marriages, annual divorce % dur", lo, hi, round(100 * qa[lo:hi + 1].mean(), 2), round(100 * qb[lo:hi + 1].mean(), 2))
for am in range(7):
    print("first, age-at-marriage grp", am, [round(tdr(*rates(f(t)[f(t).am == am])), 1) for t in (a, b)], "share of recent (d<=9) marriages",
          [round(100 * f(t)[(f(t).am == am) & (f(t).d <= 9)].M.sum() / f(t)[f(t).d <= 9].M.sum(), 1) for t in (a, b)])
for ba in (0, 1):
    print("first, BA", ba, [round(tdr(*rates(f(t)[f(t).ba == ba])), 1) for t in (a, b)])
```

### `total_divorce_rate_chart.py`

```python
"""Chart: US total divorce rate by year, ACS 2008-2024, against the 50% line.

Reads total_divorce_rate.csv (built by total_divorce_rate_data.py, whose docstring gives the full method). Plots
the `tdr` column: the share of marriages that would end in divorce under that year's divorce and widowhood rates, with
95% intervals from the ACS replicate weights. The last year at or above 50% is marked in red. The vertical axis runs
from 40% to 56%, not from zero. The line is dashed across 2020, when no standard ACS file was released.
"""
import subprocess, sys
from pathlib import Path
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
NAME = "total_divorce_rate"


def main():
    pb.apply()
    t = pd.read_csv(HERE / "total_divorce_rate.csv").set_index("year")
    v, e = t.tdr * 100, t.tdr_se * 196
    last = v[v >= 50].index.max()
    assert last == 2013 and (v.loc[2014:] < 50).all()  # the title states this

    fig = plt.figure(figsize=(10, 6.8))
    ax = fig.add_axes([0.075, 0.2, 0.88, 0.6])
    ax.axhline(50, color=pb.INK, lw=1.1, zorder=1)
    ax.text(2024.4, 50.2, "50%: half of marriages", ha="right", va="bottom", fontsize=11, color=pb.INK2)
    for part in (v.loc[:2019], v.loc[2021:]):
        i = part.index
        ax.fill_between(i, part - e[i], part + e[i], color=pb.NAVY, alpha=0.15, lw=0, zorder=2)
        ax.plot(i, part, color=pb.NAVY, lw=2.4, marker="o", ms=6, mec=pb.SURFACE, mew=1.2, zorder=3)
    ax.plot([2019, 2021], v[[2019, 2021]], color=pb.NAVY, lw=1.4, ls=(0, (3, 3)), zorder=2)
    ax.plot(last, v[last], "o", ms=12, color=pb.RED, mec=pb.SURFACE, mew=1.5, zorder=5)
    ax.annotate(f"{last}: {v[last]:.0f}%", (last, v[last]), (10, 12), textcoords="offset points", fontsize=13,
                fontweight="bold")
    ax.text(last + 0.27, v[last] + 1.75, "Last year above half", fontsize=11, color=pb.INK2)
    for y, dy in ((2008, 12), (2012, 12), (2019, 20), (2021, -28), (2024, 20)):
        ax.annotate(f"{v[y]:.0f}%", (y, v[y]), (0, dy), textcoords="offset points", ha="center", fontsize=12,
                    fontweight="bold")
    ax.set_xlim(2007.5, 2024.5); ax.set_ylim(40, 56)
    ax.set_xticks(range(2008, 2025, 2))
    ax.set_yticks(range(40, 57, 5)); ax.set_yticklabels([f"{x}%" for x in range(40, 57, 5)])
    ax.tick_params(labelsize=11)
    fig.text(0.035, 0.935, "Half of US marriages were on track to end in divorce as recently as 2013",
             fontsize=18.5, fontweight="bold")
    fig.text(0.035, 0.855, "Total divorce rate: share of marriages that would end in divorce if that year's divorce and "
             "widowhood rates\nlasted for the whole marriage. All marriages, first and later. Shading: 95% interval.",
             fontsize=11.5, color=pb.INK2, linespacing=1.4)
    fig.text(0.035, 0.03, "Source: American Community Survey 1-year microdata, 2008–2024 (divorce questions began in 2008; "
             "no standard 2020 file). Vertical axis starts at 40%.\nA projection from one year's rates, not a forecast. "
             "Ignoring widowhood, the rate was last above 50% in 2019. First marriages alone: also 2013.\n"
             "Leaving out imputed answers lowers every year by about 2–4 points.",
             fontsize=9, color=pb.MUTED, linespacing=1.45)
    orig, wm = NOTES / "Unwatermarked graphs" / f"{NAME}.png", NOTES / f"{NAME}_wm.png"
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(orig), str(wm)], check=True)


if __name__ == "__main__":
    main()
```
