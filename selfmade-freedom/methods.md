# Self-made billionaires vs. economic freedom

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-29.</p>

![chart 1](chart.png)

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
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (original in Unwatermarked graphs/Taxes/).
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
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Taxes/ (original in Unwatermarked graphs/Taxes/).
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


if __name__ == "__main__":
    p = chart(load())
    watermark(p)
    print("wrote", p)
```
