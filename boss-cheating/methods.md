# Men who cheat, by occupation and status: China 1999-2000 (CHFLS) vs United States 1991-2022 (GSS)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/boss-cheating/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `cheating_by_status.py`

```text
Men who cheat, by occupation and status: China 1999-2000 vs the United States 1991-2022.

Question: in China, do business owners and other high-status men cheat far more than other men, and does the US
show the same status gradient?

China: Chinese Health and Family Life Survey (CHFLS) 1999-2000 (Parish, Laumann et al.), a national probability
sample of adults aged 20-64 in 60 urban and rural sites, sensitive items answered on a computer self-interview.
Sample: men with a current spouse or regular partner who answered ax36, "Have you had sex with anyone else while you
were with [partner]?" (1 = yes). Occupation: zj20 (farmer, manual, sales/service, self-employed, clerical,
professional/technical, manager, administrator, other). "Business owners and bosses": managers (zj20 = 7) whose work
unit (zj21) is private or foreign/joint-venture, the closest the survey comes to owners of private firms. Government
administrators (zj20 = 8) and "other" are left out of the occupation rows. Top 5% income: the top 5% of men's own
monthly income (incrm, imputed). Weighted by weight0x.

United States: General Social Survey cumulative file 1972-2024 (R2), years with EVSTRAY (1991-2022). Sample: men
who have ever been married who answered EVSTRAY, "Have you ever had sex with someone other than your husband or wife
while you were married?" (1 = yes). Occupation: ISCO-08 major group of the current or last job (isco08):
1 managers, 2-3 professionals and technicians, 4 clerical, 5 sales and service, 6 farm, 7-9 manual. Self-employed:
WRKSLF = 1, excluding managers. "Business owners and bosses": self-employed managers (ISCO 1 and WRKSLF = 1). Top 5%
income: the top 5% of men's real personal income (REALRINC) within each survey year. Weighted by WTSSPS.

The two questions differ: CHFLS asks about the current relationship, the GSS about any marriage over a lifetime, so
the US level is not directly comparable to China's. The comparison that matters is the gradient within each country.
Bars: weighted share; whiskers: 90% Wilson intervals on the Kish effective sample size.

Writes cheating_by_status_results.csv, ~/Desktop/Recent Projects/Substack Notes/cheating_by_status_wm.png and the
unwatermarked original under Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,pyreadstat python notebooks/cheating_status/cheating_by_status.py
```

## Results

### `cheating_by_status_results.csv`

| country | group | n | share | lo90 | hi90 | unweighted |
|---|---|---|---|---|---|---|
| China 1999-2000 | All men | 1674 | 0.131 | 0.105 | 0.163 | 0.195 |
| China 1999-2000 | Farmers | 182 | 0.037 | 0.016 | 0.081 | 0.088 |
| China 1999-2000 | Manual workers | 517 | 0.132 | 0.086 | 0.196 | 0.168 |
| China 1999-2000 | Clerical | 233 | 0.215 | 0.126 | 0.342 | 0.210 |
| China 1999-2000 | Sales and service | 176 | 0.269 | 0.164 | 0.409 | 0.250 |
| China 1999-2000 | Professional and technical | 136 | 0.297 | 0.181 | 0.446 | 0.199 |
| China 1999-2000 | Self-employed (non-managers) | 270 | 0.167 | 0.110 | 0.245 | 0.215 |
| China 1999-2000 | Managers | 57 | 0.520 | 0.315 | 0.719 | 0.474 |
| China 1999-2000 | Business owners and bosses | 30 | 0.758 | 0.380 | 0.941 | 0.600 |
| China 1999-2000 | Top 5% of income | 113 | 0.662 | 0.473 | 0.811 | 0.416 |
| United States 1991-2022 | All men | 10669 | 0.206 | 0.199 | 0.214 | 0.225 |
| United States 1991-2022 | Farmers | 40 | 0.157 | 0.079 | 0.286 | 0.175 |
| United States 1991-2022 | Manual workers | 3611 | 0.209 | 0.197 | 0.222 | 0.233 |
| United States 1991-2022 | Clerical | 334 | 0.193 | 0.155 | 0.237 | 0.216 |
| United States 1991-2022 | Sales and service | 982 | 0.227 | 0.203 | 0.253 | 0.244 |
| United States 1991-2022 | Professional and technical | 3066 | 0.211 | 0.198 | 0.225 | 0.226 |
| United States 1991-2022 | Self-employed (non-managers) | 1182 | 0.267 | 0.243 | 0.292 | 0.288 |
| United States 1991-2022 | Managers | 1185 | 0.203 | 0.182 | 0.225 | 0.221 |
| United States 1991-2022 | Business owners and bosses | 326 | 0.190 | 0.153 | 0.232 | 0.218 |
| United States 1991-2022 | Top 5% of income | 473 | 0.231 | 0.197 | 0.269 | 0.252 |

## Notes and caveats

# Caveats: men who cheat by occupation, China vs US

- **Small Chinese elite groups.** "Business owners and bosses" in CHFLS is 30 men (managers of private or
  foreign/joint-venture firms); managers overall 57; top 5% of income 113. The 90% interval for the bosses runs
  from about 38% to 94%.
- **Weights move the small Chinese cells a lot.** CHFLS weights (weight0x) vary widely across sites. Unweighted,
  the bosses are 60% (vs 76% weighted), the top 5% of income 42% (vs 66%), and all men 20% (vs 13%). The status
  gradient is steep either way; the exact levels are not robust.
- **The two questions differ.** CHFLS asks about sex with someone else during the current relationship
  (married or cohabiting); the GSS asks whether an ever-married man has ever had sex with someone other than his
  wife while married, in any marriage. Levels are not comparable across the panels; the gradient within each panel
  is the finding.
- **Self-reports.** Both surveys rely on men admitting infidelity. CHFLS used a computer self-interview for these
  items and the GSS a self-completed form, which reduces but does not remove under-reporting. If high-status men
  under-report more (or less) than others, the gradients shift accordingly.
- **Occupation coding.** CHFLS uses its own nine-category occupation item (zj20); "self-employed" there means
  small household businesses (getihu). The GSS uses ISCO-08 major groups (missing for about 12% of the men, who
  drop out of the occupation rows but stay in "All men"). Chinese government administrators (n=62, 22%) are left
  out of the chart. US farmers are only 40 men.
- **Time.** CHFLS is a single 1999-2000 wave, early in China's private-business boom; the GSS pools 1991-2022.
  Neither says what Chinese business owners do today.
- **Income.** GSS real personal income (REALRINC) is top-coded, so "top 5%" cannot single out the very rich.
- **Not causal.** Status may raise opportunity (business entertaining, money, travel), or men inclined to take
  risks may select into private business. The data cannot separate these.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `cheating_by_status.py`

```python
"""Men who cheat, by occupation and status: China 1999-2000 vs the United States 1991-2022.

Question: in China, do business owners and other high-status men cheat far more than other men, and does the US
show the same status gradient?

China: Chinese Health and Family Life Survey (CHFLS) 1999-2000 (Parish, Laumann et al.), a national probability
sample of adults aged 20-64 in 60 urban and rural sites, sensitive items answered on a computer self-interview.
Sample: men with a current spouse or regular partner who answered ax36, "Have you had sex with anyone else while you
were with [partner]?" (1 = yes). Occupation: zj20 (farmer, manual, sales/service, self-employed, clerical,
professional/technical, manager, administrator, other). "Business owners and bosses": managers (zj20 = 7) whose work
unit (zj21) is private or foreign/joint-venture, the closest the survey comes to owners of private firms. Government
administrators (zj20 = 8) and "other" are left out of the occupation rows. Top 5% income: the top 5% of men's own
monthly income (incrm, imputed). Weighted by weight0x.

United States: General Social Survey cumulative file 1972-2024 (R2), years with EVSTRAY (1991-2022). Sample: men
who have ever been married who answered EVSTRAY, "Have you ever had sex with someone other than your husband or wife
while you were married?" (1 = yes). Occupation: ISCO-08 major group of the current or last job (isco08):
1 managers, 2-3 professionals and technicians, 4 clerical, 5 sales and service, 6 farm, 7-9 manual. Self-employed:
WRKSLF = 1, excluding managers. "Business owners and bosses": self-employed managers (ISCO 1 and WRKSLF = 1). Top 5%
income: the top 5% of men's real personal income (REALRINC) within each survey year. Weighted by WTSSPS.

The two questions differ: CHFLS asks about the current relationship, the GSS about any marriage over a lifetime, so
the US level is not directly comparable to China's. The comparison that matters is the gradient within each country.
Bars: weighted share; whiskers: 90% Wilson intervals on the Kish effective sample size.

Writes cheating_by_status_results.csv, ~/Desktop/Recent Projects/Substack Notes/cheating_by_status_wm.png and the
unwatermarked original under Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,pyreadstat python notebooks/cheating_status/cheating_by_status.py
"""
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import pyreadstat

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "cheating_by_status"


def wprop(x, w, z=1.645):
    x, w = np.asarray(x, float), np.asarray(w, float)
    p = np.average(x, weights=w)
    n = w.sum() ** 2 / (w ** 2).sum()
    c = (p + z * z / (2 * n)) / (1 + z * z / n)
    hw = z * np.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return p, max(c - hw, 0), min(c + hw, 1)


ROWS = ["All men", "Farmers", "Manual workers", "Clerical", "Sales and service", "Professional and technical",
        "Self-employed (non-managers)", "Managers", "Business owners and bosses", "Top 5% of income"]

# ---------------- China (CHFLS) ----------------
c, _ = pyreadstat.read_dta(str(DATA / "CHFLS" / "data" / "chfls1.dta"))
c = c[(c.zj05 == 1) & c.ax36.isin([1, 2])].copy()
c["y"] = (c.ax36 == 1).astype(int)
inc = pd.to_numeric(c.incrm, errors="coerce")
occ = {1: "Farmers", 2: "Manual workers", 3: "Sales and service", 4: "Self-employed (non-managers)", 5: "Clerical",
       6: "Professional and technical", 7: "Managers"}
cn = {"All men": c, "Business owners and bosses": c[(c.zj20 == 7) & c.zj21.isin([4, 5])],
      "Top 5% of income": c[inc >= inc.quantile(0.95)]}
for k, v in occ.items():
    cn[v] = c[c.zj20 == k]

# ---------------- United States (GSS) ----------------
cols = ["year", "sex", "evstray", "wrkslf", "isco08", "realrinc", "wtssps"]
g = pd.concat(pd.read_stata(DATA / "gss7224_r2.dta", columns=cols, convert_categoricals=False, chunksize=20000))
g = g[(g.sex == 1) & g.evstray.isin([1, 2]) & g.wtssps.notna()].copy()
g["y"] = (g.evstray == 1).astype(int)
maj = g.isco08 // 1000
pct = g.groupby("year").realrinc.rank(pct=True)
us = {"All men": g, "Farmers": g[maj == 6], "Manual workers": g[maj.isin([7, 8, 9])], "Clerical": g[maj == 4],
      "Sales and service": g[maj == 5], "Professional and technical": g[maj.isin([2, 3])],
      "Self-employed (non-managers)": g[(g.wrkslf == 1) & (maj != 1) & maj.notna()], "Managers": g[maj == 1],
      "Business owners and bosses": g[(maj == 1) & (g.wrkslf == 1)], "Top 5% of income": g[pct >= 0.95]}

rows = []
for country, groups, wcol in [("China 1999-2000", cn, "weight0x"), ("United States 1991-2022", us, "wtssps")]:
    for r in ROWS:
        d = groups[r]
        p, lo, hi = wprop(d.y, d[wcol])
        rows.append(dict(country=country, group=r, n=len(d), share=p, lo90=lo, hi90=hi, unweighted=d.y.mean()))
res = pd.DataFrame(rows)
res.to_csv(HERE / f"{NAME}_results.csv", index=False, float_format="%.4f")
print(res.round(3).to_string(index=False))

# ---------------- Chart ----------------
pb.apply()
fig, axes = plt.subplots(1, 2, figsize=(10, 6.6), sharey=True)
fig.subplots_adjust(left=0.235, right=0.97, top=0.76, bottom=0.17, wspace=0.12)
ypos = np.arange(len(ROWS))[::-1]
for ax, (country, d), letter in zip(axes, res.groupby("country", sort=False), "AB"):
    d = d.set_index("group").loc[ROWS]
    col = [pb.NAVY if r == "All men" else pb.RED if r == "Business owners and bosses" else pb.MUTE for r in ROWS]
    ax.barh(ypos, d.share * 100, height=0.66, color=col, zorder=2)
    ax.errorbar(d.share * 100, ypos, xerr=[(d.share - d.lo90) * 100, (d.hi90 - d.share) * 100], fmt="none",
                ecolor=pb.INK2, elinewidth=0.9, capsize=0, zorder=3)
    for y, (r, row) in zip(ypos, d.iterrows()):
        ax.text(108, y, f"{row.share * 100:.0f}%", va="center", ha="right", fontsize=9.5, fontweight=700,
                color=pb.INK)  # value column, clear of the long whiskers
        ax.text(110, y, f"n={row.n:,}", va="center", ha="left", fontsize=7.5, color=pb.MUTED)
    ax.set_xlim(0, 125)
    ax.set_xticks([0, 25, 50, 75, 100])
    ax.set_xticklabels(["0%", "25%", "50%", "75%", "100%"])
    ax.axhline(ypos[0] - 0.5, color=pb.GRID if hasattr(pb, "GRID") else "#e4e3df", lw=0.8)
    ax.set_title(f"{letter}  {country}", loc="left", fontsize=11.5, fontweight=700, color=pb.INK, pad=10)
    ax.grid(axis="y", visible=False)
axes[0].set_yticks(ypos)
axes[0].set_yticklabels(ROWS, fontsize=9.5)
axes[0].tick_params(axis="y", length=0)
axes[0].set_xlabel("Had sex with someone else during current relationship", fontsize=8.5, color=pb.INK2)
axes[1].set_xlabel("Ever had sex with someone else while married", fontsize=8.5, color=pb.INK2)

cnb = res[(res.country.str.startswith("China")) & (res.group == "Business owners and bosses")].iloc[0]
cna = res[(res.country.str.startswith("China")) & (res.group == "All men")].iloc[0]
fig.text(0.03, 0.955, "In China, the bosses cheat. In America, status barely matters",
         fontsize=16, fontweight=700, color=pb.INK, va="top")
fig.text(0.03, 0.895,
         f"Share of men who report sex outside their relationship, by occupation. Chinese private-firm bosses: "
         f"{cnb.share * 100:.0f}%, vs {cna.share * 100:.0f}% of all men.\n"
         "American men cheat at about the same rate whatever their job or income.",
         fontsize=10.5, color=pb.INK2, va="top", linespacing=1.45)
fig.text(0.03, 0.025,
         "Sources: Chinese Health and Family Life Survey 1999-2000 (partnered men 20-64, computer self-interview); "
         "General Social Survey 1991-2022 (ever-married men).\nThe questions differ (current relationship vs any "
         "marriage, lifetime), so compare the pattern within each panel, not levels across them. Bosses: China, "
         "managers\nof private or foreign firms; US, self-employed managers. Weighted; whiskers are 90% intervals. "
         "Chinese boss group is small (n=30).",
         fontsize=7.8, color=pb.MUTED, va="bottom", linespacing=1.5)

raw = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
wm = NOTES / f"{NAME}_wm.png"
raw.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm)],
               check=True, env=os.environ)
print("wrote", wm)
```
