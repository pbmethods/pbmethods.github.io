# Who pays in more than they cost? Lifetime taxes vs public spending, men and women

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/fiscal-neutrality/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `hypergamy_fiscal_chart.py`

```text
Fiscal side of the "let the bottom half of men opt out" thought experiment.

Panel A: annual revenue swing — bottom-half men (25-64, by personal income) earn nothing vs the
top 5% of earners lifting taxable income 10% — once in income-tax-only terms, once in all-federal
terms, once with the transfers opted-out men newly draw.
Panel B: forward lifetime net fiscal NPV (age 22 to death, 3% real) for a man held at a given
percentile of male earnings, under three conventions for charging public spending.

Inputs: ACS 2024 1-year PUMS (notebooks/us_public_data/acs_sexratio, built by sexratio_fetch.py).
Run:  uv run --with polars,pyarrow,matplotlib,pillow,fonttools python notebooks/hypergamy_fiscal_chart.py
Writes hypergamy_fiscal_wm.png to ~/Desktop/Recent Projects/Substack Notes/Sex Marriage recession/ and the
unwatermarked original to Substack Notes/Unwatermarked graphs/Sex Marriage recession/.
```

### `fiscal_neutrality_chart.py`

```text
Who pays in more than they cost? Lifetime taxes / lifetime public spending, by earnings percentile, men and women.

Model: npv_man() in notebooks/hypergamy_fiscal_chart.py (full method in notebooks/marital_happiness/METHODOLOGY.md §5.3).
A representative person at each within-sex lifetime-earnings percentile, followed from age 22 to expected age at death,
2024 tax law and benefit levels, no real wage growth, everything discounted to age 22 at 3% real.
  - Earnings: men's prime-age lifetime earnings quantiles (p5 $12k ... p50 $62k ... p99 $610k, ACS men 35-54 above
    the median, compressed below it for lifetime averaging), on the ACS male age profile; nothing from 65.
    Women: the same within-sex percentile scaled by women's/men's earnings (ACS 2024, 0.42 at p25 to 0.71 at p75+),
    plus 5 years of life (Chetty et al. 2016).
  - Taxes paid: federal income tax (2024 single brackets, standard deduction, no credits), both halves of payroll tax,
    state and local tax at ITEP Who Pays (2024) effective rates by income.
  - Spending consumed: Social Security (2024 formula, claimed at 67), Medicare ($9k/16k/22k a year by age band),
    means-tested programs by earnings (Medicaid, ACA, SNAP; Medicaid long-term care at the bottom), all other public
    spending at $11,500 per adult-year (per-head share of services, defense and net interest: the headline
    convention), and the person's own childhood (K-12 ~$17k a year for 13 years plus ~$3k a year of child health and
    other spending, carried to 22 at 3%: ~$389k).
Ratio = NPV of taxes paid / NPV of spending on the person. Break-even is ratio 1; "pays in 2x" is ratio 2.
"Men and women together" sums a man's and a woman's taxes and spending at the same within-sex percentile
(equivalently, the mean NPV of a son and a daughter is >= 0 at break-even).
Alternative conventions are printed: services only ($6,000, no defense or interest) and transfers only ($0).

Run:  uv run --with polars,pyarrow,pandas,matplotlib,pillow,fonttools python notebooks/fiscal_neutrality_chart.py
Writes fiscal_neutrality_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the unwatermarked original to
Substack Notes/Unwatermarked graphs/.
```

## Notes and caveats

# Caveats: who pays in more than they cost (fiscal_neutrality_chart.py)

- **Convention drives the answer.** Charging every adult a per-head share of defense and net interest ($11.5k a
  year) is the headline. Services only ($6k, no defense or interest): break-even p77, 2x p93. Transfers only ($0,
  the CBO / Auerbach–Kotlikoff lower bound): break-even p68, 2x p89. All three include the person's own schooling.
- **Men alone vs men and women together.** Men alone break even at p77 and pay 2x at p93; women alone at p88 and p96.
  Women earn less at the same within-sex percentile (0.42–0.71 of men's) and live about 5 years longer, so the
  combined line sits between the two: p82 and p95.
- **Individuals, not households.** Each person is taxed as a single filer with no credits (EITC, CTC) and no
  spousal or survivor benefits. Joint filing, credits and spousal benefits would move the cutoffs; the direction
  is mixed (joint filing lowers a high earner's tax, credits lower low earners' tax, spousal benefits add spending).
- **Revenue left out.** Corporate, customs, excise and estate tax (~5% of personal income federally) are not
  allocated. Allocating them in proportion to income lowers the cutoffs a few points (see
  hypergamy_fiscal_marginal_chart.py).
- **Top tail understated.** Earnings stop at p99 = $610k and exclude capital income, so ratios above ~p95 are low.
- **Static.** 2024 law and benefit levels held fixed, no real wage growth, 3% real discount. Earlier sensitivity on
  the men's curve: 2% discount leaves break-even at p77, 0% moves it to p82; health spending growing 2% a year faster
  than wages moves it to p80.
- **Representative person.** Each percentile is one person on a fixed age profile; no unemployment spells, disability,
  or variation in life expectancy within a percentile.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `hypergamy_fiscal_chart.py`

```python
"""Fiscal side of the "let the bottom half of men opt out" thought experiment.

Panel A: annual revenue swing — bottom-half men (25-64, by personal income) earn nothing vs the
top 5% of earners lifting taxable income 10% — once in income-tax-only terms, once in all-federal
terms, once with the transfers opted-out men newly draw.
Panel B: forward lifetime net fiscal NPV (age 22 to death, 3% real) for a man held at a given
percentile of male earnings, under three conventions for charging public spending.

Inputs: ACS 2024 1-year PUMS (notebooks/us_public_data/acs_sexratio, built by sexratio_fetch.py).
Run:  uv run --with polars,pyarrow,matplotlib,pillow,fonttools python notebooks/hypergamy_fiscal_chart.py
Writes hypergamy_fiscal_wm.png to ~/Desktop/Recent Projects/Substack Notes/Sex Marriage recession/ and the
unwatermarked original to Substack Notes/Unwatermarked graphs/Sex Marriage recession/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import polars as pl

HERE = Path(__file__).resolve().parent
PQ = HERE / "us_public_data" / "acs_sexratio" / "pq" / "acs1_2024"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = Path("Sex Marriage recession")
OUT = NOTES / "Unwatermarked graphs" / SUB  # original; the _wm copy goes to NOTES / SUB
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
BLUE, ORANGE = pb.NAVY, pb.RED  # panel B: baseline convention / with his own childhood
GRIND, GRIND_ALPHA = pb.RED, .45  # panel A: the top-5% grind comparison (income tax solid, other taxes tinted)
# Panel A segments: taxes lost (grays, dark -> light), spending saved (navy, dark -> light), children
SEG_COLORS = [*pb.GRAYS[::-1], *pb.NAVY_RAMP[::-1], pb.MUTE]

# ---- 2024 tax law ---------------------------------------------------------------------------
STD = 14_600
BRACKETS = [(0, .10), (11_600, .12), (47_150, .22), (100_525, .24), (191_950, .32), (243_725, .35),
            (609_350, .37)]  # single filer
SS_BASE = 168_600


def income_tax(y):
    t = np.maximum(np.asarray(y, float) - STD, 0)
    out = np.zeros_like(t)
    for i, (lo, r) in enumerate(BRACKETS):
        hi = BRACKETS[i + 1][0] if i + 1 < len(BRACKETS) else np.inf
        out += r * np.clip(t - lo, 0, hi - lo)
    return out


def payroll_tax(y):  # both halves: the employer half is borne by the worker
    y = np.maximum(np.asarray(y, float), 0)
    return .124 * np.minimum(y, SS_BASE) + .029 * y + .009 * np.maximum(y - 200_000, 0)


def state_local_rate(pct):  # ITEP Who Pays (7th ed., 2024), effective state+local rate by income group
    return np.interp(pct, [10, 30, 50, 70, 87.5, 97, 99.5], [.114, .101, .096, .090, .084, .077, .072])


def acs():
    return (pl.scan_parquet(PQ / "*.parquet")
            .select(["SEX", "AGEP", "PINCP", "PWGTP"])
            .with_columns(pl.col("AGEP").cast(pl.Int32), pl.col("PINCP").cast(pl.Float64).fill_null(0),
                          pl.col("PWGTP").cast(pl.Float64))
            .filter(pl.col("AGEP") >= 18).collect().to_pandas())


def wquant(x, w, q):
    o = np.argsort(x)
    c = np.cumsum(w[o]) / w.sum()
    return np.interp(q, c, x[o])


# ---- Panel A: "they just disappear" vs "the top 5% grind" -----------------------------------------
def men_by_age(df, lo_pct, hi_pct):
    """ACS men 25-64 whose personal income is in [lo_pct, hi_pct) of men 25-64: count by single year of age."""
    men = df[(df.SEX == "1") & df.AGEP.between(25, 64)]
    inc, w = men.PINCP.clip(lower=0).values, men.PWGTP.values
    lo, hi = wquant(inc, w, lo_pct / 100), wquant(inc, w, hi_pct / 100) if hi_pct < 100 else np.inf
    sel = men[(inc >= lo) & (inc < hi)] if lo_pct > 0 else men[inc < hi]
    return sel.groupby("AGEP").PWGTP.sum()


def bottom_half_cells(df, bins=25):
    """ACS men 25-64 below the male median, grouped by age x income-percentile cell: (age, pct, income, weight)."""
    men = df[(df.SEX == "1") & df.AGEP.between(25, 64)]
    inc, w = men.PINCP.clip(lower=0).values, men.PWGTP.values
    o = np.argsort(inc, kind="stable")
    pct = np.empty(len(inc))
    pct[o] = 100 * (np.cumsum(w[o]) - w[o] / 2) / w.sum()
    low = men.assign(inc=inc, pct=pct, w=w)[pct < 50]
    low = low.assign(cell=(low.pct // (50 / bins)).astype(int))
    g = low.groupby(["AGEP", "cell"]).apply(
        lambda x: pd.Series({"pct": np.average(x.pct, weights=x.w), "inc": np.average(x.inc, weights=x.w),
                             "w": x.w.sum()}), include_groups=False).reset_index()
    return g


def disappear_parts(cells, public):
    """If every bottom-half man vanished today: NPV of what is lost (taxes, negative) and saved (spending, positive).
    Each man keeps today's income, moved along the male age-earnings profile until 65 (no regression to the mean)."""
    tot = {}
    for r in cells.itertuples():
        c = npv_man(r.pct, public, a0=r.AGEP, components=True, base=r.inc / age_mult(r.AGEP))
        for k, v in c.items():
            tot[k] = tot.get(k, 0) + r.w * v
    return {"Income tax": -tot["it"], "Payroll tax": -tot["pt"], "State & local tax": -tot["sl"],
            "Social Security & Medicare": tot["ss"] + tot["medicare"], "Medicaid, ACA, SNAP": tot["mt"],
            "Services (per-head cost)": tot["public"]}


# The top 5% is calibrated to IRS returns, not ACS: ACS top-codes incomes and leaves out most capital income,
# which is where the top 5%'s 61% of income tax comes from (IRS SOI 2022: 38.3% of AGI, 61.0% of tax).
FY24_INCOME_TAX = 2.43e12  # CBO, individual income tax receipts
AVG_RATE_ALL = .145  # IRS 2022, income tax / AGI, all returns
TOP5_TAX = .610 * FY24_INCOME_TAX
TOP5_AGI = .383 * FY24_INCOME_TAX / AVG_RATE_ALL
TOP5_STATE_RATE = .075  # ITEP, top 5%


def grind_annual(k):
    """Extra taxes per year if the top 5% lift AGI by k: income tax in proportion (the 6%-for-10% framing),
    plus 3.8% Medicare/NIIT and state & local tax on the extra income."""
    return k * TOP5_TAX + k * TOP5_AGI * (.038 + TOP5_STATE_RATE)


# Bottom-half men's births per 1,000 per year by 5-year age band: PSID 2005-21 (own earnings below the
# age-band median, household heads and spouses), scaled by 0.84 so the PSID male TFR (~1.92) matches the
# national ~1.62. Implied bottom-half male TFR ~1.4 vs ~1.8 for the top half.
BOTTOM_ASFR = {20: 61.6, 25: 88.6, 30: 90.8, 35: 59.8, 40: 27.1, 45: 5.5, 50: 1.9, 55: 0}
ASFR_SCALE = 1.62 / 1.92
CHILD_RANK = (33, .34)  # Chetty et al. 2014: child income rank ≈ 33 + 0.34 × parent rank


def forgone_children(cells, public):
    """NPV today of the net fiscal cost of the children bottom-half men would still have fathered:
    each child's birth-to-death NPV (own childhood included, half sons, half daughters), discounted from birth."""
    total = 0
    for r in cells.itertuples():
        child_pct = CHILD_RANK[0] + CHILD_RANK[1] * r.pct
        at_birth = np.mean([npv_man(child_pct, public, child=True, female=f) for f in (False, True)]) * (1 + R) ** -22
        births = sum(BOTTOM_ASFR[(x // 5) * 5] / 1000 * ASFR_SCALE * (1 + R) ** -(x - r.AGEP)
                     for x in range(int(r.AGEP), 60))
        total += r.w * births * -at_birth
    return total


def grind_total(ages, k):
    """NPV of the extra taxes over the remaining careers (to 65) of top-5% men, by their ACS age mix:
    (federal income tax, everything else)."""
    shares = ages / ages.sum()
    annuity = sum(sh * sum((1 + R) ** -t for t in range(65 - a)) for a, sh in shares.items())
    return k * TOP5_TAX * annuity, (grind_annual(k) - k * TOP5_TAX) * annuity


# ---- Panel B: lifetime NPV ---------------------------------------------------------------------
# Lifetime male earnings quantiles (prime-age annual average, 2024 $). ACS men 35-54 above the median;
# the bottom is compressed vs a single-year cross-section because lifetime ranks average out
# transitory zero-income years (Guvenen et al. 2022 lifetime-earnings dispersion).
LIFE_Q = np.array([5, 10, 25, 50, 75, 90, 95, 99])
LIFE_Y = np.array([12_000, 20_000, 36_000, 62_000, 105_000, 180_000, 255_000, 610_000])
AGE_PROFILE = {22: .55, 25: .77, 35: 1.0, 45: 1.08, 55: .93}  # ACS male medians by age band / 35-44
LE_Q = [1, 10, 25, 50, 75, 90, 99]
LE_AGE = [73, 77, 80, 82.5, 84.5, 86, 87]  # Chetty et al. 2016, men's expected age at death at 40
R = .03

# Public spending charged per adult per year (2024 $), on top of modelled transfers:
# K-12 (~$17k x 13 yrs) + child Medicaid/CHIP and other child spending (~$3k x 18 yrs), carried to age 22 at 3%
CHILDHOOD_AT_22 = sum(17_000 * 1.03 ** (22 - a) for a in range(5, 18)) + sum(3_000 * 1.03 ** (22 - a) for a in range(18))
CONVENTIONS = [  # label, public spending per adult-year, own childhood charged?, color, linestyle
    ("Transfers only (CBO / Auerbach–Kotlikoff style)", 0, False, BLUE, ":"),
    ("+ state/local & non-defense services, average cost", 6_000, False, BLUE, "--"),
    ("All public spending per head, incl. defense & debt interest", 11_500, False, BLUE, "-"),
    ("… plus his own childhood (school, child health)", 11_500, True, ORANGE, "-"),
]


def age_mult(a):
    ks = sorted(AGE_PROFILE)
    return AGE_PROFILE[max(k for k in ks if k <= a)]


# Women's income at the same within-sex percentile, as a share of men's (ACS 2024, ages 35-54), and their
# longer lives (Chetty et al. 2016: ~5 years at most income ranks)
FEMALE_Q, FEMALE_RATIO, FEMALE_EXTRA_YEARS = [25, 40, 50, 60, 75], [.42, .60, .66, .68, .71], 5


def npv_man(pct, public=0.0, child=False, components=False, a0=22, mult=1.0, base=None, female=False, health_g=0.0,
            other_rev=0.0):
    """Forward NPV at age a0 of a man at earnings percentile pct (earnings scaled by mult).
    base: his prime-age (35-44) earnings; defaults to the lifetime-earnings quantile for pct.
    other_rev: federal revenue not modelled by tax (corporate, customs, excise, estate, other) as a share of his
    income (earnings, then Social Security), i.e. allocated in proportion to income."""
    base = (np.exp(np.interp(pct, LIFE_Q, np.log(LIFE_Y))) if base is None else base) * mult
    death = np.interp(pct, LE_Q, LE_AGE)
    if female:
        base *= np.interp(pct, FEMALE_Q, FEMALE_RATIO)
        death += FEMALE_EXTRA_YEARS
    ages = np.arange(a0, max(int(np.ceil(death)), a0 + 1))
    earn = np.array([base * age_mult(a) if a < 65 else 0 for a in ages])
    disc = (1 + R) ** -(ages - a0)
    it, pt, sl = income_tax(earn), payroll_tax(earn), state_local_rate(pct) * earn
    # Social Security: PIA on 35-year AIME, 2024 bend points, claimed at 67
    aime = min(base, SS_BASE) * np.mean([age_mult(a) for a in range(30, 65)]) / 12
    pia = .9 * min(aime, 1_174) + .32 * np.clip(aime - 1_174, 0, 7_078 - 1_174) + .15 * max(aime - 7_078, 0)
    ss = np.where(ages >= 67, 12 * pia, 0)
    sl = sl + other_rev * (earn + ss)  # booked with state & local tax: neither is federal income or payroll
    taxes = it + pt + sl
    medicare = np.where(ages >= 85, 22_000, np.where(ages >= 75, 16_000, np.where(ages >= 65, 9_000, 0)))
    # means-tested: Medicaid/ACA/SNAP by working-age earnings; Medicaid long-term care for the poor in old age
    mt = np.where(ages < 65, np.interp(earn, [0, 21_000, 40_000, 60_000], [5_000, 3_500, 800, 0]),
                  np.interp(pct, [0, 30, 50], [5_000, 1_500, 0]))
    # health spending (Medicare, Medicaid/ACA) growing faster than wages, from today
    hg = (1 + health_g) ** (ages - a0)
    medicare, mt = medicare * hg, mt * hg
    spend = ss + medicare + mt + public
    net = (taxes - spend) * disc
    child_cost = CHILDHOOD_AT_22 if child and a0 == 22 else 0
    if components:
        return dict(taxes=(taxes * disc).sum(), it=(it * disc).sum(), pt=(pt * disc).sum(), sl=(sl * disc).sum(), ss=(ss * disc).sum(), medicare=(medicare * disc).sum(),
                    mt=(mt * disc).sum(), public=(public * disc).sum(), child=child_cost, net=net.sum() - child_cost)
    return net.sum() - child_cost


def multiple_pct(public, child, k):
    """Lowest percentile whose lifetime taxes reach k times the spending on him (NPV)."""
    ps = np.linspace(50, 99.9, 1000)
    for p in ps:
        c = npv_man(p, public, child, components=True)
        if c["taxes"] >= k * (c["ss"] + c["medicare"] + c["mt"] + c["public"] + c["child"]):
            return p
    return np.nan


def breakeven(public, child, health_g=0.0):
    ps = np.linspace(1, 99.5, 400)
    v = np.array([npv_man(p, public, child, health_g=health_g) for p in ps])
    return ps[np.argmax(v > 0)]


def main():
    df = acs()
    cells, top_ages = bottom_half_cells(df), men_by_age(df, 95, 100)
    print(f"bottom-half men 25-64: {cells.w.sum()/1e6:.1f}M; top-5%: {top_ages.sum()/1e6:.1f}M")
    parts = [disappear_parts(cells, pub) for _, pub, ch, _, _ in CONVENTIONS if not ch]
    parts = parts[:2]  # transfers only; + services (headline)
    kids = dict(parts[1], **{"Their future children (net)": forgone_children(cells, CONVENTIONS[1][1])})
    parts = [dict(pt, **{"Their future children (net)": 0}) for pt in parts] + [kids]
    gone = [(lab, sum(pt.values()) / 1e12) for lab, pt in zip(["t", "s", "k"], parts)]
    print("disappear parts $T:", [{k[:12]: round(v / 1e12, 1) for k, v in pt.items()} for pt in parts])
    grind = [(k, *(v / 1e12 for v in grind_total(top_ages, k))) for k in (.05, .10, .20)]
    print("disappear $T:", [(l[:20], round(v, 1)) for l, v in gone], "grind $T:", [(k, round(it + other, 2)) for k, it, other in grind])
    ps = np.linspace(2, 99, 300)
    curves = [(lab, [npv_man(p, pub, ch) / 1e3 for p in ps], col, ls, breakeven(pub, ch), (pub, ch))
              for lab, pub, ch, col, ls in CONVENTIONS if ls == "-"]  # panel B: average-cost conventions only
    for lab, _, _, _, be, _ in curves:
        print(f"{lab}: breakeven p{be:.0f}")

    fig, (a1, a2) = plt.subplots(1, 2, figsize=(14, 6.4), gridspec_kw=dict(width_ratios=[1, 1.25], wspace=.32))

    # Panel A ------------------------------------------------------------------------------------
    short = ["Transfers only", "+ state/local & non-defense\nservices (headline)", "+ the children they'd\nstill have had"]
    rows = [f"Bottom-half men vanish\n{lab}" for lab in short] + [f"Top-5% men earn {k:.0%} more" for k, *_ in grind]
    y = -np.arange(len(rows), dtype=float)
    y[3:] -= .6
    for yi, pt, (_, net), hl in zip(y, parts, gone, [False, True, False]):
        lo = hi = 0
        for (k, v), col in zip(pt.items(), SEG_COLORS):
            v /= 1e12
            if v < 0:
                a1.barh(yi, v, .62, left=lo, color=col, alpha=1 if hl else .6)
                if hl:
                    a1.text(lo + v / 2, yi, f"−{abs(v):.1f}", ha="center", va="center", fontsize=8.5,
                            color=SURFACE if col != SEG_COLORS[2] else INK)
                lo += v
            elif v > 0:
                a1.barh(yi, v, .62, left=hi, color=col, alpha=1 if hl else .6)
                if hl and v > 3:
                    a1.text(hi + v / 2, yi, f"+{v:.1f}", ha="center", va="center", fontsize=8.5,
                            color=SURFACE if col in SEG_COLORS[3:5] else INK)
                hi += v
        a1.plot(net, yi, "D", color=INK, ms=7, zorder=5)
        a1.text(hi + .4, yi, f"net +${net:.1f}T", va="center", ha="left", fontsize=10.5, color=INK,
                fontweight="bold" if hl else "normal")
    for yi, (k, it, other) in zip(y[3:], grind):
        al = 1 if k == .10 else .55
        a1.barh(yi, it, .62, color=GRIND, alpha=al)
        a1.barh(yi, other, .62, left=it, color=GRIND, alpha=al * GRIND_ALPHA)
        if it > 1.5:
            a1.text(it / 2, yi, f"+{it:.1f}", ha="center", va="center", fontsize=8.5, color=SURFACE)
        a1.text(it + other + .4, yi, f"+${it + other:.1f}T", va="center", ha="left", fontsize=10.5, color=INK)
    from matplotlib.patches import Patch
    from matplotlib.lines import Line2D
    handles = [Patch(color=c, label=("Lost: " if i < 3 else "Saved: ") + k) for i, (k, c) in enumerate(zip(parts[0], SEG_COLORS))]
    handles.append(Line2D([], [], marker="D", color=INK, ls="", ms=7, label="Net"))
    handles += [Patch(color=GRIND, label="Gained: income tax"), Patch(color=GRIND, alpha=GRIND_ALPHA, label="Gained: Medicare/NIIT, state tax")]
    a1.legend(handles=handles, loc="upper center", bbox_to_anchor=(.42, -.08), ncol=2, fontsize=8.6, frameon=False,
              columnspacing=1.2, handlelength=1.1, labelcolor=INK)
    a1.set_yticks(y, rows, fontsize=9.5)
    a1.axvline(0, color=INK, lw=.8)
    a1.set_xlim(min(sum(v for v in pt.values() if v < 0) for pt in parts) / 1e12 * 1.08,
                max(sum(v for v in pt.values() if v > 0) for pt in parts) / 1e12 * 1.3)
    a1.xaxis.set_major_formatter(lambda t, _: ("−" if t < 0 else "+" if t > 0 else "") + f"${abs(t):.0f}T")
    a1.tick_params(colors=MUTED, labelsize=10)
    a1.tick_params(axis="y", length=0, labelcolor=INK)
    a1.xaxis.grid(True, color=GRID, lw=.6)
    a1.yaxis.grid(False)
    a1.set_title("A. Fiscal gain to everyone else, NPV today", loc="left", fontsize=13, color=INK,
                 fontweight="bold", pad=12)

    # Panel B ------------------------------------------------------------------------------------
    for lab, v, col, ls, be, _ in curves:
        a2.plot(ps, v, color=col, ls=ls, lw=2.2, label=f"{lab}\nbreakeven ≈ p{be:.0f}")
        a2.plot([be], [0], "o", color=col, ms=6, zorder=5)
    two_x = multiple_pct(11_500, True, 2)
    v2 = npv_man(two_x, 11_500, True) / 1e3
    a2.plot([two_x], [v2], "o", color=ORANGE, ms=7, mfc=SURFACE, mew=2, zorder=6)
    a2.annotate(f"Pays 2× what he costs ≈ p{two_x:.0f}\n(~${np.exp(np.interp(two_x, LIFE_Q, np.log(LIFE_Y))) / 1e3:.0f}k/yr at prime age)",
                xy=(two_x, v2), xytext=(82, 2_400), fontsize=9.5, color=INK, ha="center", multialignment="center",
                arrowprops=dict(arrowstyle="-", color=MUTED, lw=.8))
    a2.axhline(0, color=INK, lw=.8)
    a2.axvspan(0, 50, color="#f0efec", zorder=0)
    a2.text(25, 1_500, "bottom half\nof men", ha="center", fontsize=10, color=MUTED)
    a2.set_xscale("function", functions=(lambda x: -np.log(100.5 - x), lambda u: 100.5 - np.exp(-u)))
    a2.set_xticks([25, 50, 75, 90, 95, 99], ["p25", "p50", "p75", "p90", "p95", "p99"])
    a2.set_xlim(2, 99.3)
    a2.set_ylim(-1_000, 5_500)
    a2.set_yticks(range(-1_000, 5_001, 1_000), [("−" if t < 0 else "") + f"${abs(t) / 1e3:g}M" if t else "0"
                                               for t in range(-1_000, 5_001, 1_000)])
    a2.grid(axis="y", color=GRID, lw=.6)
    a2.tick_params(colors=MUTED, labelsize=10)
    a2.set_xlabel("Man's lifetime-earnings percentile (log-odds scale)", color=MUTED, fontsize=10)
    a2.set_title("B. Lifetime net fiscal contribution from age 22, NPV per man", loc="left", fontsize=13,
                 color=INK, fontweight="bold", pad=12)
    a2.legend(loc="upper left", fontsize=8.6, frameon=True, facecolor=SURFACE, edgecolor="none", framealpha=.95,
               labelcolor=INK, borderaxespad=.2)

    fig.suptitle(f"If below-median men vanished, the books gain ~${gone[1][1]:.0f}T — {gone[1][1] / (grind[1][1] + grind[1][2]):.0f}x a 10% grind at the top",
                 x=.01, ha="left", fontsize=17, fontweight="bold", color=INK, y=1.02)
    fig.text(.01, -.18, "\n".join([
        "Baseline assumption: the bottom half of men (25–64, below the median personal income, ACS 2024) disappear today. "
        "Their future taxes and all future spending on them stop; nobody else's earnings change.",
        "A: gain = −(sum of their forward NPVs at current age); each man keeps today's income along the male age-earnings "
        "profile, with no regression to the mean. Defense and debt interest are not counted: they don't shrink when people vanish.",
        "Children: future births at bottom-half male fertility (PSID 2005–21, scaled to US male TFR: ≈1.4 lifetime, 0.32 still to come per man today), each child's "
        "birth-to-death NPV at rank 33 + 0.34 × father's (Chetty et al. 2014),",
        "half sons, half daughters (women: ACS income at the same percentile, +5 years of life). Assumes their partners don't have those children with other men.",
        "Top 5%: IRS 2022 (61% of income tax, "
        "38% of AGI); +k income adds k of their income tax, plus 3.8% Medicare/NIIT and 7.5% state tax on the extra income,",
        "over top-5% men's remaining careers to 65 (they average 48, so fewer years left than the bottom half).",
        "B: 2024 tax law, single filer, both payroll halves, ITEP state/local rates; Social Security from the benefit "
        "formula; Medicare by age; Medicaid/ACA/SNAP by earnings;",
        f"life expectancy by income (Chetty et al. 2016). Red line adds ~${CHILDHOOD_AT_22/1e3:.0f}k of his own "
        "childhood spending carried to age 22. 3% real discount, no wage growth. Excludes corporate tax, disability, "
        "child credits."]),
        fontsize=8.3, color=MUTED, ha="left", va="top")

    OUT.mkdir(parents=True, exist_ok=True)
    out = OUT / "hypergamy_fiscal.png"
    fig.savefig(out, dpi=200, bbox_inches="tight", facecolor=SURFACE)
    print("wrote", out)
    wm = NOTES / SUB / (out.stem + "_wm.png")
    wm.parent.mkdir(parents=True, exist_ok=True)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)


if __name__ == "__main__":
    main()
```

### `fiscal_neutrality_chart.py`

```python
"""Who pays in more than they cost? Lifetime taxes / lifetime public spending, by earnings percentile, men and women.

Model: npv_man() in notebooks/hypergamy_fiscal_chart.py (full method in notebooks/marital_happiness/METHODOLOGY.md §5.3).
A representative person at each within-sex lifetime-earnings percentile, followed from age 22 to expected age at death,
2024 tax law and benefit levels, no real wage growth, everything discounted to age 22 at 3% real.
  - Earnings: men's prime-age lifetime earnings quantiles (p5 $12k ... p50 $62k ... p99 $610k, ACS men 35-54 above
    the median, compressed below it for lifetime averaging), on the ACS male age profile; nothing from 65.
    Women: the same within-sex percentile scaled by women's/men's earnings (ACS 2024, 0.42 at p25 to 0.71 at p75+),
    plus 5 years of life (Chetty et al. 2016).
  - Taxes paid: federal income tax (2024 single brackets, standard deduction, no credits), both halves of payroll tax,
    state and local tax at ITEP Who Pays (2024) effective rates by income.
  - Spending consumed: Social Security (2024 formula, claimed at 67), Medicare ($9k/16k/22k a year by age band),
    means-tested programs by earnings (Medicaid, ACA, SNAP; Medicaid long-term care at the bottom), all other public
    spending at $11,500 per adult-year (per-head share of services, defense and net interest: the headline
    convention), and the person's own childhood (K-12 ~$17k a year for 13 years plus ~$3k a year of child health and
    other spending, carried to 22 at 3%: ~$389k).
Ratio = NPV of taxes paid / NPV of spending on the person. Break-even is ratio 1; "pays in 2x" is ratio 2.
"Men and women together" sums a man's and a woman's taxes and spending at the same within-sex percentile
(equivalently, the mean NPV of a son and a daughter is >= 0 at break-even).
Alternative conventions are printed: services only ($6,000, no defense or interest) and transfers only ($0).

Run:  uv run --with polars,pyarrow,pandas,matplotlib,pillow,fonttools python notebooks/fiscal_neutrality_chart.py
Writes fiscal_neutrality_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the unwatermarked original to
Substack Notes/Unwatermarked graphs/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
from matplotlib.collections import LineCollection
from matplotlib.colors import LinearSegmentedColormap

sys.path.insert(0, str(Path(__file__).resolve().parent))
import hypergamy_fiscal_chart as fc  # noqa: E402

pb = fc.pb
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT = NOTES / "Unwatermarked graphs" / "fiscal_neutrality.png"
WM = NOTES / "fiscal_neutrality_wm.png"  # alts add _linx / _linear before _wm
HEADLINE = 11_500
# Combined line colored by its own ratio (log scale): deep burgundy in deficit, gray at break-even,
# greening up to 2x, then emerald to deep green
GRADIENT = [(.08, "#3d0612"), (.3, "#6e0f22"), (.65, "#93404c"), (1, "#9a9893"), (1.5, "#86b08f"),
            (2, "#2f9a64"), (3, "#0f7a50"), (6, "#08452b")]
PS = np.linspace(1, 99.6, 1200)


def paid_spent(p, public, female):
    c = fc.npv_man(p, public, child=True, components=True, female=female)
    return c["taxes"], c["ss"] + c["medicare"] + c["mt"] + c["public"] + c["child"]


def ratios(public):
    m = np.array([paid_spent(p, public, False) for p in PS])
    w = np.array([paid_spent(p, public, True) for p in PS])
    both = m + w
    return {"Men": m[:, 0] / m[:, 1], "Women": w[:, 0] / w[:, 1], "Both": both[:, 0] / both[:, 1]}


def cross(r, k):
    return np.interp(k, r[: np.argmax(r >= k) + 1], PS[: np.argmax(r >= k) + 1])


def ordinal(n):
    return f"{n}{'th' if 10 <= n % 100 <= 20 else {1: 'st', 2: 'nd', 3: 'rd'}.get(n % 10, 'th')}"


def earnings(p, female):
    y = np.exp(np.interp(p, fc.LIFE_Q, np.log(fc.LIFE_Y)))
    return y * (np.interp(p, fc.FEMALE_Q, fc.FEMALE_RATIO) if female else 1)


def main(linear_x=False, linear_y=False, suffix=""):
    """linear_x / linear_y: plain percentile and ratio axes instead of the tail-stretched x and log y."""
    for lab, pub in [("All spending per head (headline)", HEADLINE), ("Services only", 6_000), ("Transfers only", 0)]:
        r = ratios(pub)
        print(lab + ": " + ", ".join(f"{k} break-even p{cross(v, 1):.1f}, 2x p{cross(v, 2):.1f}" for k, v in r.items()))
    r = ratios(HEADLINE)
    be, two = cross(r["Both"], 1), cross(r["Both"], 2)

    fig, ax = plt.subplots(figsize=(10, 6.6))
    fig.subplots_adjust(left=.085, right=.87, top=.80, bottom=.15)
    ax.plot(PS, r["Men"], color=pb.GRAYS[0], lw=1.6, ls="--")
    ax.plot(PS, r["Women"], color=pb.GRAYS[0], lw=1.6, ls=":")
    lo, hi = np.log(GRADIENT[0][0]), np.log(GRADIENT[-1][0])
    cmap = LinearSegmentedColormap.from_list("deficit_surplus", [((np.log(v) - lo) / (hi - lo), c) for v, c in GRADIENT])
    pts = np.column_stack([PS, r["Both"]])
    seg = np.stack([pts[:-1], pts[1:]], axis=1)
    lc = LineCollection(seg, cmap=cmap, norm=plt.Normalize(lo, hi), lw=6, capstyle="round", zorder=4)
    lc.set_array(np.log(np.sqrt(r["Both"][:-1] * r["Both"][1:])))
    ax.add_collection(lc)
    for lab, txt, bold in [("Men", "Men", False), ("Both", "Men + women", True), ("Women", "Women", False)]:
        ax.text(PS[-1] + .05, r[lab][-1], "  " + txt, color=pb.INK if bold else pb.INK2, fontsize=10,
                fontweight="bold" if bold else "normal", va="center", ha="left", clip_on=False)

    for k in (1, 2):
        ax.axhline(k, color=pb.INK if k == 1 else pb.MUTED, lw=.9 if k == 1 else .8, zorder=1)
    ax.text(5.5, 1.04, "Break-even: pays in what they cost", fontsize=9.5, color=pb.INK2, va="bottom")
    ax.text(5.5, 2.08, "Pays in twice what they cost", fontsize=9.5, color=pb.INK2, va="bottom")

    top = 6.2 if linear_y else 9.5
    if linear_x:  # no room right of p95: both labels sit left of their lines, the break-even one lower
        spots = [(be, 1, "Break-even", "right", 3.6 if linear_y else 3.4), (two, 2, "Pays in 2x", "right", top)]
    else:
        spots = [(be, 1, "Break-even", "right", top), (two, 2, "Pays in 2x", "left", top)]
    for x, k, head, side, y in spots:
        ax.plot([x], [k], "o", color=pb.SURFACE, mec=pb.INK, mew=2.2, ms=11, zorder=6)
        ax.plot([x, x], [0 if linear_y else .08, y * (1.12 if linear_y else 1.35)], color=pb.INK2, lw=.8,
                ls=(0, (2, 2)), zorder=1)
        m, w = (int(round(earnings(x, f) / 1e3, -1)) for f in (False, True))
        ax.text(x + (-.6 if side == "right" else .4), y, f"{head}: {ordinal(round(x))} percentile\n"
                f"men earning ~\\${m}k, women ~\\${w}k a year", fontsize=9.5, color=pb.INK, ha=side, va="center",
                fontweight="bold")

    if linear_y:
        ax.set_yticks(range(6), ["0", "1x", "2x", "3x", "4x", "5x"])
        ax.set_ylim(0, 7)
    else:
        ax.set_yscale("log")
        ax.set_yticks([.1, .25, .5, 1, 2, 4], ["0.1x", "0.25x", "0.5x", "1x", "2x", "4x"])
        ax.minorticks_off()
        ax.set_ylim(.08, 14)
    if linear_x:
        ax.set_xticks([0, 25, 50, 75, 90, 95, 100], ["p0", "p25", "p50", "p75", "p90", "p95", "p100"])
        ax.set_xlim(0, 100)
    else:
        ax.set_xscale("function", functions=(lambda x: -np.log(100.5 - x), lambda u: 100.5 - np.exp(-u)))
        ax.set_xticks([10, 25, 50, 75, 90, 95, 99], ["p10", "p25", "p50", "p75", "p90", "p95", "p99"])
        ax.set_xlim(5, 99.6)
    ax.set_xlabel("Lifetime earnings percentile, within own sex")
    ax.set_ylabel("Lifetime taxes paid ÷ public spending received")
    ax.grid(axis="y", color=pb.GRID, lw=.7)
    ax.grid(axis="x", visible=False)

    fig.text(.085, .935, f"Only the top {100 - round(be)}% pay in more than they cost; the top {100 - round(two)}% pay in twice as much",
             fontsize=15.5, fontweight="bold", color=pb.INK)
    fig.text(.085, .865, "Lifetime taxes paid divided by lifetime public spending on a person, including their own schooling,\n"
             "both valued at age 22. Men and women at the same within-sex percentile, combined.",
             fontsize=10.5, color=pb.INK2, va="center")
    fig.text(.085, .03, "Federal income, payroll (both halves) and state/local tax, 2024 law. Spending: Social Security, Medicare, "
             "means-tested programs, own K-12 and child health (~$389k at 22),\nand $11.5k per adult-year of other "
             "public spending (services, defense, debt interest per head). 3% real discount, 2024 levels. "
             f"Services-only convention: break-even p{cross(ratios(6_000)['Both'], 1):.0f}, 2x p{cross(ratios(6_000)['Both'], 2):.0f}.\n"
             "Sources: ACS 2024 PUMS; IRS/SSA 2024 rules; ITEP Who Pays (2024); Chetty et al. (2016) life expectancy by income.",
             fontsize=7.8, color=pb.MUTED, va="bottom")

    out = OUT.with_name(OUT.stem + suffix + ".png")
    wm = WM.with_name(OUT.stem + suffix + "_wm.png")
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
    print("wrote", out, wm)


if __name__ == "__main__":
    main()
    main(linear_x=True, suffix="_linx")  # alt: plain percentile axis, log ratio
    main(linear_x=True, linear_y=True, suffix="_linear")  # alt: both axes plain
```
