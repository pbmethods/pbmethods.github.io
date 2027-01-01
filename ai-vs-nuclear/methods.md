# Nuclear power against AI: yearly benefits, harms, growth and total value

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/ai-vs-nuclear/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `ai_vs_nuclear_model.py`

```text
Yearly benefits and harms of nuclear power and AI on one dollar scale, plus what markets and builders say each is worth.

Nuclear power, world, 2025 output of 2,812 TWh (Our World in Data energy dataset)
  Electricity: output x average cost of power in the US, EU, China and India (IEA World Energy Outlook 2025, Table B.4a,
  2024 dollars), weighted by nuclear output. The IEA average includes grids, so this leans high.
  Harm avoided: if the same power came from today's world mix of coal (60%) and gas (40%). Greenhouse gas avoided x $277 a
  tonne (EPA 2023 central value), or $60 at the low end, plus US air-pollution damage per MWh. Inputs are those of the
  nuclear-costs methods page.
  Accidents and waste: 1 to 4 euros per MWh (D'haeseleer 2013). High end: Belarus's own 30-year Chernobyl loss figure
  ($235 billion, quoted by the IAEA's Chernobyl Forum) plus $750 billion for Fukushima (top of the range in Jarvis et al.),
  spread over all 108,600 TWh generated since 1965.
AI
  Revenue: OpenAI plus Anthropic annualized run rate, October 2026, $131 billion (Epoch AI). Other firms are left out.
  Consumer benefit: US adults' surplus from generative AI above what they pay, $172 billion a year (Brynjolfsson, Collis and
  co-authors, Stanford, April 2026), from a survey of what people would need to be paid to give it up. US only.
  Trend: Epoch AI's range for the two labs by December 2027, $500 billion to $1 trillion, $700 billion in the
  middle. Will MacAskill gives $1 trillion
  on some date in 2027 a 25% chance.
  Harm: FBI Internet Crime Complaint Center, 2025 reported US losses: $0.893 billion in complaints mentioning AI and $20.9
  billion for all internet crime. Reported losses only.
  10x world GDP: nine times the IMF's 2026 world GDP of $128 trillion, added each year. An aspiration, not a forecast.
Benefit to harm
  Nuclear: 72 is the central case; 19 is the low climate price against the high accident cost. AI: $303 billion of measured
  benefit against all US internet crime (15) or only crime reported as AI-linked (340). Scopes differ, so these are rough.
Values of the whole enterprise
  Market value: Anthropic $2.05 trillion (29 December 2026 close), OpenAI $0.852 trillion (March 2026 round).
  Nuclear: cost to rebuild the world's 420 GW of reactors at $2,800 per kW (China) or $5,000 (US estimate), both IEA, or
  $14,935 (midpoint of Lazard's Vogtle range).
```

### `ai_vs_nuclear_chart.py`

```text
Nuclear power against AI: yearly benefits and harms on a log scale (A), revenue growth (B) and total value (C).

Drawn from ai_vs_nuclear.csv, written by ai_vs_nuclear_model.py, whose docstring holds the method and sources.
Navy is benefit, red is harm. Filled marks are estimates for today; hollow marks are forecasts or aspirations.
```

## Results

### `ai_vs_nuclear.csv`

| item | side | subject | kind | low_bn | mid_bn | high_bn |
|---|---|---|---|---|---|---|
| nuc_power | benefit | nuclear | measured | 261.080 | 261.080 | 261.080 |
| nuc_avoided | benefit | nuclear | measured | 235.700 | 695.640 | 695.640 |
| nuc_harm | harm | nuclear | measured | 5.330 | 13.340 | 25.510 |
| ai_revenue | benefit | ai | measured | 131 | 131 | 131 |
| ai_surplus | benefit | ai | measured | 172.300 | 172.300 | 172.300 |
| ai_harm | harm | ai | measured | 0.890 | 0.890 | 20.880 |
| ai_2027 | benefit | ai | forecast | 500 | 700 | 1000 |
| ai_10x | benefit | ai | aspiration | 1152033.980 | 1152033.980 | 1152033.980 |
| Anthropic + OpenAI | value | ai | stock | 2902 | 2902 | 2902 |
| China | value | nuclear | stock | 1248 | 1248 | 1248 |
| US estimate | value | nuclear | stock | 2228 | 2228 | 2228 |
| Vogtle | value | nuclear | stock | 6273 | 6273 | 6273 |

## Notes and caveats

# Caveats

- **AI's benefit is undercounted.** Revenue covers OpenAI and Anthropic only, not Google, Meta, Chinese labs or chipmakers. Consumer value covers US adults only. Gains to businesses beyond what they pay are left out. A full count could already pass nuclear's.
- **Nuclear's lead depends partly on the carbon price.** With CO2 at $277 a tonne nuclear totals about $0.95 trillion a year; at $60, about $0.5 trillion; with climate left out, about $0.37 trillion, against $0.30 trillion measured for AI.
- **Nuclear's avoided harm is a what-if.** It assumes today's coal and gas mix would replace all nuclear output. A mix with more wind and solar would shrink it. Air-pollution damage uses US 2017 rates, which are below those in countries with dirtier plants.
- **The electricity figure leans high,** because the IEA's average cost of power includes grids.
- **AI harm is only what victims reported to the FBI.** $0.9 billion is complaints mentioning AI in 2025, before the strongest hacking models; $20.9 billion is all US internet crime, most of it unrelated to AI. Widely repeated global figures near $10 trillion were left out because no published method for them was found.
- **Tail risks are not priced for either side.** Nuclear weapons spread and catastrophic AI misuse or loss of control could outweigh everything on the chart. Nothing here shows that hacking is AI's main downside.
- **Forecasts:** $500 billion to $1 trillion is Epoch AI's range if recent growth continues, and Epoch says it is not a floor. MacAskill gives $1 trillion in 2027 a 25% chance. The "10x GDP" marker has no data behind it.
- **Run rates are not booked revenue,** and the two labs count sales through cloud partners differently. OpenAI's figure is a press report.
- **Share value and rebuild cost are different things.** One is a bet on future profit, the other a construction bill. OpenAI's $852 billion is its March 2026 round; later talks were at $1.25 trillion or more. Anthropic's value moves daily.
- **The chart does not test whether regulation held nuclear back.**
- **Conflict of interest:** the analysis was done with Claude, a model made by Anthropic, one of the two companies shown.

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

### `ai_vs_nuclear_model.py`

```python
"""Yearly benefits and harms of nuclear power and AI on one dollar scale, plus what markets and builders say each is worth.

Nuclear power, world, 2025 output of 2,812 TWh (Our World in Data energy dataset)
  Electricity: output x average cost of power in the US, EU, China and India (IEA World Energy Outlook 2025, Table B.4a,
  2024 dollars), weighted by nuclear output. The IEA average includes grids, so this leans high.
  Harm avoided: if the same power came from today's world mix of coal (60%) and gas (40%). Greenhouse gas avoided x $277 a
  tonne (EPA 2023 central value), or $60 at the low end, plus US air-pollution damage per MWh. Inputs are those of the
  nuclear-costs methods page.
  Accidents and waste: 1 to 4 euros per MWh (D'haeseleer 2013). High end: Belarus's own 30-year Chernobyl loss figure
  ($235 billion, quoted by the IAEA's Chernobyl Forum) plus $750 billion for Fukushima (top of the range in Jarvis et al.),
  spread over all 108,600 TWh generated since 1965.
AI
  Revenue: OpenAI plus Anthropic annualized run rate, October 2026, $131 billion (Epoch AI). Other firms are left out.
  Consumer benefit: US adults' surplus from generative AI above what they pay, $172 billion a year (Brynjolfsson, Collis and
  co-authors, Stanford, April 2026), from a survey of what people would need to be paid to give it up. US only.
  Trend: Epoch AI's range for the two labs by December 2027, $500 billion to $1 trillion, $700 billion in the
  middle. Will MacAskill gives $1 trillion
  on some date in 2027 a 25% chance.
  Harm: FBI Internet Crime Complaint Center, 2025 reported US losses: $0.893 billion in complaints mentioning AI and $20.9
  billion for all internet crime. Reported losses only.
  10x world GDP: nine times the IMF's 2026 world GDP of $128 trillion, added each year. An aspiration, not a forecast.
Benefit to harm
  Nuclear: 72 is the central case; 19 is the low climate price against the high accident cost. AI: $303 billion of measured
  benefit against all US internet crime (15) or only crime reported as AI-linked (340). Scopes differ, so these are rough.
Values of the whole enterprise
  Market value: Anthropic $2.05 trillion (29 December 2026 close), OpenAI $0.852 trillion (March 2026 round).
  Nuclear: cost to rebuild the world's 420 GW of reactors at $2,800 per kW (China) or $5,000 (US estimate), both IEA, or
  $14,935 (midpoint of Lazard's Vogtle range).
"""
import csv
import sys
from pathlib import Path

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE.parent / "nuclear_costs"))
from nuclear_costs_model import GHG, HEALTH, SCC, deaths, to26  # noqa: E402

E = HERE.parent / "us_public_data/co2_emissions/raw/owid-energy-data.csv"
world, region, cum = {}, {}, 0
for r in csv.DictReader(open(E)):
    if r["country"] == "World":
        cum += float(r["nuclear_electricity"] or 0)
    if r["year"] == "2025":
        if r["country"] == "World":
            world = {k: float(r[f"{k}_electricity"]) for k in ("nuclear", "coal", "gas")}
        region[r["country"]] = float(r["nuclear_electricity"] or 0)
twh = world["nuclear"]
price = {"United States": 65, "European Union (27)": 125, "China": 75, "India": 75}
avg = to26(sum(region[c] * p for c, p in price.items()) / sum(region[c] for c in price), 2024)
wc = world["coal"] / (world["coal"] + world["gas"])
mix = lambda a, b: wc * a + (1 - wc) * b  # noqa: E731
B = twh / 1000  # $/MWh -> $bn
co2 = mix(GHG["coal"], GHG["gas"]) - GHG["nuclear"]
health = mix(HEALTH["coal"], HEALTH["gas"])
waste = [to26(e * 1.328, 2013) * B for e in (1, 2.5, 4)]
hist = (235 + 750) / cum * 1000 * B
GDP = 128003.776

rows = [  # key, side, subject, kind, low, mid, high ($bn a year)
    ("nuc_power", "benefit", "nuclear", "measured", avg * B, avg * B, avg * B),
    ("nuc_avoided", "benefit", "nuclear", "measured", (health + co2 * .060) * B, (health + co2 / 1000 * SCC) * B, (health + co2 / 1000 * SCC) * B),
    ("nuc_harm", "harm", "nuclear", "measured", waste[0], waste[1], max(waste[2], hist)),
    ("ai_revenue", "benefit", "ai", "measured", 131, 131, 131),
    ("ai_surplus", "benefit", "ai", "measured", 172.3, 172.3, 172.3),
    ("ai_harm", "harm", "ai", "measured", .893, .893, 20.877),
    ("ai_2027", "benefit", "ai", "forecast", 500, 700, 1000),
    ("ai_10x", "benefit", "ai", "aspiration", 9 * GDP, 9 * GDP, 9 * GDP)]
stock = [("Anthropic + OpenAI", 2050 + 852)] + [(n, 420e6 * c / 1e9) for n, c in
         (("China", to26(2800, 2024)), ("US estimate", to26(5000, 2024)), ("Vogtle", 14935))]
with open(HERE / "ai_vs_nuclear.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow("item side subject kind low_bn mid_bn high_bn".split())
    w.writerows([*r[:4], *(round(v, 2) for v in r[4:])] for r in rows)
    w.writerows((n, "value", "ai" if "Anth" in n else "nuclear", "stock", *[round(v)] * 3) for n, v in stock)

if __name__ == "__main__":
    print(open(HERE / "ai_vs_nuclear.csv").read())
    n, a, d = [dict((r[0], r[5]) for r in rows)[k] for k in ("nuc_power", "nuc_avoided", "nuc_harm")]
    print(f"avg power ${avg:.0f}/MWh; coal share {wc:.2f}; CO2 avoided {co2*twh/1e6:.2f} Gt; health ${health*B:.0f}bn")
    print(f"nuclear {n+a:.0f}; climate at $60 {n+(health+co2*.06)*B:.0f}; no climate {n+health*B:.0f}; AI measured {131+172.3:.0f}")
    print(f"nuclear ratio {(n+a)/d:.0f}:1, worst {(n+(health+co2*.06)*B)/rows[2][6]:.0f}:1; AI {303.3/.893:.0f}:1 to {303.3/20.877:.0f}:1")
    dr = mix(deaths['Coal'], deaths['Gas']) - deaths['Nuclear']
    print(f"deaths avoided a year {dr*twh:.0f}; caused {deaths['Nuclear']*twh:.0f}; history ${hist/B:.1f}/MWh")
```

### `ai_vs_nuclear_chart.py`

```python
"""Nuclear power against AI: yearly benefits and harms on a log scale (A), revenue growth (B) and total value (C).

Drawn from ai_vs_nuclear.csv, written by ai_vs_nuclear_model.py, whose docstring holds the method and sources.
Navy is benefit, red is harm. Filled marks are estimates for today; hollow marks are forecasts or aspirations.
"""
import subprocess
import sys
from datetime import date
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

pb.apply()
plt.rcParams["text.parse_math"] = False
HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
d = pd.read_csv(HERE / "ai_vs_nuclear.csv").set_index("item")


def money(v):
    return f"${v/1000:,.0f} trillion" if v >= 1000 else f"${v:.1f} billion" if v < 10 else f"${v:,.0f} billion"


fig = plt.figure(figsize=(16, 10.6), dpi=170)
fig.text(.03, .945, "Nuclear’s measured yearly benefit still tops AI’s. The case for AI is how fast it is growing",
         fontsize=23, fontweight=700)
fig.text(.03, .911, "World nuclear power against AI, in 2026 dollars. AI’s benefits here cover two companies and US consumers only",
         fontsize=14, color=pb.INK2)

a = fig.add_axes([.235, .165, .37, .645])
LAY = [("NUCLEAR POWER: benefit is 19 to 72 times harm", None), ("nuc_power", "Electricity it supplies"), ("nuc_avoided", "Pollution and CO₂ it avoids"),
       ("nuc_harm", "Accidents and waste"), ("AI TODAY: benefit is 15 to 340 times harm, as measured", None), ("ai_revenue", "OpenAI + Anthropic revenue"),
       ("ai_surplus", "Extra value to US users"), ("ai_harm", "Online crime, US reports"), ("AI TO COME", None),
       ("ai_2027", "Revenue, end of 2027"), ("ai_10x", "If world GDP grew 10x")]
y = 0
for k, lab in LAY:
    if lab is None:
        y += .25
        a.text(-.554, y, k, transform=a.get_yaxis_transform(), fontsize=11.5, fontweight=700, color=pb.INK2, va="center",
               bbox=dict(fc=pb.SURFACE, ec="none", pad=2), zorder=5)
        y += .85
        continue
    r = d.loc[k]
    col = pb.RED if r.side == "harm" else pb.NAVY
    if r.low_bn != r.high_bn:
        a.plot([r.low_bn, r.high_bn], [y, y], color=col, lw=5, alpha=.3, solid_capstyle="round", zorder=2)
    a.scatter(r.mid_bn, y, s=150, color=col if r.kind == "measured" else pb.SURFACE, edgecolor=col, lw=2.2, zorder=4)
    a.text(-.03, y, lab, transform=a.get_yaxis_transform(), ha="right", va="center", fontsize=12.5)
    txt = {"ai_harm": "$0.9 billion citing AI, $21 billion in all", "ai_2027": "$0.5–1 trillion on trend",
           "ai_10x": "$1,152 trillion more a year"}.get(k, money(r.mid_bn))
    left = k == "ai_10x"
    a.text((r.mid_bn if left else r.high_bn) * (.55 if left else 1.75), y, txt, va="center", ha="right" if left else "left",
           fontsize=12.5, fontweight=700, bbox=dict(fc=pb.SURFACE, ec="none", pad=1.5), zorder=5)
    y += 1
a.set_ylim(y - .4, -.3)
a.set_xscale("log")
a.set_xlim(.5, 3e6)
a.set_xticks([1, 10, 100, 1e3, 1e4, 1e5, 1e6], ["$1bn", "$10bn", "$100bn", "$1tn", "$10tn", "$100tn", "$1,000tn"], fontsize=11)
a.minorticks_off()
a.set_yticks([])
a.grid(axis="y", visible=False)
a.grid(axis="x", visible=True)
fig.text(.03, .862, "A  Dollars a year (each gridline is 10 times the last)", fontsize=15, fontweight=700)
for x, c, f, t in ((.035, pb.NAVY, pb.NAVY, "Benefit"), (.105, pb.RED, pb.RED, "Harm"), (.163, pb.NAVY, pb.SURFACE, "Forecast or aspiration"),
                   ):
    fig.add_artist(plt.Line2D([x], [.834], marker="o", ms=10, mfc=f, mec=c, mew=2, ls="none"))
    fig.text(x + .01, .834, t, fontsize=12, color=pb.INK2, va="center")
fig.add_artist(plt.Line2D([.31, .332], [.834, .834], color=pb.NAVY, lw=5, alpha=.3, solid_capstyle="round"))
fig.text(.339, .834, "Range", fontsize=12, color=pb.INK2, va="center")

b = fig.add_axes([.69, .535, .215, .27])
T = [date(2025, 9, 15), date(2026, 9, 15), date(2026, 10, 31)]
b.plot(T, [22, 120, 131], color=pb.NAVY, lw=2.6, zorder=4)
b.scatter(T, [22, 120, 131], color=pb.NAVY, s=40, zorder=5)
end = date(2027, 12, 31)
b.fill_between([T[2], end], [131, 500], [131, 1000], color=pb.NAVY, alpha=.15, lw=0, zorder=2)
for v in (500, 1000):
    b.plot([T[2], end], [131, v], color=pb.NAVY, lw=1.6, ls=(0, (4, 3)), zorder=3)
nuc = d.mid_bn["nuc_power"]
b.axhline(nuc, color=pb.GRAYS[0], lw=2.2, zorder=3)
b.text(date(2025, 9, 1), nuc * 1.13, f"Nuclear electricity, ${nuc:.0f}bn", fontsize=11.5, fontweight=700, va="bottom")
b.text(date(2026, 10, 25), 104, "$131bn", fontsize=11.5, fontweight=700, va="top", ha="left")
b.text(date(2025, 9, 1), 17.5, "$22bn", fontsize=11.5, fontweight=700, va="top")
b.text(date(2028, 1, 20), 1000, "$1tn: MacAskill\ngives it 25%", fontsize=11.5, fontweight=700, va="center", clip_on=False)
b.text(date(2028, 1, 20), 500, "$500bn", fontsize=11.5, fontweight=700, va="center", clip_on=False)
b.set_yscale("log")
b.set_ylim(12, 1400)
b.set_yticks([])
b.minorticks_off()
b.set_xlim(date(2025, 8, 15), end)
b.set_xticks([date(2026, 1, 1), date(2027, 1, 1), end], ["Jan 2026", "Jan 2027", "Dec 2027"], fontsize=11)
b.grid(False)
fig.text(.645, .862, "B  AI revenue grew 5.5x in a year", fontsize=15, fontweight=700)
fig.text(.645, .834, "OpenAI + Anthropic annual rate (log scale), Epoch AI range to 2027", fontsize=11.5, color=pb.INK2)

c = fig.add_axes([.785, .165, .14, .21])
S = [("Anthropic + OpenAI", "Two AI labs,\nmarket value", pb.NAVY), ("China", "Rebuild all reactors,\nChina’s cost", pb.GRAYS[0]),
     ("US estimate", "Same, estimated\nUS cost", pb.GRAYS[0]), ("Vogtle", "Same, cost of last\nUS reactors", pb.GRAYS[0])]
for i, (k, lab, col) in enumerate(S):
    v = d.mid_bn[k] / 1000
    c.barh(i, v, height=.6, color=col, zorder=3)
    c.text(v + .12, i, f"${v:.1f}tn", va="center", fontsize=12, fontweight=700)
    c.text(-.15, i, lab, ha="right", va="center", fontsize=11.5, linespacing=1.15)
c.set_ylim(3.5, -.5)
c.set_xlim(0, 6.8)
c.set_xticks([])
c.set_yticks([])
c.grid(False)
fig.text(.645, .435, "C  Market value and rebuilding cost", fontsize=15, fontweight=700)
fig.text(.645, .407, "Share value, against the cost of rebuilding the world’s 420 GW of nuclear", fontsize=11.5, color=pb.INK2)

fig.text(.03, .018,
         "Not shown, because no reliable yearly figure exists: nuclear weapons, catastrophic AI risk, AI’s value to businesses and to users outside the US, and worldwide hacking losses.\n"
         "Nuclear’s avoided harm assumes coal and gas would fill the gap, with CO₂ at $277 a tonne (EPA 2023) or $60 at the low end. Leaving climate out, nuclear still totals about $370bn to AI’s $303bn.\n"
         "10x GDP is an aspiration, not a forecast. Share values are bets on future profit, so they can’t be added to yearly figures. Revenue is an annualized rate, and the labs count cloud sales differently.\n"
         "Sources: IEA 2025; Our World in Data; EPA; Holland et al. 2020; D’haeseleer 2013; IAEA; Epoch AI; Brynjolfsson et al. 2026; FBI IC3 2025; IMF Oct 2026; Lazard 2026; MacAskill, 25 Predictions for 2027.",
         fontsize=10, color=pb.MUTED, linespacing=1.45, va="bottom")
raw, wm = OUT / "Unwatermarked graphs/ai_vs_nuclear.png", OUT / "ai_vs_nuclear_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
