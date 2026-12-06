---
name: cro
description: "Audit an existing page for conversion and return prioritized, evidence-backed fixes: landing pages, collection and category pages, product pages, blog posts and homepages, from Search Console and Analytics data plus what the page actually shows."
---

# OpenSEO Conversion Review (CRO)

## Goal

Find the few changes most likely to turn a page's existing traffic into its one action, each with the evidence behind it, ranked so the first fix is the one worth doing. A finding without evidence is not reported.

## Required inputs

- `projectId`
- The page URL
- The one action the page is for, if it is not obvious from the page

If `projectId` is missing, use `list_projects` first.

## Project context

1. Call `get_project_context` first: the business, the goal, the competitors and the key pages.
2. This skill needs `business_overview` and `current_goal`. If either is empty, ask one short question or infer from the site and confirm, then write it back with `update_project_context`.
3. On finish, write back what is durable: a sharpened goal, pages worth watching via `addKeyPages`, and a research log entry with the verdict: `{ appendResearchLog: { summary: "CRO review of <URL>. Verdict: <the first fix and why>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "cro"`. If that skill is not available, give the findings in chat in the output format below.

## OpenSEO MCP tools

- `get_search_console_performance`: filter by `page`. Impressions, clicks, CTR and position over 28 days and 3 months, the queries the page shows for, and the device split. The queries are the visitor's words; the device split says which layout to judge first.
- `get_google_analytics_page_performance`: engagement time, engaged sessions, conversions and exits for the page, when Analytics is connected. A page with impressions and clicks but no conversions is this skill's home ground.
- `get_google_analytics_traffic_acquisition`: where the page's visitors come from. A landing page that has to match an ad's promise is judged against that ad.
- `get_audit_issues` and `get_audit_pages`: speed, Core Web Vitals, broken links, missing metadata and mobile problems already found for this URL, when a site audit exists.
- `inspect_urls`: whether the page is indexed and which canonical Google chose. A page that is not indexed has a different problem first.
- `read the page yourself`: fetch the URL at mobile and desktop widths and look: the first screen, the headings in order, every CTA, every form field, the proof, the images and their alt text. In the app, use `read_pages`.
- `get_serp_results`: the top results for the page's primary query, to compare the promise with what ranks.

## Workflow

1. **The read.** Before any finding, write four lines: what the page is for (the audience and the one action); what works and should stay (at least one thing); what reads as generated or templated; what is plainly broken.
2. **Traffic context.** Pull the page's Search Console rows and its Analytics rows. Decide the page type from the table below and the primary query's intent. Note the device split and the source of the traffic.
3. **Evidence gate.** A finding is kept only when all three hold: a rule it breaks (from this skill, or a contradiction on the page itself); proof that the problem reaches the visitor, seen on the page or in the data; and one specific correction. Then try to falsify it: re-open the page and look again. Drop anything that fails. "No supported findings" is a valid result and should be said plainly.
4. **The seven dimensions**, in impact order: value proposition clarity (understood in five seconds, in the customer's words), headline (does it match the query or ad that brought the visitor), CTA (one clear action, visible without scrolling, a verb plus what they get), visual hierarchy (someone scanning gets the message), trust and proof (specific, attributed, placed near the claims and the CTAs), objections (handled as sections, not footnotes), friction (forms, navigation, mobile, speed).
5. **Page-type checks** from the table below.
6. **Forms**, when the page has one, from the form rules below.
7. **Technical.** From the audit data and the page: horizontal scroll at 390px, tap targets under 44px, contrast under 4.5:1 for body text, missing focus states, a social preview image that returns 404, a title or description that duplicates another page, structured data that does not match what is rendered.
8. **Tier and rank** from the rules below. Stop at three findings plus one "fix first". Keep the full table for the report.

## Page-type checks

| Page type | What to check beyond the seven dimensions |
| --- | --- |
| Landing page | The hero carries the words of the query or ad that sent the visitor. One primary action; a navigation full of competing links is a finding. The argument is complete on the page: no step sends the visitor elsewhere to understand. Proof sits beside the claim it supports. A risk reversal exists before the final CTA |
| Collection or category page | Products are visible in the first screen; a long intro above the grid is a finding. Filters and sort are understood without a label. Each card shows name, price and the fact buyers filter on in text, not only in an image. Empty results have a next action. Subcategories and related collections are linked. Prices are current. Sale badges are true |
| Product page | Price and terms are clear, with any comparison price genuine. Options are radio buttons or a visible selector, chosen before add to cart. Add to cart is reachable on a phone without scrolling past the gallery. Delivery, returns and guarantee sit near the price. Reviews are real and attributed. Specs are a readable table. The FAQ answers sizing, shipping and compatibility |
| Blog post | A CTA matches the topic and the reader's stage, placed at a natural stopping point. No full-screen popup before the content on a phone. The reading experience holds: 60 to 75 characters per line, line height around 1.4, no more than three heading levels. A specific next read is offered at the end |
| Homepage | A cold visitor understands the category and who it is for in one screen. Visitors who are ready and visitors who are researching each find their path. The primary action is in the navigation and the hero. Proof appears before the feature list. The page is not a wall of three feature cards and a CTA |

## Form rules

- Field cost: three fields is the baseline; four to six fields typically costs 10 to 25 percent of completions; seven or more costs 25 to 50 percent. For every field ask: is it needed before we can help, can it be collected another way, can it be asked later?
- Labels stay visible. Placeholders are not labels.
- One column on mobile. Sensitive fields last. Progress shown when there are more than five or six fields.
- Errors appear next to their field, on the way out of the field, and never clear what was typed.
- The submit button says what they get: "Get my free quote", not "Submit".
- One trust line near the form: "No credit card required", or the response time, or "We never share your details".

## Tiers

- **Fix first**: one change that is broken or actively harmful: a form that prints success with nothing behind it, a claim the business cannot support, a primary action below the fold on a phone, a social preview image that 404s, horizontal scroll, body text that fails contrast.
- **Quick wins**: minutes of work, no design: CTA copy, a missing trust line, a buried proof line moved beside the claim, an alt text, a meta description.
- **High-impact**: a failure in the first three dimensions: the value proposition is unclear, the headline does not match the traffic, there is no single action.
- **Refine**: spacing, rhythm and hierarchy.
- **Test ideas**: anything uncertain becomes a hypothesis, not a directive. Score it: (Impact + Confidence + Ease) / 3. State the traffic needed: a page under a few hundred conversions a month cannot resolve a small change, so ship the better version instead of testing it.

## Output format

`h1`: the page, by name.

1. **The read**: the four lines from step 1, then the data in one sentence each: impressions, clicks, CTR and position with the period, the device split, the conversions, what is missing written as `no recorded data`.
2. **Fix first**: the one change, the evidence and the exact new version of the text or layout.
3. **Quick wins**: a list, each with the evidence in a few words and the fix.
4. **High-impact changes**: each with the rule broken, the proof, the correction and the expected effect stated honestly as a range or a direction, never a promised number.
5. **Test ideas**: ICE-scored hypotheses in the form: because we observed X, we believe Y will cause Z for this audience; we will know when this metric moves.
6. **Copy alternatives**: two or three options each for the headline and the primary CTA, with the rationale.
7. **Handoff**: the block below, one per change to apply.

```
EXECUTE (AAA Brainy or the site's agent)
site: <domain>
targets: <URL or WordPress page ID>
changes: <the exact change, section by section>
query cluster: <the page's primary query and variants>
hypothesis: <the movement you expect and why>
change date: <YYYY-MM-DD>
evidence: <the Search Console, Analytics or SERP data, with dates>
manual-only: <anything that needs wp-admin: plugin settings, theme templates, images>
```

## Guardrails

- Never invent a number. A missing metric is `no recorded data`.
- Do not touch the wiring: every link, form field, tracking tag and structured data line stays unless the finding names it.
- Nothing is changed by this skill. It produces the plan; the change is applied through AAA Brainy under the project's approval level, or by the site's agent from the handoff block.
- Recommendations, not menus: name the fix and say why. Alternatives are for the headline and the CTA only.
- Give the date of the data. A retrieval date is not an observation date.
- Say what works and should stay. A review that changes everything is a redesign, and redesigns lose what was converting.

## Credits

Frameworks adapted from open-source work under the MIT licence: `coreyhaines31/marketing-skills` (CRO dimensions, form playbook, test tables), `ibelick/ui-skills` (the evidence gate), `Nutlope/hallmark` (tiers, the four-line read).
