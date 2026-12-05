# 003 — Localize the blog

## Type

both

## Allowed files

- `_config.yml`, `index.html`, `404.html`, `assets/css/site.css`
- `_data/i18n.yml`
- `_includes/head.html`, `_includes/site-header.html`, `_includes/site-footer.html`, `_includes/language-switcher.html`, `_includes/locale-links.html`, `_includes/localized-date.html`, `_includes/not-found.html`
- `_layouts/home.html`, `_layouts/post.html`
- `sr/index.html`, `de/index.html`, `zh-hans/index.html`
- `_translations/sr/2026-04-11-testing-vs-qa.md`, `_translations/sr/2026-10-01-my-book-reading-list.md`, `_translations/sr/2026-11-28-api-mock-interceptor.md`, `_translations/sr/2026-12-05-automated-testing-the-tool-is-not-the.md`
- `_translations/de/2026-04-11-testing-vs-qa.md`, `_translations/de/2026-10-01-my-book-reading-list.md`, `_translations/de/2026-11-28-api-mock-interceptor.md`, `_translations/de/2026-12-05-automated-testing-the-tool-is-not-the.md`
- `_translations/zh-hans/2026-04-11-testing-vs-qa.md`, `_translations/zh-hans/2026-10-01-my-book-reading-list.md`, `_translations/zh-hans/2026-11-28-api-mock-interceptor.md`, `_translations/zh-hans/2026-12-05-automated-testing-the-tool-is-not-the.md`

## Brief

Keep English at the current URLs and offer Serbian Cyrillic, German, and Simplified Chinese versions of the homepage, articles, and site interface.

## Reader

Readers of the blog who prefer to read in one of the three additional languages.

## Point

Readers choose their language and can switch to another version of the article they are reading without losing their place in the site.

## Outline

Use the existing Insights layouts and styling, shared Liquid templates, locale data, and an output Jekyll collection. English keeps using `site.posts`. The language prefixes are `/sr/`, `/de/`, and `/zh-hans/`; article URLs add the prefix to the English URL. Each translation records the `source_url` without the `/blog` baseurl and declares its language (`sr-Cyrl`, `de`, or `zh-Hans`).

## Claims and sources

The four Markdown files in `_posts` are the sources. Preserve their facts, publication dates, linked references, images, actual product UI labels, and code. Translate the prose, title, excerpt, taxonomy, and image descriptions.

## Voice

Keep the author's perspective and direct, technical style. Use natural local phrasing without rewriting the substance.

## Acceptance criteria

1. `/blog/` and the four current English article URLs still resolve, and `_posts` is unchanged. No feed is added back.
2. The three localized homepages show the correct four articles in descending date order. All 12 translated articles retain the originals' structure, dates, links, screenshots, and literal examples.
3. Every homepage and translated article has localized site copy, locale metadata, a self-canonical URL, and language alternates. Visible language links work with the keyboard, target the corresponding page or article, and indicate the current language.
4. The not-found page defaults to English; the missing path's supported language prefix selects the localized error without a redirect. Language selection does not require JavaScript on homepages or articles.
5. Use the existing Jekyll dependencies and fonts; retain the current responsive Insights design.

## Out of scope

Changing the English source files, adding feeds or fonts, browser-language redirects, publishing, and merging.

## Assumptions

The checkout was updated after the original plan was drafted. Use the new Insights design on `main` and preserve its removal of the feed. A future English-only article remains available in English without advertising missing translations.

## Review

The plan was confirmed in chat. The four English articles and their current routes are the baseline.

## Test

Verdict: **PASS**

1. **English regression:** `git diff --exit-code origin/main -- _posts Gemfile assets/fonts` was clean. The baseline and localized builds had the same four English article paths and rendered article bodies, the same English homepage content, and no `feed.xml`.
2. **Content:** The four homepages each listed the correct four articles in descending date order. All 12 translated documents matched their English source dates and retained the rendered section, list, table, link, screenshot, and code structure. Image descriptions were translated.
3. **Routes and navigation:** A Ruby 3.1.7 / Jekyll 3.9.0 production build with `--safe` generated 20 indexable pages. Browser assertions checked each page's language, self-canonical, five language alternates (including `x-default`), switcher targets and current state, internal links, and heading anchors. The sitemap listed all 20 URLs. On a translated article, the build emitted `<html lang="zh-Hans">` and an English alternate to the original `/blog/2026/12/05/automated-testing-the-tool-is-not-the/`.
4. **404:** Chromium loaded the built `404.html` as a local simulated 404 response at English, Serbian, German, and Chinese missing paths and an unknown prefix. The browser stayed on the missing address, displayed the matching locale and linked to its homepage. With JavaScript disabled it showed the English fallback.
5. **Appearance:** Chromium checked all 20 pages at 320px/light and 1280px/dark after styles and fonts loaded. No page-level overflow was detected. Keyboard focus was visible and switched to the same article with JavaScript off. Serbian and Chinese headings rendered using local system fonts. The built CSS wraps the selector links with `.lang-switch ul { display: flex; flex-wrap: wrap; }`.
6. **External links:** Eleven inherited external links or images returned HTTP 200. No source URLs changed.

Not verified: the LinkedIn profile returned HTTP 999 to the automated check; native-speaker review and deployment/404 handling on the live site were not performed.
