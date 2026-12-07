# Reach beats persuasiveness, and rivalrous persuasion spend mostly cancels out

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/reach-vs-persuasion/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `model.py`

```text
Reach vs persuasiveness, and how much rivalrous persuasion spend cancels out: Monte Carlo.

Method
------
Part A: reach vs persuasiveness (after Tappin 2025, "For digital mass persuasion, exposure matters
more than persuasiveness", benmtappin.substack.com, preprint osf.io/preprints/psyarxiv/5ewbu_v1).

A message's total impact = (people exposed) x (share persuaded per person exposed). Across a body of
content both factors are modelled as lognormal. Their spread comes from the ratio of the 90th
percentile to the median that Tappin compiles:
  - reach: 10x to 100x (random YouTube sample, McGrady et al. 2023: P90/median 30-60x; political
    YouTube, Munger et al. 2025: 10-100x; podcasts, Buzzsprout: >15x; Facebook ad campaigns,
    Gordon et al. 2019/2023: 10-60x largest/median; Meta campaign spend, Wernerfelt et al. 2025: 15x;
    US political committees' digital spend, Sheingate et al. 2022: 20x).
  - persuasiveness: 2x to 10x (megastudies: Hewitt et al. 2024, 617 real campaign ads, P95/median
    2-3x; Vlasceanu et al. 2024 max/median 4-5x; Voelkel et al. 2024 P95 2x, max 4x; Zickfeld et
    al. 2025 P90 1.5-2x; Allen et al. 2024 P95 7x, max 10x). Using 2-10x at the 90th percentile is
    generous to persuasiveness: most megastudies show ~2x at the 90th-95th percentile.
Uncertainty draws (N_DRAWS): R_reach ~ log-uniform(10, 100), R_pers ~ log-uniform(2, 10),
correlation of log reach with log persuasiveness rho ~ uniform(-0.3, 0.3) (the elaboration-likelihood
idea that viral content is shallower would make it negative). sigma = ln(R)/z_0.9.
Output per draw: share of all persuasion (sum of impact over messages) delivered by the top 10% of
messages ranked by reach, and by the top 10% ranked by persuasiveness. For a bivariate lognormal the
share of E[XY] held by the top q of X is Phi(cov(log X, log XY)/sigma_X - z_{1-q}); this is checked
against brute-force simulation of 2 million messages.

Part B: rivalry. In a two-sided contest (two candidates, two brands fighting over share) one side's
persuasion is the other's loss, and both sides buy it. Per domain:
  r  = share of the persuasive effect that is zero-sum against a rival who is also advertising
  b  = spend of the smaller side / spend of the larger side (0..1)
  k  = curvature of the response to spend, effect = spend^k (k=1 linear; k<1 diminishing returns;
       Shapiro, Hitsch & Tuchman 2021 find small, concave TV ad elasticities)
Net effect of the contest = 1 - b^k (larger side's spend normalised to 1). The same net outcome
could have been bought by the larger side alone spending (1-b^k)^(1/k). So the share of rivalrous
spend that bought nothing net is 1 - (1-b^k)^(1/k)/(1+b), and the domain's wasted share is r times
that. The non-rivalrous part (1-r: category growth, turnout and civic information, new-product
information) is treated as not wasted. "Wasted" is social, not private: each side is rational to
spend given the other does (a prisoner's dilemma), and stopping alone would lose.
Parameter ranges (uniform):
  politics   r 0.85-1.00 (vote share in a two-way race is zero-sum; a small slice for turnout and
             civic information), b 0.40-1.00 (contested races, where most money goes, are the
             closely matched ones), k 0.50-1.00
  marketing  r 0.50-0.85 (in mature categories most ad effect is share-shifting: ~65% of revenue
             change from share in a 189-brand CPG study as reported secondhand; 83% of IPA cases show
             no category growth), b 0.20-1.00 (rivals often but not always match share of voice),
             k 0.50-1.00
  self-help  r 0.00-0.30 (motivation, health, habit messaging: the "rival" is inertia and the
             attention economy, which mostly do not target the same message), b 0.10-1.00, k 0.5-1
Dollar figure: politics wasted share x $11.1bn, AdImpact's tally of 2023-24 US political ad spend.

Reference effect sizes (shown, not simulated): political ads in surveys 0.7pp on vote choice per
forced exposure (Coppock, Hill & Vavreck 2020, 59 experiments); campaign contact in general-election
field experiments, best estimate zero (Kalla & Broockman 2018); nudges at scale 1.4pp (8% relative)
vs 8.7pp in academic journals (DellaVigna & Linos 2022, 126 trials by two US nudge units).

Run: uv run --with numpy,scipy,pandas python model.py
Writes: data/part_a_draws.csv, data/summary.csv
```

### `chart.py`

```text
Chart for the reach-vs-persuasiveness and rivalry Monte Carlo (see model.py for the full method).

Panel A: share of all persuasion delivered by the top 10% of messages ranked by reach vs ranked by
persuasiveness (median and 80% interval over parameter uncertainty).
Panel B: share of persuasion spending the rival side cancels out, by domain (median, 80% interval).
Panel C: per-exposure effect sizes from the literature, to anchor how small "persuasion" is.

Run: uv run --with numpy,scipy,pandas,matplotlib,pillow,fonttools python model.py && ... python chart.py
Writes the unmarked PNG to Substack Notes/Unwatermarked graphs/Persuasion/ and the watermarked
copy (watermark style 7, methods page reach-vs-persuasion) to Substack Notes/Persuasion/.
```

## Results

### `summary.csv`

| quantity | p10 | p50 | p90 |
|---|---|---|---|
| Share of all persuasion from top 10% of messages by reach | 0.745 | 0.920 | 0.985 |
| Share of all persuasion from top 10% of messages by persuasiveness | 0.181 | 0.455 | 0.754 |
| Top-decile spread: reach multiplier / persuasiveness multiplier | 2.370 | 7.016 | 21.099 |
| Share of variance in log impact owed to reach | 0.677 | 0.845 | 0.961 |
| Wasted share of persuasion spend: Politics | 0.684 | 0.847 | 0.944 |
| Wasted share of persuasion spend: Brand marketing | 0.375 | 0.557 | 0.742 |
| Wasted share of persuasion spend: Self-help / health | 0.021 | 0.108 | 0.229 |
| 2024 US political ad spend cancelled by the other side ($bn) | 7.596 | 9.405 | 10.479 |

### `sensitivity.csv`

| domain | param | base | at_low | at_high |
|---|---|---|---|---|
| Politics | r | 0.846 | 0.778 | 0.915 |
| Politics | b | 0.846 | 0.665 | 0.925 |
| Politics | k | 0.846 | 0.910 | 0.762 |
| Brand marketing | r | 0.583 | 0.432 | 0.735 |
| Brand marketing | b | 0.583 | 0.325 | 0.675 |
| Brand marketing | k | 0.583 | 0.654 | 0.506 |
| Self-help / health | r | 0.125 | 0.000 | 0.250 |
| Self-help / health | b | 0.125 | 0.045 | 0.150 |
| Self-help / health | k | 0.125 | 0.144 | 0.106 |
| PartA | Re=10,Rp=2,rho=-0.3 | 0.638 | 0.100 |  |
| PartA | Re=10,Rp=10,rho=-0.3 | 0.490 | 0.490 |  |
| PartA | Re=100,Rp=2,rho=-0.3 | 0.984 | 0.034 |  |
| PartA | Re=100,Rp=10,rho=-0.3 | 0.962 | 0.287 |  |

## Notes and caveats

# Caveats

- **Reach and persuasiveness ranges are Tappin's compilation, not new data.** Reach spreads come from YouTube, podcast, Facebook/Meta ad-campaign and political-committee spending distributions; persuasiveness spreads come from five survey megastudies. The persuasiveness range (top decile 2-10x the median) is generous: most megastudies show ~2x at the 90th-95th percentile, which would make reach's lead larger.
- **Survey persuasion is forced attention.** Effects per real-world view are smaller and may differ systematically between high- and low-reach content. The model lets log reach and log persuasiveness correlate between -0.3 and +0.3; reach still dominates unless its spread shrinks to persuasiveness's (at equal 10x spreads the two deciles tie at ~49%).
- **Heavy tails.** With reach spreads near 100x, total persuasion is driven by a handful of messages; brute-force simulation of 2M messages matches the analytic shares to within ~3 points.
- **Rivalry parameters are judgment calls.** r (zero-sum share of the effect), b (spend balance between rivals) and k (diminishing returns) are ranges informed by, not estimated from, the literature: two-way races are zero-sum in vote share; brand-switching studies (65% of revenue change from share shifts in one 189-brand CPG study, reported secondhand; 83% of IPA award cases with no category growth) and Shapiro, Hitsch & Tuchman (2021, small concave TV ad elasticities, negative marginal ROI for >80% of brands). Sensitivity: politics stays 67-93% across one-at-a-time extremes, marketing 33-74%, self-help 0-25%.
- **"Wasted" is social, not private.** Each side is rational to spend given the other does; unilateral disarmament loses. The figure is the share of spend that buys no net change in outcomes.
- **Rivalry is not the only waste.** Political persuasion that decays before election day, or never works (Kalla & Broockman 2018 put general-election field effects at about zero), adds to it. The model counts only cancellation, so it understates total waste.
- **The $9bn figure** applies the politics waste share to all 2023-24 US political ad spend (AdImpact, $11.1bn), including mobilization and fundraising ads whose outcome effects are also zero-sum.
- **Panel C mixes outcomes.** Nudge effects are take-up of a behaviour (often reminders, not persuasion); political effects are vote choice. They are shown only to anchor scale: about 1pp at scale, consistent with the hypothesis that unopposed self-improvement messaging moves about 1pp or less.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `model.py`

```python
"""Reach vs persuasiveness, and how much rivalrous persuasion spend cancels out: Monte Carlo.

Method
------
Part A: reach vs persuasiveness (after Tappin 2025, "For digital mass persuasion, exposure matters
more than persuasiveness", benmtappin.substack.com, preprint osf.io/preprints/psyarxiv/5ewbu_v1).

A message's total impact = (people exposed) x (share persuaded per person exposed). Across a body of
content both factors are modelled as lognormal. Their spread comes from the ratio of the 90th
percentile to the median that Tappin compiles:
  - reach: 10x to 100x (random YouTube sample, McGrady et al. 2023: P90/median 30-60x; political
    YouTube, Munger et al. 2025: 10-100x; podcasts, Buzzsprout: >15x; Facebook ad campaigns,
    Gordon et al. 2019/2023: 10-60x largest/median; Meta campaign spend, Wernerfelt et al. 2025: 15x;
    US political committees' digital spend, Sheingate et al. 2022: 20x).
  - persuasiveness: 2x to 10x (megastudies: Hewitt et al. 2024, 617 real campaign ads, P95/median
    2-3x; Vlasceanu et al. 2024 max/median 4-5x; Voelkel et al. 2024 P95 2x, max 4x; Zickfeld et
    al. 2025 P90 1.5-2x; Allen et al. 2024 P95 7x, max 10x). Using 2-10x at the 90th percentile is
    generous to persuasiveness: most megastudies show ~2x at the 90th-95th percentile.
Uncertainty draws (N_DRAWS): R_reach ~ log-uniform(10, 100), R_pers ~ log-uniform(2, 10),
correlation of log reach with log persuasiveness rho ~ uniform(-0.3, 0.3) (the elaboration-likelihood
idea that viral content is shallower would make it negative). sigma = ln(R)/z_0.9.
Output per draw: share of all persuasion (sum of impact over messages) delivered by the top 10% of
messages ranked by reach, and by the top 10% ranked by persuasiveness. For a bivariate lognormal the
share of E[XY] held by the top q of X is Phi(cov(log X, log XY)/sigma_X - z_{1-q}); this is checked
against brute-force simulation of 2 million messages.

Part B: rivalry. In a two-sided contest (two candidates, two brands fighting over share) one side's
persuasion is the other's loss, and both sides buy it. Per domain:
  r  = share of the persuasive effect that is zero-sum against a rival who is also advertising
  b  = spend of the smaller side / spend of the larger side (0..1)
  k  = curvature of the response to spend, effect = spend^k (k=1 linear; k<1 diminishing returns;
       Shapiro, Hitsch & Tuchman 2021 find small, concave TV ad elasticities)
Net effect of the contest = 1 - b^k (larger side's spend normalised to 1). The same net outcome
could have been bought by the larger side alone spending (1-b^k)^(1/k). So the share of rivalrous
spend that bought nothing net is 1 - (1-b^k)^(1/k)/(1+b), and the domain's wasted share is r times
that. The non-rivalrous part (1-r: category growth, turnout and civic information, new-product
information) is treated as not wasted. "Wasted" is social, not private: each side is rational to
spend given the other does (a prisoner's dilemma), and stopping alone would lose.
Parameter ranges (uniform):
  politics   r 0.85-1.00 (vote share in a two-way race is zero-sum; a small slice for turnout and
             civic information), b 0.40-1.00 (contested races, where most money goes, are the
             closely matched ones), k 0.50-1.00
  marketing  r 0.50-0.85 (in mature categories most ad effect is share-shifting: ~65% of revenue
             change from share in a 189-brand CPG study as reported secondhand; 83% of IPA cases show
             no category growth), b 0.20-1.00 (rivals often but not always match share of voice),
             k 0.50-1.00
  self-help  r 0.00-0.30 (motivation, health, habit messaging: the "rival" is inertia and the
             attention economy, which mostly do not target the same message), b 0.10-1.00, k 0.5-1
Dollar figure: politics wasted share x $11.1bn, AdImpact's tally of 2023-24 US political ad spend.

Reference effect sizes (shown, not simulated): political ads in surveys 0.7pp on vote choice per
forced exposure (Coppock, Hill & Vavreck 2020, 59 experiments); campaign contact in general-election
field experiments, best estimate zero (Kalla & Broockman 2018); nudges at scale 1.4pp (8% relative)
vs 8.7pp in academic journals (DellaVigna & Linos 2022, 126 trials by two US nudge units).

Run: uv run --with numpy,scipy,pandas python model.py
Writes: data/part_a_draws.csv, data/summary.csv
"""
from pathlib import Path

import numpy as np
import pandas as pd
from scipy.stats import norm

SEED = 20261207
N_DRAWS = 20_000
Z90 = norm.ppf(0.9)
OUT = Path(__file__).resolve().parent / "data"

POL_SPEND_BN = 11.1  # AdImpact, 2023-24 cycle, US political advertising

DOMAINS = {
    "Politics": dict(r=(0.85, 1.00), b=(0.40, 1.00), k=(0.50, 1.00)),
    "Brand marketing": dict(r=(0.50, 0.85), b=(0.20, 1.00), k=(0.50, 1.00)),
    "Self-help / health": dict(r=(0.00, 0.30), b=(0.10, 1.00), k=(0.50, 1.00)),
}


def top_share(sig_x, sig_y, rho, q=0.10):
    """Share of E[XY] from the top q of X, X,Y bivariate lognormal (log-sd sig_x, sig_y, corr rho)."""
    cov = sig_x**2 + rho * sig_x * sig_y  # cov(log X, log X + log Y)
    return norm.cdf(cov / sig_x - norm.ppf(1 - q))


def wasted_share(r, b, k):
    """Share of spend that buys nothing net, given rivalrous share r, spend ratio b, curvature k."""
    alone = (1 - b**k) ** (1 / k)  # spend that would buy the same net effect unopposed
    return r * (1 - alone / (1 + b))


def part_a(rng):
    loguni = lambda lo, hi, n: np.exp(rng.uniform(np.log(lo), np.log(hi), n))
    R_e, R_p = loguni(10, 100, N_DRAWS), loguni(2, 10, N_DRAWS)
    rho = rng.uniform(-0.3, 0.3, N_DRAWS)
    s_e, s_p = np.log(R_e) / Z90, np.log(R_p) / Z90
    df = pd.DataFrame(dict(R_reach=R_e, R_pers=R_p, rho=rho, sig_reach=s_e, sig_pers=s_p))
    df["top10_reach_share"] = top_share(s_e, s_p, rho)
    df["top10_pers_share"] = top_share(s_p, s_e, rho)
    df["ratio_spread"] = R_e / R_p
    # share of variance in log impact owed to reach (independence part + half the covariance)
    df["var_share_reach"] = (s_e**2 + rho * s_e * s_p) / (s_e**2 + s_p**2 + 2 * rho * s_e * s_p)
    return df


def brute_force_check(rng, s_e=np.log(31.6) / Z90, s_p=np.log(4.47) / Z90, rho=0.0, n=2_000_000):
    cov = np.array([[s_e**2, rho * s_e * s_p], [rho * s_e * s_p, s_p**2]])
    le, lp = rng.multivariate_normal([0, 0], cov, n).T
    imp = np.exp(le + lp)
    top_e = imp[le >= np.quantile(le, 0.9)].sum() / imp.sum()
    top_p = imp[lp >= np.quantile(lp, 0.9)].sum() / imp.sum()
    return top_e, top_share(s_e, s_p, rho), top_p, top_share(s_p, s_e, rho)


def part_b(rng):
    rows = {}
    for name, p in DOMAINS.items():
        r, b, k = (rng.uniform(*p[x], N_DRAWS) for x in "rbk")
        rows[name] = wasted_share(r, b, k)
    return pd.DataFrame(rows)


def q(s):
    return s.quantile([0.1, 0.5, 0.9]).to_numpy()


def main():
    rng = np.random.default_rng(SEED)
    OUT.mkdir(exist_ok=True)
    a = part_a(rng)
    b = part_b(rng)
    a.to_csv(OUT / "part_a_draws.csv", index=False)

    recs = []
    for col, lab in [("top10_reach_share", "Share of all persuasion from top 10% of messages by reach"),
                     ("top10_pers_share", "Share of all persuasion from top 10% of messages by persuasiveness"),
                     ("ratio_spread", "Top-decile spread: reach multiplier / persuasiveness multiplier"),
                     ("var_share_reach", "Share of variance in log impact owed to reach")]:
        recs.append((lab, *q(a[col])))
    for name in DOMAINS:
        recs.append((f"Wasted share of persuasion spend: {name}", *q(b[name])))
    recs.append(("2024 US political ad spend cancelled by the other side ($bn)", *q(b["Politics"] * POL_SPEND_BN)))
    summ = pd.DataFrame(recs, columns=["quantity", "p10", "p50", "p90"])
    summ.to_csv(OUT / "summary.csv", index=False)
    pd.set_option("display.width", 160)
    print(summ.round(3).to_string(index=False))

    e_sim, e_an, p_sim, p_an = brute_force_check(np.random.default_rng(SEED + 1))
    print(f"\nbrute force vs analytic (mid params, rho=0): reach top10 {e_sim:.3f} vs {e_an:.3f}; "
          f"persuasion top10 {p_sim:.3f} vs {p_an:.3f}")
    e_sim, e_an, p_sim, p_an = brute_force_check(np.random.default_rng(SEED + 2), rho=-0.3)
    print(f"brute force vs analytic (rho=-0.3):          reach top10 {e_sim:.3f} vs {e_an:.3f}; "
          f"persuasion top10 {p_sim:.3f} vs {p_an:.3f}")
    # limiting cases of the waste formula
    assert abs(wasted_share(1, 1e-12, 1.0)) < 1e-9          # unopposed: nothing cancelled
    assert abs(wasted_share(1, 1.0, 0.7) - 1) < 1e-9         # perfectly matched: all cancelled
    assert abs(wasted_share(0, 0.8, 0.7)) < 1e-12            # nothing rivalrous: nothing cancelled
    assert abs(wasted_share(1, 0.5, 1.0) - (1 - 0.5 / 1.5)) < 1e-12  # linear case = 2b/(1+b)
    print("limiting-case asserts passed")

    # one-at-a-time sensitivity: each parameter at its low / high end, others at midpoints
    sens = []
    for name, p in DOMAINS.items():
        mid = {x: np.mean(p[x]) for x in "rbk"}
        base = wasted_share(**mid)
        for x in "rbk":
            lo, hi = (wasted_share(**{**mid, x: v}) for v in p[x])
            sens.append((name, x, base, lo, hi))
    for lo_e, hi_e in [(10, 10), (100, 100)]:
        for lo_p, hi_p in [(2, 2), (10, 10)]:
            se, sp = np.log(lo_e) / Z90, np.log(lo_p) / Z90
            sens.append(("PartA", f"Re={lo_e},Rp={lo_p},rho=-0.3", top_share(se, sp, -0.3),
                         top_share(sp, se, -0.3), np.nan))
    sens = pd.DataFrame(sens, columns=["domain", "param", "base", "at_low", "at_high"])
    sens.to_csv(OUT / "sensitivity.csv", index=False)
    print("\n" + sens.round(3).to_string(index=False))


if __name__ == "__main__":
    main()
```

### `chart.py`

```python
"""Chart for the reach-vs-persuasiveness and rivalry Monte Carlo (see model.py for the full method).

Panel A: share of all persuasion delivered by the top 10% of messages ranked by reach vs ranked by
persuasiveness (median and 80% interval over parameter uncertainty).
Panel B: share of persuasion spending the rival side cancels out, by domain (median, 80% interval).
Panel C: per-exposure effect sizes from the literature, to anchor how small "persuasion" is.

Run: uv run --with numpy,scipy,pandas,matplotlib,pillow,fonttools python model.py && ... python chart.py
Writes the unmarked PNG to Substack Notes/Unwatermarked graphs/Persuasion/ and the watermarked
copy (watermark style 7, methods page reach-vs-persuasion) to Substack Notes/Persuasion/.
"""
import subprocess
import textwrap
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs/Persuasion/persuasion_reach_rivalry.png"
WM = NOTES / "Persuasion/persuasion_reach_rivalry_wm.png"

pal = pb.apply()
s = pd.read_csv(HERE / "data/summary.csv").set_index("quantity")


def row(key):
    r = s.loc[[i for i in s.index if i.startswith(key)][0]]
    return r.p10 * 100, r.p50 * 100, r.p90 * 100


fig = plt.figure(figsize=(13, 8.6))
gs = fig.add_gridspec(2, 2, height_ratios=[1.25, 1], hspace=0.62, wspace=0.42,
                      left=0.035, right=0.975, top=0.80, bottom=0.13)
axA, axB, axC = fig.add_subplot(gs[0, 0]), fig.add_subplot(gs[0, 1]), fig.add_subplot(gs[1, :])

fig.text(0.035, 0.955, "Reach beats persuasiveness, and most persuasion money is spent cancelling the other side",
         fontsize=17.5, fontweight=700, color=pal["INK"])
fig.text(0.035, 0.912, "Monte Carlo over the reach and persuasiveness ranges compiled by Tappin (2025), plus a model of "
         "two rivals buying the same audience.\nBars are medians; whiskers are 80% intervals over parameter uncertainty "
         "(20,000 draws).", fontsize=11, color=pal["INK2"], va="top", linespacing=1.45)


def hbars(ax, labels, vals, colors, title, xlab):
    n = len(labels)
    for i, ((lo, mid, hi), c, lab) in enumerate(zip(vals, colors, labels)):
        y = n - 1 - i
        ax.barh(y, 100, height=0.42, color=pal["GRID"], zorder=1)
        ax.barh(y, mid, height=0.42, color=c, zorder=2)
        ax.plot([lo, hi], [y, y], color=pal["INK"], lw=1.2, zorder=3)
        for x in (lo, hi):
            ax.plot([x, x], [y - 0.08, y + 0.08], color=pal["INK"], lw=1.2, zorder=3)
        ax.text(0, y + 0.27, lab, ha="left", va="bottom", fontsize=11.5, color=pal["INK"])
        ax.text(100, y + 0.27, f"{mid:.0f}%", ha="right", va="bottom", fontsize=13, fontweight=700,
                color=pal["INK"])
        ax.annotate(f"80% interval {lo:.0f}-{hi:.0f}", xy=(100, y + 0.27), xytext=(-50, 1),
                    textcoords="offset points", ha="right", va="bottom", fontsize=9.5, color=pal["MUTED"])
    ax.set_yticks([])
    ax.set_ylim(-0.4, n - 0.2)
    ax.set_xlim(0, 100)
    ax.set_xticks([0, 25, 50, 75, 100], ["0", "25", "50", "75", "100%"], fontsize=10)
    ax.grid(False)
    ax.set_title(title, loc="left", fontsize=13, fontweight=700, pad=10)
    ax.set_xlabel(xlab, fontsize=10, color=pal["INK2"], labelpad=6)


# --- A
hbars(axA, ["Top 10% of messages by reach", "Top 10% of messages by persuasiveness"],
      [row("Share of all persuasion from top 10% of messages by reach"),
       row("Share of all persuasion from top 10% of messages by persuasiveness")],
      [pal["RED"], pal["GRAYS"][1]],
      "A  Who delivers the persuasion?", "Share of all persuasion (people x effect) delivered")
axA.text(0, -0.30, "Top-decile messages get 10-100x the median's views, but are only 2-10x as persuasive per view.",
         fontsize=9.5, color=pal["INK2"], transform=axA.transAxes, va="top")

# --- B
pol = row("Wasted share of persuasion spend: Politics")
bn = s.loc["2024 US political ad spend cancelled by the other side ($bn)"]
hbars(axB, ["Politics", "Brand marketing", "Self-help / health"],
      [pol, row("Wasted share of persuasion spend: Brand marketing"),
       row("Wasted share of persuasion spend: Self-help")],
      [pal["RED"], pal["GRAYS"][1], pal["GRAYS"][0]],
      "B  Share of persuasion spend the other side cancels out", "Share of spend that buys no net change")
axB.text(0, -0.30, f"Politics: ~\\${bn.p50:.1f}bn (80%: {bn.p10:.1f}-{bn.p90:.1f}) of the \\$11.1bn spent on US political "
         "ads in 2023-24.", fontsize=9.5, color=pal["INK2"], transform=axB.transAxes, va="top")

# --- C: per-exposure effects
items = [("Nudges in academic journals", 8.7, "DellaVigna & Linos 2022 (inflated by publication bias)"),
         ("Nudges run at scale by govt. nudge units", 1.4, "DellaVigna & Linos 2022, 126 trials"),
         ("Political TV ad, forced viewing in a survey", 0.7, "Coppock, Hill & Vavreck 2020, 59 experiments"),
         ("Campaign contact in general-election field experiments", 0.0, "Kalla & Broockman 2018, best estimate")]
for i, (lab, v, src) in enumerate(items):
    y = len(items) - 1 - i
    c = pal["RED"] if "at scale" in lab else pal["NAVY"]
    axC.plot([0, 10], [y, y], color=pal["GRID"], lw=1.2, zorder=1)
    axC.plot([0, v], [y, y], color=c, lw=2.4, zorder=2)
    axC.scatter([v], [y], s=80, color=c, zorder=3)
    axC.text(0, y + 0.2, lab, va="bottom", fontsize=11.5, color=pal["INK"], bbox=dict(facecolor=pal["SURFACE"], edgecolor="none", pad=1.5), zorder=4)
    axC.text(v + 0.15, y, f"{v:g}pp", va="center", fontsize=11.5, fontweight=700, bbox=dict(facecolor=pal["SURFACE"], edgecolor="none", pad=1.5), zorder=4)
    axC.text(10, y + 0.2, src, va="bottom", ha="right", fontsize=9.5, color=pal["MUTED"])
axC.axvline(1, color=pal["MUTED"], lw=1, ls=(0, (3, 3)), zorder=0)
axC.text(1.08, -0.55, "1pp", fontsize=9.5, color=pal["INK2"])
axC.set_yticks([])
axC.set_xlim(-0.05, 10)
axC.set_ylim(-0.6, len(items) - 0.35)
axC.set_xticks([0, 2, 4, 6, 8, 10], ["0", "2", "4", "6", "8", "10pp"], fontsize=10)
axC.grid(False)
axC.set_title("C  Even unopposed, the per-person effect is small: about 1 percentage point at scale",
              loc="left", fontsize=13, fontweight=700, pad=12)

FOOT = ("Sources: Tappin (2025), benmtappin.substack.com, and the studies it compiles (YouTube, podcast, Facebook and Meta ad-campaign "
        "reach; Hewitt et al. 2024 and four other persuasion megastudies); AdImpact 2024 spend tally. Rivalry model: wasted = r x "
        "[1 - (1-b^k)^(1/k) / (1+b)], with r = zero-sum share of the effect, b = smaller/larger side's spend, k = diminishing returns; "
        "ranges are judgment calls informed by Shapiro, Hitsch & Tuchman 2021 and brand-switching studies. \"Wasted\" is social: "
        "each side is rational to spend given the other does.")
fig.text(0.035, 0.025, textwrap.fill(FOOT, 232), fontsize=8.3, color=pal["MUTED"], va="bottom", linespacing=1.5)

RAW.parent.mkdir(parents=True, exist_ok=True)
WM.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, dpi=200)
print("wrote", RAW)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", WM)
```
