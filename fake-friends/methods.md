# When a five-year AI friendship pays for itself with one sale

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-25.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/fake-friends/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `model.py`

```text
Cost of running one AI 'friend' for a year, and the net profit per sale needed to break even.

Unit: one SUSTAINED friendship for one year. All money in 2026 US dollars.
Inference = replies x (cached input + uncached input at the 5-min cache-write price + output) x overhead,
then multiplied up for the contacts that never turn into friendships.
Non-inference = accounts/proxies + operating staff and software per friendship. Legal risk is excluded.
Ranges are 5th-95th percentile of independent lognormals (cache share: uniform).
```

### `bigticket.py`

```text
Five-year friendship at today's prices: what chance of one extra sale does each big purchase need?

Cost = 5 years of one friendship + the failed contacts, paid once + 5 x $30 non-token cost. No price declines.
It counts only friendships that last all five years; the cost of those that end earlier is not included.
net = $ kept per sale before marketing. base = chance a random household (or adult, surgery) buys in 5 years.
Sources and which parts are assumed: see the notes and caveats (bigticket.md).
```

### `befriend_dates.py`

```text
When does a five-year AI friendship pay for itself, purchase by purchase?

Question: hold the AI's quality fixed at the level of the best models of December 2026 (Claude Fable 5.2; GPT-6.3
Astra has the same $8 input / $40 output list price per million tokens). A company starts a covert friendship with
one person, keeps it going for five years and wants one sale. From what start date does the sale cover the cost?

Cost of a friendship begun T years from now (2026 dollars):
  chatting      = today's yearly token bill x integral over the five years of d^-(T+s)
  failed starts = today's bill for contacts that never become friends x d^-T, paid once, up front
  other         = $30 a year for accounts, staff and software, falling 10% a year, over the same five years
d = 13: the average yearly fall in price for a fixed level of performance in Epoch AI's "How fast is AI getting
cheaper" (September 2026), extended in a straight line. Epoch itself does not forecast that it continues, and finds
the fall slows to 4.7x a year for abilities two years old, so every date is also computed at 4.7x (CSV).
Token use per friendship: 15 replies a day, 8,000 tokens of context and 250 tokens of output each, 60% of context
cached, 1.5x overhead for memory and planning, 20 contacts per lasting friendship, each failed one costing 3% of a
year. These are assumptions (model.py has the ranges).

A purchase is "in" when cost <= net profit per sale x share of friends who buy because of the bot, for shares of
1 in 1, 1 in 10 and 1 in 100. Net per sale is before marketing cost; sources are in the notes and caveats.
The band in panel A is the 5th-95th percentile over the input ranges, with d lognormal around 13 (4.7 to 36).
Not counted: friendships that end early, fines, lawsuits, bans, and cheaper ways to win the same sale.
```

## Results

### `befriend_dates.csv`

| purchase | net_per_sale | start_1in1_at_13x | start_1in10_at_13x | start_1in100_at_13x | start_1in1_at_4.7x | start_1in10_at_4.7x | start_1in100_at_4.7x |
|---|---|---|---|---|---|---|---|
| Enterprise software | 50000 | 2027.000 | 2027.000 | 2027.000 | 2027.000 | 2027.000 | 2027.100 |
| Wealth management client | 25000 | 2027.000 | 2027.000 | 2027.400 | 2027.000 | 2027.000 | 2027.700 |
| Home, full commission | 10235 | 2027.000 | 2027.000 | 2028.700 | 2027.000 | 2027.000 | 2029.300 |
| Home solar | 5880 | 2027.000 | 2027.000 | 2033.500 | 2027.000 | 2027.000 | 2033.500 |
| Car, or cosmetic surgery | 4000 | 2027.000 | 2027.100 | 2037.200 | 2027.000 | 2027.300 | 2037.200 |
| Whole life policy | 3500 | 2027.000 | 2027.100 | 2038.400 | 2027.000 | 2027.400 | 2038.400 |
| Home, referral fee only | 2559 | 2027.000 | 2027.300 | 2041.400 | 2027.000 | 2027.700 | 2041.400 |
| Sportsbook or credit card signup | 200 | 2027.500 | 2043.700 | 2065.600 | 2028.000 | 2043.700 | 2065.600 |
| New online-store customer | 80 | 2030.600 | 2052.400 | 2074.300 | 2030.700 | 2052.400 | 2074.300 |
| Commission on a $100 order | 8 | 2052.400 | 2074.300 | 2096.100 | 2052.400 | 2074.300 | 2096.100 |

## Notes and caveats

- Quality is held at the best models of December 2026. If a cheaper model is good enough, the friendship costs less today.
- The 13x yearly fall is an extrapolation. Epoch AI reports the past average and does not forecast it.
- No field data exists on how often a covert AI friend causes a sale, so the chart shows 1 in 1, 1 in 10 and 1 in 100 instead of one guess.
- After about 2028 the dates depend on the $30-a-year staff, software and account cost, and on its assumed 10% yearly fall, not on token prices.
- Replies per day, contacts per lasting friend and context size are assumptions. Panel A's band covers their ranges; panel B uses central values.
- Net per sale is partly assumed: enterprise software $50,000, wealth management $25,000, cars and cosmetic surgery $4,000. Solar is what
  installers spend to win a customer, and the sportsbook, credit card and online-store rows are typical signup bounties or acquisition costs.
- Only friendships that last five years are costed. Early endings, fines, lawsuits and account bans would push every date later.
- Undisclosed sales bots are already illegal in California when used to mislead people into a purchase.

Net profit per sale, inputs:

- Enterprise software $50,000: assumed (about $67k a year at 75% gross margin, first year only). Reported acquisition cost $11-22k.
- Wealth management $25,000: assumed ($5k a year, half kept, 10 years). Kitces acquisition cost $2.6-3.8k.
- Home: NAR November 2026 median $409,400; 2.5% side and 25% referral share assumed. 3.49M existing sales a year (NAR) plus
  0.66M new homes (assumed).
- Solar $5,880: what installers spend to win a 7 kW customer (vendor estimate from Wood Mackenzie $0.84/W), not profit.
- Car $4,000: Haig new-car gross $2,682 (Q3 2026) + F&I $2,627 (Q1 2026) = $5,309; about $1,300 of sales pay and other
  variable cost assumed. 30M dealer retail sales a year, new and used, assumed.
- Cosmetic surgery $4,000: assumed, about half to nearly all of ASPS 2020 surgeon fees ($4,516 augmentation, $8,005 facelift).
  2.3M procedures (ASPS 2020); repeat patients ignored, so 5-year share is overstated.
- Whole life $3,500: NerdWallet example, 70% of a $5,000 first-year premium.
- 134M households and 265M adults: assumed, rounded.
- Sportsbook or credit card $200: reported affiliate bounties ($120-350 sportsbook, $100-300 credit card).
- New online-store customer $80: reported average acquisition costs of about $70-87. Commission $8: 8.4% median on a $100 order.
- GPT-6.3 Astra price from third-party price trackers, not checked on OpenAI's own page.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `model.py`

```python
"""Cost of running one AI 'friend' for a year, and the net profit per sale needed to break even.

Unit: one SUSTAINED friendship for one year. All money in 2026 US dollars.
Inference = replies x (cached input + uncached input at the 5-min cache-write price + output) x overhead,
then multiplied up for the contacts that never turn into friendships.
Non-inference = accounts/proxies + operating staff and software per friendship. Legal risk is excluded.
Ranges are 5th-95th percentile of independent lognormals (cache share: uniform).
"""
import csv, math, random, statistics as st

# $/M tokens: (uncached input incl. cache write, cache read, output). Anthropic pricing page, 2026-12-25.
PRICES = {"small (Haiku 5.5)": (0.125, 0.01, 0.50), "mid (Sonnet 5.6)": (2.50, 0.10, 10.0),
          "top (Opus 5.6)": (5.00, 0.20, 20.0)}
# factor: (low, central, high)
F = {"replies": (5, 15, 45), "context": (3000, 8000, 21000), "output": (80, 250, 800), "cached": (.35, .60, .85),
     "overhead": (1.2, 1.5, 2.0), "contacts": (5, 20, 80), "failed_share": (.01, .03, .09),
     "accounts": (1, 5, 25), "ops": (5, 25, 125)}
CENTRAL = {k: v[1] for k, v in F.items()}
SALES = (0.05, 0.30, 1.8)       # extra sales per friendship-year caused by the bot (assumed)
DECLINE = (2, 3, 8)             # x cheaper per year at constant quality (assumed, below Epoch's 4.7-13x)
NON_INF_FALL = 0.10             # non-token costs fall 10%/yr (assumed)

def inference(p, x):
    un, ca, out = p
    per_reply = x["context"] * ((1 - x["cached"]) * un + x["cached"] * ca) + x["output"] * out
    one = x["replies"] * 365 * per_reply / 1e6 * x["overhead"]
    return one * (1 + (x["contacts"] - 1) * x["failed_share"])

def other(x): return x["accounts"] + x["ops"]
def total(p, x, years=0, decline=3):
    return inference(p, x) / decline**years + other(x) * (1 - NON_INF_FALL)**years

def draw(rng, lo, mid, hi):
    return math.exp(rng.gauss(math.log(mid), math.log(hi / lo) / (2 * 1.645)))
def sample(rng):
    x = {k: draw(rng, *v) for k, v in F.items() if k != "cached"}
    x["cached"] = rng.uniform(F["cached"][0], F["cached"][2])
    return x
def pct(v): 
    q = st.quantiles(v, n=20); return q[0], st.median(v), q[18]

if __name__ == "__main__":
    rng = random.Random(1); X = [sample(rng) for _ in range(40000)]
    S = [draw(rng, *SALES) for _ in X]; D = [draw(rng, *DECLINE) for _ in X]
    for name, p in PRICES.items():
        i, t = inference(p, CENTRAL), total(p, CENTRAL)
        print(f"\n{name}: inference ${i:.1f} + other ${other(CENTRAL):.0f} = ${t:.0f}/yr;  "
              "90% total ${:.0f} / {:.0f} / {:.0f}".format(*pct([total(p, x) for x in X])))
        print("  net needed per sale at 0.3 sales/yr: $%.0f; 90%%: $%.0f / %.0f / %.0f" %
              (t / SALES[1], *pct([total(p, x) / s for x, s in zip(X, S)])))
        for v in (8, 80, 200, 700): print(f"  at ${v} net per sale: {t/v:.2f} sales/yr; per pitch at 8 pitches/yr {t/v/8:.1%}")
        for y in range(6):
            q = pct([total(p, x, y, d) for x, d in zip(X, D)])
            print(f"  {2026+y} end: inf ${i/3**y:7.2f} total ${total(p, CENTRAL, y):6.0f} "
                  f"(90% {q[0]:.0f}-{q[2]:.0f}); net per sale ${total(p, CENTRAL, y)/.3:.0f}")
        r = math.log(i / other(CENTRAL)) / math.log(3 * (1 - NON_INF_FALL))
        print(f"  tokens stop being the main cost after {r:.1f} years")
    with open("sensitivity.csv", "w", newline="") as f:
        w = csv.writer(f); w.writerow(["model", "input", "low", "high", "output_low", "output_high"])
        for name, p in PRICES.items():
            for k, (lo, _, hi) in F.items():
                w.writerow([name, k, lo, hi] + [round(total(p, {**CENTRAL, k: v}), 1) for v in (lo, hi)])
    # Cross-checks by other routes
    hrs = 15 * 1.5 / 60                       # 1.5 min of chat per reply (assumed)
    print(f"\nCharacter.AI route: {hrs:.2f} h/day x $0.01 x 365 = ${hrs*.01*365:.2f}/yr vs small, one friendship, no failures "
          f"${inference(PRICES['small (Haiku 5.5)'], {**CENTRAL, 'contacts': 1}):.2f}")
    print(f"Human typing the same replies: $3/h ${hrs*3*365:.0f}/yr, $20/h ${hrs*20*365:.0f}/yr")
    print(f"Meta US+Canada revenue per resident 2025: ${78866/383:.0f}")
```

### `bigticket.py`

```python
"""Five-year friendship at today's prices: what chance of one extra sale does each big purchase need?

Cost = 5 years of one friendship + the failed contacts, paid once + 5 x $30 non-token cost. No price declines.
It counts only friendships that last all five years; the cost of those that end earlier is not included.
net = $ kept per sale before marketing. base = chance a random household (or adult, surgery) buys in 5 years.
Sources and which parts are assumed: see the notes and caveats (bigticket.md).
"""
from model import PRICES, CENTRAL, inference, other
def cost5(p):
    one = inference(p, {**CENTRAL, "contacts": 1})
    return 5 * one + (inference(p, CENTRAL) - one) + 5 * other(CENTRAL)
HH, ADULTS = 134e6, 265e6
HOME = 409_400
ITEMS = [("Enterprise software", 50_000, None), ("Wealth management", 25_000, None),
         ("Home, full commission side", .025 * HOME, 5 * 4.15e6 / HH), ("Solar install", 5_880, None),
         ("Car, dealer", 4_000, 5 * 30e6 / HH), ("Cosmetic surgery", 4_000, 5 * 2.3e6 / ADULTS),
         ("Whole life policy", 3_500, None), ("Home, 25% referral fee", .25 * .025 * HOME, 5 * 4.15e6 / HH)]
if __name__ == "__main__":
    C = [cost5(p) for p in PRICES.values()]
    assert abs(C[1] - (5 * 90.17 + 51.4 + 150)) < 1
    print("5-year cost, small/mid/top:", [round(c) for c in C])
    for n, net, base in ITEMS:
        print(f"{n:28s} net ${net:7,.0f}  needed " + " ".join(f"{c/net:6.1%}" for c in C) +
              (f"  buys in 5y {base:.0%}; share of buyers to win " + " ".join(f"{c/net/base:.0%}" for c in C) if base else ""))
```

### `befriend_dates.py`

```python
"""When does a five-year AI friendship pay for itself, purchase by purchase?

Question: hold the AI's quality fixed at the level of the best models of December 2026 (Claude Fable 5.2; GPT-6.3
Astra has the same $8 input / $40 output list price per million tokens). A company starts a covert friendship with
one person, keeps it going for five years and wants one sale. From what start date does the sale cover the cost?

Cost of a friendship begun T years from now (2026 dollars):
  chatting      = today's yearly token bill x integral over the five years of d^-(T+s)
  failed starts = today's bill for contacts that never become friends x d^-T, paid once, up front
  other         = $30 a year for accounts, staff and software, falling 10% a year, over the same five years
d = 13: the average yearly fall in price for a fixed level of performance in Epoch AI's "How fast is AI getting
cheaper" (September 2026), extended in a straight line. Epoch itself does not forecast that it continues, and finds
the fall slows to 4.7x a year for abilities two years old, so every date is also computed at 4.7x (CSV).
Token use per friendship: 15 replies a day, 8,000 tokens of context and 250 tokens of output each, 60% of context
cached, 1.5x overhead for memory and planning, 20 contacts per lasting friendship, each failed one costing 3% of a
year. These are assumptions (model.py has the ranges).

A purchase is "in" when cost <= net profit per sale x share of friends who buy because of the bot, for shares of
1 in 1, 1 in 10 and 1 in 100. Net per sale is before marketing cost; sources are in the notes and caveats.
The band in panel A is the 5th-95th percentile over the input ranges, with d lognormal around 13 (4.7 to 36).
Not counted: friendships that end early, fines, lawsuits, bans, and cheaper ways to win the same sale.
"""
import csv, math, random, subprocess, sys
from pathlib import Path
from model import CENTRAL, F, inference, other, sample, draw

FABLE = (10.0, 0.20, 40.0)   # $/M: uncached input at the 5-minute cache-write price, cache read, output
START, YEARS, END = 2027.0, 5, 2037.0
NETS = [("Enterprise software", 50_000), ("Wealth management client", 25_000), ("Home, full commission", 10_235),
        ("Home solar", 5_880), ("Car, or cosmetic surgery", 4_000), ("Whole life policy", 3_500),
        ("Home, referral fee only", 2_559), ("Sportsbook or credit card signup", 200), ("New online-store customer", 80),
        ("Commission on a $100 order", 8)]
SHARES = [1, .1, .01]

def cost(T, d=13, x=CENTRAL):
    one = inference(FABLE, {**x, "contacts": 1}); failed = inference(FABLE, x) - one
    chat = one * d**-T * (1 - d**-YEARS) / math.log(d)
    oth = other(x) * .9**T * (1 - .9**YEARS) / -math.log(.9)
    return chat + failed * d**-T + oth, oth

def entry(target, d=13):
    """Start year from which cost <= target; 2027.0 means already, inf means after 2100."""
    if cost(0, d)[0] <= target: return START
    lo, hi = 0, 73
    if cost(hi, d)[0] > target: return math.inf
    for _ in range(60):
        m = (lo + hi) / 2
        lo, hi = (m, hi) if cost(m, d)[0] > target else (lo, m)
    return START + hi

def main():
    print("cost by start year:", {int(START + t): [round(v) for v in cost(t)] for t in range(11)})
    print("at 4.7x:", {int(START + t): round(cost(t, 4.7)[0]) for t in range(6)})
    with open("befriend_dates.csv", "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["purchase", "net_per_sale"] + [f"start_{l}_at_{d}x" for d in (13, 4.7) for l in ("1in1", "1in10", "1in100")])
        for n, v in NETS:
            row = [n, v] + [round(entry(v * s, d), 1) for d in (13, 4.7) for s in SHARES]
            w.writerow(row); print(row)

    import matplotlib; matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    sys.path.insert(0, str(Path.home() / "_watermark")); import pb_style as pb
    pb.apply()
    fig = plt.figure(figsize=(12, 13.2))
    L = .055
    fig.text(L, .962, "At one sale per friend, the big-ticket purchases already pay", fontsize=25, weight=700)
    fig.text(L, .918, "Cost of a covert five-year AI friendship at the quality of today's best models (Fable 5.2, Astra 6.3), if token\n"
             "prices keep falling 13x a year, and the start date from which each purchase would cover it", fontsize=14, color=pb.INK2, linespacing=1.35)

    a = fig.add_axes([.105, .635, .80, .215])
    fig.text(L, .872, "A  Five-year cost of one lasting friend, by the year it starts", fontsize=15, weight=700)
    ts = [i / 20 for i in range(201)]
    rng = random.Random(1); X = [(sample(rng), draw(rng, 4.7, 13, 36)) for _ in range(3000)]
    band = []
    for t in ts[::5]:
        v = sorted(cost(t, d, x)[0] for x, d in X); band.append((v[150], v[2850]))
    a.fill_between([START + t for t in ts[::5]], *zip(*band), color=pb.NAVY_RAMP[0], alpha=.28, lw=0)
    a.plot([START + t for t in ts], [cost(t)[0] for t in ts], color=pb.NAVY, lw=2.6)
    a.plot([START + t for t in ts], [cost(t)[1] for t in ts], color=pb.GRAYS[0], lw=1.8, ls=(0, (4, 3)))
    a.set_yscale("log"); a.set_ylim(10, 4000); a.set_xlim(START - .25, END + .1)
    a.set_yticks([10, 100, 1000], ["$10", "$100", "$1,000"]); a.minorticks_off()
    a.set_xticks(range(2027, 2038)); a.tick_params(labelsize=12)
    a.plot(START, cost(0)[0], "o", ms=9, color=pb.NAVY, mec=pb.SURFACE, mew=2)
    a.annotate(f"${cost(0)[0]:.0f} starting now", (START, cost(0)[0]), (12, 9), textcoords="offset points", fontsize=13, weight=700)
    a.text(2030.1, 118, "Total cost, with 90% range shaded", fontsize=12.5)
    a.text(2028.6, 41, "Dashed: staff, software and accounts, the floor", fontsize=12.5, color=pb.INK2)

    b = fig.add_axes([.315, .135, .59, .405])
    fig.text(L, .592, "B  Start date from which the purchase covers the friendship, by share of friends who buy", fontsize=15, weight=700)
    cols = pb.NAVY_RAMP
    for i, (n, v) in enumerate(NETS):
        b.axhline(i, color=pb.GRID, lw=.8, zorder=0)
        b.text(-.42, i - .13, n, transform=b.get_yaxis_transform(), fontsize=13, weight=600, va="center", ha="left")
        b.text(-.42, i + .24, f"nets ${v:,} a sale", transform=b.get_yaxis_transform(), fontsize=11, color=pb.INK2, va="center", ha="left")
        es = [entry(v * s) for s in SHARES]
        now = [k for k, e in enumerate(es) if e == START]; late = [k for k, e in enumerate(es) if e > END]
        for j, k in enumerate(now): b.plot(START - 1.35 + .27 * j, i, "o", ms=13, color=cols[k], mec=pb.SURFACE, mew=1.5, zorder=3)
        for k, e in enumerate(es):
            if START < e <= END:
                b.plot(e, i, "o", ms=13, color=cols[k], mec=pb.SURFACE, mew=1.5, zorder=3 + k)
        for j, k in enumerate(late):
            b.plot(END + .75 + .27 * j, i, "o", ms=13, color=cols[k], mec=pb.SURFACE, mew=1.5, zorder=3, clip_on=False)
    b.axvline(END + .4, color=pb.MUTE, lw=1); b.axvline(START - .4, color=pb.MUTE, lw=1)
    b.set_ylim(len(NETS) - .4, -.6); b.set_xlim(START - 1.65, END + 1.6); b.grid(False)
    b.set_yticks([]); b.set_xticks([START - 1.08, 2027, 2029, 2031, 2033, 2035, 2037, END + 1.02], ["now", 2027, 2029, 2031, 2033, 2035, 2037, "later"])
    b.tick_params(labelsize=12)
    x0 = L
    for c, t, w in zip(cols, ["every friend buys once", "1 friend in 10 buys", "1 friend in 100 buys"], [.215, .19, 0]):
        fig.text(x0, .564, "●", color=c, fontsize=15, va="center"); fig.text(x0 + .02, .564, t, fontsize=13, va="center"); x0 += w
    fig.text(L, .022, "Token prices: Anthropic list price for Fable 5.2, falling 13x a year (Epoch AI's 2021-26 average, extended; Epoch does not forecast it).\n"
             "At 4.7x a year, Epoch's rate for two-year-old abilities, dates near the start slip by well under a year. Assumed: 15 replies a day, 20 contacts\n"
             "per lasting friend, $30 a year of non-token cost falling 10% a year. Net per sale is before marketing and partly assumed, notably for software,\n"
             "wealth management, cars and surgery. Leaves out friendships that end early, fines, bans and cheaper ways to win the same sale.",
             fontsize=10.5, color=pb.MUTED, linespacing=1.45)
    root = Path.home() / "Desktop/Recent Projects/Substack Notes"
    raw, wm = root / "Unwatermarked graphs/fake_friend_dates.png", root / "fake_friend_dates_wm.png"
    fig.savefig(raw, dpi=170); print(raw)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)

if __name__ == "__main__": main()
```
