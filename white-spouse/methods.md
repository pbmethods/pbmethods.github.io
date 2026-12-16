# Who marries white Americans, by race and sex

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/white-spouse/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `white_spouse_by_race.py`

```text
Share of married Americans of each race/ethnicity whose spouse is non-Hispanic white, by sex.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet
copy in notebooks/us_public_data/acs_full/persons/). ~2.0M opposite-sex married couples.

Couples: the ACS only records relationships to the householder, so a couple is a householder
(RELSHIPP 20) plus their opposite-sex spouse (RELSHIPP 21) in the same household (SERIALNO, year).
Married couples where neither partner is the householder (e.g. living with parents) are missed;
same-sex spouses (RELSHIPP 23) are excluded. Each spouse is counted once as "ego", so a white man
with an Asian wife counts toward "white men" and toward "Asian women".

Race/ethnicity: mutually exclusive groups. Hispanic of any race (HISP != 1) first; the rest by RAC1P:
non-Hispanic white (1), Black (2), AIAN (3-5), Asian (6), NHPI (7), some other race (8), two or more
races (9). "White spouse" means a non-Hispanic white spouse.

Measure: weighted share (person weight PWGTP of the ego) of married egos in each race x sex cell whose
spouse is non-Hispanic white.
  Panel A: all married couples.
  Panel B: newlyweds, egos who married in the 12 months before the survey (MARHM == 1).
  Panel C: all married couples, US-born egos only (NATIVITY == 1); immigrants often arrive
           already married to someone from their origin country, which drags the all-couples rate down.
NHPI and "some other race" are computed and saved to the CSV but not charted (newlywed cells of
~60-250 people). Pooling three years keeps the smallest charted cell above ~300 people.

Output: chart in the Substack Notes folder (watermarked copy via ~/_watermark/watermark.py 7) and
white_spouse_by_race.csv with shares and unweighted n for every cell.
```

## Results

### `white_spouse_by_race.csv`

| panel | race | sex | pct | n |
|---|---|---|---|---|
| All married couples | AIAN | Men | 44.483 | 10866 |
| All married couples | AIAN | Women | 44.207 | 11090 |
| All married couples | Asian | Men | 6.717 | 121907 |
| All married couples | Asian | Women | 17.582 | 145635 |
| All married couples | Black | Men | 9.921 | 104762 |
| All married couples | Black | Women | 5.347 | 93801 |
| All married couples | Hispanic | Men | 17.111 | 224559 |
| All married couples | Hispanic | Women | 19.849 | 235136 |
| All married couples | Multiracial | Men | 46.374 | 62711 |
| All married couples | Multiracial | Women | 48.935 | 65244 |
| All married couples | NHPI | Men | 24.158 | 2203 |
| All married couples | NHPI | Women | 22.385 | 2087 |
| All married couples | Other | Men | 9.552 | 8307 |
| All married couples | Other | Women | 11.659 | 8322 |
| All married couples | White | Men | 90.419 | 1479279 |
| All married couples | White | Women | 92.106 | 1453279 |
| Newlyweds (married in the past year) | AIAN | Men | 47.601 | 304 |
| Newlyweds (married in the past year) | AIAN | Women | 37.911 | 309 |
| Newlyweds (married in the past year) | Asian | Men | 14.078 | 2581 |
| Newlyweds (married in the past year) | Asian | Women | 27.223 | 3328 |
| Newlyweds (married in the past year) | Black | Men | 16.713 | 2994 |
| Newlyweds (married in the past year) | Black | Women | 11.771 | 2534 |
| Newlyweds (married in the past year) | Hispanic | Men | 22.202 | 7906 |
| Newlyweds (married in the past year) | Hispanic | Women | 26.171 | 8381 |
| Newlyweds (married in the past year) | Multiracial | Men | 50.120 | 2136 |
| Newlyweds (married in the past year) | Multiracial | Women | 52.321 | 2215 |
| Newlyweds (married in the past year) | NHPI | Men | 40.599 | 64 |
| Newlyweds (married in the past year) | NHPI | Women | 22.769 | 64 |
| Newlyweds (married in the past year) | Other | Men | 19.390 | 254 |
| Newlyweds (married in the past year) | Other | Women | 20.313 | 250 |
| Newlyweds (married in the past year) | White | Men | 83.681 | 34445 |
| Newlyweds (married in the past year) | White | Women | 86.069 | 33603 |
| US-born, all married couples | AIAN | Men | 44.928 | 10691 |
| US-born, all married couples | AIAN | Women | 44.637 | 10871 |
| US-born, all married couples | Asian | Men | 19.229 | 19795 |
| US-born, all married couples | Asian | Women | 29.500 | 22821 |
| US-born, all married couples | Black | Men | 10.922 | 86409 |
| US-born, all married couples | Black | Women | 5.400 | 77224 |
| US-born, all married couples | Hispanic | Men | 29.512 | 108452 |
| US-born, all married couples | Hispanic | Women | 30.773 | 118336 |
| US-born, all married couples | Multiracial | Men | 50.735 | 55143 |
| US-born, all married couples | Multiracial | Women | 52.809 | 56885 |
| US-born, all married couples | NHPI | Men | 30.540 | 1537 |
| US-born, all married couples | NHPI | Women | 28.354 | 1425 |
| US-born, all married couples | Other | Men | 9.367 | 6385 |
| US-born, all married couples | Other | Women | 8.587 | 6014 |
| US-born, all married couples | White | Men | 90.486 | 1411092 |
| US-born, all married couples | White | Women | 92.131 | 1386937 |

_Every 1th row of 48 shown; full file: [white_spouse_by_race.csv](white_spouse_by_race.csv)._

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `white_spouse_by_race.py`

```python
"""Share of married Americans of each race/ethnicity whose spouse is non-Hispanic white, by sex.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet
copy in notebooks/us_public_data/acs_full/persons/). ~2.0M opposite-sex married couples.

Couples: the ACS only records relationships to the householder, so a couple is a householder
(RELSHIPP 20) plus their opposite-sex spouse (RELSHIPP 21) in the same household (SERIALNO, year).
Married couples where neither partner is the householder (e.g. living with parents) are missed;
same-sex spouses (RELSHIPP 23) are excluded. Each spouse is counted once as "ego", so a white man
with an Asian wife counts toward "white men" and toward "Asian women".

Race/ethnicity: mutually exclusive groups. Hispanic of any race (HISP != 1) first; the rest by RAC1P:
non-Hispanic white (1), Black (2), AIAN (3-5), Asian (6), NHPI (7), some other race (8), two or more
races (9). "White spouse" means a non-Hispanic white spouse.

Measure: weighted share (person weight PWGTP of the ego) of married egos in each race x sex cell whose
spouse is non-Hispanic white.
  Panel A: all married couples.
  Panel B: newlyweds, egos who married in the 12 months before the survey (MARHM == 1).
  Panel C: all married couples, US-born egos only (NATIVITY == 1); immigrants often arrive
           already married to someone from their origin country, which drags the all-couples rate down.
NHPI and "some other race" are computed and saved to the CSV but not charted (newlywed cells of
~60-250 people). Pooling three years keeps the smallest charted cell above ~300 people.

Output: chart in the Substack Notes folder (watermarked copy via ~/_watermark/watermark.py 7) and
white_spouse_by_race.csv with shares and unweighted n for every cell.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd
import pyarrow.dataset as ds

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
D = HERE.parent / "us_public_data/acs_full/persons"
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
NAME = "white_spouse_by_race"
YEARS = (2022, 2023, 2024)
RACE = {1: "White", 2: "Black", 3: "AIAN", 4: "AIAN", 5: "AIAN", 6: "Asian", 7: "NHPI",
        8: "Other", 9: "Multiracial"}


def load():
    cols = ["SERIALNO", "RELSHIPP", "SEX", "HISP", "RAC1P", "PWGTP", "MARHM", "NATIVITY"]
    parts = []
    for y in YEARS:
        t = ds.dataset(D / f"year={y}").to_table(
            columns=cols, filter=ds.field("RELSHIPP").isin(["20", "21"])).to_pandas()
        t["year"] = y
        parts.append(t)
    d = pd.concat(parts)
    for c in cols[1:]:
        d[c] = pd.to_numeric(d[c])
    d["race"] = d.RAC1P.map(RACE)
    d.loc[d.HISP != 1, "race"] = "Hispanic"
    h = d[d.RELSHIPP == 20].set_index(["year", "SERIALNO"])
    s = d[d.RELSHIPP == 21].set_index(["year", "SERIALNO"])
    c = h.join(s, lsuffix="_h", rsuffix="_s", how="inner")
    c = c[c.SEX_h != c.SEX_s]
    egos = [pd.DataFrame({"race": c[f"race_{a}"], "sex": c[f"SEX_{a}"].map({1: "Men", 2: "Women"}),
                          "white_sp": c[f"race_{b}"] == "White", "w": c[f"PWGTP_{a}"],
                          "new": c[f"MARHM_{a}"] == 1, "usborn": c[f"NATIVITY_{a}"] == 1})
            for a, b in (("h", "s"), ("s", "h"))]
    return pd.concat(egos), len(c)


def shares(p):
    p = p.assign(ww=p.w * p.white_sp)
    t = p.groupby(["race", "sex"]).agg(n=("w", "size"), w=("w", "sum"), ww=("ww", "sum"))
    t["pct"] = 100 * t.ww / t.w
    return t[["pct", "n"]]


def main():
    p, ncouples = load()
    panels = {"All married couples": p, "Newlyweds (married in the past year)": p[p.new],
              "US-born, all married couples": p[p.usborn]}
    res = pd.concat({k: shares(v) for k, v in panels.items()}, names=["panel"]).reset_index()
    res.to_csv(HERE / f"{NAME}.csv", index=False)
    print(f"{ncouples:,} couples")
    print(res.pivot_table(index="race", columns=["panel", "sex"], values="pct").round(1).to_string())

    pb.apply()
    order = ["Multiracial", "AIAN", "Hispanic", "Asian", "Black"]
    labels = {"AIAN": "American Indian /\nAlaska Native", "Multiracial": "Two or more races"}
    fig, axes = plt.subplots(1, 3, figsize=(13, 6.2), sharey=True)
    fig.subplots_adjust(left=0.13, right=0.98, top=0.78, bottom=0.12, wspace=0.12)
    bh = 0.38
    for i, (ax, (title, _)) in enumerate(zip(axes, panels.items())):
        r = res[res.panel == title].set_index(["race", "sex"]).pct
        for j, race in enumerate(order):
            for k, (sex, col) in enumerate((("Women", pb.NAVY), ("Men", pb.GRAYS[0]))):
                v = r[(race, sex)]
                y = j - bh / 2 + k * bh
                ax.barh(y, v, height=bh * 0.92, color=col)
                ax.text(v + 1, y, f"{v:.0f}%", va="center", fontsize=10, fontweight=700, color=pb.INK)
        ax.set_title(f"{'ABC'[i]}  {title}", loc="left", fontsize=12, fontweight=700)
        ax.set_xlim(0, 62)
        ax.set_xticks([0, 20, 40, 60])
        ax.xaxis.set_major_formatter(lambda x, _: f"{x:.0f}%")
        ax.grid(axis="x", color=pb.GRID, lw=0.6)
        ax.grid(axis="y", visible=False)
        ax.tick_params(axis="y", length=0)
        ax.set_yticks(range(len(order)), [labels.get(o, o) for o in order])
        ax.invert_yaxis()
    # direct legend in panel A
    r0 = res[res.panel == "All married couples"].set_index(["race", "sex"]).pct
    axes[0].text(r0[("Multiracial", "Women")] + 8, -bh / 2, "Women", va="center", fontsize=10,
                 color=pb.NAVY, fontweight=700)
    axes[0].text(r0[("Multiracial", "Men")] + 8, bh / 2, "Men", va="center", fontsize=10,
                 color=pb.GRAYS[1], fontweight=700)

    fig.text(0.13, 0.93, "Asian women marry white men far more than Asian men marry white women; "
             "for Black Americans it's reversed", fontsize=15.5, fontweight=700, ha="left")
    fig.text(0.13, 0.875, "Share of married people in each group whose spouse is non-Hispanic white, "
             "by sex", fontsize=11.5, color=pb.INK2, ha="left")
    fig.text(0.13, 0.03, "Source: American Community Survey PUMS 2022–2024 pooled, "
             f"{ncouples / 1e6:.1f}M opposite-sex householder–spouse couples, person-weighted. "
             "Groups are mutually exclusive; Hispanic of any race.\nNewlyweds = married in the 12 months "
             "before the survey. Pacific Islander and 'some other race' omitted (small samples).",
             fontsize=8.5, color=pb.MUTED, ha="left")
    png = OUT / "Unwatermarked graphs" / f"{NAME}.png"
    fig.savefig(png, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(png),
                    str(OUT / f"{NAME}_wm.png")], check=True)


if __name__ == "__main__":
    main()
```
