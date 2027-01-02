# Even all the world's AI chips can't train a 100T dense model until about 2030

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-02.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/compute-ceiling/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `ceiling_projection.py`

```text
Projection, 2027-2031: the largest 6-month Chinchilla run each hardware layer could host.

Extends ceiling.py (which gives the January 2027 ceilings) forward in time. For each date t
and layer, C(t) = H100e(t) x realized FLOP/s per H100e x 182 days, and the dense Chinchilla-
optimal size is N = sqrt(C / 120) (C = 6 N D with D = 20 N tokens).

Layers
------
- All world: installed stock in Jan 2027 drawn from ceiling.py's three routes (chip sales, power,
  revenue), then grown at a constant rate g per draw, g lognormal with 90% range 1.5x-2.6x a
  year (median ~2.0x). Recent history is faster (the stock grew ~2.4x in 2026, Epoch chip sales);
  the range allows for power and capex limits slowing it. Stock growth already includes better
  chips, since H100e counts 8-bit operations, not units.
- All US: 70-80% of the world stock (Epoch chip imports: 72% of 2022-Jun 2026 arrivals, 78% of
  H1 2026).
- Sites of fixed power (100 MW, 1 GW, 10 GW across sites): power is fixed, so only chip
  efficiency grows. H100e per MW of IT power for a site built at t: 1,200 in Jan 2027 (Epoch:
  Colossus 2 at 1,184-1,195), growing e a year, e with 90% range 1.15x-1.45x. Epoch's planned
  sites imply ~1.35x (Fairwater Wisconsin 2,098/MW in 2028, PORTS-Pike 5,443/MW end 2031).
- Largest planned single site: Epoch's data_center_timelines.csv, taking at each date the site
  with the most H100-equivalents operational or planned by then, using Epoch's own H100e
  projection. Epoch covers sites to roughly 2-3 years ahead, so later years understate it.

Realized throughput: 10-28% of dense FP8 peak per H100e (single-site frontier runs realize
~20%; see ceiling.py). Draws are joint across layers so the bands are internally consistent.
Reference lines: 100T dense parameters; the data limit (Epoch's public human text stock, 300T
tokens, 90% CI 100T-1000T, with 1-4 epochs of repetition, at 20 tokens per parameter).
```

### `ceiling_projection_chart.py`

```text
Chart: the largest 6-month Chinchilla-optimal model each hardware layer could train, 2027-2031.

Reads projection.json, written by ceiling_projection.py (see its docstring for the method), and
plots the median with a 90% band for all-world and all-US compute, the medians for sites of fixed
power (100 MW, 1 GW, 10 GW across sites), and the largest single site Epoch AI tracks as
operational or planned at each date. Reference lines: 100T dense parameters, and the median
point where Chinchilla training would exhaust the public text stock. GPT-6 Astra (9.4e26 FLOP,
Epoch) is shown as its dense Chinchilla equivalent, sqrt(C / 120) = 2.8T.
```

## Results

### `projection.csv`

| date | world_p5 | world_p50 | world_p95 | us_p5 | us_p50 | us_p95 | site_100MW_p5 | site_100MW_p50 | site_100MW_p95 | site_1GW_p5 | site_1GW_p50 | site_1GW_p95 | site_10GW_p5 | site_10GW_p50 | site_10GW_p95 | largest_site | largest_site_params |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2027-01-01 | 28300000000000.000 | 42200000000000.000 | 57200000000000.000 | 24400000000000.000 | 36500000000000.000 | 49500000000000.000 | 1820000000000.000 | 2420000000000.000 | 2940000000000.000 | 5760000000000.000 | 7650000000000.000 | 9310000000000.000 | 18200000000000.000 | 24200000000000.000 | 29400000000000.000 | Colossus 2 | 8530000000000.000 |
| 2027-04-01 | 30800000000000.000 | 45800000000000.000 | 62300000000000.000 | 26500000000000.000 | 39600000000000.000 | 54000000000000.000 | 1880000000000.000 | 2500000000000.000 | 3040000000000.000 | 5960000000000.000 | 7900000000000.000 | 9610000000000.000 | 18800000000000.000 | 25000000000000.000 | 30400000000000.000 | Colossus 2 | 10200000000000.000 |
| 2027-07-01 | 33300000000000.000 | 49800000000000.000 | 68400000000000.000 | 28800000000000.000 | 43100000000000.000 | 59300000000000.000 | 1940000000000.000 | 2570000000000.000 | 3140000000000.000 | 6140000000000.000 | 8140000000000.000 | 9940000000000.000 | 19400000000000.000 | 25700000000000.000 | 31400000000000.000 | Colossus 2 | 10200000000000.000 |
| 2027-10-01 | 36000000000000.000 | 54200000000000.000 | 75400000000000.000 | 31100000000000.000 | 46900000000000.000 | 65500000000000.000 | 2e+12 | 2650000000000.000 | 3260000000000.000 | 6320000000000.000 | 8400000000000.000 | 10300000000000.000 | 2e+13 | 26500000000000.000 | 32600000000000.000 | Goodnight | 11400000000000.000 |
| 2028-01-01 | 38900000000000.000 | 58900000000000.000 | 83200000000000.000 | 33600000000000.000 | 50900000000000.000 | 72300000000000.000 | 2060000000000.000 | 2740000000000.000 | 3380000000000.000 | 6510000000000.000 | 8670000000000.000 | 10700000000000.000 | 20600000000000.000 | 27400000000000.000 | 33800000000000.000 | Goodnight | 11400000000000.000 |
| 2028-04-01 | 42000000000000.000 | 64000000000000.000 | 92000000000000.000 | 36200000000000.000 | 55400000000000.000 | 8e+13 | 2120000000000.000 | 2830000000000.000 | 3510000000000.000 | 6700000000000.000 | 8950000000000.000 | 11100000000000.000 | 21200000000000.000 | 28300000000000.000 | 35100000000000.000 | Goodnight | 11400000000000.000 |
| 2028-07-01 | 45000000000000.000 | 69400000000000.000 | 102000000000000.000 | 39000000000000.000 | 60200000000000.000 | 88600000000000.000 | 2180000000000.000 | 2920000000000.000 | 3650000000000.000 | 6890000000000.000 | 9230000000000.000 | 11600000000000.000 | 21800000000000.000 | 29200000000000.000 | 36500000000000.000 | OpenAI Stargate Shackelford | 12900000000000.000 |
| 2028-10-01 | 48200000000000.000 | 75500000000000.000 | 114000000000000.000 | 41700000000000.000 | 65400000000000.000 | 98500000000000.000 | 2240000000000.000 | 3010000000000.000 | 3800000000000.000 | 7070000000000.000 | 9530000000000.000 | 12000000000000.000 | 22400000000000.000 | 30100000000000.000 | 38000000000000.000 | OpenAI Stargate Shackelford | 12900000000000.000 |
| 2029-01-01 | 51600000000000.000 | 81900000000000.000 | 127000000000000.000 | 44600000000000.000 | 71000000000000.000 | 110000000000000.000 | 2300000000000.000 | 3110000000000.000 | 3950000000000.000 | 7270000000000.000 | 9830000000000.000 | 12500000000000.000 | 23000000000000.000 | 31100000000000.000 | 39500000000000.000 | OpenAI Stargate Shackelford | 16200000000000.000 |
| 2029-04-01 | 55100000000000.000 | 89000000000000.000 | 141000000000000.000 | 47500000000000.000 | 77100000000000.000 | 123000000000000.000 | 2360000000000.000 | 3210000000000.000 | 4110000000000.000 | 7460000000000.000 | 10100000000000.000 | 13000000000000.000 | 23600000000000.000 | 32100000000000.000 | 41100000000000.000 | OpenAI Stargate Shackelford | 16200000000000.000 |
| 2029-07-01 | 58700000000000.000 | 96800000000000.000 | 158000000000000.000 | 50700000000000.000 | 83800000000000.000 | 137000000000000.000 | 2420000000000.000 | 3310000000000.000 | 4280000000000.000 | 7650000000000.000 | 10500000000000.000 | 13500000000000.000 | 24200000000000.000 | 33100000000000.000 | 42800000000000.000 | OpenAI Stargate Shackelford | 16200000000000.000 |
| 2029-10-01 | 62700000000000.000 | 105000000000000.000 | 176000000000000.000 | 54100000000000.000 | 91200000000000.000 | 153000000000000.000 | 2480000000000.000 | 3410000000000.000 | 4460000000000.000 | 7840000000000.000 | 10800000000000.000 | 14100000000000.000 | 24800000000000.000 | 34100000000000.000 | 44600000000000.000 | OpenAI Stargate Shackelford | 16200000000000.000 |
| 2030-01-01 | 66600000000000.000 | 115000000000000.000 | 197000000000000.000 | 57500000000000.000 | 99200000000000.000 | 172000000000000.000 | 2540000000000.000 | 3520000000000.000 | 4660000000000.000 | 8020000000000.000 | 11100000000000.000 | 14700000000000.000 | 25400000000000.000 | 35200000000000.000 | 46600000000000.000 | PORTS-Pike Technology Campus | 20800000000000.000 |
| 2030-04-01 | 70700000000000.000 | 125000000000000.000 | 220000000000000.000 | 61100000000000.000 | 108000000000000.000 | 192000000000000.000 | 2590000000000.000 | 3630000000000.000 | 4860000000000.000 | 8200000000000.000 | 11500000000000.000 | 15400000000000.000 | 25900000000000.000 | 36300000000000.000 | 48600000000000.000 | PORTS-Pike Technology Campus | 20800000000000.000 |
| 2030-07-01 | 75100000000000.000 | 135000000000000.000 | 247000000000000.000 | 64700000000000.000 | 118000000000000.000 | 215000000000000.000 | 2660000000000.000 | 3740000000000.000 | 5070000000000.000 | 8400000000000.000 | 11800000000000.000 | 16000000000000.000 | 26600000000000.000 | 37400000000000.000 | 50700000000000.000 | PORTS-Pike Technology Campus | 20800000000000.000 |
| 2030-10-01 | 79600000000000.000 | 148000000000000.000 | 276000000000000.000 | 68900000000000.000 | 128000000000000.000 | 241000000000000.000 | 2720000000000.000 | 3860000000000.000 | 5280000000000.000 | 8600000000000.000 | 12200000000000.000 | 16700000000000.000 | 27200000000000.000 | 38600000000000.000 | 52800000000000.000 | PORTS-Pike Technology Campus | 20800000000000.000 |
| 2031-01-01 | 84500000000000.000 | 161000000000000.000 | 311000000000000.000 | 73000000000000.000 | 139000000000000.000 | 270000000000000.000 | 2790000000000.000 | 3980000000000.000 | 5510000000000.000 | 8820000000000.000 | 12600000000000.000 | 17400000000000.000 | 27900000000000.000 | 39800000000000.000 | 55100000000000.000 | PORTS-Pike Technology Campus | 30700000000000.000 |
| 2031-04-01 | 89300000000000.000 | 175000000000000.000 | 348000000000000.000 | 77100000000000.000 | 151000000000000.000 | 302000000000000.000 | 2860000000000.000 | 4100000000000.000 | 5750000000000.000 | 9040000000000.000 | 13000000000000.000 | 18200000000000.000 | 28600000000000.000 | 41000000000000.000 | 57500000000000.000 | PORTS-Pike Technology Campus | 30700000000000.000 |
| 2031-07-01 | 94800000000000.000 | 190000000000000.000 | 391000000000000.000 | 81500000000000.000 | 165000000000000.000 | 340000000000000.000 | 2920000000000.000 | 4240000000000.000 | 6010000000000.000 | 9240000000000.000 | 13400000000000.000 | 19000000000000.000 | 29200000000000.000 | 42400000000000.000 | 60100000000000.000 | PORTS-Pike Technology Campus | 30700000000000.000 |
| 2031-10-01 | 1e+14 | 207000000000000.000 | 439000000000000.000 | 86300000000000.000 | 179000000000000.000 | 382000000000000.000 | 2990000000000.000 | 4380000000000.000 | 6280000000000.000 | 9450000000000.000 | 13800000000000.000 | 19900000000000.000 | 29900000000000.000 | 43800000000000.000 | 62800000000000.000 | PORTS-Pike Technology Campus | 30700000000000.000 |
| 2032-01-01 | 105000000000000.000 | 226000000000000.000 | 496000000000000.000 | 91200000000000.000 | 196000000000000.000 | 429000000000000.000 | 3060000000000.000 | 4520000000000.000 | 6560000000000.000 | 9660000000000.000 | 14300000000000.000 | 20800000000000.000 | 30600000000000.000 | 45200000000000.000 | 65600000000000.000 | PORTS-Pike Technology Campus | 40600000000000.000 |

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

### `ceiling_projection.py`

```python
"""Projection, 2027-2031: the largest 6-month Chinchilla run each hardware layer could host.

Extends ceiling.py (which gives the January 2027 ceilings) forward in time. For each date t
and layer, C(t) = H100e(t) x realized FLOP/s per H100e x 182 days, and the dense Chinchilla-
optimal size is N = sqrt(C / 120) (C = 6 N D with D = 20 N tokens).

Layers
------
- All world: installed stock in Jan 2027 drawn from ceiling.py's three routes (chip sales, power,
  revenue), then grown at a constant rate g per draw, g lognormal with 90% range 1.5x-2.6x a
  year (median ~2.0x). Recent history is faster (the stock grew ~2.4x in 2026, Epoch chip sales);
  the range allows for power and capex limits slowing it. Stock growth already includes better
  chips, since H100e counts 8-bit operations, not units.
- All US: 70-80% of the world stock (Epoch chip imports: 72% of 2022-Jun 2026 arrivals, 78% of
  H1 2026).
- Sites of fixed power (100 MW, 1 GW, 10 GW across sites): power is fixed, so only chip
  efficiency grows. H100e per MW of IT power for a site built at t: 1,200 in Jan 2027 (Epoch:
  Colossus 2 at 1,184-1,195), growing e a year, e with 90% range 1.15x-1.45x. Epoch's planned
  sites imply ~1.35x (Fairwater Wisconsin 2,098/MW in 2028, PORTS-Pike 5,443/MW end 2031).
- Largest planned single site: Epoch's data_center_timelines.csv, taking at each date the site
  with the most H100-equivalents operational or planned by then, using Epoch's own H100e
  projection. Epoch covers sites to roughly 2-3 years ahead, so later years understate it.

Realized throughput: 10-28% of dense FP8 peak per H100e (single-site frontier runs realize
~20%; see ceiling.py). Draws are joint across layers so the bands are internally consistent.
Reference lines: 100T dense parameters; the data limit (Epoch's public human text stock, 300T
tokens, 90% CI 100T-1000T, with 1-4 epochs of repetition, at 20 tokens per parameter).
"""
import csv
import json
import math
import random
from datetime import date
from pathlib import Path
import sys

sys.path.insert(0, str(Path(__file__).parent))
import ceiling as base  # January 2027 routes and samplers

HERE = Path(__file__).parent
random.seed(20270102)
N_SIM = 8000
T0 = date(2027, 1, 1)
DATES = [date(y, m, 1) for y in range(2027, 2032) for m in (1, 4, 7, 10)] + [date(2032, 1, 1)]
SEC = 182 * 86400


def years(d):
    return (d - T0).days / 365.25


def n_opt(c):
    return math.sqrt(c / 120)


layers = ["world", "us", "site_100MW", "site_1GW", "site_10GW"]
draws = {k: [[] for _ in DATES] for k in layers}
for _ in range(N_SIM):
    w0 = base.world_stock()
    g = base.lognorm(1.5, 2.6)
    us_share = random.uniform(0.70, 0.80)
    f = base.flops_per_h100e() * SEC
    eff0, e = 1200 * base.lognorm(0.85, 1.15), base.lognorm(1.15, 1.45)
    for i, d in enumerate(DATES):
        t = years(d)
        w = w0 * g ** t
        per_mw = eff0 * e ** t
        draws["world"][i].append(n_opt(w * f))
        draws["us"][i].append(n_opt(w * us_share * f))
        for k, mw in [("site_100MW", 100), ("site_1GW", 1000), ("site_10GW", 10000)]:
            draws[k][i].append(n_opt(mw * per_mw * f))

bands = {k: [[base.pct(v, q) for q in (0.05, 0.5, 0.95)] for v in draws[k]] for k in layers}

# Largest planned single site (Epoch timelines), median throughput
f_med = base.H100_FP8 * 0.19 * SEC
ts = {}
for r in csv.DictReader(open(HERE / "data_center_timelines.csv")):
    try:
        ts.setdefault(r["Data center"], []).append((r["Date"], float(r["H100 equivalents"] or 0),
                                                    float(r["IT power (MW)"] or 0)))
    except ValueError:
        pass
largest = []
for d in DATES:
    best = (0, "", 0)
    for k, v in ts.items():
        now = [x for x in sorted(v) if x[0] <= d.isoformat()]
        if now and now[-1][1] > best[0]:
            best = (now[-1][1], k, now[-1][2])
    largest.append({"date": d.isoformat(), "site": best[1], "h100e": best[0], "mw": best[2],
                    "params": n_opt(best[0] * f_med)})

# Data limit (same draws as ceiling.py)
data_lim = sorted(base.lognorm(100e12, 1000e12) * random.uniform(1, 4) / 20 for _ in range(N_SIM))
data_band = [base.pct(data_lim, q) for q in (0.05, 0.5, 0.95)]


def first_cross(k, q, target=1e14):
    for d, b in zip(DATES, bands[k]):
        if b[q] >= target:
            return d.isoformat()
    return "after 2031"


summary = {
    "dates": [d.isoformat() for d in DATES],
    "bands_params_5_50_95": bands,
    "largest_planned_site": largest,
    "data_limit_params_5_50_95": data_band,
    "crosses_100T": {k: {"median": first_cross(k, 1), "optimistic_95th": first_cross(k, 2),
                         "pessimistic_5th": first_cross(k, 0)} for k in layers},
}
json.dump(summary, open(HERE / "projection.json", "w"), indent=1)
with open(HERE / "projection.csv", "w", newline="") as fh:
    wr = csv.writer(fh)
    wr.writerow(["date"] + [f"{k}_{q}" for k in layers for q in ("p5", "p50", "p95")]
                + ["largest_site", "largest_site_params"])
    for i, d in enumerate(DATES):
        wr.writerow([d.isoformat()] + [f"{x:.3g}" for k in layers for x in bands[k][i]]
                    + [largest[i]["site"], f"{largest[i]['params']:.3g}"])

if __name__ == "__main__":
    for k in layers:
        a, b = bands[k][0], bands[k][-1]
        print(f"{k:11s} 2027: {a[1]/1e12:5.1f}T  2032-01: {b[1]/1e12:6.1f}T ({b[0]/1e12:.0f}-{b[2]/1e12:.0f})  "
              f"100T median {summary['crosses_100T'][k]['median']}, range "
              f"{summary['crosses_100T'][k]['optimistic_95th']} to {summary['crosses_100T'][k]['pessimistic_5th']}")
    for x in largest[::4] + [largest[-1]]:
        print("largest", x["date"], x["site"], f"{x['mw']:.0f} MW {x['h100e']/1e6:.1f}M H100e -> {x['params']/1e12:.1f}T")
    print("data limit", [f"{x/1e12:.0f}T" for x in data_band])
```

### `ceiling_projection_chart.py`

```python
"""Chart: the largest 6-month Chinchilla-optimal model each hardware layer could train, 2027-2031.

Reads projection.json, written by ceiling_projection.py (see its docstring for the method), and
plots the median with a 90% band for all-world and all-US compute, the medians for sites of fixed
power (100 MW, 1 GW, 10 GW across sites), and the largest single site Epoch AI tracks as
operational or planned at each date. Reference lines: 100T dense parameters, and the median
point where Chinchilla training would exhaust the public text stock. GPT-6 Astra (9.4e26 FLOP,
Epoch) is shown as its dense Chinchilla equivalent, sqrt(C / 120) = 2.8T.
"""
import json
import subprocess
import sys
from datetime import date
from pathlib import Path

import matplotlib.dates as mdates
import matplotlib.pyplot as plt
from matplotlib.ticker import FixedLocator, NullLocator

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
OUT = NOTES / "Unwatermarked graphs" / "compute_ceiling_2031.png"
OUT_WM = NOTES / "compute_ceiling_2031_wm.png"

P = json.load(open(HERE / "projection.json"))
D = [date.fromisoformat(x) for x in P["dates"]]
B = P["bands_params_5_50_95"]
T = 1e12
med = lambda k: [b[1] / T for b in B[k]]

pal = pb.apply()
fig, ax = plt.subplots(figsize=(11, 7.2), dpi=200)
fig.subplots_adjust(left=0.085, right=0.78, top=0.80, bottom=0.12)
ax.set_yscale("log")
ax.set_ylim(1.5, 700)
ax.set_xlim(date(2026, 3, 1), date(2032, 1, 1))
ax.xaxis.set_major_locator(mdates.YearLocator())
ax.xaxis.set_major_formatter(mdates.DateFormatter("%Y"))
ticks = [2, 5, 10, 20, 50, 100, 200, 500]
ax.yaxis.set_major_locator(FixedLocator(ticks))
ax.yaxis.set_minor_locator(NullLocator())
ax.set_yticklabels([f"{t}T" for t in ticks])
ax.grid(axis="y", color=pal["GRID"], lw=0.6)
ax.grid(axis="x", visible=False)
for s in ax.spines.values():
    s.set_visible(False)
ax.tick_params(length=0, colors=pal["INK2"], labelsize=10)
ax.set_ylabel("Largest dense model trainable in 6 months (parameters, log scale)",
              color=pal["INK2"], fontsize=10.5)

# Reference lines
ax.axhline(100, color=pal["INK"], lw=1.0, zorder=1)
ax.text(date(2026, 3, 15), 112, "100T parameters", fontsize=9.5, fontweight=700, color=pal["INK"])
dl = P["data_limit_params_5_50_95"][1] / T
ax.axhline(dl, color=pal["MUTED"], lw=0.9, ls=(0, (1, 2.5)), zorder=1)
ax.text(date(2026, 3, 15), dl * 1.08, f"Public text\nruns out (~{dl:.0f}T)", fontsize=8.6,
        color=pal["INK2"], linespacing=1.15)

# Fixed-power sites: gray ramp, light -> dark as the site grows
for k, c, lab in [("site_100MW", pb.GRAYS[0], "One 100 MW site"),
                  ("site_1GW", pb.GRAYS[1], "One 1 GW site"),
                  ("site_10GW", pb.GRAYS[2], "10 GW across sites")]:
    ax.plot(D, med(k), color=c, lw=1.6, ls=(0, (5, 2.5)), zorder=2)
    ax.annotate(lab, (D[-1], med(k)[-1]), xytext=(8, 0), textcoords="offset points",
                va="center", fontsize=9.5, color=pal["INK"])

# Largest tracked real site (Epoch), as steps
L = P["largest_planned_site"]
site_n = [x["params"] / T for x in L][:-1]
site_n.append(site_n[-1])  # hold the Q4 2031 value to the axis end (no jump at the last point)
ax.step(D, site_n, where="post", color=pal["INK"], lw=1.3, zorder=3)
ax.annotate("Largest single site\n(Epoch, built or planned)", (D[-1], site_n[-1]),
            xytext=(8, -6), textcoords="offset points", va="center", fontsize=9.5,
            color=pal["INK"], linespacing=1.15)

# All US and all world, with 90% bands
for k, c, lab, dy in [("us", pal["NAVY"], "All US AI compute", -8), ("world", pal["RED"], "All world AI compute", 8)]:
    lo, hi = [b[0] / T for b in B[k]], [b[2] / T for b in B[k]]
    ax.fill_between(D, lo, hi, color=c, alpha=0.10, lw=0, zorder=1)
    ax.plot(D, med(k), color=c, lw=2.4, zorder=4)
    ax.annotate(lab, (D[-1], med(k)[-1]), xytext=(8, dy), textcoords="offset points",
                va="center", fontsize=9.5, fontweight=700, color=pal["INK"])

# Where the world line crosses 100T
cross = date.fromisoformat(P["crosses_100T"]["world"]["median"])
ax.scatter([cross], [100], s=42, color=pal["RED"], zorder=5, edgecolor="white", lw=0.8)
ax.annotate(f"All the world's AI chips reach 100T\naround {cross:%B %Y} (90% range\n"
            f"{date.fromisoformat(P['crosses_100T']['world']['optimistic_95th']):%Y} to "
            f"{date.fromisoformat(P['crosses_100T']['world']['pessimistic_5th']):%Y})",
            (cross, 100), xytext=(-12, 30), textcoords="offset points", ha="right",
            fontsize=9.2, color=pal["INK"], linespacing=1.2,
            arrowprops=dict(arrowstyle="-", color=pal["INK2"], lw=0.7))

# Largest known run
astra = (9.4e26 / 120) ** 0.5 / T
ax.scatter([date(2026, 9, 3)], [astra], s=38, color=pal["INK"], zorder=5, edgecolor="white", lw=0.6)
ax.annotate("GPT-6 Astra, largest known\nrun (2.8T dense-equivalent)", (date(2026, 9, 3), astra),
            xytext=(6, 10), textcoords="offset points", fontsize=8.8, color=pal["INK2"],
            linespacing=1.15, va="bottom")

fig.text(0.085, 0.935, "Even all the world's AI chips can't train a 100T dense model until about 2030",
         fontsize=16, fontweight=700, color=pal["INK"])
fig.text(0.085, 0.845,
         "Largest Chinchilla-optimal dense model each layer of hardware could train in a 6-month run.\n"
         "Solid lines: medians, shaded: 90% range. Single sites gain only from better chips; the US\n"
         "and world stocks also grow (~2x a year assumed, range 1.5-2.6x).",
         fontsize=10.5, color=pal["INK2"], va="bottom", linespacing=1.35)
fig.text(0.085, 0.035,
         "Method: training compute C = 120 N\u00b2 (Chinchilla, 20 tokens per parameter); ~20% of dense FP8 peak realized. "
         "For mixture-of-experts models N is the active parameter count.\n"
         f"Public-text limit: Epoch's 300T-token stock, 1-4 passes, 20 tokens per parameter (90% range "
         f"{P['data_limit_params_5_50_95'][0]/T:.0f}-{P['data_limit_params_5_50_95'][2]/T:.0f}T). "
         "Sources: Epoch AI chip sales, data centers and models; IEA; Nvidia filings. Own projection.",
         fontsize=7.8, color=pal["MUTED"], linespacing=1.4)

OUT.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(OUT, facecolor=pal["SURFACE"])
print("wrote", OUT)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(OUT), str(OUT_WM)],
               check=True)
```
