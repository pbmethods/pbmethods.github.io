# How good could a digital twin of you get at choosing for you? A Monte Carlo by domain

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-30.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/digital-twin-ceiling/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `twin_ceiling_sim.py`

```text
How good could a digital twin of you ever get at choosing for you? A Monte Carlo Fermi model by domain.

Question. For seven everyday choices, compare (1) how well you pick today, (2) how well today's digital twins pick
(an AI model of you built from your data and self-reports), and (3) the best a twin could ever do, even with a
perfect model of you and of every option.

Model. The outcome Y is how good the chosen option turns out *for you*, judged later (your own satisfaction with a
product, book, hobby, job, friend or partner; for hiring, the hire's job performance). Across the options in the
relevant pool, Var(Y) splits into four independent parts (shares drawn per domain, then normalised to 1):
  v  shared quality   what nearly everyone agrees on and crowds can know (reviews, ratings, desirability, ability)
  h  personal fit     stable you-x-option fit, knowable in principle from a full model of you and of the option
  e  emergent fit     real but revealed only by experiencing it (how a book lands, chemistry, a team)
  n  noise            mood, timing, and your own inconsistency in judging the outcome (1 - test-retest reliability)
Each chooser sees a fraction of each part: the twin sees q_v of v and q_h of h and none of e (a model cannot
experience the option for you); you see a_v, a_h and a_e (you can try, meet or sample). Information is nested: on
each part, whoever sees less sees a subset of what the other sees. The best possible twin has q_v = q_h = 1.
Accuracy r = corr(score, Y). So the ceiling for any twin is r_max = sqrt(v + h), and a twin plus your own sampling
tops out at sqrt(v + h + a_e e). Noise n caps everything.

Value of the choice, in SD of Y above a random pick from the pool: each chooser picks the best-scoring option.
Single stage: value = cov(Y, s) / sd(s) * E[max of N standard normals]. Pools: N_you options you can afford to try
or meet; N_twin options a twin can screen. Hybrid: the twin shortlists N_you options from its N_twin, you then pick
by your own read; simulated by drawing the shortlist from the top N_you/N_twin tail of the twin score and the other
variables from their conditional normal given it (2,000 replications per prior draw). Two-sided domains (jobs,
hiring, friends, dating): the other side must choose you too, so shared quality v is rival and adds nothing to the
expected *gain* when everyone has the same tools (it still counts in accuracy), and the twin's usable pool is the
options that would also say yes (N_twin given below, already reduced).

Priors: uniform ranges per domain (PRIORS below), anchored to evidence used in this project:
  - books: own test-retest over years ~.70 (n ~ .3-.45); today's twin r = .25 on held-out books with a crowd r of .17
    (notebooks/reading_twin/score_twin.py); first chapters let you sample part of the emergent fit.
  - dating: Joel, Eastwick & Finkel (2017) found 0% of pair-specific desire predictable from 100+ traits;
    Fisman-Iyengar personal weights add ~1 point of R^2 and similarity |r| <= .07 (notebooks/speed_dating/
    effective_k.py), so h is tiny; relationship quality is mostly relationship-specific (Joel et al. 2020 PNAS);
    a first date reads long-run fit at r ~ .2-.3; identical twins' spouses no more alike than matched strangers'
    (notebooks/twins_mate_choice).
  - hiring: supervisor performance ratings have reliability ~.52 (Viswesvaran et al. 1996) so n ~ .4-.5; structured
    interviews r ~ .42 and cognitive tests ~ .31 (Sackett et al. 2022); mechanical prediction >= clinical (Kuncel et
    al. 2013).
  - shopping: product quality is mostly shared and specs are explicit; stated needs predict choices well (conjoint).
  - hobbies, friends: large emergent (social scene, teacher, chemistry) part; friendship formation is driven by
    proximity and homophily that a data-rich twin can see.
These are judgement calls, not measurements; the intervals carry that uncertainty, and the docstring of each domain
entry says what anchors it.

Outputs: twin_ceiling_draws.csv (all draws), twin_ceiling_summary.csv (medians and 10th-90th percentiles), and the
chart twin_ceiling_wm.png in ~/Desktop/Recent Projects/Substack Notes/AI/.
Run: uv run --with numpy,pandas,scipy,matplotlib,pillow,fonttools,markdown python twin_ceiling_sim.py
```

## Results

### `twin_ceiling_summary.csv`

| domain | r_you | r_you_lo | r_you_hi | r_twin_now | r_twin_now_lo | r_twin_now_hi | r_twin_best | r_twin_best_lo | r_twin_best_hi | val_you | val_you_lo | val_you_hi | val_twin_now | val_twin_now_lo | val_twin_now_hi | val_twin_best | val_twin_best_lo | val_twin_best_hi | val_hybrid_now | val_hybrid_now_lo | val_hybrid_now_hi | val_hybrid_best | val_hybrid_best_lo | val_hybrid_best_hi | p_best_twin_beats_you_r | p_twin_now_beats_you_r | p_hybrid_now_beats_you_val |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Shopping for products | 0.566 | 0.514 | 0.615 | 0.618 | 0.567 | 0.672 | 0.779 | 0.740 | 0.816 | 0.658 | 0.598 | 0.715 | 2.004 | 1.836 | 2.180 | 2.525 | 2.398 | 2.644 | 2.030 | 1.889 | 2.172 | 2.398 | 2.281 | 2.510 | 1.000 | 0.854 | 1.000 |
| Books and films | 0.513 | 0.461 | 0.564 | 0.321 | 0.268 | 0.369 | 0.565 | 0.514 | 0.612 | 0.790 | 0.709 | 0.868 | 1.238 | 1.033 | 1.420 | 2.176 | 1.981 | 2.355 | 1.717 | 1.528 | 1.890 | 2.311 | 2.136 | 2.456 | 0.870 | 0.000 | 1.000 |
| Finding a hobby | 0.552 | 0.500 | 0.603 | 0.312 | 0.261 | 0.358 | 0.542 | 0.491 | 0.588 | 0.568 | 0.515 | 0.620 | 0.897 | 0.751 | 1.030 | 1.560 | 1.413 | 1.693 | 1.274 | 1.142 | 1.398 | 1.765 | 1.643 | 1.886 | 0.414 | 0.000 | 1.000 |
| Choosing a job | 0.527 | 0.480 | 0.569 | 0.466 | 0.407 | 0.523 | 0.679 | 0.636 | 0.717 | 0.509 | 0.413 | 0.598 | 0.512 | 0.342 | 0.720 | 1.042 | 0.833 | 1.229 | 0.864 | 0.735 | 1.025 | 1.098 | 0.921 | 1.273 | 1.000 | 0.114 | 1.000 |
| Hiring (employer) | 0.402 | 0.350 | 0.454 | 0.465 | 0.403 | 0.523 | 0.637 | 0.593 | 0.675 | 0.208 | 0.147 | 0.279 | 0.235 | 0.139 | 0.374 | 0.513 | 0.335 | 0.685 | 0.385 | 0.267 | 0.509 | 0.541 | 0.360 | 0.683 | 1.000 | 0.866 | 1.000 |
| Making friends | 0.464 | 0.417 | 0.507 | 0.377 | 0.330 | 0.424 | 0.549 | 0.508 | 0.584 | 0.566 | 0.459 | 0.665 | 0.446 | 0.304 | 0.613 | 0.892 | 0.713 | 1.052 | 0.866 | 0.714 | 1.005 | 1.051 | 0.873 | 1.214 | 0.988 | 0.028 | 1.000 |
| Dating (long-run fit) | 0.279 | 0.235 | 0.315 | 0.251 | 0.206 | 0.296 | 0.354 | 0.308 | 0.394 | 0.304 | 0.205 | 0.388 | 0.094 | 0.043 | 0.186 | 0.297 | 0.151 | 0.431 | 0.398 | 0.285 | 0.504 | 0.475 | 0.351 | 0.619 | 0.984 | 0.255 | 0.998 |

## Notes and caveats

# Caveats

- **The inputs are judgement calls.** Every share and every "how much does each chooser see" fraction is a uniform
  range chosen from the evidence listed in the script's docstring, not a measurement. The intervals show how much the
  answer moves across those ranges; they do not cover the possibility that a range itself is wrong. Read the ordering
  of domains and the size of the gaps, not the second decimal.
- **The best possible twin is defined narrowly.** It knows you and every option perfectly but cannot experience the
  option for you, so emergent fit (how a book lands, chemistry, a team) is invisible to it by construction. If some
  of what looks emergent today is in fact predictable from richer data (e.g. continuous behavioural or physiological
  traces), the ceiling is higher than shown.
- **Noise caps everyone.** Part of how a choice "turns out" is mood, timing and your own inconsistency. No predictor,
  including you, can exceed the square root of the non-noise share.
- **Pool sizes drive the value panel.** Twins win much of their advantage by screening hundreds to thousands of
  options while you can try 4–20. Two-sided markets shrink the usable pool to options that would also say yes, and
  make shared quality rival (if everyone's twin chases the same most-desirable people or jobs, nobody gains from it),
  so only fit counts toward the gain there. If you alone had a twin, you would gain more in those domains, at others'
  expense.
- **"Today's twin" is a generic, lightly informed model** (self-reports, histories, ratings), calibrated mainly on
  the reading-twin test in this project (r = .25) and on the near-zero predictability of pair-specific attraction.
  Purpose-built systems with massive behavioural feedback (TikTok-style recommenders) already exceed it in narrow
  domains like short videos and music, which are not modelled here.
- **Outcomes are your own later verdict** (satisfaction, enjoyment, relationship quality), except hiring, where the
  outcome is rated job performance.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `twin_ceiling_sim.py`

```python
"""How good could a digital twin of you ever get at choosing for you? A Monte Carlo Fermi model by domain.

Question. For seven everyday choices, compare (1) how well you pick today, (2) how well today's digital twins pick
(an AI model of you built from your data and self-reports), and (3) the best a twin could ever do, even with a
perfect model of you and of every option.

Model. The outcome Y is how good the chosen option turns out *for you*, judged later (your own satisfaction with a
product, book, hobby, job, friend or partner; for hiring, the hire's job performance). Across the options in the
relevant pool, Var(Y) splits into four independent parts (shares drawn per domain, then normalised to 1):
  v  shared quality   what nearly everyone agrees on and crowds can know (reviews, ratings, desirability, ability)
  h  personal fit     stable you-x-option fit, knowable in principle from a full model of you and of the option
  e  emergent fit     real but revealed only by experiencing it (how a book lands, chemistry, a team)
  n  noise            mood, timing, and your own inconsistency in judging the outcome (1 - test-retest reliability)
Each chooser sees a fraction of each part: the twin sees q_v of v and q_h of h and none of e (a model cannot
experience the option for you); you see a_v, a_h and a_e (you can try, meet or sample). Information is nested: on
each part, whoever sees less sees a subset of what the other sees. The best possible twin has q_v = q_h = 1.
Accuracy r = corr(score, Y). So the ceiling for any twin is r_max = sqrt(v + h), and a twin plus your own sampling
tops out at sqrt(v + h + a_e e). Noise n caps everything.

Value of the choice, in SD of Y above a random pick from the pool: each chooser picks the best-scoring option.
Single stage: value = cov(Y, s) / sd(s) * E[max of N standard normals]. Pools: N_you options you can afford to try
or meet; N_twin options a twin can screen. Hybrid: the twin shortlists N_you options from its N_twin, you then pick
by your own read; simulated by drawing the shortlist from the top N_you/N_twin tail of the twin score and the other
variables from their conditional normal given it (2,000 replications per prior draw). Two-sided domains (jobs,
hiring, friends, dating): the other side must choose you too, so shared quality v is rival and adds nothing to the
expected *gain* when everyone has the same tools (it still counts in accuracy), and the twin's usable pool is the
options that would also say yes (N_twin given below, already reduced).

Priors: uniform ranges per domain (PRIORS below), anchored to evidence used in this project:
  - books: own test-retest over years ~.70 (n ~ .3-.45); today's twin r = .25 on held-out books with a crowd r of .17
    (notebooks/reading_twin/score_twin.py); first chapters let you sample part of the emergent fit.
  - dating: Joel, Eastwick & Finkel (2017) found 0% of pair-specific desire predictable from 100+ traits;
    Fisman-Iyengar personal weights add ~1 point of R^2 and similarity |r| <= .07 (notebooks/speed_dating/
    effective_k.py), so h is tiny; relationship quality is mostly relationship-specific (Joel et al. 2020 PNAS);
    a first date reads long-run fit at r ~ .2-.3; identical twins' spouses no more alike than matched strangers'
    (notebooks/twins_mate_choice).
  - hiring: supervisor performance ratings have reliability ~.52 (Viswesvaran et al. 1996) so n ~ .4-.5; structured
    interviews r ~ .42 and cognitive tests ~ .31 (Sackett et al. 2022); mechanical prediction >= clinical (Kuncel et
    al. 2013).
  - shopping: product quality is mostly shared and specs are explicit; stated needs predict choices well (conjoint).
  - hobbies, friends: large emergent (social scene, teacher, chemistry) part; friendship formation is driven by
    proximity and homophily that a data-rich twin can see.
These are judgement calls, not measurements; the intervals carry that uncertainty, and the docstring of each domain
entry says what anchors it.

Outputs: twin_ceiling_draws.csv (all draws), twin_ceiling_summary.csv (medians and 10th-90th percentiles), and the
chart twin_ceiling_wm.png in ~/Desktop/Recent Projects/Substack Notes/AI/.
Run: uv run --with numpy,pandas,scipy,matplotlib,pillow,fonttools,markdown python twin_ceiling_sim.py
"""
import subprocess
import sys
import textwrap
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy import integrate, stats

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = "AI"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID = pb.INK, pb.INK2, pb.MUTED, "#e4e3df"
rng = np.random.default_rng(20261130)
DRAWS = 2000

# domain: shares (v, h, e, n) as (low, high); twin (q_v, q_h); you (a_v, a_h, a_e); N_twin, N_you, two_sided
PRIORS = {
    "Shopping for products": dict(
        v=(.25, .45), h=(.15, .30), e=(.05, .15), n=(.20, .35),
        q_v=(.6, .9), q_h=(.3, .6), a_v=(.3, .6), a_h=(.4, .7), a_e=(.1, .4),
        N_twin=1000, N_you=5, two_sided=False),
    "Books and films": dict(
        v=(.04, .12), h=(.15, .30), e=(.20, .35), n=(.30, .45),
        q_v=(.7, .95), q_h=(.05, .25), a_v=(.5, .9), a_h=(.3, .6), a_e=(.2, .5),
        N_twin=10000, N_you=10, two_sided=False),
    "Finding a hobby": dict(
        v=(.03, .10), h=(.15, .30), e=(.30, .45), n=(.25, .40),
        q_v=(.5, .9), q_h=(.1, .35), a_v=(.3, .7), a_h=(.3, .6), a_e=(.3, .6),
        N_twin=300, N_you=4, two_sided=False),
    "Choosing a job": dict(
        v=(.15, .30), h=(.15, .30), e=(.15, .30), n=(.25, .35),
        q_v=(.4, .8), q_h=(.2, .5), a_v=(.3, .6), a_h=(.4, .7), a_e=(.1, .3),
        N_twin=500, N_you=10, two_sided=True),
    "Hiring (employer)": dict(
        v=(.20, .35), h=(.05, .15), e=(.05, .15), n=(.40, .50),
        q_v=(.4, .8), q_h=(.2, .5), a_v=(.2, .5), a_h=(.2, .5), a_e=(.1, .3),
        N_twin=500, N_you=8, two_sided=True),
    "Making friends": dict(
        v=(.10, .20), h=(.10, .20), e=(.30, .40), n=(.30, .40),
        q_v=(.4, .8), q_h=(.2, .5), a_v=(.3, .7), a_h=(.2, .5), a_e=(.15, .35),
        N_twin=1000, N_you=20, two_sided=True),
    "Dating (long-run fit)": dict(
        v=(.05, .12), h=(.01, .05), e=(.40, .50), n=(.30, .40),
        q_v=(.4, .8), q_h=(.1, .4), a_v=(.2, .5), a_h=(.1, .4), a_e=(.03, .12),
        N_twin=1000, N_you=20, two_sided=True),
}


def emax(n):
    if n == 1:
        return 0.0
    f = lambda x: x * n * stats.norm.pdf(x) * stats.norm.cdf(x) ** (n - 1)
    return integrate.quad(f, -12, 12, limit=400)[0]


def parts(sh, q, a):
    """Sub-components (variance, in_twin, in_you) for one share with nested knowledge fractions q (twin), a (you)."""
    lo, hi = min(q, a), max(q, a)
    return [(sh * lo, 1, 1), (sh * (q - lo), 1, 0), (sh * (a - lo), 0, 1), (sh * (1 - hi), 0, 0)]


def cov_system(d, twin_q, two_sided):
    """Covariances among Y (full), Y_gain, s_twin, s_you."""
    comps = []  # (var, in_Y_gain, in_twin, in_you)
    for name, q, a in [("v", twin_q[0], d["a_v"]), ("h", twin_q[1], d["a_h"]), ("e", 0.0, d["a_e"])]:
        for var, t, y in parts(d[name], q, a):
            comps.append((var, 0 if (two_sided and name == "v") else 1, t, y))
    comps.append((d["n"], 1, 0, 0))
    c = np.array(comps)
    var, g, t, y = c.T
    full = np.ones_like(var)
    C = lambda A, B: float((var * A * B).sum())
    return dict(var_Y=C(full, full), var_G=C(g, g), var_t=C(t, t), var_y=C(y, y), cov_Yt=C(full, t),
                cov_Yy=C(full, y), cov_Gt=C(g, t), cov_Gy=C(g, y), cov_ty=C(t, y))


def single_value(cov_G_s, var_s, N):
    return 0.0 if var_s <= 0 else cov_G_s / np.sqrt(var_s) * emax(N)


def hybrid_value(S, N_twin, N_you, reps=2000):
    """Twin shortlists N_you from N_twin by s_t; you pick the best by s_y; expected gain (SD of Y)."""
    if S["var_t"] <= 0:
        return single_value(S["cov_Gy"], S["var_y"], N_you)
    sd_t = np.sqrt(S["var_t"])
    u = rng.uniform(1 - N_you / N_twin, 1, (reps, N_you))
    zt = stats.norm.ppf(u)                       # standardised twin scores in the shortlist
    # conditional (s_y, G) | s_t: means b*zt*sd_t, residual covariance
    b_y, b_g = S["cov_ty"] / S["var_t"], S["cov_Gt"] / S["var_t"]
    ry = S["var_y"] - S["cov_ty"] ** 2 / S["var_t"]
    rg = S["var_G"] - S["cov_Gt"] ** 2 / S["var_t"]
    ryg = S["cov_Gy"] - S["cov_ty"] * S["cov_Gt"] / S["var_t"]
    cov = np.array([[max(ry, 1e-12), ryg], [ryg, max(rg, 1e-12)]])
    L = np.linalg.cholesky(cov + 1e-12 * np.eye(2))
    eps = rng.standard_normal((reps, N_you, 2)) @ L.T
    sy = b_y * zt * sd_t + eps[..., 0]
    g = b_g * zt * sd_t + eps[..., 1]
    pick = sy.argmax(axis=1)
    return float(g[np.arange(reps), pick].mean() / np.sqrt(S["var_Y"]))


def draw(p):
    d = {k: rng.uniform(*p[k]) for k in ["v", "h", "e", "n", "q_v", "q_h", "a_v", "a_h", "a_e"]}
    tot = d["v"] + d["h"] + d["e"] + d["n"]
    for k in "vhen":
        d[k] /= tot
    return d


def simulate():
    rows = []
    for dom, p in PRIORS.items():
        z_you, z_twin = emax(p["N_you"]), emax(p["N_twin"])
        for i in range(DRAWS):
            d = draw(p)
            now = cov_system(d, (d["q_v"], d["q_h"]), p["two_sided"])
            best = cov_system(d, (1.0, 1.0), p["two_sided"])
            sdY = np.sqrt(now["var_Y"])
            r = lambda c, v: 0.0 if v <= 0 else c / np.sqrt(v * now["var_Y"])
            row = dict(domain=dom, draw=i, **{k: d[k] for k in d},
                       r_you=r(now["cov_Yy"], now["var_y"]), r_twin_now=r(now["cov_Yt"], now["var_t"]),
                       r_twin_best=r(best["cov_Yt"], best["var_t"]),
                       val_you=now["cov_Gy"] / np.sqrt(now["var_y"]) * z_you / sdY,
                       val_twin_now=now["cov_Gt"] / np.sqrt(now["var_t"]) * z_twin / sdY,
                       val_twin_best=best["cov_Gt"] / np.sqrt(best["var_t"]) * z_twin / sdY)
            if i < 400:   # hybrids are slower; 400 draws per domain
                row["val_hybrid_now"] = hybrid_value(now, p["N_twin"], p["N_you"])
                row["val_hybrid_best"] = hybrid_value(best, p["N_twin"], p["N_you"])
            rows.append(row)
        print("done", dom, flush=True)
    return pd.DataFrame(rows)


def summarise(df):
    cols = ["r_you", "r_twin_now", "r_twin_best", "val_you", "val_twin_now", "val_twin_best", "val_hybrid_now",
            "val_hybrid_best"]
    out = []
    for dom, g in df.groupby("domain", sort=False):
        row = dict(domain=dom)
        for c in cols:
            x = g[c].dropna()
            row[c], row[c + "_lo"], row[c + "_hi"] = x.median(), x.quantile(.1), x.quantile(.9)
        row["p_best_twin_beats_you_r"] = (g.r_twin_best > g.r_you).mean()
        row["p_twin_now_beats_you_r"] = (g.r_twin_now > g.r_you).mean()
        row["p_hybrid_now_beats_you_val"] = (g.val_hybrid_now.dropna() > g.val_you[g.val_hybrid_now.notna()]).mean()
        out.append(row)
    return pd.DataFrame(out)


def save(fig, name):
    orig = NOTES / "Unwatermarked graphs" / SUB / f"{name}.png"
    wm = NOTES / SUB / f"{name}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    wm.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print("wrote", wm)


def dots(ax, s, series, xlim, xlabel, letter, title, sub, fmt):
    n = len(s)
    off = {k: o for k, o in zip([c for c, *_ in series], np.linspace(0.2, -0.2, len(series)))}
    for i, r in s.reset_index(drop=True).iterrows():
        y = n - 1 - i
        if i % 2 == 0:
            ax.axhspan(y - 0.5, y + 0.5, color="#f3f2ee", zorder=0, lw=0)
        for col, lab, kw in series:
            yy = y + off[col]
            ax.plot([r[col + "_lo"], r[col + "_hi"]], [yy, yy], color=kw["color"], lw=2, alpha=0.35,
                    solid_capstyle="round", zorder=1)
            ax.scatter(r[col], yy, zorder=3, **kw)
        best = series[-1][0]
        ax.text(r[best + "_hi"] + 0.012 * (xlim[1] - xlim[0]), y + off[best], fmt(r[best]), va="center",
                fontsize=9.2, fontweight="bold", color=pb.RED)
    ax.set_yticks(range(n))
    ax.set_yticklabels(list(s.domain)[::-1], fontsize=10.4)
    ax.tick_params(axis="y", length=0)
    ax.set_xlim(*xlim)
    ax.set_ylim(-0.6, n - 0.4)
    ax.grid(axis="x", color=GRID, lw=0.6)
    ax.set_axisbelow(True)
    for sp in ax.spines.values():
        sp.set_visible(False)
    ax.set_xlabel(xlabel, fontsize=9.6, color=INK2)
    ax.text(0, 1.13, f"{letter}  {title}", transform=ax.transAxes, fontsize=12.5, fontweight="bold")
    ax.text(0, 1.075, sub, transform=ax.transAxes, fontsize=9.6, color=INK2, va="center")


def chart(s):
    s = s.sort_values("r_twin_best", ascending=False).reset_index(drop=True)
    fig = plt.figure(figsize=(16, 8.4))
    fig.text(0.035, 0.94, "A digital twin's edge is searching more, not knowing you better", fontsize=21,
             fontweight="bold")
    fig.text(0.035, 0.895, "Monte Carlo over plausible ranges for seven everyday choices. A: how well you, today's "
             "digital twins and the best possible twin predict how a choice turns out for you.\nB: how much better "
             "the final pick is than a random option when a twin shortlists from far more options than you could "
             "ever try, and you make the final call.", fontsize=11.4, color=INK2, va="top", linespacing=1.45)
    axa = fig.add_axes([0.16, 0.22, 0.33, 0.53])
    axb = fig.add_axes([0.645, 0.22, 0.31, 0.53])
    sa = [("r_you", "You, today", dict(s=60, color=pb.NAVY)),
          ("r_twin_now", "Today's digital twin", dict(s=60, color=pb.GRAYS[0])),
          ("r_twin_best", "Best possible twin", dict(s=70, color=pb.RED))]
    dots(axa, s, sa, (0, 0.9), "Correlation with how it turns out for you", "A", "Who predicts it better?",
         "Accuracy; the best twin is capped by what only trying reveals and by noise",
         lambda v: f"{v:.2f}".lstrip("0"))
    sb = [("val_you", "You alone", dict(s=60, color=pb.NAVY)),
          ("val_hybrid_now", "Today's twin + you", dict(s=60, color=pb.GRAYS[0])),
          ("val_hybrid_best", "Best twin + you", dict(s=70, color=pb.RED))]
    dots(axb, s, sb, (0, 2.9), "How much better the pick is than a random option (SD)", "B",
         "Who should choose?", "Value of the final pick, twin shortlists and you choose",
         lambda v: f"{v:.1f}")
    for ax, ser in [(axa, sa), (axb, sb)]:
        for j, (_, lab, kw) in enumerate(ser):
            x = 0.01 + j * 0.31
            ax.scatter(x, 1.025, transform=ax.transAxes, clip_on=False, **{**kw, "s": 45})
            ax.text(x + 0.025, 1.025, lab, transform=ax.transAxes, va="center", fontsize=9, color=INK2)
    foot = ("Model: each option's outcome for you splits into shared quality (what crowds know), stable personal fit "
            "(knowable from a full model of you and the option), emergent fit (revealed only by trying, meeting or "
            "reading) and noise (mood, timing, your own inconsistency). A twin can see shared quality and personal "
            "fit but never emergent fit; you see some of all three. Shares and how much each chooser sees are drawn "
            "from ranges anchored to: a held-out test of a reading twin (r = .25 vs crowd .17, your own consistency "
            "~.70); Joel et al. 2017 and Fisman-Iyengar speed dating (0% of pair-specific desire predictable); "
            "twin studies of mate choice; hiring validities (Sackett et al. 2022) and rating reliability "
            "(Viswesvaran et al. 1996). Dots: medians of 2,000 draws (400 for B); lines: 10th-90th percentiles. "
            "In B you try 4-20 options and a twin screens 300-10,000; in two-sided domains (jobs, hiring, friends, "
            "dating) shared quality is rival, so only fit counts toward the gain. Judgement-based priors, not "
            "measurements: read the ordering, not the decimals.")
    fig.text(0.035, 0.12, textwrap.fill(foot, 225), fontsize=8.5, color=MUTED, va="top", linespacing=1.4)
    save(fig, "twin_ceiling")


def main():
    df = simulate()
    df.to_csv(HERE / "twin_ceiling_draws.csv", index=False)
    s = summarise(df)
    s.round(3).to_csv(HERE / "twin_ceiling_summary.csv", index=False)
    with pd.option_context("display.width", 250):
        print(s[["domain", "r_you", "r_twin_now", "r_twin_best", "val_you", "val_twin_now", "val_hybrid_now",
                 "val_twin_best", "val_hybrid_best", "p_best_twin_beats_you_r", "p_hybrid_now_beats_you_val"]]
              .round(2).to_string(index=False))
    chart(s)


if __name__ == "__main__":
    main()
```
