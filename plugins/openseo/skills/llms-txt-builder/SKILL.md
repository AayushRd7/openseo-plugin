---
name: llms-txt-builder
description: "Build an llms.txt file (and an llms-full.txt outline) for a site from its real pages: what the site is, the pages that matter, and what each one answers, written so an AI engine can find and cite it. Use when the user wants an llms.txt, asks how AI crawlers should read their site, or wants a machine-readable map of their content."
---

# OpenSEO llms.txt Builder

## Goal

Produce a ready-to-host llms.txt built from the site's real pages: a short statement of what the site is, then curated sections of links with one-line descriptions of what each page answers. Optionally outline the llms-full.txt companion. Every line comes from a page that was actually read.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: pages to include or exclude, and whether to draft the llms-full.txt outline

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. The business overview and positioning supply the opening statement; key pages are the first candidates for the curated lists.
2. This skill needs `business_overview` and key pages. If they are empty, infer both from the site and the crawl, confirm the statement in one question, write them back with `update_project_context`, and continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. This skill is free end to end; the log matters only for reusing a recent crawl or page list.
4. On finish, write back the pages the file names via `addKeyPages` and append a research log entry: `{ appendResearchLog: { summary: "llms.txt build: <domain>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "llms-txt-builder"`. If that skill is not available, say so and stop before writing HTML. The file content also goes in the chat inside a fenced code block, so the user can copy it without opening the report.

## OpenSEO MCP tools

- `get_search_console_performance`: free. `dimensions: ["page"]` over `last_3_months` shows which pages earn impressions, so the file points AI engines at pages with proven demand.
- `get_audit_pages`: free. The crawl inventory: URLs, titles, descriptions, and word counts, so sections are built from pages that exist and are indexable.
- `run_site_audit`, `get_audit_status`: free. Only when no recent audit exists and the page inventory is needed.
- Web reading (fetch or scrape): the key pages themselves. Each one-line description is written from the page's real content, never from its URL or title alone.

No tool in this workflow spends credits. If a paid call seems useful (for example, domain context), say the cost and ask first.

## Workflow

### 1. Gather the page inventory

Pull the latest audit's pages (`get_audit_pages`, `limit: 1000`) and the Search Console page rows over `last_3_months`. Join them: the file should list pages that exist, are indexable, and matter. Drop redirected, noindexed, and thin utility URLs (the audit's `indexable`, `in sitemap`, and word count fields carry this).

### 2. Choose the pages that matter

Group candidates by family and select:

- **Core**: home, product or service pages, pricing, about, contact.
- **Docs and reference**: documentation, API docs, help centers, glossaries.
- **Guides and comparisons**: the articles and comparison pages that earn impressions.
- **Optional**: changelog, security or trust pages, research and data pages.

Keep the file selective: tens of links, not hundreds. A curated map is the point; a full sitemap duplicate is not. Record the excluded families and why.

### 3. Read and describe

Read every page that will be listed. Write one line per page: what question it answers or what it provides, in plain words, from the page's content. "Pricing for the hosted plans, with the free tier limits" earns a citation; "Our pricing page" does not. Never invent a description from a URL.

### 4. Write the file

Follow the llms.txt convention:

- An H1 with the site or product name.
- A blockquote with a two or three sentence statement of what the site is and who it serves, from the business overview.
- `## Section` headings per family, each a markdown list: `- [Page title](absolute URL): one-line description`.
- An `## Optional` section for secondary links, so engines can skip them when context is tight.

Absolute URLs only, matching the site's canonical host and scheme. Re-check that every listed URL returns a live page (the audit data plus the reads from step 3 cover this).

### 5. Outline llms-full.txt when asked

The full variant inlines page content. Deliver the outline: which pages get inlined, in what order, and which sections of each page to include. Generating the full file means reading every page end to end; offer it as a follow-up and say so.

### 6. Set expectations and maintenance

Tell the user where to host it (`/llms.txt` at the site root), that it is an emerging convention rather than a standard any engine is obliged to read, and that it earns its keep when it stays current: regenerate or review it when pages launch, move, or die. Suggest a re-check on the same cadence as the site audit.

## Output format

`h1`: the domain.

Sections in this order:

1. **The verdict**: two or three bullets: how many pages made the file across how many sections, and the families deliberately left out.
2. **The file**: the complete llms.txt in a fenced code block, ready to host.
3. **What each line says**: a table: Section | Page | The one-line description and the page it came from. This is the evidence the descriptions are real.
4. **llms-full.txt outline**: when requested: the pages to inline, in order.
5. **What was set aside**: excluded families and pages with the reason (thin, duplicated, utility, redirected), plus pages that could not be read.

## Guardrails

- llms.txt is an emerging convention. No engine is obliged to fetch or honor it; never promise citations, indexing, or visibility from publishing it.
- Every description comes from a page that was read. Never invent a summary from a URL, a title, or the business overview alone.
- List only live, indexable, canonical URLs. A redirected or noindexed page has no place in the file.
- Keep the file short enough to be useful: curation is the value. When everything is important, nothing is.
- Do not include pages behind logins, staging hosts, or URLs the user asked to keep out.
- The file describes the site as it is. Do not write marketing claims into the statement that the site itself does not support.
