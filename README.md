# MLB Player Evaluation & Acquisition Strategy

**Max Alexander | December 2026 | SABR Analytics Certification, Level One**

A historical front-office case study evaluating two first basemen and two starting pitchers. The objective is to recommend one acquisition at each position based on performance, consistency, overall value and risk.

## Executive recommendation

- **First base: Anthony Rizzo** (2013–2016) over José Abreu (2016–2019). Rizzo combines a stronger latest-season offensive profile, better plate discipline and greater defensive value, with a six-year age advantage at the evaluation point.
- **Starting pitcher: Kyle Hendricks** (2016–2019) over Jon Lester (2015–2018). Hendricks limits walks and baserunners more effectively and leads across all three latest-season WAR models, despite Lester’s lower ERA and greater durability.

## Position player evaluation

| Latest season | Rizzo | Abreu |
|---|---:|---:|
| Age | 26 | 32 |
| OPS | .928 | .834 |
| wRC+ | 145 | 115 |
| BB% | 10.9% | 5.2% |
| K% | 16.0% | 21.9% |
| DRS | 13 | -3 |
| OAA | 3 | -7 |
| fWAR / bWAR / WARP | 4.9 / 5.8 / 5.1 | 1.7 / 2.5 / 1.3 |

Rizzo’s latest-season wRC+ is 30 points higher, and his advantage in both walk and strikeout rates supports a stronger plate-discipline profile. His defensive metrics and all three valuation models reinforce the recommendation. Abreu does lead in latest-season home runs (33 vs. 32) and RBI (123 vs. 109), but RBI are influenced by opportunities created by teammates.

![Latest-season hitter WAR](visualizations/hitter_war.png)

![Historical OPS](visualizations/hitter_ops_trend.png)

## Starting pitcher evaluation

| Latest season | Hendricks | Lester |
|---|---:|---:|
| Age | 29 | 34 |
| ERA | 3.46 | 3.32 |
| FIP | 3.61 | 4.39 |
| WHIP | 1.130 | 1.310 |
| K/BB | 4.69 | 2.33 |
| Opponent OPS | .687 | .733 |
| fWAR / bWAR / WARP | 4.1 / 3.9 / 3.2 | 1.8 / 3.0 / 1.2 |

Hendricks recorded 150 strikeouts and 32 walks compared with Lester’s 149 strikeouts and 64 walks. His lower FIP and WHIP support the recommendation even though Lester's ERA is lower. Lester made 32 starts in each of his four seasons (128 total vs. 117), a meaningful durability advantage. Hendricks’ ERA rose from 2.13 to 3.46 over his window, warranting further investigation.

![ERA vs FIP](visualizations/pitcher_era_fip.png)

![Latest-season pitcher WAR](visualizations/pitcher_war.png)

## Methodology and limitations

Compare the latest season and four-season historical windows; calculate BB% and K% as counts divided by plate appearances, and K/BB as strikeouts divided by walks. Evaluate FanGraphs fWAR, Baseball-Reference bWAR and Baseball Prospectus WARP separately; they are alternative models, not additive measures. Use supplied rounded values. Each player's window ends in a different calendar year, so this is not a same-season comparison. Age is a qualitative consideration, not a forecast. Salary, contract terms, medical history, team fit and future projections are unavailable; this is not a complete financial or scouting evaluation.

## Files

- [Acquisition brief (PDF)](Acquisition_Brief.pdf) — concise decision memo.
- [Analysis workbook (Excel)](Player_Analysis.xlsx) — selected historical inputs, derived rates and four-season WAR totals.
- [Visualizations](visualizations/) — four charts.

## Sources and attribution

Original written recommendations by Max Alexander, SABR Analytics Certification Level One (December 2026). Data supplied in SABR Module 13 Position Player Comparison Data and Module 14 Pitcher Comparison Data; original course workbooks and submitted papers are not included. Valuation measures are attributed to FanGraphs, Baseball-Reference and Baseball Prospectus as identified in the course materials; the source sites were not independently queried. Portfolio formatting, summary, workbook and charts were prepared with AI assistance from the author's submitted analysis and supplied data; review and validate before presenting. Educational historical case study, not an official MLB club analysis. Confirm course and data-provider publication permissions before making this repository public.
