---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.75 | source: https://casavo.com/it/diventa-agente/ · 05-projects/complete-your-brain/history.md -->

**How well an agent or an agency fits Casavo, from 0 to 100, read from outside: where they work, how long they have sold homes, how many listings they hold, whether they pay a franchise and whether their unsold homes fit the Offerta Immediata.** The weights are our reading of the agent page, the job ads and the acquisitions Casavo announced, built on 2026-11-27, and are re-derived after the first 30 agents and agencies approached, joined and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | [HYPOTHESIS] A city where Casavo has a store or agents, in Italy or France, **15** | Another Italian or French city above 100,000 people, **8** | Outside Italy and France, **0** |
| 2 | Business model | [HYPOTHESIS] Residential sales, **10** | Residential sales and rentals, **5** | Commercial property, rentals only or property management, **0** |
| 3 | Size | [HYPOTHESIS] The band of the segment, **20** | One band out, **10** | Too small or too large, **0** |
| | | Single agents: 5 years or more in the trade | 3 to 5 years | under 3 years |
| | | Agencies under 1M EUR: 5 to 70 agents | 2 to 4 agents | one agent |
| | | Agencies over 1M EUR: 30 agents or more, or several stores | 15 to 29 agents | under 15 agents |
| 4 | Listings in portfolio | [HYPOTHESIS] 15 or more sale listings on the portals per agent or agency, **15** | 5 to 14, **8** | under 5, **0** |
| 5 | A recent move | [HYPOTHESIS] A change of agency, network or franchise in the last twelve months, or a franchise contract that ends within a year, **10** | A change in the last three years, **5** | None, **0** |
| 6 | Listings the Offerta Immediata fits | [HYPOTHESIS] Five or more homes over 100 m², not recently renovated, in a main city, listed for more than 90 days, **20** | One to four, **10** | None, **0** |
| 7 | Hiring agents | [HYPOTHESIS] Several open ads for agents, **10** | One, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the agency's address on Immobiliare.it or Idealista, the agent's LinkedIn location |
| Business model | the listings of the agency on the portals: sale against rent, residential against commercial |
| Size | the agents listed on the agency's portal page and LinkedIn; the years in the trade on the agent's LinkedIn |
| Listings in portfolio | the agency's or the agent's page on Immobiliare.it and Idealista |
| A recent move | the agent's LinkedIn experience; the franchise brand on the agency's portal page |
| Listings the Offerta Immediata fits | the listing size, condition and publication date on the portals |
| Hiring agents | job boards, the agency's own site and LinkedIn |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
