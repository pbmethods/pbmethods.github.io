# No known run has trained across sites at the scale that needs it

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-02.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/cross-site-training/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `ceiling.py`

```text
Chinchilla ceiling of all-US and all-world AI compute (as of January 2027).

Question: if every AI accelerator in the US (or the world) trained one dense,
Chinchilla-optimal model, how many parameters could it have?

Model
-----
Training compute C = 6 N D (FLOP), Chinchilla-optimal D = 20 N tokens, so
C = 120 N^2 and N = sqrt(C / 120). 10x parameters costs 100x compute.
C = (installed H100e) x (realized training FLOP/s per H100e) x (run seconds).
N is dense-equivalent: for a mixture-of-experts model it is the ACTIVE parameter
count; total parameters can be 10-30x larger at the same compute.

Installed world stock, three routes (H100e = chips x dense 8-bit peak / H100's):
  A. Chip sales: Epoch AI chip-sales timelines (ai_chip_sales_timelines_by_chip.csv,
     updated 2026-11-24), all chips shipped through Sep 2026 (3-month deploy lag to
     Jan 2027), summed with Epoch's 5th/95th percentile bands.
  B. Power: IEA data-centre electricity (415 TWh 2024, 15% of it AI servers; AI-focused
     use +50% in 2025) grown to a late-2026 run rate, converted to IT capacity (PUE,
     load factor) and to H100e using the site-level ratio in Epoch's data_centers.csv.
  C. Revenue: Nvidia data-centre revenue FY2023-Q3 FY2027 (company releases), compute
     share, $ per H100e, and Nvidia's share of H100e (Epoch designer split).
     Partly shares inputs with A (Epoch's chip model uses Nvidia revenue).
US share: Epoch chip-imports explorer, 72% of H100e arriving 2022-Jun 2026, 78% of
H1 2026 arrivals.

Realized FLOP/s per H100e: from Epoch's model database, Grok 3 (2.3e26 FLOP, 80k H100,
2160 h) and GPT-6 Astra (9.4e26, 100k GB200 = ~253k H100e, assumed 80-120 days) give
3.7-4.6e14, i.e. ~20% of dense FP8 peak. A country- or world-spanning run is a
heterogeneous multi-site run, so the range is widened downward.

Data: Chinchilla tokens vs Epoch's effective stock of public human text (300T tokens,
90% CI 100T-1000T), allowing up to 4 epochs of repetition (Muennighoff et al. 2023).
```

### `topology_chart.py`

```text
Where known training runs were trained, against the compute ceilings of each hardware layer.

Data
----
Training compute (FLOP) and dates are Epoch AI's estimates (all_ai_models.csv, downloaded
2027-01-02), except Covenant-72B, computed as 6 x 72B params x 1.1T tokens (arXiv 2603.08163).
Topology (where a run was trained) comes from the developers' own statements:
- Across data centers / clusters (red): Gemini 1.0 Ultra ("TPUv4 SuperPods ... across multiple
  datacenters", Gemini report 2023); GPT-4.5 ("multi-cluster training", OpenAI's Pretraining
  GPT-4.5 interview, per Epoch's notes). Gemini 1.5 and Gemini 2.5 were also trained across
  data centers or buildings, but Epoch has no compute estimate for them, so they are not plotted.
- One site (gray): runs whose developer or Epoch names a single cluster (Colossus 1/2, Abilene,
  Meta's 16k-H100 cluster, DeepSeek's 2,048 H800s, Nvidia's 6,144 H100s).
- Over the internet (navy): OpenDiLoCo 1.1B, INTELLECT-1 (Prime Intellect), Covenant-72B.
Runs with no disclosed topology (GPT-5, Claude, Model 7, GPT-Ada) are left out.

Ceiling lines: compute of the largest Chinchilla-optimal 6-month run each hardware layer could
host in January 2027, C = 120 N^2 at the median N from ceiling.py (results.json). 100T dense is
C = 120 x (1e14)^2.
```

## Results

### `training_runs.csv`

| model | date | training_flop | trained |
|---|---|---|---|
| Gemini 1.0 Ultra | 2023-12-06 | 5e+25 | across data centers or clusters |
| GPT-4.5 | 2025-02-27 | 250000000000000003321888768.000 | across data centers or clusters |
| Llama 3.1 405B | 2024-07-23 | 38000000000000000436207616.000 | one site |
| Nemotron-4 340B | 2024-06-14 | 18000000000000000771751936.000 | one site |
| DeepSeek-V3 | 2024-12-24 | 3299999999999999890948096.000 | one site |
| Grok 3 | 2025-02-17 | 230000000000000005804916736.000 | one site |
| Grok 4 | 2025-07-09 | 3e+26 | one site |
| GPT-6 Astra | 2026-09-03 | 939999999999999952017162240.000 | one site |
| Grok 5 | 2026-12-31 | 139999999999999999798673408.000 | one site |
| OpenDiLoCo 1.1B | 2024-07-10 | 610000000000000000000.000 | over the internet |
| INTELLECT-1 | 2024-11-29 | 6e+22 | over the internet |
| Covenant-72B | 2026-03-09 | 475000000000000018874368.000 | over the internet |

### `compute_ceilings.csv`

| layer | flop_6mo_median | dense_chinchilla_params_median |
|---|---|---|
| One 100 MW site | 627999999999999935776817152.000 | 2290000000000.000 |
| One 1 GW site | 6279999999999999632646078464.000 | 7230000000000.000 |
| 10 GW across sites | 63199999999999999300457201664.000 | 22900000000000.000 |
| All US AI compute | 160999999999999993068325437440.000 | 36600000000000.000 |
| All world AI compute | 214000000000000014388408877056.000 | 42300000000000.000 |
| 100T dense model needs | 1199999999999999967566554464256.000 | 1e+14 |

## Notes and caveats

# Caveats: cross-site training and compute ceilings

- **Topology is what developers said, not what was measured.** "Across data centers" marks a run only when
  the developer says so: Google for Gemini 1.0 Ultra, OpenAI for GPT-4.5 ("multi-cluster training", in its
  pretraining interview). GPT-4.5's clusters may all sit on one campus (Epoch lists Microsoft Goodyear, AZ).
  Runs whose setup was never disclosed (GPT-5, Claude models, Anthropic's Model 7, OpenAI's GPT-Ada) are
  left out, so undisclosed cross-site runs could exist.
- **Gemini 1.5 and Gemini 2.5 were also trained across data centers or buildings**, but Epoch has no compute
  estimate for them, so they are not plotted. They are unlikely to be far above GPT-4.5.
- **Training compute is mostly Epoch AI's estimate**, often from hardware counts and assumed run length and
  utilization, and uncertain by about 2-3x for closed models. Covenant-72B is computed as 6 x 72B params x 1.1T tokens.
- **NVIDIA's two-site test** (3,072 GPUs, two sites ~1,000 km apart, 96% of single-site throughput) was a
  throughput demonstration, not a full training run, so it is not plotted.
- **The ceiling lines are estimates**, not observations: the installed world AI stock in Jan 2027 (~40M H100e,
  90% range ~25-60M) triangulated from Epoch chip sales, IEA electricity and Nvidia revenue (routes agree within
  1.7x), US share 70-80%, realized throughput 10-28% of dense FP8 peak (known single-site runs realize ~20%),
  6-month runs. Lines are medians; the 90% range on each is roughly +-40% in FLOP.
- **Ceilings assume Chinchilla-optimal dense training** (C = 120 N^2). Mixture-of-experts models can have 10-30x
  more total parameters for the same compute, so a "10T" model is not on this ladder unless 10T is active.
- **Using all US or world compute for one run is hypothetical.** It ignores inference demand, ownership across
  rival firms, and the efficiency loss of heterogeneous, far-flung hardware.
- **The ~2,000x gap** compares the largest known single-site run (GPT-6 Astra, 9.4e26) with the largest finished
  internet run (Covenant-72B, ~4.8e23). Nous Research's Consilience 40B targeted 20T tokens (~4.8e24); I could
  not confirm it finished.

## Projection to 2031 (compute-ceiling chart)

- **Growth is assumed, not measured.** The world AI stock grows at a constant 1.5-2.6x a year per draw (median
  ~2.0x). It grew ~2.4x in 2026; power, capital and chip supply could slow it, and a sharp slowdown would push
  the 100T crossing past 2031 (the 5th-percentile path never reaches 100T for the US).
- **Fixed-power sites improve only with chips**: H100e per MW grows 1.15-1.45x a year from ~1,200 (Epoch's planned
  sites imply ~1.35x). H100e counts dense 8-bit operations, so gains from FP4 training would be extra.
- **"Largest single site" is Epoch's tracked or planned site** (using Epoch's own H100e projections), which reaches only
  2-3 years ahead; later years likely understate it. PORTS-Pike's 8 GW end state is after 2031.
- **Medians, not the envelope.** The 90% bands on US and world compute are wide (world in 2031: ~105-500T).
- **Hypothetical use of all compute**, and Chinchilla-dense parameters, as in the 2027 ceilings above. Pre-estimate
  (world crossing 100T around mid-2029, ~170T by 2031) was written before computing; the result is October 2029 and
  ~160T in Jan 2031.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `ceiling.py`

```python
"""Chinchilla ceiling of all-US and all-world AI compute (as of January 2027).

Question: if every AI accelerator in the US (or the world) trained one dense,
Chinchilla-optimal model, how many parameters could it have?

Model
-----
Training compute C = 6 N D (FLOP), Chinchilla-optimal D = 20 N tokens, so
C = 120 N^2 and N = sqrt(C / 120). 10x parameters costs 100x compute.
C = (installed H100e) x (realized training FLOP/s per H100e) x (run seconds).
N is dense-equivalent: for a mixture-of-experts model it is the ACTIVE parameter
count; total parameters can be 10-30x larger at the same compute.

Installed world stock, three routes (H100e = chips x dense 8-bit peak / H100's):
  A. Chip sales: Epoch AI chip-sales timelines (ai_chip_sales_timelines_by_chip.csv,
     updated 2026-11-24), all chips shipped through Sep 2026 (3-month deploy lag to
     Jan 2027), summed with Epoch's 5th/95th percentile bands.
  B. Power: IEA data-centre electricity (415 TWh 2024, 15% of it AI servers; AI-focused
     use +50% in 2025) grown to a late-2026 run rate, converted to IT capacity (PUE,
     load factor) and to H100e using the site-level ratio in Epoch's data_centers.csv.
  C. Revenue: Nvidia data-centre revenue FY2023-Q3 FY2027 (company releases), compute
     share, $ per H100e, and Nvidia's share of H100e (Epoch designer split).
     Partly shares inputs with A (Epoch's chip model uses Nvidia revenue).
US share: Epoch chip-imports explorer, 72% of H100e arriving 2022-Jun 2026, 78% of
H1 2026 arrivals.

Realized FLOP/s per H100e: from Epoch's model database, Grok 3 (2.3e26 FLOP, 80k H100,
2160 h) and GPT-6 Astra (9.4e26, 100k GB200 = ~253k H100e, assumed 80-120 days) give
3.7-4.6e14, i.e. ~20% of dense FP8 peak. A country- or world-spanning run is a
heterogeneous multi-site run, so the range is widened downward.

Data: Chinchilla tokens vs Epoch's effective stock of public human text (300T tokens,
90% CI 100T-1000T), allowing up to 4 epochs of repetition (Muennighoff et al. 2023).
"""
import json
import math
import random

random.seed(20270102)
SEC_DAY = 86400
H100_FP8 = 1.979e15  # dense 8-bit OP/s, Epoch's H100e yardstick


def lognorm(lo, hi):
    """Sample from a lognormal whose 5th/95th percentiles are lo/hi."""
    mu = (math.log(lo) + math.log(hi)) / 2
    sd = (math.log(hi) - math.log(lo)) / (2 * 1.645)
    return math.exp(random.gauss(mu, sd))


def pct(xs, p):
    xs = sorted(xs)
    return xs[int(p * (len(xs) - 1))]


# ---- Route A: chip sales ---------------------------------------------------
import csv
rows = list(csv.DictReader(open(__file__.rsplit("/", 1)[0] + "/ai_chip_sales_timelines_by_chip.csv")))
med = lo = hi = 0.0
for r in rows:
    if r["Start date"] < "2026-10-01":
        med += float(r["Compute estimate in H100e (median)"] or 0)
        lo += float(r["H100e (5th percentile)"] or 0)
        hi += float(r["H100e (95th percentile)"] or 0)
# Summing percentiles overstates the spread (errors partly independent), which is
# conservative. No retirements: 2022 shipments are <1% of the total.
route_A = (lo, med, hi)

# ---- Route B: power --------------------------------------------------------
def route_B():
    ai_2024_twh = 415 * lognorm(0.11, 0.20)           # IEA: 15% of DC use was AI servers
    g25 = 1.5                                          # IEA: AI-focused use +50% in 2025
    g26 = lognorm(1.4, 1.9)
    avg_2026_gw = ai_2024_twh * g25 * g26 / 8.766      # TWh/yr -> GW average
    run_rate = avg_2026_gw * math.sqrt(g26)            # end-of-year vs year average
    pue = random.uniform(1.15, 1.40)
    load = random.uniform(0.55, 0.85)                  # avg draw / IT capacity
    it_gw = run_rate / pue / load
    h_per_mw = lognorm(850, 1350)                      # Epoch sites: 1,086 H100e/MW
    return it_gw * 1000 * h_per_mw


# ---- Route C: revenue ------------------------------------------------------
def route_C():
    dc_rev = 15.0 + 47.5 + 115.2 + 193.7 + (72 + 88.9 + 107.6)  # $B, FY23..Q3 FY27
    compute_share = random.uniform(0.78, 0.88)         # rest is networking
    usd_per_h100e = lognorm(13e3, 24e3)                # blended Hopper->Blackwell->Rubin
    nv_share = random.uniform(0.60, 0.70)              # Epoch designer split 2024-26
    return dc_rev * 1e9 * compute_share / usd_per_h100e / nv_share


N_SIM = 20000
B = [route_B() for _ in range(N_SIM)]
C_ = [route_C() for _ in range(N_SIM)]
summ = lambda xs: (pct(xs, .05), pct(xs, .5), pct(xs, .95))
routes = {"A_chip_sales": route_A, "B_power": summ(B), "C_revenue": summ(C_)}

# ---- Combined ceiling ------------------------------------------------------
def world_stock():
    # Draw a route at random (equal weight): keeps the routes' disagreement in the range
    k = random.random()
    if k < 1 / 3:
        return lognorm(route_A[0], route_A[2])
    if k < 2 / 3:
        return route_B()
    return route_C()


def flops_per_h100e():
    # Observed ~20% of FP8 peak on single sites; multi-site heterogeneous run worse
    return H100_FP8 * random.uniform(0.10, 0.28)


def n_opt(c):
    return math.sqrt(c / 120)


if __name__ == "__main__":
    out = {"routes_H100e_5_50_95": routes}
    scen = {}
    for label, days in [("6mo", 182), ("1yr", 365)]:
        W, U = [], []
        for _ in range(N_SIM):
            w = world_stock()
            us = w * random.uniform(0.70, 0.80)
            f = flops_per_h100e() * days * SEC_DAY
            W.append(n_opt(w * f))
            U.append(n_opt(us * f))
        scen[f"world_{label}_params"] = summ(W)
        scen[f"us_{label}_params"] = summ(U)

    # Single sites, same per-H100e throughput, 6-month run, current H100e/MW
    for mw in [100, 1000, 10000]:
        N = []
        for _ in range(N_SIM):
            h = mw * lognorm(850, 1350)
            N.append(n_opt(h * flops_per_h100e() * 182 * SEC_DAY))
        scen[f"site_{mw}MW_6mo_params"] = summ(N)

    # Compute needed for the user's rungs
    for n in [10e12, 100e12, 1000e12]:
        scen[f"flop_for_{int(n/1e12)}T"] = 120 * n * n

    # Data ceiling
    D = []
    for _ in range(N_SIM):
        stock = lognorm(100e12, 1000e12)
        epochs = random.uniform(1, 4)
        D.append(stock * epochs / 20)
    scen["data_limited_params"] = summ(D)
    scen["tokens_needed_world_6mo_median"] = 20 * scen["world_6mo_params"][1]

    # Anchors for checking against known runs
    scen["check_grok3_flops_per_h100e"] = 2.3e26 / (80e3 * 2160 * 3600)
    scen["check_astra_flops_per_h100e_100d"] = 9.4e26 / (100e3 * 2.53 * 100 * SEC_DAY)
    scen["check_astra_chinchilla_dense_params"] = n_opt(9.4e26)

    out["scenarios"] = scen
    print(json.dumps(out, indent=1, default=lambda x: x))
    json.dump(out, open(__file__.rsplit("/", 1)[0] + "/results.json", "w"), indent=1)
```

### `topology_chart.py`

```python
"""Where known training runs were trained, against the compute ceilings of each hardware layer.

Data
----
Training compute (FLOP) and dates are Epoch AI's estimates (all_ai_models.csv, downloaded
2027-01-02), except Covenant-72B, computed as 6 x 72B params x 1.1T tokens (arXiv 2603.08163).
Topology (where a run was trained) comes from the developers' own statements:
- Across data centers / clusters (red): Gemini 1.0 Ultra ("TPUv4 SuperPods ... across multiple
  datacenters", Gemini report 2023); GPT-4.5 ("multi-cluster training", OpenAI's Pretraining
  GPT-4.5 interview, per Epoch's notes). Gemini 1.5 and Gemini 2.5 were also trained across
  data centers or buildings, but Epoch has no compute estimate for them, so they are not plotted.
- One site (gray): runs whose developer or Epoch names a single cluster (Colossus 1/2, Abilene,
  Meta's 16k-H100 cluster, DeepSeek's 2,048 H800s, Nvidia's 6,144 H100s).
- Over the internet (navy): OpenDiLoCo 1.1B, INTELLECT-1 (Prime Intellect), Covenant-72B.
Runs with no disclosed topology (GPT-5, Claude, Model 7, GPT-Ada) are left out.

Ceiling lines: compute of the largest Chinchilla-optimal 6-month run each hardware layer could
host in January 2027, C = 120 N^2 at the median N from ceiling.py (results.json). 100T dense is
C = 120 x (1e14)^2.
"""
import json
import subprocess
import sys
from datetime import date
from pathlib import Path

import matplotlib.dates as mdates
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
OUT = NOTES / "Unwatermarked graphs" / "training_topology.png"
OUT_WM = NOTES / "training_topology_wm.png"

RUNS = [  # name, date, FLOP, topology, label offset (points)
    ("Gemini 1.0 Ultra", date(2023, 12, 6), 5.0e25, "multi", (9, -4)),
    ("GPT-4.5", date(2025, 2, 27), 2.5e26, "multi", (-8, 8)),
    ("Llama 3.1 405B", date(2024, 7, 23), 3.8e25, "single", (8, -3)),
    ("Nemotron-4 340B", date(2024, 6, 14), 1.8e25, "single", (-8, -13)),
    ("DeepSeek-V3", date(2024, 12, 24), 3.3e24, "single", (8, -3)),
    ("Grok 3", date(2025, 2, 17), 2.3e26, "single", (6, -14)),
    ("Grok 4", date(2025, 7, 9), 3.0e26, "single", (8, -3)),
    ("GPT-6 Astra", date(2026, 9, 3), 9.4e26, "single", (-9, 0)),
    ("Grok 5", date(2026, 12, 31), 1.4e26, "single", (-9, 0)),
    ("OpenDiLoCo 1.1B", date(2024, 7, 10), 6.1e20, "internet", (8, -3)),
    ("INTELLECT-1", date(2024, 11, 29), 6.0e22, "internet", (8, -3)),
    ("Covenant-72B", date(2026, 3, 9), 6 * 72e9 * 1.1e12, "internet", (8, -3)),
]

res = json.load(open(HERE / "results.json"))["scenarios"]
ceil = lambda key: 120 * res[key][1] ** 2
LINES = [
    ("One 100 MW site", ceil("site_100MW_6mo_params")),
    ("One 1 GW site", ceil("site_1000MW_6mo_params")),
    ("10 GW across sites", ceil("site_10000MW_6mo_params")),
    ("All US AI compute", ceil("us_6mo_params")),
    ("All world AI compute", ceil("world_6mo_params")),
    ("100T dense model needs", 120 * 1e28),
]

# Small result tables for the methods page
import csv  # noqa: E402
with open(HERE / "training_runs.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["model", "date", "training_flop", "trained"])
    names = {"multi": "across data centers or clusters", "single": "one site", "internet": "over the internet"}
    for name, d, c, topo, _ in RUNS:
        w.writerow([name, d.isoformat(), f"{c:.3g}", names[topo]])
with open(HERE / "compute_ceilings.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["layer", "flop_6mo_median", "dense_chinchilla_params_median"])
    for lab, c in LINES:
        w.writerow([lab, f"{c:.3g}", f"{(c / 120) ** 0.5:.3g}"])

pal = pb.apply()
fig, ax = plt.subplots(figsize=(11, 7.2), dpi=200)
fig.subplots_adjust(left=0.085, right=0.79, top=0.80, bottom=0.12)
ax.set_yscale("log")
ax.set_ylim(1e20, 4e30)
x0, x1 = date(2023, 7, 1), date(2027, 4, 1)
ax.set_xlim(x0, x1)
ax.xaxis.set_major_locator(mdates.YearLocator())
ax.xaxis.set_major_formatter(mdates.DateFormatter("%Y"))
ax.grid(axis="y", color=pal["GRID"], lw=0.6)
ax.grid(axis="x", visible=False)
for s in ax.spines.values():
    s.set_visible(False)
ax.tick_params(length=0, colors=pal["INK2"], labelsize=10)
ax.set_ylabel("Training compute (FLOP, log scale)", color=pal["INK2"], fontsize=10.5)
ax.set_yticks([10.0 ** k for k in range(20, 32, 2)])

# Ceiling lines, labeled in the right margin
for i, (lab, c) in enumerate(LINES):
    last = i == len(LINES) - 1
    ax.axhline(c, color=pal["INK2"] if not last else pal["INK"], lw=0.8,
               ls=(0, (4, 3)) if not last else "-", zorder=1)
    nudge = {"All US AI compute": -2, "All world AI compute": 8, "10 GW across sites": -3}.get(lab, 0)
    ax.annotate(f"{lab}", xy=(1.0, c), xycoords=("axes fraction", "data"), xytext=(8, nudge),
                textcoords="offset points", va="center", fontsize=9.5,
                color=pal["INK"], fontweight=700 if last else 400)
ax.annotate("Largest 6-month Chinchilla run\neach layer could host (Jan 2027)",
            xy=(1.0, 1.9e30), xycoords=("axes fraction", "data"), xytext=(8, 0),
            textcoords="offset points", va="bottom", fontsize=8.5, color=pal["MUTED"])

# Bands for the two gaps
color = {"single": pal["MUTE"], "multi": pal["RED"], "internet": pal["NAVY"]}
size = {"single": 46, "multi": 70, "internet": 60}
for name, d, c, topo, off in RUNS:
    ax.scatter(d, c, s=size[topo], color=color[topo], zorder=3, edgecolor="white", lw=0.6)
    ax.annotate(name, (d, c), xytext=off, textcoords="offset points", fontsize=9,
                ha="left" if off[0] > 0 else "right", va="center", color=pal["INK"],
                fontweight=700 if topo != "single" else 400, zorder=4)

# Gap arrow: frontier vs internet-decentralized
ax.annotate("", xy=(date(2026, 3, 9), 9.4e26), xytext=(date(2026, 3, 9), 7.5e23),
            arrowprops=dict(arrowstyle="<->", color=pal["INK2"], lw=0.9))
ax.text(date(2026, 3, 25), 2e25, "~2,000x", fontsize=10, fontweight=700, color=pal["INK"],
        va="center")

# Legend as direct text keys
keys = [("Trained across data centers or clusters", "multi"),
        ("Trained at one site", "single"),
        ("Trained over the internet (decentralized)", "internet")]
for i, (lab, topo) in enumerate(keys):
    y = 0.16 - i * 0.05
    ax.scatter([0.55], [y], transform=ax.transAxes, s=size[topo], color=color[topo],
               edgecolor="white", lw=0.6, clip_on=False, zorder=5)
    ax.text(0.57, y, lab, transform=ax.transAxes, va="center", fontsize=9.5, color=pal["INK"])

fig.text(0.085, 0.935, "No known run has trained across sites at the scale that needs it",
         fontsize=17, fontweight=700, color=pal["INK"])
fig.text(0.085, 0.845,
         "Known training runs by where they were trained. Only Google (Gemini) and OpenAI (GPT-4.5)\n"
         "say they trained across data centers, both below one 100 MW site's reach. Internet-\n"
         "decentralized runs sit ~2,000x below the frontier.",
         fontsize=10.5, color=pal["INK2"], va="bottom", linespacing=1.35)
fig.text(0.085, 0.035,
         "Sources: Epoch AI models database (training compute estimates; GPT-4.5 multi-cluster per OpenAI interview), "
         "Gemini 1.0 report, Covenant-72B (arXiv 2603.08163).\n"
         "Ceilings: own estimate from Epoch chip sales, IEA and Nvidia revenue, at ~20% of FP8 peak; C = 120 N\u00b2. "
         "Runs with undisclosed topology (GPT-5, Claude, GPT-Ada) omitted.",
         fontsize=7.8, color=pal["MUTED"], linespacing=1.4)

fig.savefig(OUT, facecolor=pal["SURFACE"])
print("wrote", OUT)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(OUT),
                str(OUT_WM)], check=True)
```
