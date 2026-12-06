---
name: content-gap-vs-top-results
description: "Read the pages that rank for a target query, list the topics, questions, and formats they cover, compare them with the site's page, and return the missing sections in priority order with the sources that prove each point. Use before rewriting a page that underperforms for a query it should win."
---

# OpenSEO Content Gap vs Top Results

## Goal

Show exactly what the winning pages for a query cover that the site's page does not, and turn the difference into an ordered rewrite spec. Every claimed gap carries the sources that prove it; nothing is asserted from memory.

## Required inputs

- `projectId`
- The target query (or a small cluster of close variants)
- The site's page URL to compare
- Optional: the market (country, language) when it differs from the project default

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Positioning and writing preferences decide which winning sections the page should match and which it should deliberately skip.
2. This skill needs `business_overview` and the key page under review. If the overview is empty, infer it from the site, confirm in one question, write it back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same query was analyzed within the last 30 days, reuse the SERP read and say so instead of re-buying it.
4. On finish, append a research log entry: `{ appendResearchLog: { summary: "Content gap: <query> vs <page>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "content-gap-vs-top-results"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call, cached 12 hours for the same market and depth. The ranking pages to read, and the result features that shape the format spec.
- `get_search_console_performance`: free. The page's current queries, positions, and CTR for the target query, so the gap analysis starts from real performance.
- `get_audit_pages`: free. The page's current title, description, and word count from the latest crawl.
- `get_keyword_metrics`: paid, one batch. Volume and difficulty for the target query and its close variants, so the rewrite is sized by real demand.
- Web reading (fetch or scrape): the top ranking pages and the site's page. This is where the topic, question, and format coverage comes from; the SERP tool only supplies the URLs.

## Workflow

### 1. Frame the comparison

Confirm the query, the page, and the market. Pull the page's current performance for the query from Search Console (`dimensions: ["query","page"]` with a page filter, or the page's row set): position, impressions, CTR, window. A page at position 3 with a thin section list needs a different spec than a page at position 18 with the wrong format.

### 2. Read the winners

Run `get_serp_results` for the query (and up to 9 close variants in the same call). Take the top 5 organic results, skipping ads and features, and read each page. For every page record:

- **Topics covered**: the sections and subtopics, in order.
- **Questions answered**: explicit FAQs and the questions the body answers implicitly.
- **Formats used**: comparison tables, calculators, video, images, step lists, downloadable assets, expert quotes.
- **Freshness and depth signals**: visible update dates, word-range sense, sourcing.

Read the site's page the same way. When a winner cannot be fetched (paywall, bot protection), say so and exclude it from coverage claims rather than guessing.

### 3. Diff the coverage

Three lists:

- **Missing and shared**: topics or questions at least three of the five winners cover and the page does not. These are the priority gaps.
- **Missing and differentiating**: coverage only one or two winners have, which may be why they win, or may be their weakness. Judge against intent.
- **Present and better**: what the page already does as well as or better than the winners. The rewrite protects these; say so explicitly.

Also name the format mismatch when there is one: the query wants a comparison table and the page is prose, or the winners are all tools and the page is an article.

### 4. Prioritize and write the spec

Order the missing sections by: shared coverage across winners, fit with the query's intent, and fit with the business's positioning. For each section give: the heading or working title, what it must answer (from the winners' coverage, in the business's own words), and the source URLs that prove the point. Never copy winner text; coverage is evidence of what searchers want, not material to reuse.

Close with the format requirements (lead element, table or list needs, media) and the demand context from `get_keyword_metrics`: volume and difficulty for the query, market stated.

## Output format

`h1`: the target query.

Sections in this order:

1. **The verdict**: two or three bullets: whether the gap is depth, format, or intent; the page's current position for the query (window stated); the three highest-priority additions.
2. **Missing sections**: a table in priority order: Section | Covered by (source URLs) | Why it matters for this query | Effort.
3. **Format spec**: the lead element, the required formats (table, list, tool, video), and the freshness signals, each tied to what the winners show.
4. **Already strong**: what the page does as well as or better than the winners, to protect in the rewrite.
5. **What was set aside**: winner coverage the business should not copy (off-positioning, unverifiable claims), winners that could not be read, and variants not analyzed.

## Guardrails

- Never copy or paraphrase winner text into the spec. Describe the coverage; the writing is original.
- Coverage by ranking pages is evidence of searcher intent, not a ranking formula. More sections is not automatically better; match intent, not word count.
- Every claimed gap names its sources. A gap without a source is an opinion; keep it out of the table.
- Rankings are a snapshot: record the query, market, device, and date for the SERP read.
- A page that cannot be fetched is excluded from coverage claims, not guessed at.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
