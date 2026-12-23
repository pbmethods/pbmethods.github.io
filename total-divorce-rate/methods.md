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
(no survivorship, which overstates the risk); first marriages only (MARHT = 1); a version dropping people whose
divorce or marriage-year answer was imputed (FMARHDP, FMARHYP); men and women separately; and the refined divorce rate
(women's divorces per 1,000 married women), used to check against published figures.
Uncertainty: 80 ACS replicate weights, SE = sqrt(4/80 * sum((replicate - estimate)^2)); 95% interval = 1.96 SE.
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
| 2008 | 22451 | 0.536 | 0.003 | 0.573 | 0.003 | 0.842 | 0.007 | 0.516 | 0.004 | 0.501 | 0.003 | 0.527 | 0.004 | 0.543 | 0.004 | 20.952 | 0.176 |
| 2009 | 21810 | 0.511 | 0.003 | 0.544 | 0.003 | 0.777 | 0.006 | 0.491 | 0.004 | 0.478 | 0.003 | 0.503 | 0.004 | 0.517 | 0.004 | 19.431 | 0.157 |
| 2010 | 22185 | 0.522 | 0.003 | 0.555 | 0.003 | 0.801 | 0.007 | 0.502 | 0.004 | 0.489 | 0.003 | 0.512 | 0.004 | 0.529 | 0.004 | 19.792 | 0.168 |
| 2011 | 22299 | 0.528 | 0.003 | 0.563 | 0.003 | 0.819 | 0.007 | 0.506 | 0.004 | 0.494 | 0.003 | 0.525 | 0.004 | 0.530 | 0.004 | 19.830 | 0.169 |
| 2012 | 22316 | 0.535 | 0.003 | 0.572 | 0.003 | 0.839 | 0.007 | 0.516 | 0.004 | 0.499 | 0.003 | 0.532 | 0.004 | 0.537 | 0.004 | 19.991 | 0.179 |
| 2013 | 20770 | 0.510 | 0.003 | 0.547 | 0.003 | 0.783 | 0.007 | 0.489 | 0.003 | 0.480 | 0.003 | 0.501 | 0.005 | 0.518 | 0.004 | 18.532 | 0.184 |
| 2014 | 19993 | 0.496 | 0.003 | 0.532 | 0.003 | 0.753 | 0.007 | 0.472 | 0.004 | 0.467 | 0.003 | 0.487 | 0.004 | 0.504 | 0.005 | 17.829 | 0.185 |
| 2015 | 19542 | 0.492 | 0.003 | 0.530 | 0.003 | 0.748 | 0.007 | 0.472 | 0.003 | 0.464 | 0.003 | 0.491 | 0.004 | 0.492 | 0.004 | 17.102 | 0.185 |
| 2016 | 19646 | 0.489 | 0.003 | 0.528 | 0.003 | 0.743 | 0.007 | 0.470 | 0.004 | 0.462 | 0.003 | 0.482 | 0.004 | 0.496 | 0.004 | 17.226 | 0.185 |
| 2017 | 19328 | 0.481 | 0.003 | 0.520 | 0.003 | 0.727 | 0.007 | 0.462 | 0.004 | 0.455 | 0.004 | 0.474 | 0.004 | 0.486 | 0.004 | 16.524 | 0.184 |
| 2018 | 19092 | 0.472 | 0.004 | 0.512 | 0.004 | 0.711 | 0.008 | 0.452 | 0.004 | 0.440 | 0.004 | 0.466 | 0.004 | 0.476 | 0.005 | 15.958 | 0.199 |
| 2019 | 18794 | 0.464 | 0.003 | 0.503 | 0.003 | 0.693 | 0.007 | 0.449 | 0.004 | 0.437 | 0.004 | 0.455 | 0.005 | 0.470 | 0.004 | 15.718 | 0.195 |
| 2021 | 16901 | 0.430 | 0.003 | 0.472 | 0.004 | 0.634 | 0.007 | 0.417 | 0.004 | 0.411 | 0.004 | 0.427 | 0.004 | 0.431 | 0.005 | 14.217 | 0.197 |
| 2022 | 18004 | 0.435 | 0.004 | 0.479 | 0.004 | 0.647 | 0.008 | 0.418 | 0.004 | 0.418 | 0.004 | 0.424 | 0.005 | 0.443 | 0.004 | 14.786 | 0.187 |
| 2023 | 17828 | 0.440 | 0.003 | 0.482 | 0.003 | 0.653 | 0.006 | 0.422 | 0.004 | 0.420 | 0.004 | 0.425 | 0.005 | 0.452 | 0.004 | 14.932 | 0.193 |
| 2024 | 17749 | 0.436 | 0.004 | 0.478 | 0.004 | 0.645 | 0.007 | 0.422 | 0.004 | 0.419 | 0.004 | 0.428 | 0.005 | 0.442 | 0.005 | 14.376 | 0.190 |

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

## Notes and caveats

# Caveats

- **A projection from one year's rates, not a forecast or a cohort's record.** The total divorce rate asks what would
  happen to a marriage exposed to one year's divorce and widowhood rates at every duration. Today's newlyweds may do
  better or worse.
- **"Around 50%" depends on the definition.** All marriages, counting widowhood: last above 50% in 2013 (51.0%), and
  2014 (49.6%, 95% interval 49.0-50.3%) cannot be told apart from 50%. If no marriage ended in widowhood: last above
  50% in 2019 (50.3%). First marriages only: last above 50% in 2012 (51.6%).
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
(no survivorship, which overstates the risk); first marriages only (MARHT = 1); a version dropping people whose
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


def life_table(t):
    """t: rows with d, st (M/D/W), re (remarried since) and weight columns. Returns arrays over the 81 weights."""
    def by_d(mask):
        return t[mask].groupby("d")[W].sum().reindex(range(K + 1), fill_value=0).to_numpy(float)
    M = by_d(t.st == "M")
    out = {}
    for s, flag in (("D", "div"), ("W", "wid")):
        x = by_d(t.st == s)
        again = t.loc[(t.st == "M") & (t[flag] == 1), W].sum().to_numpy(float)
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
              (cast(MARHT as int)=1)::int as first,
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
            r["tdr_" + name], r[f"tdr_{name}_se"] = summarise(life_table(sub)[0]["tdr"])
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
    for y, dy in ((2008, 12), (2012, 12), (2019, 12), (2021, -21), (2024, 12)):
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
             "Ignoring widowhood, the rate was last above 50% in 2019; for first marriages only, in 2012.\n"
             "Leaving out imputed answers lowers every year by about 2–4 points.",
             fontsize=9, color=pb.MUTED, linespacing=1.45)
    orig, wm = NOTES / "Unwatermarked graphs" / f"{NAME}.png", NOTES / f"{NAME}_wm.png"
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(orig), str(wm)], check=True)


if __name__ == "__main__":
    main()
```
