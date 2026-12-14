# Industries Analysis — 20261214-103459

*Model: claude-opus-5-5 (effort high) | Max articles per topic per provider: 20*

*Provider labels were anonymised. See `decode-key-20261214-103459.json` to decode.*

---

```json
{
  "query_type": "industries",
  "providers": [
    {
      "label": "A",
      "axes": {
        "precision": {"score": 4, "evidence": [
          "PE Resins | US: 19 of 20 rows labelled OFF-TOPIC, e.g. 'BASF opens $1B MDI plant in Louisiana' and 'Wisner Baum Takes on Chlorpyrifos Manufacturers'; only 'LyondellBasell Profit Jumps as PE Prices Rebound' is on-topic",
          "Packaging Boxes | IN: 18 of 20 off-topic, including Ball Corp aluminium can plant coverage repeated four times and 'Henkel opens new warehouse in Bengaluru'",
          "Cheese, Cultures, Milk Powders | US: 14 of 20 labelled, e.g. 'Nestlé Data Breach Investigation' and 'Tillamook teams with Rachel Antonoff for Grilled Cheese Skirts'",
          "Strongest items: IT & TELECOM | Northern Africa ('Telecom Egypt Q3 2026 slides', 'Maroc Telecom Sales Up 5%') and Molasses | Oceania (2 of 2 Fiji Times cane stories) are mostly clean"
        ]},
        "coverage": {"score": 6, "evidence": [
          "Header answered: 17/20; Converter Foil | Northern America, Film | CN and LABORATORY | Africa returned no results",
          "LIQUIDS | Southern Africa returned a single off-topic row ('TNPA concludes five terminal operator agreements'), so it has no real coverage",
          "PE Resins | US and Packaging Boxes | IN each have only 1–2 on-topic rows out of 20"
        ]},
        "metadata_integrity": {"score": 10, "evidence": [
          "Header: no-date 0 (0%), stale 0 (0%), no-publisher 0 (0%), misdated 0",
          "Publishers are named throughout, e.g. 'Construction News', 'ScanX News' and 'Fiji Times' rows"
        ]},
        "story_quality": {"score": 5, "evidence": [
          "Many summaries only restate the headline, e.g. 'OHLA stock jumps 18 % on sale of Czech unit for €295 million to Vinci.' and 'Jyoti CNC Automation Q2FY27 Results: Standalone net profit up 46 % YoY.'",
          "Good rows add figures, e.g. Paper | Northern Europe 'Metsä Tissue Cancels Planned UK Tissue Mill' (240,000 tonnes capacity) and Berkeley Group (£1,029.9m sales)",
          "Lifeway Foods summary on app.moby.co carries promotional boilerplate: 'Our analysts just identified a stock with the potential to be the next Nvidia'",
          "No relevance score is returned, so the caller cannot triage results"
        ]},
        "trust": {"score": 8, "evidence": [
          "Header: errors 0, misdated 0",
          "CONSTRUCTION | Europe: the 'Vinci ... Backed A £7 Billion Airport Expansion Plan' headline carries a summary about the OHLA ŽS acquisition, so headline and body do not match",
          "Several rows labelled 'Yahoo Finance' resolve to tikr.com or fool.com referral links, a mild source-attribution looseness"
        ]}
      },
      "verdict": "Clean metadata and named publishers, but roughly half of what it returns is wrong-segment corporate noise, and it returned nothing at all for three topics."
    },
    {
      "label": "B",
      "axes": {
        "precision": {"score": 7, "evidence": [
          "CONSTRUCTION | Europe: 20 of 20 on-topic, e.g. 'Earnings call transcript: Instalco Q3 2026 margin gains' and 'EU clears Kesko's €1.2bn takeover of Brødrene Dahl'",
          "Converter Foil | Northern America: weakest item, with about 9 OFF-TOPIC plus 5 NAME-DROP rows of 20, e.g. 'Novelis Produces First Coil' (can and auto sheet) and 'Solus ... Quebec Battery-Foil'",
          "Molasses | Oceania: off-region rows such as 'Barbados offered technical help for white sugar production' and 'U.S. import ban on Canadian molasses', plus 2 market-report press releases",
          "Header mkt-report 10 (2%) and not-news 0; PAPER | Northern Europe has 2 Arctic Paper BAD URL rows"
        ]},
        "coverage": {"score": 9, "evidence": [
          "Header answered: 20/20, with real on-topic stories in nearly every item",
          "Hard items covered: LABORATORY | Africa ('Wallace Instruments Establishes First African Operation in Côte d'Ivoire') and Film | CN ('Hubei Jiayue ... USD 450m in four BOPP film lines')",
          "Weakest coverage is Converter Foil | Northern America, where only a few rows (Reynolds Q3 transcript, Kibar West Virginia) fit the aluminium converter-foil sense"
        ]},
        "metadata_integrity": {"score": 6, "evidence": [
          "Header: no-publisher 400 (100%), but every row shows its domain, e.g. '(trans.info)' and '(packagingnews.com.au)'",
          "Header: no-date 0, stale 1, misdated 1 (Mapei South Africa liquid plant, url 2026-07-28)"
        ]},
        "story_quality": {"score": 6, "evidence": [
          "Most summaries carry specifics, e.g. Road Freight | Europe 'Ti's capacity index rose to 84.9' and Whey | Northern Europe 'WPC-80 ... trading at a little above €14,800 per tonne'",
          "Film | CN summaries are largely in Chinese (e.g. '德冠新材第十二条功能性BOPP生产线开机试产'), and PROFESSIONAL SERVICES | LATAM is mostly Spanish or Portuguese, which fails the English requirement",
          "Some snippets are fragmentary scrapes with '...' gaps, e.g. the Saputo Q2 FY27 presentation text 'O U R S P E C I A L I Z E D'",
          "No relevance score is returned"
        ]},
        "trust": {"score": 7, "evidence": [
          "Header: errors 0, misdated 1",
          "PAPER | Northern Europe: Arctic Paper URLs contain the literal placeholder 'news.cision.com/arctic-paper/Index/b/47104/[URL%20to%20the%20release]', a suspicious malformed URL",
          "LIQUIDS | Southern Africa: a comptrib.co.za 'Info Library' BAD URL row does not lead to the described consent-agreement story"
        ]}
      },
      "verdict": "The most consistently on-topic, deep result set; its costs are a total absence of publisher names, substantial non-English content, and a few malformed URLs."
    },
    {
      "label": "C",
      "axes": {
        "precision": {"score": 5, "evidence": [
          "Header no-date 68 (54%): undated rows such as 'European Construction Quarterly | Q2 2026 | Munich Strategy' cannot be confirmed as recent",
          "CONVERTING AND FINISHING MACHINES | Southern Asia: 4 rows, of which 2 are OFF-TOPIC (UPM label factory, ROTOCON slitter), 1 is a market report and 1 is a Substack blog",
          "LIQUIDS | Southern Africa: 3 of 5 are IndexBox or Reed Intelligence market-report pages, plus an off-topic Henkel talent profile",
          "Stronger items: Road Freight | Europe ('EU tightens roadside checks for trucks and vans') and Whey | Northern Europe (FoodNavigator and DairyReporter whey-supply pieces) are largely on-topic"
        ]},
        "coverage": {"score": 7, "evidence": [
          "Header answered: 20/20, but depth is thin at 4–10 rows per item",
          "Molasses | Oceania: all 5 rows are NAME-DROP (Flavorist roundups, CANEGROWERS price note)",
          "LABORATORY | Africa: only 2 rows ('Complete Polymer Analysis by Anton Paar Southern Africa', Cape Times DNA backlog) are on-region"
        ]},
        "metadata_integrity": {"score": 2, "evidence": [
          "Header: no-date 68 (54%), which alone holds this axis at or below 3",
          "Header: partial-date 5, e.g. HR SERVICES | Mid Atlantic '2026-12 (exact day not provided)', though no-publisher is 0"
        ]},
        "story_quality": {"score": 8, "evidence": [
          "Most summaries add facts beyond the headline, e.g. CONSTRUCTION | Europe 'Gratte Brothers ... pre-tax profit of £11.7 million' and PAPER 'Norske Skog ... up to NOK 850 million to rebuild PM6'",
          "A minority admit thinness, e.g. IT & TELECOM 'The available source excerpt does not provide further details' (Algeria Trans-Saharan backbone)",
          "PROFESSIONAL SERVICES | LATAM English-language sources (BNamericas, FinTech Futures) are summarised in Spanish, and Film | CN in Chinese",
          "No relevance score is returned"
        ]},
        "trust": {"score": 7, "evidence": [
          "Header: errors 0, misdated 0",
          "Summaries are provider-written paraphrases ('The supplied report says...'), so their facts are the provider's claims rather than source text",
          "Logistics | Western Africa: 'An unnamed African logistics startup reportedly raised $12 million' is vaguely sourced, but there are no suspicious URLs"
        ]}
      },
      "verdict": "Writes excellent, fact-dense summaries over a small result set, but more than half its rows carry no date, which cripples its usability for recency-sensitive work."
    },
    {
      "label": "D",
      "axes": {
        "precision": {"score": 3, "evidence": [
          "Header mkt-report 112 (31%): Molasses | Oceania has 13 of 15 market-report pages (e.g. 'Global Liquid Molasses Market 2026 by Manufacturers') and SOLVENTS has 13 of 19",
          "PROFESSIONAL SERVICES | LATAM: about 12 latinlawyer.com tag, person or industry index pages flagged BAD URL or NOT-NEWS, e.g. 'Fernando Xavier in our news'",
          "Packaging Boxes | IN: justdial.com product listings ('Packaging Box at Best Price') and ET topic pages; header not-news 11",
          "Best item: PAPER | Northern Europe is mostly genuine UPM/Sappi JV and Sylvamo coverage ('UPM and Sappi JV unlikely to proceed')"
        ]},
        "coverage": {"score": 7, "evidence": [
          "Header answered: 20/20, and most items include some genuine news, e.g. IT & TELECOM 'Libya's O3 Group bets nearly $1bln'",
          "Molasses | Oceania has only one real story ('Australian canegrowers demand ethanol mandate'), and LABORATORY | Africa only ~3"
        ]},
        "metadata_integrity": {"score": 5, "evidence": [
          "Header: no-publisher 361 (100%), stale 3, misdated 4; no-date 0",
          "Domains are shown, e.g. '(indexbox.io)' and '(latinlawyer.com)'"
        ]},
        "story_quality": {"score": 4, "evidence": [
          "Summaries are raw page scrapes that repeat the headline with '#' markup, e.g. 'Hapag-Lloyd opens Lomé office ... # Hapag-Lloyd opens Lomé office as West Africa network grows'",
          "Navigation and listing text instead of a story, e.g. CONSTRUCTION 'BRG Building Solutions | market intelligence | Page 28 of 157'",
          "Some rows do carry figures, e.g. Film | CN 'China's BOPET film exports rose 17.9% YoY to 716,000 tons'",
          "No relevance score is returned"
        ]},
        "trust": {"score": 4, "evidence": [
          "Header misdated 4, e.g. Packaging Boxes | IN kraft-paper article (page 2026-10-10, presented as 2026-12-13) and Film | CN ssmeshfilters page (page 2024-09-13)",
          "Specific dates are assigned to undated index pages such as 'Installatie & Bouw Vlaanderen' homepage and 'hrtechedge.com/category/employee-benefits/page/9/'",
          "IT & TELECOM: etisalat–Salesforce page shows 'Date: 2026-10-29' but is dated 2026-12-08, another fabricated-looking date"
        ]}
      },
      "verdict": "Has broad nominal coverage, but its results are dominated by market-report landing pages, tag/archive URLs and questionable dates."
    },
    {
      "label": "E",
      "axes": {
        "precision": {"score": 7, "evidence": [
          "Film | CN: clean BOPP/BOPET market coverage, e.g. 'China BOPP prices hit new high on cost push' (Mysteel) and 'BOPET film export in the first three quarters of 2026'",
          "Misdated stale rows passed off as recent: Road Freight | Europe 'C.H. Robinson ... sell its European surface transportation business to sennder' (page 2024-08-05) and Packaging Boxes | IN corrugated pulp story (page 2021-03-11)",
          "PROFESSIONAL SERVICES | LATAM: both rows are latinlawyer.com index pages (BAD URL / NOT-NEWS); PAPER | Northern Europe has 3 BAD URL index pages of 5"
        ]},
        "coverage": {"score": 8, "evidence": [
          "Header answered: 20/20, with real stories even for hard items, e.g. LABORATORY | Africa 'MECANMED delivers laboratory equipment to Midlands State University'",
          "Thin items: HR SERVICES | Mid Atlantic has 2 rows (FEHB 2027 changes plus a name-drop), and PROFESSIONAL SERVICES | LATAM has no openable on-topic article"
        ]},
        "metadata_integrity": {"score": 8, "evidence": [
          "Header: no-date 0, no-publisher 0, stale 4 (4%), misdated 4",
          "Publishers are named throughout, e.g. 'Reuters', 'USDA Agricultural Marketing Service' and 'The Fiji Times'"
        ]},
        "story_quality": {"score": 8, "evidence": [
          "Specific, actionable summaries, e.g. SOLVENTS 'China's MEK price fell 26.30% in November ... RMB 6,866 per ton' and Molasses | Oceania '112,992 tonnes of sugar and 51,007 tonnes of molasses'",
          "A minority admit thin content, e.g. EXTERNAL MANUFACTURING 'Specialty Coating Systems ... listing ... does not provide further details'",
          "No relevance score is returned"
        ]},
        "trust": {"score": 6, "evidence": [
          "Header: misdated 4 (4%), errors 0; e.g. Converter Foil Novelis Bay Minette profile (archive 2022-08-10) dated 2026-11-27",
          "Specific stories are attributed to index URLs, e.g. 'Mexico's Banco Compartamos issues social bonds' → latinlawyer.com/industry/financial-services and 'Sartori ... $47 Million' → cheesereporter.com topics page"
        ]}
      },
      "verdict": "Compact, well-summarised and mostly on-target, but undermined by a handful of misdated old articles and stories pinned to index-page URLs."
    },
    {
      "label": "F",
      "axes": {
        "precision": {"score": 1, "evidence": [
          "Self-reported relevance: 81% of results scored below 0.2, and 9 items were answered with 106 articles it scored entirely below 0.2, e.g. Film | CN (20 articles, best 0.138) and HR SERVICES (20, best 0.118)",
          "Film | CN: PitchBook PE articles and cinema stories ('Saudi Film Commission recognised', 'Avengers Studio AGBO') instead of BOPP/BOPET",
          "PACKAGING | Oceania: 17+ Beauty Packaging rows such as 'Curology Partners with Dove Cameron'; HR SERVICES | Mid Atlantic is mostly InsuranceNewsNet stock-trade filings",
          "Rare on-topic rows only, e.g. SOLVENTS 'Adperma's Haldia phenol-acetone plant' and 'MaserGrup uses M&A to add to pouch production'"
        ]},
        "coverage": {"score": 2, "evidence": [
          "Header answered: 20/20, but most items have zero on-topic articles: Converter Foil, Cheese US, Whey Northern Europe, Packaging Boxes IN and LIQUIDS are only market-report pages",
          "Road Freight | Europe returns US truckload content (FleetOwner 'Spot rates remain flat for a second week'); PROFESSIONAL SERVICES | LATAM returns a single 'Deloitte 2027 Insurance Outlook' row"
        ]},
        "metadata_integrity": {"score": 5, "evidence": [
          "Header: no-publisher 206 (100%), no-date 3 (1%), stale 2, misdated 2",
          "The undated rows are Facebook posts under PE Resins | US, e.g. 'Sourcing recycled HDPE for SS1 and SS2 black bag production'"
        ]},
        "story_quality": {"score": 2, "evidence": [
          "Beauty Packaging rows carry boilerplate: 'Subscribe Now. Subscribe to Beauty Packaging Magazine for the latest trends'",
          "InsuranceNewsNet rows carry paywall notices: 'This article is available to Insider Pro subscribers only'",
          "IndexBox rows carry table-of-contents text: '1. MARKET SIZE: HISTORICAL DATA (2012–2025) AND FORECAST'"
        ]},
        "trust": {"score": 5, "evidence": [
          "Header: errors 0, misdated 2, e.g. PAPER 'McKinsey Technology Trends Outlook' (archive 2025-10-31) and the Fortune Business Insights conduit report (archive 2019-12-16)",
          "Header dup 8 (4%): the same Norck press release appears three times and the ScienceDaily sweetener study twice under different URL forms",
          "No fabricated URLs, but it knowingly ships results it scored as near-irrelevant"
        ]}
      },
      "verdict": "Returns mostly irrelevant feed filler that its own scores mark as weak, with boilerplate summaries and almost no usable industry coverage."
    }
  ]
}
```

## Notes

Provider F's self-reported relevance scores are a reliable alarm in this run. Every item it scored entirely below 0.2 (Film CN, HR Mid-Atlantic, Packaging Oceania) turned out to be off-topic filler. A caller filtering on its own scores would have discarded nearly everything, yet the provider still shipped it.

Across providers, intent-heavy topics such as PE Resins US, Converter Foil and External Manufacturing/Tolling were the hardest. Several providers drifted into adjacent segments: MDI plants, battery foil, aerospace composites. Market-report landing pages were the other main contaminant, overwhelmingly in D.

The strongest-looking providers have real weaknesses:
- **B:** never names a publisher, ships substantial Chinese, Spanish and Finnish content, includes a cision URL with a literal '[URL to the release]' placeholder, and drifts badly on Converter Foil.
- **E:** returns thin result sets (2–3 rows on several items) and several misdated old articles, including a 2021 Indian corrugated story and a 2024 C.H. Robinson deal stamped December 2026. It also attaches specific headlines to index-page URLs, so the caller cannot open the story described.
- **C:** has the best summaries, but its 54% no-date share makes it unreliable for any time-bounded use.

---

## Recomputed scorecard (harness — authoritative)

Axis scores are the model's; `weighted`, `final`, caps and the ranking
are recomputed by the harness. If numbers in the raw output above
disagree, this table wins.

| Rank | Provider | precision | coverage | metadata_integrity | story_quality | trust | weighted | final | caps |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 7.5 | 10.0 | 5.9 | 6 | 7 | 7.46 | 7.46 | — |
| 2 | A | 4.0 | 7.5 | 10.0 | 5 | 8 | 6.35 | 6.35 | — |
| 3 | C | 2.9 | 5.0 | 0.7 | 8 | 7 | 4.37 | 4.37 | metadata_hard, precision |
| 4 | E | 7.3 | 9.0 | 8.5 | 8 | 3.5 | 7.35 | 4.0 | trust |
| 5 | D | 3.7 | 10.0 | 5.6 | 4 | 4 | 5.33 | 4.0 | trust |
| 6 | F | 0.2 | 0.0 | 5.4 | 2 | 5 | 1.93 | 1.93 | precision |

---

## Row labels (harness — authoritative)

Every shown row was labelled in separate per-topic passes (3, majority kept; *split votes* counts rows the passes disagreed on, which are never counted clean without a majority); precision
and coverage are counted from those labels and replace the judge's
scores (shown in brackets). A row is clean if on-target and not flagged as duplicate, stale, undated or not-news, or as a market report beyond the first 2 for its topic.
*Padded* topics were answered only with false positives; each padded topic cancels 1 answered topic in coverage.

| Provider | precision | coverage | clean rows | off-topic | name-drop | not-news | bad URL | flagged | answered | padded | unlabelled | split votes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Exa | 7.5 (7) | 10.0 (9) | 301/400 | 47 | 39 | 9 | 3 | 1 | 20/20 | 0 | 0 | 40 |
| Linkup | 2.9 (5) | 5.0 (7) | 36/126 | 12 | 28 | 8 | 0 | 42 | 15/20 | 5 | 0 | 17 |
| Perplexity Agent | 7.3 (7) | 9.0 (8) | 67/92 | 4 | 5 | 2 | 10 | 4 | 19/20 | 1 | 0 | 8 |
| Perplexity Search | 3.7 (3) | 10.0 (7) | 133/361 | 35 | 39 | 75 | 39 | 40 | 20/20 | 0 | 0 | 35 |
| Syracuse | 4.0 (4) | 7.5 (6) | 113/282 | 151 | 17 | 1 | 0 | 0 | 16/20 | 1 | 0 | 34 |
| Tavily | 0.2 (1) | 0.0 (2) | 4/206 | 150 | 27 | 25 | 0 | 0 | 3/20 | 17 | 0 | 9 |

metadata_integrity is computed from every returned row: 10 minus 17 × the undated-or-stale share, 4 × the no-publisher share and 3 × the partial-date share (a month-level date inside the window) and 34 × the misdated share. The judge's score is in brackets.

*Misdated* rows carry a date that independent evidence contradicts: the page's own date, the Internet Archive's first capture or a date in the URL shows the article existed more than 7 days earlier. *Checked* counts the rows that had such evidence; the rest are unknown and cost nothing. A misdated row whose real date is outside the window is stale for precision, and every misdated row caps trust at 10 − 1.5 × its percentage of rows.

| Provider | metadata_integrity | rows | no-date | stale | partial-date | no-publisher | misdated (of which stale) | checked | trust ceiling |
|---|---|---|---|---|---|---|---|---|---|
| Exa | 5.9 (6) | 400 | 0 | 0 | 0 | 400 | 1 (1) | 211 | 9.6 |
| Linkup | 0.7 (2) | 126 | 68 | 0 | 5 | 0 | 0 (0) | 46 | – |
| Perplexity Agent | 8.5 (8) | 92 | 0 | 0 | 0 | 0 | 4 (4) | 50 | 3.5 |
| Perplexity Search | 5.6 (5) | 361 | 0 | 0 | 0 | 361 | 4 (3) | 196 | 8.3 |
| Syracuse | 10.0 (10) | 282 | 0 | 0 | 0 | 0 | 0 (0) | 177 | – |
| Tavily | 5.4 (5) | 206 | 3 | 0 | 0 | 206 | 2 (2) | 100 | 8.5 |

**Exa: confirmed misdated rows**

- LIQUIDS | Southern Africa: "Mapei South Africa Commissions New Liquid Plant in Germiston, Gauteng | Mapei" dated 2026-11-20T10:53:02.000Z, but url 2026-07-28 (stale) — https://www.mapei.com/za/en/news-and-events/event-detail/2026/07/28/mapei-south-africa-commissions-new-liquid-plant-in-g

**Perplexity Agent: confirmed misdated rows**

- Packaging Boxes | IN: "Corrugated box industry faces raw material crisis due to export of pulp to China" dated 2026-12-13, but page 2021-03-11 (stale) — https://economictimes.indiatimes.com/industry/indl-goods/svs/packaging/corrugated-box-industry-faces-raw-material-crisis
- Road Freight | Europe: "C.H. Robinson announces agreement to sell its European surface transportation business to " dated 2026-12-11, but page 2024-08-05 (stale) — https://www.freshplaza.com/north-america/article/9646769/c-h-robinson-announces-agreement-to-sell-its-european-surface-t
- Converter Foil | Northern America: "Novelis Aluminium Recycling and Rolling Plant, Bay Minette, US" dated 2026-11-27, but archive 2022-08-10 (stale) — https://www.packaging-gateway.com/projects/novelis-aluminium-recycling-and-rolling-plant-bay-minette-us/
- PACKAGING | Oceania: "Sale agreed for Pro-Pac regional packaging operations" dated 2026-12-11, but page 2026-01-23 (stale) — https://www.freshplaza.com/oceania/article/9804211/sale-agreed-for-pro-pac-regional-packaging-operations/

**Perplexity Search: confirmed misdated rows**

- Packaging Boxes | IN: "Why are Kraft paper prices rising in India? Corrugated box makers face 25% cost surge" dated 2026-12-13, but page 2026-10-10 — https://economictimes.indiatimes.com/industry/indl-goods/svs/paper-/-wood-/-glass/-plastic/-marbles/why-are-kraft-paper-
- Packaging Boxes | IN: "Corrugated box manufacturers warn of severe cost surge, call for price revision and policy" dated 2026-11-20, but page 2026-04-16 (stale) — https://economictimes.indiatimes.com/industry/indl-goods/svs/packaging/corrugated-box-manufacturers-warn-of-severe-cost-
- Film | CN: "Current situation and trend of China's plastic film industry | Weifang Bright Master And" dated 2026-11-11, but page 2024-09-13 (stale) — https://www.ssmeshfilters.com/cuu5a5p-metalized-films/news/current-situation-and-trend-of-china-s-plastic-film-industry-
- PACKAGING | Oceania: "Australia and Oceania - Uncoated Kraft Liner - Market ..." dated 2026-09-23, but archive 2023-04-02 (stale) — https://www.indexbox.io/store/australia-and-oceania-uncoated-kraft-liner-market-analysis-forecast-size-trends-and-insigh

**Tavily: confirmed misdated rows**

- CONSTRUCTION | Europe: "Electrical Conduit Market Size, Industry Share | Forecast, 2026-2034" dated Mon, 16 Nov 2026 00:00:00, but archive 2019-12-16 (stale) — https://www.fortunebusinessinsights.com/industry-reports/electrical-conduit-market-100915
- PAPER | Northern Europe: "McKinsey Technology Trends Outlook 2026" dated Wed, 14 Oct 2026 23:00:00, but archive 2025-10-31 (stale) — https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-top-trends-in-tech

**Linkup**

- CONVERTING AND FINISHING MACHINES | Southern Asia (intent: BLENDER EQUIPMENT, CNC MACHINING CENTERS, CONVERTING LINES/MACHINES): 4 rows, none clean — ROTOCON label slitting machine launch, no South Asia link; UPM label materials factory in India
- Converter Foil | Northern America (intent: Aluminium): 5 rows, none clean — Canada tariff remission on aluminium wire and extrusions; Canadian funding for Rio Tinto smelting and billet casting
- Molasses | Oceania (intent: Sugar & Sweeteners): 5 rows, none clean
- PROFESSIONAL SERVICES | LATAM (intent: CONSULTING, FINANCIAL SERVICES, LEGAL SERVICES): 6 rows, none clean — Peru informal mining regulation
- Packaging Boxes | IN (intent: Carton Boxes, Metal Boxes, Plastic Boxes): 8 rows, none clean

**Perplexity Agent**

- PROFESSIONAL SERVICES | LATAM (intent: CONSULTING, FINANCIAL SERVICES, LEGAL SERVICES): 2 rows, none clean

**Syracuse**

- LIQUIDS | Southern Africa (intent: Adhesives, Inks, Solvents): 1 rows, none clean — Richards Bay port liquid bulk terminal infrastructure

**Tavily**

- CONSTRUCTION | Europe (intent: BUILDING CONSTRUCTION, ELECTRICAL INSTALLATION, HVAC INSTALLATION): 2 rows, none clean — US engineering and construction outlook
- CONVERTING AND FINISHING MACHINES | Southern Asia (intent: BLENDER EQUIPMENT, CNC MACHINING CENTERS, CONVERTING LINES/MACHINES): 20 rows, none clean — AI CAM software product launch; Caron Engineering connected cell at a US trade show; Chinese precision hardware supplier upgrading CNC equipment; Italian machining equipment showcase, no South Asia link
- Cheese, Cultures, Milk Powders | US (intent: Food Ingredients): 3 rows, none clean — IDFA ice cream celebration event
- Converter Foil | Northern America (intent: Aluminium): 3 rows, none clean
- Film | CN (intent: BOPP Film, BOPET, PE Film): 20 rows, none clean — Advent private equity fundraise; Americas chemicals weekly news summary; Blackstone private markets evergreen funds; European private equity dealmaking
- HR SERVICES | Mid Atlantic (intent: CORPORATE SOCIAL RESPONSIBILITY (CSR), EMPLOYEE HEALTH INSURANCE, FLEET MANAGEMENT): 20 rows, none clean — Fed rate hike and holiday budgets; Humana earnings outlook analyst note; Virginia congressional campaign ads on health coverage; crypto voters in elections
- IT & TELECOM | Northern Africa (intent: IT HARDWARE, IT NETWORK & TELECOM, IT SERVICES, IT SOFTWARE): 1 rows, none clean
- LABORATORY | Africa (intent: LAB EQUIPMENT MAINTENANCE AND REPAIR, POLYMER CHARACTERIZATION, THERMAL ANALYSIS): 20 rows, none clean — African mineral processing and industrialisation; Chinese lab gas delivery product launch; German industrial maintenance trade show; Niger medical device startup
- LIQUIDS | Southern Africa (intent: Adhesives, Inks, Solvents): 1 rows, none clean
- LOGISTICS | Western Africa (intent: AIR FREIGHT, DELIVERY FLEET, OCEAN FREIGHT): 1 rows, none clean
- Molasses | Oceania (intent: Sugar & Sweeteners): 20 rows, none clean — ANZ protein chocolate and food labels roundup; Brazil harvest and global sugar prices; DuPont sugar separation lab tool; Dutch startup's rare sugar commercialization in US
- PACKAGING | Oceania (intent: BAGS, BOXES, CORRUGATED): 20 rows, none clean — Amorepacific AI-powered skincare research; Aptar cosmetic pump product; Beauty brand launch at a US retailer; Beauty brand retail distribution in the US
- PAPER | Northern Europe: 3 rows, none clean — McKinsey technology trends report; US engineering and construction outlook; biotech layoffs tracker
- PE Resins | US (intent: Elastomer, HDPE Bio, LDPE C4): 6 rows, none clean — India LDPE/LLDPE producer list
- PROFESSIONAL SERVICES | LATAM (intent: CONSULTING, FINANCIAL SERVICES, LEGAL SERVICES): 1 rows, none clean — US insurance industry outlook
- Packaging Boxes | IN (intent: Carton Boxes, Metal Boxes, Plastic Boxes): 2 rows, none clean
- Whey Ingredients | Northern Europe (intent: Dairy Inputs): 3 rows, none clean

---

## Spend (harness — reported, not scored)

From the run's `usage.jsonl`: every API call made for the topics, and failed calls. Cost is the provider's own figure where its API reports one, otherwise the list price in `utils.py` on the date shown. A *useful* query is one whose shown rows could feed a pipeline unfiltered: at least one clean row and at least 67% of them clean. *Per useful query* divides all spend, including calls that returned nothing, junk or answers for made-up companies, by those, so it is the price of a result worth acting on. Spend does not enter any score.

| Provider | tier | calls | failed | spend | per query | useful topics | per useful query | cost source |
|---|---|---|---|---|---|---|---|---|
| Exa | auto | 20 | 0 | $0.3400 | $0.0170 | 13 | $0.0262 | reported by API |
| Linkup | standard | 20 | 0 | $0.1200 | $0.0060 | 0 | – | list price 2026-12-08 |
| Perplexity Agent | fast | 20 | 0 | $0.0433 | $0.0022 | 14 | $0.0031 | reported by API |
| Perplexity Search | – | 20 | 0 | $0.1000 | $0.0050 | 3 | $0.0333 | list price 2026-12-08 |
| Syracuse | – | 20 | 0 | – | – | 3 | – | no price set |
| Tavily | basic | 20 | 0 | $0.1600 | $0.0080 | 0 | – | credits reported x $0.008/credit (pay-as-you-go, 2026-12-08) |

---

## Result count: top 5 / 10 / 20 (harness — reported, not scored)

Each provider's rows cut to its own first *k* results, as if the call had asked for *k* — the same labels, flags and *useful* rule as above, over all 20 topics queried. Exa's cost is repriced to *k* results; the others charge per call whatever the count. A provider that returns fewer than *k* results is the same at every larger *k*. The scores above are at the full list; this table is not scored.

![Cost per query against share of useful topics, per provider and result count](cost-quality-industries-20261214-103459.svg)

| Provider | top k | rows | precision | answered | useful | useful share | per query | per useful query | Syracuse matches at |
|---|---|---|---|---|---|---|---|---|---|
| Exa | 5 | 100 | 9.0 | 20 | 19 | 95% | $0.0070 | $0.0074 | $0.0011 |
| Exa | 10 | 200 | 8.3 | 20 | 16 | 80% | $0.0070 | $0.0088 | $0.0013 |
| Exa | 20 | 400 | 7.5 | 20 | 13 | 65% | $0.0170 | $0.0262 | $0.0039 |
| Linkup | 5 | 97 | 3.4 | 15 | 2 | 10% | $0.0060 | $0.0600 | $0.0090 |
| Linkup | 10 | 126 | 2.9 | 15 | 0 | 0% | $0.0060 | – | – |
| Linkup | 20 | 126 | 2.9 | 15 | 0 | 0% | $0.0060 | – | – |
| Perplexity Agent | 5 | 80 | 7.4 | 19 | 13 | 65% | $0.0022 | $0.0033 | $0.0005 |
| Perplexity Agent | 10 | 92 | 7.3 | 19 | 14 | 70% | $0.0022 | $0.0031 | $0.0005 |
| Perplexity Agent | 20 | 92 | 7.3 | 19 | 14 | 70% | $0.0022 | $0.0031 | $0.0005 |
| Perplexity Search | 5 | 100 | 5.0 | 19 | 6 | 30% | $0.0050 | $0.0167 | $0.0025 |
| Perplexity Search | 10 | 200 | 4.0 | 20 | 2 | 10% | $0.0050 | $0.0500 | $0.0075 |
| Perplexity Search | 20 | 361 | 3.7 | 20 | 3 | 15% | $0.0050 | $0.0333 | $0.0050 |
| Syracuse | 5 | 78 | 3.6 | 13 | 3 | 15% | – | – | – |
| Syracuse | 10 | 152 | 3.6 | 15 | 3 | 15% | – | – | – |
| Syracuse | 20 | 282 | 4.0 | 16 | 3 | 15% | – | – | – |
| Tavily | 5 | 70 | 0.4 | 2 | 0 | 0% | $0.0080 | – | – |
| Tavily | 10 | 116 | 0.3 | 2 | 0 | 0% | $0.0080 | – | – |
| Tavily | 20 | 206 | 0.2 | 3 | 0 | 0% | $0.0080 | – | – |

*matches at*: the price per call at which that provider, as it answered at its full list, would cost the same per useful topic as the row's provider at that result count.

---

## How sure is the ranking? (harness)

The queried topics were resampled 2000 times and
precision, coverage, final score and rank recounted each time. Ranges are
95%. This covers only which items were queried — the judge's axes and
the row labels are held fixed — so the real uncertainty is wider.
Providers ahead of the next in under 90% of
resamples are not clearly separated from it.

| Rank | Provider | final | precision | coverage | held rank | ahead of next |
|---|---|---|---|---|---|---|
| 1 | Exa | 7.46 (7.1–7.8) | 6.5–8.4 | 10.0–10.0 | 100% | 100% |
| 2 | Syracuse | 6.35 (5.0–6.9) | 2.9–5.2 | 5.0–9.5 | 100% | 100% |
| 3 | Linkup | 4.37 (3.4–5.0) | 2.0–3.7 | 1.0–8.0 | 76% | 76% (not separated) |
| 4 | Perplexity Agent | 4.0 (4.0–4.0) | 6.1–8.3 | 7.0–10.0 | 76% | 100% |
| 5 | Perplexity Search | 4.0 (4.0–4.0) | 2.7–4.6 | 10.0–10.0 | 76% | 100% |
| 6 | Tavily | 1.93 (1.9–2.0) | 0.0–0.4 | 0.0–0.0 | 100% | — |

---

## Provider self-reported relevance (harness — authoritative)

What each provider said about its own results. Never used to filter them. "Weak items" are queries the provider answered while scoring every article it returned below 0.2.

| Provider | scored | median | weak items | read |
|---|---|---|---|---|
| Syracuse | 0/282 | — | 0 | returns no relevance score — caller cannot triage its results |
| Exa | 0/400 | — | 0 | returns no relevance score — caller cannot triage its results |
| Linkup | 0/126 | — | 0 | returns no relevance score — caller cannot triage its results |
| Perplexity Search | 0/361 | — | 0 | returns no relevance score — caller cannot triage its results |
| Perplexity Agent | 0/92 | — | 0 | returns no relevance score — caller cannot triage its results |
| Tavily | 206/206 | 0.080 | 9 | 81% of its results scored below 0.2; 9 items answered with 106 articles it scored entirely below 0.2 ⚠ |
