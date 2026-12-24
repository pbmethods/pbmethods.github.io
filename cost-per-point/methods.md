# What one more point of college odds costs, by program

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-24.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/cost-per-point/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `cost_per_point.py`

```text
Cost per child for one extra percentage point of bachelor's degree completion, for graded programs that have a price.

Effects are the ones graded in grade.py (published lottery, cutoff or matched-comparison estimates). Costs are published
per-child figures, listed with sources and assumptions in costs.csv and turned into 2025 dollars with CPI-U.
Central = middle cost / estimate. Best case = low cost / top of the effect's 95% interval. Worst case = high cost / bottom
of the interval; there is no worst case if that is zero or below, because the program may do nothing. Where two
good studies of the same program disagree (Head Start, charters, CUNY-style support) the effect is their random-effects
average (DerSimonian-Laird), not the favorable one. Embryo selection
uses the range from the earlier simulation (attainment_cost_model.py). The Ivy row buys a different thing, a point of
top-1% income odds, and is shown apart. This is an average price across many children, not a dial: spending ten times as much on one
child would not buy ten times the points. A sensitivity compounds
costs at 3% real to age 18, because money spent at birth is dearer than the same money spent at 18.
```

### `cost_chart.py`

```text
Draw cost per extra point from cost_per_point.py: dot = central, line = best to worst case, log scale.

Red marks what a well-off family can buy for a degree (embryo selection). Navy is "promising", gray is "mixed". A hollow dot
means the effect may be zero, so the line has no upper end (arrow). Panel B is a different outcome, top-1% income.
```

## Results

### `costs.csv`

| key | label | who_pays | verdict | effect | eff_se | eff_lo | eff_hi | cost_lo | cost_mid | cost_hi | dollar_year | age | cost_source | cost_note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fouryear | Switching from a 2-year to a 4-year college | taxpayers and family | promising | 41 | 13.100 |  |  | 2979 | 5713 | 13543 | 2005 | 18 | Zimmerman 2014 Table 7 | Extra college cost comes from Florida and the effect on switchers from Georgia (Goodman 2017 Table 4). Low = family tuition only; high = top of the cost interval |
| pell | Extra Pell money in year one (Texas) | taxpayers | mixed | 3.300 | 0.970 |  |  | 653 | 1163 | 1163 | 2013 | 18 | Denning Marx Turner IZA 11792 Tables 2 and 6 | $653 bump in year one and $1163 in total; SE scaled from the per-$1000 estimate |
| fsag | State grant, $1,300 a year (Florida) | taxpayers | mixed | 4.600 | 2.000 |  |  | 1300 | 2600 | 5200 | 2000 | 18 | Castleman and Long 2016 | 1 or 2 or 4 years of the grant; years received are assumed |
| advising | Intensive college advising (Bottom Line) | donors | promising | 7.600 | 2.200 |  |  | 4000 | 5993 | 8957 | 2016 | 17 | Bottom Line 2016 annual report and Form 990 (FY2016); Barr and Castleman 2018 draft | Fully loaded: $9906686 total spending over 4959 students = $1998 per student-year, times 3 years (senior year for all plus about 4 college years for the half who continue; assumed). Low = the authors' $4000 per student offered. High = all spending divided by the 1106 high school seniors |
| charter | Urban charter school | taxpayers | mixed | 4.200 | 2.100 |  |  | 589 | 2356 | 3534 | 2014 | 14 | Pineda 2025 Table 2.1 | Spending gap of $589 a year against urban district schools for 1 or 4 or 6 years |
| headstart | Head Start | taxpayers | mixed | 12 |  | 6.700 | 19 | 810 | 1581 | 4876 | 1970 | 4 | Bailey Sun Timpe 2021 | $326M over 257700 full-year children in 1970; divided by 0.8 to add an assumed 20% local match; overstated because summer programs are in the total. Low = $5400 per child per Brookings with an assumed dollar year of 2020; high = today's $15752 federal cost (2024) plus match for two years |
| asap | CUNY-style college support | taxpayers and donors | mixed | 6.200 | 1.800 |  |  | 5521 | 8030 | 8030 | 2018 | 20 | MDRC via evidencebasedprograms.org and CCDaily | Low = direct cost only; middle includes teaching the extra credits |
| nebraska | Full scholarship (Nebraska) | donors | mixed | 8.100 | 1.600 |  |  | 32250 | 32250 | 32250 | 2015 | 18 | Angrist Autor Pallais 2022 | Dollar year assumed |
| embryo5 | Embryo selection, already doing IVF (5 embryos) | family | promising | 3.425 |  | 2.787 | 4.099 |  | 39070 |  | 2025 | 0 | pmc_filter_results.csv es_ivf5_ea4 | Modeled; range from the earlier simulation |
| embryo6 | Embryo selection, IVF just for this (6 embryos) | family | promising | 4.021 |  | 3.276 | 4.747 |  | 94520 |  | 2025 | 0 | pmc_filter_results.csv es_fertile6_ea4 | Modeled; range from the earlier simulation |
| star | Smaller classes in K-3 (Tennessee) | taxpayers | no effect | 0.900 | 0.800 |  |  | 12000 | 12000 | 12000 | 2010 | 7 | Earlier run (DHS 2013) | The advising authors put it near $14000 in 2015 dollars |
| wisconsin | Grant, $3,500 a year (Wisconsin) | donors | mixed | 1.400 | 1.200 |  |  | 2800 | 8400 | 14000 | 2010 | 18 | What Works Clearinghouse 90125 | 80% of those offered received it; 1 or 3 or 5 years are assumed |
| ivy | Ivy-type college at full price | family | works | 5.010 | 1.310 |  |  | 144000 | 224000 | 243000 | 2025 | 18 | Crimson 2026; College Board 2025 | Four years: about $87000 a year (backed out from Harvard's $91634 in 2026-27) minus the $30990 in-state budget; low = minus the $50920 out-of-state budget; high = 2026-27 price |

### `cost_per_point.csv`

| key | label | who_pays | verdict | effect | cost_2025 | best | central | worst | central_at_18 |
|---|---|---|---|---|---|---|---|---|---|
| fouryear | Switching from a 2-year to a 4-year college | taxpayers and family | promising | 41 | 9420 | 73.670 | 229.800 | 1457 | 229.800 |
| pell | Extra Pell money in year one (Texas) | taxpayers | mixed | 3.300 | 1607 | 173.500 | 487.100 | 1149 | 487.100 |
| fsag | State grant, $1,300 a year (Florida) | taxpayers | mixed | 4.600 | 4861 | 285.300 | 1057 | 14300.000 | 1057 |
| advising | Intensive college advising (Bottom Line) | donors | promising | 7.600 | 8039 | 450.500 | 1058 | 3654 | 1090 |
| headstart | Head Start | taxpayers | mixed | 5.135 | 13100.000 | 363.700 | 2552 | inf | 3860 |
| charter | Urban charter school | taxpayers | mixed | 0.712 | 3204 | 92.530 | 4503 | inf | 5068 |
| asap | CUNY-style college support | taxpayers and donors | mixed | 2.241 | 10300.000 | 659.600 | 4594 | inf | 4594 |
| nebraska | Full scholarship (Nebraska) | donors | mixed | 8.100 | 43810.000 | 3899 | 5409 | 8826 | 5409 |
| wisconsin | Grant, $3,500 a year (Wisconsin) | donors | mixed | 1.400 | 12400.000 | 1102 | 8858 | inf | 8858 |
| embryo5 | Embryo selection, already doing IVF (5 embryos) | family | promising | 3.425 | 39070.000 | 8553 | 11440.000 | 15400.000 | 19480.000 |
| star | Smaller classes in K-3 (Tennessee) | taxpayers | no effect | 0.900 | 17720.000 | 7178 | 19690.000 | inf | 27250.000 |
| embryo6 | Embryo selection, IVF just for this (6 embryos) | family | promising | 4.021 | 94520.000 | 18920.000 | 23560.000 | 29880.000 | 40110.000 |
| ivy | Ivy-type college at full price | family | works | 5.010 | 224000.000 | 19000.000 | 44710.000 | 99490.000 | 44710.000 |

## Notes and caveats

- **The prices are for different children.** Most cheap programs were tested on low-income students. Nothing here shows that
  college advising would raise degrees for a well-off child, who is likely to finish college anyway.
- **Conflicting studies are averaged.** For Head Start, urban charters and CUNY-style support, one good study found a gain and
  another found nothing, so the price uses their average and has no upper limit. The first two versions of this page used only
  the favorable study, which made these three look two to six times cheaper. Grants are shown one study at a time: the two
  lotteries (Nebraska, Wisconsin) give $5,400 and $8,900 a point; the two cheap ones (Texas, Florida) are cutoff studies.
- **Head Start's +12 is not directly measured.** Bailey, Sun and Timpe find +1.7 points for everyone in counties that got the
  program and divide by the 15% who attended. That assumes nobody else in those counties changed. It also implies attenders
  gained 12 points of finishing college but only 5 points of attending it. Pages and others (2019) reran the best-known
  sibling study with later-born children and found no average benefit.
- **CUNY-style support:** Ohio's lottery found +6.2 points. New York's own version of the community
  college program cost about $13,800 per student (2019 dollars) and showed no gain in bachelor's degrees after 14 years.
- **Cost means the program's own cost.** It leaves out the extra public and family spending when more students stay in college,
  and leaves out savings and higher earnings later. The four-year college row is the exception: there the extra college cost
  is the price.
- **The four-year college row joins two states.** The effect on switchers (+41 points) is from Georgia and the extra cost is from
  Florida. Using only Florida, the price is about $390 a point instead of $230, and its degree gain is not statistically clear (p = 0.13).
- **Assumed inputs:** years of grant received in Florida and Wisconsin; three years of advising per student; the dollar year of the Nebraska award; and the low cost for Head Start. Head Start also assumes a 20%
  local match on top of federal money.
- **Correction, 2026-12-24.** The first version priced advising at the study authors' $4,000 per student, or $710 a point. The
  charity's own spending in the trial years ($9.9 million on 4,959 students, about $2,000 per student-year, overhead
  included) gives about $6,000 per student in 2016 dollars, or about $1,100 a point. The headline gap fell from 16 times to 11.
- **These are averages, not a dial.** Advising moved graduation from about 47% to 55%. Nobody has shown that more of it, or
  stacking programs, keeps adding points. Single studies also tend to overstate effects. Halving the advising effect
  doubles its price to about $2,100.
- **The Texas Pell price is probably too good.** Barr and Castleman find that most studied aid programs add less than half a
  point per $1,000, which means over $2,000 a point.
- **Head Start prices the 1960s and 1970s program,** which is what the study measured. Today's program costs about $20,000 a
  year per child with the match, and whether it raises degrees is untested.
- **Embryo selection is modeled,** and its cost includes a company fee of about $35,000 and genetic testing of embryos.
- **Timing.** Compounding costs at 3% a year to age 18 raises embryo selection by about 70% and Head Start by about 50%.
- **The Ivy row is not a price you can choose to pay.** It is what a full-price family pays if the child gets in. Harvard's 2025-26
  price (about $87,000) is worked back from the published 2026-27 figure. Families under $100,000 pay nothing there, so for
  them an Ivy can cost less than a public college. The verdict itself depends on pairing a US study with one from Chile.
- **Left out because there is no program price:** guaranteed flagship admission, being raised by an entrepreneur, winning a
  lottery out of a low-rated school (no cost reported) and test-in public schools. New York's new small high schools cost
  about the same per pupil as the alternatives, and Massachusetts' suburban charters spent about $2,400 a year less.
- **Left out because the degree effect is unproven or unmeasured:** pre-K in Boston, free tuition in Kalamazoo, Abecedarian,
  tutoring, SAT prep, Montessori, music, chess and Ivy feeder schools. Starting school a year later is left out because its
  effects point in opposite directions.
- **Review.** This cost cut was checked with unit tests and hand recalculation, not by an independent reviewer. The verdicts it
  builds on were sent back twice by one; see the two-gates page.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `cost_per_point.py`

```python
"""Cost per child for one extra percentage point of bachelor's degree completion, for graded programs that have a price.

Effects are the ones graded in grade.py (published lottery, cutoff or matched-comparison estimates). Costs are published
per-child figures, listed with sources and assumptions in costs.csv and turned into 2025 dollars with CPI-U.
Central = middle cost / estimate. Best case = low cost / top of the effect's 95% interval. Worst case = high cost / bottom
of the interval; there is no worst case if that is zero or below, because the program may do nothing. Where two
good studies of the same program disagree (Head Start, charters, CUNY-style support) the effect is their random-effects
average (DerSimonian-Laird), not the favorable one. Embryo selection
uses the range from the earlier simulation (attainment_cost_model.py). The Ivy row buys a different thing, a point of
top-1% income odds, and is shown apart. This is an average price across many children, not a dial: spending ten times as much on one
child would not buy ten times the points. A sensitivity compounds
costs at 3% real to age 18, because money spent at birth is dearer than the same money spent at 18.
"""
from pathlib import Path
import math
import pandas as pd

HERE = Path(__file__).parent
CPI = {1970: 38.842, 2000: 172.192, 2005: 195.267, 2010: 218.076, 2013: 232.952, 2014: 236.715, 2015: 237.002,
       2016: 240.005, 2018: 251.099, 2025: 321.962}
# the equally good study that found nothing: estimate, SE (estimates.csv); and the SE of the positive study
RIVAL = {"headstart": (-1.6, 2.8, 3.1), "charter": (-4, 3.8, 2.1), "asap": (-2.5, 3.17, 1.8)}
SIM = {"embryo5": "es_ivf5_ea4", "embryo6": "es_fertile6_ea4"}


def price(cost_lo, cost_mid, cost_hi, lo, mid, hi):
    return cost_lo / hi, cost_mid / mid, cost_hi / lo if lo > 0 else math.inf


def pool(x1, s1, x2, s2):
    """DerSimonian-Laird random-effects average of two estimates: mean, SE."""
    a, b = 1 / s1**2, 1 / s2**2
    m = (a * x1 + b * x2) / (a + b)
    q = a * (x1 - m)**2 + b * (x2 - m)**2
    tau2 = max(0, (q - 1) / (a + b - (a**2 + b**2) / (a + b)))
    a, b = 1 / (s1**2 + tau2), 1 / (s2**2 + tau2)
    return (a * x1 + b * x2) / (a + b), (a + b)**-.5


def build():
    d = pd.read_csv(HERE / "costs.csv")
    sim = pd.read_csv(HERE.parent / "attainment_cost/pmc_filter_results.csv").set_index("key")
    d["effect"] = d.effect.astype(float)
    d["eff_lo"] = d.eff_lo.fillna(d.effect - 1.96 * d.eff_se)
    d["eff_hi"] = d.eff_hi.fillna(d.effect + 1.96 * d.eff_se)
    for key, (x2, s2, s1) in RIVAL.items():
        i = d.index[d.key == key][0]
        m, se = pool(d.effect[i], s1, x2, s2)
        d.loc[i, ["effect", "eff_lo", "eff_hi"]] = [m, m - 1.96 * se, m + 1.96 * se]
    out = []
    for r in d.itertuples():
        k = CPI[2025] / CPI[r.dollar_year]
        if r.key in SIM:
            s = sim.loc[SIM[r.key]]
            best, mid, worst = s.price_lo, s.price, s.price_hi
        else:
            best, mid, worst = price(r.cost_lo * k, r.cost_mid * k, r.cost_hi * k, r.eff_lo, r.effect, r.eff_hi)
        out.append(dict(key=r.key, label=r.label, who_pays=r.who_pays, verdict=r.verdict, effect=r.effect,
                        cost_2025=r.cost_mid * k, best=best, central=mid, worst=worst,
                        central_at_18=mid * 1.03 ** max(0, 18 - r.age)))
    return pd.DataFrame(out).sort_values("central").reset_index(drop=True)


if __name__ == "__main__":
    t = build()
    t.to_csv(HERE / "cost_per_point.csv", index=False, float_format="%.4g")
    print(t.round(1).to_string())
```

### `cost_chart.py`

```python
"""Draw cost per extra point from cost_per_point.py: dot = central, line = best to worst case, log scale.

Red marks what a well-off family can buy for a degree (embryo selection). Navy is "promising", gray is "mixed". A hollow dot
means the effect may be zero, so the line has no upper end (arrow). Panel B is a different outcome, top-1% income.
"""
import math, subprocess, sys, textwrap
from pathlib import Path
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
sys.path.insert(0, str(Path(__file__).parent))
import pb_style as pb
import cost_per_point as C

OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
XMAX = 150_000


def money(x):
    return f"${float(f'{x:.2g}'):,.0f}"


def draw(ax, t):
    for y, r in enumerate(t.itertuples()):
        open_end = math.isinf(r.worst)
        c = pb.RED if r.key.startswith("embryo") else pb.NAVY if r.verdict in ("promising", "works") else pb.GRAYS[0]
        end = XMAX if open_end else r.worst
        ax.plot([r.best, end], [y, y], color=c, lw=2.2, alpha=.45, solid_capstyle="butt")
        if open_end:
            ax.plot(XMAX, y, ">", color=c, ms=7, alpha=.7, clip_on=False)
        ax.plot(r.central, y, "o", ms=10, mfc=pb.SURFACE if open_end else c, mec=c, mew=2)
        ax.text(r.central, y - .3, money(r.central), ha="center", va="bottom", fontsize=11, fontweight="bold")
        ax.text(-.012, y - .13, r.label, transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11.5)
        ax.text(-.012, y + .22, f"{r.verdict.capitalize()} · {money(r.cost_2025)} per child for +{r.effect:.1f} points · {r.who_pays}", transform=ax.get_yaxis_transform(),
                ha="right", va="center", fontsize=9, color=pb.MUTED)
    ax.set_xscale("log"); ax.set_xlim(60, XMAX); ax.set_ylim(len(t) - .45, -.75)
    ax.set_yticks([]); ax.grid(axis="y", visible=False)
    ax.set_xticks([100, 1000, 10_000, 100_000]); ax.set_xticklabels(["$100", "$1,000", "$10,000", "$100,000"])
    ax.minorticks_off()


def main():
    pb.apply()
    t = C.build()
    fig = plt.figure(figsize=(11, 12.6))
    a = fig.add_axes([.43, .285, .53, .575]); b = fig.add_axes([.43, .165, .53, .052])
    draw(a, t[t.key != "ivy"].reset_index(drop=True)); draw(b, t[t.key == "ivy"].reset_index(drop=True))
    fig.text(.03, .873, "A  Cost for one more point of finishing a bachelor's degree", fontsize=13, fontweight="bold")
    fig.text(.03, .232, "B  Cost for one more point of reaching a top 1% income", fontsize=13, fontweight="bold")
    fig.text(.03, .972, "Per point of college odds, advising poor kids costs\nabout a tenth of what embryo selection costs",
             fontsize=19, fontweight="bold", va="top", linespacing=1.2)
    fig.text(.03, .912, "Cost per child divided by the points gained, 2025 dollars, log scale. Spending 10 times "
             "more would not buy 10 times the points.", fontsize=11, color=pb.INK2, va="top")
    fig.text(.03, .118,
             textwrap.fill("A tenth = advising against embryo selection for a couple already doing IVF. Advising includes the "
             "charity's overhead. Dot = middle cost over best estimate. Line = best to worst case. Hollow dot and "
             "arrow = the program may do nothing, so no upper limit. Where two good studies conflict, the points "
             "are their average. Embryo selection is modeled, never measured in selected children. Most other rows "
             "were tested on low-income students. The four-year row pairs Florida costs with Georgia results. Ivy "
             "row: four years at Harvard's full price minus an in-state public college; families earning under "
             "$100,000 pay Harvard nothing. Not priced: new small high schools (NYC) and suburban charters, which "
             "cost about the same or less than the schools they replace; rules such as guaranteed admission; and "
             "programs with no proven degree effect. Money spent at birth is not marked up for time; doing so "
             "raises embryo selection by about 70%. ", 165),
             fontsize=8, color=pb.MUTED, va="top", linespacing=1.4)
    raw, wm = OUT / "Unwatermarked graphs/cost_per_point.png", OUT / "cost_per_point_wm.png"
    fig.savefig(raw, dpi=190)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)


if __name__ == "__main__":
    main()
```
