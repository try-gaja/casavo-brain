---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home, about, FAQ, agent page in it, en, fr | curl on the raw HTML, 18 fetches; the agent FAQ answers sit in the page's `__NEXT_DATA__` JSON, collapsed in the rendered HTML | /it/case-in-vendita/ and /it/agenti-immobiliari/ render as shells with little text |
| 2026-11-27 | company | press, founders' LinkedIn profiles | Exa search, 6 calls; Exa fetch, one batch of 5 URLs | none |
| 2026-11-27 | competitors | iad, Dove.it, RE/MAX recruiting and consumer sites, franchise directories, forums | curl, 19 fetches; Firecrawl scrape, 2; Exa search, 10 | LinkedIn company pages behind the login wall, not fetched |
| 2026-11-27 | audience | agent page and its page data, job ads, press | curl, 11 fetches; Exa search, 8 | an expired job ad on trabajo.org |
| 2026-11-27 | narrative | Meta Ad Library | the operator's Chrome, a new tab: exact phrase "casavo.com" and the keyword "casavo diventa agente" | Playwright answered HTTP 403 on facebook.com |
| 2026-11-27 | narrative | LinkedIn Ad Library | the operator's Chrome, three searches, no Casavo ad | none |
| 2026-11-27 | narrative | sitemaps, Trustpilot, Glassdoor, press | curl, 8; Exa search, 7; Exa fetch, 2 | none |
| 2026-11-27 | audience deep | the agents' forum, reviews, job ads | Exa search, 15; Exa fetch, 13 URLs; Firecrawl search, 5 | Reddit threads out of reach, 3 excerpts; Firecrawl search with a domain filter returned nothing 3 times |
| 2026-11-27 | voice | compiled CSS, press kit zips, branding | curl, 11; 6 downloads; Firecrawl branding, 2 | none |
| 2026-11-27 | voice | LinkedIn posts of the page and the executives | Exa search, 8, public post URLs | none |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
