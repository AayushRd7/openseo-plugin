---
name: striking-distance-keywords
description: "Find the queries sitting at positions 4 to 20 with real impressions, rank them by business value times feasibility, and map each to its page and the one change most likely to move it. Use when asked for quick SEO wins, near-ranking keywords, or where to focus optimization effort this month."
---

# OpenSEO Striking Distance Keywords

## Goal

Find the queries already close to page one and turn them into a short, ordered work list: each query mapped to its page, with the one change most likely to move it. This is a prioritization workflow, not a full audit.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a minimum impression floor, a page family, or a market

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Business value comes from the business overview and the goal, not from volume alone; key pages tell you which landing pages matter.
2. This skill needs `business_overview`. If it is empty, infer what the business sells from the site, confirm it in one question, write it back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same research ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back what is durable (the pages the work list names via `addKeyPages`) and append a research log entry: `{ appendResearchLog: { summary: "Striking distance: <domain>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "striking-distance-keywords"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. The core scan is free.
- `get_search_console_performance`: free. `dimensions: ["query","page"]` with `minPosition: 4`, `maxPosition: 20`, and a stated `minImpressions` floor (50 is a sensible default) over `last_28_days` or `last_3_months`. Google sorts by clicks and cannot filter by position itself; these filters run server-side over the top 25,000 rows of the window, so use them instead of fetching everything.
- `get_search_opportunities`: free when both Search Console and GA4 are connected. Joins pages at positions 4 to 20 with GA4 organic landing-page outcomes and scores them by demand, business value, and reachability. Use it as the starting shortlist when available; unmatched pages stay visible and unscored.
- `get_keyword_metrics`: paid. One batch (up to 700 keywords) hydrates the kept queries with volume, difficulty, and intent. Say the cost before the call.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call, cached 12 hours. For the queries behind the top moves: who wins, what page type, and what the snippet competition looks like.
- `get_audit_pages`: free. Current titles and descriptions for the target pages.
- Web reading (fetch or scrape): the target pages themselves, when the recommendation depends on content depth.

## Workflow

### 1. Pull the candidate set

When GA4 is connected, start with `get_search_opportunities` and keep its scored rows as the spine. Either way, pull `get_search_console_performance` with `dimensions: ["query","page"]`, `minPosition: 4`, `maxPosition: 20`, `minImpressions: 50`, over the chosen window, paginating with `startRow`. State the floor in the output; a query below it is not disqualified, just not in this batch.

### 2. Clean the set

Drop navigational and branded queries (the brand is in project context), queries where the ranking page is clearly the wrong intent, and exact duplicates. Keep queries that map to a page a real searcher would land on. Note how many rows each cleanup removed.

### 3. Hydrate and score

Batch the kept queries through `get_keyword_metrics` in one call. Score each query on two axes and show the inputs, not just the result:

- **Business value**: intent fit with the business overview and goal (transactional and commercial terms outrank informational ones for a sales-led site), volume, and CPC as a demand-quality hint.
- **Feasibility**: current position (closer to 4 beats closer to 20), keyword difficulty, and whether the ranking page already targets the query or ranks for it by accident.

A simple high/medium/low per axis beats invented decimal precision.

### 4. Pick the one change per query

For the top 10 to 15 queries, read the page and check the live SERP with `get_serp_results` (batch up to 10). Name the single change with the best evidence behind it:

- **Title and meta rewrite** when the page ranks but the snippet gives no reason to click (compare the winning snippets).
- **Depth** when winners answer a subtopic the page skips.
- **Internal links** when the page is strong but poorly linked; name the donor pages.
- **Snippet format** when the query wants a list, table, or direct answer the page does not lead with.
- **Refresh** when the page is visibly dated against the winners.

One change per query. When several queries map to the same page and share the change, merge them into one page-level action.

### 5. Order the list

Sort by value times feasibility, and say in one sentence why the leader beats the runner-up. Queries that need a new page instead of a fix leave this list; hand them to `keyword-clustering` or content planning.

## Output format

`h1`: the domain.

Sections in this order:

1. **The verdict**: two or three bullets: how many striking-distance queries with real impressions, their combined impressions (window stated), the top three moves.
2. **The work list**: a table: Query | Page | Position (window) | Impressions | Est. volume (market) | KD | Value | Feasibility | The one change.
3. **Page actions**: one short block per page when several queries merge into one action: the queries it serves and the exact change.
4. **What was set aside**: branded and navigational queries, wrong-intent rankings, queries below the impression floor, and queries that need a new page (with the handoff).

## Guardrails

- Position is a per-query average over the stated window, not a fixed rank. A query at average position 8 can sit anywhere from 3 to 15.
- Never promise a position gain or a click count. CTR expectations by position are heuristics; label them as assumptions when used.
- Volume and difficulty are third-party estimates for a stated market; a missing row means no recorded data, not zero.
- The last ~3 days of Search Console data may be incomplete; say when the window includes them.
- Do not recommend rewriting a page that already converts well for a slightly different query; check the page's whole query set before the one change.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
