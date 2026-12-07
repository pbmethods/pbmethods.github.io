# Street vs elite psychopaths: incremental US harm per year (Monte Carlo Fermi model)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/psychopath-harm/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `psychopath_harm_sim.py`

```text
Street vs elite psychopaths: who does more incremental harm in the US? (Monte Carlo Fermi model)

Question
    Per year in the US, how much harm is attributable to psychopathy itself among (a) street offenders and
    (b) elites (senior corporate executives and finance principals)? Compared in aggregate and per psychopath.

Method
    Only *incremental* harm counts: harm a psychopath does beyond what a non-psychopath in the same role would
    do. We get it with the population attributable fraction,

        PAF(p, RR) = p (RR - 1) / (1 + p (RR - 1)),

    where p is psychopathy prevalence in the arm's population and RR is the risk ratio for the harmful
    behaviour (psychopath vs non-psychopath). Attributable harm = total harm pool x PAF x (1 - displacement),
    where displacement is the share that someone else would have done anyway (e.g. "scammers always exist").

    Street arm
        pool = social cost of US crime (victim tangible + intangible costs, criminal-justice costs; excludes
        private prevention spending), 90% range $0.8-2.0T/yr, scaled from McCollister et al. (2010) per-crime
        costs. p = 0.5-1.5% (Neumann & Hare 2008; Coid et al. 2009). RR = 8-30, consistent with psychopaths
        being ~15-25% of prisoners at ~1% prevalence. Displacement 0-15%.

    Elite arm
        Body: corporate fraud destroys ~1.6% of equity value a year (Dyck, Morse & Zingales 2024, Review of
        Accounting Studies; 95% CI 1.2-2.2%), applied to $55-70T of US listed equity. Only part of that is a
        social cost rather than a transfer (20-60%). Plus other elite misconduct (safety, consumer,
        environmental), $50-500B/yr. Incentive-gradient megaharms (leaded petrol, tobacco, asbestos) are
        excluded by design: no individual's psychopathy is the but-for cause.
        p = 1-4% (Babiak, Neumann & Hare 2010; n=203, non-random). RR = 1.5-5 (floored at 1). Displacement 10-60%.
        Tail: rare non-fraud "lone villain" mega-harms, Poisson rate 0.03-0.3/yr, size Pareto(xm=$5B,
        alpha 1.1-1.6) capped at $500B, with 10-50% of each attributable to the villain's psychopathy.
        Purdue Pharma is not in the base case (its net effect vs the counterfactual is disputed); it enters
        only as a sensitivity scenario.

    Uncertainty: ranges are 90% intervals of lognormals (uniform where marked). 200,000 draws, seed 20261207.
    Parameters are epistemic (fixed per draw); tail events are aleatory. The 10-year view keeps parameters
    fixed and draws Poisson(10 x rate) tail events.

    Second routes
        Street: share of homicide offenders who are psychopaths (15-30%, Woodworth & Porter 2002 range) vs the
        model's PAF; and Kiehl & Hoffman (2011) $250-460B benchmark (total, not incremental, crime by
        psychopaths at ~2000 crime levels).
        Elite: a catalogue of major US lone-villain frauds 2000-2025 (gross losses, approximate), annualised.

Outputs (runs/2026-12-07-psychopath-harm/): model_output.txt, sensitivity.csv, sim_summary.csv
Run:  uv run --with numpy,pandas python notebooks/psychopath_harm/psychopath_harm_sim.py
```

### `psychopath_harm_chart.py`

```text
Chart for psychopath_harm_sim.py: street vs elite psychopaths, incremental US harm per year.

Reads runs/2026-12-07-psychopath-harm/{sim_summary.csv, model_output.txt} (run the sim first), draws a
three-panel house-style chart, then watermarks it. Method: see psychopath_harm_sim.py's docstring.
Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/psychopath_harm/psychopath_harm_chart.py
```

## Results

### `sim_summary.csv`

|  | p5 | p50 | p95 | mean |
|---|---|---|---|---|
| street | 49748696998.356 | 129479107190.503 | 312562386075.701 | 148607572934.843 |
| elite | 2697636564.752 | 12395678238.255 | 43345235629.501 | 16391306006.910 |
| elite_body | 2556358628.271 | 11904652145.770 | 42036646167.223 | 15787598800.105 |
| elite_tail | 0.000 | 0.000 | 2946554249.134 | 603707206.805 |
| per_street | 25333.619 | 56741.344 | 121576.291 | 62938.228 |
| per_elite | 106765.594 | 439667.220 | 1350793.246 | 551127.069 |

### `sensitivity.csv`

| input | low | high | ratio_at_low | ratio_at_high | swing |
|---|---|---|---|---|---|
| RR_elite | 1.500 | 5.000 | 32.701 | 4.649 | 1.951 |
| p_elite | 0.010 | 0.040 | 20.133 | 5.525 | 1.293 |
| RR_street | 8.000 | 30.000 | 5.408 | 18.866 | 1.249 |
| p_street | 0.005 | 0.015 | 6.432 | 16.838 | 0.962 |
| C_street | 800000000000.000 | 2000000000000.000 | 6.671 | 16.676 | 0.916 |
| d_elite | 0.100 | 0.600 | 7.465 | 16.392 | 0.787 |
| s_fraud | 0.200 | 0.600 | 15.717 | 7.689 | 0.715 |
| O_elite | 50000000000.000 | 500000000000.000 | 13.702 | 6.817 | 0.698 |
| fraud_rate | 0.012 | 0.022 | 12.799 | 8.541 | 0.404 |
| d_street | 0.000 | 0.150 | 11.380 | 9.673 | 0.163 |
| equity | 55000000000000.000 | 70000000000000.000 | 11.395 | 9.714 | 0.160 |
| tail_rate | 0.030 | 0.300 | 10.823 | 9.967 | 0.082 |
| tail_attr | 0.100 | 0.500 | 10.775 | 10.317 | 0.043 |
| tail_alpha | 1.100 | 1.600 | 10.458 | 10.574 | 0.011 |
| N_elite | 1000000.000 | 2000000.000 | 10.526 | 10.526 | 0.000 |

## Notes and caveats

# Caveats: street vs elite psychopath harm

- **Incremental harm only.** Harm is counted only beyond what a non-psychopath in the same role would do
  (population attributable fraction). Total harm committed by psychopaths is much larger on both sides.
- **The elite inputs are the weakest.** Elite psychopathy prevalence (1-4%) rests mainly on one non-random
  study of 203 managers (Babiak et al. 2010), and no study measures the elite risk ratio for misconduct
  directly. These two inputs drive most of the uncertainty.
- **Scope choices decide a lot.** Excluded by design: incentive-gradient harms (leaded petrol, tobacco,
  asbestos) where no individual's psychopathy is the but-for cause; political leaders (including them would
  flip the result); Purdue Pharma (its net effect vs the counterfactual is disputed). Counting Purdue at
  10% psychopathy share of OxyContin's estimated contribution raises P(elite > street) from ~1% to ~22%.
- **Fraud is partly a transfer.** Only 20-60% of equity value lost to fraud is treated as social cost.
- **Displacement.** 10-60% of elite harm is assumed to happen anyway ("scammers always exist"); 0-15% for street crime.
- **US only, current crime levels.** Crime was much higher around 2000, when Kiehl & Hoffman's $250-460B
  estimate was made.
- **Psychopathy as a category** (PCL-R >= 30), not a continuous trait.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `psychopath_harm_sim.py`

```python
"""Street vs elite psychopaths: who does more incremental harm in the US? (Monte Carlo Fermi model)

Question
    Per year in the US, how much harm is attributable to psychopathy itself among (a) street offenders and
    (b) elites (senior corporate executives and finance principals)? Compared in aggregate and per psychopath.

Method
    Only *incremental* harm counts: harm a psychopath does beyond what a non-psychopath in the same role would
    do. We get it with the population attributable fraction,

        PAF(p, RR) = p (RR - 1) / (1 + p (RR - 1)),

    where p is psychopathy prevalence in the arm's population and RR is the risk ratio for the harmful
    behaviour (psychopath vs non-psychopath). Attributable harm = total harm pool x PAF x (1 - displacement),
    where displacement is the share that someone else would have done anyway (e.g. "scammers always exist").

    Street arm
        pool = social cost of US crime (victim tangible + intangible costs, criminal-justice costs; excludes
        private prevention spending), 90% range $0.8-2.0T/yr, scaled from McCollister et al. (2010) per-crime
        costs. p = 0.5-1.5% (Neumann & Hare 2008; Coid et al. 2009). RR = 8-30, consistent with psychopaths
        being ~15-25% of prisoners at ~1% prevalence. Displacement 0-15%.

    Elite arm
        Body: corporate fraud destroys ~1.6% of equity value a year (Dyck, Morse & Zingales 2024, Review of
        Accounting Studies; 95% CI 1.2-2.2%), applied to $55-70T of US listed equity. Only part of that is a
        social cost rather than a transfer (20-60%). Plus other elite misconduct (safety, consumer,
        environmental), $50-500B/yr. Incentive-gradient megaharms (leaded petrol, tobacco, asbestos) are
        excluded by design: no individual's psychopathy is the but-for cause.
        p = 1-4% (Babiak, Neumann & Hare 2010; n=203, non-random). RR = 1.5-5 (floored at 1). Displacement 10-60%.
        Tail: rare non-fraud "lone villain" mega-harms, Poisson rate 0.03-0.3/yr, size Pareto(xm=$5B,
        alpha 1.1-1.6) capped at $500B, with 10-50% of each attributable to the villain's psychopathy.
        Purdue Pharma is not in the base case (its net effect vs the counterfactual is disputed); it enters
        only as a sensitivity scenario.

    Uncertainty: ranges are 90% intervals of lognormals (uniform where marked). 200,000 draws, seed 20261207.
    Parameters are epistemic (fixed per draw); tail events are aleatory. The 10-year view keeps parameters
    fixed and draws Poisson(10 x rate) tail events.

    Second routes
        Street: share of homicide offenders who are psychopaths (15-30%, Woodworth & Porter 2002 range) vs the
        model's PAF; and Kiehl & Hoffman (2011) $250-460B benchmark (total, not incremental, crime by
        psychopaths at ~2000 crime levels).
        Elite: a catalogue of major US lone-villain frauds 2000-2025 (gross losses, approximate), annualised.

Outputs (runs/2026-12-07-psychopath-harm/): model_output.txt, sensitivity.csv, sim_summary.csv
Run:  uv run --with numpy,pandas python notebooks/psychopath_harm/psychopath_harm_sim.py
"""
from pathlib import Path

import numpy as np
import pandas as pd

SEED = 20261207
N = 200_000
Z90 = 1.6448536269514722
RUN = Path(__file__).resolve().parents[2] / "runs" / "2026-12-07-psychopath-harm"

ADULTS = 262e6

# name: (kind, low, high)   lognormal ranges are 90% intervals; uniform are bounds
PARAMS = {
    "C_street":   ("logn", 0.8e12, 2.0e12),   # $/yr
    "p_street":   ("logn", 0.005, 0.015),
    "RR_street":  ("logn", 8, 30),
    "d_street":   ("unif", 0.0, 0.15),
    "equity":     ("logn", 55e12, 70e12),     # $
    "fraud_rate": ("logn", 0.012, 0.022),     # share of equity destroyed per yr
    "s_fraud":    ("unif", 0.2, 0.6),
    "O_elite":    ("logn", 50e9, 500e9),      # $/yr
    "N_elite":    ("logn", 1.0e6, 2.0e6),
    "p_elite":    ("logn", 0.01, 0.04),
    "RR_elite":   ("logn", 1.5, 5.0),
    "d_elite":    ("unif", 0.1, 0.6),
    "tail_rate":  ("logn", 0.03, 0.3),        # events/yr
    "tail_alpha": ("unif", 1.1, 1.6),
    "tail_attr":  ("unif", 0.1, 0.5),
}
TAIL_XM, TAIL_CAP = 5e9, 500e9

# Approximate gross losses ($B) of US frauds with a plausible single driving villain, 2000-2025.
# Market-cap or investor-principal losses; rough, from public reporting. [assumed]
CASE_CATALOG = {
    "Enron (Skilling/Fastow)": 74, "WorldCom (Ebbers)": 180, "Madoff": 20, "Stanford": 7,
    "Petters": 3.7, "Theranos (Holmes)": 1, "FTX (Bankman-Fried)": 8, "Adelphia (Rigas)": 2.3,
}


def paf(p, rr):
    x = p * (rr - 1)
    return x / (1 + x)


def draw(kind, lo, hi, rng, n):
    if kind == "unif":
        return rng.uniform(lo, hi, n)
    mu, sig = (np.log(lo) + np.log(hi)) / 2, (np.log(hi) - np.log(lo)) / (2 * Z90)
    return rng.lognormal(mu, sig, n)


def median_of(kind, lo, hi):
    return (lo + hi) / 2 if kind == "unif" else float(np.sqrt(lo * hi))


def tail_draws(rate, alpha, attr, rng, years=1):
    """Attributable tail harm per draw over `years`: sum of Poisson events, each Pareto-sized, capped."""
    n_ev = rng.poisson(rate * years)
    total = np.zeros(len(rate))
    for k in range(1, n_ev.max() + 1 if n_ev.size and n_ev.max() > 0 else 1):
        idx = n_ev >= k
        u = rng.uniform(size=idx.sum())
        size = np.minimum(TAIL_XM * u ** (-1 / alpha[idx]), TAIL_CAP)
        total[idx] += size
    return total * attr


def model(v, rng, years=1):
    """v: dict of arrays. Returns dict of arrays ($ over `years`)."""
    # RR floored at 1: psychopathy is not assumed protective (lognormal draws can dip below 1)
    street_paf = paf(v["p_street"], np.maximum(v["RR_street"], 1.0))
    street = v["C_street"] * street_paf * (1 - v["d_street"]) * years
    pool_elite = v["equity"] * v["fraud_rate"] * v["s_fraud"] + v["O_elite"]
    elite_paf = paf(v["p_elite"], np.maximum(v["RR_elite"], 1.0))
    elite_body = pool_elite * elite_paf * (1 - v["d_elite"]) * years
    elite_tail = tail_draws(v["tail_rate"], v["tail_alpha"], v["tail_attr"], rng, years)
    elite = elite_body + elite_tail
    n_street = ADULTS * v["p_street"]
    n_elite = v["N_elite"] * v["p_elite"]
    return dict(street=street, elite=elite, elite_body=elite_body, elite_tail=elite_tail,
                street_paf=street_paf, elite_paf=elite_paf, pool_elite=pool_elite,
                per_street=street / years / n_street, per_elite=elite / years / n_elite,
                n_street=n_street, n_elite=n_elite)


def sample(rng, n=N, pin=None):
    v = {k: draw(*spec, rng, n) for k, spec in PARAMS.items()}
    for k, val in (pin or {}).items():
        v[k] = np.full(n, val)
    return v


def q(x, ps=(5, 50, 95)):
    return np.percentile(x, ps)


def fmt(x):
    return f"${x/1e9:,.0f}B" if abs(x) >= 1e9 else f"${x/1e3:,.0f}k"


def main():
    rng = np.random.default_rng(SEED)
    v = sample(rng)
    out = model(v, rng, years=1)
    out10 = model(v, rng, years=10)

    lines = []
    P = lines.append
    P(f"seed={SEED} N={N}")
    for k in ["street", "elite", "elite_body", "elite_tail"]:
        lo, md, hi = q(out[k])
        P(f"annual {k:11s} 5/50/95: {fmt(lo)} / {fmt(md)} / {fmt(hi)}   mean {fmt(out[k].mean())}")
    for k in ["per_street", "per_elite"]:
        lo, md, hi = q(out[k])
        P(f"{k:11s} per psychopath/yr 5/50/95: {fmt(lo)} / {fmt(md)} / {fmt(hi)}")
    for k in ["n_street", "n_elite"]:
        lo, md, hi = q(out[k])
        P(f"{k} 5/50/95: {lo:,.0f} / {md:,.0f} / {hi:,.0f}")
    ratio = out["street"] / np.maximum(out["elite"], 1.0)  # $1 floor: RR=1 draws give elite=0
    pratio = out["per_elite"] / np.maximum(out["per_street"], 1e-9)
    P(f"street/elite aggregate ratio 5/50/95: {q(ratio)[0]:.2f} / {q(ratio)[1]:.2f} / {q(ratio)[2]:.2f}")
    P(f"elite/street per-head ratio 5/50/95: {q(pratio)[0]:.2f} / {q(pratio)[1]:.2f} / {q(pratio)[2]:.2f}")
    P(f"P(elite > street), 1 year:  {np.mean(out['elite'] > out['street']):.3f}")
    P(f"P(elite > street), 10 years: {np.mean(out10['elite'] > out10['street']):.3f}")
    P(f"P(per-head elite > street): {np.mean(pratio > 1):.3f}")
    P(f"tail share of elite mean: {out['elite_tail'].mean()/out['elite'].mean():.3f}")
    P(f"street PAF 5/50/95: {q(out['street_paf'])[0]:.3f} / {q(out['street_paf'])[1]:.3f} / {q(out['street_paf'])[2]:.3f}")
    P(f"elite PAF 5/50/95: {q(out['elite_paf'])[0]:.3f} / {q(out['elite_paf'])[1]:.3f} / {q(out['elite_paf'])[2]:.3f}")

    # --- second routes
    # Street: homicide offenders who are psychopaths, 15-30% (excess share ~ share - p), vs PAF
    P("ROUTE2 street: psychopath share of homicide offenders 0.15-0.30 vs model PAF (median above);"
      " Kiehl & Hoffman total-crime benchmark $250-460B (2000-era crime, not incremental)")
    # Elite: case catalogue
    gross = sum(CASE_CATALOG.values()) * 1e9
    per_yr = gross / 26
    P(f"ROUTE2 elite: catalogue gross {fmt(gross)} over 2000-2025 = {fmt(per_yr)}/yr gross;"
      f" x social share 0.2-0.6 = {fmt(per_yr*0.2)}-{fmt(per_yr*0.6)}/yr (total harm by these villains,"
      f" an upper bound on their incremental harm, lower bound on all elite psychopath harm)")
    body_fraud_attr = v["equity"] * v["fraud_rate"] * v["s_fraud"] * out["elite_paf"] * (1 - v["d_elite"])
    P(f"model fraud-only attributable 5/50/95: {' / '.join(fmt(x) for x in q(body_fraud_attr))}")

    # --- scenarios
    def scen(name, pin=None, extra_elite=0.0, years=1):
        r = np.random.default_rng(SEED + 1)
        vv = sample(r, 50_000, pin)
        o = model(vv, r, years)
        e = o["elite"] + extra_elite * years
        P(f"SCENARIO {name}: street med {fmt(np.median(o['street']))}, elite med {fmt(np.median(e))},"
          f" P(elite>street) {np.mean(e > o['street']):.3f}")
    scen("base")
    scen("elite-favourable (p_elite 4%, RR_elite 5, d_elite 0.1)",
         dict(p_elite=0.04, RR_elite=5.0, d_elite=0.1))
    # Purdue: opioid burden ~$1.5T/yr; Alpert et al. imply ~45% of opioid deaths due to OxyContin exposure;
    # psychopathy-specific share of that 5-20% (another firm/ doctors' demand fills most of it).
    # Use 1.5T * 0.45 * 0.1 = ~$68B/yr as an add-on.
    scen("Purdue counted (+$68B/yr elite)", extra_elite=1.5e12 * 0.45 * 0.10)
    scen("street-unfavourable (C_street 0.8T, p 0.5%, RR 8)", dict(C_street=0.8e12, p_street=0.005, RR_street=8))

    text = "\n".join(lines)
    print(text)
    RUN.mkdir(parents=True, exist_ok=True)
    (RUN / "model_output.txt").write_text(text + "\n")

    # --- one-at-a-time sensitivity: pin each input at its 5th/95th pct (others vary); report median ratio
    rows = []
    for k, (kind, lo, hi) in PARAMS.items():
        meds = []
        for val in (lo, hi):
            r = np.random.default_rng(SEED + 2)
            o = model(sample(r, 50_000, {k: val}), r)
            meds.append(np.median(o["street"] / np.maximum(o["elite"], 1.0)))
        rows.append(dict(input=k, low=lo, high=hi, ratio_at_low=meds[0], ratio_at_high=meds[1],
                         swing=abs(np.log(meds[1] / meds[0]))))
    sens = pd.DataFrame(rows).sort_values("swing", ascending=False)
    sens.to_csv(RUN / "sensitivity.csv", index=False)
    print(sens.to_string(index=False))

    summ = pd.DataFrame({k: q(out[k]) for k in ["street", "elite", "elite_body", "elite_tail",
                                                 "per_street", "per_elite"]}, index=["p5", "p50", "p95"]).T
    summ["mean"] = [out[k].mean() for k in summ.index]
    summ.to_csv(RUN / "sim_summary.csv")
    # also save the draws for the chart (thinned)
    pd.DataFrame({k: out[k][:20000] for k in ["street", "elite", "per_street", "per_elite"]}).to_parquet(
        RUN / "draws.parquet")


if __name__ == "__main__":
    main()
```

### `psychopath_harm_chart.py`

```python
"""Chart for psychopath_harm_sim.py: street vs elite psychopaths, incremental US harm per year.

Reads runs/2026-12-07-psychopath-harm/{sim_summary.csv, model_output.txt} (run the sim first), draws a
three-panel house-style chart, then watermarks it. Method: see psychopath_harm_sim.py's docstring.
Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/psychopath_harm/psychopath_harm_chart.py
"""
import os
import re
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

RUN = Path(__file__).resolve().parents[2] / "runs" / "2026-12-07-psychopath-harm"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT = NOTES / "Unwatermarked graphs" / "Psychopathy" / "psychopath_harm_street_vs_elite.png"
OUT_WM = NOTES / "Psychopathy" / "psychopath_harm_street_vs_elite_wm.png"

pb.apply()
summ = pd.read_csv(RUN / "sim_summary.csv", index_col=0)
text = (RUN / "model_output.txt").read_text()
scen = {m.group(1): float(m.group(2)) for m in re.finditer(r"SCENARIO ([^:]+):.*P\(elite>street\) ([\d.]+)", text)}

fig = plt.figure(figsize=(11, 6.6))
gs = fig.add_gridspec(1, 3, left=0.115, right=0.97, top=0.74, bottom=0.17, wspace=0.18, width_ratios=[1, 1, 1.05])
LBL = ["Street\npsychopaths", "Elite\npsychopaths"]
COL = [pb.NAVY, pb.GRAYS[1]]


def interval_panel(ax, keys, scale, unit, title, fmt, show_labels=True):
    for i, k in enumerate(keys):
        lo, md, hi = summ.loc[k, ["p5", "p50", "p95"]] / scale
        y = 1 - i
        ax.plot([lo, hi], [y, y], color=COL[i], lw=7, alpha=0.35, solid_capstyle="round")
        ax.plot(md, y, "o", color=COL[i], ms=11)
        ax.text(md, y + 0.2, fmt(md), ha="center", va="bottom", fontweight="bold", fontsize=12, color=pb.INK)
        ax.text(hi, y - 0.2, f"to {fmt(hi)}", ha="right", va="top", fontsize=8.5, color=pb.MUTED)
    ax.set_yticks([1, 0], LBL if show_labels else ["", ""])
    ax.set_ylim(-0.6, 1.6)
    ax.set_xlim(0, None)
    ax.set_xlabel(unit)
    ax.grid(axis="y", visible=False)
    ax.set_title(title, loc="left", fontweight="bold", fontsize=11.5)


axA = fig.add_subplot(gs[0])
interval_panel(axA, ["street", "elite"], 1e9, "$ billion per year (dot = median, bar = 90% range)",
               "A  Total incremental harm", lambda x: f"${x:,.0f}B")
axB = fig.add_subplot(gs[1])
interval_panel(axB, ["per_street", "per_elite"], 1e3, "$ thousand per psychopath per year",
               "B  Harm per psychopath", lambda x: f"${x:,.0f}k", show_labels=False)

axC = fig.add_subplot(gs[2])
rows = [("Base case", "base"),
        ("Elite traits high (4% prevalence, RR 5, low displacement)", "elite-favourable"),
        ("Street traits low (0.5% prevalence, RR 8, $0.8T crime cost)", "street-unfavourable"),
        ("Purdue counted (10% of OxyContin's estimated share)", "Purdue counted")]
vals = [next(v for k, v in scen.items() if k.startswith(key)) for _, key in rows]
ys = list(range(len(rows)))[::-1]
for (lab, _), v, y in zip(rows, vals, ys):
    ax_col = pb.RED if lab.startswith("Base") else pb.MUTE
    axC.barh(y, v * 100, color=ax_col, height=0.42)
    axC.text(v * 100 + 1, y, f"{v*100:.1f}%" if v < 0.05 else f"{v*100:.0f}%", va="center",
             fontweight="bold", fontsize=11)
for (lab, _), y in zip(rows, ys):
    axC.text(0, y + 0.33, lab.replace("\n", " "), fontsize=8.5, color=pb.INK2, va="bottom", ha="left")
axC.set_yticks([])
axC.set_ylim(-0.5, len(rows) - 0.2)
axC.set_xlim(0, 50)
axC.set_xlabel("% of simulations where elites do more total harm")
axC.grid(axis="y", visible=False)
axC.set_title("C  What it takes for elites to win", loc="left", fontweight="bold", fontsize=11.5)

fig.text(0.035, 0.94, "Street psychopaths do ~10x more total harm; elite psychopaths do ~8x more each",
         fontsize=17, fontweight="bold", ha="left")
fig.text(0.035, 0.885,
         "US harm attributable to psychopathy itself, i.e. beyond what a non-psychopath in the same role would do. "
         "Monte Carlo Fermi model, 200,000 draws.\nElites = senior executives and finance principals; excludes "
         "incentive-gradient harms (leaded petrol, tobacco), Purdue (base case) and political leaders.",
         fontsize=10, color=pb.INK2, ha="left", va="top")
fig.text(0.035, 0.035,
         "Sources: crime costs scaled from McCollister et al. 2010; prevalence Neumann & Hare 2008, Coid et al. 2009, "
         "Babiak, Neumann & Hare 2010; fraud losses Dyck, Morse & Zingales 2024;\nOxyContin share Alpert et al. 2022 (QJE). "
         "Risk ratios, displacement and tail parameters are assumptions; elite risk ratio and prevalence drive most of the uncertainty.",
         fontsize=8, color=pb.MUTED, ha="left", va="bottom")

OUT.parent.mkdir(parents=True, exist_ok=True)
OUT_WM.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, dpi=200, facecolor=pb.SURFACE)
print("wrote", OUT)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(OUT), str(OUT_WM)],
               check=True, env=os.environ.copy())
print("wrote", OUT_WM)
```
