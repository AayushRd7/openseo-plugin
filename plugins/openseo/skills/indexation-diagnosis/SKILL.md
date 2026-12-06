---
name: indexation-diagnosis
description: "Find the pages Google is not indexing or is indexing wrongly (not indexed, crawled but not indexed, canonical or noindex mistakes, orphan pages, thin archives) from Search Console, the site audit crawl, and URL inspection, and return a fix list by page family with the exact change. Use when pages are missing from Google, when coverage dropped, or when the wrong URLs show up in search."
---

# OpenSEO Indexation Diagnosis

## Goal

Find the pages that should be in Google's index and are not, and the pages that are indexed and should not be, then say exactly what to change on each. Work by page family, not one URL at a time: a template-level fix beats fifty page-level tickets.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a page family or URL prefix to focus on, an existing audit to reuse

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first and ground the diagnosis in it: key pages mark the families that matter most, and writing preferences or custom sections may already record which URL variants are canonical.
2. This skill needs `business_overview` and key pages. If they are empty, infer the page families from the site and the crawl, confirm the priorities in one question, write them back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same diagnosis ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back what is durable (the families the report names via `addKeyPages`) and append a research log entry: `{ appendResearchLog: { summary: "Indexation diagnosis: <domain>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "indexation-diagnosis"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before any paid call. Most of this skill is free.
- `get_search_console_performance`: free. Pull `dimensions: ["page"]` over `last_3_months` with `rowLimit: 1000` and paginate with `startRow`. A page with impressions is in the index and being served. A page missing from the rows is "no recorded data", not proof it is unindexed.
- `inspect_urls`: free. Up to 10 URLs per call, each inside the connected property. Returns Google's index verdict and coverage state, robots and page fetch state, last crawl time, the Google-selected versus declared canonical (mismatches are called out), and referring URLs. It reads Google's stored index status; it does not run a live crawl.
- `run_site_audit`, `get_audit_status`, `get_audit_issues`, `get_audit_pages`: free crawl reads. Reuse a recent completed audit when one exists. Relevant issue types: `noindex-page`, `canonical-conflict`, `canonicalized-page`, `orphan-page`, `thin-content`, `duplicate-content`, `server-error`, `blocked-page`, `redirect-chain`, `broken-page`. `get_audit_pages` carries per-page indexability, sitemap membership, internal link counts, and crawl depth.
- `submit_indexnow_urls`: free. Tells Bing, Yandex, and other IndexNow engines that fixed pages changed. Google does not use IndexNow; say so when recommending it.
- `web_search`: free. A `site:` search is a rough indexation hint only; never treat it as authoritative next to Search Console.
- `get_ranked_keywords`: paid. Optional confirmation that a suspect page earns rankings, since a ranking page is indexed. Skip when Search Console already answers the question.

## Workflow

### 1. Build the inventory

Check for a recent audit with `get_audit_status` (no `auditId` returns the latest); start `run_site_audit` only when none exists or the site changed materially, and poll status between other work. Pull `get_audit_pages` with `limit: 1000`: every crawled URL with indexability, sitemap membership, internal link count, and crawl depth. Group URLs into page families by path pattern: products, services, blog, tag and category archives, pagination, utility pages. Record families the crawl could not read (`blocked-page`, `rate-limited-page`) as coverage gaps, not as indexation findings.

### 2. Cross-check against Search Console

Pull GSC page rows for `last_3_months` and join on URL. Three buckets:

- In the crawl and earning impressions: indexed and serving. Not the focus.
- In the crawl with no recorded GSC row: suspects. Low-demand pages land here too, so confirm before diagnosing.
- In GSC but not in the crawl: pages Google serves that the crawl never reached (orphans, deep pagination, blocked sections). These matter.

### 3. Confirm suspects with URL inspection

Batch `inspect_urls`, 10 URLs per call, for the suspects that matter to the business, money families first. Record the coverage state verbatim (for example "Crawled - currently not indexed", "Discovered - currently not indexed", "Excluded by 'noindex' tag", "Duplicate, Google chose a different canonical"), the canonical line, and the last crawl time. Stop inspecting when the pattern per family is clear; a family diagnosis needs representative examples, not every URL.

### 4. Diagnose by family

- Thin or duplicate archives (tags, categories, paginated tails): `thin-content`, `duplicate-content`, many near-identical pages. Choose per family: enrich, consolidate, or noindex.
- Canonical mistakes: `canonical-conflict`, `canonicalized-page`, or an inspection canonical mismatch. One declared canonical per page, and internal links that agree with it.
- Accidental noindex: `noindex-page` on pages that should rank. Fix the template, not just the page.
- Orphans: `orphan-page` plus GSC impressions means Google finds the page anyway; add internal links from the relevant hub page.
- Errors: `server-error`, `blocked-page`, `redirect-chain` on indexable URLs. Fix infrastructure before content.
- Indexed but should not be: search and utility pages, parameter URLs earning impressions. Recommend noindex or canonical, and removal from the sitemap.

### 5. Write the fix list

One row per family: the exact change, the URLs affected (count plus examples), the evidence (coverage state, audit issue, GSC window), and the expected effect in plain terms. Order by recoverable demand: families whose pages already earn impressions or rankings come first. After fixes ship, verify a sample with `inspect_urls`, submit the changed URLs with `submit_indexnow_urls` for the IndexNow engines, and note that Google indexing requests happen in Search Console itself.

## Output format

`h1`: the domain.

Sections in this order:

1. **The verdict**: two or three bullets: how many pages were checked, how many families have a real problem, the single biggest recoverable family.
2. **Fix list**: a table: Page family | Pages | Evidence (window and date) | Exact fix | Priority. One row per family, example URLs inside the cell.
3. **Family details**: one short block per family worth explaining: the pattern, two or three example URLs with their coverage states, the template-level change.
4. **Indexed but should not be**: a table, only when this bucket is non-empty.
5. **What was set aside**: suspects that turned out fine, families not checked and why, crawl coverage gaps.

## Guardrails

- A missing Search Console row means "no recorded data", never "not indexed". Low-demand pages earn no impressions while sitting in the index.
- `inspect_urls` reads Google's stored index status, not a live crawl. Quote coverage states verbatim and give the last crawl time when it matters.
- Never promise indexing or a timeline. The fix removes the barrier; Google's decision and schedule are its own.
- A noindexed or canonicalized page can be intentional. Confirm intent from project context or the user before recommending removal.
- Do not diagnose families the crawl could not read; report the coverage gap instead.
- Paid calls are optional here. Say the cost before any `get_ranked_keywords` batch, and ask before a planned batch over 2,000 credits.
