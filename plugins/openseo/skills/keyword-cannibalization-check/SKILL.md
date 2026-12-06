---
name: keyword-cannibalization-check
description: "Find the queries where several of the site's own pages compete for the same search, and return a consolidation plan: one canonical page per intent, the others merged, redirected, or rewritten to a different intent, with internal links pointing the right way. Use when rankings swap between URLs, when a query splits clicks across pages, or before merging overlapping content."
---

# OpenSEO Keyword Cannibalization Check

## Goal

Find the queries where the site's own pages split visibility, decide which page should own each intent, and give a consolidation plan for the rest. The output is a page decision per cluster, not a list of duplicate-looking URLs.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a query, page family, or topic to check, instead of a whole-site scan

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Saved key pages are the usual keepers in a consolidation; positioning and the goal decide which intent matters when two pages serve different ones.
2. This skill needs key pages. If none are saved, propose the keeper per cluster from the evidence and confirm with the user, then write the confirmed set back with `update_project_context` (`addKeyPages`). Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same research ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back what is durable (keeper pages via `addKeyPages`) and append a research log entry: `{ appendResearchLog: { summary: "Cannibalization check: <domain or query set>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "keyword-cannibalization-check"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. The core scan is free.
- `get_search_console_performance`: free. `dimensions: ["query","page"]` over `last_3_months` with `rowLimit: 1000`, paginating with `startRow`, maps real queries to the pages earning impressions for them. This is the primary evidence.
- `get_ranked_keywords`: paid. Domain-level keyword, URL, rank, and volume rows catch splits that GSC sampling hides, and `scope: "exact_url"` checks one page. Say the cost before the call.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call, cached 12 hours for the same market and depth. Shows which URL Google returns today for the head term and what page type wins.
- `get_keyword_metrics`: paid. One batch hydrates the cluster head terms with volume, difficulty, and intent so the plan is sized by real demand.
- `get_audit_pages`: free. Current titles and word counts per URL expose near-duplicate pages the query data only hints at.

## Workflow

### 1. Pull the query-to-page map

Run `get_search_console_performance` with `dimensions: ["query","page"]` over `last_3_months`, `rowLimit: 1000`, following `startRow` while `hasMore` is true. Group rows by query and flag every query with two or more pages earning impressions. Note the window; positions are per-query averages.

### 2. Filter to real fights

Not every multi-page query is cannibalization. Keep a cluster when at least two pages have material impressions and overlapping positions, or when the weaker page's share is large enough to matter. Set aside:

- One page at a strong position and a distant second: a hierarchy, not a fight, unless the second page's impressions are material.
- Pages serving different intents (a guide and a product page both shown for a broad term): label the intent split instead of consolidating.
- Navigational queries where the homepage and an inner page both appear: usually correct.

### 3. Confirm who Google prefers

For the head term of each kept cluster, run `get_serp_results` (batch up to 10) and record which of the site's URLs appears and at what organic position, plus the winning page type. When the site's two URLs trade places across queries in the cluster, say so; instability is part of the cost. Use `get_ranked_keywords` at domain level when GSC coverage looks thin for a family.

### 4. Decide the keeper and the action per URL

For each cluster:

- **Keeper**: the page with the best combination of current position, impressions, content quality, and fit with the key pages list. One canonical page per intent.
- **Merge and redirect**: the weaker page covers the same intent with less to lose. Fold anything unique into the keeper, 301 the URL, and update internal links to point at the keeper.
- **Rewrite to a different intent**: the page deserves to exist but targets the wrong query. Give the new target query (from the cluster data or `get_keyword_metrics`) and the section changes that separate it from the keeper.
- **Canonical or noindex**: near-duplicates that must stay reachable (print views, parameter variants) get a canonical to the keeper; thin leftovers get removed or noindexed.

Specify the internal link change per cluster: which pages currently link to the loser with the keeper's anchor text, and where those links should point. Check `get_audit_pages` titles and word counts to confirm the near-duplicate diagnosis before recommending a redirect.

### 5. Size what is at stake

Batch `get_keyword_metrics` for the cluster head terms (up to 700 keywords in one call). Report combined impressions from GSC and estimated volume per cluster, with market and window. Do not add overlapping query variants as if they were different searchers.

## Output format

`h1`: the domain or query set.

Sections in this order:

1. **The verdict**: two or three bullets: how many queries split across how many pages, the combined impressions at stake, the one consolidation with the largest payoff.
2. **Consolidation plan**: a table: Query cluster | Pages (position, impressions, window) | Keeper | Action for the others (merge and 301, rewrite to intent X, canonical, noindex) | Internal link change.
3. **Cluster details**: one short block per cluster worth explaining: the evidence, why the keeper wins, what moves to it.
4. **What was set aside**: multi-page queries that are correct as they are, with the reason (intent split, hierarchy, navigational).

## Guardrails

- Split impressions are evidence of overlap, not proof of harm. Google showing two pages is sometimes the right answer; say when it is.
- Never recommend redirecting a page that serves a different intent. A rewrite target is a recommendation, not a finding; label it.
- Positions are per-query averages over the stated window, not fixed ranks. Quote the window and market for every number.
- A page missing from GSC rows has no recorded data, not zero traffic.
- Check for a redirect's existing backlinks before recommending it; if the loser has links the keeper lacks, note the redirect preserves them.
- Say the cost before paid calls (`get_ranked_keywords`, `get_serp_results`, `get_keyword_metrics`), and ask before a planned batch over 2,000 credits.
