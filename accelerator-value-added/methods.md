# Startup accelerator value added (re-drawn from Baek & Hegde 2026, NBER w35063)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-06.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/accelerator-value-added/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `accelerator_value_added_chart.py`

```text
Most startup accelerators add negative value; the good ones speed up both exits and shutdowns.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pymupdf python notebooks/accelerators/accelerator_value_added_chart.py
Source: Baek & Hegde (2026), "Beyond Demo Day: Sorting and Value Added in Startup Accelerators", NBER Working Paper
  35063 (April 2026), https://www.nber.org/papers/w35063. Local copy: papers/w35063.pdf.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  accelerator_value_added.png   (+ accelerator_value_added.csv next to the _wm copy: every value plotted)

What the paper did. About 750,000 US startups founded 2001-2024 (Crunchbase via API, Sept 2025, linked to PitchBook
  via WRDS, July 2025, plus LinkedIn founder profiles) and 329 US accelerators with cohorts 2005-2022. Accelerator
  value added (AVA) is estimated with the teacher value-added model of Chetty, Friedman & Rockoff (2014; Stata `vam`,
  drift allowed over 9 years): the outcome is log venture funding raised within two years of entry (+$150k before
  logs, accelerator's own deal money excluded), conditional on the startup's pre-entry funding, founder traits
  (team size, women, serial, MBA, STEM, immigrant, university rank, experience), industry, state and year fixed
  effects. Non-accelerated startups enter as the benchmark (AVA = 0, "no accelerator"), entropy-balanced on
  observables. The authors validate AVA against admitted-vs-runner-up comparisons at one non-equity accelerator and
  with placebo tests on pre-entry funding momentum and classmates' funding.

Panel A. The paper's Figure 5(b): the distribution of AVA averaged across each accelerator's cohorts, 2005-2022, in
  millions of USD (the paper converts log AVA to dollars by multiplying mean post-accelerator funding by the
  exponentiated log AVA). I did not have the estimates, so the bars were read from the PDF's vector drawing
  (page 46): bar heights are exact to the drawing (every height is a multiple of 1/327 accelerators), and bin edges
  and the named accelerators' marker lines come from their x positions against the axis ticks (-0.5, 0, 0.5, 1),
  accurate to about +-$0.005M. The bin that straddles zero (-$0.023M to +$0.027M) is drawn split at zero.
  "About 80% of accelerators have negative value added" and "65% of startups joined value-destroying accelerators"
  are the paper's own numbers (Section 5.6; Figure B.7).

Panel B. Table 1: raw rates for non-accelerated startups (N = 589,578), and non-accelerated rate + the paper's
  adjusted difference for accelerated startups (N = 29,255; OLS with founding-year and state fixed effects only).
  Successful acquisition = an acquisition priced above twice total venture funding raised. These are descriptive:
  they mix who gets in with what the program does.

Panel C. Table 7, column 2 (all startup controls and fixed effects, N = 63,418 accelerated startups): each 1.0 log
  point of AVA adds 18.62 pp to the probability of a successful acquisition (mean 7.96%) and 12.39 pp to closure
  (mean 11.61%). The bars show the mean and the mean + 0.2 x coefficient; the paper describes a 0.2 log-point
  increase as "roughly the boost from joining Y Combinator relative to no accelerator". IPO (coefficient 0.46,
  SE 0.52) and patents (about zero) show no effect and are not drawn.
```

## Results

### `accelerator_value_added.csv`

| panel | item | lo | hi | value | unit |
|---|---|---|---|---|---|
| A | bin | -0.523 | -0.473 | 0.611 | % of accelerators |
| A | bin | -0.473 | -0.423 | 0.611 | % of accelerators |
| A | bin | -0.423 | -0.373 | 1.835 | % of accelerators |
| A | bin | -0.373 | -0.323 | 5.504 | % of accelerators |
| A | bin | -0.323 | -0.273 | 6.728 | % of accelerators |
| A | bin | -0.273 | -0.223 | 9.480 | % of accelerators |
| A | bin | -0.223 | -0.173 | 10.397 | % of accelerators |
| A | bin | -0.173 | -0.123 | 15.290 | % of accelerators |
| A | bin | -0.123 | -0.073 | 14.679 | % of accelerators |
| A | bin | -0.073 | -0.023 | 10.397 | % of accelerators |
| A | bin | -0.023 | 0.027 | 7.951 | % of accelerators |
| A | bin | 0.027 | 0.077 | 2.446 | % of accelerators |
| A | bin | 0.077 | 0.127 | 2.752 | % of accelerators |
| A | bin | 0.127 | 0.177 | 3.058 | % of accelerators |
| A | bin | 0.177 | 0.227 | 1.223 | % of accelerators |
| A | bin | 0.227 | 0.277 | 2.140 | % of accelerators |
| A | bin | 0.277 | 0.327 | 1.528 | % of accelerators |
| A | bin | 0.327 | 0.377 | 0.611 | % of accelerators |
| A | bin | 0.377 | 0.427 | 0.917 | % of accelerators |
| A | bin | 0.427 | 0.477 | 1.223 | % of accelerators |
| A | bin | 0.527 | 0.577 | 0.305 | % of accelerators |
| A | bin | 0.777 | 0.827 | 0.305 | % of accelerators |
| A | SOSV | -0.084 | -0.084 |  | AVA $M (marker) |
| A | IndieBio | -0.037 | -0.037 |  | AVA $M (marker) |
| A | 500 Global | -0.012 | -0.012 |  | AVA $M (marker) |
| A | MassChallenge | -0.009 | -0.009 |  | AVA $M (marker) |
| A | Endless Frontier Labs | 0.159 | 0.159 |  | AVA $M (marker) |
| A | ERA | 0.253 | 0.253 |  | AVA $M (marker) |
| A | Y Combinator | 0.429 | 0.429 |  | AVA $M (marker) |
| A | Techstars | 0.434 | 0.434 |  | AVA $M (marker) |
| B | Successful acquisition, not accelerated |  |  | 4.480 | % |
| B | Successful acquisition, accelerated |  |  | 9.600 | % |
| B | Closure, not accelerated |  |  | 7.950 | % |
| B | Closure, accelerated |  |  | 12.930 | % |
| C | Successful acquisition, mean |  |  | 7.960 | % |
| C | Successful acquisition, +0.2 log AVA |  |  | 11.680 | % |
| C | Closure, mean |  |  | 11.610 | % |
| C | Closure, +0.2 log AVA |  |  | 14.090 | % |

## Notes and caveats

# Caveats: accelerator value added chart

- **Not my estimates.** Every number comes from Baek & Hegde (2026), NBER Working Paper 35063, an unrefereed working
  paper. Panel A is re-drawn from the paper's Figure 5(b) by reading the bars out of the PDF's vector drawing; bar
  heights are exact to the drawing, x positions (bin edges, the named accelerators' values) to about +-$5k.
- **"Worse off" means less funding.** Value added is measured on one outcome: venture funding raised within two years
  of entering the accelerator, relative to comparable non-accelerated startups. It is not profit, survival or
  founder wealth. The paper shows it predicts acquisitions, employment, revenue and valuation, but the 80% figure is
  about funding.
- **Dollar conversion.** The paper converts log value added to dollars by multiplying mean post-accelerator funding
  by the exponentiated log value added; I keep their dollar axis as drawn.
- **Selection.** Value added comes from a teacher-value-added model that conditions on observables (prior funding,
  founder traits, industry, state, year). The authors validate it against admitted vs runner-up finalists at one
  non-equity accelerator and with placebo tests, but unobserved startup quality could still leak into it.
- **Panel B is descriptive.** Raw outcome rates with only founding-year and state adjustment: they mix selection and
  program effects. Panel C is the controlled estimate (Table 7, col. 2), scaled to 0.2 log points, which the paper
  calls roughly the Y Combinator boost relative to no accelerator.
- **Higher closure is not necessarily bad.** The paper reads it as "up or out": better programs help founders learn
  faster and shut weak ventures down sooner (Table 9).
- **Conflict of interest.** Hegde is founding director of Endless Frontier Labs, which the paper places in the right
  tail, and EFL funds Baek's position. The paper discloses this.
- **Coverage.** Crunchbase and PitchBook under-cover very small and non-venture startups; 2023-24 cohorts are excluded.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `accelerator_value_added_chart.py`

```python
"""Most startup accelerators add negative value; the good ones speed up both exits and shutdowns.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pymupdf python notebooks/accelerators/accelerator_value_added_chart.py
Source: Baek & Hegde (2026), "Beyond Demo Day: Sorting and Value Added in Startup Accelerators", NBER Working Paper
  35063 (April 2026), https://www.nber.org/papers/w35063. Local copy: papers/w35063.pdf.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  accelerator_value_added.png   (+ accelerator_value_added.csv next to the _wm copy: every value plotted)

What the paper did. About 750,000 US startups founded 2001-2024 (Crunchbase via API, Sept 2025, linked to PitchBook
  via WRDS, July 2025, plus LinkedIn founder profiles) and 329 US accelerators with cohorts 2005-2022. Accelerator
  value added (AVA) is estimated with the teacher value-added model of Chetty, Friedman & Rockoff (2014; Stata `vam`,
  drift allowed over 9 years): the outcome is log venture funding raised within two years of entry (+$150k before
  logs, accelerator's own deal money excluded), conditional on the startup's pre-entry funding, founder traits
  (team size, women, serial, MBA, STEM, immigrant, university rank, experience), industry, state and year fixed
  effects. Non-accelerated startups enter as the benchmark (AVA = 0, "no accelerator"), entropy-balanced on
  observables. The authors validate AVA against admitted-vs-runner-up comparisons at one non-equity accelerator and
  with placebo tests on pre-entry funding momentum and classmates' funding.

Panel A. The paper's Figure 5(b): the distribution of AVA averaged across each accelerator's cohorts, 2005-2022, in
  millions of USD (the paper converts log AVA to dollars by multiplying mean post-accelerator funding by the
  exponentiated log AVA). I did not have the estimates, so the bars were read from the PDF's vector drawing
  (page 46): bar heights are exact to the drawing (every height is a multiple of 1/327 accelerators), and bin edges
  and the named accelerators' marker lines come from their x positions against the axis ticks (-0.5, 0, 0.5, 1),
  accurate to about +-$0.005M. The bin that straddles zero (-$0.023M to +$0.027M) is drawn split at zero.
  "About 80% of accelerators have negative value added" and "65% of startups joined value-destroying accelerators"
  are the paper's own numbers (Section 5.6; Figure B.7).

Panel B. Table 1: raw rates for non-accelerated startups (N = 589,578), and non-accelerated rate + the paper's
  adjusted difference for accelerated startups (N = 29,255; OLS with founding-year and state fixed effects only).
  Successful acquisition = an acquisition priced above twice total venture funding raised. These are descriptive:
  they mix who gets in with what the program does.

Panel C. Table 7, column 2 (all startup controls and fixed effects, N = 63,418 accelerated startups): each 1.0 log
  point of AVA adds 18.62 pp to the probability of a successful acquisition (mean 7.96%) and 12.39 pp to closure
  (mean 11.61%). The bars show the mean and the mean + 0.2 x coefficient; the paper describes a 0.2 log-point
  increase as "roughly the boost from joining Y Combinator relative to no accelerator". IPO (coefficient 0.46,
  SE 0.52) and patents (about zero) show no effect and are not drawn.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
SN = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT, RAW = SN, SN / "Unwatermarked graphs"
NAME = "accelerator_value_added"
PDF = HERE.parent.parent / "papers" / "w35063.pdf"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID = pb.INK, pb.INK2, pb.MUTED, pb.GRID

# Named accelerators in Figure 5(b), matched to their marker line by the label set just right of each line.
NAMED = ["SOSV", "IndieBio", "500 Global", "MassChallenge", "Endless Frontier Labs", "ERA", "Y Combinator", "Techstars"]


def digitize():
    """Read Figure 5(b) from the PDF's vector drawing: bars and named-accelerator lines, in $M."""
    import fitz  # pymupdf

    page = fitz.open(PDF)[45]
    draws = page.get_drawings()
    ticks = sorted({round(d["rect"].x0, 2) for d in draws
                    if d.get("color") == (0.0, 0.0, 0.0) and d["rect"].width < 0.5 and 598 < d["rect"].y0 < 605})
    # axis ticks at -0.5, 0, 0.5, 1 (the 169.5 one is the y-axis itself)
    ticks = [t for t in ticks if t > 170][:4]
    x0, per = ticks[1], (ticks[3] - ticks[0]) / 1.5
    base = 598.34
    pct_per_pt = 5 / (598.34 - 534.79)
    bars = [(round((d["rect"].x0 - x0) / per, 4), round((d["rect"].x1 - x0) / per, 4),
             round((base - d["rect"].y0) * pct_per_pt, 3))
            for d in draws if d.get("fill") == (0.0, 0.0, 1.0) and 380 < d["rect"].y0 < 600]
    green = (0.3333300054073334, 0.4588199853897095, 0.18431000411510468)
    lines = sorted({round(d["rect"].x0, 1) for d in draws if d.get("color") == green and 380 < d["rect"].y0 < 610})
    marks = dict(zip(NAMED, [round((x - x0) / per, 3) for x in lines]))
    return sorted(bars), marks


def main():
    bars, marks = digitize()
    n_acc = round(100 / min(b[2] for b in bars))
    tot = sum(b[2] for b in bars)
    neg = sum(h for lo, hi, h in bars if hi <= 0) + sum(h * (-lo) / (hi - lo) for lo, hi, h in bars if lo < 0 < hi)
    print(f"bars sum to {tot:.1f}%, ~{n_acc} accelerators; area below zero {neg:.1f}% (paper: ~80%)")
    print(marks)

    # Panel B: Table 1. Panel C: Table 7 col 2, at +0.2 log AVA.
    acq0, clo0 = 4.48, 7.95
    acq1, clo1 = acq0 + 5.12, clo0 + 4.98
    acq_m, clo_m = 7.96, 11.61
    acq_v, clo_v = acq_m + 0.2 * 18.62, clo_m + 0.2 * 12.39

    rows = [dict(panel="A", item="bin", lo=lo, hi=hi, value=h, unit="% of accelerators") for lo, hi, h in bars]
    rows += [dict(panel="A", item=k, lo=v, hi=v, value=np.nan, unit="AVA $M (marker)") for k, v in marks.items()]
    rows += [dict(panel="B", item=i, lo=np.nan, hi=np.nan, value=v, unit="%") for i, v in [
        ("Successful acquisition, not accelerated", acq0), ("Successful acquisition, accelerated", acq1),
        ("Closure, not accelerated", clo0), ("Closure, accelerated", clo1)]]
    rows += [dict(panel="C", item=i, lo=np.nan, hi=np.nan, value=round(v, 2), unit="%") for i, v in [
        ("Successful acquisition, mean", acq_m), ("Successful acquisition, +0.2 log AVA", acq_v),
        ("Closure, mean", clo_m), ("Closure, +0.2 log AVA", clo_v)]]
    pd.DataFrame(rows).to_csv(OUT / f"{NAME}.csv", index=False)

    fig = plt.figure(figsize=(13, 11.2))
    gs = fig.add_gridspec(2, 2, left=0.085, right=0.97, top=0.84, bottom=0.14, hspace=0.42, wspace=0.28,
                          height_ratios=[1.35, 1])
    a = fig.add_subplot(gs[0, :])
    b, c = fig.add_subplot(gs[1, 0]), fig.add_subplot(gs[1, 1])

    fig.text(0.085, 0.955, "Four in five startup accelerators leave their startups with less funding than going it alone",
             fontsize=19, fontweight="bold", ha="left")
    fig.text(0.085, 0.922, "Value added by 329 US accelerators (2005–2022 cohorts) to the venture funding their "
             "startups raise in the two years after joining, net of who they admit.", fontsize=11.5, color=INK2)
    fig.text(0.085, 0.898, "65% of accelerated startups went through one that subtracted value. The good ones push "
             "startups to a decisive result faster: more big exits, and more shutdowns.", fontsize=11.5, color=INK2)

    # ---- A: distribution
    for lo, hi, h in bars:
        if hi <= 0:
            a.bar(lo, h, width=hi - lo, align="edge", color=pb.RED, ec=pb.SURFACE, lw=0.8)
        elif lo >= 0:
            a.bar(lo, h, width=hi - lo, align="edge", color=pb.MUTE, ec=pb.SURFACE, lw=0.8)
        else:
            a.bar(lo, h, width=-lo, align="edge", color=pb.RED, ec=pb.SURFACE, lw=0.8)
            a.bar(0, h, width=hi, align="edge", color=pb.MUTE, ec=pb.SURFACE, lw=0.8)
    a.axvline(0, color=INK, lw=1.4, zorder=4)
    a.text(0.008, 21.2, "No accelerator", fontsize=10.5, fontweight="bold", color=INK, va="center")
    a.text(-0.545, 13.2, "About 80% of\naccelerators\nbelow zero", fontsize=13, fontweight="bold", color=INK,
           ha="left", va="center", linespacing=1.15)
    a.text(0.62, 6.0, "A small right tail\nadds a lot", fontsize=11, color=INK2, ha="left", va="center")

    # named accelerators: short ticks at top of the axis with labels, stacked to avoid overlap
    lab_y = {"SOSV": 21.0, "IndieBio": 19.6, "500 Global": 18.2, "MassChallenge": 16.8,
             "Endless Frontier Labs": 13.4, "ERA": 11.9, "Y Combinator": 10.4, "Techstars": 8.9}
    for k, v in marks.items():
        y = lab_y[k]
        txt = f"{k}  {'+' if v >= 0 else '−'}${abs(v) * 1000:.0f}k"
        if v < 0:  # labels stacked left of the cluster, joined to their line by a short rule
            ym = y + 0.35
            a.plot([v, v], [0, ym], color=MUTED, lw=0.8, ls=(0, (2, 2)), zorder=3)
            a.plot([-0.098, v], [ym, ym], color=MUTED, lw=0.8, zorder=3)
            a.plot(v, ym, "o", ms=3.5, color=INK2, zorder=5)
            a.text(-0.104, ym, txt, fontsize=9.5, color=INK, ha="right", va="center")
        else:
            a.plot([v, v], [0, y - 0.45], color=MUTED, lw=0.8, ls=(0, (2, 2)), zorder=3)
            a.plot(v, y - 0.45, "o", ms=3.5, color=INK2, zorder=5)
            a.text(v + 0.008, y, txt, fontsize=9.5, color=INK, ha="left", va="bottom")
    a.set_xlim(-0.56, 0.86)
    a.set_ylim(0, 22.5)
    a.set_yticks([0, 5, 10, 15])
    a.set_yticklabels(["0", "5", "10", "15%"])
    xt = [-0.5, -0.25, 0, 0.25, 0.5, 0.75]
    a.set_xticks(xt)
    a.set_xticklabels([("−" if v < 0 else "+" if v > 0 else "") + f"${abs(v) * 1000:.0f}k" for v in xt])
    a.set_xlabel("Accelerator's value added to startup funding raised within 2 years ($, vs. no accelerator)",
                  color=INK2, fontsize=10)
    a.set_ylabel("Share of accelerators", color=INK2, fontsize=10)
    a.spines["left"].set_visible(False)
    a.grid(axis="x", visible=False)
    a.set_title("A  Accelerators by estimated value added", loc="left", fontsize=12.5, fontweight="bold", pad=10)

    # ---- B, C: paired bars
    def pairs(ax, vals, labels, title, sub):
        y = np.array([1.0, 0.0])
        h = 0.34
        for i, (v0, v1) in enumerate(vals):
            ax.barh(y[i] + h / 2 + 0.02, v0, height=h, color=pb.NAVY)
            ax.barh(y[i] - h / 2 - 0.02, v1, height=h, color=pb.GRAYS[2])
            for v, yy, lab in ((v0, y[i] + h / 2 + 0.02, labels[0]), (v1, y[i] - h / 2 - 0.02, labels[1])):
                ax.annotate(f"{v:.1f}%", (v, yy), xytext=(5, 0), textcoords="offset points", va="center",
                            fontsize=10.5, fontweight="bold")
                if i == 0:
                    ax.annotate(lab, (v, yy), xytext=(50, 0), textcoords="offset points", va="center",
                                fontsize=10, color=INK2)
        ax.set_yticks(y)
        ax.set_yticklabels(["Successful\nacquisition", "Shut down"], fontsize=11)
        ax.tick_params(axis="y", length=0)
        ax.set_xlim(0, 21)
        ax.set_xticks([0, 5, 10, 15])
        ax.set_xticklabels(["0", "5", "10", "15%"])
        ax.set_ylim(-0.55, 1.55)
        ax.spines["left"].set_visible(False)
        ax.grid(axis="y", visible=False)
        ax.set_title(title, loc="left", fontsize=12.5, fontweight="bold", pad=24)
        ax.text(0, 1.0, sub, transform=ax.transAxes, fontsize=9.8, color=INK2, va="bottom")

    pairs(b, [(acq0, acq1), (clo0, clo1)], ["Not accelerated", "Accelerated"],
          "B  Accelerated startups exit and fail more often",
          "Raw rates, adjusted for founding year and state only")
    pairs(c, [(acq_m, acq_v), (clo_m, clo_v)], ["Average accelerated startup", "With a YC-sized boost"],
          "C  Better accelerators raise both",
          "Effect of 0.2 log points more value added, with full controls")

    fig.text(0.085, 0.055,
             "Value added is a teacher-value-added style estimate: each accelerator's effect on log funding raised "
             "within 2 years of entry, conditional on the startup's prior funding, founders,", fontsize=9, color=MUTED)
    fig.text(0.085, 0.038,
             "industry, state and year; averaged over each accelerator's cohorts. Panel A re-drawn from the paper's "
             "Figure 5(b). Successful acquisition = sold for more than 2x the venture funding raised.",
             fontsize=9, color=MUTED)
    fig.text(0.085, 0.021,
             "Source: Baek & Hegde (2026), \"Beyond Demo Day\", NBER Working Paper 35063; ~750,000 US startups "
             "(Crunchbase, PitchBook, LinkedIn). Hegde directs Endless Frontier Labs.", fontsize=9, color=MUTED)

    raw = RAW / f"{NAME}.png"
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    print("wrote", raw)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw),
                    str(OUT / f"{NAME}_wm.png")], check=True)


if __name__ == "__main__":
    main()
```
