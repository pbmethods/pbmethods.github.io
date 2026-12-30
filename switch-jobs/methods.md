# Why US college graduates switch employers, and how often pay is a reason by occupation (NSCG 2023)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-30.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/switch-jobs/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `switch_reasons_chart.py`

```text
Chart: why US college graduates switched employers, 2021-2023, and how often pay was a reason by occupation.

DATA. National Survey of College Graduates 2023 public use file (NSF/NCSES), epcg23.csv, 94,606 respondents, weight
WTSURVY. https://ncses.nsf.gov/explore-data/microdata/national-survey-college-graduates

SAMPLE. Working in both the week of 1 Feb 2021 and the week of 1 Feb 2023, with a different employer (EMSMI 3 or 4),
leaving out anyone who marked "laid off or job terminated" or "retired" as a reason (13,950 respondents).

MEASURE. Question B3, "Why did you change your employer or your job?", yes/no for each reason. Panel A: weighted share
saying yes to each. Panel B: weighted share saying yes to "Pay, promotion opportunities", by occupation in the 2023 job
(N3OCPRNG minor groups, combined as in GROUPS below). School-related reasons and "other" are in the CSV, not the chart.

UNCERTAINTY. 90% intervals: p +/- 1.645*sqrt(p(1-p)/n_eff), n_eff = (sum w)^2 / sum w^2. The STEM vs non-STEM gap is
also computed after reweighting the non-STEM group to the STEM age-by-sex mix.
```

## Results

### `switch_reasons_all.csv`

| reason | n | n_eff | pct | moe90 |
|---|---|---|---|---|
| Pay or promotion | 13950.000 | 1633.000 | 71.400 | 1.800 |
| Working conditions | 13950.000 | 1633.000 | 64.400 | 1.900 |
| Location | 13950.000 | 1633.000 | 43.200 | 2.000 |
| Career interests | 13950.000 | 1633.000 | 39.000 | 2.000 |
| Family | 13950.000 | 1633.000 | 19.200 | 1.600 |
| School | 13950.000 | 1633.000 | 11.300 | 1.300 |
| Other | 13950.000 | 1633.000 | 4.000 | 0.800 |

### `switch_reasons_pay_by_job.csv`

| occupation | n | n_eff | pct | moe90 | stem |
|---|---|---|---|---|---|
| Arts and humanities | 234.000 | 49.000 | 68.200 | 11.000 | False |
| Business and finance staff | 1254.000 | 152.000 | 85.300 | 4.700 | False |
| College teachers | 335.000 | 37.000 | 63.400 | 13.000 | False |
| Computing and math | 2085.000 | 572.000 | 83.000 | 2.600 | True |
| Engineers | 1627.000 | 441.000 | 76.900 | 3.300 | True |
| Health | 1876.000 | 427.000 | 63.300 | 3.800 | False |
| K-12 teachers | 486.000 | 44.000 | 44.400 | 12.300 | False |
| Life and physical scientists | 892.000 | 272.000 | 73.100 | 4.400 | True |
| Other managers | 804.000 | 126.000 | 69.600 | 6.700 | False |
| Other non-STEM jobs | 1616.000 | 264.000 | 68.500 | 4.700 | False |
| Other science-related jobs | 125.000 | 12.000 | 84.200 | 17.500 | False |
| STEM managers | 387.000 | 100.000 | 79.700 | 6.600 | True |
| STEM technicians | 680.000 | 39.000 | 66.600 | 12.500 | True |
| Sales and marketing | 618.000 | 113.000 | 80.100 | 6.200 | False |
| Social scientists | 364.000 | 93.000 | 74.100 | 7.500 | False |
| Social services | 567.000 | 108.000 | 72.300 | 7.100 | False |
| All STEM | 5671.000 | 816.000 | 77.900 | 2.400 |  |
| All non-STEM | 8279.000 | 1149.000 | 69.900 | 2.200 |  |

## Notes and caveats

- College graduates only, and only people working in both the week of 1 Feb 2021 and the week of 1 Feb 2023. Those years were an unusually strong job market for quitting.
- Reasons are self-reported after the move. People could tick several, so shares add to more than 100%, and the survey does not say which reason mattered most.
- The option is worded "Pay, promotion opportunities", so pay and promotion cannot be separated.
- No option mentions a boss. "Working conditions" is described as hours, equipment and working environment.
- Occupation is the job held in 2023, after the move, not the job that was left.
- STEM here means computing, math, engineering, life and physical science, plus STEM managers and technicians. Health workers, social scientists and teachers (including science teachers) are counted as non-STEM. Using NSF's own science and engineering occupations instead gives a similar figure (79% citing pay).
- Error bars are 90% intervals from the Kish effective sample size. They approximate the survey's design and are wide for teachers, technicians and arts occupations.
- "Other science-related jobs" (125 respondents, effective sample 12) is left off the chart as too small, but counts in the totals.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `switch_reasons_chart.py`

```python
"""Chart: why US college graduates switched employers, 2021-2023, and how often pay was a reason by occupation.

DATA. National Survey of College Graduates 2023 public use file (NSF/NCSES), epcg23.csv, 94,606 respondents, weight
WTSURVY. https://ncses.nsf.gov/explore-data/microdata/national-survey-college-graduates

SAMPLE. Working in both the week of 1 Feb 2021 and the week of 1 Feb 2023, with a different employer (EMSMI 3 or 4),
leaving out anyone who marked "laid off or job terminated" or "retired" as a reason (13,950 respondents).

MEASURE. Question B3, "Why did you change your employer or your job?", yes/no for each reason. Panel A: weighted share
saying yes to each. Panel B: weighted share saying yes to "Pay, promotion opportunities", by occupation in the 2023 job
(N3OCPRNG minor groups, combined as in GROUPS below). School-related reasons and "other" are in the CSV, not the chart.

UNCERTAINTY. 90% intervals: p +/- 1.645*sqrt(p(1-p)/n_eff), n_eff = (sum w)^2 / sum w^2. The STEM vs non-STEM gap is
also computed after reweighting the non-STEM group to the STEM age-by-sex mix.
"""
import subprocess
import sys
from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data/nscg/nscg2023.parquet"
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
OUT = NOTES / "Unwatermarked graphs/why_switch_jobs.png"
WM = NOTES / "why_switch_jobs_wm.png"
REASONS = {"CHPAY": "Pay or promotion", "CHCON": "Working conditions", "CHLOC": "Location", "CHCHG": "Career interests",
           "CHFAM": "Family", "CHSCH": "School", "CHOT": "Other"}
GROUPS = {  # label: (N3OCPRNG codes, is STEM)
    "Computing and math": (["11", "12"], True), "Engineers": (["51", "52", "53", "54", "55", "56", "57"], True),
    "Life and physical scientists": (["21", "22", "23", "31", "32", "33", "34"], True),
    "STEM managers": (["62"], True), "STEM technicians": (["64"], True),
    "Social scientists": (["41", "42", "43", "44", "45"], False), "Health": (["61"], False),
    "Other managers": (["71"], False), "Business and finance staff": (["72"], False),
    "Sales and marketing": (["76"], False), "Arts and humanities": (["77"], False), "Social services": (["75"], False),
    "K-12 teachers": (["63", "73"], False), "College teachers": (["18", "28", "38", "48", "58", "74"], False),
    "Other non-STEM jobs": (["78"], False), "Other science-related jobs": (["65"], False)}


def share(g, col):
    w = g.w
    n = w.sum() ** 2 / (w ** 2).sum()
    p = np.average(g[col] == "Y", weights=w)
    return dict(n=len(g), n_eff=round(n), pct=100 * p, moe90=164.5 * np.sqrt(p * (1 - p) / n))


def load():
    d = pd.read_parquet(DATA, columns=["EMSMI", "CHLAY", "CHRET", "WTSURVY", "N3OCPRNG", "AGE", "SEX_2023", *REASONS])
    d["w"], d["AGE"] = pd.to_numeric(d.WTSURVY), pd.to_numeric(d.AGE)
    v = d[d.EMSMI.astype(str).isin(["3", "4"]) & (d.CHLAY != "Y") & (d.CHRET != "Y")].copy()
    v["group"] = v.N3OCPRNG.astype(str).map({c: k for k, (cs, _) in GROUPS.items() for c in cs})
    assert v.group.notna().all()
    v["stem"] = v.group.map({k: s for k, (_, s) in GROUPS.items()})
    return v


def main():
    v = load()
    a = pd.DataFrame({r: share(v, c) for c, r in REASONS.items()}).T
    b = pd.DataFrame({k: share(g, "CHPAY") for k, g in v.groupby("group")}).T
    b["stem"] = [GROUPS[k][1] for k in b.index]
    s = {k: share(v[v.stem == k], "CHPAY") for k in (True, False)}
    a.round(1).to_csv(HERE / "switch_reasons_all.csv", index_label="reason")
    pd.concat([b, pd.DataFrame({"All STEM": s[True], "All non-STEM": s[False]}).T]).round(1).to_csv(
        HERE / "switch_reasons_pay_by_job.csv", index_label="occupation")
    v["cell"] = pd.cut(v.AGE, [0, 29, 39, 49, 120]).astype(str) + v.SEX_2023
    t = v[v.stem].groupby("cell").w.sum() / v[v.stem].w.sum()
    adj = 100 * sum(t[c] * np.average(g.CHPAY == "Y", weights=g.w) for c, g in v[~v.stem].groupby("cell") if c in t)
    print(a.round(1), b.round(1), f"STEM {s[True]}", f"non-STEM {s[False]}", f"non-STEM at STEM age/sex mix {adj:.1f}", sep="\n")

    pb.apply()
    fig = plt.figure(figsize=(12, 8.6), dpi=200)
    L = 0.035
    fig.text(L, 0.955, "Pay is the top reason graduates switch employers, especially in computing and finance",
             size=19, weight=700, va="center")
    fig.text(L, 0.915, "US college graduates who changed employer between February 2021 and February 2023, not counting "
             "layoffs and retirements. People could pick several reasons.", size=11.5, color=pb.INK2, va="center")
    axA = fig.add_axes([0.155, 0.13, 0.255, 0.69])
    axB = fig.add_axes([0.655, 0.13, 0.315, 0.69])
    fig.text(L, 0.86, "A  Reasons for switching", size=13.5, weight=700)
    fig.text(0.475, 0.86, "B  Share citing pay or promotion, by new job", size=13.5, weight=700)

    aa = a.drop(["School", "Other"]).sort_values("pct")
    axA.barh(range(len(aa)), aa.pct, height=0.6, color=[pb.RED if i == "Pay or promotion" else pb.MUTE for i in aa.index])
    for i, p in enumerate(aa.pct):
        axA.text(p + 1.5, i, f"{p:.0f}%", va="center", weight=700, size=13)
    axA.set_yticks(range(len(aa)), aa.index, size=12)

    bb = b.drop("Other science-related jobs").sort_values("pct")
    y = np.arange(len(bb))
    col = [pb.NAVY if k else pb.MUTE for k in bb.stem]
    axB.barh(y, bb.pct, height=0.64, color=col)
    axB.errorbar(bb.pct, y, xerr=bb.moe90, fmt="none", ecolor=pb.GRAYS[1], elinewidth=1.1, capsize=0)
    for yi, p, m in zip(y, bb.pct, bb.moe90):
        axB.text(p + m + 1.5, yi, f"{p:.0f}%", va="center", weight=700, size=11.5)
    axB.set_yticks(y, bb.index, size=11.5)
    for x, k, lab in ((0.655, True, "STEM"), (0.80, False, "Not STEM")):
        fig.patches.append(plt.Rectangle((x, 0.8295), 0.011, 0.0145, transform=fig.transFigure,
                                         color=pb.NAVY if k else pb.MUTE))
        fig.text(x + 0.016, 0.8365, f"{lab}: {s[k]['pct']:.0f}% overall", size=11, color=pb.INK2, va="center")
    for ax, hi in ((axA, 85), (axB, 100)):
        ax.set_xlim(0, hi)
        ax.grid(False)
        ax.set_xticks([])
        ax.margins(y=0.02)
    axA.set_ylim(-0.6, len(aa) - 0.4)
    axB.set_ylim(-0.6, len(bb) - 0.4)
    fig.text(L, 0.045, f"Source: National Survey of College Graduates 2023 (NSF), {len(v):,} employer switchers, weighted. "
             "Lines in panel B are 90% intervals. The survey asks about pay and promotion together\nand has no option for a "
             "bad boss. STEM is computing, math, engineering, life and physical science, and their managers and "
             "technicians; health and teaching are not included.", size=9.2, color=pb.MUTED, va="center", linespacing=1.5)
    fig.savefig(OUT)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(OUT), str(WM)], check=True)


if __name__ == "__main__":
    main()
```
