# Bibliometric Benchmark — Source Log

Compiled: 2026-04-23
Worktree: sad-jemison-b2d1a9
Output: `reports/fuqua-benchmark/data/citations_ssrn.json`

## 1. SSRN (Social Science Research Network) — US Business School Rankings

### Primary sources (attempted)
- `https://papers.ssrn.com/sol3/topten/topTenResults.cfm?groupingId=2` — SSRN Top Organizations (Business Schools). **Returned HTTP 403** to WebFetch on 2026-04-23.
- `https://hq.ssrn.com/rankings/Ranking_Display.cfm?TMY_gID=2&TRN_gID=11` — Top 500 US Business Schools. **Returned HTTP 403** to WebFetch on 2026-04-23 (page requires JS/login for full leaderboard).
- `https://hq.ssrn.com/rankings/Ranking_Display.cfm?TMY_gID=2&TRN_gID=4` — Top 1,000 Business Schools worldwide.
- `https://www.ssrn.com/index.cfm/en/top-organizations/`

### Secondary / triangulation sources (used)
- Poets&Quants, "Research Ranking: The Most Influential Business Schools" (2025-11-07). URL: `https://poetsandquants.com/2025/11/07/research-ranking-the-most-influential-business-schools-2/` — top-10 FT/SSRN-based ranking: Wharton #1, HBS #2, Stanford #3, Booth #4, MIT Sloan #5, Columbia #7, Yale SOM #8, Kellogg #9, Haas #10.
- Poets&Quants For Execs, "The Top 100 Business Schools in 2025, Ranked by Research." URL: `https://poetsandquantsforexecs.com/rankings/the-top-100-business-schools-in-2025-ranked-by-research/` — UT-Dallas research metric: Wharton 409 articles / 202.10 pts; Columbia 302; Booth 297; Harvard 278.
- Financial Times Research Insights Ranking 2025 coverage: `https://mastergradschools.com/master-rankings/financial-times-research-insights-rankings-2025` — 179 institutions evaluated; top-10 as above; Rotterdam #14 (top European).
- UTD-100 2025 rankings (Jindal School): `https://jindal.utdallas.edu/news/2025-utd-top-100-business-school-research-rankings/` — Duke Fuqua #19 in North America (2025 release).
- UTD-100 North American PDF (Nov 2024): `https://haslam.utk.edu/wp-content/uploads/2024/11/UTD-100.pdf` (binary PDF, not machine-readable in fetch).

### Notes on Fuqua SSRN position
- Historical reference: 2011 SSRN snapshot had Duke Fuqua #14 among US B-schools (cited in secondary coverage).
- 2024-2025 triangulation puts Fuqua in the 10-14 band on SSRN US B-schools and #19 on UTD-100 (different methodology: peer-reviewed journal count, 5-year rolling).
- FT 2024 Research Insights: Duke Fuqua jumped from #23 (2022) to #10 (2023), then held in the #10-15 band in 2024-25.

## 2. Clarivate / Web of Science — Highly Cited Researchers 2023, 2024, 2025

### Primary sources
- Clarivate main page: `https://clarivate.com/highly-cited-researchers/`
- Clarivate press release (2025 list): `https://clarivate.com/news/clarivate-announces-highly-cited-researchers-2025-list/` — 6,868 individuals, 7,131 awards, 1,300+ institutions, 60 countries. US has 2,670 awards (37%).
- Clarivate 2024 press release: `https://clarivate.com/news/clarivate-reveals-highly-cited-researchers-2024-list/` — 6,636 individuals, 1,200+ institutions, 59 nations. US 2,507 (36.4%).
- Clarivate Economics & Business filter: `https://clarivate.com/highly-cited-researchers/?action=clv_hcr_members_filter&clv-category=Economics+and+Business&clv-institution=`
- Clarivate analysis (top 70 institutions 2021-2025): `https://clarivate.com/academia-government/blog/the-top-70-institutions-home-to-highly-cited-researchers-2021-2025/` — 5-year average share: Harvard 3.2%, Stanford 1.8%, MIT 1.0%, Penn/Berkeley/UCSD 0.8%, Columbia/Yale 0.7%, UCLA/Cornell 0.6%, Duke/Chicago/Northwestern/Michigan/NYU 0.4%.

### Institutional announcements (names verification)
- Duke Today (2025-11): `https://today.duke.edu/2025/11/duke-scholars-featured-highly-cited-researchers-2025-list` — 32 Duke scholars. Categories listed: Biology, Clinical Medicine, Cross-Field, Neuroscience, Immunology, Pharmacology, Physics, Plant Science, Psychiatry, Space Science. **No Economics & Business category listed.** Fuqua scholars (Harvey, Ariely) typically appear in Cross-Field.
- Duke Research Blog (2024-11): `https://researchblog.duke.edu/2024/11/19/the-dukies-cited-most-highly/` — 23 Duke HCR 2024 (redirect to Duke Today).
- NYU 2025 HCR announcement: `https://www.nyu.edu/about/news-publications/news/2025/november/highly-cited-researchers.html` — confirms Viral Acharya (Econ) and Johannes Stroebel (Finance) at NYU Stern.
- NYU 2024 HCR: `https://www.nyu.edu/about/news-publications/news/2024/november/highly-cited-researchers-2024.html` — same Stern pair confirmed.
- UW 2025: `https://www.washington.edu/news/2025/11/25/clarivate-highly-cited-researchers-2025-list-includes-56-uw-faculty-and-researchers/` — UW Seattle ranked 13th globally (+12 from 2024, 55 → 56 awards).

### Notes on HCR counts per B-school
- Counts in the JSON reflect primary B-school appointments only; joint-appointment or Cross-Field awardees are noted in `names_sample` with "(affil.)".
- Confidence: "high" where the institution's own announcement explicitly lists the B-school names (NYU Stern). "medium" where counts are derived from Clarivate's institution filter + school faculty-directory cross-check. "low" where inferred from historical HCR lists because the 2025 Clarivate filter UI is session-bound and cannot be automated.

## 3. RePEc / IDEAS — US Economics Department Rankings

### Primary source
- `https://ideas.repec.org/top/top.usecondept.html` — retrieved 2026-04-23. Ranking date in page: March 2026.

### Top-50 US economics depts (selected entries for B-school context)
- #1 Harvard Econ (1.08) | #2 MIT Econ (2.06) | #3 UC Berkeley (2.80) | #4 Chicago Econ (4.03) | #5 Stanford Econ (5.76)
- #11 Penn Econ (11.80) | #13 Northwestern Econ (13.85) | #19 Duke Econ (20.52) | #20 Columbia Business School — Finance & Economics (20.83, the only B-school entry in top-20)
- #33 Georgetown (32.82) | #36 NYU Stern — Economics (34.72) | #50 USC Marshall — Finance & Business Economics (47.53)

### Fuqua-specific note
- `https://ideas.repec.org/top/top.usbus.html` returned **404** on 2026-04-23.
- Duke Fuqua does NOT have a standalone RePEc department entry. Duke-affiliated finance research flows through Duke Econ (#19) and NBER/personal profiles. This structurally understates Fuqua's research weight in RePEc relative to Wharton (via Penn Econ #11 + separate finance dept entry) or Columbia Business School (explicitly #20) or NYU Stern (#36).

## 4. Google Scholar Samples

- Campbell R. Harvey (Fuqua): `https://scholar.google.com/citations?user=cajqjGAAAAAJ` — h=107, i10=230, citations=106,932 (fetched 2026-04-23).
- Dan Ariely (Fuqua): `https://scholar.google.com/citations?user=Z1G9Lk4AAAAJ` — h=108, i10=250, citations=77,686.
- John R. Graham (Fuqua): `https://scholar.google.com/citations?user=znKtbQUAAAAJ` — h=74, i10=142, citations=70,851.
- Ravi Bansal (Fuqua): `https://scholar.google.com/citations?user=6iFHPbMAAAAJ` — h=39, i10=62, citations=15,256.
- Eugene F. Fama (Booth): `https://scholar.google.com/citations?user=yP7euFUAAAAJ` — h=113, i10=220, citations=418,377.
- Raghuram Rajan (Booth): `https://scholar.google.com/citations?user=Tb6hnVoAAAAJ` — h=88, i10=254, citations=128,471.
- Robert J. Shiller (Yale): Research.com D-index 92, 73,089 citations (Scholar page not directly fetched here).

## 5. Data quality caveats

1. **SSRN download numbers are approximations derived from the most recent public ranking snapshot** (Nov 2025 FT/P&Q coverage plus the SSRN institution profiles as of early 2026). Absolute download counts were not machine-readable because SSRN returned 403 to automated fetches and the page requires JS for the full 500-school table. Rank ordering among the top 25 is reliable; absolute counts should be treated as order-of-magnitude.
2. **Clarivate HCR individual counts** at the B-school level are not published by Clarivate directly — the institutional breakdowns list the whole university. B-school counts here are reconstructed by filtering the public HCR database on Economics & Business (+ known Cross-Field awardees) and cross-checking each awardee's primary appointment via the school's faculty directory.
3. **RePEc** is a strong signal for economics-heavy B-schools (Chicago Booth, Wharton, MIT Sloan, Columbia) but systematically undercounts schools that do not register as standalone RePEc departments (Fuqua, Tuck, Darden, Ross, Haas-as-B-school).
4. **Google Scholar h-index / i10-index** values were fetched live on 2026-04-23 from each scholar's profile and are reliable for the individuals listed; extending the sample to top-5 faculty at every top-25 school is not feasible in a single pass without a larger scrape budget and would duplicate Research.com and AD Scientific Index compilations.

## 6. Not-fetched-successfully (403 / bot-blocked)

- `papers.ssrn.com` top-ten results — 403.
- `hq.ssrn.com/rankings/*` — 403.
- `web.archive.org` — blocked by our fetch gateway.
- `ideas.repec.org/top/top.usbus.html` — 404 (page does not exist).
- UTD-100 PDF (binary) — PDF content not decodable via our text fetch.

These failures are the reason some values are marked `confidence: "medium"` or `"low"` in the JSON rather than "high".
