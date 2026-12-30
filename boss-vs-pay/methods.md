# How common a bad boss is next to bad pay, and how much each goes with disliking a job (Pew 2023-2024)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-30.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/boss-vs-pay/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `boss_vs_pay_chart.py`

```text
Chart: how common a bad boss is next to bad pay, and how much each goes with disliking the job (Pew, 2023-2024).

DATA. Pew Research Center American Trends Panel: Wave 121 (6-12 Feb 2023), Wave 157 (Oct 2024) and Wave 131
(17-23 Jul 2023). https://www.pewresearch.org/datasets/ Respondent-level files, survey weights WEIGHT_Wxxx.

SAMPLE. Panels A and B: W121 and W157 pooled, workers who were asked about their manager (not self-employed) and
answered the overall job satisfaction question. Each wave's weights are scaled to give the waves equal total weight.
Panel C: W131 workers who have a manager and rated them.

PANEL A. Share "not too" or "not at all" satisfied with each of the nine aspects asked in both waves, among those who
answered that aspect.

PANEL B. Weighted linear probability model. Outcome: "not too" or "not at all" satisfied with the job overall.
Predictors: dissatisfied with each of the nine aspects (0/1, all entered together), age group, education, family income
tier, gender and wave. Plotted: percentage points added by each aspect, 90% intervals, robust (HC1) errors.
The public files do not carry a shared person ID, so anyone who answered both waves cannot be matched.

PANEL C. "How would you rate your direct manager or supervisor as someone to work for?", five answers.
```

### `pew_boss_vs_pay_2023_check.py`

```text
Second-year check on boss vs pay (Pew ATP W121, Feb 2023; W157, Oct 2024) and how workers rate bosses (W131, Jul 2023).

W121 did not carry W157's "likely to look for a new job" item, so both waves are compared on an outcome they share:
being not too / not at all satisfied with the job overall. Weighted linear probability model on dissatisfaction with
the nine aspects asked in both waves, plus age, education, income tier and gender. Associations, not effects.
```

## Results

### `boss_vs_pay_aspects.csv`

| aspect | pct_dissatisfied | pp_added | lo90 | hi90 |
|---|---|---|---|---|
| Commute | 15.900 | 3.100 | 0.800 | 5.400 |
| Promotion chances | 35.800 | 3.300 | 1.600 | 5.000 |
| Feedback from boss | 20.100 | 3.400 | 1.000 | 5.900 |
| Benefits | 22.800 | 3.600 | 1.500 | 5.700 |
| Training | 22.800 | 8.500 | 6.200 | 10.800 |
| Pay | 27.800 | 9.100 | 7.100 | 11.100 |
| Coworkers | 6.100 | 10.600 | 6.200 | 14.900 |
| Boss | 11.300 | 11.100 | 7.700 | 14.500 |
| Daily tasks | 11.500 | 36.000 | 32.300 | 39.800 |

### `boss_ratings_2023.csv`

| rating | pct |
|---|---|
| Excellent | 26.600 |
| Very good | 28.200 |
| Good | 25.600 |
| Fair | 12.900 |
| Poor | 6.700 |

## Notes and caveats

- These are workers' feelings about jobs they still hold, not records of who quit. People who already left a bad boss are not in the data, which probably understates how common bad bosses are.
- "Unhappy with their boss" means "not too" or "not at all" satisfied with "your relationship with your manager or supervisor".
- Panel B shows associations. Someone in a bad mood about work may mark everything down, and unmeasured things (workload, the firm itself) could drive several answers at once.
- The nine aspects overlap, so each figure is the extra dissatisfaction linked to that aspect with the other eight held constant.
- Some people may have answered both the 2023 and 2024 surveys. The public files do not share an ID, so they cannot be matched, and the intervals may be slightly too narrow.
- The two years were also run separately and agree: boss +11.6 (2023) and +10.8 (2024) points, pay +9.0 and +8.9.
- Commute was often skipped, probably mostly by people who work from home. A skipped aspect counts as not dissatisfied in panel B.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `boss_vs_pay_chart.py`

```python
"""Chart: how common a bad boss is next to bad pay, and how much each goes with disliking the job (Pew, 2023-2024).

DATA. Pew Research Center American Trends Panel: Wave 121 (6-12 Feb 2023), Wave 157 (Oct 2024) and Wave 131
(17-23 Jul 2023). https://www.pewresearch.org/datasets/ Respondent-level files, survey weights WEIGHT_Wxxx.

SAMPLE. Panels A and B: W121 and W157 pooled, workers who were asked about their manager (not self-employed) and
answered the overall job satisfaction question. Each wave's weights are scaled to give the waves equal total weight.
Panel C: W131 workers who have a manager and rated them.

PANEL A. Share "not too" or "not at all" satisfied with each of the nine aspects asked in both waves, among those who
answered that aspect.

PANEL B. Weighted linear probability model. Outcome: "not too" or "not at all" satisfied with the job overall.
Predictors: dissatisfied with each of the nine aspects (0/1, all entered together), age group, education, family income
tier, gender and wave. Plotted: percentage points added by each aspect, 90% intervals, robust (HC1) errors.
The public files do not carry a shared person ID, so anyone who answered both waves cannot be matched.

PANEL C. "How would you rate your direct manager or supervisor as someone to work for?", five answers.
"""
import subprocess
import sys
from pathlib import Path
import numpy as np
import pandas as pd
import pyreadstat
import statsmodels.api as sm
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
U = HERE.parent / "us_public_data/pew/atp"
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
OUT, WM = NOTES / "Unwatermarked graphs/boss_vs_pay.png", NOTES / "boss_vs_pay_wm.png"
ITEMS = dict(a="Benefits", b="Pay", c="Promotion chances", d="Training", e="Coworkers", f="Boss", g="Feedback from boss",
             h="Daily tasks", i="Commute")
DEMO = ["F_AGECAT", "F_EDUCCAT", "F_INC_TIER2", "F_GENDER"]


def load(wv):
    return pyreadstat.read_sav(next(U.glob(f"W{wv}*/**/*.sav")))[0]


def main():
    parts = []
    for wv in (121, 157):
        d = load(wv)
        d = d[d[f"JOBSAT_W{wv}"].between(1, 5) & d[f"WORKSATIS_f_W{wv}"].notna()]
        q = pd.DataFrame({n: d[f"WORKSATIS_{k}_W{wv}"].where(d[f"WORKSATIS_{k}_W{wv}"].between(1, 5)) for k, n in ITEMS.items()})
        q["y"], q["w"], q["wave"] = d[f"JOBSAT_W{wv}"] >= 4, d[f"WEIGHT_W{wv}"] / d[f"WEIGHT_W{wv}"].sum(), wv
        parts.append(q.join(d[DEMO]))
    q = pd.concat(parts, ignore_index=True)
    names = list(ITEMS.values())
    bad = (q[names] >= 4).astype(float)
    X = bad.join(pd.get_dummies(q[DEMO + ["wave"]].astype(str), drop_first=True).astype(float))
    m = sm.WLS(q.y.astype(float), sm.add_constant(X), weights=q.w).fit(cov_type="HC1")
    ci = m.conf_int(alpha=.10)
    t = pd.DataFrame({"pct_dissatisfied": [100 * np.average(bad.loc[q[n].notna(), n], weights=q.w[q[n].notna()]) for n in names],
                      "pp_added": 100 * m.params[names].values, "lo90": 100 * ci.loc[names, 0].values,
                      "hi90": 100 * ci.loc[names, 1].values}, index=names).sort_values("pp_added")
    b = load(131)
    b = b[b.RATEM1_W131.between(1, 5)]
    rate = 100 * b.groupby("RATEM1_W131").WEIGHT_W131.sum() / b.WEIGHT_W131.sum()
    rate.index = ["Excellent", "Very good", "Good", "Fair", "Poor"]
    t.round(1).to_csv(HERE / "boss_vs_pay_aspects.csv", index_label="aspect")
    rate.round(1).rename("pct").to_csv(HERE / "boss_ratings_2023.csv", index_label="rating")
    dt = m.t_test(np.array([1.0 * (c == "Boss") - (c == "Pay") for c in m.params.index]))
    print(t.round(1), rate.round(1), f"n {len(q)}, W131 n {len(b)}",
          f"boss minus pay {100 * dt.effect[0]:.1f} pp, p={float(dt.pvalue):.2f}", sep="\n")

    pb.apply()
    fig = plt.figure(figsize=(12, 9), dpi=200)
    L, y = 0.035, np.arange(len(t))
    fig.text(L, 0.957, "A bad boss hurts about as much as bad pay, but far fewer workers have one", size=20, weight=700, va="center")
    fig.text(L, 0.918, "US workers who aren't self-employed. Dissatisfied means \"not too\" or \"not at all\" satisfied.",
             size=11.5, color=pb.INK2, va="center")
    col = [pb.RED if i == "Boss" else pb.NAVY if i == "Pay" else pb.MUTE for i in t.index]
    axA, axB = fig.add_axes([0.175, 0.335, 0.29, 0.49]), fig.add_axes([0.56, 0.335, 0.40, 0.49])
    fig.text(L, 0.865, "A  Share dissatisfied with their...", size=13.5, weight=700)
    fig.text(0.56, 0.865, "B  Added chance of disliking the job overall", size=13.5, weight=700)
    fig.text(0.56, 0.842, "percentage points, with the other eight held constant", size=10.5, color=pb.INK2)
    axA.barh(y, t.pct_dissatisfied, height=0.62, color=col)
    for i, p in enumerate(t.pct_dissatisfied):
        axA.text(p + .8, i, f"{p:.0f}%", va="center", weight=700, size=12)
    axA.set_yticks(y, t.index, size=12)
    axA.set_xlim(0, 42)
    axB.axvline(0, color=pb.MUTED, lw=1)
    axB.hlines(y, t.lo90, t.hi90, color=col, lw=2.4)
    axB.scatter(t.pp_added, y, s=95, color=col, zorder=3, edgecolor=pb.SURFACE, linewidth=1.5)
    for i, (p, h) in enumerate(zip(t.pp_added, t.hi90)):
        axB.text(h + 1, i, f"+{p:.0f}", va="center", weight=700, size=12)
    axB.set_yticks([])
    axB.set_xlim(-2, 47)
    for ax in (axA, axB):
        ax.grid(False)
        ax.set_xticks([])
        ax.set_ylim(-.6, len(t) - .4)

    fig.text(L, 0.262, "C  How workers rate their own boss as someone to work for", size=13.5, weight=700)
    axC = fig.add_axes([L, 0.155, 0.925, 0.08])
    left = 0
    for (k, p), c, tc in zip(rate.items(), [pb.NAVY_RAMP[2], pb.NAVY_RAMP[1], pb.NAVY_RAMP[0], pb.MUTE, pb.RED],
                             ["white", "white", pb.INK, pb.INK, "white"]):
        axC.barh(0, p, left=left, color=c, edgecolor=pb.SURFACE, linewidth=2, height=1)
        axC.text(left + p / 2, 0, f"{k}\n{p:.0f}%", ha="center", va="center", color=tc, weight=700, size=11.5, linespacing=1.35)
        left += p
    axC.set_xlim(0, 100)
    axC.axis("off")
    fig.text(L, 0.062, f"Source: Pew Research Center American Trends Panel. A and B: February 2023 and October 2024 surveys combined, "
             f"{len(q):,} responses. C: July 2023, {len(b):,} workers.\nLines in B are 90% intervals. Boss is \"your relationship "
             "with your manager or supervisor\". B shows what goes together, not proof of cause, and covers people\nstill in "
             "their jobs, not people who quit.", size=9.2, color=pb.MUTED, va="center", linespacing=1.5)
    fig.savefig(OUT)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(OUT), str(WM)], check=True)


if __name__ == "__main__":
    main()
```

### `pew_boss_vs_pay_2023_check.py`

```python
"""Second-year check on boss vs pay (Pew ATP W121, Feb 2023; W157, Oct 2024) and how workers rate bosses (W131, Jul 2023).

W121 did not carry W157's "likely to look for a new job" item, so both waves are compared on an outcome they share:
being not too / not at all satisfied with the job overall. Weighted linear probability model on dissatisfaction with
the nine aspects asked in both waves, plus age, education, income tier and gender. Associations, not effects.
"""
from pathlib import Path
import numpy as np
import pandas as pd
import pyreadstat
import statsmodels.api as sm
U = Path(__file__).resolve().parents[1] / "us_public_data/pew/atp"
N = dict(a="Benefits", b="Pay", c="Promotion", d="Training", e="Coworkers", f="Manager", g="Feedback", h="Daily tasks", i="Commute")
load = lambda pat: pyreadstat.read_sav(next(U.glob(pat)))[0]
for wv, pat in ((121, "W121*/**/*.sav"), (157, "W157*/**/*.sav")):
    d = load(pat)
    print(f"\nW{wv}: look-for-job items:", [c for c in d if "LOOK" in c.upper()])
    q = d[d[f"JOBSAT_W{wv}"].between(1, 5) & d[f"WORKSATIS_f_W{wv}"].notna()]
    w, y = q[f"WEIGHT_W{wv}"], (q[f"JOBSAT_W{wv}"] >= 4).astype(float)
    X = pd.DataFrame({l: q[f"WORKSATIS_{k}_W{wv}"].isin([4, 5]).astype(float) for k, l in N.items()})
    r = pd.DataFrame({"dissatisfied%": [100 * np.average(X[l], weights=w) for l in N.values()],
                      "job dissat if so%": [100 * np.average(y[X[l] == 1], weights=w[X[l] == 1]) for l in N.values()]}, index=N.values())
    for v in ("F_AGECAT", "F_EDUCCAT", "F_INC_TIER2", "F_GENDER"):
        X = X.join(pd.get_dummies(q[v], prefix=v, drop_first=True).astype(float))
    m = sm.WLS(y, sm.add_constant(X), weights=w).fit(cov_type="HC1")
    r["pp"], r["lo"], r["hi"] = 100 * m.params, 100 * m.conf_int()[0], 100 * m.conf_int()[1]
    print("n", len(q), "job dissatisfied %", round(100 * np.average(y, weights=w), 1)); print(r.round(1).sort_values("pp"))
d = load("W131*/**/*.sav"); q = d[d.RATEM1_W131.between(1, 5)]
print("\nW131 n", len(q), "boss rating %", (100 * q.groupby("RATEM1_W131").WEIGHT_W131.sum() / q.WEIGHT_W131.sum()).round(1).to_dict())
```
