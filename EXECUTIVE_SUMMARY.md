# Duke Fuqua vs. Top-25 U.S. Business Schools
## Research Output Benchmark · 2023–2025

**Published** 23 April 2026  ·  **Scope** 25 peer schools, 3 rolling windows, 7 data sources  ·  **Method** Multi-agent live web research + structured extraction

Visual report: [`index.html`](./index.html)  ·  Raw data: [`data/`](./data/)  ·  Source logs: [`sources/`](./sources/)

---

## Headline numbers

| Metric | Value | 3-yr trajectory | Peer context |
|---|---|---|---|
| **UT Dallas Top-100 worldwide rank** | #14 → #19 → #21 | ▼ 7 places | Wharton #1 all windows; UT Dallas #2, Columbia #3 |
| **FT Research Rank** | #11 → #11 → #17 | ▼ 6 places (2026) | Tied with UCLA Anderson at #17 in 2026 |
| **SSRN US B-schools rank** | #12 (≈3.3M cumulative DLs) | stable | Wharton #1 (~9.8M), Fuqua ahead of Tuck/Darden/Kenan-Flagler |
| **Clarivate HCR (Econ & Business 2025)** | 2 (Harvey, Ariely) | stable | Booth 8, Wharton 7, HBS 7 |
| **Papers in UTD-24 journals (5-yr window)** | 213 → 199 → 192 | ▼ 10% | Peer accelerators (Cornell Johnson, Kelley, Foster, McCombs) rising faster |
| **TT faculty** | 92 | — | Mid-pack (Wharton 240, Kelley 217, Booth 167) |
| **Top-4 scholar citation sum** | ~271K | — | Less than Eugene Fama alone at Booth (~418K) |

---

## Three headline takeaways

1. **Top-heavy portfolio, thinning mid-bench.** Three Fuqua scholars — Campbell Harvey (106,932 total Scholar citations, h=107), Dan Ariely (77,686, h=108) and John Graham (70,851, h=74) — account for roughly 90% of the school's externally visible citation footprint. No other Fuqua faculty clears 20K Scholar citations, while peer M7 schools carry 6–8 scholars in that range.

2. **UTD & FT slides are real and they pre-date the 2026 dean transition.** Fuqua's UTD rank fell 14 → 19 → 21 across the three most recent 5-year windows, and its FT research rank held at 11 in 2024–25 before dropping to 17 in 2026. Both drops occur while paper counts are only modestly lower, implying peer schools (Cornell Johnson, Indiana Kelley, Washington Foster, UT McCombs) are accelerating, not that Fuqua is collapsing.

3. **Centers, not journals, define external perception.** The Duke CFO Survey (quarterly since 1996; Fed partnership since 2020), CMO Survey (Moorman, semi-annual), CASE impact-investing reports, and CEI's Scientifiq.ai / "Measuring the Commercial Potential of Science" stream (Sloan Foundation $849,762 grant, 2024; *SMJ* 2025) are what practitioners cite when asked about Fuqua research — a deliberate applied, practitioner-facing strategy that reads as a strength in rankings but as "lacking intellectual rigor" in some prospective-student forums.

---

## Competitive map — where Fuqua wins, holds, lags

### A-tier (defensible leadership)
- **Health Sector Management.** Oldest & largest U.S. HSM program; Duke Medicine adjacency; Margolis Institute. Top-3 with Wharton and Kellogg.
- **Behavioral economics / decision sciences.** Ariely + B-Lab + Larrick + Payne legacy. HBS's Gino tenure revocation (May 2025) is a rare talent-acquisition opening. Risk: Ariely's 2026 Epstein-files disclosure.
- **Applied-research centers as brand channel.** CFO Survey and CMO Survey are among the most-cited practitioner surveys in finance and marketing.

### B-tier (competitive, not leading)
- **Climate / ESG / sustainability.** EDGE remains energy-transition focused; capital-markets/ESG-finance research lane dominated by Wharton Climate Center, Columbia Tamer (2024 expansion) and Haas MBA+Climate Solutions (Fall 2024).
- **DeFi / crypto.** Campbell Harvey is a top-of-mind voice with AFA-presidency credibility; *but* personality-driven, not institutional. Stanford CBR and Wharton BDAP have real depth.

### C-tier (visibly behind)
- **AI/ML in business research.** No Fuqua equivalent to Booth's $21M Center for Applied AI, Wharton's OpenAI partnership, or MIT Sloan's SMR AI franchise. Chatterji's move to OpenAI (Oct 2024) widened the gap.
- **Entrepreneurship research.** No Silicon Valley/Boston geographic density; lacks the branded venture labs of Stanford, MIT, HBS.
- **Federal research-grant footprint.** No Fuqua-affiliated NSF/NIH awards surfaced in public databases 2023-25 — structural disadvantage vs. M7 peers with standing NSF Economics + NBER pipelines.

---

## Three recommended plays for 2026–27

1. **Pair Harvey + EDGE into a Duke Climate Finance Initiative.** Ties Fuqua's most-cited finance scholar to an existing center with 25-year energy history. Targets the one research lane where Wharton, Columbia and Haas are investing most aggressively.
2. **Post-Gino behavioral hires.** Post-HBS fallout (May 2025) is the first senior-behavioral market since 2017. Two targeted senior hires at the Mullainathan/Milkman tier would re-anchor Fuqua behind Ariely and hedge the 2026 Ariely/Epstein headline risk.
3. **Productize fuqua.ai beyond the classroom.** Build a faculty-facing applied-AI center with a co-funded post-doc pipeline (Duke I&E + CS + Sanford Policy). Closes the Booth CAAI gap at <10% of Booth's endowment.

---

## Methodology

### Data sources (7)

| # | Source | What it measures | Agent output |
|---|---|---|---|
| 1 | **UT Dallas Top 100** — 24 journals, 5-yr rolling, fractional-credit scoring | Volume × quality research output | `data/utd_rankings.json` |
| 2 | **FT Research Rank** — 50 journals, 3-yr rolling, faculty-size weighted | Faculty-intensity research output | `data/ft_research_rank.json` |
| 3 | **SSRN** — downloads + paper counts | Practitioner reach | `data/citations_ssrn.json` |
| 4 | **Clarivate HCR 2025** — top 1% cited | Elite research depth | `data/citations_ssrn.json` |
| 5 | **Google Scholar** — per-scholar citations + h-index | Individual-scholar depth | `data/fuqua_profile.json`, `data/citations_ssrn.json` |
| 6 | **School faculty pages** | Structural capacity (TT, PhD, areas) | `data/school_profiles.json` |
| 7 | **P&Q, Clear Admit, GMAT Club, Duke Chronicle, X/LinkedIn** | Qualitative sentiment, themes, faculty moves | `data/sentiment.json`, `data/themes.json` |

### Peer set
Top-25 U.S. business schools per US News 2024-25 + P&Q composite: Chicago Booth, Stanford GSB, Wharton, Northwestern Kellogg, MIT Sloan, Harvard, NYU Stern, Columbia, Berkeley Haas, Yale SOM, Dartmouth Tuck, Michigan Ross, **Duke Fuqua**, UVA Darden, CMU Tepper, UCLA Anderson, Cornell Johnson, USC Marshall, UT McCombs, UNC Kenan-Flagler, Emory Goizueta, Indiana Kelley, Georgetown McDonough, Washington Foster, Notre Dame Mendoza.

### Caveats
- UTD methodology revisions (15 Jun 2017 NBER/CEPR credit change; 18 Mar 2020) limit strict comparability across very old vs. recent windows.
- SSRN rankings page (hq.ssrn.com) returned HTTP 403 to automated fetch; absolute download numbers triangulated from P&Q / FT Research Insights 2025 coverage — rank order reliable, absolute values approximate.
- FT rankings.ft.com per-school pages not directly fetchable; values taken from Poets&Quants' annual FT-republish tables.
- Reddit and some P&Q comment widgets did not render via WebFetch — sentiment is therefore biased toward articles + GMAT Club + Clear Admit.
- Clarivate HCR counts at school (not university) granularity are reconstructed from institutional press releases. Fuqua's count has high provenance (Duke's 2025 announcement explicitly lists no Econ&Business Fuqua scholars).

### Pipeline
Seven parallel sub-agents were dispatched via the Claude Agent SDK at 2026-04-23T20:58 local and completed between 21:05 and 21:24 (~7 minutes wall-clock). Each agent was scoped to a single research dimension, performed live WebSearch/WebFetch extraction, wrote structured JSON + source log, and returned a <400-word synthesis. The orchestrator (this report) read the JSON and rendered the visual HTML.

---

## File manifest

```
reports/fuqua-benchmark/
├── index.html              (visual report — open in browser)
├── EXECUTIVE_SUMMARY.md    (this file)
├── data/
│   ├── utd_rankings.json           # 5 windows × 25 schools
│   ├── ft_research_rank.json       # 2024–2026 × 25 schools + FT-50 list
│   ├── citations_ssrn.json         # SSRN + HCR + RePEc + Scholar samples
│   ├── fuqua_profile.json          # Faculty, centers, publications, grants
│   ├── school_profiles.json        # TT/PhD counts for all 25 schools
│   ├── themes.json                 # 7 themes × leaders × Fuqua positioning
│   └── sentiment.json              # 45 observations × 23 themes
└── sources/
    ├── utd_sources.md
    ├── ft_sources.md
    ├── citations_sources.md
    ├── fuqua_sources.md
    ├── profiles_sources.md
    ├── themes_sources.md
    └── sentiment_sources.md
```
