---
name: traffic-drop-diagnosis
description: "Diagnose a search traffic drop by date window, page, query, and device in Search Console, separate seasonal, technical, intent, and algorithm causes, check the site audit for regressions, and return a response plan that says what to fix and what to leave alone during an update. Use when organic clicks or impressions fell and the user wants to know why and what to do."
---

# OpenSEO Traffic Drop Diagnosis

## Goal

Establish what actually dropped, when, and where, then separate the causes that need action from the ones that need patience. The output is a response plan: what to fix now, what to watch, and what to leave alone while an update settles.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: the date the drop was noticed, the analytics or Search Console view that showed it

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Key pages and the business goal tell you which losses matter; a custom section may already record past migrations, redesigns, or seasonality.
2. This skill needs `business_overview`. If it is empty, infer it from the site, confirm in one question, write it back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Check the research log for a previous diagnosis of the same drop before re-running it.
4. On finish, append a research log entry: `{ appendResearchLog: { summary: "Traffic drop diagnosis: <domain>, <window>. Verdict: <conclusion>" } }`. This entry is the comparison point for the next scare.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "traffic-drop-diagnosis"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. Most of the diagnosis is free.
- `get_search_console_performance`: free. `dimensions: ["date"]` for the trend, then `["page"]`, `["query"]`, `["device"]`, and `["country"]` over explicit before and after windows (`startDate`/`endDate`). `dataState: "final"` excludes incomplete recent days when the drop is recent. The last ~3 days are always provisional.
- `inspect_urls`: free. Up to 10 URLs per call for the biggest losers: coverage state, last crawl, canonical mismatches, fetch errors.
- `get_audit_status`, `get_audit_issues`, `get_audit_pages`: free. A recent audit exposes regressions: `server-error`, `noindex-page`, `canonical-conflict`, `blocked-page`, `redirect-chain`, `broken-internal-link`. Start `run_site_audit` only when no recent audit exists.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call. The live check for the top losing queries: did the results change, did a new feature absorb the clicks, did a different page type take over.
- `get_website_traffic`: free, cached 30 days. Cross-channel context: a drop visible only in search points at search causes; a drop everywhere points at the site or measurement.
- `web_search`: free. To check whether a confirmed algorithm update overlaps the window. Treat results as external reporting and name the source.
- `get_google_analytics_organic_overview` and `get_google_analytics_traffic_acquisition`: free when GA4 is connected. Confirms the drop in a second measurement system and separates search from other channels.

## Workflow

### 1. Pin the window

Pull the daily series with `dimensions: ["date"]` over `last_3_months` (or explicit dates if the user gave a range). Find the drop start and size it: clicks and impressions, before window versus after window of equal length, ending ~3 days back to dodge incomplete data. If impressions held while clicks fell, the problem is click-through, not visibility; say so early because it changes everything downstream.

### 2. Localize the loss

Run the same before/after comparison by `page`, by `query`, by `device`, and by `country`. Name the segments that carry the drop: a handful of pages, a query family, mobile only, one market. A drop concentrated in one segment has a different cause than a broad decline, and the concentration is usually visible in two or three calls.

### 3. Classify the cause

Work the hypotheses in this order, cheapest evidence first:

- **Measurement or seasonality**: the same window last year (`last_16_months` or explicit dates, when the property has history) shows the same shape; or GA4 shows the drop in every channel. Seasonal and measurement causes need no SEO action.
- **Technical regression**: the audit shows new `server-error`, `noindex-page`, `canonical-conflict`, `blocked-page`, or redirect problems on the losing pages; `inspect_urls` confirms a coverage or canonical change on the worst losers. Deploys, migrations, and plugin changes belong here.
- **Intent or SERP change**: live `get_serp_results` for the top losing queries shows new result types, a different winning page type, or features absorbing clicks that the site never had.
- **Algorithm update**: a broad decline across many pages and queries at a known update window with no technical regression. Confirm the update's existence and dates with `web_search` and name the source; without that confirmation, call the cause unknown rather than algorithmic.

### 4. Write the response plan

Three buckets, each with named pages or queries:

- **Fix now**: technical regressions, with the exact page and change. These are the only items with a deadline.
- **Watch**: intent and SERP shifts that need content work, scheduled after the update window closes; say what evidence would trigger the work.
- **Leave alone**: pages and queries that did not lose, and anything whose only symptom is volatility during a confirmed update. No defensive rewrites while an update rolls out; set the re-check date instead.

## Output format

`h1`: the domain and the drop window.

Sections in this order:

1. **The verdict**: two or three bullets: what dropped (clicks, impressions, or both), when it started, the main suspected cause with its confidence, and the one thing to do first.
2. **Where the loss sits**: a table: Segment (page, query, device, or country) | Before | After | Change | Suspected cause. Before and after are equal-length windows with dates.
3. **Cause analysis**: one short block per hypothesis: the evidence for and against, and the verdict (confirmed, likely, ruled out, unknown).
4. **Response plan**: the three buckets: Fix now, Watch, Leave alone, each with named items.
5. **What was not checked**: missing history, unconnected GA4, update status that could not be confirmed, segments too small to read.

## Guardrails

- Correlation is not causation. A drop that starts near an update is consistent with the update, not proof of it; say which is which.
- Never recommend changes to pages that did not lose traffic.
- Positions and CTRs are averages over the stated window; the last ~3 days of data are provisional. Quote windows for every number.
- A missing Search Console row means no recorded data, not zero.
- Do not invent an algorithm update. If `web_search` cannot confirm one, the cause is unknown, and that is an acceptable answer.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
