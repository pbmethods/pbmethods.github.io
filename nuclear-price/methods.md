# What nuclear electricity costs next to other sources, and at earlier build costs

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/nuclear-price/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `nuclear_price_model.py`

```text
What electricity costs to produce from nuclear and other plants, in 2026 dollars per MWh, and what new US nuclear power
would cost if reactors were still built at the prices of earlier decades or of South Korea. No externalities are counted.

Today (panel A)
  The price each plant must charge to cover its costs: Lazard LCOE+ v19.0 (July 2026), US, before subsidies, midpoint and
  range. Built plants show running costs only (fuel, staff, upkeep); wind and solar are Lazard's fixed O&M.
Other build costs (panel B)
  price = overnight cost x interest during construction x capital charge + running cost
  Overnight costs, in 2010 dollars per kW, are from Lovering, Yip & Nordhaus (2016): US reactors begun 1964-67, $1,000-1,500;
  begun 1967-72 and finished before the 1979 Three Mile Island accident, $600 rising to $2,500; begun 1968-78 and finished
  after it, $3,000-6,000 (38 of the 51; the full range is $1,800-11,000). South Korea's four APR-1400 units begun 2008-13,
  $1,762-2,061 (same data, as tabulated by Pielke). Midpoints are midpoints of these ranges, not averages of plants.
  Raised to 2026 dollars with CPI-U (2010 = 218.056).
  Interest: Lazard's 7.7% cost of capital over half the construction time. Construction times are assumptions: 6 years for
  plants finished before 1979, 13 after (the paper gives a 2.2-fold rise), 6.3 for South Korea (72-79 months).
  Capital charge and running cost ($30) are those implied by Lazard's own nuclear case, so every row has modern financing,
  a 91.5% capacity factor and today's operating costs. Only the build cost and build time change.
  Check: Vogtle's overnight cost, about $10,800 per kW in 2023 dollars over 7 years (Lazard's figure), goes through the same
  formula and should land near Lazard's $215.
```

### `nuclear_price_chart.py`

```text
Electricity cost by source in the US today (A), and new US nuclear power at the build costs of other times and places (B).

Drawn from nuclear_price.csv, written by nuclear_price_model.py, whose docstring holds the method and sources.
Bars are midpoints, thin lines are ranges. Red marks nuclear in A and the last US build in B.
```

## Results

### `nuclear_price.csv`

| label | group | low | mid | high |
|---|---|---|---|---|
| Solar | built | 3.000 | 9.000 | 15.000 |
| Wind | built | 5.000 | 10.000 | 15.000 |
| Nuclear | built | 26.000 | 31.000 | 36.000 |
| Gas | built | 32.000 | 42.000 | 51.000 |
| Coal | built | 34.000 | 51.000 | 69.000 |
| Wind | new | 37.000 | 68.000 | 99.000 |
| Solar | new | 40.000 | 69.000 | 98.000 |
| Gas | new | 51.000 | 90.000 | 129.000 |
| Wind + battery | new | 49.000 | 95.000 | 140.000 |
| Solar + battery | new | 61.000 | 109.000 | 156.000 |
| Coal | new | 72.000 | 125.000 | 177.000 |
| Nuclear | new | 175.000 | 215.000 | 255.000 |
| US, begun 1964–67 | era | 53.600 | 59.500 | 65.400 |
| US, begun 1967–72 | era | 44.200 | 66.600 | 89.000 |
| South Korea, begun 2008–13 | era | 72.100 | 75.700 | 79.200 |
| US, finished after 1979 | era | 121.900 | 167.800 | 213.700 |
| US, Vogtle (2023–24) | era | 175.000 | 215.000 | 255.000 |

## Notes and caveats

# Caveats

- **This is production cost, not the price on a bill.** It is what each plant must earn to cover its costs. Grid costs, market prices and subsidies are left out.
- **Backup is not included.** Wind and solar look cheaper here than they are to a grid that needs power at night or in calm weather. The battery rows add four hours of storage, not firm power.
- **New US nuclear rests on one project,** Vogtle units 3 and 4. Lazard's range is $175 to $255.
- **Panel B is a what-if.** It puts old or foreign build costs into today's financing, running costs and 91.5% capacity factor. Reactors of the 1970s ran far less of the time than that.
- **1960s costs may be too low.** Reactors begun in 1964-67 were mostly sold at fixed prices, and vendors may have taken losses.
- **Overnight costs are disputed.** Koomey and co-authors object that the Lovering data leave out interest. Interest is added here, but the construction times used (6, 13 and 6.3 years) are assumptions. Building in 10 or 16 years instead of 13 moves the "finished after 1979" figure from $168 to $153 or $184.
- **Midpoints are of ranges, not averages of reactors.** Ten of the 51 reactors finished after 1979 cost more than the range shown, up to nearly twice its top.
- **Regulation is only part of the rise.** Eash-Gates and co-authors attribute at least 30% of the 1976-87 increase to safety rules. That share is quoted from the Institute for Progress; the paper itself could not be opened. Applying it to the whole rise since the 1960s is an extrapolation. An older study cited there (1980) puts the effect higher, at a 176% cost increase between the late 1960s and mid-1970s. MIT's summary calls safety rules one of numerous factors.
- **South Korea's costs** come from lower wages, one standard design and repeat building as well as steadier regulation, and were converted at 2010 exchange rates.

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

### `nuclear_price_model.py`

```python
"""What electricity costs to produce from nuclear and other plants, in 2026 dollars per MWh, and what new US nuclear power
would cost if reactors were still built at the prices of earlier decades or of South Korea. No externalities are counted.

Today (panel A)
  The price each plant must charge to cover its costs: Lazard LCOE+ v19.0 (July 2026), US, before subsidies, midpoint and
  range. Built plants show running costs only (fuel, staff, upkeep); wind and solar are Lazard's fixed O&M.
Other build costs (panel B)
  price = overnight cost x interest during construction x capital charge + running cost
  Overnight costs, in 2010 dollars per kW, are from Lovering, Yip & Nordhaus (2016): US reactors begun 1964-67, $1,000-1,500;
  begun 1967-72 and finished before the 1979 Three Mile Island accident, $600 rising to $2,500; begun 1968-78 and finished
  after it, $3,000-6,000 (38 of the 51; the full range is $1,800-11,000). South Korea's four APR-1400 units begun 2008-13,
  $1,762-2,061 (same data, as tabulated by Pielke). Midpoints are midpoints of these ranges, not averages of plants.
  Raised to 2026 dollars with CPI-U (2010 = 218.056).
  Interest: Lazard's 7.7% cost of capital over half the construction time. Construction times are assumptions: 6 years for
  plants finished before 1979, 13 after (the paper gives a 2.2-fold rise), 6.3 for South Korea (72-79 months).
  Capital charge and running cost ($30) are those implied by Lazard's own nuclear case, so every row has modern financing,
  a 91.5% capacity factor and today's operating costs. Only the build cost and build time change.
  Check: Vogtle's overnight cost, about $10,800 per kW in 2023 dollars over 7 years (Lazard's figure), goes through the same
  formula and should land near Lazard's $215.
"""
import sys
from pathlib import Path

import pandas as pd

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE.parent / "nuclear_costs"))
from nuclear_costs_model import CPI  # noqa: E402

c10, c23 = CPI[2026] / 218.056, CPI[2026] / 304.703
CHARGE = ((147 + 223) / 2) / ((12300 + 17570) / 2)  # $/MWh per $/kW, all-in
RUN = 215 - (147 + 223) / 2


def price(occ, years, infl=c10):
    return occ * infl * 1.077 ** (years / 2) * CHARGE + RUN


A = [("Solar", "built", 3, 9, 15), ("Wind", "built", 5, 10, 15), ("Nuclear", "built", 26, 31, 36), ("Gas", "built", 32, 42, 51),
     ("Coal", "built", 34, 51, 69),
     ("Wind", "new", 37, 68, 99), ("Solar", "new", 40, 69, 98), ("Gas", "new", 51, 90, 129), ("Wind + battery", "new", 49, 95, 140),
     ("Solar + battery", "new", 61, 109, 156), ("Coal", "new", 72, 125, 177), ("Nuclear", "new", 175, 215, 255)]
ERA = [("US, begun 1964–67", 1000, 1500, 6), ("US, begun 1967–72", 600, 2500, 6), ("South Korea, begun 2008–13", 1762, 2061, 6.3),
       ("US, finished after 1979", 3000, 6000, 13)]
B = [(n, "era", price(lo, t), price((lo + hi) / 2, t), price(hi, t)) for n, lo, hi, t in ERA]
B.append(("US, Vogtle (2023–24)", "era", 175, 215, 255))
d = pd.DataFrame(A + B, columns="label group low mid high".split())
d.round(1).to_csv(HERE / "nuclear_price.csv", index=False)

if __name__ == "__main__":
    print(d.round(0).to_string())
    print(f"check: Vogtle through the formula ${price(10800, 7, c23):.0f} vs Lazard $215")
    old, now = B[0][3], 215
    for k, v in (("gas", 90), ("wind", 68), ("solar + battery", 109)):
        print(f"share of the rise since 1964-67 to undo to match new {k}: {(now - v) / (now - old):.0%}")
    print(f"undo 30% of it: ${now - .3 * (now - old):.0f}")
    print("1964-67 at 4 and 8 years:", [round(price(1250, t)) for t in (4, 8)],
          "post-1979 at 10 and 16:", [round(price(4500, t)) for t in (10, 16)])
```

### `nuclear_price_chart.py`

```python
"""Electricity cost by source in the US today (A), and new US nuclear power at the build costs of other times and places (B).

Drawn from nuclear_price.csv, written by nuclear_price_model.py, whose docstring holds the method and sources.
Bars are midpoints, thin lines are ranges. Red marks nuclear in A and the last US build in B.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

pb.apply()
plt.rcParams["text.parse_math"] = False
HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
d = pd.read_csv(HERE / "nuclear_price.csv")

fig = plt.figure(figsize=(16, 9.6), dpi=170)
fig.text(.03, .94, "Nuclear power is cheap once built. At 1960s build costs, new reactors would still undercut gas",
         fontsize=23, fontweight=700)
fig.text(.03, .903, "Cost of producing electricity, dollars per megawatt-hour, 2026 dollars, no subsidies. Pollution and climate not counted",
         fontsize=14, color=pb.INK2)


def bars(ax, rows, y, red, inside=False):
    for r in rows.itertuples():
        hot = r.label == red
        ax.barh(y, r.mid, height=.62, color=pb.RED if hot else pb.GRAYS[1 if inside else 0], zorder=3)
        ax.plot([r.low, r.high], [y, y], color=pb.INK, lw=1.4, zorder=4)
        if inside:
            ax.text(5, y, f"${r.mid:.0f}", va="center", fontsize=13, fontweight=700, color="white", zorder=7)
        else:
            ax.text(max(r.high, r.mid) + 5, y, f"${r.mid:.0f}", va="center", fontsize=12.5, fontweight=700,
                    bbox=dict(fc=pb.SURFACE, ec="none", pad=1), zorder=5)
        ax.text(-5, y, r.label, ha="right", va="center", fontsize=12.5, fontweight=700 if hot else 400)
        y += 1
    return y


a = fig.add_axes([.145, .15, .345, .645])
y = 0
for g, head in (("built", "ALREADY BUILT: cost to keep running"), ("new", "NEW PLANT: cost to build and run")):
    a.text(-95, y, head, fontsize=11.5, fontweight=700, color=pb.INK2, va="center", bbox=dict(fc=pb.SURFACE, ec="none", pad=2), zorder=5)
    y = bars(a, d[d.group == g].sort_values("mid", kind="stable"), y + .9, "Nuclear") + .3
a.set_ylim(y - .6, -.5)

b = fig.add_axes([.71, .36, .25, .405])
e = bars(b, d[d.group == "era"], 0, "US, Vogtle (2023–24)", inside=True)
b.set_ylim(e - .4, -.6)
gas = d[(d.group == "new") & (d.label == "Gas")].mid.iloc[0]
wind = d[(d.group == "new") & (d.label == "Wind")].mid.iloc[0]
for v, t, ha, dx in ((gas, f"New gas ${gas:.0f}", "left", 2), (wind, f"New wind ${wind:.0f}", "right", -2)):
    b.axvline(v, color=pb.NAVY, lw=1.8, ls=(0, (4, 2)), zorder=6)
    b.text(v + dx, -.72, t, ha=ha, va="bottom", fontsize=11.5, fontweight=700)
for ax in (a, b):
    ax.set_xlim(0, 285)
    ax.set_yticks([])
    ax.set_xticks([0, 100, 200], ["$0", "$100", "$200"], fontsize=11)
    ax.grid(axis="y", visible=False)
    ax.grid(axis="x", visible=True)
fig.text(.03, .85, "A  US electricity today, by source", fontsize=15, fontweight=700)
fig.text(.03, .822, "Bars are midpoints, black lines show the range", fontsize=12, color=pb.INK2)
fig.text(.535, .85, "B  A new US reactor at other build costs", fontsize=15, fontweight=700)
fig.text(.535, .822, "Same financing and running costs as today; only construction cost and time change", fontsize=12, color=pb.INK2)

fig.text(.535, .29, "How much of the rise is regulation?", fontsize=13.5, fontweight=700)
fig.text(.535, .272,
         "At least 30% of the 1976–87 rise in build costs, by one MIT-led estimate; other\n"
         "causes include more engineering and supervision labor. Matching new gas means\n"
         "undoing about 80% of the rise since the 1960s. Undoing 30% gets to about $168.",
         fontsize=12, color=pb.INK2, va="top", linespacing=1.45)

fig.text(.03, .018,
         "Build costs in B come from Lovering et al. 2016, whose critics note they leave out interest; interest is added here, assuming 6 years to build before 1979 and 13 after. 1960s reactors were sold at fixed\n"
         "prices that may have understated their cost. “Finished after 1979” shows the middle 38 of 51 reactors. South Korean wages are lower than US ones. Backup for wind and solar is not included.\n"
         "Sources: Lazard LCOE+ 2026; Lovering, Yip & Nordhaus 2016; Pielke 2026 (South Korea, Vogtle); Eash-Gates et al. 2020, as cited by the Institute for Progress; BLS consumer prices.",
         fontsize=10, color=pb.MUTED, linespacing=1.45, va="bottom")
raw, wm = OUT / "Unwatermarked graphs/nuclear_price.png", OUT / "nuclear_price_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
