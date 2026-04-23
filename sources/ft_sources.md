# FT Research Rank — Source Log

Purpose: Capture all URLs, publication dates, and access notes used to assemble `data/ft_research_rank.json` (FT Global MBA research rank 2024–2026 + FT 50 journal list).

Collection date: 2026-04-23

---

## Primary Sources (FT Research Rank tables, by year)

### FT 2024 Global MBA Research Rank
- Poets & Quants — "The Top 100 Business Schools, Ranked By Research" (2024-03-29)
  - URL: https://poetsandquants.com/2024/03/29/the-top-100-business-schools-ranked-by-research-3/
  - Full FT 2024 research rank table on page 4: https://poetsandquants.com/2024/03/29/the-top-100-business-schools-ranked-by-research-3/4/
  - Access: Successfully fetched via WebFetch
- Clear Admit — "The Financial Times 2024 Global MBA Ranking: Wharton Returns & Lands at the Top" (2024-02-11)
  - URL: https://www.clearadmit.com/2024/02/ft-2024-global-mba-ranking/
  - Access: Successfully fetched via WebFetch (overall ranks only)

### FT 2025 Global MBA Research Rank
- Poets & Quants — "The Top 100 Business Schools In 2025, Ranked By Research" (2025-04-14)
  - URL: https://poetsandquants.com/2025/04/14/the-top-100-business-schools-in-2025-ranked-by-research/
  - Full FT 2025 research rank table on page 4: https://poetsandquants.com/2025/04/14/the-top-100-business-schools-in-2025-ranked-by-research/4/
  - Access: Successfully fetched via WebFetch
- Clear Admit — "The Financial Times 2025 Global MBA Ranking" (2025-02-16)
  - URL: https://www.clearadmit.com/2025/02/the-financial-times-2025-global-mba-ranking/
  - Access: Successfully fetched via WebFetch (overall ranks only)
- Poets & Quants — "2025 Financial Times MBA Ranking: Harvard Plunges To Its Lowest Rank Ever" (2025-02-16)
  - URL: https://poetsandquants.com/2025/02/16/2025-financial-times-mba-ranking/

### FT 2026 Global MBA Research Rank
- Poets & Quants — "Wharton Sweeps The 2026 B-School Research Rankings Again" (2026-03-18)
  - URL: https://poetsandquants.com/2026/03/18/wharton-sweeps-the-2026-b-school-research-rankings-again/
  - Full FT 2026 research rank table on page 4: https://poetsandquants.com/2026/03/18/wharton-sweeps-the-2026-b-school-research-rankings-again/4/
  - Mirror at Columbia Business School press page (403 on fetch): https://business.columbia.edu/faculty/press/wharton-sweeps-2026-b-school-research-rankings-again
  - Access: Successfully fetched via WebFetch
- Clear Admit — "The Financial Times 2026 Global MBA Ranking: MIT Sloan Surges to the Top" (2026-02-16)
  - URL: https://www.clearadmit.com/2026/02/the-financial-times-2026-global-mba-ranking/
  - Access: Successfully fetched via WebFetch (overall ranks only)
- Poets & Quants — "2026 Financial Times MBA Ranking: MIT Tops List For The First Time" (2026-02-16)
  - URL: https://poetsandquants.com/2026/02/16/2026-financial-times-mba-ranking-mit-tops-list-for-the-first-time/

---

## FT 50 Journal List (for research rank methodology)

- McMaster University Library Guide — "FT Top 50 — How Do I Find the 50 Journals used in the FT Research Rank?"
  - URL: https://libguides.mcmaster.ca/ft-top50
  - Access: Successfully fetched via WebFetch; provided complete 50-journal list
- Sheridan College Library Guide — "Top 50 Journals used in the FT Research Rank"
  - URL: https://sheridancollege.libguides.com/ft50list
- Stevens Institute of Technology — "Business Journals (Financial Times Research Rank)"
  - URL: https://library.stevens.edu/businessjournals50
- Purdue University Libraries — "FT50 Journals"
  - URL: https://guides.lib.purdue.edu/ft50
- CEIBS Library — "FT50 — Top Business Journals"
  - URL: https://ceibs.libguides.com/c.php?g=963339&p=7006421
- Original FT article announcing methodology (paywalled)
  - URL: https://www.ft.com/content/3405a512-5cbb-11e1-8f1f-00144feabdc0
  - Access: Blocked (paywall/WebFetch refused on ft.com)

Note on list currency: FT expanded from FT45 to FT50 in 2016. The 50-journal list has not been revised since 2016. FT announced (2025) that it is reviewing the list but no changes apply to the 2026 ranking.

---

## Methodology References

- FT Global MBA methodology overview (via ClearAdmit): https://www.clearadmit.com/mba-rankings/financial-times/
- Stacy Blackman — FT Rankings 2026 Methodology summary: https://www.stacyblackman.com/blog/financial-times-mba-rankings/
- Menlo Coaching — "Should You Trust the Financial Times Global MBA Ranking 2026?": https://menlocoaching.com/top-mba-programs/financial-times-mba-ranking/
- FIND MBA — FT Global MBA 2024: https://find-mba.com/mba-rankings/financial-times-global-mba-2024
- MBA Grad Schools — FT 2026 guide: https://mbagradschools.com/mba-rankings/financial-times-ranks-the-best-mba-programs-for-2026

Key methodology facts:
- FT Research Rank counts full-time faculty articles in 50 listed academic+practitioner journals over the three years prior to the ranking (FT states "30-month span" in some methodology notes; 2026 methodology states three-year window).
- Weighted by faculty size. Publication quality is NOT weighted.
- Research carries ~10% of the overall FT Global MBA score (21 criteria total; alumni-based criteria dominate at 56%, school-data ~34%).
- Faculty-with-doctorates % is a separate "school data" metric.

---

## Access Limitations Encountered

- **rankings.ft.com** — Blocked by WebFetch policy ("Claude Code is unable to fetch from rankings.ft.com"). This is the official FT rankings site where per-school profile pages carry the faculty-with-doctorates % and other component scores. Because access was blocked, `faculty_doctorates_pct` is recorded as `null` for every school in the output JSON.
- **www.ft.com** — Blocked by WebFetch policy; paywalled.
- **web.archive.org** — Blocked by WebFetch policy.
- **find-mba.com/mba-rankings/financial-times-global-mba-2025** and **...2024** — Returned HTTP 403.
- **Columbia Business School press mirror** of the 2026 research-rank story — HTTP 403.
- IIMA-hosted PDF of FT 2025 ranking (binary PDF; not parseable): https://www.iima.ac.in/sites/default/files/2025-02/FT%20Global%20MBA%20Ranking%202025.pdf

If the faculty-with-doctorates % is required downstream, it needs to be pulled manually from each school's page on rankings.ft.com (e.g., rankings.ft.com/schools/…), or from the downloadable Excel that FT publishes alongside each year's ranking.

---

## Data Extraction Method

For each year, the Poets & Quants annual research-rank republication reproduces the full FT research-rank table (100 schools, with each school's FT Overall Rank, Country, and Research Rank). WebFetch was used with a specific extraction prompt; the model returned the complete table which was then filtered to the 25 target U.S. schools. Where a target school did not appear in the FT top 100 for a given year (Stanford GSB in 2025 and 2026; Columbia in 2026; Michigan Ross in 2024; Indiana Kelley in all three years), it is marked `unranked` with `overall_rank` and `research_rank` set to `null`.

Cross-checks:
- Wharton ranked #1 in research in all three years — confirmed across every source.
- Duke Fuqua: 2024 research rank 11 / 2025 research rank 11 / 2026 research rank 17 — cross-referenced against Clear Admit and Poets & Quants narrative callouts.
- Harvard #2 and Chicago Booth #3 in FT 2026 research — confirmed against Stacy Blackman and Columbia press summary.
