---
name: landing-page-design
description: "Design a new landing page, or redesign an existing one, for a WordPress site: the architecture, the words, the look matched to the site's own brand, the design tokens, and build notes for block themes, classic themes and Elementor, so the page looks designed rather than generated."
---

# OpenSEO Landing Page Design

## Goal

One page that wins one intent: one offer, one audience, one primary action. Designed to belong to the site it lives on, written in the visitor's language, and buildable on the WordPress stack the site already runs.

## Required inputs

- `projectId`
- The page URL to redesign, or the offer and the query cluster the new page should own
- The one action a visitor should take

Ask the rest in one batch and continue without waiting when nobody answers: the exact offer, what counts as a conversion, who it is for, the top three reasons visitors do not convert today, where the traffic comes from (search, ads, email), what visitors already know, the proof the business can show, the guarantee terms, and a writing sample or three words for the voice. State each assumption in one line.

If `projectId` is missing, use `list_projects` first.

## Project context

1. Call `get_project_context` first: the business, the goal, the competitors and the key pages.
2. This skill needs `business_overview` and `current_goal`. If either is empty, ask one short question or infer from the site and confirm, then write it back with `update_project_context`.
3. On finish, write back the new page via `addKeyPages` and a research log entry: `{ appendResearchLog: { summary: "Landing page design for <offer/query>. Verdict: <the layout and the direction chosen>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "landing-page-design"`. If that skill is not available, give the design in chat in the output format below.

## OpenSEO MCP tools

- `get_search_console_performance`: the queries the site already earns impressions for near the offer. They are the page's real demand and the words for the hero.
- `get_keyword_metrics`: intent and volume for the query cluster, to choose the page type and whether the page should be indexed.
- `get_serp_results` and `web_search`: the top five results for the primary query. Their format is the spec: a comparison page when they compare, a service page when they sell, a tool when the query wants a tool.
- `get_website_traffic` and `get_ranked_keywords`: the site's footprint, when the page is new and the brief is thin.
- `read the site yourself`: fetch the homepage and the page (or its nearest sibling), and the stylesheet the page loads. In the app, use `read_pages`.
- `get_autopilot_state`: what the site runs (WordPress, the SEO plugin, the page builder). If the site is not connected, read the HTML: `wp-block` classes mean Gutenberg, `elementor` classes mean Elementor, `bricks` means Bricks.

## Workflow

1. **Facts before design.** Verify every claim, price, number and name the page will make against a primary source or the project context. Any factual claim about a specific product, person or event is checked on the web before it is written; nothing is asserted from memory. A missing fact is a slot, `[NEED: ...]`, never an invented value.
2. **Ground the page in demand.** Pull the Search Console queries near the offer, then the primary query's SERP. Classify the intent and choose the layout from the table below. Decide index or noindex: ad-only campaign pages and time-bound offers are not indexed; evergreen offers where search intent matches the promise are indexed, with a title, a meta description, internal links from the homepage and the feature pages, and a plain question-and-answer FAQ.
3. **Check the offer.** In one or two lines: is the thing being sold clear, proven and easy to say yes to? If the offer is weak, say so before designing. Better design on a weak offer moves little.
4. **Learn the brand from the site, not from memory.** Follow the brand protocol below. Write a short brand spec: the colours as read from the stylesheet, the typefaces as loaded, the logo file, the real photographs, the tone of the existing copy.
5. **Architecture.** Build the section list from the page's job, in the order below. Each section is one idea and its heading says what the visitor will see or get, never a category label such as "Features" or "Why us".
6. **The words.** Use the `copywriting` skill for the section copy, the headline and CTA alternatives, the FAQ and the meta. The hero's headline is ten words or fewer, the subhead says what it is, for whom and the one difference in twelve words or fewer, the CTA is a verb plus what they get.
7. **The look.** Pick one direction from the menu below, name it, and commit. Derive the design tokens from the brand spec, not from a default palette.
8. **Build notes** for the stack the site runs, from the section below.
9. **Images.** List every image the page needs with a one-sentence brief and its alt text. Use the business's own photographs first, real screenshots of the product second, library photographs only when nothing real exists and credited in the page, generated stills only when the user asks for them. A photograph never stands in for a fact. Set alt text on upload.
10. **Pre-ship critique.** Score the plan from 1 to 5 on philosophy (does it fit the brand), hierarchy (is the first screen's order right), execution (is every section finished), specificity (could a competitor's name go on this page), restraint (is anything there for show) and variety (does it look like every other page on the site). Anything under 3 is revised before the design is delivered. Then run the ship checklist.

## Architecture

The fold, at 1280 by 800 without scrolling: the headline (outcome plus audience), the subhead (how, and one specific detail), the primary CTA, one proof signal (a logo strip, a number or a short testimonial), and the thing itself (the product, the place, the result). About 80 words on that screen.

The skeleton, in the order real pages use it. Keep what the job needs and drop the rest with a reason:

1. Hero, as above
2. Proof bar: recognisable names beat many names
3. The problem, stated in the visitor's own words
4. Benefits, three to five, each an outcome
5. How it works, three steps, each an action and its result
6. Proof: a testimonial with a name and a result, or a case with numbers
7. Who it is for, and who it is not for
8. The comparison, when the search intent includes "best", "vs" or "alternatives"
9. FAQ, six to twelve questions in the words of the People Also Ask boxes
10. Risk reversal: the trial, the guarantee, cancel any time
11. The same CTA as the top

Choose the layout by intent and say why:

| Layout | When | Shape |
| --- | --- | --- |
| A. Classic hero plus sections | A service, a product, a booking | The skeleton above |
| B. Long-form story | A high-consideration offer, a founder-led brand | Fewer sections, longer, the proof inside the story |
| C. Minimal conversion page | Ads, a lead magnet, a waitlist | Hero, three points, the form. No navigation |
| D. Comparison page | "X vs Y", "best for", "alternatives" | Head-to-head table first, then the skeleton |

How pages end, by job: a page that asks for a booking or a purchase ends on that action again, in a short band, then the practical details (hours, address, delivery terms), then more of the catalogue. A newsletter box belongs in the footer, not as the last word.

Sections have mass: a visual 360px tall or more, a set of three or four items across, or a statement in large type. A heading and a paragraph is a heading block, not a section. Never more than two neighbouring sections with the same skeleton.

## Brand protocol: assets over specs

1. Ask for the brand's assets in priority order: logo, product or place photographs, screenshots of the real thing, colours, fonts, guidelines. If the site is reachable, take them from the site.
2. Read the live page's stylesheet. Take colours from the custom properties on `:root` and from the computed colour of the body text and links; take the typefaces from the font families actually loaded. Names as the themes emit them today: Astra `--ast-global-color-0` to `-8` with the role aliases `--ast-global-color-primary`, `-secondary`, `-subtle-background`, `-alternate-background`, and `--ast-border-color`; Kadence `--global-palette1` to `9` (1 is the accent, 3 the headings, 5 the body text, 7 to 9 the backgrounds) with `--global-heading-font-family`, `--global-body-font-family` and `--global-content-width`; GeneratePress `--contrast` (text), `--base` (background), `--accent`, `--contrast-2`, `--base-2`, `--base-3`; Blocksy `--theme-palette-color-1` to `8` with `--theme-text-color` and `--theme-button-background-initial-color`; Neve `--nv-primary-accent`, `--nv-secondary-accent`, `--nv-site-bg`, `--nv-light-bg`, `--nv-dark-bg`, `--nv-text-color`, `--nv-text-dark-bg`, `--borderradius`; block themes such as Twenty Twenty-Five and Storefront `--wp--preset--color-*` and `--wp--preset--font-family-*`; pages built with Elementor, including Hello Elementor, `--e-global-color-primary`, `-secondary`, `-text`, `-accent` and `--e-global-typography-primary-font-family`. Verify the names in the stylesheet; themes change them between versions.
3. Never guess a brand colour from memory. Never substitute a CSS silhouette or a drawn illustration for a real product photograph.
4. Write the brand spec down before designing: colours with their role, typefaces with their role, the logo file, the photographs to use, the voice in three words.
5. Use the real assets, and only good ones: pick the two best out of what exists rather than filling the page with the mediocre.

## Design tokens

Derive these from the brand spec and state them in the design. Every colour and font on the page goes through one of them.

- **Type**: one typeface family for the page unless the brand has a display face; no italics; weights up to 700. A closed scale: 12, 14, 16, 18, 20, 24, 30, 36, 48, 60 (hero 60 at desktop, 36 on a phone). Named styles only: hero, section head, item title, lead, body, label, button. Body 16px with a line height of 1.4 to 1.6 and 60 to 75 characters per line.
- **Spacing**: a closed scale: 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96. Section gaps of 96 on a phone and 144 on desktop.
- **Radius and borders**: one radius for cards and buttons, in the brand's manner (square, soft or round). A nested element's radius is its parent's radius minus the gap between them. Borders go all the way around a card or not at all. No shadows on a brand that uses none.
- **Colour**: a background, a surface, a text colour, a muted text, a border, one accent and the accent's contrast colour. One accent covers under a fifth of any screen. Body text meets 4.5:1 against its background and large text 3:1.
- **Motion**: none unless the brand uses it or the user asks. When used, only `transform` and `opacity`, one curve `cubic-bezier(0.22, 1, 0.36, 1)`, durations of 120, 220 and 420 ms, each animation with a `prefers-reduced-motion` fallback, and content visible with scripting off.

## Look: pick one direction

Name the direction in one line and commit to it. Menus make better pages than bans, so choose from these and adjust to the brand:

- Quiet editorial: generous space, serif or humanist headings, rules instead of cards, few colours.
- Warm and plain: a warm ground, one accent, rounded but not bubbly, photographs of real people and places.
- Bold and flat: large type, hard edges, two colours, the product as the image.
- Technical and precise: tabular figures, tables, measured grids, a cool ground, one signal colour.
- Local and trusted: the place photographed as it is, hours and map, reviews with names, plain language.

Defaults to avoid unless the brand itself uses them (the brand is the only reason to break one):

- Gradients, glow, glass panels, purple-to-blue anything, a dark "cyber" ground.
- Inter, Roboto or Arial as the display face when the brand has its own.
- Emoji as icons, drawn people or scenes in the place of photographs.
- The template page: hero, three feature cards, a testimonial band, a CTA, done.
- A small tracked capital label above every heading as the only way to open a section. Openings that work: nothing, the heading alone, a change of background, a rule that separates, a large number, a photograph.
- Animated reveals on every section. A page can be still.

## Build notes for the WordPress stack

General, for every stack:

- Create the page as a draft through the REST API and verify it by reading it back before publishing. Send raw content, never the rendered HTML of an existing page.
- Images are uploaded to the media library first, with their alt text set; the featured image is attached by media ID.
- Never edit a parent theme or a plugin's CSS. Design changes live in a child theme, the Customizer's additional CSS, or the page itself.
- After a write, purge the page cache and any builder's CSS cache, then fetch the page as a visitor to confirm.
- Builders store their output in post meta, not in the post content. On a site built with Elementor or Divi, a landing page written as block markup is created with the builder's canvas template switched off, or rebuilt inside the builder from this spec; editing the post content does not change a builder-built page.
- The SEO plugin's title and description are written through it, not through the theme; the page's own title tag follows the rules in `copywriting`.

Block themes (Gutenberg, Twenty Twenty-Five, Create Block Theme, many newer themes):

- Compose the page from core blocks: group for sections, cover or image for the hero, columns, heading, paragraph, buttons, gallery, quote for testimonials, details for the FAQ, table for comparisons. One block pattern per section keeps sections reorderable.
- Colours are set per block through the block's colour settings, taken from the theme palette where a match exists and from a custom value where it does not. Fonts and sizes come from the theme's named styles when the palette matches the tokens; otherwise a custom size is set on the block.
- Site-wide tokens (the palette, the type scale, the spacing scale, the content width of about 680 for text and 1200 to 1312 for the page) belong in the theme's `theme.json` and are a theme change, not a page change: say so in the handoff under manual-only.
- Respect fluid type: do not hard-code pixel sizes where the theme scales text with the viewport.

Classic themes (Astra, Kadence, GeneratePress, Neve, OceanWP, Blocksy and most older themes):

- The theme's CSS applies to the page's markup. Write semantic HTML: `section`, `heading`, `paragraph`, lists, a single `table` for comparisons. Use the theme's own classes for buttons and containers where they exist so buttons look like the site's buttons.
- The tokens map to the theme's custom properties (see the brand protocol) and are used as they are; a token the theme lacks is a custom property set on the page's wrapper.
- Page-specific CSS goes in the Customizer's additional CSS or the child theme, never in the page body where optimisers may move it. Keep it small and scoped to the page's wrapper class.

Elementor sites:

- Map the tokens to Elementor's global colours and global fonts one to one, by role, and build sections from those globals. Local overrides drift; a page built on globals follows a later rebrand.
- Build each section as a saved section or template so the client can reuse it. After changes, regenerate Elementor's CSS files.
- Avoid Elementor's default per-widget motion and its full-page canvas unless the page is a standalone campaign page.

## Page-type notes

- Collection or category pages are designed as a grid: each card carries its photograph, a title large enough to read in the grid, the price in text and one line of the fact buyers filter on. Equal heights, aligned tops, the whole card clickable. The long category copy goes below the grid.
- Product pages are built around the offer: the photograph, the options, the price, the action and one line of terms, all together at the top.
- Blog posts are long documents: a 60 to 75 character measure, at most three heading levels, one idea per section, photographs with descriptive alt text.
- The homepage routes: the broadest promise in the hero, then a path per audience, then proof.

## Ship checklist

Run every line and report the result:

- At 390px wide: no horizontal scroll, the primary action visible in the first screen, tap targets 44px or larger.
- At 1280 by 800: headline, subhead and primary action visible without scrolling.
- Every interactive element has a visible focus state. Every animation has a reduced-motion fallback.
- No dead links. A button that goes nowhere is linked or visibly disabled. No form that prints success without a request behind it.
- No invented metric, testimonial, logo or case count anywhere on the page.
- Title, meta description, canonical and social preview tags present, with a preview image that loads. Structured data valid and matching the rendered page.
- Every image has alt text that says what it shows. Body contrast 4.5:1 or better.
- Headings tell the story on their own: read only the headings and the hero; if they explain the page, the rest is the right length.
- The cache is purged and the page was fetched again as a visitor.

## Output format

`h1`: the page, by name.

1. **Brief**: the offer, the audience, the one action, the query cluster and intent, the traffic source, the index decision, and each assumption made.
2. **Page architecture**: the sections in order, each with its job and its heading.
3. **Copy**: the section copy, headline and CTA alternatives, FAQ, title and meta, in the `copywriting` format.
4. **Look**: the direction in one line, the brand spec as read from the site, the design tokens, and the hero composition.
5. **Build notes**: for the detected stack, what is built into the page and what is a theme or manual change.
6. **Images**: each image, its brief, its source (own, screenshot, library, generated on request) and its alt text.
7. **Checklist**: the ship checklist with each result.
8. **Handoff**: the block from `copywriting`, with the build notes under `changes` and theme work under `manual-only`.

## Guardrails

- Never invent facts, prices, reviews, ratings or results. Slots are `[NEED: ...]`, two per page at most, each named in the handoff.
- Design from the site's own brand assets. When the brand cannot be read, ask before choosing a look.
- One primary action per page. Competing actions above the fold are a defect.
- Accessibility is not a style choice: focus states, contrast, reduced motion and keyboard use are not traded for a look.
- Do not install plugins or change theme files from this skill. Those are listed as manual-only.
- When asked to fix or build directly, give the plan and the build notes first; the change is applied through AAA Brainy under the project's approval level or by the site's agent from the handoff.

## Credits

Frameworks adapted from open-source work under the MIT licence: `elayadesign/ai-design-skills` (landing page structure and tokens), `Nutlope/hallmark` (tiers, job-based anatomy, craft rules), `ibelick/ui-skills` (baseline UI rules, design-token evidence), `alchaincyf/huashu-design` (brand asset protocol, menus over bans). Typographic rules follow Matthew Butterick's Practical Typography.
