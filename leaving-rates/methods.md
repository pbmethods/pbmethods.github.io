# How often US college graduates leave an employer, by reason, 2008-10 to 2021-23 (NSCG)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-30.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/leaving-rates/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nscg_to_parquet.py`

```text
Convert NSCG public use files to parquet: python nscg_to_parquet.py YEAR [YEAR ...]  (reads the SAS file, every column).
```

### `nscg_leaving_rates.py`

```text
Rate at which working US college graduates left an employer, by reason, over time (NSCG public use files, 2010-2023).

DENOMINATOR. Everyone working in both reference weeks (EMSMI 1-4), so the rate is comparable across years even when
the number of switchers changes. People out of work in either week are not counted.
NUMERATOR. Different employer at the second date (EMSMI 3 or 4). "Voluntary" leaves out anyone who marked laid off/job
terminated or retired. By reason: voluntary switchers who said yes to it; people could mark several, so reasons overlap.
WINDOW. Reference weeks differ by survey (WINDOW, months, read from each codebook). Rates are shown raw and rescaled to
24 months assuming a constant monthly hazard: 1-(1-r)^(24/months).
Weight WTSURVY. 90% intervals from the Kish effective sample size (approximate). `std` reweights each year to the 2023
age mix, so an ageing workforce does not masquerade as a trend.
```

### `leaving_rates_chart.py`

```text
Chart: share of working US college graduates who changed employer within two years, by reason, 2008-10 to 2021-23.

DATA. National Survey of College Graduates public use files 2010, 2013, 2015, 2017, 2019, 2021 and 2023 (NSF/NCSES).
https://ncses.nsf.gov/explore-data/microdata/national-survey-college-graduates
METHOD. See nscg_leaving_rates.py, which computes nscg_leaving_rates.csv (plotted column: rate24). Denominator: everyone
working in both reference weeks. Each reason line: changed employer, was not laid off or retired, and said yes to that
reason. "Laid off": changed employer and marked laid off or job terminated.
```

## Results

### `nscg_leaving_rates.csv`

| year | months | measure | n | raw | rate24 | std24 | moe90 |
|---|---|---|---|---|---|---|---|
| 2010 | 24 | Any new employer | 58711 | 16.610 | 16.610 | 17.230 | 0.650 |
| 2010 | 24 | Laid off | 58711 | 5.820 | 5.820 | 5.850 | 0.410 |
| 2010 | 24 | Voluntary | 58711 | 10.290 | 10.290 | 10.860 | 0.530 |
| 2010 | 24 | Pay/promotion | 58711 | 5.690 | 5.690 | 5.990 | 0.410 |
| 2010 | 24 | Working conditions | 58711 | 4.980 | 4.980 | 5.210 | 0.380 |
| 2010 | 24 | Career interests | 58711 | 3.960 | 3.960 | 4.170 | 0.340 |
| 2010 | 24 | Location | 58711 | 3.770 | 3.770 | 4.050 | 0.330 |
| 2010 | 24 | Family | 58711 | 2.240 | 2.240 | 2.370 | 0.260 |
| 2013 | 28 | Any new employer | 80014 | 20.320 | 17.700 | 18.410 | 0.570 |
| 2013 | 28 | Laid off | 80014 | 5.160 | 4.440 | 4.470 | 0.320 |
| 2013 | 28 | Voluntary | 80014 | 14.580 | 12.630 | 13.320 | 0.500 |
| 2013 | 28 | Pay/promotion | 80014 | 9.420 | 8.130 | 8.600 | 0.420 |
| 2013 | 28 | Working conditions | 80014 | 7.970 | 6.870 | 7.250 | 0.390 |
| 2013 | 28 | Career interests | 80014 | 5.720 | 4.930 | 5.250 | 0.330 |
| 2013 | 28 | Location | 80014 | 5.810 | 5.000 | 5.310 | 0.330 |
| 2013 | 28 | Family | 80014 | 2.810 | 2.410 | 2.530 | 0.240 |
| 2015 | 24 | Any new employer | 72226 | 19.820 | 19.820 | 20.570 | 0.670 |
| 2015 | 24 | Laid off | 72226 | 4.480 | 4.480 | 4.460 | 0.350 |
| 2015 | 24 | Voluntary | 72226 | 14.790 | 14.790 | 15.590 | 0.600 |
| 2015 | 24 | Pay/promotion | 72226 | 9.490 | 9.490 | 10.040 | 0.490 |
| 2015 | 24 | Working conditions | 72226 | 8.450 | 8.450 | 8.900 | 0.470 |
| 2015 | 24 | Career interests | 72226 | 5.370 | 5.370 | 5.720 | 0.380 |
| 2015 | 24 | Location | 72226 | 5.970 | 5.970 | 6.290 | 0.400 |
| 2015 | 24 | Family | 72226 | 2.830 | 2.830 | 3.000 | 0.280 |
| 2017 | 24 | Any new employer | 65622 | 19.800 | 19.800 | 20.690 | 0.640 |
| 2017 | 24 | Laid off | 65622 | 4.100 | 4.100 | 4.130 | 0.320 |
| 2017 | 24 | Voluntary | 65622 | 15.120 | 15.120 | 16.050 | 0.570 |
| 2017 | 24 | Pay/promotion | 65622 | 10.230 | 10.230 | 10.860 | 0.490 |
| 2017 | 24 | Working conditions | 65622 | 8.710 | 8.710 | 9.200 | 0.450 |
| 2017 | 24 | Career interests | 65622 | 5.920 | 5.920 | 6.370 | 0.380 |
| 2017 | 24 | Location | 65622 | 6.010 | 6.010 | 6.390 | 0.380 |
| 2017 | 24 | Family | 65622 | 3.010 | 3.010 | 3.160 | 0.270 |
| 2019 | 24 | Any new employer | 73633 | 20.190 | 20.190 | 20.780 | 0.610 |
| 2019 | 24 | Laid off | 73633 | 4.380 | 4.380 | 4.400 | 0.310 |
| 2019 | 24 | Voluntary | 73633 | 15.040 | 15.040 | 15.650 | 0.550 |
| 2019 | 24 | Pay/promotion | 73633 | 9.880 | 9.880 | 10.330 | 0.460 |
| 2019 | 24 | Working conditions | 73633 | 8.600 | 8.600 | 8.930 | 0.430 |
| 2019 | 24 | Career interests | 73633 | 6.050 | 6.050 | 6.350 | 0.360 |
| 2019 | 24 | Location | 73633 | 6.330 | 6.330 | 6.600 | 0.370 |
| 2019 | 24 | Family | 73633 | 3.150 | 3.150 | 3.260 | 0.270 |
| 2021 | 24 | Any new employer | 84203 | 17.240 | 17.240 | 17.580 | 0.530 |
| 2021 | 24 | Laid off | 84203 | 2.580 | 2.580 | 2.600 | 0.220 |
| 2021 | 24 | Voluntary | 84203 | 14.110 | 14.110 | 14.450 | 0.490 |
| 2021 | 24 | Pay/promotion | 84203 | 8.740 | 8.740 | 9.010 | 0.400 |
| 2021 | 24 | Working conditions | 84203 | 7.720 | 7.720 | 7.930 | 0.380 |
| 2021 | 24 | Career interests | 84203 | 5.230 | 5.230 | 5.420 | 0.310 |
| 2021 | 24 | Location | 84203 | 5.710 | 5.710 | 5.890 | 0.330 |
| 2021 | 24 | Family | 84203 | 1.740 | 1.740 | 1.760 | 0.180 |
| 2023 | 24 | Any new employer | 74593 | 22.030 | 22.030 | 22.030 | 0.660 |
| 2023 | 24 | Laid off | 74593 | 2.930 | 2.930 | 2.930 | 0.270 |
| 2023 | 24 | Voluntary | 74593 | 18.520 | 18.520 | 18.520 | 0.620 |
| 2023 | 24 | Pay/promotion | 74593 | 13.230 | 13.230 | 13.230 | 0.540 |
| 2023 | 24 | Working conditions | 74593 | 11.930 | 11.930 | 11.930 | 0.510 |
| 2023 | 24 | Career interests | 74593 | 7.230 | 7.230 | 7.230 | 0.410 |
| 2023 | 24 | Location | 74593 | 8.000 | 8.000 | 8.000 | 0.430 |
| 2023 | 24 | Family | 74593 | 3.550 | 3.550 | 3.550 | 0.290 |

_Every 1th row of 56 shown; full file: [nscg_leaving_rates.csv](nscg_leaving_rates.csv)._

## Notes and caveats

- College graduates only, and only people working at both dates. Anyone who left a job and was out of work at the second date is not counted, so layoffs in particular are understated.
- One survey every two or three years. Swings inside a two-year window, such as the spring 2020 collapse and the rebound after it, are averaged together.
- The 2013 survey covers 28 months (October 2010 to February 2013). It is rescaled to 24 months assuming a steady monthly rate. The unscaled figure is in the results table.
- People could give several reasons, so the lines overlap and cannot be added up. "Pay, promotion opportunities" is one option in every survey and cannot be split.
- Question wording and answer options for these reasons are the same in all seven codebooks. Weighted counts for pay and layoffs were checked against each codebook's published counts.
- Someone who changed employer twice in the window counts once.
- Adjusting every year to the 2023 age mix changes little: pay goes from 6.0% to 13.2% instead of 5.7% to 13.2%.
- The rise is not unique to pay. Leaving over working conditions grew about as fast (5.0% to 11.9%), which fits a job market where leaving got easier for every reason. The survey cannot show the cause.
- 90% intervals for pay are about plus or minus 0.5 points in every survey, from the Kish effective sample size (approximate).

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nscg_to_parquet.py`

```python
"""Convert NSCG public use files to parquet: python nscg_to_parquet.py YEAR [YEAR ...]  (reads the SAS file, every column)."""
import sys
from pathlib import Path
import pandas as pd
import pyreadstat
D = Path(__file__).resolve().parent / "us_public_data" / "nscg"
for y in sys.argv[1:]:
    out = D / f"nscg{y}.parquet"
    if out.exists():
        print(y, "exists"); continue
    d = pyreadstat.read_sas7bdat(next((D / "raw" / y).rglob("epcg*.sas7bdat")))[0]
    d.columns = [c.upper() for c in d.columns]
    for c in d.columns[d.dtypes == object]:
        d[c] = d[c].astype(str)
    d.to_parquet(out)
    print(y, d.shape, "weights sum", round(d.WTSURVY.astype(float).sum()), "missing cols:",
          [c for c in ("EMSMI", "CHPAY", "CHCON", "CHLAY", "CHRET", "CHLOC", "CHCHG", "CHFAM", "AGE", "WTSURVY") if c not in d])
```

### `nscg_leaving_rates.py`

```python
"""Rate at which working US college graduates left an employer, by reason, over time (NSCG public use files, 2010-2023).

DENOMINATOR. Everyone working in both reference weeks (EMSMI 1-4), so the rate is comparable across years even when
the number of switchers changes. People out of work in either week are not counted.
NUMERATOR. Different employer at the second date (EMSMI 3 or 4). "Voluntary" leaves out anyone who marked laid off/job
terminated or retired. By reason: voluntary switchers who said yes to it; people could mark several, so reasons overlap.
WINDOW. Reference weeks differ by survey (WINDOW, months, read from each codebook). Rates are shown raw and rescaled to
24 months assuming a constant monthly hazard: 1-(1-r)^(24/months).
Weight WTSURVY. 90% intervals from the Kish effective sample size (approximate). `std` reweights each year to the 2023
age mix, so an ageing workforce does not masquerade as a trend.
"""
import sys
from pathlib import Path
import numpy as np
import pandas as pd

D = Path(__file__).resolve().parents[1] / "us_public_data" / "nscg"
R = dict(CHPAY="Pay/promotion", CHCON="Working conditions", CHCHG="Career interests", CHLOC="Location", CHFAM="Family")
WINDOW = {2010: 24, 2013: 28, 2015: 24, 2017: 24, 2019: 24, 2021: 24, 2023: 24}  # Oct-Oct, Oct 2010-Feb 2013, then Feb-Feb
PUBLISHED = {2010: (3927156, 2508541), 2013: (6472727, 2428268), 2015: (6646977, 2119970), 2017: (7068986, 2040453),
             2019: (7659972, 2296925), 2021: (6703509, 1347900), 2023: (10293478, 1668641)}  # codebook: CHPAY=Y, CHLAY=Y


def load(y):
    d = pd.read_parquet(D / f"nscg{y}.parquet", columns=["EMSMI", "WTSURVY", "AGE", "CHLAY", "CHRET", *R])
    d["w"], d["AGE"] = pd.to_numeric(d.WTSURVY), pd.to_numeric(d.AGE)
    d["EMSMI"] = d.EMSMI.astype(str).str.strip().str[:1]
    d = d[d.EMSMI.isin(list("1234"))].copy()
    d["band"] = pd.cut(d.AGE, [0, 29, 34, 39, 44, 49, 54, 59, 120]).astype(str)
    for c, target in zip(("CHPAY", "CHLAY"), PUBLISHED[y]):   # must reproduce the published weighted counts
        assert abs(d.loc[d[c] == "Y", "w"].sum() - target) <= 2, (y, c, d.loc[d[c] == "Y", "w"].sum(), target)
    assert set(d.loc[d.EMSMI != "1", "CHPAY"]) <= {"Y", "N"}, y
    new = d.EMSMI.isin(["3", "4"])
    vol = new & (d.CHLAY != "Y") & (d.CHRET != "Y")
    return d, {"Any new employer": new, "Laid off": new & (d.CHLAY == "Y"), "Voluntary": vol,
               **{n: vol & (d[c] == "Y") for c, n in R.items()}}


def main():
    ref = load(2023)[0]
    mix = ref.groupby("band").w.sum() / ref.w.sum()
    rows = []
    for y in sorted(WINDOW):
        d, ev = load(y)
        neff = d.w.sum() ** 2 / (d.w ** 2).sum()
        ws = d.w / d.groupby("band").w.transform("sum") * d.band.map(mix)
        for name, e in ev.items():
            p, s = np.average(e, weights=d.w), np.average(e, weights=ws)
            f = lambda r: 100 * (1 - (1 - r) ** (24 / WINDOW[y]))
            rows.append(dict(year=y, months=WINDOW[y], measure=name, n=len(d), raw=100 * p, rate24=f(p), std24=f(s),
                             moe90=164.5 * np.sqrt(p * (1 - p) / neff)))
    t = pd.DataFrame(rows).round(2)
    t.to_csv(Path(__file__).with_name("nscg_leaving_rates.csv"), index=False)
    for v in ("rate24", "std24", "moe90"):
        print(v); print(t.pivot(index="measure", columns="year", values=v).to_string())
    sh = t.pivot(index="year", columns="measure", values="raw")
    print("pay as % of voluntary switchers", (100 * sh["Pay/promotion"] / sh["Voluntary"]).round(1).to_dict())
    print("n", t.groupby("year").n.first().to_dict())


if __name__ == "__main__":
    main()
```

### `leaving_rates_chart.py`

```python
"""Chart: share of working US college graduates who changed employer within two years, by reason, 2008-10 to 2021-23.

DATA. National Survey of College Graduates public use files 2010, 2013, 2015, 2017, 2019, 2021 and 2023 (NSF/NCSES).
https://ncses.nsf.gov/explore-data/microdata/national-survey-college-graduates
METHOD. See nscg_leaving_rates.py, which computes nscg_leaving_rates.csv (plotted column: rate24). Denominator: everyone
working in both reference weeks. Each reason line: changed employer, was not laid off or retired, and said yes to that
reason. "Laid off": changed employer and marked laid off or job terminated.
"""
import subprocess
import sys
from pathlib import Path
import pandas as pd
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
OUT, WM = NOTES / "Unwatermarked graphs/leaving_rates_by_reason.png", NOTES / "leaving_rates_by_reason_wm.png"
END = {2010: 2010.75, 2013: 2013.08, 2015: 2015.08, 2017: 2017.08, 2019: 2019.08, 2021: 2021.08, 2023: 2023.08}
TICK = {2010: "2008–10", 2013: "2010–13", 2015: "2013–15", 2017: "2015–17", 2019: "2017–19", 2021: "2019–21", 2023: "2021–23"}
LABEL = {"Pay/promotion": "Pay or promotion", "Working conditions": "Working conditions", "Location": "Location",
         "Career interests": "Career interests", "Family": "Family", "Laid off": "Laid off"}


def main():
    d = pd.read_csv(HERE / "nscg_leaving_rates.csv")
    t = d.pivot(index="year", columns="measure", values="rate24")
    n = d.groupby("year").n.first().sum()
    x = [END[y] for y in t.index]
    pb.apply()
    fig = plt.figure(figsize=(12, 8.4), dpi=200)
    L = 0.045
    fig.text(L, 0.952, "The share of graduates leaving jobs for better pay has more than doubled since 2010", size=19,
             weight=700, va="center")
    fig.text(L, 0.908, "Share of working US college graduates who changed employer within two years, by reason given. "
             "Multiple reasons allowed.", size=12, color=pb.INK2, va="center")
    ax = fig.add_axes([0.075, 0.165, 0.72, 0.685])
    for k, lab in LABEL.items():
        pay, lay = k == "Pay/promotion", k == "Laid off"
        c = pb.RED if pay else pb.NAVY if lay else pb.GRAYS[0]
        ax.plot(x, t[k], color=c, lw=3.4 if pay else 2.4 if lay else 1.7, ls=(0, (5, 2)) if lay else "-", marker="o",
                ms=8 if pay else 5.5, mec=pb.SURFACE, mew=1.3, zorder=5 if pay else 3, clip_on=False)
        dy = {"Family": .22, "Laid off": -.22}.get(k, 0)
        ax.text(x[-1] + .28, t[k].iloc[-1] + dy, f"{lab}  {t[k].iloc[-1]:.0f}%", va="center", size=13 if pay else 12,
                weight=700 if pay or lay else 400, color=pb.INK if pay or lay else pb.INK2)
    for xi, v in list(zip(x, t["Pay/promotion"]))[:-1]:
        ax.text(xi - (.22 if 2021 < xi < 2022 else 0), v + .5, f"{v:.0f}%", ha="center", weight=700, size=12)
    ax.set_xlim(2010.3, 2023.1)
    ax.set_ylim(0, 14.5)
    ax.set_yticks([0, 5, 10], ["0%", "5%", "10%"], size=11)
    ax.set_xticks(x, [TICK[y] for y in t.index], size=11.5)
    fig.text(L, 0.062, f"Source: National Survey of College Graduates, seven surveys 2010–2023 (NSF), {n:,} responses, weighted. "
             "Covers people working at both the start and end of each period.\n2010–13 covered 28 months and is rescaled to 24. "
             "Reasons exclude people who were laid off or retired. The survey asks about pay and promotion as one option.",
             size=9.2, color=pb.MUTED, va="center", linespacing=1.5)
    fig.savefig(OUT)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(OUT), str(WM)], check=True)


if __name__ == "__main__":
    main()
```
