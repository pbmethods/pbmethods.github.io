# Small-business margins with owners' pay counted as profit

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-03.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/owner-pay-margins/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `irs_soi_to_parquet.py`

```text
Tidy IRS Statistics of Income business tables (by industry) into one long parquet file.

Sources (downloaded to notebooks/us_public_data/irs_soi_business/, from https://www.irs.gov/pub/irs-soi/):
  YYco61ccr.xlsx  Corporation Complete Report Table 6.1, Returns of Active Corporations, Form 1120-S:
                  balance sheet and income statement items by major industry (sector and subsector columns).
  YYpa01.xlsx     Partnership Table 1, All Partnerships: total assets, trade or business income and deductions,
                  portfolio income, rental income and total net income, by industrial group (sector columns).
Money amounts in the IRS files are thousands of dollars; this script keeps them in thousands.

Output: us_public_data/irs_soi_business/soi_business_by_industry.parquet, one row per
  year, form ('1120S' or 'partnership'), sector, subsector ('Total' for the sector line), item, value.
Item labels are the IRS row labels, stripped of footnote marks; where a label repeats in a table
(e.g. 'Net income' under several headings), the heading it sits under is prefixed: 'Total net income: Net income'.

Run:  uv run --with pandas,openpyxl,pyarrow python irs_soi_to_parquet.py
```

### `owner_pay_margins_chart.py`

```text
Small-business profit margins by industry, as reported and with every dollar of officers' pay counted as profit.

Question: a reader argued that owner-run firms zero out their books with year-end bonuses, so reported profit
hides what owners really take. This tests that directly with IRS data for S corporations, the legal form most
owner-run small and mid-sized firms use, and where owners pay themselves as officers.

Data
  IRS Statistics of Income, Corporation Complete Report Table 6.1, Returns of Active Corporations, Form 1120-S,
  tax year 2023 (irs.gov/pub/irs-soi/23co61ccr.xlsx), tidied by notebooks/irs_soi_to_parquet.py into
  us_public_data/irs_soi_business/soi_business_by_industry.parquet. Estimates from the IRS sample of returns.
  Partnership Table 1 (23pa01.xlsx) for the partnership comparison in the footnote.

Method
  Reported margin = net income (less deficit) from a trade or business / total receipts.
  Owner-inclusive margin = (net income + compensation of officers) / total receipts.
  Adding back all officers' pay is deliberately generous to the reader's argument: most of it is pay for work
  owners would earn elsewhere, and some officers are not owners. Sectors are IRS major industries; holding
  companies are dropped (their receipts are mostly dividends from subsidiaries, so a margin is meaningless).
  Partnerships are not added back the same way: partners' profit shares are not deducted on Form 1065, so
  ordinary business income already includes them; guaranteed payments to partners are added back.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python owner_pay_margins_chart.py
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Economics/ (original in
Unwatermarked graphs/Economics/).
```

## Results

### `owner_pay_margins.csv`

|  | sector | reported | with_pay |
|---|---|---|---|
| 1120S | Accommodation and food services | 5.200 | 8.050 |
| 1120S | Administrative and support and waste management and remediation services | 7.430 | 10.440 |
| 1120S | Agriculture, forestry, fishing, and hunting | 4.080 | 5.550 |
| 1120S | All industries | 7.500 | 10.740 |
| 1120S | Arts, entertainment, and recreation | 12.400 | 21.020 |
| 1120S | Construction | 6.690 | 9.090 |
| 1120S | Educational services | 12.120 | 18.880 |
| 1120S | Finance and insurance | 20.170 | 29.960 |
| 1120S | Health care and social assistance | 11.630 | 21.310 |
| 1120S | Information | 11.590 | 18.890 |
| 1120S | Manufacturing | 9.020 | 10.990 |
| 1120S | Mining | 22.390 | 24.680 |
| 1120S | Other services | 8.380 | 14.160 |
| 1120S | Professional, scientific, and technical services | 13.180 | 20.870 |
| 1120S | Real estate and rental and leasing | 12.880 | 20.680 |
| 1120S | Retail trade | 3.700 | 4.860 |
| 1120S | Transportation and warehousing | 4.070 | 6.270 |
| 1120S | Utilities | 9.640 | 10.710 |
| 1120S | Wholesale trade | 5.150 | 6.680 |
| partnership | Accommodation and food services | 1.180 | 1.560 |
| partnership | Administrative and support and waste management and remediation services | 6.130 | 6.870 |
| partnership | Agriculture, forestry, fishing, and hunting | -0.620 | 0.450 |
| partnership | All industries | 8.510 | 9.490 |
| partnership | Arts, entertainment, and recreation | -0.420 | 0.490 |
| partnership | Construction | 5.770 | 6.320 |
| partnership | Educational and Other services | 3.480 | 4.680 |
| partnership | Finance and insurance | 20.830 | 22.920 |
| partnership | Health care and social assistance | 9.040 | 10.760 |
| partnership | Information | 9.830 | 10.730 |
| partnership | Manufacturing | 5.560 | 5.720 |
| partnership | Mining | 34.020 | 34.120 |
| partnership | Nature of business not allocable |  |  |
| partnership | Professional, scientific, and technical services | 17.880 | 21.400 |
| partnership | Real estate and rental and leasing | 1.010 | 2.360 |
| partnership | Retail trade | 2.860 | 3.100 |
| partnership | Transportation and warehousing | 8.970 | 9.270 |
| partnership | Utilities | 0.830 | 1.000 |
| partnership | Wholesale trade | 3.010 | 3.230 |

## Notes and caveats

# Caveats: small-business margins with owners' pay counted as profit

- **Margin is not value capture.** Profit / revenue says how much of each sales dollar the firm keeps. It is not
  the share of the value the firm creates for customers (as in Nordhaus's 2.2% estimate), which has a much larger
  denominator.
- **Upper bound.** All compensation of officers is added back as profit. Most of it pays owners for their work
  (what they'd earn as employees elsewhere), and some officers aren't owners.
- **S corporations only on the chart.** They are the usual form for owner-run small and mid-sized firms. C
  corporations (large public companies) and sole proprietorships are not shown. Partnerships are in the footnote.
- **Partnerships work differently.** Partners' profit shares aren't deducted on Form 1065, so reported ordinary
  income already includes the "year-end bonus" of a law or accounting partnership. Only guaranteed payments are
  added back.
- **Receipts concepts differ by sector.** Finance receipts include interest; real estate includes rents. Holding
  companies are dropped because their receipts are mostly dividends from subsidiaries.
- **One year (2023).** The tidy file holds 2017–2023 for checking stability.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `irs_soi_to_parquet.py`

```python
"""Tidy IRS Statistics of Income business tables (by industry) into one long parquet file.

Sources (downloaded to notebooks/us_public_data/irs_soi_business/, from https://www.irs.gov/pub/irs-soi/):
  YYco61ccr.xlsx  Corporation Complete Report Table 6.1, Returns of Active Corporations, Form 1120-S:
                  balance sheet and income statement items by major industry (sector and subsector columns).
  YYpa01.xlsx     Partnership Table 1, All Partnerships: total assets, trade or business income and deductions,
                  portfolio income, rental income and total net income, by industrial group (sector columns).
Money amounts in the IRS files are thousands of dollars; this script keeps them in thousands.

Output: us_public_data/irs_soi_business/soi_business_by_industry.parquet, one row per
  year, form ('1120S' or 'partnership'), sector, subsector ('Total' for the sector line), item, value.
Item labels are the IRS row labels, stripped of footnote marks; where a label repeats in a table
(e.g. 'Net income' under several headings), the heading it sits under is prefixed: 'Total net income: Net income'.

Run:  uv run --with pandas,openpyxl,pyarrow python irs_soi_to_parquet.py
"""
import re
from pathlib import Path

import pandas as pd

DIR = Path(__file__).parent / "us_public_data" / "irs_soi_business"


def clean(s):
    s = re.sub(r"\[\d+\]|\(\d+\)", "", str(s))
    return re.sub(r"\s+", " ", s).strip()


def items(col0):
    """Row labels, with the nearest heading (a row ending in ':' or a label seen before) prefixed to repeats."""
    out, heading, seen = [], "", set()
    for raw in col0:
        lab = clean(raw)
        if lab in ("", "nan"):
            out.append(None)
            continue
        if lab.endswith(":"):
            heading = lab.rstrip(":")
            out.append(None)
            continue
        name = lab if lab not in seen else f"{heading}: {lab}"
        seen.add(lab)
        out.append(name)
    return out


def scorp(path, year):
    x = pd.read_excel(path, header=None)
    hdr = next(i for i in range(15) if clean(x.iat[i, 0]) == "Item")
    sector = x.iloc[hdr].ffill().map(clean)
    sub = x.iloc[hdr + 1].map(clean).replace({"nan": "Total"})
    start = next(i for i in range(hdr, hdr + 8) if clean(x.iat[i, 0]) == "Number of returns")
    labs = items(x.iloc[start:, 0])
    rows = []
    for j in range(1, x.shape[1]):
        for lab, v in zip(labs, x.iloc[start:, j]):
            if lab and pd.notna(v) and not isinstance(v, str):
                rows.append((year, "1120S", sector[j], "Total" if j == 1 else sub[j], lab, float(v)))
    return rows


def partnership(path, year):
    x = pd.read_excel(path, header=None)
    hdr = next(i for i in range(15) if clean(x.iat[i, 0]) == "Item")
    sector = x.iloc[hdr].map(clean)
    start = next(i for i in range(hdr, hdr + 15) if clean(x.iat[i, 0]) == "Number of partnerships")
    labs = items(x.iloc[start:, 0])
    rows = []
    for j in range(1, x.shape[1]):
        for lab, v in zip(labs, x.iloc[start:, j]):
            if lab and pd.notna(v) and not isinstance(v, str):
                rows.append((year, "partnership", sector[j], "Total", lab, float(v)))
    return rows


if __name__ == "__main__":
    rows = []
    for f in sorted(DIR.glob("*co61ccr.xlsx")):
        rows += scorp(f, 2000 + int(f.name[:2]))
    for f in sorted(DIR.glob("*pa01.xlsx")):
        rows += partnership(f, 2000 + int(f.name[:2]))
    df = pd.DataFrame(rows, columns=["year", "form", "sector", "subsector", "item", "value"])
    df["sector"] = df["sector"].str.replace("All industries", "All industries", regex=False)
    df.to_parquet(DIR / "soi_business_by_industry.parquet", index=False)
    print(df.groupby(["form", "year"]).size().to_string())
    print(df[df.year == 2023].groupby("form")["sector"].unique().to_string())
```

### `owner_pay_margins_chart.py`

```python
"""Small-business profit margins by industry, as reported and with every dollar of officers' pay counted as profit.

Question: a reader argued that owner-run firms zero out their books with year-end bonuses, so reported profit
hides what owners really take. This tests that directly with IRS data for S corporations, the legal form most
owner-run small and mid-sized firms use, and where owners pay themselves as officers.

Data
  IRS Statistics of Income, Corporation Complete Report Table 6.1, Returns of Active Corporations, Form 1120-S,
  tax year 2023 (irs.gov/pub/irs-soi/23co61ccr.xlsx), tidied by notebooks/irs_soi_to_parquet.py into
  us_public_data/irs_soi_business/soi_business_by_industry.parquet. Estimates from the IRS sample of returns.
  Partnership Table 1 (23pa01.xlsx) for the partnership comparison in the footnote.

Method
  Reported margin = net income (less deficit) from a trade or business / total receipts.
  Owner-inclusive margin = (net income + compensation of officers) / total receipts.
  Adding back all officers' pay is deliberately generous to the reader's argument: most of it is pay for work
  owners would earn elsewhere, and some officers are not owners. Sectors are IRS major industries; holding
  companies are dropped (their receipts are mostly dividends from subsidiaries, so a margin is meaningless).
  Partnerships are not added back the same way: partners' profit shares are not deducted on Form 1065, so
  ordinary business income already includes them; guaranteed payments to partners are added back.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python owner_pay_margins_chart.py
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Economics/ (original in
Unwatermarked graphs/Economics/).
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).parent
PARQUET = HERE.parent / "us_public_data" / "irs_soi_business" / "soi_business_by_industry.parquet"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT_WM = NOTES / "Economics"
OUT_RAW = NOTES / "Unwatermarked graphs" / "Economics"

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()

YEAR = 2023
FOCUS = ["Retail trade", "Wholesale trade"]  # the "connect local demand to bigger supply" businesses
DROP = ["Management of companies (holding companies)"]
SHORT = {
    "Agriculture, forestry, fishing, and hunting": "Agriculture",
    "Administrative and support and waste management and remediation services": "Admin. & support services",
    "Professional, scientific, and technical services": "Professional & technical services",
    "Health care and social assistance": "Health care",
    "Arts, entertainment, and recreation": "Arts & recreation",
    "Accommodation and food services": "Hotels & restaurants",
    "Real estate and rental and leasing": "Real estate & leasing",
    "Transportation and warehousing": "Transportation & warehousing",
}


def margins(d, form, rev, net, pay):
    s = d[(d["form"] == form) & (d["year"] == YEAR) & (d["subsector"] == "Total") & d["item"].isin([rev, net, pay])]
    t = s.pivot_table(index="sector", columns="item", values="value")
    t["reported"] = t[net] / t[rev] * 100
    t["with_pay"] = (t[net] + t[pay]) / t[rev] * 100
    return t.drop(index=DROP, errors="ignore")


def chart(s, p):
    s = s.sort_values("with_pay")
    allrow = s.loc["All industries"]
    rows = list(s.index)
    fig, ax = plt.subplots(figsize=(11, 0.38 * len(rows) + 2.9), dpi=150)
    y = np.arange(len(rows))
    for yi, name in zip(y, rows):
        r = s.loc[name]
        c = pb.RED if name in FOCUS else (pb.NAVY if name == "All industries" else pb.GRAYS[0])
        ax.plot([r["reported"], r["with_pay"]], [yi, yi], color=c, lw=2, alpha=0.55, zorder=2,
                solid_capstyle="round")
        ax.scatter(r["reported"], yi, s=46, facecolor=pb.SURFACE, edgecolor=c, lw=1.8, zorder=3)
        ax.scatter(r["with_pay"], yi, s=60, color=c, edgecolor=pb.SURFACE, lw=1.2, zorder=4)
        bold = name in FOCUS or name == "All industries"
        ax.text(r["with_pay"] + 0.7, yi, f"{r['with_pay']:.0f}%", va="center", ha="left", fontsize=9.5,
                color=pb.INK, fontweight="bold" if bold else "normal")
    ax.set_yticks(y)
    ax.set_yticklabels([SHORT.get(n, n) for n in rows], fontsize=10, color=pb.INK)
    for lab, n in zip(ax.get_yticklabels(), rows):
        if n in FOCUS or n == "All industries":
            lab.set_fontweight("bold")
    ax.set_xlim(0, 33)
    ax.set_xticks([0, 5, 10, 15, 20, 25, 30])
    ax.set_xticklabels([f"{v}%" for v in [0, 5, 10, 15, 20, 25, 30]], color=pb.INK2)
    ax.tick_params(length=0)
    ax.yaxis.grid(False)
    ax.grid(axis="x", color=pb.GRID, lw=0.8, zorder=0)
    ax.set_ylim(-0.7, len(rows) - 0.3)
    # key, in the empty lower right
    ky = 2.0
    ax.scatter(21.5, ky, s=46, facecolor=pb.SURFACE, edgecolor=pb.GRAYS[0], lw=1.8, zorder=3)
    ax.text(22.2, ky, "as reported", va="center", fontsize=9, color=pb.INK2)
    ax.scatter(21.5, ky - 1, s=60, color=pb.GRAYS[0], zorder=3)
    ax.text(22.2, ky - 1, "plus all officers' pay", va="center", fontsize=9, color=pb.INK2)
    ax.set_xlabel("Profit as a share of total receipts", color=pb.INK2, fontsize=10, labelpad=8)

    ret, wh = s.loc["Retail trade", "with_pay"], s.loc["Wholesale trade", "with_pay"]
    fig.suptitle(f"Count every dollar of owners' pay as profit, and retailers still keep {ret:.0f}¢ per dollar of "
                 f"sales; wholesalers {wh:.0f}¢",
                 x=0.03, y=0.985, ha="left", fontsize=14.5, fontweight="bold", color=pb.INK)
    fig.text(0.03, 1 - 0.6 / fig.get_figheight(),
             f"S corporations, {YEAR}: trade-or-business net income as a share of total receipts, as reported (open) "
             f"and with all compensation of officers added back (filled).",
             ha="left", fontsize=10.5, color=pb.INK2)
    pr, pp = p.loc["Retail trade", "with_pay"], p.loc["Professional, scientific, and technical services", "with_pay"]
    fig.text(0.03, 0.2 / fig.get_figheight(),
             f"IRS Statistics of Income, Form 1120-S Table 6.1 and partnership Table 1, tax year {YEAR} (sample "
             "estimates). Holding companies omitted.\nAdding back all officers' pay is an upper bound: most of it pays "
             "for owners' work, and some officers aren't owners. Partnerships (most law firms) already\ncount partners' "
             f"profit shares as income; with guaranteed payments added, professional services reach {pp:.0f}% and "
             f"retail {pr:.0f}%.",
             ha="left", fontsize=8.3, color=pb.MUTED, linespacing=1.5)
    fig.subplots_adjust(left=0.25, right=0.97, top=1 - 0.95 / fig.get_figheight(),
                        bottom=1.45 / fig.get_figheight())
    OUT_RAW.mkdir(parents=True, exist_ok=True)
    path = OUT_RAW / "owner_pay_margins.png"
    fig.savefig(path, facecolor=pb.SURFACE)
    plt.close(fig)
    return path


if __name__ == "__main__":
    d = pd.read_parquet(PARQUET)
    s = margins(d, "1120S", "Total receipts", "Net income (less deficit) from a trade or business",
                "Compensation of officers")
    p = margins(d, "partnership", "Total income", "Ordinary business income (loss)",
                "Guaranteed payments to partners")
    out = pd.concat({"1120S": s[["reported", "with_pay"]], "partnership": p[["reported", "with_pay"]]})
    out.round(2).to_csv(HERE / "owner_pay_margins.csv")
    print(out.round(1).to_string())
    path = chart(s, p)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(path),
                    str(OUT_WM / f"{path.stem}_wm.png")], check=True)
    print("wrote", path)
```
