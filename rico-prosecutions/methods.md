# Federal RICO and VICAR prosecutions by fiscal year, FY1996-2026 (FJC Integrated Database)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-14.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/rico-prosecutions/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `fjc_idb_to_parquet.py`

```text
Convert the FJC Integrated Database (IDB) criminal-defendant text files to parquet.

Source: Federal Judicial Center, https://www.fjc.gov/research/idb
  - cr70to95.txt  (SY1970-FY1995, terminated defendants; AO 4-digit offense codes only)
  - cr96on.txt    (FY1996-present fiscal-year snapshots: one record per defendant filed,
                   terminated, or pending in each FY; title/section of the 5 most severe charges)
Both are tab-delimited. Every column is kept as a string; cast downstream as needed.

Output: notebooks/us_public_data/fjc_idb/
  - cr70to95.parquet
  - cr96on/FISCALYR=YYYY/*.parquet  (hive-partitioned)
```

### `rico_filings_fjc.py`

```text
Federal RICO and VICAR prosecutions by fiscal year, FY1996-present, from the FJC Integrated Database.

Data: Federal Judicial Center Integrated Database (IDB), criminal defendants FY1996-present
(https://www.fjc.gov/research/idb; local parquet at notebooks/us_public_data/fjc_idb/cr96on, built by
notebooks/fjc_idb_to_parquet.py). The IDB is the Administrative Office of the U.S. Courts' defendant-level
case data. Each fiscal-year snapshot holds one record per defendant filed, terminated or pending that year.

Unit: defendants newly filed in a fiscal year (Oct 1-Sep 30), CTFIL == 1: new filings excluding
inter-district transfers, the definition behind the AO's published D tables. Each defendant counts
once per year. Case counts are distinct district-office-docket combinations with at least one such
defendant.

Charge: the AO records the five most severe filing charges per defendant (FTITLE1-FTITLE5, ranked by
the AO's severity code, which follows the statutory maximum). A defendant counts as charged under a
statute if it appears in ANY of those five (the headline series); "lead" columns use FTITLE1 only.
Lead charge undercounts RICO badly: drug and murder counts carry higher maximums than RICO's 20 years,
so RICO is the lead charge for only ~35% of RICO-charged defendants, and that share fell over time.
Title and section are parsed from the charge string, which comes in a legacy format ("18.1962D-N") and
a CM/ECF format ("18:1962-7480.F"):
  - RICO:  18 U.S.C. 1962 (prohibited activities, incl. 1962(d) conspiracy) or 1963 (penalties,
           sometimes cited as the charge)
  - VICAR: 18 U.S.C. 1959 (violent crimes in aid of racketeering)
A defendant charged under both counts in both series. No 18 U.S.C. 1961 or 1964-1968 charges appear.
All defendants filed (any offense) are kept as the denominator for per-10,000 rates.

Pre-1996 data (cr70to95) carry only AO offense codes, not statutes. In FY1996-2004, where both
exist, AO code 7480 captures about half of RICO lead charges and is about 75% RICO, and in 1970-74
it already holds 80-150 terminations a year, so the pre-1996 file can't identify RICO and isn't used.

Output: rico_vicar_by_fy.csv (one row per fiscal year).
```

### `rico_chart.py`

```text
Chart: federal RICO and VICAR defendants and cases filed per fiscal year, FY1996-2026.

Reads rico_vicar_by_fy.csv from rico_filings_fjc.py (FJC Integrated Database, criminal defendants;
see that script's docstring for the full method). Panel A: defendants newly filed with a RICO
(18 U.S.C. 1962/1963) or VICAR (18 U.S.C. 1959) count among their five most severe filing charges.
Panel B: distinct cases (district-office-docket) with at least one such defendant. A defendant or
case charged under both statutes appears in both lines. Fiscal years run Oct 1-Sep 30.
```

## Results

### `rico_vicar_by_fy.csv`

| fy | all_defendants | rico_defendants | rico_cases | rico_lead_defendants | vicar_defendants | vicar_cases | vicar_lead_defendants | rico_per_10k | vicar_per_10k |
|---|---|---|---|---|---|---|---|---|---|
| 1996 | 66896 | 348 | 97 | 150 | 164 | 53 | 78 | 52.000 | 24.500 |
| 1997 | 69437 | 321 | 96 | 134 | 152 | 53 | 69 | 46.200 | 21.900 |
| 1998 | 78287 | 376 | 96 | 192 | 171 | 61 | 89 | 48.000 | 21.800 |
| 1999 | 80116 | 309 | 82 | 153 | 109 | 45 | 22 | 38.600 | 13.600 |
| 2000 | 83303 | 343 | 103 | 139 | 90 | 48 | 40 | 41.200 | 10.800 |
| 2001 | 82665 | 263 | 61 | 93 | 80 | 29 | 48 | 31.800 | 9.700 |
| 2002 | 87784 | 415 | 87 | 212 | 195 | 38 | 35 | 47.300 | 22.200 |
| 2003 | 92134 | 383 | 71 | 199 | 112 | 45 | 54 | 41.600 | 12.200 |
| 2004 | 92697 | 303 | 73 | 139 | 143 | 41 | 58 | 32.700 | 15.400 |
| 2005 | 91632 | 450 | 76 | 159 | 224 | 57 | 99 | 49.100 | 24.400 |
| 2006 | 87699 | 314 | 71 | 173 | 70 | 36 | 45 | 35.800 | 8.000 |
| 2007 | 88780 | 278 | 62 | 97 | 130 | 42 | 87 | 31.300 | 14.600 |
| 2008 | 91866 | 329 | 46 | 150 | 99 | 35 | 48 | 35.800 | 10.800 |
| 2009 | 97529 | 588 | 63 | 130 | 315 | 38 | 126 | 60.300 | 32.300 |
| 2010 | 99939 | 519 | 71 | 141 | 280 | 59 | 127 | 51.900 | 28.000 |
| 2011 | 102617 | 619 | 88 | 228 | 236 | 56 | 101 | 60.300 | 23.000 |
| 2012 | 93818 | 657 | 94 | 162 | 274 | 69 | 103 | 70.000 | 29.200 |
| 2013 | 90992 | 484 | 69 | 139 | 181 | 47 | 64 | 53.200 | 19.900 |
| 2014 | 81002 | 525 | 69 | 118 | 195 | 48 | 88 | 64.800 | 24.100 |
| 2015 | 79834 | 547 | 64 | 141 | 172 | 52 | 69 | 68.500 | 21.500 |
| 2016 | 77152 | 859 | 96 | 235 | 256 | 67 | 112 | 111.300 | 33.200 |
| 2017 | 76822 | 629 | 102 | 214 | 222 | 94 | 86 | 81.900 | 28.900 |
| 2018 | 86950 | 517 | 105 | 120 | 340 | 89 | 164 | 59.500 | 39.100 |
| 2019 | 92485 | 342 | 89 | 113 | 203 | 71 | 100 | 37.000 | 21.900 |
| 2020 | 73740 | 313 | 85 | 87 | 185 | 68 | 84 | 42.400 | 25.100 |
| 2021 | 74328 | 411 | 95 | 157 | 188 | 64 | 87 | 55.300 | 25.300 |
| 2022 | 68315 | 299 | 67 | 78 | 167 | 51 | 71 | 43.800 | 24.400 |
| 2023 | 66027 | 257 | 65 | 71 | 163 | 63 | 63 | 38.900 | 24.700 |
| 2024 | 69673 | 220 | 58 | 100 | 101 | 30 | 49 | 31.600 | 14.500 |
| 2025 | 79029 | 291 | 89 | 113 | 160 | 54 | 87 | 36.800 | 20.200 |
| 2026 | 84342 | 364 | 81 | 144 | 183 | 48 | 95 | 43.200 | 21.700 |

## Notes and caveats

# Caveats: federal RICO and VICAR prosecutions, FY1996–2026

- **Federal only.** State RICO statutes (e.g. Georgia's) have no national data and aren't included.
  Civil RICO suits aren't included either.
- **Five charges per defendant.** The courts report only a defendant's five most severe filing
  charges. A RICO or VICAR count ranked sixth or lower is missed, so these are slight undercounts.
- **Lead charge vs any charge.** RICO carries a 20-year maximum, below most drug-trafficking and
  murder counts, so it's the most severe charge for only about a third of RICO-charged defendants.
  That share fell from about 46% in the late 1990s to about 28% in the 2010s. Counting by lead charge
  alone would show a flat trend and hide the 2010s rise. The CSV has both versions
  (`*_lead_defendants`).
- **Defendants are lumpy.** A single gang or mob indictment can name dozens of defendants, so
  year-to-year swings in panel A can come from a handful of cases. The case count in panel B is the
  steadier measure of how often prosecutors bring these charges.
- **Filing year, not outcome.** These count charges filed, not convictions. Many RICO counts are
  dismissed or pleaded down.
- **Overlap.** A defendant charged under both RICO and VICAR appears in both lines.
- **No pre-1996 series.** The 1970–1995 IDB file records only the AO's grouped offense codes, not
  statutes, and those codes don't separate RICO cleanly: code 7480 catches about half of RICO lead
  charges in 1996–2004 and was already in heavy use in 1970–74, before RICO prosecutions began in
  earnest.
- **Snapshot data.** Each fiscal year's record is the one the AO used for that year's published
  tables. The FJC notes that roughly 100 defendants a year can be missing from these snapshots
  because their records reached the AO late.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `fjc_idb_to_parquet.py`

```python
"""Convert the FJC Integrated Database (IDB) criminal-defendant text files to parquet.

Source: Federal Judicial Center, https://www.fjc.gov/research/idb
  - cr70to95.txt  (SY1970-FY1995, terminated defendants; AO 4-digit offense codes only)
  - cr96on.txt    (FY1996-present fiscal-year snapshots: one record per defendant filed,
                   terminated, or pending in each FY; title/section of the 5 most severe charges)
Both are tab-delimited. Every column is kept as a string; cast downstream as needed.

Output: notebooks/us_public_data/fjc_idb/
  - cr70to95.parquet
  - cr96on/FISCALYR=YYYY/*.parquet  (hive-partitioned)
"""
import sys
from pathlib import Path

import polars as pl

ROOT = Path(__file__).resolve().parent / "us_public_data" / "fjc_idb"
RAW = ROOT / "raw"


def read(path):
    return pl.scan_csv(path, separator="\t", infer_schema=False, quote_char=None,
                       encoding="utf8-lossy", truncate_ragged_lines=True)


def main():
    old = read(RAW / "cr70to95.txt").with_columns(pl.all().str.strip_chars())
    old.sink_parquet(ROOT / "cr70to95.parquet")
    print("cr70to95:", pl.scan_parquet(ROOT / "cr70to95.parquet").select(pl.len()).collect().item())

    new = read(RAW / "cr96on.txt").with_columns(pl.all().str.strip_chars()).collect(engine="streaming")
    out = ROOT / "cr96on"
    new.write_parquet(out, partition_by="FISCALYR")
    print("cr96on:", new.height, "rows,", new["FISCALYR"].n_unique(), "fiscal years")


if __name__ == "__main__":
    sys.exit(main())
```

### `rico_filings_fjc.py`

```python
"""Federal RICO and VICAR prosecutions by fiscal year, FY1996-present, from the FJC Integrated Database.

Data: Federal Judicial Center Integrated Database (IDB), criminal defendants FY1996-present
(https://www.fjc.gov/research/idb; local parquet at notebooks/us_public_data/fjc_idb/cr96on, built by
notebooks/fjc_idb_to_parquet.py). The IDB is the Administrative Office of the U.S. Courts' defendant-level
case data. Each fiscal-year snapshot holds one record per defendant filed, terminated or pending that year.

Unit: defendants newly filed in a fiscal year (Oct 1-Sep 30), CTFIL == 1: new filings excluding
inter-district transfers, the definition behind the AO's published D tables. Each defendant counts
once per year. Case counts are distinct district-office-docket combinations with at least one such
defendant.

Charge: the AO records the five most severe filing charges per defendant (FTITLE1-FTITLE5, ranked by
the AO's severity code, which follows the statutory maximum). A defendant counts as charged under a
statute if it appears in ANY of those five (the headline series); "lead" columns use FTITLE1 only.
Lead charge undercounts RICO badly: drug and murder counts carry higher maximums than RICO's 20 years,
so RICO is the lead charge for only ~35% of RICO-charged defendants, and that share fell over time.
Title and section are parsed from the charge string, which comes in a legacy format ("18.1962D-N") and
a CM/ECF format ("18:1962-7480.F"):
  - RICO:  18 U.S.C. 1962 (prohibited activities, incl. 1962(d) conspiracy) or 1963 (penalties,
           sometimes cited as the charge)
  - VICAR: 18 U.S.C. 1959 (violent crimes in aid of racketeering)
A defendant charged under both counts in both series. No 18 U.S.C. 1961 or 1964-1968 charges appear.
All defendants filed (any offense) are kept as the denominator for per-10,000 rates.

Pre-1996 data (cr70to95) carry only AO offense codes, not statutes. In FY1996-2004, where both
exist, AO code 7480 captures about half of RICO lead charges and is about 75% RICO, and in 1970-74
it already holds 80-150 terminations a year, so the pre-1996 file can't identify RICO and isn't used.

Output: rico_vicar_by_fy.csv (one row per fiscal year).
"""
from pathlib import Path

import polars as pl

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data" / "fjc_idb" / "cr96on"
SECTIONS = {"rico": ["1962", "1963"], "vicar": ["1959"]}


def charge_is(col, sections):
    ts = pl.col(col).str.extract_groups(r"^(\d+)[.:]\s*(\d+)")
    return ((ts.struct.field("1") == "18") & ts.struct.field("2").is_in(sections)).fill_null(False)


def defendants():
    d = pl.scan_parquet(str(DATA / "**" / "*.parquet"), hive_partitioning=True)
    d = d.filter(pl.col("CTFIL") == "1").with_columns(fy=pl.col("FISCALYR").cast(pl.Int32),
                                                      case=pl.concat_str(["DISTRICT", "OFFICE", "DOCKET"], separator="-"))
    for k, secs in SECTIONS.items():
        d = d.with_columns(pl.any_horizontal([charge_is(f"FTITLE{i}", secs) for i in range(1, 6)]).alias(k),
                           charge_is("FTITLE1", secs).alias(f"{k}_lead"))
    return d


def main():
    d = defendants()
    aggs = [pl.len().alias("all_defendants")]
    for k in SECTIONS:
        aggs += [pl.col(k).sum().alias(f"{k}_defendants"),
                 pl.col("case").filter(pl.col(k)).n_unique().alias(f"{k}_cases"),
                 pl.col(f"{k}_lead").sum().alias(f"{k}_lead_defendants")]
    by = d.group_by("fy").agg(aggs).sort("fy").collect()
    by = by.with_columns([(pl.col(f"{k}_defendants") / pl.col("all_defendants") * 1e4).round(1).alias(f"{k}_per_10k")
                          for k in SECTIONS])
    by.write_csv(HERE / "rico_vicar_by_fy.csv")
    with pl.Config(tbl_rows=50, tbl_cols=20, tbl_width_chars=200):
        print(by)


if __name__ == "__main__":
    main()
```

### `rico_chart.py`

```python
"""Chart: federal RICO and VICAR defendants and cases filed per fiscal year, FY1996-2026.

Reads rico_vicar_by_fy.csv from rico_filings_fjc.py (FJC Integrated Database, criminal defendants;
see that script's docstring for the full method). Panel A: defendants newly filed with a RICO
(18 U.S.C. 1962/1963) or VICAR (18 U.S.C. 1959) count among their five most severe filing charges.
Panel B: distinct cases (district-office-docket) with at least one such defendant. A defendant or
case charged under both statutes appears in both lines. Fiscal years run Oct 1-Sep 30.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import polars as pl

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
pb.apply()
VICAR_C = pb.GRAYS[0]

df = pl.read_csv(HERE / "rico_vicar_by_fy.csv")
fy = df["fy"].to_list()

fig, axs = plt.subplots(1, 2, figsize=(14, 6.6), gridspec_kw=dict(width_ratios=[3, 2], wspace=0.32))
fig.subplots_adjust(left=0.06, right=0.91, top=0.76, bottom=0.17)
fig.text(0.04, 0.95, "Federal RICO prosecutions doubled in the 2010s, then fell back",
         fontsize=21, fontweight="bold", ha="left")
fig.text(0.04, 0.905, "Defendants and cases filed in federal district courts each fiscal year with a RICO or VICAR "
         "(violent crimes in aid of racketeering) charge.\nThe 2010s rise came from bigger indictments, not more of them.",
         fontsize=12.5, color=pb.INK2, ha="left", va="top", linespacing=1.4)

panels = [("A  Defendants charged", "defendants", axs[0]), ("B  Cases", "cases", axs[1])]
for title, unit, ax in panels:
    r, v = df[f"rico_{unit}"].to_list(), df[f"vicar_{unit}"].to_list()
    ax.plot(fy, r, color=pb.NAVY, lw=2.4)
    ax.plot(fy, v, color=VICAR_C, lw=2.4)
    ax.set_title(title, loc="left", fontsize=13.5, fontweight="bold", pad=12)
    ax.set_xlim(1995.5, 2026.5)
    ax.set_ylim(0, None)
    ax.set_xticks([1996, 2001, 2006, 2011, 2016, 2021, 2026])
    ax.tick_params(labelsize=11)
    ax.tick_params(axis="x", pad=8)
    ax.tick_params(axis="y", pad=6)
    for vals, name in [(r, "RICO"), (v, "VICAR")]:
        ax.annotate(f"{name}  {vals[-1]}", (fy[-1], vals[-1]), xytext=(6, 0), textcoords="offset points",
                    va="center", fontsize=11.5, fontweight="bold", color=pb.INK, annotation_clip=False)
axs[0].set_ylim(0, 950)
axs[1].set_ylim(0, 115)
i16 = fy.index(2016)
axs[0].annotate(f"{df['rico_defendants'][i16]} in FY2016", (2016, df["rico_defendants"][i16]), xytext=(-10, 4),
                textcoords="offset points", ha="right", fontsize=11, color=pb.INK2)

fig.text(0.04, 0.035,
         "Source: Federal Judicial Center Integrated Database, criminal defendants FY1996–2026 (FY = Oct–Sep). New filings, "
         "excluding inter-district transfers. A defendant counts if RICO (18 U.S.C. §1962/1963) or VICAR (§1959)\n"
         "is among their five most severe filing charges, which is all the courts report; one charged under both counts "
         "in both lines. Cases = distinct dockets with at least one such defendant. Data before FY1996 lack statute codes.",
         fontsize=9, color=pb.MUTED, ha="left", va="bottom", linespacing=1.45)

out = NOTES / "Unwatermarked graphs" / "rico_prosecutions.png"
wm = NOTES / "rico_prosecutions_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print(wm)
```
