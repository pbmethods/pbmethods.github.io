# Self-made billionaires vs. economic freedom

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-29.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/selfmade-freedom/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `selfmade_vs_freedom_chart.py`

```text
Self-made billionaires per million residents vs. the Heritage Index of Economic Freedom, by country.

Companion to billionaire_heir_share.png (inheritance_charts.py). The heir *share* barely tracks economic freedom
(Spearman rho about -0.1 across these countries), because China and Russia have almost no heirs only since their
private fortunes date from about 1990. The *rate* of self-made billionaires per person is what tracks freedom.

Data
  forbes_2025.csv  Forbes World's Billionaires 2025, one row per person, with country of residence and the Forbes
                   selfMade flag (pulled from forbes.com/forbesapi/person/billionaires/2025). Self-made = selfMade
                   true; everyone else (including "inherited and growing") counts as an heir.
  Heritage Foundation, 2026 Index of Economic Freedom, overall score (0-100; 12 components covering property
                   rights, judicial effectiveness, government integrity, tax burden, government spending, fiscal
                   health, business, labor, monetary, trade, investment and financial freedom). File:
                   static.heritage.org/index/data/2026/2026_indexofeconomicfreedom_data.xlsx, saved in
                   notebooks/us_public_data/econ_freedom/heritage_2026.xlsx.
  UN World Population Prospects 2024, medium variant, total population in 2025 (sum over age/sex groups).

Method
  Countries with at least 20 resident billionaires (the same cut as the heir-share chart). Hong Kong and Monaco
  drop out because Heritage gives them no score. For each country: self-made billionaires / population (millions),
  plotted on a log scale against the Heritage overall score. The dashed line is an OLS fit of log10(rate) on the
  score, shown only as a guide. Reported correlations are Spearman rank correlations (no parametric assumptions).
  The five large EU economies in the Forbes cut (Germany, France, Italy, Spain, Sweden) are highlighted.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,openpyxl,numpy python selfmade_vs_freedom_chart.py
Writes _wm copies to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (originals in Unwatermarked graphs/Taxes/):
  selfmade_vs_freedom.png                    self-made billionaires per million vs. Heritage score
  billionaire_heir_share_freedom_set.png     inherited vs. self-made share for the same countries
```

### `inheritance_charts.py`

```text
Billionaire counts vs. inheritance tax on children, and the heir share a $40M bequest cap would remove.

Inputs (all in this folder):
  model_predictions.csv          predicted billionaires per country (col AB of the "Total GDP" tab of the
                                 Billionaires Fermi estimate sheet)
  forbes_2025.csv                Forbes World's Billionaires 2025, one row per person (residence, citizenship,
                                 selfMade), pulled from forbes.com/forbesapi/person/billionaires/2025
  inheritance_rates_children.csv top statutory inheritance/estate tax rate on a child, with sources
Run:  ../../.venv/bin/python inheritance_charts.py
Writes _wm copies to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (originals in Unwatermarked graphs/Taxes/):
  billionaires_vs_inheritance_tax.png   actual / predicted billionaires vs top rate on children
  billionaire_heir_share.png            self-made vs inherited, by country of residence
```

## Results

### `selfmade_vs_freedom.csv`

| residence | n | self_made | heir_share | pop_m | freedom | rate | resid |
|---|---|---|---|---|---|---|---|
| Australia | 45 | 31 | 0.311 | 26.974 | 80.100 | 1.149 | -0.118 |
| Brazil | 47 | 19 | 0.596 | 212.812 | 52.400 | 0.089 | -0.145 |
| Canada | 47 | 38 | 0.192 | 40.127 | 75.600 | 0.947 | -0.026 |
| China | 470 | 455 | 0.032 | 1416.096 | 48.300 | 0.321 | 0.571 |
| France | 46 | 20 | 0.565 | 66.651 | 64.600 | 0.300 | -0.096 |
| Germany | 159 | 39 | 0.755 | 84.075 | 71.700 | 0.464 | -0.184 |
| India | 194 | 82 | 0.577 | 1463.866 | 52.500 | 0.056 | -0.352 |
| Indonesia | 27 | 20 | 0.259 | 285.721 | 65.100 | 0.070 | -0.747 |
| Israel | 36 | 28 | 0.222 | 9.517 | 68.400 | 2.942 | 0.748 |
| Italy | 61 | 24 | 0.607 | 59.146 | 63.300 | 0.406 | 0.086 |
| Japan | 42 | 28 | 0.333 | 123.103 | 70.300 | 0.228 | -0.438 |
| Mexico | 22 | 6 | 0.727 | 131.947 | 59.800 | 0.045 | -0.728 |
| Russia | 113 | 111 | 0.018 | 143.997 | 50.300 | 0.771 | 0.873 |
| Singapore | 62 | 36 | 0.419 | 5.871 | 84.400 | 6.132 | 0.442 |
| South Korea | 31 | 15 | 0.516 | 51.667 | 73.700 | 0.290 | -0.465 |
| Spain | 32 | 9 | 0.719 | 47.890 | 66.800 | 0.188 | -0.385 |
| Sweden | 31 | 13 | 0.581 | 10.657 | 77.800 | 1.220 | -0.002 |
| Switzerland | 86 | 48 | 0.442 | 8.967 | 83.700 | 5.353 | 0.410 |
| Taiwan | 48 | 30 | 0.375 | 23.113 | 79.800 | 1.298 | -0.053 |
| Thailand | 25 | 13 | 0.480 | 71.620 | 62.200 | 0.181 | -0.220 |
| Turkey | 31 | 17 | 0.452 | 87.685 | 55.000 | 0.194 | 0.090 |
| United Arab Emirates | 20 | 12 | 0.400 | 11.346 | 71.900 | 1.058 | 0.167 |
| United Kingdom | 93 | 66 | 0.290 | 69.551 | 70.400 | 0.949 | 0.178 |
| United States | 927 | 673 | 0.274 | 347.276 | 72.800 | 1.938 | 0.394 |

## Notes and caveats

# Caveats: self-made billionaires vs. economic freedom

- **Cross-section, 24 countries.** A correlation, not a causal estimate. Richer countries are both freer and
  produce more billionaires; the chart does not control for GDP per capita.
- **Residence, not origin.** Forbes assigns billionaires to their country of residence. Singapore, Switzerland and
  the UAE attract wealthy movers, which raises their per-person rates. Excluding them leaves the rank correlation
  at about 0.6–0.8 depending on which other countries are dropped.
- **Post-communist countries.** China's and Russia's private fortunes are only about 35 years old, so almost all
  of them are self-made. Both sit well above the fitted line. Dropping them raises the rank correlation from 0.72
  to 0.82.
- **The index is blunt.** Heritage scores Germany (71.7) close to the US (72.8). It does not measure venture-capital
  depth, capital-market size or the fragmentation of the EU single market, which are the more direct explanations
  for why European firms rarely grow large. At similar index scores, Germany has about a quarter of the US's
  self-made billionaires per person.
- **The five EU economies sit close to the fitted line** (log residuals −0.38 to +0.09). The US sits above it. So
  the EU's low rate is about what its freedom scores predict; the US is the overperformer.
- **Self-made flag.** Forbes' selfMade flag is binary. Fortunes Forbes calls "inherited and growing" count as
  inherited.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `selfmade_vs_freedom_chart.py`

```python
"""Self-made billionaires per million residents vs. the Heritage Index of Economic Freedom, by country.

Companion to billionaire_heir_share.png (inheritance_charts.py). The heir *share* barely tracks economic freedom
(Spearman rho about -0.1 across these countries), because China and Russia have almost no heirs only since their
private fortunes date from about 1990. The *rate* of self-made billionaires per person is what tracks freedom.

Data
  forbes_2025.csv  Forbes World's Billionaires 2025, one row per person, with country of residence and the Forbes
                   selfMade flag (pulled from forbes.com/forbesapi/person/billionaires/2025). Self-made = selfMade
                   true; everyone else (including "inherited and growing") counts as an heir.
  Heritage Foundation, 2026 Index of Economic Freedom, overall score (0-100; 12 components covering property
                   rights, judicial effectiveness, government integrity, tax burden, government spending, fiscal
                   health, business, labor, monetary, trade, investment and financial freedom). File:
                   static.heritage.org/index/data/2026/2026_indexofeconomicfreedom_data.xlsx, saved in
                   notebooks/us_public_data/econ_freedom/heritage_2026.xlsx.
  UN World Population Prospects 2024, medium variant, total population in 2025 (sum over age/sex groups).

Method
  Countries with at least 20 resident billionaires (the same cut as the heir-share chart). Hong Kong and Monaco
  drop out because Heritage gives them no score. For each country: self-made billionaires / population (millions),
  plotted on a log scale against the Heritage overall score. The dashed line is an OLS fit of log10(rate) on the
  score, shown only as a guide. Reported correlations are Spearman rank correlations (no parametric assumptions).
  The five large EU economies in the Forbes cut (Germany, France, Italy, Spain, Sweden) are highlighted.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,openpyxl,numpy python selfmade_vs_freedom_chart.py
Writes _wm copies to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (originals in Unwatermarked graphs/Taxes/):
  selfmade_vs_freedom.png                    self-made billionaires per million vs. Heritage score
  billionaire_heir_share_freedom_set.png     inherited vs. self-made share for the same countries
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from matplotlib.ticker import FixedLocator, NullLocator

HERE = Path(__file__).parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT_WM = NOTES / "Taxes"
OUT_RAW = NOTES / "Unwatermarked graphs" / "Taxes"

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()

MIN_N = 20
EU = ["Germany", "France", "Italy", "Spain", "Sweden"]
WPP_NAME = {"United States": "United States of America", "United Kingdom": "United Kingdom",
            "Russia": "Russian Federation", "South Korea": "Republic of Korea", "Turkey": "Türkiye",
            "Taiwan": "China, Taiwan Province of China", "Hong Kong": "China, Hong Kong SAR"}
HER_NAME = {"Turkey": "Türkiye"}
SHORT = {"United States": "US", "United Kingdom": "UK", "United Arab Emirates": "UAE"}


def spearman(x, y):
    return float(np.corrcoef(pd.Series(x).rank(), pd.Series(y).rank())[0, 1])


def load():
    f = pd.read_csv(HERE / "forbes_2025.csv")
    f = f[f["residence"].notna() & (f["residence"] != "")]
    g = f.groupby("residence")["self_made"].agg(n="size", self_made="sum")
    g = g[g["n"] >= MIN_N].copy()
    g["heir_share"] = 1 - g["self_made"] / g["n"]

    w = pd.read_csv(DATA / "un_wpp2024" / "WPP2024_PopulationByAge5GroupSex_Medium.csv.gz",
                    usecols=["Location", "Time", "PopTotal"])
    pop = w[w["Time"] == 2025].groupby("Location")["PopTotal"].sum() / 1000  # thousands -> millions
    g["pop_m"] = [pop.get(WPP_NAME.get(c, c), np.nan) for c in g.index]

    h = pd.read_excel(DATA / "econ_freedom" / "heritage_2026.xlsx", header=1)
    h["Country"] = h["Country"].str.strip()
    h = h.set_index("Country")["Overall Score"]
    g["freedom"] = [h.get(c, h.get(HER_NAME.get(c, c), np.nan)) for c in g.index]

    g["rate"] = g["self_made"] / g["pop_m"]
    dropped = g[g[["freedom", "pop_m"]].isna().any(axis=1)].index.tolist()
    print("no score / population, dropped:", dropped)
    return g.dropna(subset=["freedom", "pop_m"])


def chart(d):
    rho_rate = spearman(d["freedom"], d["rate"])
    rho_heir = spearman(d["freedom"], d["heir_share"])
    b, a = np.polyfit(d["freedom"], np.log10(d["rate"]), 1)
    d["resid"] = np.log10(d["rate"]) - (a + b * d["freedom"])
    print(d.sort_values("freedom").round(2).to_string())
    print(f"rho(freedom, self-made rate) = {rho_rate:.2f}; rho(freedom, heir share) = {rho_heir:.2f}; n = {len(d)}")
    eu = d.loc[EU]
    us = d.loc["United States"]
    eu_rate = eu["self_made"].sum() / eu["pop_m"].sum()
    print(f"EU-5 pooled {eu_rate:.2f}/M vs US {us['rate']:.2f}/M ({us['rate'] / eu_rate:.1f}x)")

    fig, ax = plt.subplots(figsize=(11, 7.4), dpi=150)
    xs = np.linspace(45, 88, 50)
    ax.plot(xs, 10 ** (a + b * xs), color=pb.MUTED, lw=1.2, ls=(0, (4, 3)), zorder=1)
    other = d.drop(EU)
    ax.scatter(other["freedom"], other["rate"], s=70, color=pb.MUTE, edgecolor=pb.SURFACE, lw=1.5, zorder=3)
    ax.scatter(eu["freedom"], eu["rate"], s=85, color=pb.RED, edgecolor=pb.SURFACE, lw=1.5, zorder=4)

    # label offsets (points) to dodge collisions
    off = {"Japan": (8, -12), "South Korea": (8, -4), "Germany": (-8, 6), "UK": (-8, 6), "US": (8, 2),
           "Italy": (-8, -2), "France": (8, -8), "Spain": (8, -4), "Taiwan": (6, 11), "Canada": (8, -10),
           "Australia": (8, -5), "Sweden": (-8, 4), "Thailand": (8, -2), "Turkey": (8, 0), "Mexico": (-8, 0),
           "Indonesia": (8, 0), "Brazil": (8, 2), "India": (8, -6), "China": (8, 0), "Russia": (8, 0),
           "Israel": (8, 0), "UAE": (-8, 0), "Singapore": (-8, 4), "Switzerland": (-8, -6)}
    for c, r in d.iterrows():
        name = SHORT.get(c, c)
        dx, dy = off.get(name, (8, 0))
        is_eu = c in EU
        ax.annotate(name, (r["freedom"], r["rate"]), xytext=(dx, dy), textcoords="offset points",
                    ha="left" if dx > 0 else "right", va="center", fontsize=9.5 if is_eu else 9,
                    color=pb.INK if is_eu or c == "United States" else pb.INK2,
                    fontweight="bold" if is_eu else "normal", zorder=5)

    ax.set_yscale("log")
    ticks = [0.03, 0.1, 0.3, 1, 3, 10]
    ax.yaxis.set_major_locator(FixedLocator(ticks))
    ax.yaxis.set_minor_locator(NullLocator())
    ax.set_yticklabels([f"{t:g}" for t in ticks], color=pb.INK2)
    ax.set_ylim(0.025, 12)
    ax.set_xlim(45, 88)
    ax.tick_params(length=0, colors=pb.INK2)
    ax.grid(True, color=pb.GRID, lw=0.8, zorder=0)
    ax.set_xlabel("Heritage Index of Economic Freedom 2026, overall score (higher = freer)", color=pb.INK2,
                  fontsize=10, labelpad=8)
    ax.set_ylabel("Self-made billionaires per million residents (log scale)", color=pb.INK2, fontsize=10,
                  labelpad=8)
    ax.text(87.5, 0.032, f"Rank correlation {rho_rate:.2f} (n = {len(d)})", ha="right", va="bottom",
            fontsize=9, color=pb.INK2)

    fig.suptitle(f"Freer economies mint more self-made billionaires; the big EU economies mint "
                 f"{us['rate'] / eu_rate:.0f}x fewer than the US",
                 x=0.03, y=0.985, ha="left", fontsize=14.5, fontweight="bold", color=pb.INK)
    fig.text(0.03, 1 - 0.6 / fig.get_figheight(),
             f"Self-made billionaires per million residents vs. economic freedom. Red: Germany, France, Italy, Spain "
             f"and Sweden ({eu_rate:.2f} per million together; US {us['rate']:.2f}).",
             ha="left", fontsize=10.5, color=pb.INK2)
    fig.text(0.03, 0.2 / fig.get_figheight(),
             "Forbes World's Billionaires 2025 by country of residence, self-made = Forbes selfMade flag; Heritage "
             "Foundation 2026 Index of Economic Freedom; UN WPP 2024 population.\nCountries with ≥20 resident "
             f"billionaires (Hong Kong, Monaco unscored). Dashed: log-linear fit. Heir share, by contrast, barely "
             f"tracks freedom (rank correlation {rho_heir:.2f}).",
             ha="left", fontsize=8.3, color=pb.MUTED, linespacing=1.5)
    fig.subplots_adjust(left=0.08, right=0.97, top=1 - 0.95 / fig.get_figheight(),
                        bottom=1.25 / fig.get_figheight())
    OUT_RAW.mkdir(parents=True, exist_ok=True)
    path = OUT_RAW / "selfmade_vs_freedom.png"
    fig.savefig(path, facecolor=pb.SURFACE)
    plt.close(fig)
    d.round(4).to_csv(HERE / "selfmade_vs_freedom.csv")
    return path


def watermark(path):
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(path),
                    str(OUT_WM / f"{path.stem}_wm.png")], check=True)


def heir_share_same_countries(d):
    """The heir-share bars (inheritance_charts.heir_share) restricted to this chart's countries."""
    import inheritance_charts as ic
    forbes = pd.read_csv(HERE / "forbes_2025.csv")
    core = d.drop(["China", "Russia"])
    rho = spearman(core["freedom"], 1 - core["heir_share"])
    rho_all = spearman(d["freedom"], 1 - d["heir_share"])
    print(f"rho(freedom, self-made share) = {rho:.2f} without China/Russia, {rho_all:.2f} with")
    return ic.heir_share(forbes, keep=list(d.index), stem="billionaire_heir_share_freedom_set",
                         title=f"The self-made share of billionaires correlates at {rho:+.1f} with economic "
                               "freedom, excluding China and Russia",
                         scope=f"Same {len(d)} countries as the economic-freedom chart. With China and Russia, "
                               f"the rank correlation is {rho_all:+.2f}.")


if __name__ == "__main__":
    d = load()
    for p in (chart(d), heir_share_same_countries(d)):
        watermark(p)
        print("wrote", p)
```

### `inheritance_charts.py`

```python
"""Billionaire counts vs. inheritance tax on children, and the heir share a $40M bequest cap would remove.

Inputs (all in this folder):
  model_predictions.csv          predicted billionaires per country (col AB of the "Total GDP" tab of the
                                 Billionaires Fermi estimate sheet)
  forbes_2025.csv                Forbes World's Billionaires 2025, one row per person (residence, citizenship,
                                 selfMade), pulled from forbes.com/forbesapi/person/billionaires/2025
  inheritance_rates_children.csv top statutory inheritance/estate tax rate on a child, with sources
Run:  ../../.venv/bin/python inheritance_charts.py
Writes _wm copies to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (originals in Unwatermarked graphs/Taxes/):
  billionaires_vs_inheritance_tax.png   actual / predicted billionaires vs top rate on children
  billionaire_heir_share.png            self-made vs inherited, by country of residence
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from matplotlib.ticker import FixedLocator, NullLocator

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT_WM = NOTES / "Taxes"
OUT_RAW = NOTES / "Unwatermarked graphs" / "Taxes"

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()

INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
BLUE, POSTCOM = pb.NAVY, pb.GRAYS[0]  # scatter: OECD countries navy, post-communist set aside in gray
HEIR, SELF = pb.RED, pb.MUTE  # heir share: inherited fortunes are the story
MIN_PRED = 8  # drop countries the model expects to have only a handful of billionaires
MIN_HEIR_N = 20  # residence count needed to get a bar in the heir-share chart
POST_COMMUNIST = {"Poland", "Czech Republic", "Slovakia", "Hungary", "Lithuania"}  # private wealth only since ~1990


def load():
    pred = pd.read_csv(HERE / "model_predictions.csv").set_index("country")
    forbes = pd.read_csv(HERE / "forbes_2025.csv")
    rates = pd.read_csv(HERE / "inheritance_rates_children.csv").set_index("country")
    df = rates.join(pred, how="left")
    df["res"] = forbes["residence"].value_counts().reindex(df.index).fillna(0)
    df["cit"] = forbes["citizenship"].value_counts().reindex(df.index).fillna(0)
    return df, forbes


def spearman(x, y):
    rx, ry = pd.Series(x).rank(), pd.Series(y).rank()
    return float(np.corrcoef(rx, ry)[0, 1])


def scatter(df):
    d = df[df["predicted"] >= MIN_PRED].copy()
    d["ratio"] = (d["res"] + 1) / (d["predicted"] + 1)
    d["ratio_cit"] = (d["cit"] + 1) / (d["predicted"] + 1)
    rho = spearman(d["top_rate_children_pct"], d["ratio"])
    rho_cit = spearman(d["top_rate_children_pct"], d["ratio_cit"])
    slope, icpt = np.polyfit(d["top_rate_children_pct"], np.log(d["ratio"]), 1)
    none = d[d["top_rate_children_pct"] == 0]["ratio"]
    high = d[d["top_rate_children_pct"] >= 30]["ratio"]
    gm = lambda s: float(np.exp(np.log(s).mean()))
    west = d[~d.index.isin(POST_COMMUNIST)]
    rho_west = spearman(west["top_rate_children_pct"], west["ratio"])
    none_west = west[west["top_rate_children_pct"] == 0]["ratio"]
    print(f"scatter n={len(d)}  spearman(res)={rho:.2f}  spearman(cit)={rho_cit:.2f}  "
          f"slope={slope:.4f}/pp  (x{np.exp(slope * 10):.2f} per 10pp)")
    print(f"  geo-mean actual/predicted: no tax on children {gm(none):.2f} (n={len(none)}), "
          f">=30% {gm(high):.2f} (n={len(high)})")
    print(f"  excl. post-communist: spearman={rho_west:.2f}, no-tax geo-mean {gm(none_west):.2f} (n={len(none_west)})")
    print(d.sort_values("ratio")[["top_rate_children_pct", "predicted", "res", "cit", "ratio"]].round(2)
          .to_string())

    fig, ax = plt.subplots(figsize=(12, 7.6), dpi=150)
    ax.axhline(1, color=MUTED, lw=1, ls=(0, (4, 3)), zorder=1)
    ax.text(57.5, 1.06, "as many as the model predicts", ha="right", va="bottom", fontsize=9.5, color=INK2)
    xs = np.linspace(-2, 57, 50)
    ax.plot(xs, np.exp(icpt + slope * xs), color=BLUE, lw=2, alpha=0.35, zorder=1)

    sizes = (18 + 3.2 * np.sqrt(d["predicted"])) ** 1.5 / 3
    pc = d.index.isin(POST_COMMUNIST)
    ax.scatter(d["top_rate_children_pct"][~pc], d["ratio"][~pc], s=sizes[~pc], color=BLUE, alpha=0.8,
               edgecolor=SURFACE, linewidth=1.5, zorder=3, label="Other OECD / Asian financial centres")
    ax.scatter(d["top_rate_children_pct"][pc], d["ratio"][pc], s=sizes[pc], color=POSTCOM, alpha=0.85,
               edgecolor=SURFACE, linewidth=1.5, zorder=3, label="Post-communist (private wealth only since ~1990)")
    leg = ax.legend(loc="lower right", frameon=False, fontsize=9.5, labelcolor=INK2)
    for h in leg.legend_handles:
        h.set_sizes([60])
    nudge = {  # (dx points, dy points, ha) to keep labels off each other
        "United States": (16, 0, "left"), "Singapore": (34, -9, "left"), "United Kingdom": (8, -10, "left"), "Japan": (-8, -2, "right"),
        "South Korea": (8, -4, "left"), "France": (8, 2, "left"), "Germany": (8, 4, "left"),
        "Spain": (8, -2, "left"), "Belgium": (8, -6, "left"), "Netherlands": (8, -2, "left"),
        "Denmark": (8, -6, "left"), "Finland": (8, 2, "left"), "Ireland": (8, 0, "left"),
        "Italy": (8, 4, "left"), "Greece": (8, 2, "left"), "Turkey": (8, -6, "left"), "Chile": (8, 0, "left"),
        "Colombia": (8, 0, "left"), "Taiwan": (8, 0, "left"), "Switzerland": (8, -6, "left"),
        "Luxembourg": (8, 0, "left"), "Portugal": (8, -4, "left"), "Costa Rica": (8, 5, "left"),
        "New Zealand": (8, -7, "left"),
    }
    zero_left = d[(d["top_rate_children_pct"] == 0)].sort_values("ratio")
    for i, (name, r) in enumerate(d.iterrows()):
        dx, dy, ha = nudge.get(name, (8, 0, "left"))
        if r["top_rate_children_pct"] == 0 and name not in nudge:
            # stack the zero-rate column's labels alternately left/right to avoid a pile-up
            k = list(zero_left.index).index(name)
            dx, ha = ((-8, "right") if k % 2 else (8, "left"))
        label = name.replace("United States", "US").replace("United Kingdom", "UK").replace(
            "Czech Republic", "Czechia")
        ax.annotate(label, (r["top_rate_children_pct"], r["ratio"]), xytext=(dx, dy),
                    textcoords="offset points", ha=ha, va="center", fontsize=9, color=INK2, zorder=4,
                    arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.6, shrinkA=1, shrinkB=4)
                    if name == "Singapore" else None)  # Italy's dot sits where its label would go

    ax.set_yscale("log")
    ticks = [0.03, 0.06, 0.125, 0.25, 0.5, 1, 2, 4]
    ax.yaxis.set_major_locator(FixedLocator(ticks))
    ax.yaxis.set_minor_locator(NullLocator())
    ax.set_yticklabels(["3%", "6%", "1/8", "1/4", "1/2", "1×", "2×", "4×"])
    ax.set_ylim(0.025, 4.5)
    ax.set_xlim(-6, 58)
    ax.set_xticks(range(0, 60, 10))
    ax.set_xticklabels([f"{t}%" for t in range(0, 60, 10)])
    ax.set_xlabel("Top statutory inheritance / estate tax rate on a child", fontsize=11, color=INK2, labelpad=8)
    ax.set_ylabel("Resident Forbes billionaires ÷ number predicted from wealth", fontsize=11, color=INK2,
                  labelpad=8)
    for s in ("top", "right"):
        ax.spines[s].set_visible(False)
    for s in ("left", "bottom"):
        ax.spines[s].set_color(MUTED)
    ax.tick_params(colors=INK2, labelsize=10)
    ax.grid(axis="y", color=GRID, lw=0.8, zorder=0)

    fig.suptitle("The statutory inheritance tax rate on children doesn't predict which rich countries lack billionaires",
                 x=0.06, y=0.975, ha="left", fontsize=15, fontweight="bold", color=INK)
    fig.text(0.06, 0.935,
             f"OECD members plus Hong Kong, Singapore and Taiwan (model predicts ≥{MIN_PRED}). Countries with no tax on "
             f"heirs: {gm(none):.2f}× predicted on average\n({gm(none_west):.2f}× excluding post-communist); ≥30% rate: "
             f"{gm(high):.2f}×. Spearman ρ = {rho:.2f}.",
             ha="left", va="top", fontsize=10.5, color=INK2, linespacing=1.45)
    fig.text(0.06, 0.025,
             "Billionaires: Forbes 2025, by country of residence. Predicted: wealth-distribution model (GDP, wealth "
             "concentration, Pareto tail).\nRatio = (actual+1)/(predicted+1); bubble size = predicted count; "
             "line = log-linear fit. Rates: PwC Worldwide Tax Summaries 2026, OECD Inheritance Taxation (2021), national law.\n"
             "Statutory rates overstate what billionaire heirs pay: Germany, France, Spain, Italy, Belgium, the Netherlands "
             "and the UK exempt most of an operating family business.",
             ha="left", fontsize=8.3, color=MUTED, linespacing=1.5)
    fig.subplots_adjust(left=0.08, right=0.97, top=0.865, bottom=0.17)
    OUT_RAW.mkdir(parents=True, exist_ok=True)
    path = OUT_RAW / "billionaires_vs_inheritance_tax.png"
    fig.savefig(path, facecolor=SURFACE)
    plt.close(fig)
    return path


def heir_share(forbes, keep=None, stem="billionaire_heir_share",
               scope="Countries with ≥20 resident billionaires.",
               title="A $40M bequest cap removes every inherited fortune within a generation, before anyone moves"):
    """keep: optional list of residence countries to restrict the bars to (the world line still uses everyone)."""
    f = forbes[forbes["residence"].notna() & (forbes["residence"] != "")]
    g = f.groupby("residence")["self_made"].agg(n="size", self_made="sum")
    g["heirs"] = g["n"] - g["self_made"]
    g = g[g["n"] >= MIN_HEIR_N].copy()
    if keep is not None:
        g = g[g.index.isin(keep)].copy()
    g["heir_pct"] = g["heirs"] / g["n"] * 100
    world = pd.DataFrame({"n": [len(f)], "self_made": [f["self_made"].sum()]}, index=["World"])
    world["heirs"] = world["n"] - world["self_made"]
    world["heir_pct"] = world["heirs"] / world["n"] * 100
    g = g.sort_values("heir_pct")
    print(g.round(1).to_string())
    print(world.round(1).to_string())

    rows = list(g.index)
    fig, ax = plt.subplots(figsize=(11, 0.36 * len(rows) + 2.6), dpi=150)
    y = np.arange(len(rows))
    hp = g["heir_pct"].values
    ax.barh(y, hp, color=HEIR, height=0.72, zorder=2)
    ax.barh(y, 100 - hp, left=hp, color=SELF, height=0.72, zorder=2)
    ax.barh(y, [0.35] * len(y), left=hp - 0.175, color=SURFACE, height=0.72, zorder=3)  # 2px-ish seam
    for yi, name in zip(y, rows):
        r = g.loc[name]
        inside = r["heir_pct"] > 8
        ax.text(1.2 if inside else r["heir_pct"] + 1, yi, f"{r['heir_pct']:.0f}%", ha="left", va="center",
                fontsize=9, color="white" if inside else INK, fontweight="bold", zorder=5)
        ax.text(101, yi, f"{int(r['heirs'])} of {int(r['n'])}", ha="left", va="center", fontsize=9, color=INK2)
    labels = [n.replace("United States", "US").replace("United Kingdom", "UK") for n in rows]
    ax.set_yticks(y)
    ax.set_yticklabels(labels, fontsize=10, color=INK)
    ax.set_xlim(0, 112)
    ax.set_xticks([0, 25, 50, 75, 100])
    ax.set_xticklabels(["0%", "25%", "50%", "75%", "100%"], color=INK2)
    ax.tick_params(length=0)
    ax.yaxis.grid(False)
    ax.axvline(world["heir_pct"].iloc[0], color=INK2, lw=1, ls=(0, (3, 3)), zorder=4)
    ax.text(world["heir_pct"].iloc[0] + 0.8, len(rows) - 0.35, f"World {world['heir_pct'].iloc[0]:.0f}%",
            fontsize=9, color=INK2, va="bottom")
    ax.text(101, len(rows) - 0.35, "heirs", fontsize=9, color=MUTED, va="bottom")
    ax.set_ylim(-0.6, len(rows) - 0.1)

    fig.suptitle(title,
                 x=0.03, y=0.985, ha="left", fontsize=14.5, fontweight="bold", color=INK)
    fig.text(0.03, 1 - 0.6 / fig.get_figheight(),
             "Share of each country's resident billionaires whose fortune is inherited (red) vs self-made (gray). "
             f"{scope}",
             ha="left", fontsize=10.5, color=INK2)
    fig.text(0.03, 0.2 / fig.get_figheight(),
             "Forbes World's Billionaires 2025, by country of residence; inherited = Forbes selfMade flag false "
             "(includes 'inherited and growing').\nA cap's mechanical effect only; any emigration or firm sales come on top.",
             ha="left", fontsize=8.3, color=MUTED, linespacing=1.5)
    fig.subplots_adjust(left=0.14, right=0.97, top=1 - 0.95 / fig.get_figheight(),
                        bottom=0.95 / fig.get_figheight())
    OUT_RAW.mkdir(parents=True, exist_ok=True)
    path = OUT_RAW / f"{stem}.png"
    fig.savefig(path, facecolor=SURFACE)
    plt.close(fig)
    return path


def watermark(path):
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(path),
                    str(OUT_WM / f"{path.stem}_wm.png")], check=True)


if __name__ == "__main__":
    df, forbes = load()
    for p in (scatter(df), heir_share(forbes)):
        watermark(p)
        print("wrote", p)
```
