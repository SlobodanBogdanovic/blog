---
name: site-conventions
description: "What this Jekyll site is made of, where a design change goes, and which role may edit which file. Use when writing a site spec or editing index.html, the post layout, the head include, site.css, or _config.yml."
disable-model-invocation: true
---

# Site conventions

Read this before changing the site. `AGENTS.md` wins on conflict. For a post, `blog-conventions` still wins on voice and front matter.

## What the pages are

The site is written for business and management readers. The design is called "Insights": a navy band at the top, a white page (a deep navy page in dark mode), Inter type, and one teal accent. There is no terminal look: no shell prompts, no blinking cursor, no `#` before headings, and no monospace outside code.

`index.html` is the home page. It sets `layout: none` and does not use a theme layout. The navy band holds the site header, the role ("Quality & Delivery Lead"), the tagline, and buttons to LinkedIn and the RSS feed. Below the band, the latest post is a card with its category, reading time, title, excerpt, date, and its section list. The other posts follow in a grid of cards, with a static list of topics from `site.categories`. Everything comes from `site.posts`.

`_layouts/post.html` is the post page. A post sets `layout: post`. The navy band holds the site header, a breadcrumb (Articles › category), the title, the post's `excerpt` directly under the title, then the author, the date, and the reading time. The body sits beside an "In this article" list of the post's `##` headings and the tags. It ends with an author card and a link back to all articles.

`404.html` is the not-found page. It sets `layout: none` and shows the same header, "Page not found", and a link home.

Every post has an `excerpt`: one sentence, written from the post's text, that explains the post or gives it context. The home page and the post page show it under the title, and `head.html` uses it as the page description.

`_includes/head.html` is the `<head>` of every page: the page title, the description and social meta tags, the favicon (`assets/favicon.png`), the feed link, and the stylesheet link.

`_includes/site-header.html` and `_includes/site-footer.html` are the shared header and footer. `_includes/reading-time.html` computes the reading time from the word count (200 words a minute, rounded up). `_includes/section-list.html` lists a post's `##` headings from its rendered HTML.

`assets/css/site.css` holds all the CSS for every page. No page has inline styles. It defines the light and dark colors as custom properties, switched with `prefers-color-scheme`, and its header comment records the contrast checks. The type is Inter (400 and 600 only) for text and JetBrains Mono for code. Both are self-hosted in `assets/fonts/` and loaded by `@font-face` rules in `site.css`.

`_config.yml` sets `remote_theme` to Minimal Mistakes and a default `layout: single` for posts. The home page and the post layout above do not use that theme. Do not switch the site onto Minimal Mistakes unless the issue asked for it. Do not "fix" the split.

`url` is `https://slobodanbogdanovic.github.io` and `baseurl` is `/blog`.

## Where a change goes

An issue describes what should look or read differently. It does not have to name a file. Map the request to files like this:

- Colors, type, sizes, spacing, borders, the dark or light theme, the look of the post list or the post body: `assets/css/site.css`.
- The page title, the description, or a social meta tag: `_includes/head.html`.
- What the home page shows, its sections, its wording, its links: `index.html`.
- What the post page shows around the body: `_layouts/post.html`.
- What the not-found page shows: `404.html`.
- Site title, description, permalinks, or plugins: `_config.yml`.

A change that needs new markup and new styles lists both files.

## Who may edit what

`role-write` may add the one new post listed under **Allowed files**, and may edit or delete the one existing post that list names.

`role-frontend` may edit a file only when the spec's **Allowed files** names it. A site ticket may list these files when the map above sends the requested change there, whether or not the issue names the path:

- `index.html`
- `404.html`
- `_layouts/*.html`
- `_includes/*.html`
- `assets/css/site.css`
- `_config.yml`

A new file is allowed only under `_layouts/`, `_includes/`, or `assets/css/`, and only when **Allowed files** lists it. Any other path needs the issue to name it.

Neither role edits `Gemfile`, an image, the favicon, a font file, any other binary file, a secret, or a post the spec does not list. Neither role adds a font, an image, or any other binary file. This pipeline has no implementation route for those files.

`role-spec` and `role-review` do not edit these files. `role-test` does not edit them to make a check pass.

## When editing

Read `_includes/head.html`, `assets/css/site.css`, and each page the spec lists before changing any of them. Match the Insights look, the type, the measure, and the quiet page that are already there, unless the issue asks for a different look. Do not bring back the terminal look. Put styles in `assets/css/site.css`, not inline in a page. A color change keeps both the dark and the light theme and keeps text contrast at WCAG AA 4.5:1 or better. Keep the post list driven by `site.posts`. Do not add a second copy of a post title by hand.

No new gems. No new fonts. No secrets. A post may include a photograph the author placed in `assets/images/`. A ticket does not add one unless the issue names that file.
