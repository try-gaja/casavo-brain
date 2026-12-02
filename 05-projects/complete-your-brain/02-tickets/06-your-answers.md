---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/01-product-marketing/01-context/02-personas/agency-owner/profile.md]]

- [ ] The agency owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/team-manager/profile.md]]

- [ ] The team manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/senior-agent/profile.md]]

- [ ] The senior agent is our reading of who buys: is it right, and what would you change?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Did Casando sell 100% of its shares although under 1M EUR of revenue?
- [ ] Is 1M EUR of revenue the line between a business-unit purchase and a share purchase?
- [ ] Does a senior agent keep a second affiliation, as some profiles show, on the senior plan?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Do unsold listings that fit the Offerta Immediata deserve 20 of 100 points in the score?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would Casavo check an agency's unsold listings for the Offerta Immediata before the agency joins?
- [ ] Would Casavo give an owner an indicative value of the agency before any offer?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the 5M EUR of 2025 the agents' own share of commissions, or the gross?
- [ ] How many homes has the Offerta Immediata bought since its relaunch in 2025?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is Terrazzo green still the agents' colour, where the agent page now leads with Terracotta orange?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Does an agent's share run from 60% to 90% of the commission, rising with yearly turnover?
- [ ] At what yearly turnover does an agent reach the 90% share?
- [ ] Is the French share capped at 90% too, where the French page says 100%?
- [ ] Is the share lower on a mandate Casavo assigns from its own leads, and by how much?

### [[01-foundations/01-identity/identity.md]]

- [ ] Are more than 400 professionals in the network, as the General Manager wrote on 2026-11-03?
- [ ] Is Casavo Management an S.r.l. today, as the 2026 footer says?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Does Casavo still manage rentals, as the home FAQ says, against the help centre's no?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Victor Ranieri a co-founder of Casavo, as Il Sole 24 Ore writes?

### Competitors

- [ ] iad Italia, Dove.it and RE/MAX Italia are your three competitors: should we research eXp Italia or Gromia too?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
