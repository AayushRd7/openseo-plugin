---
name: eeat-audit
description: "Audit the experience, expertise, authoritativeness, and trust signals on the pages that matter (named authors and bios, about and contact pages, sources for claims, reviews, schema, dates) by reading the pages, and return fixes with the page and the exact change. Use when content is strong but underperforms, before a YMYL push, or when a site lacks visible credibility."
---

# OpenSEO E-E-A-T Audit

## Goal

Check the pages that matter for the signals readers and search engines use to judge credibility: who wrote this, why should anyone believe it, and can the business be reached and verified. The output is a fix list with the page and the exact change, separated into what is missing, what is weak, and what is fine.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a set of pages or a page family to focus on

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Key pages and the business overview decide which pages matter; custom sections may already record the team, credentials, or policies to reference.
2. This skill needs `business_overview` and key pages. If they are empty, infer the important pages from Search Console and the site, confirm in one question, write them back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same audit ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back the trust pages the report names via `addKeyPages` and append a research log entry: `{ appendResearchLog: { summary: "E-E-A-T audit: <domain>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "eeat-audit"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. The reading work is free.
- `get_search_console_performance`: free. `dimensions: ["page"]` over `last_3_months` picks the pages that matter by real impressions and clicks, instead of guessing.
- `get_audit_pages` and `get_audit_issues`: free. Current titles, word counts, and indexability for the pages under review, plus related issue types (`thin-content`, `missing-title`).
- Web reading (fetch or scrape): the audit itself. Read the money pages, the top-traffic pages, and the trust infrastructure: about, contact, author bios, policies, editorial or review methodology.
- `get_backlinks_overview`: paid, ~50 credits for a domain (~25 for a page). External validation context: whether other sites vouch for the site at all. Orientation only; say the cost first.
- `get_business_reviews`: paid. For local businesses, the real Google Business Profile review record (rating, count, recency) when reviews are part of the trust picture. Say the cost first.
- `get_domain_overview`: paid, ~100 to 300 credits typical. Optional footprint context. Skip when Search Console covers the question.

## Workflow

### 1. Pick the pages that matter

Combine three sets: the top pages by Search Console impressions and clicks, the money pages from the key pages list, and the trust infrastructure (about, contact, author pages, privacy and terms, refund or shipping policies for commerce, editorial or review methodology where it exists). Ten to twenty pages is a workable audit set; state the set.

### 2. Read each page against the four signals

For every page, check:

- **Experience**: does the content show first-hand use or work (original photos, specifics only a practitioner would know, real examples), or does it read as rewritten summaries of other pages?
- **Expertise**: a named author with a bio and credentials, linked to an author page; claims backed by sources the reader can check; visible published and updated dates.
- **Authoritativeness**: recognition the site can show (citations, mentions, credentials, real customer evidence). `get_backlinks_overview` adds the external half: does anyone link to this site. Label provider numbers as estimates.
- **Trust**: reachable contact details that match the business, working policies, secure and professional presentation, review signals that look real (for local, the actual profile record from `get_business_reviews`), and schema where it exists: `Organization`, `Person`, `Article` with author, `FAQPage` only where the questions are visible.

Check schema by reading the page source when the fetch exposes it; when it does not, say schema was not checked rather than guessing.

### 3. Verify before flagging

Never treat a claim on the page as a verified fact. "10,000 happy customers" is an unverified claim, not a trust signal; a linked case study with names is stronger. Flag claims that have no backing on the page as items to substantiate or remove. Do not recommend adding credentials, reviews, or numbers the business does not have; recommend surfacing the real ones.

### 4. Write the fix list

One row per fix: the page, the signal, what was found, the exact change, and the priority. Exact means actionable: "add a byline linking to a bio page with the author's role and credentials", not "improve E-E-A-T". Group by signal so the pattern is visible: a site missing author bylines everywhere has a template fix, not twenty page fixes.

Separate the buckets: trust and safety items first when the business takes money or sensitive data (they block conversion regardless of rankings), then expertise, then authority, with external authority work handed to `link-prospecting`.

## Output format

`h1`: the domain.

Sections in this order:

1. **The verdict**: two or three bullets: the weakest signal, the strongest, and the one fix with the widest reach (usually a template-level byline, date, or schema change).
2. **Fix list**: a table: Page | Signal (experience, expertise, authoritativeness, trust) | What we found | Exact fix | Priority.
3. **Signal details**: one short block per signal worth explaining: the pattern across pages, two or three examples with what was read.
4. **What is already strong**: signals done well, so the work protects them.
5. **What was not checked**: pages outside the set, schema that could not be read, external profiles not verified, and anything behind a login.

## Guardrails

- E-E-A-T is a set of quality guidelines, not a single score Google publishes. These are observable signals and fixes, not a penalty detector; never claim a score or a penalty.
- Report only what the pages show. An unread page is "not checked", never assumed good or bad.
- Never fabricate credentials, reviews, authors, or claims in a recommendation. Surface the real ones; build the missing infrastructure.
- Keep claims and verification separate: a statement on the page is evidence the page makes the claim, nothing more.
- Trust fixes and ranking outcomes are related but not linked by a promised mechanism. Say what each fix improves (credibility, conversion, machine readability), not a ranking position.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
