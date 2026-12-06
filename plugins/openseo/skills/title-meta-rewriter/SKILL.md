---
name: title-meta-rewriter
description: "Rewrite titles and meta descriptions for pages that get impressions but few clicks, in batches, using Search Console page and query data and the page's current tags, with brand rules, length limits, and the query each rewrite targets. Use when click-through rate lags behind impressions or when many pages need new snippets at once."
---

# OpenSEO Title and Meta Rewriter

## Goal

Find the pages whose snippets waste their impressions and rewrite their titles and descriptions in batches. Every rewrite names the query it targets, respects the brand rules, and fits the length limits, so the output is ready to paste.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a page family, a minimum impression floor, or a batch size

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Writing preferences and positioning hold the brand rules: whether landing pages carry the brand name, the preferred separator, the tone. Key pages mark the URLs where a snippet matters most.
2. This skill needs `business_overview` and key pages. If they are empty, infer the brand pattern from the site's current titles, confirm it in one question, write it back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same batch ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, append a research log entry: `{ appendResearchLog: { summary: "Title and meta rewrite: <domain>, <n> pages. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "title-meta-rewriter"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. The core workflow is free.
- `get_search_console_performance`: free. `dimensions: ["page"]` over `last_28_days` or `last_3_months` with a stated `minImpressions` floor for the candidate list, then `dimensions: ["query","page"]` (or a page filter per candidate) for the queries each page actually serves. CTR comes back as a 0 to 1 fraction; positions are per-query averages.
- `get_audit_pages`: free. Current titles and descriptions per URL from the latest crawl, so rewrites start from what is live.
- Web reading (fetch or scrape): the page itself, whenever the current tags are stale, missing, or the rewrite depends on the page's actual content. A description must match what the page delivers.
- `get_keyword_metrics`: paid, one batch. Volume for the target queries, when sizing the batch by demand matters. Say the cost first.
- `get_serp_results`: paid, ~5 credits per keyword at depth 20, up to 10 per call. For the few highest-stakes pages: what the competing snippets look like. Optional.

## Workflow

### 1. Build the candidate list

Pull page rows over the chosen window with the impression floor. Compute CTR per page and flag the pages whose CTR lags their position band. Any CTR expectation by position is a heuristic: state the assumption (for example, "pages averaging positions 1 to 3 should clear 5%") and keep it consistent. Drop pages whose problem is position, not snippet: a page at average position 18 needs ranking work first, and rewriting its title will not fix that. Say how many pages were set aside for this reason.

### 2. Collect the raw material

For each flagged page: its top queries from the query-and-page pull (the rewrite targets the query with the most impressions, not the page's topic in the abstract), its current title and description from `get_audit_pages`, and the page content itself when the tags are missing or the promise needs checking. Note pages where the crawl and the live page disagree.

### 3. Rewrite in batches

Apply the rules to every page in the batch:

- **Target one query.** The primary query goes near the front of the title; secondary queries shape the description.
- **Brand rules.** Landing pages (home, product, pricing, category, key pages) carry the brand, in the site's existing pattern. Posts and guides may drop the brand when length is tight and the title is stronger without it. Follow the project's recorded preference when one exists; otherwise match the pattern most of the site already uses, and say which.
- **Length limits.** Titles of roughly 50 to 60 characters, descriptions of roughly 70 to 160. The audit flags `title-too-long`, `title-too-short`, `meta-description-too-long`, and `meta-description-too-short` outside these bands.
- **One honest promise.** The description says what the page delivers and gives a reason to click. Never invent numbers, ratings, awards, or claims the page does not contain. Read the page before writing its promise.
- **No stuffing.** One primary query, natural language, no repeated keyword variants.

### 4. Check the batch

Re-read each rewrite against its page: does the promise hold, does the title still describe the page, is the brand rule applied consistently across the batch? Flag any page where the current snippet already performs near its band's expectation; rewriting it adds risk, not upside.

### 5. Hand off application

The report is a paste-ready batch, not a deploy. The user applies the tags, or hands the list to AAA Brainy with a clear go-ahead (Brainy rewrites titles under the project's approval level). Say which, and note that snippet changes can move CTR either way for a few weeks while Google re-reads the pages; the re-check date belongs in the report.

## Output format

`h1`: the domain.

Sections in this order:

1. **The verdict**: two or three bullets: how many pages were flagged, their combined impressions (window stated), and the realistic upside stated as an assumption, not a forecast.
2. **The rewrite batch**: a table: Page | Target query (impressions, window) | Current title | New title | New description | Why. Include character counts for the new tags.
3. **Pages checked and kept**: pages whose snippets already perform, with the numbers that say so.
4. **What was set aside**: pages with a position problem rather than a snippet problem, pages that could not be read, and families outside the requested scope.

## Guardrails

- CTR is position-dependent. Never call a low CTR a snippet problem without checking the position band first, and never promise a click gain.
- Never invent statistics, ratings, customer counts, or awards for a title or description. The page's real content is the only source.
- Quote the window and market for every impressions or CTR figure. A page missing from the rows has no recorded data, not zero.
- Keep brand rules consistent across the batch; a mixed pattern is worse than either rule applied alone.
- Descriptions must match the page. A clickbait snippet buys a click and loses the visitor, and Google may rewrite it anyway.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
