# Conservatives have more kids, but their share hasn't grown: GSS 1974-2024 trend and generational projection

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/ideology-fertility-steady-state/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `ideology_trend_projection_chart.py`

```text
Conservatives out-birth liberals, yet their share of Americans hasn't grown: 50-year GSS trend and a
generational projection.

Method
------
Data: General Social Survey cumulative file 1972-2024 (gss7224_r2.dta). Ideology from POLVIEWS
(asked from 1974): liberal 1-3, moderate 4, conservative 5-7. College grads = DEGREE >= 3.
Weights: WTSSPS, or WTSSALL where WTSSPS is missing.

A. Share of adults calling themselves conservative, each survey year, all adults and college grads.
   Points are single years; lines are 3-survey centered rolling means.
B. Completed fertility: mean children ever born (CHILDS) at ages 40-59, liberals vs conservatives,
   by survey decade (1970s = 1974-79; 2020s = 2021-24), all adults.
C. Toy projection. Each 30-year generation, children are born to each ideology group in proportion to
   its share x completed fertility (GSS 2010-2024, ages 40-59: liberal 1.89, moderate 2.13,
   conservative 2.32). A child keeps the parent's ideology with probability s; otherwise their
   ideology is drawn from a fixed background mix (2020s adult shares), which stands in for everything
   else that forms politics: education, peers, era. Starting shares: 2020s adults.
   s = 1 is pure inheritance. Parent-child and twin studies of political ideology suggest that
   realistic values are around 0.3-0.5 (an assumption from that literature, not estimated here).
   Moderates are modeled but not drawn.
```

## Results

### `ideology_trend_results.csv`

| kind | group | x | lib | mod | con | n |
|---|---|---|---|---|---|---|
| share | all | 1974 | 0.305 | 0.402 | 0.293 | 1410 |
| share | all | 1975 | 0.302 | 0.396 | 0.301 | 1397 |
| share | all | 1976 | 0.292 | 0.394 | 0.315 | 1401 |
| share | all | 1977 | 0.299 | 0.391 | 0.309 | 1453 |
| share | all | 1978 | 0.286 | 0.386 | 0.328 | 1435 |
| share | all | 1980 | 0.259 | 0.408 | 0.333 | 1429 |
| share | all | 1982 | 0.266 | 0.406 | 0.328 | 1739 |
| share | all | 1983 | 0.241 | 0.417 | 0.342 | 770 |
| share | all | 1984 | 0.236 | 0.393 | 0.371 | 1410 |
| share | all | 1985 | 0.257 | 0.401 | 0.342 | 1462 |
| share | all | 1986 | 0.232 | 0.409 | 0.360 | 1401 |
| share | all | 1987 | 0.282 | 0.397 | 0.322 | 1679 |
| share | all | 1988 | 0.276 | 0.355 | 0.369 | 1416 |
| share | all | 1989 | 0.295 | 0.381 | 0.325 | 1442 |
| share | all | 1990 | 0.276 | 0.363 | 0.361 | 1315 |
| share | all | 1991 | 0.276 | 0.406 | 0.319 | 1459 |
| share | all | 1993 | 0.272 | 0.372 | 0.356 | 1548 |
| share | all | 1994 | 0.270 | 0.364 | 0.367 | 2879 |
| share | all | 1996 | 0.242 | 0.383 | 0.375 | 2743 |
| share | all | 1998 | 0.271 | 0.375 | 0.354 | 2691 |
| share | all | 2000 | 0.256 | 0.398 | 0.346 | 2644 |
| share | all | 2002 | 0.259 | 0.387 | 0.354 | 1331 |
| share | all | 2004 | 0.243 | 0.388 | 0.369 | 1309 |
| share | all | 2006 | 0.264 | 0.389 | 0.347 | 4333 |
| share | all | 2008 | 0.261 | 0.384 | 0.355 | 1933 |
| share | all | 2010 | 0.290 | 0.378 | 0.331 | 1973 |
| share | all | 2012 | 0.266 | 0.379 | 0.355 | 1874 |
| share | all | 2014 | 0.258 | 0.403 | 0.339 | 2449 |
| share | all | 2016 | 0.288 | 0.365 | 0.347 | 2756 |
| share | all | 2018 | 0.285 | 0.386 | 0.329 | 2247 |
| share | all | 2021 | 0.308 | 0.374 | 0.318 | 3964 |
| share | all | 2022 | 0.293 | 0.356 | 0.351 | 3426 |
| share | all | 2024 | 0.275 | 0.375 | 0.351 | 3160 |
| share | ba | 1974 | 0.421 | 0.221 | 0.358 | 211 |
| share | ba | 1975 | 0.461 | 0.222 | 0.317 | 185 |
| share | ba | 1976 | 0.397 | 0.211 | 0.391 | 208 |
| share | ba | 1977 | 0.389 | 0.238 | 0.373 | 213 |
| share | ba | 1978 | 0.417 | 0.250 | 0.333 | 209 |
| share | ba | 1980 | 0.386 | 0.242 | 0.372 | 225 |
| share | ba | 1982 | 0.291 | 0.275 | 0.433 | 247 |
| share | ba | 1983 | 0.236 | 0.284 | 0.480 | 151 |
| share | ba | 1984 | 0.296 | 0.275 | 0.429 | 249 |
| share | ba | 1985 | 0.354 | 0.270 | 0.376 | 262 |
| share | ba | 1986 | 0.299 | 0.244 | 0.456 | 269 |
| share | ba | 1987 | 0.346 | 0.238 | 0.416 | 317 |
| share | ba | 1988 | 0.336 | 0.252 | 0.412 | 266 |
| share | ba | 1989 | 0.361 | 0.249 | 0.390 | 280 |
| share | ba | 1990 | 0.376 | 0.226 | 0.398 | 281 |
| share | ba | 1991 | 0.342 | 0.279 | 0.379 | 303 |
| share | ba | 1993 | 0.353 | 0.236 | 0.411 | 368 |
| share | ba | 1994 | 0.299 | 0.257 | 0.444 | 704 |
| share | ba | 1996 | 0.331 | 0.266 | 0.403 | 684 |
| share | ba | 1998 | 0.321 | 0.293 | 0.386 | 669 |
| share | ba | 2000 | 0.325 | 0.289 | 0.386 | 643 |
| share | ba | 2002 | 0.314 | 0.266 | 0.420 | 337 |
| share | ba | 2004 | 0.301 | 0.265 | 0.434 | 354 |
| share | ba | 2006 | 0.337 | 0.290 | 0.373 | 1153 |
| share | ba | 2008 | 0.346 | 0.293 | 0.361 | 539 |
| share | ba | 2010 | 0.353 | 0.276 | 0.371 | 588 |
| share | ba | 2012 | 0.335 | 0.309 | 0.356 | 554 |
| share | ba | 2014 | 0.351 | 0.280 | 0.369 | 743 |
| share | ba | 2016 | 0.411 | 0.237 | 0.352 | 844 |
| share | ba | 2018 | 0.383 | 0.297 | 0.320 | 699 |
| share | ba | 2021 | 0.449 | 0.278 | 0.273 | 1783 |
| share | ba | 2022 | 0.437 | 0.283 | 0.280 | 1200 |
| share | ba | 2024 | 0.368 | 0.316 | 0.316 | 1178 |
| fert | all | 1970 | 3.102 | 3.122 | 3.042 | 2216 |
| fert | all | 1980 | 2.826 | 2.993 | 2.865 | 3616 |
| fert | all | 1990 | 2.098 | 2.416 | 2.316 | 4232 |
| fert | all | 2000 | 1.866 | 2.090 | 2.227 | 4387 |
| fert | all | 2010 | 1.925 | 2.177 | 2.283 | 3993 |
| fert | all | 2020 | 1.852 | 2.061 | 2.373 | 3161 |

_Every 1th row of 72 shown; full file: [ideology_trend_results.csv](ideology_trend_results.csv)._

## Notes and caveats

# Caveats: ideology trend and the fertility projection

- **Panel C is a toy model, not a forecast.** The inheritance probability s = 0.3–0.5 is an assumption taken from parent-child and twin studies of political ideology, not estimated from these data. The model also holds the background mix and fertility rates fixed, ignores migration, and treats generations as non-overlapping 30-year steps.
- **Self-placed labels drift.** What "liberal" and "conservative" mean on the 7-point scale changes over 50 years, so a flat share can hide shifting content.
- **Who becomes a college grad changes.** College grads grew as a share of adults and shifted toward women. Part of their falling conservative share is composition.
- **Fertility is measured in midlife.** Fertility and ideology are both measured at 40–59, and having children may itself push people's politics rightward.
- **Men under-report children** in surveys.
- **Single-year shares are noisy.** Survey sizes run about 1,300–4,000 per year (fewer for college grads), so single-year points vary by ±2–4 points.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `ideology_trend_projection_chart.py`

```python
"""Conservatives out-birth liberals, yet their share of Americans hasn't grown: 50-year GSS trend and a
generational projection.

Method
------
Data: General Social Survey cumulative file 1972-2024 (gss7224_r2.dta). Ideology from POLVIEWS
(asked from 1974): liberal 1-3, moderate 4, conservative 5-7. College grads = DEGREE >= 3.
Weights: WTSSPS, or WTSSALL where WTSSPS is missing.

A. Share of adults calling themselves conservative, each survey year, all adults and college grads.
   Points are single years; lines are 3-survey centered rolling means.
B. Completed fertility: mean children ever born (CHILDS) at ages 40-59, liberals vs conservatives,
   by survey decade (1970s = 1974-79; 2020s = 2021-24), all adults.
C. Toy projection. Each 30-year generation, children are born to each ideology group in proportion to
   its share x completed fertility (GSS 2010-2024, ages 40-59: liberal 1.89, moderate 2.13,
   conservative 2.32). A child keeps the parent's ideology with probability s; otherwise their
   ideology is drawn from a fixed background mix (2020s adult shares), which stands in for everything
   else that forms politics: education, peers, era. Starting shares: 2020s adults.
   s = 1 is pure inheritance. Parent-child and twin studies of political ideology suggest that
   realistic values are around 0.3-0.5 (an assumption from that literature, not estimated here).
   Moderates are modeled but not drawn.
"""
import subprocess, sys
from pathlib import Path
import numpy as np, pandas as pd
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
CACHE = HERE / "ideology_trend_results.csv"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Fertility"
BLUE_P, RED_P = "#1f6fe5", "#d7261e"
TFR = np.array([1.89, 2.13, 2.32])  # lib, mod, con; GSS 2010-24 ages 40-59


def compute():
    g = pd.read_stata(DATA / "gss7224_r2.dta",
                      columns=["year", "degree", "polviews", "childs", "age", "wtssps", "wtssall"],
                      convert_categoricals=False)
    g["w"] = g.wtssps.fillna(g.wtssall)
    g = g[(g.w > 0) & g.polviews.notna()]
    g["ideo"] = pd.cut(g.polviews, [0, 3, 4, 7], labels=["lib", "mod", "con"])
    rows = []
    for grp, q0 in [("all", g), ("ba", g[g.degree >= 3])]:
        for y, q in q0.groupby("year"):
            t = q.groupby("ideo", observed=True).w.sum(); t = t / t.sum()
            rows.append(dict(kind="share", group=grp, x=y, lib=t["lib"], mod=t["mod"], con=t["con"], n=len(q)))
    f = g[g.age.between(40, 59) & g.childs.notna()].copy()
    f["dec"] = f.year // 10 * 10
    for d, q in f.groupby("dec"):
        m = q.groupby("ideo", observed=True).apply(lambda x: np.average(x.childs, weights=x.w))
        rows.append(dict(kind="fert", group="all", x=d, lib=m["lib"], mod=m["mod"], con=m["con"], n=len(q)))
    res = pd.DataFrame(rows)
    res.to_csv(CACHE, index=False)
    return res


def project(p0, s, gens=4):
    p, out = p0.copy(), [p0.copy()]
    for _ in range(gens):
        b = p * TFR; b /= b.sum()
        p = s * b + (1 - s) * p0
        out.append(p.copy())
    return np.array(out)


def main():
    res = compute() if ("--recompute" in sys.argv or not CACHE.exists()) else pd.read_csv(CACHE)
    pal = pb.apply()
    INK, INK2, MUTED, GRID = pal["INK"], pal["INK2"], pal["MUTED"], pal["GRID"]
    fig, axes = plt.subplots(1, 3, figsize=(15, 6.6), gridspec_kw=dict(width_ratios=[1.15, 0.9, 1.05]))
    fig.subplots_adjust(left=0.05, right=0.955, top=0.73, bottom=0.2, wspace=0.27)

    # A: conservative share over time
    ax = axes[0]
    S = res[res.kind == "share"]
    for grp, lab, ls, lw in [("all", "All adults", "-", 2.4), ("ba", "College grads", (0, (5, 2.5)), 2)]:
        d = S[S.group == grp].sort_values("x")
        ax.scatter(d.x, 100 * d.con, s=10, color=RED_P, alpha=0.3, lw=0)
        r = (100 * d.con).rolling(3, center=True, min_periods=2).mean()
        ax.plot(d.x, r, color=RED_P, ls=ls, lw=lw)
        ax.text(2025, r.iloc[-1], lab, fontsize=10, fontweight="bold", color=INK, va="center")
    ax.set_ylim(20, 50); ax.set_xlim(1972, 2024)
    ax.set_xticks([1975, 1985, 1995, 2005, 2015, 2024])
    ax.set_title("A   Share calling themselves conservative (%)", loc="left", fontsize=11.5,
                 fontweight="bold", color=INK, pad=10)

    # B: fertility gap by decade
    ax = axes[1]
    F = res[res.kind == "fert"].sort_values("x")
    xs = np.arange(len(F)); wd = 0.36
    ax.bar(xs - wd / 2, F.lib, wd, color=BLUE_P, label="Liberal")
    ax.bar(xs + wd / 2, F.con, wd, color=RED_P, label="Conservative")
    for i, (l, c) in enumerate(zip(F.lib, F.con)):
        ax.text(i + wd / 2, c + 0.05, f"{c:.1f}", ha="center", fontsize=8.6, color=INK)
        ax.text(i - wd / 2, l + 0.05, f"{l:.1f}", ha="center", fontsize=8.6, color=INK)
    ax.set_xticks(xs); ax.set_xticklabels([f"{int(x)}s" for x in F.x], fontsize=9.5)
    ax.set_ylim(0, 3.6)
    ax.text(4.9, 3.42, "Liberal", color=INK, fontsize=10, fontweight="bold", ha="right")
    ax.add_patch(plt.Rectangle((3.05, 3.43), 0.22, 0.13, color=BLUE_P, transform=ax.transData, clip_on=False))
    ax.text(4.9, 3.17, "Conservative", color=INK, fontsize=10, fontweight="bold", ha="right")
    ax.add_patch(plt.Rectangle((3.05, 3.18), 0.22, 0.13, color=RED_P, transform=ax.transData, clip_on=False))
    ax.set_title("B   Children per adult aged 40–59", loc="left", fontsize=11.5, fontweight="bold",
                 color=INK, pad=10)

    # C: projection
    ax = axes[2]
    last = S[(S.group == "all") & (S.x >= 2021)]
    p0 = np.array([np.average(last[k], weights=last.n) for k in ["lib", "mod", "con"]])
    yrs = 2025 + 30 * np.arange(5)
    pure = 100 * project(p0, 1.0)[:, 2]
    lo, hi = 100 * project(p0, 0.3)[:, 2], 100 * project(p0, 0.5)[:, 2]
    ax.fill_between(yrs, lo, hi, color=RED_P, alpha=0.18, lw=0)
    ax.plot(yrs, (lo + hi) / 2, color=RED_P, lw=2.4, marker="o", ms=4)
    ax.plot(yrs, pure, color=MUTED, lw=1.8, ls=(0, (5, 2.5)), marker="o", ms=3.5)
    ax.text(yrs[-1] + 4, pure[-1], f"Pure inheritance\n{pure[-1]:.0f}%", fontsize=9.6, color=INK,
            va="center", fontweight="bold")
    ax.text(yrs[-1] + 4, (lo[-1] + hi[-1]) / 2, f"Realistic\ninheritance\n{lo[-1]:.0f}–{hi[-1]:.0f}%",
            fontsize=9.6, color=INK, va="center", fontweight="bold")
    ax.set_ylim(20, 50); ax.set_xlim(2020, 2150)
    ax.set_xticks(yrs); ax.set_xticklabels([f"{y}" for y in yrs], fontsize=9.5)
    ax.set_xlabel("Generations of 30 years", fontsize=9.5, color=INK2)
    ax.set_title("C   Projected conservative share (%)", loc="left", fontsize=11.5, fontweight="bold",
                 color=INK, pad=10)

    gap = F.con.iloc[-1] - F.lib.iloc[-1]
    fig.text(0.04, 0.93, "Conservatives have more kids, but their share of Americans hasn't grown in 40 years",
             fontsize=17.5, fontweight="bold", color=INK)
    fig.text(0.04, 0.895,
             f"Conservatives aged 40–59 now have {gap:.1f} more children each than liberals, a gap that opened in the 1990s. "
             f"Yet about a third of adults have called themselves\nconservative since the 1980s, and fewer college grads do. "
             f"Children only partly inherit their parents' politics, so the gap moves the mix a few points, then stalls.",
             fontsize=11, color=INK2, va="top")
    foot = ("Source: General Social Survey 1974–2024; self-placed ideology on a 7-point scale (liberal 1–3, moderate 4, "
            "conservative 5–7). A: points are single surveys, lines 3-survey rolling means. B: children ever born.\n"
            "C: toy model. Each generation, children are born in proportion to share × fertility (GSS 2010–24: liberal 1.89, "
            "moderate 2.13, conservative 2.32) and keep their parent's ideology with probability s, otherwise\n"
            "taking it from today's adult mix. Pure inheritance s = 1; 'realistic' band s = 0.3–0.5, an assumption based "
            "on parent-child and twin studies of political ideology.")
    fig.text(0.04, 0.035, foot, fontsize=7.8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "ideology_fertility_trend_projection.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pal["SURFACE"])
    plt.close(fig)
    wm = NOTES / SUBDIR / (out.stem + "_wm.png")
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm, sep="\n")
    print("p0", p0.round(3), "pure", pure.round(1), "lo", lo.round(1), "hi", hi.round(1))


if __name__ == "__main__":
    main()
```
