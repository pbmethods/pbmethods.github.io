# CO2 in ppm: sources, US and EU car policy, EU nuclear decline and Chinese coal

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/co2-ppm/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `co2_ppm_ledger.py`

```text
CO2 in ppm: where a year of emissions comes from, and what US/EU car policy and EU nuclear decline change.

UNITS. 1 ppm of atmospheric CO2 = 2.124 GtC = 7.78 Gt CO2. Every bar is annual emissions divided by that, so it is
ppm EMITTED per year. About half is then absorbed by land and ocean; that share applies equally to every source, so
comparisons between bars do not depend on it.

SOURCES SIDE (2025).
- Totals by fuel and country: Global Carbon Budget via Our World in Data (coal, oil, gas, cement, flaring, land use).
- Coal is split into power plants and everything else with Ember's 2025 coal-power emissions (China, rest of world).
- Oil is split with: road = 6.1 Gt ("just over 6 Gt" in 2024, IEA Breakthrough Agenda 2025), 60% cars and vans, 40%
  trucks, buses and two-wheelers; international ships and planes from the Global Carbon Budget (2025); domestic ships
  and planes from Climate TRACE (2024). Other oil (petrochemicals, heating, industry, off-road) is the residual.
- Net rise kept in the air: mean NOAA global growth, 2015 to 2025. Sinks are the difference from emissions.

POLICY SIDE. Annual effect on today's emissions versus a world without the policy. 50,000 draws from triangular
(low, central, high) ranges; the 90% range is the 5th to 95th percentile.
- US fuel economy rules: US light-duty CO2 (about 17% of US greenhouse gases, EPA) x (on-road mpg 23.4 / 13.1 - 1),
  i.e. against a fleet stuck at model-year 1975 economy, less rebound driving, x the share due to standards rather
  than gasoline prices (80% in Greene et al. 2020, which its authors call rough; range 40-90%).
- EU car CO2 rules: EU car and van emissions (544 Mt, EEA 2023) x on-road cut. Reynaert (2021) finds new cars fell
  14% in the lab and about 5% on the road; range 3-15%, central 8%, to allow for later, tighter targets.
- Electric cars: EVERY plug-in on the road is credited to policy, which is generous. US 7.3M (Alliance for Automotive
  Innovation, end 2025) x net 2.6 t a year (Argonne 2021: 5.4 Mt). Argonne's 2021 fleet is taken as about 2.1M.
  EU 7.59M battery (Eurostat) x 1.5 t and 4.4M plug-in hybrids (ACEA share) x 0.5 t; the EU tonnes are assumptions.
  Studies find only about 27-30% of US sales were caused by the credits (Allcott et al.; Xing, Leard and Li).
- EU nuclear decline: EU-27 nuclear output in 2004 (peak) minus 2025 (Ember) x 0.68 t CO2 per MWh, the measured
  effect of Germany's phase-out (36.3 Mt per 53.2 TWh; Jarvis, Deschenes and Jha, NBER w26598); range 0.35-0.90.
```

### `co2_ppm_chart.py`

```text
Two-panel waterfall of CO2 in ppm a year, drawn from co2_ppm_sources.csv and co2_ppm_policy.csv (co2_ppm_ledger.py).

A: 2025 emissions by source, less what land and ocean absorb, leaving the average yearly rise (NOAA, 2015 to 2025).
B: yearly effect of US and EU car policy and of EU nuclear decline, next to Chinese coal. Panel B has its own,
larger scale, stated on the chart. Red marks Chinese coal in both panels.
```

## Results

### `co2_ppm_sources.csv`

| item | mt | ppm |
|---|---|---|
| Coal power: China | 5200.164 | 0.668 |
| Other coal: China | 3643.021 | 0.468 |
| Coal power: rest of world | 4366.175 | 0.561 |
| Other coal: rest of world | 2511.534 | 0.323 |
| Cars and vans | 3660.000 | 0.470 |
| Trucks and buses | 2440.000 | 0.314 |
| Ships | 1146.157 | 0.147 |
| Planes | 900.537 | 0.116 |
| Other oil | 4689.937 | 0.603 |
| Natural gas | 8089.549 | 1.039 |
| Cement, flaring, other | 2348.031 | 0.302 |
| Deforestation, land use | 4352.380 | 0.559 |

### `co2_ppm_policy.csv`

| item | mt | lo | hi | ppm | pct_china_coal |
|---|---|---|---|---|---|
| US fuel economy rules | -561.389 | -599.143 | -334.047 | -0.072 | -6.348 |
| EU car CO2 rules | -43.520 | -70.473 | -25.670 | -0.006 | -0.492 |
| US electric cars (all) | -18.980 | -22.501 | -16.045 | -0.002 | -0.215 |
| EU electric cars (all) | -13.585 | -17.712 | -11.614 | -0.002 | -0.154 |
| EU nuclear decline | 188.631 | 122.967 | 227.792 | 0.024 | 2.133 |
| Net | -448.843 | -514.627 | -227.032 | -0.058 | -5.076 |
| Chinese coal | 8843.185 | 8401.026 | 9285.344 | 1.136 | 100.000 |

## Notes and caveats

# Caveats

- **The test for "rounding error" was set before computing: under 5% of Chinese coal across the 90% range. It failed.** The central estimate is 5.1%, the range 2.6% to 5.8%.
- **Most of the saving is one uncertain number.** US fuel economy rules supply about 88% of the gross cut. The 80% share credited to standards, rather than gasoline prices, is described by its own authors as rough. At 40% the net effect roughly halves.
- **Different kinds of comparison.** Policy bars are differences from a counterfactual. Chinese coal is a total, not a policy effect.
- **Nuclear is the fall in EU-27 output since the 2004 peak**, which includes weaker output as well as closures. Germany alone fell 167 TWh. The 0.68 t per MWh comes from Germany, 2011 to 2017; on a cleaner grid the figure is lower, so the range runs down to 0.35. EU-27 totals exclude the UK.
- **Assumed inputs:** net saving per EU electric car (1.5 t a year battery, 0.5 t plug-in hybrid), the 8% on-road effect of EU rules, the rebound rate, and the 2021 US plug-in fleet of 2.1 million.
- **Left out of policy:** heavy-truck rules, renewable subsidies, carbon pricing, and any effect of US and EU demand on world battery costs. This is not a tally of all climate policy.
- **Left out of China:** its own electric cars, nuclear and renewables, and the share of its coal burned to make exports.
- **Responsibility looks different on other measures.** China emits 8.8 t of fossil CO2 per person, the US 14.5 and the EU 5.4. Cumulative fossil CO2 is 439 Gt for the US, 303 Gt for the EU and 298 Gt for China.
- **Source split:** road, ship and plane figures come from different datasets and partly from 2024, so "other oil" is a residual. Sinks are emissions less the 2015-25 average rise, not a direct measurement.
- EDGAR, the usual sector dataset, was offline when this was built, so the split was not checked against it.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `co2_ppm_ledger.py`

```python
"""CO2 in ppm: where a year of emissions comes from, and what US/EU car policy and EU nuclear decline change.

UNITS. 1 ppm of atmospheric CO2 = 2.124 GtC = 7.78 Gt CO2. Every bar is annual emissions divided by that, so it is
ppm EMITTED per year. About half is then absorbed by land and ocean; that share applies equally to every source, so
comparisons between bars do not depend on it.

SOURCES SIDE (2025).
- Totals by fuel and country: Global Carbon Budget via Our World in Data (coal, oil, gas, cement, flaring, land use).
- Coal is split into power plants and everything else with Ember's 2025 coal-power emissions (China, rest of world).
- Oil is split with: road = 6.1 Gt ("just over 6 Gt" in 2024, IEA Breakthrough Agenda 2025), 60% cars and vans, 40%
  trucks, buses and two-wheelers; international ships and planes from the Global Carbon Budget (2025); domestic ships
  and planes from Climate TRACE (2024). Other oil (petrochemicals, heating, industry, off-road) is the residual.
- Net rise kept in the air: mean NOAA global growth, 2015 to 2025. Sinks are the difference from emissions.

POLICY SIDE. Annual effect on today's emissions versus a world without the policy. 50,000 draws from triangular
(low, central, high) ranges; the 90% range is the 5th to 95th percentile.
- US fuel economy rules: US light-duty CO2 (about 17% of US greenhouse gases, EPA) x (on-road mpg 23.4 / 13.1 - 1),
  i.e. against a fleet stuck at model-year 1975 economy, less rebound driving, x the share due to standards rather
  than gasoline prices (80% in Greene et al. 2020, which its authors call rough; range 40-90%).
- EU car CO2 rules: EU car and van emissions (544 Mt, EEA 2023) x on-road cut. Reynaert (2021) finds new cars fell
  14% in the lab and about 5% on the road; range 3-15%, central 8%, to allow for later, tighter targets.
- Electric cars: EVERY plug-in on the road is credited to policy, which is generous. US 7.3M (Alliance for Automotive
  Innovation, end 2025) x net 2.6 t a year (Argonne 2021: 5.4 Mt). Argonne's 2021 fleet is taken as about 2.1M.
  EU 7.59M battery (Eurostat) x 1.5 t and 4.4M plug-in hybrids (ACEA share) x 0.5 t; the EU tonnes are assumptions.
  Studies find only about 27-30% of US sales were caused by the credits (Allcott et al.; Xing, Leard and Li).
- EU nuclear decline: EU-27 nuclear output in 2004 (peak) minus 2025 (Ember) x 0.68 t CO2 per MWh, the measured
  effect of Germany's phase-out (36.3 Mt per 53.2 TWh; Jarvis, Deschenes and Jha, NBER w26598); range 0.35-0.90.
"""
import json
from pathlib import Path

import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
RAW = HERE.parent / "us_public_data/co2_emissions/raw"
GT_PER_PPM = 2.124 * 44.009 / 12.011
Y = 2025

g = pd.read_csv(RAW / "owid-co2-data.csv").set_index(["country", "year"])
assert g.index.is_unique
W, CN = g.loc[("World", Y)], g.loc[("China", Y)]
e = pd.read_csv(RAW / "ember/generation_yearly_global.csv")
e = e.set_index(["Area", "Year", "Electricity source"])
ct = lambda s: json.loads((RAW / f"climatetrace/w_{s}.json").read_text())["emissions"]["co2"] / 1e6
coal_w, coal_c = (e.loc[(a, Y, "Coal"), "Emissions (MtCO2e)"].item() for a in ("World", "China"))

road = 6100
cars, trucks = .60 * road, .40 * road
ships = g.loc[("International shipping", Y), "co2"] + ct("domestic-shipping")
planes = g.loc[("International aviation", Y), "co2"] + ct("domestic-aviation")
src = [
    ("Coal power: China", coal_c), ("Other coal: China", CN.coal_co2 - coal_c),
    ("Coal power: rest of world", coal_w - coal_c),
    ("Other coal: rest of world", W.coal_co2 - CN.coal_co2 - (coal_w - coal_c)),
    ("Cars and vans", cars), ("Trucks and buses", trucks), ("Ships", ships), ("Planes", planes),
    ("Other oil", W.oil_co2 - cars - trucks - ships - planes),
    ("Natural gas", W.gas_co2),
    ("Cement, flaring, other", W.co2 - W.coal_co2 - W.oil_co2 - W.gas_co2),
    ("Deforestation, land use", W.land_use_change_co2)]
s = pd.DataFrame(src, columns=["item", "mt"])
total = W.co2 + W.land_use_change_co2
assert abs(s.mt.sum() / total - 1) < .01 and (s.mt > 0).all()
noaa = pd.read_csv(RAW / "co2_annmean_gl.csv", comment="#").set_index("year")["mean"]
growth = (noaa[2025] - noaa[2015]) / 10
s["ppm"] = s.mt / 1000 / GT_PER_PPM
s.to_csv(HERE / "co2_ppm_sources.csv", index=False)

rng, N = np.random.default_rng(1), 50_000
T = lambda lo, c, hi: np.r_[c, rng.triangular(lo, c, hi, N)]   # element 0 = central value
nuc_twh = e.loc[("EU", 2004, "Nuclear"), "Generation (TWh)"].item() - e.loc[("EU", Y, "Nuclear"), "Generation (TWh)"].item()
p = {
    "US fuel economy rules": -T(1000, 1050, 1080) * (T(22.6, 23.4, 24) / 13.1 - 1) * (1 - T(.05, .15, .30)) * T(.40, .80, .90),
    "EU car CO2 rules": -544 * T(.03, .08, .15),
    "US electric cars (all)": -7.3 * T(2.0, 2.6, 3.3),
    "EU electric cars (all)": -(7.59 * T(1.1, 1.5, 2.2) + 4.4 * T(.2, .5, .9)),
    "EU nuclear decline": nuc_twh * T(.35, 36.3 / 53.2, .90)}
p["Net"] = sum(p.values())
coal = CN.coal_co2
rows = [(k, v[0], *np.percentile(v[1:], [5, 95])) for k, v in p.items()] + [("Chinese coal", coal, coal * .95, coal * 1.05)]
pol = pd.DataFrame(rows, columns=["item", "mt", "lo", "hi"])
pol["ppm"] = pol.mt / 1000 / GT_PER_PPM
pol["pct_china_coal"] = 100 * pol.mt / coal
pol.to_csv(HERE / "co2_ppm_policy.csv", index=False)

if __name__ == "__main__":
    print(s.round(3).to_string(), "\ntotal ppm", total / 1000 / GT_PER_PPM, "growth", growth)
    print(pol.round(3).to_string())
    print("net % of Chinese coal, 5-95:", np.percentile(-100 * p["Net"][1:] / coal, [5, 50, 95]).round(1),
          "P(<5%)", (-p["Net"][1:] / coal < .05).mean().round(2), "nuclear TWh", round(nuc_twh))
    cuts = -(p["Net"] - p["EU nuclear decline"])
    print("gross cuts Mt", cuts[0].round(), "without US rules, net Mt", (p["Net"] - p["US fuel economy rules"])[0].round(),
          "days of China coal", (-p["Net"][0] / coal * 365).round(1))
    print("China coal by year", {y: round(g.loc[("China", y), "coal_co2"]) for y in (2000, 2004, 2015, 2020, 2023, 2024, 2025)})
    print("coal power check: implied China t/MWh", round(coal_c / e.loc[("China", Y, "Coal"), "Generation (TWh)"].item(), 3))
    for c in ("China", "United States", "European Union (27)"):
        r = g.loc[(c, Y)]; print(c, "co2", round(r.co2), "per person", round(r.co2 / r.population * 1e6, 1), "cumulative Gt", round(r.cumulative_co2 / 1000))
    avg = (g.loc["World"].loc[2016:2025, ["co2", "land_use_change_co2"]].sum(axis=1).mean()) / 1000 / GT_PER_PPM
    print("airborne fraction 2016-25", round(growth / avg, 3))
```

### `co2_ppm_chart.py`

```python
"""Two-panel waterfall of CO2 in ppm a year, drawn from co2_ppm_sources.csv and co2_ppm_policy.csv (co2_ppm_ledger.py).

A: 2025 emissions by source, less what land and ocean absorb, leaving the average yearly rise (NOAA, 2015 to 2025).
B: yearly effect of US and EU car policy and of EU nuclear decline, next to Chinese coal. Panel B has its own,
larger scale, stated on the chart. Red marks Chinese coal in both panels.
"""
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
s = pd.read_csv(HERE / "co2_ppm_sources.csv").set_index("item").ppm
p = pd.read_csv(HERE / "co2_ppm_policy.csv").set_index("item")
GROWTH = 2.598

fig = plt.figure(figsize=(17, 10.2), dpi=170)
a = fig.add_axes([.045, .245, .545, .55])
b = fig.add_axes([.665, .245, .32, .55])


def step(ax, x, lo, h, color, label, dy, up=True):
    ax.bar(x, abs(h), bottom=min(lo, lo + h), width=.74, color=color, zorder=3)
    y = max(lo, lo + h) + dy if up else min(lo, lo + h) - dy
    ax.text(x, y, label, ha="center", va="bottom" if up else "top", fontsize=12.5, fontweight=700, color=pb.INK)


names = {"Coal power: China": "China:\ncoal\npower", "Other coal: China": "China:\nother\ncoal",
         "Coal power: rest of world": "Rest of\nworld:\ncoal\npower", "Other coal: rest of world": "Rest of\nworld:\nother\ncoal",
         "Cars and vans": "Cars,\nvans", "Trucks and buses": "Trucks,\nbuses", "Ships": "Ships", "Planes": "Planes",
         "Other oil": "Other\noil", "Natural gas": "Natural\ngas", "Cement, flaring, other": "Cement,\nflaring,\nother",
         "Deforestation, land use": "Forest\nloss,\nland use"}
cum, ticks = 0, []
for i, (k, v) in enumerate(s.items()):
    step(a, i, cum, v, pb.RED if "China" in k else pb.GRAYS[0], f"{v:.2f}", .06)
    cum += v
    a.plot([i + .37, i + .63], [cum, cum], color=pb.MUTED, lw=1)
    ticks.append(names[k])
n = len(s)
step(a, n, 0, cum, pb.GRAYS[2], f"{cum:.1f}", .06)
a.plot([n + .37, n + .63], [cum, cum], color=pb.MUTED, lw=1)
step(a, n + 1, cum, GROWTH - cum, pb.NAVY_RAMP[0], f"−{cum - GROWTH:.1f}", .06, up=False)
a.plot([n + 1.37, n + 1.63], [GROWTH] * 2, color=pb.MUTED, lw=1)
step(a, n + 2, 0, GROWTH, pb.NAVY, f"+{GROWTH:.1f}", .06)
ticks += ["Total\nemitted", "Absorbed\nby land\nand ocean", "Yearly\nrise in\nthe air"]
a.set_xticks(range(n + 3), ticks, fontsize=10.5, linespacing=1.1)
a.set_ylim(0, 6.2)
a.set_xlim(-.55, n + 2.55)
a.tick_params(axis="y", labelsize=11)

items = [("US fuel economy rules", "US fuel\neconomy\nrules"), ("EU car CO2 rules", "EU car\nCO₂\nrules"),
         ("US electric cars (all)", "Every\nUS EV"), ("EU electric cars (all)", "Every\nEU EV"),
         ("EU nuclear decline", "EU\nnuclear\ndecline")]
cum = 0
for i, (k, _) in enumerate(items):
    v = p.ppm[k]
    step(b, i, cum, v, pb.NAVY if v < 0 else pb.GRAYS[2], f"{v:+.3f}".replace("-", "−"), .018, up=False)
    cum += v
    b.plot([i + .37, i + .63], [cum, cum], color=pb.MUTED, lw=1)
step(b, 5, 0, p.ppm["Net"], pb.NAVY, f"{p.ppm['Net']:+.3f}".replace("-", "−"), .018, up=False)
step(b, 6, 0, p.ppm["Chinese coal"], pb.RED, f"+{p.ppm['Chinese coal']:.2f}", .018)
b.axhline(0, color=pb.INK2, lw=1, zorder=4)
b.set_xticks(range(7), [l for _, l in items] + ["Net\neffect", "Chinese\ncoal"], fontsize=10.5, linespacing=1.1)
b.set_ylim(-.16, 1.24)
b.set_yticks([0, .2, .4, .6, .8, 1.0, 1.2])
b.tick_params(axis="y", labelsize=11)
ev = -p.mt[["EU car CO2 rules", "US electric cars (all)", "EU electric cars (all)"]].sum()
ratio = p.mt["EU nuclear decline"] / ev
b.text(-.4, 1.13, f"Net effect: {-p.pct_china_coal['Net']:.0f}% of Chinese coal\n(90% range 3–6%)",
       fontsize=13.5, fontweight=700, va="top", linespacing=1.35)
b.text(-.4, .93, f"Lost EU nuclear output adds {ratio:.1f}× what EU car\nrules and every US and EU electric car save.\n"
       "US fuel economy rules do nearly all the cutting.", fontsize=12, color=pb.INK2, va="top", linespacing=1.4,
       bbox=dict(fc=pb.SURFACE, ec="none", pad=3), zorder=5)

for ax, t, sub in ((a, "A  Where a year of CO₂ comes from", "ppm a year, 2025. Red = Chinese coal"),
                   (b, "B  What policy changed, next to Chinese coal", "ppm emitted a year. Scale enlarged about 4× from panel A")):
    ax.text(0, 1.085, t, transform=ax.transAxes, fontsize=15, fontweight=700)
    ax.text(0, 1.035, sub, transform=ax.transAxes, fontsize=12, color=pb.INK2)

days = -p.mt["Net"] / p.mt["Chinese coal"] * 365
fig.text(.03, .945, f"US and EU car policy, net of Europe’s lost nuclear power, offsets about {days:.0f} days a year of Chinese coal",
         fontsize=23, fontweight=700)
fig.text(.03, .908, "CO₂ emissions converted to parts per million (1 ppm = 7.8 billion tonnes). Policy bars compare today’s emissions with a world without the policy.",
         fontsize=13.5, color=pb.INK2)
fig.text(.03, .022,
         "Policy bars are estimates. US rules: versus a fleet stuck at 1975 fuel economy, 80% credited to standards (Greene et al. 2020). EU rules: on-road cut of about 8%, informed by Reynaert 2021. "
         "EVs: every plug-in on the road is credited to\npolicy, net of power-plant emissions, though subsidies caused only about 27–30% of US sales. Nuclear: output 276 TWh below its 2004 peak, at 0.68 t CO₂ per MWh "
         "(Jarvis et al.). Ships include all marine fuel. Yearly rise is the 2015–25 average.\n"
         "Per person, China emits 8.8 t of CO₂ a year, the US 14.5 and the EU 5.4. Cumulative since 1750: US 439 Gt, EU 303, China 298.\n"
         "Sources: Global Carbon Budget via Our World in Data; Ember; IEA; Climate TRACE; NOAA; EPA; EEA; Eurostat; ACEA; Argonne.",
         fontsize=10, color=pb.MUTED, linespacing=1.45, va="bottom")
raw, wm = OUT / "Unwatermarked graphs/co2_ppm_waterfall.png", OUT / "co2_ppm_waterfall_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
