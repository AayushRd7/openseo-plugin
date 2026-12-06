---
name: serp-landscape-analysis
description: "For a query cluster, describe who ranks, the result types and SERP features, the dominant intent and format, and the strength of the ranking domains, then write the page-type and format spec a new or rewritten page must meet. Use before entering a topic, when a page type keeps losing, or when choosing between content formats."
---

# OpenSEO SERP Landscape Analysis

## Goal

Read the search results for a query cluster as a market: who wins, with what kind of page, behind what features, backed by how much authority. The output is a page-type and format spec a new or rewritten page must meet to compete, plus an honest call on whether the site can.

## Required inputs

- `projectId`
- The query cluster (3 to 10 queries sharing an intent), or a topic to expand into one
- Optional: the market (country, language, device) when it differs from the project default

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. The business overview and goal decide which intents in the cluster are worth serving; saved competitors are the domains to watch in the results.
2. This skill needs `business_overview`. If it is empty, infer it from the site, confirm in one question, write it back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. SERP rows for the same queries, market, device, and depth are cached for 12 hours; a repeat read inside that window costs nothing, and the log may already hold the analysis.
4. On finish, append a research log entry: `{ appendResearchLog: { summary: "SERP landscape: <cluster>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "serp-landscape-analysis"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call. Each row carries type, rank (counting every element), organic-only rank, title, URL, domain, and description. Ads, People Also Ask, video, image, local pack, and other features appear as row types, so feature prevalence is readable from the same call.
- `research_keywords`: paid, ~54 credits per seed at the default limit. Expands a topic into a cluster when the user brings one seed instead of a query set.
- `find_serp_competitors`: paid. Compares domains competing across the supplied keyword set in one market; the fast way to name the recurring winners.
- `get_domain_overview`: paid, ~100 to 300 credits typical per domain, cached 12 hours. Organic footprint estimates for the 3 to 5 domains that decide feasibility. Estimates only; they have no single observation date.
- `get_backlinks_overview`: paid, ~50 credits per domain (~25 per page). Authority context for the two or three pages that hold the top spots.
- `get_keyword_metrics`: paid, one batch. Volume and difficulty per cluster query.
- `web_search`: free. Orientation on unfamiliar domains before spending on their metrics.

## Workflow

### 1. Fix the cluster

Confirm the 3 to 10 queries share one intent; a cluster mixing "how to choose X" with "buy X" produces a spec no single page can meet. When the user brings a topic, expand it with `research_keywords` (state the cost) and pick the cluster with the user. Record the market and device.

### 2. Read the results

Batch `get_serp_results` for the cluster. Per query, record:

- The top 10 organic domains and their page types (product, category, guide, listicle, comparison, forum thread, video, tool).
- The features present: ads, People Also Ask, video, images, local pack, discussions. Features shape the format spec and the realistic click share.
- Whether the same domains and page types repeat across the cluster, or the SERP fragments by query.

### 3. Aggregate the landscape

Across the cluster:

- **Dominant intent and format**: the page type most winners share, and the minority types that still win (they show the tolerated alternatives).
- **Recurring domains**: who owns the cluster. Use `find_serp_competitors` when the cluster is large, and `web_search` to identify unfamiliar winners for free.
- **Feature pressure**: clusters dominated by ads, a local pack, or video carousels leave fewer organic clicks; say so in the feasibility call.
- **Discussion presence**: forums and UGC ranking for several queries signal unmet or opinion-seeking demand; a polished guide is not always the answer.

### 4. Weigh the strength gap

For the 3 to 5 domains that decide feasibility, pull `get_domain_overview`, and `get_backlinks_overview` for the one or two pages holding the top spots when the decision hinges on authority. Present these as third-party estimates with no single observation date. The question is not "are they bigger" but "is the gap closable with a better page, or does it require authority the site does not have".

### 5. Write the spec

The deliverable is a build spec:

- **Page type**: the type the evidence supports (guide, comparison, category, tool, video), and the type to avoid even if the site prefers it.
- **Required sections and formats**: what every winner shares (lead element, table, steps, media), from the result titles, descriptions, and the pages themselves when reading is needed.
- **Feature targets**: the People Also Ask questions to answer, the video or image opportunity, the featured-snippet format when one is visible.
- **Feasibility call**: compete directly, enter with a differentiated angle (name it), or pick a different cluster. When the honest answer is "not this cluster", say so and show why.

## Output format

`h1`: the cluster or topic.

Sections in this order:

1. **The verdict**: two or three bullets: the dominant intent and format, who owns the cluster, and the feasibility call.
2. **The landscape**: a table: Query | Top page types | Features present | Recurring domains. One row per query, market and date in the header.
3. **Who wins and why**: one short block per recurring domain: the page type they win with and the authority context (estimates labeled).
4. **The page spec**: page type, required sections and formats, feature targets, in priority order.
5. **What was set aside**: queries dropped from the cluster and why, page types the evidence rejects, and the domains not worth chasing.

## Guardrails

- A SERP read is a snapshot: record the queries, market, device, and date. Results and features vary by user and over time.
- Domain traffic and keyword counts are third-party estimates, not measurements; label them.
- Never promise a ranking. The spec describes what the current winners share; it does not guarantee an outcome.
- A feature row (ads, People Also Ask, video) is not an organic result; count organic listings by their organic rank, not the raw position.
- When the evidence says the cluster is unwinnable for this site, the report says so. A spec for a page that cannot compete is not a deliverable.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
