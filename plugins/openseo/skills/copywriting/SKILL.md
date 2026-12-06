---
name: copywriting
description: "Write or rewrite page copy that ranks and converts: landing pages, collection and category pages, product pages, blog posts and homepages, grounded in the queries people actually type, with titles, meta descriptions, FAQs and a handoff block for whoever publishes."
---

# OpenSEO Copywriting

## Goal

Produce the words for one page, in the visitor's language, in the format the search results reward, with nothing invented. The output is ready to publish and comes with the title, meta description and a handoff block for whoever applies it.

## Required inputs

- `projectId`
- The page to write or rewrite: a URL, or a page type plus the query cluster it should own
- What the page is for: the one action a visitor should take

If `projectId` is missing, use `list_projects` first. If the page type is unclear, decide it from the intent of the top queries and say so in one line.

## Project context

1. Call `get_project_context` first. Use the business overview, the goal, the competitors and the key pages already saved.
2. This skill needs `business_overview` and `current_goal`. If either is empty, ask one short question or infer from the site and confirm, then write it back with `update_project_context`.
3. Ask for what context rarely holds and copy cannot do without: a writing sample or three words that describe the voice, the proof the business can show (numbers, reviews, case studies, guarantees), and any claim that must not be made. If nobody answers, state your assumption in one line and continue.
4. On finish, write back what is durable with `update_project_context`: a sharpened `business_overview`, competitors that kept appearing, and the page you wrote via `addKeyPages`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "copywriting"`. If that skill is not available, give the copy in chat in the output format below.

## Diagnose before writing

Read what exists, then say which situation you are in, in one line with the evidence:

| Situation | What you see | What you do |
| --- | --- | --- |
| A. Blank or slop | No page, or company-speak with no point of view | Build the argument from the project context and the search data. You choose the angle, never the facts |
| B. A real voice is present | A draft with an opinion, a vocabulary, a story | Keep their argument and their words. Fix the buried lead, the vague lines and the order. Do not upgrade "stuff" to "solutions" |
| C. A point edit | "Fix this headline", "rewrite the meta description" | Change only that, plus the minimum around it so it fits. Return the rest untouched |

## OpenSEO MCP tools

- `get_search_console_performance`: the queries the page (or the site) already earns impressions for, with clicks, CTR and position. Filter by `page` to get one page's queries. These are the words buyers actually type; use them over any thesaurus.
- `get_keyword_metrics`: intent (informational, commercial, transactional), volume and difficulty for the query cluster, so the page type follows the intent.
- `get_serp_results` and `web_search`: the SERP is the spec. Read the top five results for the primary query: their format (service page, comparison, listicle, tool), their headings, the People Also Ask boxes. `web_search` costs nothing and shows who is present; spend `get_serp_results` only where exact positions or SERP features change the format.
- `get_audit_pages` and `get_audit_issues`: what is on the page today (title, headings, word count, metadata problems) when a site audit exists.
- `get_google_analytics_page_performance`: engagement and conversions for the page, when Analytics is connected. A page with traffic and no conversions is a copy and offer problem, not a traffic problem.
- `read the page yourself`: fetch the URL to see the real headings, the proof, the forms and the CTAs. In the app, use `read_pages`.

## Workflow

1. Read the page and the project context. State the diagnosis (A, B or C) in one line.
2. Pull the page's queries from Search Console, then the primary query's SERP. Note the winning format and the questions people ask.
3. Classify the intent and lock the page type from the table below. If the winning format is a tool and the page is an article, say so: that is a page-type problem copy cannot fix.
4. Check the offer in one line. If the thing being sold is vague, unproven or priced without terms, say that before writing. Better copy on a weak offer moves little.
5. Decompose and lock. Break the page into named units: title, meta description, H1, subhead, primary CTA, each section heading and body, proof lines, FAQ. For each unit draft two or three candidates, keep the best, fix its worst flaw, and lock it. Never write the page in one pass.
6. Build the skeleton from the page-type table, then fill it. Answer first: the direct answer inside the first 100 words, then the depth.
7. Write the titles and meta by the rules below. Run every line through the line-level gate.
8. Write the FAQ as plain question and answer pairs, in the words of the People Also Ask boxes and the Search Console queries. These are the lines AI answers quote.
9. Run the AI-tells pass. Read it aloud. Cut every line you cannot give a reason for.
10. Deliver in the output format. Mark every missing fact `[NEED: ...]`; never fill it with a guess.

## Page types

| Page type | The visitor's job | Skeleton, in order | Rules that matter most |
| --- | --- | --- | --- |
| Landing page (one offer, from search or ads) | Take one action | Hero: headline, subhead, CTA, one proof signal. Proof bar. Problem. Benefits (3 to 5). How it works (3 steps). Proof: testimonial or case. Who it is for. Comparison. FAQ (6 to 12). Risk reversal. The same CTA again | One primary action. Match the message to the source: the ad headline or the top query appears in the hero. Numbers over adjectives. Proof sits beside the claim it supports. No competing action above the fold |
| Collection or category page (shop or blog) | Pick from the range, or go one level deeper | H1 in customer language. One or two sentences that frame the choice. The products. How to choose (3 to 5 short sections). FAQ. Related collections | Short intro above the grid, long copy below it. Prices and the facts buyers filter on in plain text. Every product claim true. The title carries the site name |
| Product page | Decide, then buy | Name and one-line outcome. Price and terms. What it does (features as outcomes). Specs table. Who it is for and not for. Delivery, returns, guarantee. Reviews (only real ones). FAQ: sizing, shipping, compatibility. Related | Benefit first, feature second. Specs in a table. No invented reviews, ratings or stock levels. Scarcity only when true |
| Blog post | Get an answer, then take a small step | Title with the promise. The answer in the first 100 words. H2s as the questions readers ask. One idea per section. Examples with numbers. FAQ. One CTA that matches the topic. Related reading | Headings make a claim or ask a question, never a category label. No brand in the title. No paragraph that could have been written without doing the work |
| Homepage | Find the path for my situation | Category, audience, primary CTA, proof. Proof bar. Paths (2 to 4 audiences or jobs). How it works. Proof. FAQ. The primary action again | The broadest value proposition in plain words. Each audience recognises itself within one screen. The title carries the site name |

## Titles, meta descriptions and headings

- Title: 60 characters or fewer, primary keyword first, one concrete differentiator (a number, a year, an outcome, a place). Landing pages, the homepage, collection and product pages end with the site's name. Blog titles carry no brand.
- Meta description: about 150 characters, written as ad copy. The outcome, the reason to click, no filler. It does not rank the page; it earns the click.
- One H1 that matches the intent. It may say more than the title. H2 and H3 headings mirror the People Also Ask boxes and the sub-intents.
- Write the claim a reader can check. "From 4 hours to 15 minutes a week" beats "Save time".
- Never keyword-stuff. One page per intent: if two pages on the site answer the same query, say so and name the page that should own it.

## The line-level gate

Run every line through three questions:

1. Can the reader picture it?
2. Can it be proven true or false?
3. Could a competitor write this exact sentence? If yes, rewrite it from the facts.

Three passes, keep it. Two, sharpen the weak one. One or none, rewrite it or mark `[NEED: ...]`.

- Ration the punch. Most lines are plain, specific and declarative. A page gets one or two memorable lines, usually the headline and one section.
- CTA copy is a verb plus what they get: "Get my free quote", "See the price list", "Book a call". Never "Submit", "Sign up", "Learn more", "Click here".
- Put proof where the doubt is: the review next to the price, the guarantee next to the CTA, the number next to the claim.
- When a claim cannot be supported, name the claim, say why it falls short, and give the closest supportable line plus the evidence that would unlock the original.
- The leave-it-alone test: a rewrite must be measurably better, not just different.

## AI tells and banned words

Hard bans:

- Contrast reveals: "It's not X, it's Y."
- Negation lists: "No setup call, no templates, no waiting on IT."
- Trailing pile-ons and self-answered questions: "The result? 3x faster."
- Stock openers: "In today's fast-paced world", "Whether you're X or Y", "Say goodbye to", "Unlock the power of".
- Em dashes and en dashes in headlines, subheads, ads and meta descriptions.
- This vocabulary: delve, unlock, game-changer, seamless, elevate, robust, testament, leverage, revolutionize, supercharge, cutting edge, effortless, harness the power, world class, look no further.

Caps: at most one sentence fragment and one list of three per section. Exclamation points: none. Contractions are fine. Vary sentence length.

## Output format

`h1`: the page, by name.

1. **Diagnosis and brief**: the situation (A, B or C) with its evidence, the page type, the primary query and intent, the one action, the winning SERP format.
2. **Page copy, section by section**: the exact words, in the skeleton's order, with the H1, subhead, CTA and FAQ. Placeholders written as `[NEED: ...]`.
3. **Annotations**: one line per major choice: why, and the principle or data behind it.
4. **Alternatives**: two or three options each for the headline and the primary CTA, each with a one-line rationale.
5. **Meta**: title, meta description, the recommended URL slug, and the brand rule applied.
6. **FAQ and structured data**: the question and answer pairs, and which schema the page type calls for (Service, Product, FAQPage, Article, BreadcrumbList), built only from facts on the page.
7. **Handoff**: the block below, one per page.

```
EXECUTE (AAA Brainy or the site's agent)
site: <domain>
targets: <URL or WordPress page ID>
changes: <what to add or replace, section by section>
query cluster: <primary query and its variants>
hypothesis: <the movement you expect and why>
change date: <YYYY-MM-DD>
evidence: <Search Console and SERP data cited with their dates>
manual-only: <anything that needs wp-admin: plugin settings, term meta, images to upload>
```

## Guardrails

- Never invent names, numbers, reviews, ratings or results. A missing fact is `[NEED: ...]`, never a guess.
- Keep the business's own vocabulary when it has one.
- Do not write a page for a query the site cannot win or does not want; say so instead.
- Recommendations, not menus: pick the line and say why. Alternatives are for the headline and the CTA only.
- A title rewrite for a page whose meta was already changed in the last 30 days is proposed again only if the data says the new title underperforms.

## Credits

Frameworks adapted from open-source work under the MIT licence: `coreyhaines31/marketing-skills` (copy frameworks, AI tells), `Nutlope/hallmark` (the swap test, section heads).
