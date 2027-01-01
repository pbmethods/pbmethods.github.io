# China's electricity by source in gigawatts, installed and produced, 2000 to 2025

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/china-power/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `china_power_chart.py`

```text
China's electricity by source in gigawatts, 2000 to 2025: plants installed (A) and average output (B), stacked areas.

Data: Ember yearly electricity data, mainland China (Hong Kong, Macao and Taiwan are separate and left out).
  A: installed capacity in GW at year end, the most the plants could produce at once.
  B: yearly generation in TWh divided by the hours in the year (8,760, or 8,784 in leap years), so it is the average GW
     actually flowing. Both panels use the same scale.
Groups: "Gas, other fossil" is Ember's gas plus other fossil fuels; "Hydro, biomass" is hydro plus bioenergy. Ember has no
capacity figures for China before 2000, so both panels start there. Output divided by capacity gives the share of the time
each source runs at full power; the year-end capacity used here understates it for fast-growing solar and wind.
```

## Results

### `china_power_gw.csv`

| measure | Year | Coal | Gas, other fossil | Hydro, biomass | Nuclear | Wind | Solar |
|---|---|---|---|---|---|---|---|
| installed_gw | 2000 | 196.100 | 4.600 | 75.400 | 2.300 | 0.300 | 0.000 |
| installed_gw | 2001 | 209.600 | 4.800 | 78.800 | 2.300 | 0.400 | 0.000 |
| installed_gw | 2002 | 220.700 | 5.000 | 82.700 | 4.900 | 0.400 | 0.100 |
| installed_gw | 2003 | 243.400 | 6.600 | 91.800 | 5.600 | 0.600 | 0.100 |
| installed_gw | 2004 | 273.700 | 9.300 | 102.100 | 6.300 | 0.800 | 0.100 |
| installed_gw | 2005 | 320.800 | 16.900 | 113.800 | 7.000 | 1.100 | 0.100 |
| installed_gw | 2006 | 402.600 | 23.000 | 126.600 | 7.000 | 2.100 | 0.200 |
| installed_gw | 2007 | 475.100 | 31.000 | 142.300 | 9.100 | 4.200 | 0.200 |
| installed_gw | 2008 | 528.900 | 34.000 | 165.700 | 9.100 | 8.400 | 0.200 |
| installed_gw | 2009 | 579.900 | 37.400 | 187.200 | 9.100 | 17.600 | 0.400 |
| installed_gw | 2010 | 633.900 | 41.900 | 201.500 | 10.800 | 29.600 | 1.000 |
| installed_gw | 2011 | 692.000 | 39.200 | 217.300 | 12.600 | 46.400 | 3.100 |
| installed_gw | 2012 | 740.300 | 43.400 | 232.600 | 12.600 | 61.600 | 6.700 |
| installed_gw | 2013 | 787.100 | 49.500 | 263.300 | 14.700 | 76.700 | 17.800 |
| installed_gw | 2014 | 818.900 | 62.000 | 287.500 | 20.100 | 96.800 | 28.400 |
| installed_gw | 2015 | 879.600 | 70.500 | 302.100 | 27.200 | 131.000 | 43.600 |
| installed_gw | 2016 | 921.100 | 72.400 | 311.800 | 33.600 | 148.500 | 77.800 |
| installed_gw | 2017 | 954.200 | 78.700 | 322.000 | 35.800 | 164.400 | 130.800 |
| installed_gw | 2018 | 976.700 | 88.200 | 330.900 | 44.700 | 184.700 | 175.300 |
| installed_gw | 2019 | 1019.300 | 98.600 | 338.300 | 48.700 | 209.600 | 205.000 |
| installed_gw | 2020 | 1048.900 | 107.400 | 352.900 | 49.900 | 282.000 | 253.900 |
| installed_gw | 2021 | 1074.000 | 117.600 | 371.200 | 53.300 | 329.000 | 307.000 |
| installed_gw | 2022 | 1101.200 | 126.900 | 385.200 | 55.500 | 366.000 | 393.000 |
| installed_gw | 2023 | 1146.500 | 137.000 | 389.000 | 56.900 | 441.900 | 609.900 |
| installed_gw | 2024 | 1173.400 | 154.700 | 395.900 | 60.800 | 521.300 | 887.100 |
| installed_gw | 2025 | 1243.300 | 177.100 | 400.800 | 62.500 | 640.600 | 1202.200 |
| average_output_gw | 2000 | 120.700 | 6.000 | 25.600 | 1.900 | 0.100 | 0.000 |
| average_output_gw | 2001 | 128.900 | 6.100 | 32.000 | 2.000 | 0.100 | 0.000 |
| average_output_gw | 2002 | 146.400 | 6.300 | 33.200 | 2.900 | 0.100 | 0.000 |
| average_output_gw | 2003 | 173.500 | 6.800 | 32.700 | 4.900 | 0.100 | 0.000 |
| average_output_gw | 2004 | 196.100 | 8.300 | 40.500 | 5.700 | 0.100 | 0.000 |
| average_output_gw | 2005 | 226.000 | 7.200 | 45.900 | 6.100 | 0.200 | 0.000 |
| average_output_gw | 2006 | 262.800 | 7.000 | 50.600 | 6.300 | 0.400 | 0.000 |
| average_output_gw | 2007 | 303.300 | 7.100 | 56.500 | 7.100 | 0.600 | 0.000 |
| average_output_gw | 2008 | 308.400 | 6.100 | 74.200 | 7.800 | 1.500 | 0.000 |
| average_output_gw | 2009 | 332.400 | 7.800 | 72.700 | 8.000 | 3.200 | 0.000 |
| average_output_gw | 2010 | 370.300 | 11.300 | 83.200 | 8.500 | 5.600 | 0.100 |
| average_output_gw | 2011 | 422.600 | 14.600 | 80.900 | 10.000 | 8.500 | 0.300 |
| average_output_gw | 2012 | 428.000 | 14.500 | 100.900 | 11.200 | 11.700 | 0.400 |
| average_output_gw | 2013 | 466.900 | 15.400 | 107.000 | 12.700 | 15.800 | 1.000 |
| average_output_gw | 2014 | 481.500 | 17.600 | 124.800 | 15.200 | 18.200 | 2.700 |
| average_output_gw | 2015 | 463.300 | 21.700 | 131.700 | 19.600 | 21.200 | 4.500 |
| average_output_gw | 2016 | 474.200 | 24.600 | 136.700 | 24.300 | 27.400 | 7.600 |
| average_output_gw | 2017 | 507.200 | 26.900 | 139.500 | 28.300 | 34.800 | 13.400 |
| average_output_gw | 2018 | 545.200 | 29.100 | 144.300 | 33.700 | 41.800 | 20.200 |
| average_output_gw | 2019 | 555.400 | 31.800 | 154.100 | 39.800 | 46.300 | 25.600 |
| average_output_gw | 2020 | 561.400 | 35.100 | 160.800 | 41.700 | 53.100 | 29.700 |
| average_output_gw | 2021 | 609.700 | 41.200 | 160.200 | 46.500 | 74.900 | 37.300 |
| average_output_gw | 2022 | 619.000 | 40.800 | 161.300 | 47.700 | 87.100 | 48.800 |
| average_output_gw | 2023 | 657.700 | 44.000 | 154.200 | 49.600 | 101.100 | 66.700 |
| average_output_gw | 2024 | 664.400 | 47.100 | 169.400 | 51.300 | 113.500 | 95.500 |
| average_output_gw | 2025 | 657.100 | 49.600 | 174.500 | 55.400 | 128.800 | 133.900 |

_Every 1th row of 52 shown; full file: [china_power_gw.csv](china_power_gw.csv)._

## Notes and caveats

# Caveats

- **Installed capacity is not output.** A solar panel averages a small fraction of its rated power over a year, a reactor most of it, so panel A flatters wind and solar. Panel B is the fairer guide to who supplies the electricity.
- **Solar capacity is a mix of ratings.** Chinese figures combine panel-side (DC) and grid-side (AC) ratings, so solar's installed GW is less exact than the others.
- **Year-end capacity against full-year output.** Plants finished late in the year count fully in A but barely in B.
- **Ember's figures** draw on Chinese official statistics and include estimates, especially for the latest year. Small sources differ slightly between datasets: nuclear output for 2025 is 485 TWh here and 488 TWh in Our World in Data.
- **Mainland China only.** Hong Kong, Macao and Taiwan are separate in the data.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `china_power_chart.py`

```python
"""China's electricity by source in gigawatts, 2000 to 2025: plants installed (A) and average output (B), stacked areas.

Data: Ember yearly electricity data, mainland China (Hong Kong, Macao and Taiwan are separate and left out).
  A: installed capacity in GW at year end, the most the plants could produce at once.
  B: yearly generation in TWh divided by the hours in the year (8,760, or 8,784 in leap years), so it is the average GW
     actually flowing. Both panels use the same scale.
Groups: "Gas, other fossil" is Ember's gas plus other fossil fuels; "Hydro, biomass" is hydro plus bioenergy. Ember has no
capacity figures for China before 2000, so both panels start there. Output divided by capacity gives the share of the time
each source runs at full power; the year-end capacity used here understates it for fast-growing solar and wind.
"""
import calendar
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

pb.apply()
HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
e = pd.read_csv(HERE.parent / "us_public_data/co2_emissions/raw/ember/generation_yearly_global.csv")
e = e[(e.Area == "China") & (e.Year >= 2000)]
GROUPS = [("Coal", ["Coal"], pb.GRAYS[2]), ("Gas, other fossil", ["Gas", "Other fossil"], pb.GRAYS[0]),
          ("Hydro, biomass", ["Hydro", "Bioenergy"], pb.NAVY), ("Nuclear", ["Nuclear"], pb.RED),
          ("Wind", ["Wind"], pb.NAVY_RAMP[1]), ("Solar", ["Solar"], pb.NAVY_RAMP[0])]


def table(col):
    w = e.pivot(index="Year", columns="Electricity source", values=col)
    t = pd.DataFrame({n: w[c].sum(axis=1) for n, c, _ in GROUPS})
    gap = (t.sum(axis=1) - w["Total generation"]).abs().max()
    assert gap < w["Total generation"].max() * .002, f"{col}: groups miss the total by {gap}"
    return t


cap, twh = table("Capacity (GW)"), table("Generation (TWh)")
avg = twh.apply(lambda r: r * 1000 / (8784 if calendar.isleap(r.name) else 8760), axis=1)
pd.concat({"installed_gw": cap, "average_output_gw": avg}, names=["measure"]).round(1).to_csv(HERE / "china_power_gw.csv")
c, g = cap.loc[2025], avg.loc[2025]
print(pd.DataFrame({"installed": c, "share": c / c.sum(), "avg output": g, "share out": g / g.sum(), "use": g / c}).round(3))
assert int((c.Wind + c.Solar) / c.Nuclear) == 29  # the headline
print("wind+solar / nuclear GW", (c.Wind + c.Solar) / c.Nuclear, "total", c.sum(), g.sum())

fig = plt.figure(figsize=(16, 9.4), dpi=170)
fig.text(.03, .94, f"China has 29 times as much wind and solar capacity as nuclear. Coal still makes most of its power",
         fontsize=23, fontweight=700)
fig.text(.03, .903, "China’s electricity by source, gigawatts, 2000 to 2025. Both panels use the same scale", fontsize=14, color=pb.INK2)

for x0, t, head, sub in ((.085, cap, "A  Plants installed", "Most they could produce at once, at year end"),
                         (.565, avg, "B  Power actually produced", "Average output across the year")):
    ax = fig.add_axes([x0, .13, .26, .66])
    ax.stackplot(t.index, t.T.values, colors=[k for *_, k in GROUPS], edgecolor=pb.SURFACE, lw=.7, zorder=3)
    last, tot = t.loc[2025], t.loc[2025].sum()
    mid = last.cumsum() - last / 2
    pos, prev = {}, -1e9
    for n in last.index:  # push labels apart where bands are thin
        prev = pos[n] = max(mid[n], prev + 125)
    for n in last.index:
        ax.plot([2025.15, 2025.9], [mid[n], pos[n]], color=pb.MUTED, lw=1, clip_on=False)
        ax.text(2026.1, pos[n], f"{n}  {last[n]:,.0f}  ({last[n] / tot:.0%})", va="center", fontsize=12.5, fontweight=700 if n == "Nuclear" else 500)
    ax.text(2026.1, max(tot + 90, pos["Solar"] + 190), f"Total  {tot:,.0f} GW", va="center", fontsize=12.5, fontweight=700)
    ax.set_xlim(2000, 2025)
    ax.set_ylim(0, 4000)
    ax.set_xticks([2000, 2005, 2010, 2015, 2020, 2025])
    ax.set_yticks(range(0, 4001, 1000), [f"{v:,}" + (" GW" if v == 4000 else "") for v in range(0, 4001, 1000)])
    ax.tick_params(labelsize=11)
    fig.text(x0 - .055, .85, head, fontsize=15, fontweight=700)
    fig.text(x0 - .055, .822, sub, fontsize=12, color=pb.INK2)

fig.text(.03, .022,
         "Mainland China only. Percentages are shares of the 2025 total and may not add to 100. Panel B is yearly generation divided by the hours in the year.\n"
         "Nuclear runs most of the time, so it is a larger share of output than of installed plants; solar is the reverse. Wind and solar produce about 5 times as much as nuclear.  Source: Ember yearly electricity data.",
         fontsize=10, color=pb.MUTED, linespacing=1.45, va="bottom")
raw, wm = OUT / "Unwatermarked graphs/china_power_gw.png", OUT / "china_power_gw_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
