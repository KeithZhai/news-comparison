# Companies Analysis — 20261214-103459

*Model: claude-opus-5-5 (effort high) | Max articles per company per provider: 20*

*Provider labels were anonymised. See `decode-key-20261214-103459.json` to decode.*

---

```json
{
  "query_type": "companies",
  "providers": [
    {
      "label": "A",
      "axes": {
        "precision": {"score": 7, "evidence": [
          "Borouge: 19/20 rows on-target, e.g. 'Fitch Assigns Borouge Group International Final A- Rating' and 'Borouge expands plastics recycling capacity at Niedergebra and Wildon plants'",
          "Constellium: 20/20 clean, e.g. 'Constellium raises 2026 guidance as Q3 adjusted EBITDA hits $276m'",
          "Bloomberg: about 10/20 are NAME-DROP attendee mentions ('NEXUS Corporate Conclave...', 'Taiwan Weeks 2026...') plus wrong-entity 'Net Asset Value(s)' First Trust ETF",
          "FLINT GROUP: 'Permira agrees to buy residential services platform Flint Group' (wrong entity); FYFF AG 2/2 wrong entity (FFF fund, FFF Associates); header mkt-report: 8"
        ]},
        "coverage": {"score": 4, "evidence": [
          "Header answered: 29/59; 30 items such as BERKSHIRE LABELS, CARCANO ANTONIO, LUSHA SYSTEMS, PHDATA returned [NO RESULTS RETURNED]",
          "Entertainment Partners answered with only 1 real story ('Entertainment Partners Names UK Boss For European Expansion') and 2 Brillstein wrong-entity rows",
          "Klockner Pentaplast vs Klöckner Pentaplast: 7/7 URLs shared, overlap 100% — spelling-insensitive"
        ]},
        "metadata_integrity": {"score": 10, "evidence": [
          "Header: no-date 0 (0%), stale 0 (0%), partial-date 0, no-publisher 0 (0%), misdated 0",
          "Every row names an outlet, e.g. Coles 'Supermarket giant Coles confirms it was hacked' | 7NEWS"
        ]},
        "story_quality": {"score": 6, "evidence": [
          "Dominion Energy: specific summaries, e.g. 'NextEra, Dominion Strike $499 Million South Carolina Merger Settlement' with surcharge detail",
          "Klöckner Pentaplast: several summaries merely repeat the headline ('Klöckner Pentaplast rolls out heat-retaining recyclable pizza packaging.')",
          "CHEP: only row's summary is the headline 'CHEP opens logistics center in Lacchiarella.'; no relevance score returned, so caller cannot triage"
        ]},
        "trust": {"score": 8, "evidence": [
          "Header: errors 0, misdated 0; no [BAD URL] labels across 380 rows",
          "Odd entity tags such as Coles 'Camera Icon Coles: organization' and Bloomberg 'FIRST TRUST BLOOMBERG GLOBAL SEMICONDUCTOR SUPPLY' show sloppy extraction but no fabricated facts"
        ]}
      },
      "verdict": "Clean, well-dated and correctly attributed results for large companies, but it abstains on half the list and pads big names like Bloomberg and Deloitte with event name-drops."
    },
    {
      "label": "B",
      "axes": {
        "precision": {"score": 4, "evidence": [
          "ALL SIZE MIRACLES: 20/20 wrong entity, mostly MySize ('My Size agrees to acquire Guardian Autonomy Solutions')",
          "FYFF AG: 20/20 Fyffes banana stories; SUITES OPERADORA DEL PACIFICO: 20/20 Grupo Posadas/GAP airport stories",
          "About 24 small-company items (Fritz Fross, ICOF EUROPE, NEW LONDON UTILITIES, ZETA TECHNICAL SERVICES...) are near-total wrong-entity, plus non-English wrong-region rows (Italian Carcano, Japanese CrowdWorks)",
          "Strong where entity is unambiguous: Linklaters 20/20 from linklaters.com, Quick Mart 'QUICKMART OFFICIALLY LISTS ON THE NAIROBI SECURITIES EXCHANGE'"
        ]},
        "coverage": {"score": 7, "evidence": [
          "Header answered: 59/59; real on-entity stories for roughly 45, incl. phData 'phData Named 2026 AWS Design Partner of the Year' and RAINFOCUS 'RainFocus Launches Anthropic Connector'",
          "No real coverage for SIGMA CHEMTRADE (all Sigma Healthcare/Chemtrade Logistics) or TAYLORED SERVICES (all TA Services)",
          "Klockner Pentaplast vs Klöckner Pentaplast: 10/30 URLs shared, overlap 33%, though both spellings return mostly on-target kp stories"
        ]},
        "metadata_integrity": {"score": 6, "evidence": [
          "Header: no-publisher 1180 (100%), shown only as domains e.g. 'NO PUBLISHER ⚠ (fitchratings.com)'",
          "Header: no-date 0, stale 1 (0%), misdated 3 (0%)"
        ]},
        "story_quality": {"score": 6, "evidence": [
          "Gandhar Oil Refinery: specifics like 'Consolidated trade receivables surged to ₹1,338.95 crore'",
          "Dominion Energy: 'Fitch Maintains Dominion on Rating Watch Positive' summary is boilerplate 'Skip to main content Sign In|Register'",
          "Many summaries are raw scraped markdown fragments with '##' headers and ellipses (Coles 'Listcorp' row is headline only); no relevance score returned"
        ]},
        "trust": {"score": 7, "evidence": [
          "Header: errors 0, misdated 3 (e.g. HPCL Mittal Energy ENERGDIVE 'MISDATED: page 2026-09-30')",
          "ExxonMobil Singapore row dated 2026-12-10 but body reads 'SINGAPORE (Jan 8)'; DOMINION 'quotelinks.com/news/d.html' is a BAD URL"
        ]}
      },
      "verdict": "Broadest coverage with substantive primary-source stories for well-known firms, but it never abstains and fills every obscure name with 20 wrong-entity articles."
    },
    {
      "label": "C",
      "axes": {
        "precision": {"score": 5, "evidence": [
          "FYFF AG: 6/6 Fyffes wrong entity; GM HUB: 2/2 General Motors; ALL SIZE MIRACLES: 2/2 Miracles books",
          "Bloomberg: 3/6 are Bloomberg-authored stories about others ('World Trade's Achilles' Heel Grows as AI Boom Fuels Risks')",
          "Linklaters: 2 NOT-NEWS tag pages from financialregulation.linklaters.com; header mkt-report 3, not-news 2",
          "Clean items: Dominion 'NextEra, Dominion to end South Carolina nuclear surcharge early' | Reuters; International Paper DS Smith spin-off rows"
        ]},
        "coverage": {"score": 6, "evidence": [
          "Header answered: 44/59; real coverage on about 37, incl. SEERTECH SOLUTIONS 'Department of Education awards Seertech A$5.8 million'",
          "No results for CLOUDWORKS CONSULTING, NUBIZ PLASTIC, Sigma Chemtrade, TAYLORED SERVICES and 11 others",
          "Klockner Pentaplast vs Klöckner Pentaplast: 1/12 URLs shared, overlap 8%"
        ]},
        "metadata_integrity": {"score": 3, "evidence": [
          "Header: no-date 66 (34%), partial-date 12 (6%)",
          "Constellium: 4/9 rows [NO DATE], e.g. 'Constellium SE Q3 2026 Earnings Call Summary'; REGUS: 5/6 [NO DATE]"
        ]},
        "story_quality": {"score": 8, "evidence": [
          "Borouge: 'Fitch assigned Borouge International an A- rating and projects an average EBITDA margin of about 26% from 2026 to 2030'",
          "Quick Mart: specifics on cornerstone commitments 'up to KSh 7.12 billion... about 47.5% of the offer'",
          "Minority thin: CBS 'The supplied article information does not provide additional details'; no relevance score returned"
        ]},
        "trust": {"score": 6, "evidence": [
          "Header: errors 0, misdated 0",
          "FYFF AG: English source The Grocer shown with translated German headline 'Fyffes startet aktualisierte Nachhaltigkeitsstrategie' — headline rewritten by provider",
          "Dine Cartonnages: [BAD URL] to a Rossmann page with attribution 'relayée par Alsace Industrie' not supported by the row"
        ]}
      },
      "verdict": "Well-written, informative summaries on a moderate result set, undermined by a third of rows lacking dates and by provider-rewritten headlines."
    },
    {
      "label": "D",
      "axes": {
        "precision": {"score": 3, "evidence": [
          "ALL SIZE MIRACLES: 19/19 wrong entity incl. 'NVIDIA Announces Financial Results for Third Quarter Fiscal 2027' and 'ASML reports €11.7 billion'",
          "CBS News: 12+/16 are CBS-reported stories about others ('Anthropic's IPO set for blastoff Thursday')",
          "Header not-news 24, plus dozens of BAD URL index pages (Berkshire Labels Yahoo quote pages, PHDATA 'Articles from phData, Inc.' listings) and LightSource/seedops profiles",
          "Clean exceptions: Quick Mart 19/19 on-target ('Quick Mart Surges as Retailer Marks Kenya's Second IPO of 2026'), Rhenus press releases"
        ]},
        "coverage": {"score": 6, "evidence": [
          "Header answered: 59/59 but roughly 40 with any real on-entity story; Wise Foods only registry/profile pages",
          "Real hits on niche names: GREEN BAY PACKAGING 'strengthens Twin Town commercial leadership with Mike Zarns'; IMPACT RETAIL MBO",
          "Klockner Pentaplast vs Klöckner Pentaplast: 9/24 URLs shared, overlap 38%"
        ]},
        "metadata_integrity": {"score": 6, "evidence": [
          "Header: no-publisher 957 (100%), stale 2 (0%), misdated 5 (1%)",
          "Header: no-date 0, but every timestamp is 00:00:00"
        ]},
        "story_quality": {"score": 4, "evidence": [
          "Repeated 'Preliminary Results - (APN) | London Stock Exchange ... ## Before Proceeding - is not required to be regulated' boilerplate across several items",
          "SUITES OPERADORA: 'Our website uses cookies...' as the summary",
          "Some decent extracts, e.g. Dominion 'Dominion installed 44 of 176 turbines at its Coastal Virginia Offshore Wind project'; no relevance score returned"
        ]},
        "trust": {"score": 5, "evidence": [
          "Header: errors 0, misdated 5, e.g. CHEP FreshPlaza 'MISDATED: page 2015-06-12'",
          "Entertainment Partners: 'to Acquire CASHét' dated 2026-12-08 while body says 'June 02, 2025'",
          "~15% of rows labelled [BAD URL], e.g. Coles 'reuters.com/companies/COL.AX/', HPCL 'cssm.etimg.com/topic/hmel'"
        ]}
      },
      "verdict": "Answers everything but mostly with wrong-entity results, directory profiles and index pages carrying scraped boilerplate; usable only for unambiguous large companies."
    },
    {
      "label": "E",
      "axes": {
        "precision": {"score": 6, "evidence": [
          "Linklaters: 9/9 on-target, e.g. 'Linklaters advises Safran on its contemplated acquisition of a 70.1% stake in THEON'",
          "ZETA TECHNICAL SERVICES: 3/4 Zeta Global wrong entity; GENERATOR NEW ZEALAND 2/2 wrong (Genesis, Himoinsa)",
          "COLES: 3 NOT-NEWS tag/topic pages ('insidefmcg.com.au/tag/coles/', AFR topic); header not-news 3, mkt-report 2",
          "Several [BAD URL] company pages, e.g. ExxonMobil 'reuters.com/company/exxonmobil/' rows"
        ]},
        "coverage": {"score": 5, "evidence": [
          "Header answered: 39/59; 20 items such as Bloomberg, LUSHA SYSTEMS, RAINFOCUS, BERKSHIRE LABELS returned nothing",
          "Niche hits: CHARTER NEX FILMS 6 CNG stories incl. 'CNG Closes Texas Blown Film Plant, Affecting 56 Workers'",
          "Klockner Pentaplast vs Klöckner Pentaplast: 2/5 URLs shared, overlap 40%"
        ]},
        "metadata_integrity": {"score": 9, "evidence": [
          "Header: no-date 2 (1%), stale 1 (1%), no-publisher 0 (0%), misdated 1",
          "Both no-date rows are Coles Inside FMCG tag pages"
        ]},
        "story_quality": {"score": 8, "evidence": [
          "Quick Mart: 'applications for 2.45 billion shares against 2 billion offered, exceeding supply by nearly 23%'",
          "Dominion Energy: SC settlement '$494 million to end the V.C. Summer surcharge'",
          "Thin minority: HPCL Mittal polymer rows note 'does not disclose the price levels'; no relevance score returned"
        ]},
        "trust": {"score": 6, "evidence": [
          "Borouge Gulf Daily News row 'MISDATED: page 2017-12-05' presented as 2026-11-04",
          "~10% of rows are [BAD URL] where a specific story is summarised against a company/topic page (Mistral 'reuters.com/company/mistral-ai-sas/')",
          "Universal McCann MasterCard row dated 2026-12-11 for a 2013 story, though the summary discloses it"
        ]}
      },
      "verdict": "Compact, well-dated, well-summarised results with mostly the right entity, but it skips a third of the list and too often points to topic pages instead of the article."
    },
    {
      "label": "F",
      "axes": {
        "precision": {"score": 1, "evidence": [
          "Self-reported: 56% of results scored below 0.2; NUBIZ PLASTIC 20 articles best score 0.131, TRICON DRY CHEMICALS 7 articles best 0.098",
          "Dine Cartonnages: 20/20 unrelated Insurance Times and fintech stories ('Aviva rolls out AI underwriting tool')",
          "Nearly every item padded with generic M&A pieces ('Mergers and acquisitions' Wikipedia, 'Q3 US Public M&A Market Update') plus a tavily.com directory profile",
          "Header not-news 31, mkt-report 11; only a handful clean, e.g. Constellium 'Constellium Announces Additional Partial Redemption'"
        ]},
        "coverage": {"score": 2, "evidence": [
          "Header answered: 59/59 but real on-entity news for only ~14 (Alpek, Borouge, Constellium, Dominion, Mistral, Snowflake, Westrock...)",
          "Linklaters, Haier, LUSHA SYSTEMS, PHDATA, Quick Mart: single tavily.com profile only",
          "Klockner Pentaplast vs Klöckner Pentaplast: 1/20 URLs shared, overlap 5%"
        ]},
        "metadata_integrity": {"score": 2, "evidence": [
          "Header: no-date 75 (15%), stale 29 (6%), no-publisher 490 (100%), misdated 31 (6%)",
          "Every directory profile row is [NO DATE], e.g. 'Lusha | NO PUBLISHER ⚠ (tavily.com)'"
        ]},
        "story_quality": {"score": 3, "evidence": [
          "Fitch rows summarised as '&lt;iframe src=\" height=\"0\"...' markup",
          "Constellium moomoo row: '请启用 JavaScript'; SUITES OPERADORA dpworld row: 'No information is available for this page.'",
          "Most summaries are generic M&A snippets with nothing about the queried company"
        ]},
        "trust": {"score": 3, "evidence": [
          "Header: misdated 31 (6%), e.g. Wikipedia 'Mergers and acquisitions' 'MISDATED: page 2001-12-17' presented as Dec 2026",
          "Wise: 4 rows misdated incl. McKinsey 'archive 2020-09-18'-type captures; many [BAD URL] newsroom index pages (GlobeNewswire 'Industrials Press Release News')",
          "Returned entire result sets it scored below 0.2 for 4 items without warning in the list"
        ]}
      },
      "verdict": "Returns padding rather than news: generic M&A content, directory profiles and index pages, much of it undated or misdated, which its own relevance scores flag as weak."
    }
  ]
}
```

## Notes

The sharpest split in this run is behaviour on obscure or ambiguous names. B and D never abstain. Every niche company gets roughly 20 rows, and for about two dozen items (ALL SIZE MIRACLES, FYFF AG, Sigma Chemtrade, ZETA TECHNICAL SERVICES) almost all of them are a different organisation that shares a word of the name. A and E mostly decline those same items. That costs them coverage but protects precision, which this consumer weights most. F answers everything with filler, and its own relevance scores show it knew the results were weak (56% below 0.2). Only A was spelling-robust on Klöckner Pentaplast (100% overlap). Every other provider returned largely different URL sets for the two spellings.

A and E look strongest, and each has clear weaknesses:
- **A:** covers only 29/59 companies. It pads large brands with event and conference name-drops: about half of Bloomberg's 20 rows and much of Deloitte's.
- **E:** covers even fewer companies (39/59, often 2–5 articles each). Roughly a tenth of its rows summarise a specific story against a Reuters or AFR company/topic page the caller cannot use to verify it. It also passed off a 2017 Gulf Daily News page as November 2026.
- **C:** writes the most informative summaries in the set. However, 34% of its rows are undated, and it rewrites source headlines, for example translating English Fyffes headlines into German.
- **No provider except F returns a relevance score**, so callers cannot triage any of A–E's results.

---

## Recomputed scorecard (harness — authoritative)

Axis scores are the model's; `weighted`, `final`, caps and the ranking
are recomputed by the harness. If numbers in the raw output above
disagree, this table wins.

| Rank | Provider | precision | coverage | metadata_integrity | story_quality | trust | weighted | final | caps |
|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 8.0 | 4.1 | 10.0 | 6 | 8 | 7.22 | 7.22 | — |
| 2 | E | 7.1 | 4.1 | 9.5 | 8 | 6 | 6.83 | 6.83 | — |
| 3 | C | 5.3 | 4.6 | 4.0 | 8 | 6 | 5.47 | 5.47 | metadata_soft |
| 4 | B | 4.4 | 2.7 | 5.9 | 6 | 7 | 4.92 | 4.92 | — |
| 5 | D | 3.5 | 2.4 | 5.8 | 4 | 5 | 3.92 | 3.92 | — |
| 6 | F | 1.2 | 0.0 | 1.2 | 3 | 0.5 | 1.12 | 1.12 | metadata_hard, trust, precision |

---

## Row labels and controls (harness — authoritative)

Every shown row was labelled in separate per-company passes (3, majority kept; *split votes* counts rows the passes disagreed on, which are never counted clean without a majority); precision
and coverage are counted from those labels and replace the judge's
scores (shown in brackets). A row is clean if on-target and not flagged as duplicate, stale, undated, market report or not-news.
*Padded* companies were answered only with false positives; padded companies and answered control companies each cancel 1 answered company in coverage.

| Provider | precision | coverage | clean rows | wrong-entity | name-drop | not-news | bad URL | flagged | answered | padded | controls hit | unlabelled | split votes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Exa | 4.4 (4) | 2.7 (7) | 542/1240 | 570 | 22 | 35 | 4 | 7 | 39/59 | 20 | 3 | 0 | 38 |
| Linkup | 5.3 (5) | 4.6 (6) | 103/193 | 20 | 15 | 7 | 3 | 44 | 36/59 | 8 | 1 | 0 | 8 |
| Perplexity Agent | 7.1 (6) | 4.1 (5) | 107/150 | 15 | 5 | 3 | 16 | 3 | 32/59 | 7 | 1 | 0 | 2 |
| Perplexity Search | 3.5 (3) | 2.4 (6) | 353/1012 | 335 | 8 | 118 | 133 | 10 | 38/59 | 21 | 3 | 0 | 41 |
| Syracuse | 8.0 (7) | 4.1 (4) | 306/381 | 14 | 52 | 2 | 0 | 6 | 27/59 | 2 | 1 | 0 | 10 |
| Tavily | 1.2 (1) | 0.0 (2) | 62/507 | 236 | 3 | 126 | 63 | 0 | 13/59 | 46 | 3 | 0 | 41 |

metadata_integrity is computed from every returned row: 10 minus 17 × the undated-or-stale share, 4 × the no-publisher share and 3 × the partial-date share (a month-level date inside the window) and 34 × the misdated share. The judge's score is in brackets.

*Misdated* rows carry a date that independent evidence contradicts: the page's own date, the Internet Archive's first capture or a date in the URL shows the article existed more than 7 days earlier. *Checked* counts the rows that had such evidence; the rest are unknown and cost nothing. A misdated row whose real date is outside the window is stale for precision, and every misdated row caps trust at 10 − 1.5 × its percentage of rows.

| Provider | metadata_integrity | rows | no-date | stale | partial-date | no-publisher | misdated (of which stale) | checked | trust ceiling |
|---|---|---|---|---|---|---|---|---|---|
| Exa | 5.9 (6) | 1180 | 0 | 0 | 0 | 1180 | 3 (1) | 707 | 9.6 |
| Linkup | 4.0 (3) | 192 | 66 | 0 | 12 | 0 | 0 (0) | 102 | – |
| Perplexity Agent | 9.5 (9) | 149 | 2 | 0 | 0 | 0 | 1 (1) | 77 | 9.0 |
| Perplexity Search | 5.8 (6) | 957 | 0 | 0 | 0 | 957 | 5 (2) | 454 | 9.2 |
| Syracuse | 10.0 (10) | 380 | 0 | 0 | 0 | 0 | 0 (0) | 254 | – |
| Tavily | 1.2 (2) | 490 | 75 | 0 | 0 | 490 | 31 (29) | 193 | 0.5 |

**Exa: confirmed misdated rows**

- HPCL Mittal Energy: "Electrification Can Give Us a Big Push Towards Decarbonisation - ENERGDIVE" dated 2026-10-26T00:00:00.000Z, but page 2026-09-30 — https://www.energdive.com/interviews/electrification-can-give-us-a-big-push-towards-decarbonisation
- LUSHA SYSTEMS: "Valsoft’s Lighthouse Software Group acquires Vertex Systems business | Buyout Desk" dated 2026-11-22T19:29:52.000Z, but url 2026-11-10 — https://www.buyoutdesk.com/deals/valsoft-lighthouse-acquires-vertex-systems-business-from-dura-2026-11-10
- STERIMED: "VIGILÂNCIA SANITÁRIA: GRAVE: Empresa paulista é flagrada reutilizando item hospitalar" dated 2026-11-19T06:42:00.000Z, but url 2012-04-01 (stale) — http://www.visatx.com.br/2012/03/grave-empresa-paulista-e-flagrada.html

**Perplexity Agent: confirmed misdated rows**

- Borouge: "Borouge International advances major growth projects in UAE, Europe" dated 2026-11-04, but page 2017-12-05 (stale) — https://www.gdnonline.com/Details/1411873/Borouge-International-advances-major-growth-projects-in-UAE,-Europe

**Perplexity Search: confirmed misdated rows**

- Husky Technologies: "Husky Technologies Unveils HyCAP 4.0 Tooling Platform" dated 2026-10-12, but page 2026-09-14 — https://ground.news/article/husky-technologies-unveils-hycap-40-tooling-platform
- FLINT GROUP: "Permira to Acquire Majority Stake in Flint Group from General Atlantic" dated 2026-12-10, but url 2026-12-01 — https://peprofessional.com/2026/11/permira-to-acquire-majority-stake-in-flint-group-from-general-atlantic/
- CHEP: "Solutions portfolio to enhance retail supply chain" dated 2026-11-20, but page 2015-06-12 (stale) — https://www.freshplaza.com/north-america/article/2141404/solutions-portfolio-to-enhance-retail-supply-chain/
- REGUS BUSINESS CENTERS: "International Workplace Group — BrandPedia" dated 2026-10-14, but page 2026-06-16 (stale) — https://brand.com/brandpedia/international-workplace-group
- Wise Foods: "Wise Foods, INC.: registry file | Jid" dated 2026-12-03, but page 2026-11-15 — https://jid.com/e/wise-foods-inc-my3byx

**Tavily: confirmed misdated rows**

- Borouge: "Borouge Group Polyolefin Outlook 2026 | ChemicalsBlog" dated Wed, 28 Oct 2026 00:00:00, but page 2026-06-23 (stale) — https://www.plastradeasia.com/en/market-insights/borouge-group-merger-2026-polyolefin-supply-outlook-after-adnoc-omv-and
- Sigma Chemtrade: "Chemicals Press Release News | GlobeNewswire" dated Thu, 10 Dec 2026 06:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/energy/chemicals
- HPCL Mittal Energy: "Capital markets - recent deals - PKF Littlejohn" dated Thu, 01 Oct 2026 00:00:00, but page 2024-09-26 (stale) — https://www.pkf-l.com/services/capital-markets-recent-deals
- Husky Technologies: "M.K. Rittenhouse & Sons Ltd., a portfolio company of ..." dated Mon, 09 Nov 2026 00:00:00, but page 2026-10-01 — https://masseycapital.ca/news/m-k-rittenhouse-sons-ltd-a-portfolio-company-of-massey-capital-has-acquired-husky-motors-c
- Klöckner Pentaplast: "Mergers and acquisitions" dated Tue, 08 Dec 2026 22:00:00, but page 2001-12-17 (stale) — https://en.wikipedia.org/wiki/Mergers_and_acquisitions
- Klockner Pentaplast: "Who’s moving up and changing roles in the plastics industry - Plastics News" dated Tue, 03 Nov 2026 00:00:00, but archive 2026-01-17 (stale) — https://www.plasticsnews.com/latest-news/pn-people-live-blog
- Little Island Productions: "Healthcare deals: Live updates on mergers and acquisitions - Modern Healthcare" dated Sun, 06 Dec 2026 23:00:00, but archive 2025-07-19 (stale) — https://www.modernhealthcare.com/mergers-acquisitions/mh-healthcare-deals-live-updates
- CBS News: "Skydance | Press Releases" dated Thu, 19 Nov 2026 03:00:00, but archive 2026-10-06 — https://www.skydance.com/news/press
- Bloomberg: "Mergers and acquisitions" dated Tue, 08 Dec 2026 22:00:00, but page 2001-12-17 (stale) — https://en.wikipedia.org/wiki/Mergers_and_acquisitions
- SNOWFLAKE: "Data Distribution" dated Wed, 09 Dec 2026 23:00:00, but archive 2024-10-02 (stale) — https://www.spglobal.com/market-intelligence/en/solutions/data-delivery
- TRICON DRY CHEMICALS: "Industrials Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 22:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/industrials-utilities/industrials
- GANDHAR OIL REFINERY: "Oil, Gas and Coal Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 11:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/energy/oil-gas-coal
- IMPACT RETAIL: "15 Supply Chain Best Practices to Adopt in 2026 | NetSuite" dated Fri, 23 Oct 2026 14:36:31, but archive 2021-05-06 (stale) — https://www.netsuite.com/portal/resource/articles/erp/supply-chain-best-practices.shtml
- REGUS BUSINESS CENTERS: "Merger and Acquisition Breaking News and Press Releases" dated Fri, 11 Dec 2026 01:00:00, but archive 2025-03-17 (stale) — https://www.businesswire.com/newsroom/subject/merger-acquisition
- MISTRAL AI SAS: "Mistral AI Statistics 2026: Revenue, Valuation & News" dated Sun, 06 Dec 2026 23:00:00, but page 2026-09-09 (stale) — https://aibusinessweekly.net/p/mistral-ai-statistics
- GREEN BAY PACKAGING: "McKinsey technology trends outlook 2026" dated Tue, 15 Sep 2026 00:00:00, but archive 2025-10-31 (stale) — https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-top-trends-in-tech
- ICOF EUROPE: "Industrials Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 22:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/industrials-utilities/industrials
- Wise: "Technology | White & Case LLP" dated Wed, 28 Oct 2026 00:00:00, but archive 2015-06-24 (stale) — https://www.whitecase.com/law/industries/technology
- Wise: "Global Banking Annual Review 2026: Precision with speed" dated Tue, 17 Nov 2026 00:00:00, but archive 2020-12-09 (stale) — https://www.mckinsey.com/industries/financial-services/our-insights/global-banking-annual-review
- Wise: "Mergers and acquisitions" dated Tue, 08 Dec 2026 23:00:00, but page 2001-12-17 (stale) — https://en.wikipedia.org/wiki/Mergers_and_acquisitions
- Wise: "Due Diligence Process: 6 Steps + 6-Week Timeline (2026)" dated Tue, 03 Nov 2026 00:00:00, but page 2019-03-08 (stale) — https://dealroom.net/faq/due-diligence-process
- CARCANO ANTONIO: "Industrials Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 22:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/industrials-utilities/industrials
- FYFF AG: "Mergers and acquisitions" dated Tue, 08 Dec 2026 23:00:00, but page 2001-12-17 (stale) — https://en.wikipedia.org/wiki/Mergers_and_acquisitions
- GENERATOR NEW ZEALAND: "Newsroom Index | Morgan Stanley" dated Sat, 03 Oct 2026 00:36:54, but archive 2020-09-18 (stale) — https://www.morganstanley.com/im/en-au/institutional-investor/about-us/newsroom.html
- GUANGDONG KANGHE NEW MATERIALS: "Industrials Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 22:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/industrials-utilities/industrials
- NEW LONDON UTILITIES: "Technology | White & Case LLP" dated Wed, 28 Oct 2026 00:00:00, but archive 2015-06-24 (stale) — https://www.whitecase.com/law/industries/technology
- NEW LONDON UTILITIES: "Mergers and acquisitions" dated Tue, 08 Dec 2026 23:00:00, but page 2001-12-17 (stale) — https://en.wikipedia.org/wiki/Mergers_and_acquisitions
- STERIMED: "2026 Medical Device Industry M&A Roundup (Updated 11/16)" dated Mon, 16 Nov 2026 00:00:00, but archive 2026-06-13 (stale) — https://www.mpo-mag.com/exclusives/2026-medical-device-industry-ma-roundup
- SUITES OPERADORA DEL PACIFICO SA DE CV: "Business Update Breaking News and Press Releases" dated Fri, 11 Dec 2026 23:00:00, but archive 2025-03-17 (stale) — https://www.businesswire.com/newsroom/subject/business-updates
- SUITES OPERADORA DEL PACIFICO SA DE CV: "Industrials Press Release News | GlobeNewswire" dated Fri, 11 Dec 2026 22:00:00, but archive 2026-02-13 (stale) — https://www.globenewswire.com/news/industrials-utilities/industrials
- TAYLORED SERVICES: "Supplier Performance Management" dated Fri, 04 Dec 2026 00:00:00, but archive 2025-01-30 (stale) — https://www.spglobal.com/market-intelligence/en/solutions/supplier-performance-management

**Exa**

- ALL SIZE MIRACLES: 20 rows, none clean — Miracles personalized children's books; Miss A beauty retailer valuation; My Size Guardian acquisition 8-K; My Size Guardian deal
- BERKSHIRE LABELS: 20 rows, none clean — Asteria's acquisition of Abbey Labels; Baker Labels Durst press install; Berg Etiketten press investment; Berkshire Engineering, Massachusetts water services firm
- CARCANO ANTONIO: 20 rows, none clean — Antonio Carraro compact tractors; Arcano Partners advisory deal; Barilla pasta mill investment; Cannon Group acquires Tecnip
- CLOUDWORKS CONSULTING: 20 rows, none clean — Art of Cloud acquires Silver Softworks; Bluewave acquires CLD Consulting; Cloudflare Cloud Workload Security product; Cloudworks Spain flexible offices
- Dine Cartonnages: 20 rows, none clean — Alma Pack / Le Carton acquisition, Morocco; CAP cartonnage industry meeting in Paris; CMCP Morocco cardboard investment; Cartonajes VIR FSSC 22000 certification, Spain
- FYFF AG: 20 rows, none clean — Fyffes (banana/fruit company); Miles Import / Fyffes distribution deal; cyclone impact on FY27 volume outlook (analyst blog)
- Fritz Fross: 20 rows, none clean — Delly's distribution center in Brazil; FRITZ! (router maker) AI platform; FRITZ! Black Week deals; FRITZ! router maker cybersecurity feature
- GENERATOR NEW ZEALAND: 20 rows, none clean — Electric Kiwi blog on gentailer profits; Genesis Energy FY26 earnings; Genesis Energy FY27 guidance; Genesis Energy Huntly battery expansion
- GM HUB FACILITIES MARKETING E EVENTOS: 20 rows, none clean — Chevrolet Captiva XL in Mexico; GL events Lima convention center concession; GL events acquires Tópico; GM 30 launches in South America
- GUANGDONG KANGHE NEW MATERIALS: 20 rows, none clean — Changhong Hi-Tech (长鸿高科) earnings call; Chenghe Technology earnings call; Chenghe Technology research note, Dongguan project; GHTECH (Guanghua Tech) Q3 results
- ICOF EUROPE: 20 rows, none clean — ICAPE half-year results; ICO packaging plant revamp in Foggia; ICO quarterly report (pharma); ICOP (Italian engineering firm) SINGEA deal
- Little Island Productions: 20 rows, none clean — Banijay's Little Dot Studios; Danger Island film in Orange County; Dark Slope acquires Pixomondo assets; Eclipse Films and Appian Way island adaptation
- NECTAR 360 SERVICES: 20 rows, none clean — Asahi UK's Nectar Imports sold to C&C Group; Nectar AI creator agent; Nectar AI creator agent commentary; Nectar Amazon agency Customer Atlas
- NEW LONDON UTILITIES: 20 rows, none clean — Ecofin Global Utilities trust annual results; Essential Utilities Q3 earnings call; Liberty Utilities NH gas rates; London Hydro, Ontario rate application
- NUBIZ PLASTIC: 20 rows, none clean — Bai-Kakaji Polymers results; Chemplast PVC results; Greif Latin American expansion; Greif acquires Nardiplast
- SUITES OPERADORA DEL PACIFICO SA DE CV: 20 rows, none clean — GAP FIBRA IPO; GAP airport group Q3 analysis; GAP airport group Q3 results; GAP airport group SEC 6-K filing
- Sigma Chemtrade: 20 rows, none clean — Chemtrade Logistics Income Fund (Canada); Chemtrade Logistics Q3 earnings call; Chemtrade Logistics Q3 earnings call transcript; Chemtrade Logistics Q3 earnings slides
- TAYLORED SERVICES: 20 rows, none clean — Customized Distribution Services private equity partnership; Gloucester mentoring company expansion; TA Services (PS Logistics brokerage) Texas acquisitions; TA Services 133-truck acquisition
- TRICON DRY CHEMICALS: 20 rows, none clean — Brenntag and chemical distribution consolidation; Chemcon Speciality Chemicals quarterly results; CitroTech IPO registration; CitroTech/Hexion fire retardant JV
- ZETA TECHNICAL SERVICES: 20 rows, none clean — Japanese ZETA (6031) EC software earnings; Japanese ZETA (6031) Q3 results; Japanese ZETA (6031) quarterly disclosure; Japanese ZETA (6031) review platform milestone
- CONTROL Quenora Plastics (made-up): 20 rows — Capacity Expansion Weighs on Margins as Utilization Ramps – Perivis; Eneco Refresh (ASX:ERG): How Are Resin Costs Affecting Its Water and P; Europe’s plastics recyclers are betting on 2030
- CONTROL Velora Plastics (made-up): 20 rows — Polyvel Europe opens new masterbatch plant in northern Germany - News ; Research Update: Logo Midco Ltd. Assigned Prelimi | S&P Global Ratings; Acquisition Makes Velogy Europe's Top Polymer Maker
- CONTROL Vorisca Paperboard (made-up): 20 rows — Clearwater debuts new CUK product as grades shift | Packaging Dive; Clearwater Paper Expands Product Portfolio by Launching New CUK Brand ; Fastmarkets conference NA: value, boxboard closures and trade shape th

**Linkup**

- ALL SIZE MIRACLES: 2 rows, none clean — Miracles personalized children's books
- BERKSHIRE LABELS: 2 rows, none clean
- CHARTER NEX FILMS: 1 rows, none clean
- Dine Cartonnages: 1 rows, none clean
- FYFF AG: 6 rows, none clean — Fyffes (banana/fruit company)
- GM HUB FACILITIES MARKETING E EVENTOS: 2 rows, none clean — GM 30 launches in South America; General Motors GM Next event in São Paulo
- SUITES OPERADORA DEL PACIFICO SA DE CV: 1 rows, none clean — GAP FIBRA trust fundraising
- Wise Foods: 2 rows, none clean
- CONTROL Velora Plastics (made-up): 1 rows — The Paper and Paperboard Packaging Market Benefits from E-Commerce SKU

**Perplexity Agent**

- CLOUDWORKS CONSULTING: 2 rows, none clean — Cloudworks Group Nordic Okta Partner of the Year; CrowdWorks Japan AI talent service registrations
- Entertainment Partners: 1 rows, none clean
- GANDHAR OIL REFINERY: 1 rows, none clean
- GENERATOR NEW ZEALAND: 2 rows, none clean — Genesis Energy Huntly power station investment; Himoinsa generator maker NZ subsidiary
- ICOF EUROPE: 1 rows, none clean — Philippine film International Co-Production Fund (ICOF)
- STERIMED: 2 rows, none clean — LSL Pharma's Steri-Med Pharma (Quebec)
- ZETA TECHNICAL SERVICES: 4 rows, none clean — Zeta Global (ad-tech) Q3 earnings; Zeta Global stock gains; Zeta Global stock performance
- CONTROL Velora Plastics (made-up): 1 rows — restor3d Announces Major Hip and Knee Portfolio Milestones Ahead of AA

**Perplexity Search**

- ALL SIZE MIRACLES: 19 rows, none clean — APN preliminary results on LSE; ASML Q3 results; Axon Q3 results; CorMedix acquiring Heron assets
- BERKSHIRE LABELS: 13 rows, none clean — APN preliminary results on LSE; BRC Inc. Q3 results; Berkshire Hathaway 10-Q filing; Berkshire Hathaway buybacks and earnings
- CARCANO ANTONIO: 8 rows, none clean — Belden industrial networking; Lockheed Martin and Nozomi Networks; Nozomi Networks and Lockheed Martin; Nozomi Networks product launch
- CLOUDWORKS CONSULTING: 13 rows, none clean — Cloudworks Group Nordic at Cyber Security Nordic; Cloudworks Group Nordic at Heliview IAM event; Cloudworks Group Nordic raffle at Cyber Security Nordic; Cloudworks Group Nordic sharing Gartner report
- Dine Cartonnages: 10 rows, none clean — APN preliminary results on LSE; Dine Brands Global restaurant company; Dine Brands Global restaurant company results; Nortier packaging 125th anniversary
- FYFF AG: 17 rows, none clean — Edible Garden beverage launch; FF EAI Robotics / Faraday Future; FF EAI Robotics Q3 results; Faraday Future
- Fritz Fross: 19 rows, none clean — ASML quarterly results; AST SpaceMobile filing; Amphenol quarterly results; Anthropic SEC filing
- GENERATOR NEW ZEALAND: 16 rows, none clean — Contact Energy electricity generator-retailer; Electricity Authority ruling on Genesis Energy; Generac quarterly results; Generate Biomedicines and Zealand Pharma deal
- GM HUB FACILITIES MARKETING E EVENTOS: 19 rows, none clean — GM Defense at AUSA; General Motors J.P. Morgan conference participation; General Motors Lansing hybrid production; General Motors Q3 2026 results
- GUANGDONG KANGHE NEW MATERIALS: 13 rows, none clean — Anhui Guofeng New Materials CSRC approval; Global New Material International award; Global New Material acquires Jihua Group; Guangdong Kitech New Material earnings
- ICOF EUROPE: 14 rows, none clean — APN preliminary results; Diginex supply chain platform; European food and flavor industry news roundup; ICG PLC interim results
- Little Island Productions: 2 rows, none clean — APN preliminary results
- NEW LONDON UTILITIES: 18 rows, none clean — APN preliminary results; DTE Energy sale of DTE Vantage; EDF buying Utilita parent Luxion; Emera, ATCO and Canadian Utilities deal
- NUBIZ PLASTIC: 17 rows, none clean — InterTabac/NUBIZ nicotine trade show; InterTabac/NUBIZ trade show highlights; NVIDIA Q3 results; NVIDIA supply chain commitments
- SEERTECH SOLUTIONS: 16 rows, none clean — Seer Inc. (proteomics) Q3 results; Seer, Inc. (proteomics) 10-Q filing; Seerist (security intelligence) event attendance; Seertech Corp (OTC stock STCRQ)
- SUITES OPERADORA DEL PACIFICO SA DE CV: 17 rows, none clean — ASUR Brazil airport expansion; GAP airport group Q3 analysis; GAP airport group Q3 results; GAP airport group earnings
- Sigma Chemtrade: 16 rows, none clean — Chemtrade Logistics EBITDA guidance; Chemtrade Logistics Q3 earnings call; Chemtrade Logistics Q3 earnings call transcript; Chemtrade Logistics Q3 results
- TAYLORED SERVICES: 9 rows, none clean — IREN Ltd SEC 10-Q filing; Taylor Devices stock analysis; Taylored Consultancy (UK compliance consultancy)
- TRICON DRY CHEMICALS: 12 rows, none clean — ALSOK/Nippon Dry-Chemical merger; Trican Well Service quarterly results
- Wise Foods: 15 rows, none clean — APN preliminary results; Cal-Maine Foods results; Nepra Foods PROPASTA launch; WH Smith preliminary results
- ZETA TECHNICAL SERVICES: 17 rows, none clean — Zeta Global (ad-tech) Q3 earnings; Zeta Global 8-K earnings filing; Zeta Global AthenaOS launch; Zeta Global Digital Audience acquisition
- CONTROL Quenora Plastics (made-up): 20 rows — Companies: 21598 articles – Plastics Information Europe; Plastics news on Companies | Plasteurope.com; Rhiannon Temporal - PlasticsIQ
- CONTROL Velora Plastics (made-up): 16 rows — Companies: 21598 articles – Plastics Information Europe; Plastics news on Companies | Plasteurope.com; Latest european plastics news | Plasteurope.com
- CONTROL Vorisca Paperboard (made-up): 19 rows — The Paper Activity | Latest Updates; Clearwater Paper Expands Product Portfolio by Launching New CUK Brand ; Most Recent Posts – TAPPI OnDemand

**Syracuse**

- FYFF AG: 2 rows, none clean — FFF Associates tariff refund lawsuit; FFF women-led startup fund
- NECTAR 360 SERVICES: 1 rows, none clean
- CONTROL Velora Plastics (made-up): 1 rows — restor3d Announces Major Hip and Knee Portfolio Milestones Ahead of AA

**Tavily**

- ALL SIZE MIRACLES: 2 rows, none clean — BioSpace biotech layoff tracker
- BERKSHIRE LABELS: 9 rows, none clean — Berkshire Hathaway / Buffett deal history; Canadian financial institution M&A; GSA Multiple Award Schedule changes; explainer on types of mergers
- CARCANO ANTONIO: 10 rows, none clean — 100 Women in Finance events, Alida Carcano; Crown Reserve Acquisition / Carvix merger; Silver Mountain Resources presentation
- CBS News: 11 rows, none clean — Carnovali-CBS Group investment; Commerce Bancshares acquisition; E.W. Scripps Q3 results; OpenAI Astra for Law product
- CHARTER NEX FILMS: 10 rows, none clean — Alibaba 20-F filing; FinTech in the Middle East report; Fujifilm integrated report; Gabelli funds commentary
- CHEP: 7 rows, none clean — Chess Consulting government contract policy recap; M&A software build vs buy blog; investment funds roundup; letter of intent red flags in M&A
- CLOUDWORKS CONSULTING: 11 rows, none clean — CME Group moving markets to the cloud; Canadian Oracle consultancy Cloudworks acquired by Accenture; Cloudworks Barcelona coworking directory entry; Financial advisory M&A trends
- Deloitte: 3 rows, none clean
- Dine Cartonnages: 20 rows, none clean — Aon risk diagnostic tools; Apple Q4 earnings; Aviva AI underwriting tool; Barry Callebaut strategy
- Entertainment Partners: 1 rows, none clean
- FLINT GROUP: 10 rows, none clean — Delta Air Lines quarterly results; Federal Reserve consumer finances survey; SPYR Inc. name change; US home services Flint Group acquired by Permira
- FYFF AG: 10 rows, none clean — Federated money market fund ratings; Fitch US leveraged finance M&A research; financial services compliance rules; private equity activity Q3 2026
- Fritz Fross: 5 rows, none clean — Best Law Firms 2027 publication; Financial regulation update; Fitch leveraged finance M&A research; US public M&A market update
- GENERATOR NEW ZEALAND: 10 rows, none clean — Alibaba SEC Form 20-F; Generator Hostels (London) directory profile; Infratil annual results presentation; New Zealand Energy Corp natural gas
- GM HUB FACILITIES MARKETING E EVENTOS: 11 rows, none clean — General Motors automation supplier bids; Goldman Sachs market outlook; Goldman Sachs retail voting programme; HubSpot AI platform blog
- GREEN BAY PACKAGING: 9 rows, none clean — Alibaba SEC 20-F filing; FinTech in Middle East report; Financial advisory M&A trends; McKinsey tech trends
- GUANGDONG KANGHE NEW MATERIALS: 5 rows, none clean — Kangda New Materials related-party guarantee; PMA Graphene acquiring Lanchuang Technology
- HAIER: 1 rows, none clean
- HPCL Mittal Energy: 11 rows, none clean — PKF Littlejohn capital markets deals page; PetroTal Energy Q1 results; PetroTal Energy Q3 update; ProVen VCT general meetings and merger
- ICOF EUROPE: 9 rows, none clean — MoFo financial regulation newsletter (swap/crypto rules); PPI backing USMCA renewal; US CBP importer of record rule; academic finance conference session on R&D collaboration
- IMPACT RETAIL: 2 rows, none clean — NetSuite supply chain best practices
- International Paper: 2 rows, none clean — Deloitte insurance industry outlook
- Jindal Films: 9 rows, none clean — Jindal Stainless ESG profile; aerospace & defence M&A trends; consumer products M&A update; general megadeal M&A trends
- Klockner Pentaplast: 10 rows, none clean — Coty Inc. proxy statement; packaging M&A monthly roundup; plastics industry people-moves live blog; printing-industry M&A consolidator report
- Klöckner Pentaplast: 11 rows, none clean — Celestica investor day presentation; Compass Group FY26 results; Deloitte manufacturing industry outlook; JPMorgan note on US supply chains
- LUSHA SYSTEMS: 1 rows, none clean
- Linklaters: 1 rows, none clean
- Little Island Productions: 11 rows, none clean — AEC engineering M&A news; AI data center construction legal alert; Amwins insurance market outlook; Deloitte banking outlook
- NECTAR 360 SERVICES: 9 rows, none clean — Mabwell Nectin-4 ADC clinical data; Nectar AI creator outreach agent; Nectar Amazon agency Customer Atlas; Nectar agentic growth platform Creator Agent
- NEW LONDON UTILITIES: 11 rows, none clean — Convatec credit rating upgrade; Kamada biosimilars; Telecom Plus acquisition of Hedge; global M&A market trends
- NUBIZ PLASTIC: 20 rows, none clean — Balrampur Chini bioplastics investment; Barry Callebaut strategy; Baselayer Series A; Beauty packaging news roundup, TNT Group
- PHDATA: 1 rows, none clean
- QUICK MART: 1 rows, none clean
- RAINFOCUS: 9 rows, none clean — GrowthCap list of top software investors; R&W insurance market and AI deal activity; Rainfall Health (healthcare compliance partners); Rainier Acquisition SPAC combining with Epicrispr
- REGUS BUSINESS CENTERS: 8 rows, none clean
- SEERTECH SOLUTIONS: 1 rows, none clean
- SPUR REPLY: 1 rows, none clean
- STERIMED: 11 rows, none clean — Indian Sterimed Medical Devices Pvt Ltd; LSL Pharma Q3 results; STERIS acquiring Xodus Medical; STERIS plc quarterly results
- SUITES OPERADORA DEL PACIFICO SA DE CV: 10 rows, none clean — GAP airport group dividend; GAP airport group share upgrade; Logistic Properties of the Americas Peru development; MAQCA M&A digest bulletin
- Sigma Chemtrade: 11 rows, none clean — Chemtrade Logistics Q3 earnings call transcript; Chemtrade Logistics unitholder approval; Global chemicals industry outlook; PPC Partners acquires American Metalcraft
- TAYLORED SERVICES: 10 rows, none clean — Deloitte and accounting tech news roundup; Deloitte insurance industry outlook; SAP autonomous enterprise AI; SEC private markets retail access proposals
- TRICON DRY CHEMICALS: 7 rows, none clean — Tricon Infra Buildtech, Pune construction company directory entry
- Universal McCann: 8 rows, none clean — Avilease aircraft leasing bond offering circular; Clifford Chance financial regulatory briefing; Cynopsis newsletter on WPP and Skydance merger; Paramount/Warner Bros. Discovery and Universal Pictures M&A cases
- Wise: 9 rows, none clean — Deloitte manufacturing industry outlook; McKinsey global banking review; 'wise' as part of an ordinary word; bone fixation screws market report; engineering firm M&A news (Aeterna Group)
- Wise Foods: 8 rows, none clean — Capstone beverage market update; World Flavors sale to Main Street Capital; consumer products M&A outlook; general M&A market commentary
- ZETA TECHNICAL SERVICES: 12 rows, none clean — Middle-market M&A roundup mentioning Zeta Global; Zeta Global M&A strategy; Zeta Global Q3 results; Zeta Global Tealium acquisition
- CONTROL Quenora Plastics (made-up): 4 rows — EU 10/2011 Amendment: 2026/2412 Adds Four New Substances; Chemicals and Plastics Industry M&A Report Fall 2026 | Corporate Finan; Top 30 Plastic Additives Market Companies in 2026
- CONTROL Velora Plastics (made-up): 7 rows — Plastics Sector M&A Update - RL Hulett; News; Industrials Press Release News | GlobeNewswire
- CONTROL Vorisca Paperboard (made-up): 6 rows — Sappi, UPM Offer Remedies to Win EU Antitrust Approval for Paper Joint; dsm-firmenich Unveils Noviwest and Panavora as Future Standalone Anima; New Owner, Tighter Focus: Panavora Outlines Post-Split Strategy - Euro

⚠ Answered by two or more providers that left other controls unanswered — check the headlines in case this made-up name belongs to a real company: Velora Plastics

---

## Spend (harness — reported, not scored)

From the run's `usage.jsonl`: every API call made for the companies, including control companies, and failed calls. Cost is the provider's own figure where its API reports one, otherwise the list price in `utils.py` on the date shown. A *useful* query is one whose shown rows could feed a pipeline unfiltered: at least one clean row and at least 67% of them clean. *Per useful query* divides all spend, including calls that returned nothing, junk or answers for made-up companies, by those, so it is the price of a result worth acting on. Spend does not enter any score.

| Provider | tier | calls | failed | spend | per query | useful companies | per useful query | cost source |
|---|---|---|---|---|---|---|---|---|
| Exa | auto | 62 | 0 | $1.05 | $0.0170 | 26 | $0.0405 | reported by API |
| Linkup | standard | 62 | 0 | $0.3720 | $0.0060 | 14 | $0.0266 | list price 2026-12-08 |
| Perplexity Agent | fast | 62 | 0 | $0.1183 | $0.0019 | 26 | $0.0046 | reported by API |
| Perplexity Search | – | 62 | 0 | $0.3100 | $0.0050 | 14 | $0.0221 | list price 2026-12-08 |
| Syracuse | – | 62 | 0 | – | – | 22 | – | no price set |
| Tavily | basic | 62 | 0 | $0.4960 | $0.0080 | 2 | $0.2480 | credits reported x $0.008/credit (pay-as-you-go, 2026-12-08) |

---

## Result count: top 5 / 10 / 20 (harness — reported, not scored)

Each provider's rows cut to its own first *k* results, as if the call had asked for *k* — the same labels, flags and *useful* rule as above, over all 62 companies queried (controls included). Exa's cost is repriced to *k* results; the others charge per call whatever the count. A provider that returns fewer than *k* results is the same at every larger *k*. The scores above are at the full list; this table is not scored.

![Cost per query against share of useful companies, per provider and result count](cost-quality-companies-20261214-103459.svg)

| Provider | top k | rows | precision | answered | useful | useful share | per query | per useful query | Syracuse matches at |
|---|---|---|---|---|---|---|---|---|---|
| Exa | 5 | 310 | 5.0 | 38 | 27 | 44% | $0.0070 | $0.0161 | $0.0057 |
| Exa | 10 | 620 | 4.6 | 39 | 27 | 44% | $0.0070 | $0.0161 | $0.0057 |
| Exa | 20 | 1240 | 4.4 | 39 | 26 | 42% | $0.0170 | $0.0405 | $0.0144 |
| Linkup | 5 | 169 | 5.4 | 36 | 14 | 23% | $0.0060 | $0.0266 | $0.0094 |
| Linkup | 10 | 193 | 5.3 | 36 | 14 | 23% | $0.0060 | $0.0266 | $0.0094 |
| Linkup | 20 | 193 | 5.3 | 36 | 14 | 23% | $0.0060 | $0.0266 | $0.0094 |
| Perplexity Agent | 5 | 122 | 7.1 | 31 | 26 | 42% | $0.0019 | $0.0046 | $0.0016 |
| Perplexity Agent | 10 | 145 | 7.1 | 31 | 26 | 42% | $0.0019 | $0.0046 | $0.0016 |
| Perplexity Agent | 20 | 150 | 7.1 | 32 | 26 | 42% | $0.0019 | $0.0046 | $0.0016 |
| Perplexity Search | 5 | 307 | 3.1 | 34 | 11 | 18% | $0.0050 | $0.0282 | $0.0100 |
| Perplexity Search | 10 | 609 | 3.2 | 37 | 13 | 21% | $0.0050 | $0.0238 | $0.0085 |
| Perplexity Search | 20 | 1012 | 3.5 | 38 | 14 | 23% | $0.0050 | $0.0221 | $0.0079 |
| Syracuse | 5 | 122 | 7.7 | 27 | 18 | 29% | – | – | – |
| Syracuse | 10 | 216 | 7.9 | 27 | 20 | 32% | – | – | – |
| Syracuse | 20 | 381 | 8.0 | 27 | 22 | 35% | – | – | – |
| Tavily | 5 | 266 | 1.5 | 13 | 4 | 6% | $0.0080 | $0.1240 | $0.0440 |
| Tavily | 10 | 469 | 1.3 | 13 | 2 | 3% | $0.0080 | $0.2480 | $0.0880 |
| Tavily | 20 | 507 | 1.2 | 13 | 2 | 3% | $0.0080 | $0.2480 | $0.0880 |

*matches at*: the price per call at which that provider, as it answered at its full list, would cost the same per useful company as the row's provider at that result count.

---

## How sure is the ranking? (harness)

The queried companies were resampled 2000 times and
precision, coverage, final score and rank recounted each time. Ranges are
95%. This covers only which items were queried — the judge's axes and
the row labels are held fixed — so the real uncertainty is wider.
Providers ahead of the next in under 90% of
resamples are not clearly separated from it.

| Rank | Provider | final | precision | coverage | held rank | ahead of next |
|---|---|---|---|---|---|---|
| 1 | Syracuse | 7.22 (6.8–7.6) | 7.2–8.7 | 2.7–5.4 | 91% | 91% |
| 2 | Perplexity Agent | 6.83 (6.2–7.4) | 6.1–8.1 | 2.2–5.8 | 91% | 100% |
| 3 | Linkup | 5.47 (4.9–6.0) | 4.5–6.1 | 2.7–6.3 | 99% | 99% |
| 4 | Exa | 4.92 (4.1–5.7) | 3.3–5.4 | 0.3–5.1 | 99% | 100% |
| 5 | Perplexity Search | 3.92 (3.2–4.6) | 2.6–4.3 | 0.0–4.7 | 100% | 100% |
| 6 | Tavily | 1.12 (0.9–1.4) | 0.6–1.9 | 0.0–0.0 | 100% | — |

---

## Spelling-variant consistency (harness — authoritative)

Entities queried under two spellings that differ only by accent, case or
punctuation. Overlap is the share of returned URLs common to both.

**Klockner Pentaplast vs Klöckner Pentaplast**

| Provider | articles for “Klockner Pentaplast” | articles for “Klöckner Pentaplast” | shared URLs | overlap | read |
|---|---|---|---|---|---|
| Syracuse | 7 | 7 | 7/7 | 100% | identical results — spelling-insensitive |
| Exa | 20 | 20 | 10/30 | 33% | largely different results for the two spellings ⚠ |
| Linkup | 7 | 6 | 1/12 | 8% | largely different results for the two spellings ⚠ |
| Perplexity Search | 17 | 16 | 9/24 | 38% | largely different results for the two spellings ⚠ |
| Perplexity Agent | 3 | 4 | 2/5 | 40% | largely different results for the two spellings ⚠ |
| Tavily | 10 | 11 | 1/20 | 5% | largely different results for the two spellings ⚠ |

---

## Provider self-reported relevance (harness — authoritative)

What each provider said about its own results. Never used to filter them. "Weak items" are queries the provider answered while scoring every article it returned below 0.2.

| Provider | scored | median | weak items | read |
|---|---|---|---|---|
| Syracuse | 0/380 | — | 0 | returns no relevance score — caller cannot triage its results |
| Exa | 0/1180 | — | 0 | returns no relevance score — caller cannot triage its results |
| Linkup | 0/192 | — | 0 | returns no relevance score — caller cannot triage its results |
| Perplexity Search | 0/957 | — | 0 | returns no relevance score — caller cannot triage its results |
| Perplexity Agent | 0/149 | — | 0 | returns no relevance score — caller cannot triage its results |
| Tavily | 490/490 | 0.158 | 4 | 56% of its results scored below 0.2; 4 items answered with 46 articles it scored entirely below 0.2 ⚠ |
