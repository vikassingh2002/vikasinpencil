# Publishing the Monday edition

The current issue is dated **30 November 2026**, with a news window of **23–30 November** and a knowledge cutoff of **30 November**. It and the 23 November issue (window 16–23 November) were assembled retrospectively on 3 December. The next issue date is 7 December. Publication is manual: dates do not automatically create or publish content.

The 30 November issue has seven articles: a lead Briefing (Anthropic’s training delay and legislative proposals), a science Explainer (the claimed VP ≠ VNP proof), four short analyses and a Leader, with seven digest updates. The 23 November issue has a lead Briefing (Nvidia’s 12 days), a markets Briefing (Anthropic’s listing), a technology Explainer (GPT-6.2 Astra’s self-improvement rating), two short analyses and a Leader, with seven digest updates. Article images and covers for both are original illustrations drawn in code, because the photo archives used for earlier issues were not reachable when they were assembled; licensed photographs can replace any of them by changing the article's entry in `agentic-art.js` (one distinct file per article still applies). The blank image for the 16 November Leader was redrawn at the same time. Both issues passed `node tools/validate-editions.cjs` before publishing.

`content/ai-articles.js` contains the edition catalogue, articles and separate news briefs. `assets/js/agentic-art.js` maps each article to one distinct local source image. Each article uses its own image consistently on cards and in the reader. A cover has its own asset and is not borrowed from an article.

## Add an issue

1. Add the new sourced articles, each with a new ID, `editionId`, date, event date, body, and source URLs with publication dates. Use a deliberate mix of current news and substantial conceptual explainers. Older source material is welcome when available by the issue cutoff; an article does not need a new event in the news week. Verify developments and claims against material available by the issue cutoff. Attribute company claims and research findings. Do not silently backdate later information.
2. Add a different image for each new article under `assets/img/editorial/` and a mapping in `agentic-art.js`. Renaming or cropping an existing source image does not satisfy the one-image-per-article rule. Record credits and illustrative context in `credits.md`.
3. Add a separate cover asset. Add an entry to `editions` with a Monday `date`, a coverage window, `articleIds`, `leadId`, cover path, title, subtitle, actual `assembledAt` date and colophon note. Retain every previously published entry and article.
4. Choose six or seven separate short `briefs` for the issue. These are factual news paragraphs, not article standfirsts. Each points to its analysis and a dated source in the news window. Put their IDs in `briefIds`, and select six `chunkIds` for the separate short-read panels. The digest is one vertical page; seven working navigation dots link it and its six short reads.
5. Change `currentEdition` to the new issue ID and `reviewed` to its cutoff date. Run `node tools/validate-editions.cjs`.
6. Review home, the article reader, AI in Brief, Weekly and Browse editions at phone and laptop widths before committing and pushing to GitHub Pages.

Stable routes:

- `curiosity.html#weekly/2026-11-30` — fixed issue
- `curiosity.html#weekly/2026-11-30/science` — issue section
- `curiosity.html#brief/2026-11-30` — issue news digest
- `curiosity.html#editions` — published edition archive
- `curiosity.html#a/pacing-20261130` — individual article

The earlier undated/evergreen draft collection is preserved in `content/archive/ai-background-2026-10-29.js`. It is not loaded as the October 26 issue. Browser and cloud reading data are retained.

Editorial mix: the current edition contains four long reads of five to seven minutes (two Briefings, an Explainer and the Leader) and four shorter news analyses; the 26 October issue had eight briefings/explainers and four analyses. Reading time is calculated from the actual body at 200 words per minute. Do not lengthen read-time labels without adding substantive content.

Back issues dated 28 September, 5 October, 12 October and 19 October 2026 were assembled retrospectively on 29 October, each with its own news window, digest, short reads and public-domain cover painting. Their article photographs come from Wikimedia Commons; credits are in `assets/img/editorial/credits.md`. There is no Node on the author's laptop, so the same checks as `tools/validate-editions.cjs` were run with a Python port before publishing.

## Charts, maps and calculators

An article body can include `{"chart": "id"}` between paragraphs. Each id is defined in `assets/js/agentic-charts.js` (`D['id'] = {...}`) with a title, subtitle, source line and either HTML (bars, dumbbells, timelines, tables, tile maps, numbers), an SVG drawing (columns, lines, slopes, maps, diagrams; redrawn at the width shown) or a calculator. Every figure must come from the article's sources; illustrative arithmetic is labelled. Readers can tap or hover any mark for its value. `tools/validate-editions.cjs` rejects unknown chart ids.
