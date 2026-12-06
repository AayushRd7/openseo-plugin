---
name: question-keyword-mining
description: "Mine the questions buyers ask (People Also Ask presence in search results, question-shaped keyword suggestions, and Search Console queries) and turn them into a FAQ and question-page plan mapped to existing pages, with FAQPage schema guidance. Use when planning FAQ content, question pages, or answer-first sections."
---

# OpenSEO Question Keyword Mining

## Goal

Collect the real questions buyers ask about the topic, decide which existing page should answer each one, and flag the questions no page answers. The output is a FAQ and question-page plan, not a raw keyword dump.

## Required inputs

- `projectId`
- The site domain (from the project or the user)
- Optional: a topic or seed set to focus on, instead of a whole-site scan

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first. Key pages are the natural homes for FAQ blocks; the business overview decides which questions are worth answering at all.
2. This skill needs key pages. If none are saved, propose the mapping from Search Console and the crawl, confirm it, write it back with `update_project_context` (`addKeyPages`), then continue. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same research ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back what is durable and append a research log entry: `{ appendResearchLog: { summary: "Question mining: <domain or topic>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "question-keyword-mining"`. If that skill is not available, say so and stop before writing HTML.

## OpenSEO MCP tools

- `whoami`: confirm the connection and credits before paid calls. The Search Console pass is free.
- `get_search_console_performance`: free. `dimensions: ["query","page"]` over `last_3_months`, `rowLimit: 1000`, paginating with `startRow`. Filter the returned rows to question-shaped queries (who, what, why, how, when, which, where, can, could, does, do, is, are, should) yourself; the API has no regex filter.
- `research_keywords`: paid, ~54 credits per seed at the default result limit (up to 5 seeds per call). Expands a topic into related terms, including question-shaped ones, with volume and difficulty.
- `research_ai_visibility_prompts`: paid, cached 24 hours, US English only. The questions around a keyword with the sources ChatGPT cites for them; built mostly from People Also Ask data. Use it when the plan should also serve AI answers.
- `get_keyword_metrics`: paid. One batch (up to 700 keywords) hydrates the question list with volume, difficulty, and intent.
- `get_serp_results`: paid, ~5 credits per keyword at the default depth 20, up to 10 queries per call. A People Also Ask block in the returned rows confirms Google sees question demand for the query; the trimmed rows do not include the individual questions, so never quote question text from this tool.
- `web_search`: free. Surfaces question phrasing from forums and articles when a topic needs more raw material.
- `save_keywords`: optional. Tag the final question set after user confirmation.

## Workflow

### 1. Mine what the site already gets asked

Pull GSC query-and-page rows over `last_3_months` and filter to question-shaped queries. Each row already carries the page Google chose to answer it, which is the mapping baseline. Keep the window in the output.

### 2. Expand with research

For the topic seeds (from the user, the key pages, or the top GSC pages), run `research_keywords` (state the per-seed cost) and keep the question-shaped rows with their volume and difficulty. When the plan should also serve AI answers, run `research_ai_visibility_prompts` on the main seed and note the overlap: questions people ask Google and questions they ask ChatGPT are related but not identical sets. Use `web_search` for phrasing variety when a topic is thin.

### 3. Hydrate and clean

Batch the combined question list through `get_keyword_metrics`. Drop duplicates, near-duplicates (keep the canonical phrasing, note the variants), branded support questions that belong in documentation rather than SEO pages, and questions with no plausible connection to the business.

### 4. Map each question to a page

Per question, exactly one of:

- **Existing page, add to its FAQ block**: the page already ranks or earns impressions for the question, or the question sits squarely inside the page's topic. Name the page and where the block goes.
- **Existing page, answer in the body**: the question is central enough to deserve a section, not a footnote. Name the section.
- **New question page**: real recorded volume, no existing page fits, and the answer can stand alone. Propose the page and its target question.
- **No action**: navigational, branded-support, or off-strategy questions, with the reason.

Group questions that one page can answer together; a page answering eight related questions beats eight thin pages.

### 5. Write the schema guidance

For every page that gets a FAQ block:

- Use FAQPage structured data only for questions and answers visible on the page, word for word. Never mark up content that is not there.
- One FAQPage per page, covering that page's questions; do not split one page's questions across two schema blocks.
- Keep answers self-contained: the question, then a direct two to four sentence answer, then detail if needed.
- Say plainly that structured data makes the page eligible for rich results and helps machines parse the Q&A; it does not guarantee a rich result, and eligibility rules change, so check the current search gallery guidance before promising anything.

## Output format

`h1`: the domain or topic.

Sections in this order:

1. **The verdict**: two or three bullets: how many real questions were found (sources stated), how many map to existing pages, the top three gaps worth a new page.
2. **The question map**: a table: Question | Source (GSC, research, AI prompt research) | Volume (market, or "no recorded data") | Target page | Action (FAQ block, body section, new page, no action).
3. **Page plans**: one short block per page receiving a FAQ block: the questions in order, the placement, and the schema note.
4. **New page proposals**: only for questions with recorded demand and no fitting page.
5. **What was set aside**: dropped question families and why, plus questions with no recorded volume that may still be worth answering for AI answers (labeled as such).

## Guardrails

- People Also Ask questions vary by user, location, and time. A PAA block's presence confirms question demand; it is not a stable list.
- A question with no recorded volume is "no recorded data", not zero demand. Say which source each volume figure came from, with the market.
- Never quote question text as coming from `get_serp_results`; its rows confirm the feature, not the questions.
- FAQ content must match the page's real content. Do not recommend questions the business cannot answer accurately.
- Schema guidance is eligibility, not a promise of rich results.
- Say the cost before paid calls, and ask before a planned batch over 2,000 credits.
