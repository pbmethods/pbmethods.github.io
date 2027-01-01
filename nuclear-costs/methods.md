# Nuclear against other power sources: full cost, deaths, greenhouse gas and land

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/nuclear-costs/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nuclear_costs_model.py`

```text
Full cost of electricity by source, in 2026 US dollars per MWh, plus deaths, greenhouse gas and land per unit.

Full cost = plant cost + firming + health (air pollution; accidents and waste for nuclear) + climate damage.

Plant cost
  New US plants: midpoint of Lazard LCOE+ v19.0 (July 2026), unsubsidized, 60% debt at 8%, 40% equity at 12%.
  Lazard's nuclear figure rests on Vogtle units 3 and 4, the only recent US build.
  Existing US plants: Lazard marginal cost of fully depreciated plants (fuel and O&M; nuclear includes decommissioning).
  Existing wind and solar: Lazard fixed O&M only, $5-15 and $3-15, since they burn no fuel.
  Nuclear "if US builders get good at it" and "at China's cost": IEA World Energy Outlook 2025, Table B.4a, 2024 LCOE,
  $110 and $70 per MWh in 2024 dollars. IEA's are nth-of-a-kind costs with a standard 8-9% cost of capital.
Firming
  What it costs to buy the peak capacity a plant does not supply:
  (1 - capacity credit) x capacity price x 12 / (8.76 x capacity factor). Capacity credits and prices ($ per kW-month)
  are the grid operators' own, as tabulated by Lazard. Wind and solar: average of six markets. Gas, coal and nuclear:
  average of MISO, PJM and ERCOT credits times the average price. Marginal cost at today's wind and solar shares.
Health
  Coal and gas: Holland, Mansur, Muller & Yates (AP3 model), 2017 US fleet. Their damages by fuel include CO2, so CO2
  (EIA tonnes x their carbon price, $35.36 in 2010 growing 3% a year) is subtracted, leaving local air pollution.
  Nuclear: accident and waste cost of 1-4 euros per MWh (D'haeseleer 2013, quoted in Jarvis, Deschenes & Jha), midpoint.
  Wind and solar: set to zero (small, not in these sources).
Climate
  Lifecycle greenhouse gas per MWh (UNECE 2021 via Our World in Data) x EPA's 2023 central social cost of carbon,
  $212 a tonne for 2025 and $230 for 2030 in 2020 dollars, interpolated to 2026 and put in 2026 dollars.
Inflation: CPI-U annual averages (FRED CPIAUCSL); 2026 is the January to November average.
```

### `nuclear_costs_chart.py`

```text
Nuclear against other power sources: full cost per MWh (left) and deaths, greenhouse gas and land per unit (right).

Drawn from nuclear_costs_full.csv and nuclear_costs_physical.csv, both written by nuclear_costs_model.py, whose
docstring holds the method and sources. Left: blue segments are paid by owners and customers, gray segments fall on
everyone else. Right: red marks nuclear. Land for wind counts turbine pads and roads, not the spacing between turbines.
```

## Results

### `nuclear_costs_full.csv`

| label | group | source | low | plant | high | cf | firming | health | ghg_kg | climate | total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Nuclear | existing | nuclear | 26.000 | 31.000 | 36.000 | 0.920 | 0.660 | 4.740 | 5.600 | 1.550 | 37.950 |
| Gas | existing | gas | 32.000 | 42.000 | 51.000 | 0.560 | 2.720 | 4.220 | 439.000 | 121.700 | 170.640 |
| Coal | existing | coal | 34.000 | 51.000 | 69.000 | 0.480 | 4.600 | 61.400 | 970.000 | 268.900 | 385.900 |
| Wind | existing | wind | 5.000 | 10.000 | 15.000 | 0.420 | 17.710 | 0.000 | 11.000 | 3.050 | 30.750 |
| Solar | existing | solar | 3.000 | 9.000 | 15.000 | 0.250 | 30.500 | 0.000 | 52.000 | 14.420 | 53.910 |
| Wind | new | wind | 37.000 | 68.000 | 99.000 | 0.420 | 17.710 | 0.000 | 11.000 | 3.050 | 88.750 |
| Solar | new | solar | 40.000 | 69.000 | 98.000 | 0.250 | 30.500 | 0.000 | 52.000 | 14.420 | 113.910 |
| Nuclear, China cost | new | nuclear | 74.270 | 74.270 | 74.270 | 0.750 | 0.800 | 4.740 | 5.600 | 1.550 | 81.370 |
| Nuclear, US repeat builds | new | nuclear | 116.710 | 116.710 | 116.710 | 0.900 | 0.670 | 4.740 | 5.600 | 1.550 | 123.680 |
| Gas | new | gas | 51.000 | 90.000 | 129.000 | 0.600 | 2.560 | 4.220 | 439.000 | 121.700 | 218.480 |
| Nuclear, US as built | new | nuclear | 175.000 | 215.000 | 255.000 | 0.920 | 0.660 | 4.740 | 5.600 | 1.550 | 221.950 |
| Coal | new | coal | 72.000 | 125.000 | 177.000 | 0.750 | 2.940 | 61.400 | 970.000 | 268.900 | 458.250 |

### `nuclear_costs_physical.csv`

| source | deaths_per_twh | ghg_kg_per_mwh | land_ha_per_twh_yr |
|---|---|---|---|
| nuclear | 0.030 | 5.600 | 7.100 |
| wind | 0.035 | 11.000 | 130.000 |
| solar | 0.019 | 52.000 | 2000.000 |
| hydro | 1.300 | 117.000 | 650.000 |
| gas | 2.821 | 439.000 | 410.000 |
| coal | 24.620 | 970.000 | 1000.000 |

## Notes and caveats

# Caveats

- **The climate price drives the fossil totals.** $277 a tonne is EPA's 2023 central value ($212 for 2025, in 2020 dollars), at 2% discounting. The current US administration uses no value. At $60 a tonne, new gas totals $123 per MWh, about level with US repeat-build nuclear and far below US nuclear as built ($221). Nuclear at Vogtle's cost beats new gas only above about $285 a tonne; at the IEA's US cost, above about $58.
- **US nuclear cost rests on one project.** Lazard's $175 to $255 comes from Vogtle units 3 and 4. The IEA's $110 (2024 dollars) assumes repeat builds of a mature design, which the US has not yet done.
- **The China row is not a US option.** It is the cost of Chinese plants in China. The same IEA table puts Chinese wind at $40 and solar at $45. Nuclear's cost of capital in the IEA table is 8-9%, against 4-7% for wind and solar.
- **Plant costs come from two sources.** Lazard and the IEA use different financing, fuel and lifetime assumptions. The IEA puts US gas at $50, wind at $40 and solar at $55, all below Lazard's midpoints.
- **Backup is a marginal cost at today's wind and solar shares.** It prices missing peak capacity only, not long-distance transmission, curtailment or multi-day shortages, and rises with their share of the grid. New nuclear at the IEA's US cost beats wind if wind's firming cost tops about $53 per MWh, and solar above about $40; at Vogtle's cost the figures are about $151 and $139.
- **Capacity factors** are midpoints of Lazard's ranges (IEA's for the two IEA nuclear rows).
- **Coal and gas health costs** are the 2017 US fleet, in 2014 dollars raised only by general inflation. A new coal plant with modern controls would do less harm. Methane leaks beyond those in the UNECE average are not added.
- **The death rates are older and not US-specific.** Coal and gas come from European plants in a 2007 study. Nuclear's 0.03 includes Chernobyl and Fukushima. Hydro is dominated by the 1975 Banqiao dam failure. Nuclear, wind and solar are too close to rank.
- **Nuclear's accident and waste cost** is the midpoint of 1 to 4 euros per MWh. At ten times that, existing US nuclear would still cost less than half as much as existing gas once climate damage is counted.
- **Land** is the median per source. Wind is 130 hectares on pads and roads and 12,000 with the spacing between turbines, which can usually still be farmed. Solar is ground-mounted. Counting the Chernobyl and Fukushima exclusion zones adds 3.9 hectares to nuclear's 7.1.
- **Not priced:** weapons proliferation, fuel-supply security, wildlife, mining pollution, construction delay risk beyond Lazard's financing, and the value of steady output beyond capacity.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nuclear_costs_model.py`

```python
"""Full cost of electricity by source, in 2026 US dollars per MWh, plus deaths, greenhouse gas and land per unit.

Full cost = plant cost + firming + health (air pollution; accidents and waste for nuclear) + climate damage.

Plant cost
  New US plants: midpoint of Lazard LCOE+ v19.0 (July 2026), unsubsidized, 60% debt at 8%, 40% equity at 12%.
  Lazard's nuclear figure rests on Vogtle units 3 and 4, the only recent US build.
  Existing US plants: Lazard marginal cost of fully depreciated plants (fuel and O&M; nuclear includes decommissioning).
  Existing wind and solar: Lazard fixed O&M only, $5-15 and $3-15, since they burn no fuel.
  Nuclear "if US builders get good at it" and "at China's cost": IEA World Energy Outlook 2025, Table B.4a, 2024 LCOE,
  $110 and $70 per MWh in 2024 dollars. IEA's are nth-of-a-kind costs with a standard 8-9% cost of capital.
Firming
  What it costs to buy the peak capacity a plant does not supply:
  (1 - capacity credit) x capacity price x 12 / (8.76 x capacity factor). Capacity credits and prices ($ per kW-month)
  are the grid operators' own, as tabulated by Lazard. Wind and solar: average of six markets. Gas, coal and nuclear:
  average of MISO, PJM and ERCOT credits times the average price. Marginal cost at today's wind and solar shares.
Health
  Coal and gas: Holland, Mansur, Muller & Yates (AP3 model), 2017 US fleet. Their damages by fuel include CO2, so CO2
  (EIA tonnes x their carbon price, $35.36 in 2010 growing 3% a year) is subtracted, leaving local air pollution.
  Nuclear: accident and waste cost of 1-4 euros per MWh (D'haeseleer 2013, quoted in Jarvis, Deschenes & Jha), midpoint.
  Wind and solar: set to zero (small, not in these sources).
Climate
  Lifecycle greenhouse gas per MWh (UNECE 2021 via Our World in Data) x EPA's 2023 central social cost of carbon,
  $212 a tonne for 2025 and $230 for 2030 in 2020 dollars, interpolated to 2026 and put in 2026 dollars.
Inflation: CPI-U annual averages (FRED CPIAUCSL); 2026 is the January to November average.
"""
from pathlib import Path

import pandas as pd

HERE = Path(__file__).resolve().parent
RAW = HERE.parent / "us_public_data/power_externalities"
CPI = {2013: 232.952, 2014: 236.715, 2020: 258.856, 2024: 313.698,
       2026: sum([326.588, 327.460, 330.293, 332.407, 333.979, 332.568, 332.813, 334.131, 336.298, 337.476, 337.196]) / 11}


def to26(x, year):
    return x * CPI[2026] / CPI[year]


SCC = to26(212 + (230 - 212) / 5, 2020)
ghg = pd.read_csv(RAW / "impacts-of-energy-sources.csv").set_index("Entity")["Greenhouse gas emissions"]
GHG = dict(nuclear=ghg["Nuclear"], wind=ghg["Onshore wind"], solar=ghg["Solar PV, silicon (on-ground)"],
           hydro=ghg["Hydropower"], gas=ghg["Gas"], coal=ghg["Coal"])

# firming: MISO, CAISO, SPP, PJM, ERCOT, NYISO
price = [6.49, 7.34, 7.13, 5.50, 11.67, 5.80]
credit6 = dict(solar=[.39, .14, .51, .12, .17, .12], wind=[.26, .27, .20, .38, .24, .17])
credit3 = dict(gas=[.87, .78, .89], coal=[.79, .83, .72], nuclear=[.89, .95, .98])
gap = {k: sum((1 - c) * p for c, p in zip(v, price)) / 6 for k, v in credit6.items()}
gap |= {k: (1 - sum(v) / 3) * sum(price) / 6 for k, v in credit3.items()}


def firming(src, cf):
    return gap[src] * 12 / (8.76 * cf)


scc17 = 35.36 * 1.03 ** 7
air = {"coal": (105.0 - 1.207022 * scc17) / 1.2024, "gas": (25.9 - .505566 * scc17) / 1.3045}  # 2014$ per MWh
HEALTH = {k: to26(v, 2014) for k, v in air.items()} | {"nuclear": to26(2.5 * 1.328, 2013), "wind": 0, "solar": 0}

rows = [  # label, group, source, low, mid, high, capacity factor
    ("Nuclear", "existing", "nuclear", 26, 31, 36, .915), ("Gas", "existing", "gas", 32, 42, 51, .565),
    ("Coal", "existing", "coal", 34, 51, 69, .48),
    ("Wind", "existing", "wind", 5, 10, 15, .425), ("Solar", "existing", "solar", 3, 9, 15, .25),
    ("Wind", "new", "wind", 37, 68, 99, .425), ("Solar", "new", "solar", 40, 69, 98, .25),
    ("Nuclear, China cost", "new", "nuclear", *[to26(70, 2024)] * 3, .75),
    ("Nuclear, US repeat builds", "new", "nuclear", *[to26(110, 2024)] * 3, .90),
    ("Gas", "new", "gas", 51, 90, 129, .60), ("Nuclear, US as built", "new", "nuclear", 175, 215, 255, .915),
    ("Coal", "new", "coal", 72, 125, 177, .75)]
d = pd.DataFrame(rows, columns="label group source low plant high cf".split())
d["firming"] = [firming(s, c) for s, c in zip(d.source, d.cf)]
d["health"] = d.source.map(HEALTH)
d["ghg_kg"] = d.source.map(GHG)
d["climate"] = d.ghg_kg / 1000 * SCC
d["total"] = d[["plant", "firming", "health", "climate"]].sum(axis=1)
d.round(2).to_csv(HERE / "nuclear_costs_full.csv", index=False)

deaths = pd.read_csv(RAW / "death-rates-from-energy-production-per-twh.csv").set_index("Entity").iloc[:, -1]
LAND = dict(nuclear=7.1, wind=130, solar=2000, hydro=650, gas=410, coal=1000)  # Lovering et al. 2022, medians
p = pd.DataFrame({"deaths_per_twh": {k: deaths[n] for k, n in dict(nuclear="Nuclear", wind="Wind", solar="Solar",
                  hydro="Hydropower", gas="Gas", coal="Coal").items()}, "ghg_kg_per_mwh": GHG, "land_ha_per_twh_yr": LAND})
p.rename_axis("source").to_csv(HERE / "nuclear_costs_physical.csv")

if __name__ == "__main__":
    print(d.round(1).to_string(), "\n", p, f"\nSCC ${SCC:.0f}")
    n = d[d.group == "new"].set_index("label")
    base = n.total - n.climate
    for k in ("Nuclear, US as built", "Nuclear, US repeat builds"):
        for o in ("Gas", "Coal"):
            be = (base[k] - base[o]) / (n.ghg_kg[o] - n.ghg_kg[k]) * 1000
            print(f"{k} beats new {o} above ${be:.0f}/t CO2")
        for o in ("Wind", "Solar"):
            print(f"{k} beats {o} if firming tops ${n.firming[o] + n.total[k] - n.total[o]:.0f}/MWh (now {n.firming[o]:.0f})")
    print("totals with climate at $60/t:\n", (base + n.ghg_kg * .06).round(0).to_string())
    for lo, lab in ((to26(130 + 2, 2020), "2.5% discounting"), (to26(360 + 4, 2020), "1.5%")):
        print(lab, f"${lo:.0f}/t", (base + n.ghg_kg * lo / 1000).round(0).to_dict())
```

### `nuclear_costs_chart.py`

```python
"""Nuclear against other power sources: full cost per MWh (left) and deaths, greenhouse gas and land per unit (right).

Drawn from nuclear_costs_full.csv and nuclear_costs_physical.csv, both written by nuclear_costs_model.py, whose
docstring holds the method and sources. Left: blue segments are paid by owners and customers, gray segments fall on
everyone else. Right: red marks nuclear. Land for wind counts turbine pads and roads, not the spacing between turbines.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

pb.apply()
plt.rcParams["text.parse_math"] = False  # dollar signs are dollars
HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
d = pd.read_csv(HERE / "nuclear_costs_full.csv")
p = pd.read_csv(HERE / "nuclear_costs_physical.csv").set_index("source")
PARTS = [("plant", pb.NAVY, "Plant", .062), ("firming", pb.NAVY_RAMP[0], "Backup capacity", .122),
         ("health", pb.GRAYS[1], "Health, accidents, waste", .172), ("climate", pb.MUTE, "Climate damage ($277 a tonne)", .2)]

fig = plt.figure(figsize=(16, 11), dpi=170)
fig.text(.03, .95, "Nuclear beats fossil fuels on health, climate and land. Building it in the US is the costly part",
         fontsize=23, fontweight=700)
fig.text(.03, .917, "Cost per megawatt-hour including damage to others, 2026 dollars, and physical harm per unit of electricity",
         fontsize=14, color=pb.INK2)

a = fig.add_axes([.17, .15, .435, .66])
y, ys = 0, []
for g, head in (("existing", "ALREADY BUILT: cost to keep running"), ("new", "NEW PLANT: cost to build and run")):
    a.text(-116, y - .05, head, fontsize=11.5, fontweight=700, color=pb.INK2, va="center",
           bbox=dict(fc=pb.SURFACE, ec="none", pad=2), zorder=5)
    y += .85
    for r in d[d.group == g].sort_values("total").itertuples():
        x = 0
        for c, col, *_ in PARTS:
            v = getattr(r, c)
            a.barh(y, v, left=x, height=.66, color=col, edgecolor=pb.SURFACE, lw=.8, zorder=3)
            x += v
        a.text(-6, y, r.label, ha="right", va="center", fontsize=12.5, fontweight=700 if r.source == "nuclear" else 400)
        a.text(x + 6, y, f"${r.total:.0f}", va="center", fontsize=12.5, fontweight=700)
        y += 1
    y += .35
a.set_ylim(y - .6, -.5)
a.set_xlim(0, 490)
a.set_yticks([])
a.set_xticks(range(0, 500, 100), [f"${v}" for v in range(0, 500, 100)], fontsize=11)
a.grid(axis="y", visible=False)
a.grid(axis="x", visible=True)
fig.text(.03, .872, "A  Full cost per megawatt-hour", fontsize=15, fontweight=700)
x = .03
for _, col, lab, w in PARTS:
    fig.patches.append(plt.Rectangle((x, .8385), .011, .013, transform=fig.transFigure, fc=col, ec="none"))
    fig.text(x + .016, .845, lab, fontsize=12, color=pb.INK2, va="center")
    x += w

names = dict(nuclear="Nuclear", wind="Wind", solar="Solar", hydro="Hydro", gas="Gas", coal="Coal")
panels = [("deaths_per_twh", "B  Deaths per terawatt-hour", "Accidents and air pollution, incl. Chernobyl and Fukushima"),
          ("ghg_kg_per_mwh", "C  Greenhouse gas, kg per megawatt-hour", "Whole life cycle, mining to demolition"),
          ("land_ha_per_twh_yr", "D  Land, hectares per terawatt-hour a year", "Including fuel mining. Wind: pads and roads only")]
for i, (c, t, sub) in enumerate(panels):
    b = fig.add_axes([.705, .648 - i * .25, .235, .175])
    for j, (k, v) in enumerate(p[c].items()):
        b.barh(j, v, height=.66, color=pb.RED if k == "nuclear" else pb.GRAYS[0], zorder=3)
        s = f"{v:,.2f}" if v < 1 else f"{v:,.1f}" if v < 10 else f"{v:,.0f}"
        if c.startswith("land") and k == "wind":
            s += "  (12,000 with spacing)"
        b.text(v + p[c].max() * .02, j, s, va="center", fontsize=11.5, fontweight=700)
    b.set_yticks(range(6), [names[k] for k in p.index], fontsize=12)
    b.get_yticklabels()[0].set(fontweight=700, color=pb.INK)
    b.set_ylim(5.5, -.5)
    b.set_xlim(0, p[c].max() * 1.12)
    b.set_xticks([])
    b.grid(False)
    fig.text(.645, .872 - i * .25, t, fontsize=15, fontweight=700)
    fig.text(.645, .849 - i * .25, sub, fontsize=11.5, color=pb.INK2)

fig.text(.03, .018,
         "Nuclear, US as built = Vogtle 3 and 4. US repeat builds = IEA estimate for a mature design. China cost = IEA, for plants built in China; wind and solar are cheaper there too.\n"
         "Plant costs are midpoints, without subsidies; Lazard’s ranges are wide (new gas $51–129, wind $37–99, solar $40–98, US nuclear $175–255). Backup is priced at today’s wind and solar\n"
         "shares and rises as they grow. At $60 a tonne of CO₂ instead of $277, new gas totals $123, level with US repeat builds. Coal’s health cost is the 2017 US fleet; new plants are cleaner.\n"
         "Sources: Lazard LCOE+ 2026; IEA World Energy Outlook 2025; Holland et al. 2020; EPA 2023; D’haeseleer 2013; UNECE 2021; Markandya & Wilkinson 2007 and Sovacool et al. 2016 via\n"
         "Our World in Data; Lovering et al. 2022.", fontsize=10, color=pb.MUTED, linespacing=1.45, va="bottom")

raw, wm = OUT / "Unwatermarked graphs/nuclear_costs.png", OUT / "nuclear_costs_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
