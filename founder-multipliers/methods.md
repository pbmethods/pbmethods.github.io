# Who founds companies: entrepreneur parents, elite colleges and state universities

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-21.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/founder-multipliers/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `founder_multipliers.py`

```text
How much more likely are you to found or own a business, by parents and by college? All figures are multiples (1x =
the comparison group in each panel), drawn on one shared log axis. They are associations, not causal effects, except
where noted. No figure adjusts for the talent, wealth or field of study of the students a college admits.

PANEL A, OWNING OR RUNNING A BUSINESS
- US rows cover white men aged 25-60, the paper's whole sample.
- US father: Guo & Leung 2021 (Quantitative Economics 12, 1347-1397; PSID), Table 2. 24.6% of sons whose father had an
  incorporated business own one themselves, vs 14.1% of sons of employees: 1.74x. With controls (Table 3, white male
  college graduates aged 25-60): +6.55 percentage points (SE 0.74).
- US elite college: same paper, Table 1. 12.3% of elite-college graduates vs 7.0% of other college graduates own an
  incorporated business (person-years): 1.76x. With controls: +4.16 points (SE 0.84). "Elite" there is a broad list.
- Sweden: Lindquist, Sol & van Praag, IZA DP 6740 (2012; published in the Journal of Labor Economics 2015), Table 3,
  column 1, whether the child was ever an entrepreneur. Own-birth children, either parent: +11.6 points = +61%.
  Adoptees: adoptive parent +8.4 points (SE 1.4) = +44%; biological parent +3.7 points (SE 1.5) = +19%. The adoptee
  split is the closest thing to a causal estimate on the chart. 95% intervals drawn = estimate +/- 1.96 SE, over the
  base rate implied by the paper's own percentages (11.6 / 0.61 = 19.0%).

PANEL B, VENTURE-BACKED FOUNDERS PER GRADUATE
- Founders: PitchBook 2025 undergraduate ranking (alumni whose company raised a venture round 1 Jan 2014 to 1 Sep 2025),
  as tabulated by Poets&Quants for Undergrads. A founder with two alma maters counts at both.
- Graduates: IPEDS Completions 2021-22 (C2022_A), bachelor's degrees, first majors, all fields (CIP 99).
- Rate = founders / bachelor's degrees in one year. This is an index, not a probability: the founders come from many
  graduating classes. Baseline (1x) = the nine flagship publics in Chetty, Deming & Friedman 2023 (Table A.1), pooled.
  Ivy-Plus = that paper's 12 colleges, pooled. The University of Georgia is not in PitchBook's top 100, so it is set to
  the 100th school's count (189), its maximum, which slightly understates the elite multiple.

PANEL C, REACHING UNICORN STATUS, GIVEN VENTURE FUNDING
- Ilya Strebulaev (Stanford), reported by Poets&Quants for Undergrads, Dec 2023: undergraduate college of 2,329 founders
  of US unicorns vs 1,807 founders of randomly selected venture-backed companies matched on year of first round. 1x = the
  average venture-backed founder. Only colleges named in that report are shown, and it lists top schools only. Stanford
  is 5.2% of unicorn founders vs 3.2% of the comparison (ratio 1.6); its 95% interval, computed here from those counts,
  is roughly 1.2x to 2.2x, so the ranking between these schools is not meaningful.
```

## Results

### `founder_multipliers.csv`

| panel | label | multiple | lo | hi |
|---|---|---|---|---|
| A | US men: father owned an incorporated business | 1.745 |  |  |
| A | US men: went to an elite college | 1.757 |  |  |
| A | Sweden: either parent an entrepreneur | 1.610 |  |  |
| A | Sweden, adoptees: parent who raised them | 1.442 | 1.297 | 1.586 |
| A | Sweden, adoptees: biological parent | 1.195 | 1.040 | 1.349 |
| B | All 12 Ivy-Plus colleges | 5.840 |  |  |
| B | MIT | 13.211 |  |  |
| B | Stanford | 12.183 |  |  |
| B | Harvard | 10.259 |  |  |
| B | Yale | 6.424 |  |  |
| B | UC Berkeley | 2.637 |  |  |
| B | Michigan | 1.354 |  |  |
| B | UT Austin | 1.053 |  |  |
| B | UCLA | 0.942 |  |  |
| C | Yale | 1.700 |  |  |
| C | MIT | 1.700 |  |  |
| C | Stanford | 1.600 |  |  |
| C | UC Berkeley | 1.500 |  |  |
| C | Harvard | 1.300 |  |  |
| C | Cornell | 1.300 |  |  |
| C | Illinois | 1.200 |  |  |

### `founders_per_graduate.csv`

| college | group | founders | ba_2022 | multiple |
|---|---|---|---|---|
| MIT | elite | 1131 | 1100 | 13.211 |
| Stanford | elite | 1519 | 1602 | 12.183 |
| Harvard | elite | 1355 | 1697 | 10.259 |
| Princeton | elite | 656 | 1257 | 6.706 |
| Yale | elite | 710 | 1420 | 6.424 |
| Penn | elite | 1206 | 2869 | 5.401 |
| Dartmouth | elite | 439 | 1050 | 5.372 |
| Duke | elite | 625 | 1850 | 4.341 |
| Brown | elite | 547 | 1677 | 4.191 |
| Columbia | elite | 671 | 2209 | 3.903 |
| Cornell | elite | 944 | 3781 | 3.208 |
| UC Berkeley | public | 1804 | 8789 | 2.637 |
| Chicago | elite | 313 | 1746 | 2.303 |
| Michigan | public | 845 | 8021 | 1.354 |
| Virginia | public | 460 | 4473 | 1.321 |
| North Carolina | public | 401 | 4883 | 1.055 |
| UT Austin | public | 850 | 10374 | 1.053 |
| UCLA | public | 679 | 9265 | 0.942 |
| Florida | public | 331 | 9703 | 0.438 |
| Ohio State | public | 288 | 11398 | 0.325 |
| Georgia | public | 189 | 8221 | 0.295 |

## Notes and caveats

- **Nothing on the college rows shows cause.** Elite colleges admit students who are already more able, richer and more
  ambitious. No US study was found that isolates the effect of attending one on founding a company.
- **Panel A's US rows are raw ratios.** With controls, the father effect (+6.6 points) is larger than the elite-college
  effect (+4.2 points), but the paper does not test that difference.
- **The three panels measure different things** (owning a business, raising venture money, reaching $1B) and use different
  comparison groups. Compare multiples within a panel; do not multiply across panels, because the groups do not match.
- **Panel B is an index.** Founders from many graduating classes are divided by one recent year's degrees. Colleges that
  grew since the founders graduated look slightly worse. Fields differ too: MIT is mostly STEM.
- **Panel B counts can double.** PitchBook counts a founder at every undergraduate school attended.
- **Panel C lists winners.** The source names only the top schools, so weak performers from either group are missing.
- **A related ranking gives different results.** Counting anyone who studied or worked at a school, Strebulaev's later
  tally puts the University of Cincinnati (3.3x) and Utah (3.2x) first, on small numbers. It is left out because it is
  not limited to undergraduates.
- PitchBook and Strebulaev figures were read from Poets&Quants articles, not the original data.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `founder_multipliers.py`

```python
"""How much more likely are you to found or own a business, by parents and by college? All figures are multiples (1x =
the comparison group in each panel), drawn on one shared log axis. They are associations, not causal effects, except
where noted. No figure adjusts for the talent, wealth or field of study of the students a college admits.

PANEL A, OWNING OR RUNNING A BUSINESS
- US rows cover white men aged 25-60, the paper's whole sample.
- US father: Guo & Leung 2021 (Quantitative Economics 12, 1347-1397; PSID), Table 2. 24.6% of sons whose father had an
  incorporated business own one themselves, vs 14.1% of sons of employees: 1.74x. With controls (Table 3, white male
  college graduates aged 25-60): +6.55 percentage points (SE 0.74).
- US elite college: same paper, Table 1. 12.3% of elite-college graduates vs 7.0% of other college graduates own an
  incorporated business (person-years): 1.76x. With controls: +4.16 points (SE 0.84). "Elite" there is a broad list.
- Sweden: Lindquist, Sol & van Praag, IZA DP 6740 (2012; published in the Journal of Labor Economics 2015), Table 3,
  column 1, whether the child was ever an entrepreneur. Own-birth children, either parent: +11.6 points = +61%.
  Adoptees: adoptive parent +8.4 points (SE 1.4) = +44%; biological parent +3.7 points (SE 1.5) = +19%. The adoptee
  split is the closest thing to a causal estimate on the chart. 95% intervals drawn = estimate +/- 1.96 SE, over the
  base rate implied by the paper's own percentages (11.6 / 0.61 = 19.0%).

PANEL B, VENTURE-BACKED FOUNDERS PER GRADUATE
- Founders: PitchBook 2025 undergraduate ranking (alumni whose company raised a venture round 1 Jan 2014 to 1 Sep 2025),
  as tabulated by Poets&Quants for Undergrads. A founder with two alma maters counts at both.
- Graduates: IPEDS Completions 2021-22 (C2022_A), bachelor's degrees, first majors, all fields (CIP 99).
- Rate = founders / bachelor's degrees in one year. This is an index, not a probability: the founders come from many
  graduating classes. Baseline (1x) = the nine flagship publics in Chetty, Deming & Friedman 2023 (Table A.1), pooled.
  Ivy-Plus = that paper's 12 colleges, pooled. The University of Georgia is not in PitchBook's top 100, so it is set to
  the 100th school's count (189), its maximum, which slightly understates the elite multiple.

PANEL C, REACHING UNICORN STATUS, GIVEN VENTURE FUNDING
- Ilya Strebulaev (Stanford), reported by Poets&Quants for Undergrads, Dec 2023: undergraduate college of 2,329 founders
  of US unicorns vs 1,807 founders of randomly selected venture-backed companies matched on year of first round. 1x = the
  average venture-backed founder. Only colleges named in that report are shown, and it lists top schools only. Stanford
  is 5.2% of unicorn founders vs 3.2% of the comparison (ratio 1.6); its 95% interval, computed here from those counts,
  is roughly 1.2x to 2.2x, so the ranking between these schools is not meaningful.
"""
import math, subprocess, sys, zipfile
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE, ROOT = Path(__file__).parent, Path(__file__).parents[2]
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
ELITE, PUBLIC, PARENT = pb.RED, pb.NAVY, pb.GRAYS[1]

# name: (IPEDS unit id, PitchBook undergraduate founders)
IVY_PLUS = {"Brown": (217156, 547), "Columbia": (190150, 671), "Cornell": (190415, 944), "Dartmouth": (182670, 439),
            "Duke": (198419, 625), "Harvard": (166027, 1355), "MIT": (166683, 1131), "Princeton": (186131, 656),
            "Stanford": (243744, 1519), "Chicago": (144050, 313), "Penn": (215062, 1206), "Yale": (130794, 710)}
FLAGSHIP = {"Ohio State": (204796, 288), "UC Berkeley": (110635, 1804), "UCLA": (110662, 679), "Florida": (134130, 331),
            "Georgia": (139959, 189), "Michigan": (170976, 845), "North Carolina": (199120, 401),
            "UT Austin": (228778, 850), "Virginia": (234076, 460)}


def per_grad():
    with zipfile.ZipFile(ROOT / "notebooks/us_public_data/ipeds/raw/C2022_A.zip") as z:
        c = pd.read_csv(z.open(z.namelist()[0]), encoding="utf-8-sig", low_memory=False)
    c.columns = c.columns.str.strip()
    cip = pd.to_numeric(c.CIPCODE.astype(str).str.strip("'"), errors="coerce")
    ba = c[(c.AWLEVEL == 5) & (c.MAJORNUM == 1) & (cip == 99)].set_index("UNITID").CTOTALT
    d = pd.DataFrame([(n, g, f, ba[u]) for g, s in (("elite", IVY_PLUS), ("public", FLAGSHIP))
                      for n, (u, f) in s.items()], columns=["college", "group", "founders", "ba_2022"])
    pub = d[d.group == "public"]
    d["multiple"] = d.founders / d.ba_2022 / (pub.founders.sum() / pub.ba_2022.sum())
    e = d[d.group == "elite"]
    return d.sort_values("multiple", ascending=False), \
        e.founders.sum() / e.ba_2022.sum() / (pub.founders.sum() / pub.ba_2022.sum())


def rows():
    d, ivy = per_grad()
    m = d.set_index("college").multiple
    base = 11.6 / .61
    swe = lambda b, se=None: (1 + b / base, *((1 + (b - 1.96 * se) / base, 1 + (b + 1.96 * se) / base) if se else (None, None)))
    out = [("A", "US men: father owned an incorporated business", 24.6 / 14.1, None, None, PARENT),
           ("A", "US men: went to an elite college", 12.3 / 7.0, None, None, ELITE),
           ("A", "Sweden: either parent an entrepreneur", *swe(11.6), PARENT),
           ("A", "Sweden, adoptees: parent who raised them", *swe(8.4, 1.4), PARENT),
           ("A", "Sweden, adoptees: biological parent", *swe(3.7, 1.5), PARENT),
           ("B", "All 12 Ivy-Plus colleges", ivy, None, None, ELITE)]
    out += [("B", n, m[n], None, None, ELITE if n in IVY_PLUS else PUBLIC)
            for n in ("MIT", "Stanford", "Harvard", "Yale", "UC Berkeley", "Michigan", "UT Austin", "UCLA")]
    out += [("C", n, v, None, None, c) for n, v, c in
            [("Yale", 1.7, ELITE), ("MIT", 1.7, ELITE), ("Stanford", 1.6, ELITE), ("UC Berkeley", 1.5, PUBLIC),
             ("Harvard", 1.3, ELITE), ("Cornell", 1.3, ELITE), ("Illinois", 1.2, PUBLIC)]]
    d.round(3).to_csv(HERE / "founders_per_graduate.csv", index=False)
    r = pd.DataFrame(out, columns=["panel", "label", "multiple", "lo", "hi", "color"])
    r.drop(columns="color").round(3).to_csv(HERE / "founder_multipliers.csv", index=False)
    return r


BOX = dict(facecolor=pb.SURFACE, edgecolor="none", pad=2)
HEADS = {"A": ("A  Owning or running a business", "1x = father an employee; other college; no entrepreneur parent"),
         "B": ("B  Venture-backed founders per graduate", "1x = nine flagship state universities, pooled"),
         "C": ("C  Becoming a unicorn, once venture-backed", "1x = average venture-backed founder; unicorn = $1B+ valuation")}


def main():
    pb.apply()
    r = rows()
    fig = plt.figure(figsize=(11, 12.2))
    ax = fig.add_axes([.385, .135, .555, .715])
    y, yt = 0, []
    for p in "ABC":
        ax.text(-.61, y, HEADS[p][0], transform=ax.get_yaxis_transform(), fontsize=13, fontweight="bold", va="center", zorder=5, bbox=BOX)
        ax.text(-.61, y + .72, HEADS[p][1], transform=ax.get_yaxis_transform(), fontsize=10, color=pb.INK2, va="center", zorder=5, bbox=BOX)
        y += 1.75
        for _, q in r[r.panel == p].iterrows():
            ax.plot([1, q.multiple], [y, y], color=q.color, lw=3, solid_capstyle="butt", zorder=2)
            if pd.notna(q.lo):
                ax.plot([q.lo, q.hi], [y, y], color=q.color, lw=1.1, zorder=2)
                for e in (q.lo, q.hi):
                    ax.plot([e, e], [y - .16, y + .16], color=q.color, lw=1.1)
            ax.plot(q.multiple, y, "o", ms=10, color=q.color, mec=pb.SURFACE, mew=1.5, zorder=3)
            edge = q.hi if pd.notna(q.hi) else q.multiple
            ax.text(max(edge, 1) * 1.055, y, f"{q.multiple:.1f}x", va="center", fontsize=11.5, fontweight="bold")
            ax.text(-.02, y, q.label, transform=ax.get_yaxis_transform(), ha="right", va="center", fontsize=11.5,
                    fontweight="bold" if q.label.startswith("All 12") else "normal")
            y += 1
        y += .55
    ax.set_xscale("log"); ax.set_xlim(.9, 17); ax.set_ylim(y - .6, -.6)
    ax.set_xticks([1, 2, 4, 8, 16], ["1x", "2x", "4x", "8x", "16x"]); ax.minorticks_off(); ax.set_yticks([])
    ax.grid(axis="x", color=pb.GRID, lw=.8); ax.axvline(1, color=pb.INK2, lw=1.2, zorder=1)
    ax.set_xlabel("Multiple of the comparison group (log scale)", fontsize=10.5)
    fig.text(.03, .965, "Ivy-Plus colleges turn out six times the funded founders per grad.\nAfter funding, their edge mostly shrinks away",
             fontsize=18, fontweight="bold", va="top", linespacing=1.2)
    fig.text(.03, .908, "For simply owning a business, an entrepreneur father goes with as big a boost as an elite college.",
             fontsize=12, color=pb.INK2, va="top")
    fig.legend(handles=[Line2D([], [], marker="o", ls="", ms=9, color=c, label=l) for c, l in
                        ((ELITE, "Elite college"), (PUBLIC, "State university"), (PARENT, "Entrepreneur parent"))],
               loc="upper left", bbox_to_anchor=(.016, .892), ncol=3, frameon=False, fontsize=11, handletextpad=.2)
    fig.text(.03, .087,
             "Associations, not proof of cause: colleges pick ambitious students, and no college figure here removes that. Thin lines are 95% intervals where they can be computed.\n"
             "A: \"Elite\" is a broad list, and US figures are for incorporated businesses. B: founders funded 2014-2025 divided by 2021-22 bachelor's degrees, an index rather than\n"
             "a probability. C: only schools named in the source, which lists top performers; small differences between them are likely noise.\n"
             "Sources: Guo & Leung 2021 (PSID); Lindquist, Sol & van Praag 2012; PitchBook 2025 and Strebulaev 2023, both via Poets&Quants; IPEDS; Chetty, Deming & Friedman 2023\n"
             "(college groups).", fontsize=8.2, color=pb.MUTED, va="top", linespacing=1.4)
    raw, wm = OUT / "Unwatermarked graphs/founder_multipliers.png", OUT / "founder_multipliers_wm.png"
    fig.savefig(raw, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
    print(r.drop(columns="color").round(2).to_string())


if __name__ == "__main__":
    main()
```
