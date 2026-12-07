# MLB Player Acquisition Strategy: A Blind Statistical Evaluation

**Max Alexander | December 2026 | SABR Analytics Certification, Level One**

A historical, hypothetical front-office case study evaluating two first basemen and two starting pitchers. The objective was to recommend one acquisition at each position based on performance, consistency, overall value and risk.

## Blind evaluation methodology

The original assignment withheld candidate identities until after the evaluation. I assessed the supplied statistical profiles as Position Player A/B and Pitcher A/B without knowing their names, reducing the influence of player reputation. The candidate labels used below preserve that original decision-making context; the identities are disclosed only after the analysis. This was an anonymized coursework exercise, not a controlled experiment measuring bias.

## Executive recommendation

- **First base: Position Player A** over Position Player B. Position Player A combines a stronger latest-season offensive profile, better plate discipline and greater defensive value, with a six-year age advantage at the evaluation point.
- **Starting pitcher: Pitcher A** over Pitcher B. Pitcher A limits walks and baserunners more effectively and leads across all three latest-season WAR models, despite Pitcher B’s lower ERA and greater durability.

## Position player evaluation

| Latest season | Position Player A | Position Player B |
|---|---:|---:|
| Age | 26 | 32 |
| OPS | .928 | .834 |
| wRC+ | 145 | 115 |
| BB% | 10.9% | 5.2% |
| K% | 16.0% | 21.9% |
| DRS | 13 | -3 |
| OAA | 3 | -7 |
| fWAR / bWAR / WARP | 4.9 / 5.8 / 5.1 | 1.7 / 2.5 / 1.3 |

Position Player A’s latest-season wRC+ is 30 points higher, and his advantage in both walk and strikeout rates supports a stronger plate-discipline profile. His defensive metrics and all three valuation models reinforce the recommendation. Position Player B does lead in latest-season home runs (33 vs. 32) and RBI (123 vs. 109), but RBI are influenced by opportunities created by teammates.

![Latest-season hitter WAR](visualizations/hitter_war.png)

![Historical OPS](visualizations/hitter_ops_trend.png)

## Starting pitcher evaluation

| Latest season | Pitcher A | Pitcher B |
|---|---:|---:|
| Age | 29 | 34 |
| ERA | 3.46 | 3.32 |
| FIP | 3.61 | 4.39 |
| WHIP | 1.130 | 1.310 |
| K/BB | 4.69 | 2.33 |
| Opponent OPS | .687 | .733 |
| fWAR / bWAR / WARP | 4.1 / 3.9 / 3.2 | 1.8 / 3.0 / 1.2 |

Pitcher A recorded 150 strikeouts and 32 walks compared with Pitcher B’s 149 strikeouts and 64 walks. His lower FIP and WHIP support the recommendation even though Pitcher B's ERA is lower. Pitcher B made 32 starts in each of his four seasons (128 total vs. 117), a meaningful durability advantage. Pitcher A’ ERA rose from 2.13 to 3.46 over his window, warranting further investigation.

![ERA vs FIP](visualizations/pitcher_era_fip.png)

![Latest-season pitcher WAR](visualizations/pitcher_war.png)

## Methodology and limitations

Compare the latest season and four-season historical windows; calculate BB% and K% as counts divided by plate appearances, and K/BB as strikeouts divided by walks. Evaluate FanGraphs fWAR, Baseball-Reference bWAR and Baseball Prospectus WARP separately; they are alternative models, not additive measures. Use supplied rounded values. Season 1–4 denotes each candidate’s own historical window, not shared calendar years. The windows end in different years, so this is not a same-season comparison. Age is a qualitative consideration, not a forecast. Salary, contract terms, medical history, team fit and future projections are unavailable; this is not a complete financial or scouting evaluation.

## Post-evaluation identity reveal

The identities were disclosed after the original evaluation. The historical windows below are as identified in the course disclosure reproduced in the original written report.

| Anonymous candidate | Revealed identity | Historical window | Decision |
|---|---|---|---|
| Position Player A | Anthony Rizzo | 2013–2016 | Recommended |
| Position Player B | José Abreu | 2016–2019 | Not selected |
| Pitcher A | Kyle Hendricks | 2016–2019 | Recommended |
| Pitcher B | Jon Lester | 2015–2018 | Not selected |

## Files

- [Acquisition brief (PDF)](Acquisition_Brief.pdf) — concise decision memo.
- [Analysis workbook (Excel)](Player_Analysis.xlsx) — selected historical inputs, derived rates and four-season WAR totals.
- [Visualizations](visualizations/) — four charts.

## Sources and attribution

Original blind written recommendations by Max Alexander, SABR Analytics Certification Level One (December 2026). Data supplied in SABR Module 13 Position Player Comparison Data and Module 14 Pitcher Comparison Data; original course workbooks and submitted papers are not included. Valuation measures are attributed to FanGraphs, Baseball-Reference and Baseball Prospectus as identified in the course materials; the source sites were not independently queried. Portfolio formatting, summary, workbook and charts were prepared with AI assistance from the author's submitted analysis and supplied data; review and validate before presenting. Educational historical case study, not an official MLB club analysis. Confirm course and data-provider publication permissions before making this repository public.
