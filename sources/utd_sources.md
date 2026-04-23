# UTD Top 100 Business School Research Rankings — Source Log

Collected by: janhvi@out-read.com
Collection date: 2026-04-23
Purpose: Duke Fuqua benchmark vs. Top-25 U.S. business schools on research output.

## Primary sources (UTD)

| # | URL | Access Date | Snippet / What was found |
|---|-----|-------------|--------------------------|
| 1 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings | 2026-04-23 | Landing page for UTD Top 100 Business School Research Rankings (TLS cert issues via WebFetch; fetched via curl -k). Confirms 24-journal database since 1990, 5-year rolling window. |
| 2 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/index.php | 2026-04-23 | Methodology page — verbatim scoring rule: single-author = 1; n authors from different schools each get p/n; multi-affiliation author yields 1/(n*m). Lists all 24 journals with "since 1990" (most) or 1992/1999 start years. 15 June 2017 NBER/CEPR rule update documented. |
| 3 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/worldRankings | 2026-04-23 | HTML page with year-filter dropdown listing windows from 2000-2004 through 2021-2025. Used to discover AJAX endpoint (application/functions.php -> views/worldRankings/{yyyyyyyy}.php). |
| 4 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/worldRankings/20212025.php | 2026-04-23 | Full 2021-2025 WORLDWIDE ranking (top-100 primary table + archived extended 1000+ row extended table). Published March 13, 2026. Top-5: Wharton (408 papers, score 198.59), UT Dallas Jindal (330, 158.60), Columbia (323, 148.31), Harvard (296, 137.16), Chicago Booth (290, 130.40). Duke Fuqua = rank 21, 192 papers, score 89.26. |
| 5 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/worldRankings/20202024.php | 2026-04-23 | Full 2020-2024 WORLDWIDE ranking. Published March 18, 2025. Top-5: Wharton (409), UT Dallas (323), Columbia (302), Chicago Booth (297), Harvard (278). Duke Fuqua = rank 19, 199 papers, score 89.39. |
| 6 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/worldRankings/20192023.php | 2026-04-23 | Full 2019-2023 WORLDWIDE ranking (top-100). Published March 18, 2024. Top-5: Wharton (392), UT Dallas (297), Columbia (289), Harvard (279), Chicago Booth (278). Duke Fuqua = rank 14, 213 papers, score 96.86. |
| 7 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/worldRankings/20182022.php | 2026-04-23 | 2018-2022 WORLDWIDE ranking — REVISED version (original had 2022 data-entry errors; corrected March 2024). Top-5: Wharton (397), UT Dallas (278), Columbia (279), Harvard (265), Chicago Booth (274). Duke Fuqua = rank 15. |
| 8 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/worldRankings/20172021.php | 2026-04-23 | 2017-2021 WORLDWIDE ranking. Top-5: Wharton (380), NYU Stern (288), Columbia (260), Harvard (240), USC Marshall (244 at rank 6 — actual #5 is NYU Stern 288 papers after reorder). Duke Fuqua = rank 15. |
| 9 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/northRankings/20212025.php | 2026-04-23 | 2021-2025 NORTH AMERICAN ranking. Used as fallback to find Virginia Darden (rank 115 worldwide). |
| 10 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/northRankings/20202024.php | 2026-04-23 | 2020-2024 NORTH AMERICAN ranking. |
| 11 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/northRankings/20192023.php | 2026-04-23 | 2019-2023 NORTH AMERICAN ranking. |
| 12 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/northRankings/20182022.php | 2026-04-23 | 2018-2022 NORTH AMERICAN ranking (revised). |
| 13 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/views/northRankings/20172021.php | 2026-04-23 | 2017-2021 NORTH AMERICAN ranking. |
| 14 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/application/functions.php (POST option=loadWorldRankings&year=20212025) | 2026-04-23 | AJAX endpoint discovered via style.js. Returns path `views/worldRankings/20212025.php` which contains the rendered table. Works for each year option; used for all window fetches. |
| 15 | https://jsom.utdallas.edu/the-utd-top-100-business-school-research-rankings/js/style.js | 2026-04-23 | Client-side JS revealing the POST endpoint pattern (application/functions.php with option=loadWorldRankings/loadNorthRankings and year=YYYYYYYY). |

## Corroborating / supplementary sources

| # | URL | Access Date | Snippet |
|---|-----|-------------|---------|
| 16 | https://jindal.utdallas.edu/news/2026-utd-top-100-business-school-research-rankings/ | 2026-04-23 | 2026 announcement (covers 2021-2025 window). Publication date March 16, 2026. Confirms Wharton #1 for 22nd straight year and UT Dallas #2. |
| 17 | https://jindal.utdallas.edu/news/2025-utd-top-100-business-school-research-rankings/ | 2026-04-23 | 2025 announcement for 2020-2024 window with 5-year trajectory table showing Duke Fuqua slipping from 9 (2021 ranking) to 19 (2025 ranking). |
| 18 | https://ceibs.libguides.com/c.php?g=963339&p=7006250 | 2026-04-23 | CEIBS library guide listing all 24 UTD journals organized by discipline (Accounting 3, Finance 3, IS 3, International 1, Marketing 4, Management 5, Operations 4, OB 1). |
| 19 | https://managementmagazine.utdallas.edu/utd-top-100-business-school-research-rankings-show-increase-in-research-productivity-worldwide/ | 2026-04-23 | JSOM magazine story on 2017-2021 ranking; totals: top-100 combined articles = 12,651 (vs 5,766 in 2000-2004). |
| 20 | https://isom.hkust.edu.hk/sites/isom/files/UTDallas-ISOM_2020-2024.pdf | 2026-04-23 | HKUST ISOM PDF titled "UTD Top 100 World Rankings ... 2020-2024" BUT filtered to 4 IS/Ops journals (MIS Quarterly, ISR, Management Science, Operations Research). NOT the full UTD24 — useful only for the IS/Ops subset. Not used for final top-25 table. |
| 21 | https://news.utdallas.edu/business-management/wharton-tops-ut-dallas-business-school-rankings/ | 2026-04-23 | UTD news story — historical context, top-10 only. |

## Caveats & limitations captured

- Per-journal breakdowns by school (e.g. "Fuqua in Journal of Finance") are **NOT** present in the simple ranking tables. UTD exposes them via an interactive POST form at `search#rankingsByJournal`. This run scraped only the aggregate Worldwide and North American top-100 tables; per-journal Fuqua breakdown remains an open item.
- Methodology revisions: 15 June 2017 (NBER/CEPR affiliation rule) and 18 March 2020 — cross-window comparisons before and after these dates require care.
- The 2018-2022 rankings shown are the **revised** version (March 2024 republish after UTD fixed 2022 data-entry errors). An "old" archived 2018-2022 table also exists at `worldRankings#20182022-old` but was not scraped.
- Virginia Darden sits below rank 100 in the Worldwide ranking for 2021-2025 (115) and 2020-2024 (118); values come from the extended table embedded on the page, NOT the headline top-100.
- Stanford GSB typography uses two spaces ("Stanford University  (Graduate School of Business)") in UTD's HTML — initial regex missed it; fixed in second pass.
- Cornell appears as "Cornell University / Cornell Tech (Samuel Curtis Johnson Graduate School of Management...)" in the 2017-2021 file and "Cornell University (SC Johnson College of Business ...)" in later files. Broad regex `Cornell University.*Johnson` used to match both.
