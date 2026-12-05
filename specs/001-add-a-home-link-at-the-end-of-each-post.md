# 001 — Add a home link at the end of each post

## Type

site

## Allowed files

- `_layouts/post.html`
- `assets/css/site.css`

## Brief

Post pages send the reader back to the index only from the home link in the top bar. After a long post, that link is at the top of the page. Add one link after the article text. Its label is `home`. Its destination is the same URL as the top-bar home link. The top bar stays. The home page, the 404 page, and the text of every post stay as they are.

## Reader

A reader who has reached the end of a post and wants the blog index without scrolling back to the top bar. The same link is on a short post, at the end of that post's text.

## Point

Every post page ends the article with a home link to the blog index. The top bar, including its home link, stays.

## Outline

No article. This ticket adds no post.

In `_layouts/post.html`, after the closing tag of `<div class="post-content">` and before `</article>`, add one paragraph:

```html
<p class="post-home"><a href="{{ '/' | prepend: site.baseurl }}">home</a></p>
```

In `assets/css/site.css`:

- Add `.post-home` to the existing selector list that sets `font-family: var(--font-mono)` (the list that already includes `.topbar nav`).
- Add this rule after the `.post` rule:

```css
.post-home {
  margin: 1.5rem 0 0;
  font-size: 0.82rem;
  line-height: 1.4;
}
```

## Claims and sources

The issue states a navigation gap: the only way back to the index from a post is the top-bar home link. That is the brief, not a measured claim.

The top-bar home link is the anchor already in `_layouts/post.html`: `href="{{ '/' | prepend: site.baseurl }}"` with the text `home`. `_config.yml` sets `baseurl: "/blog"`. This ticket copies that href expression. It adds no citation, quote, or statistic.

## Voice

The page keeps the voice already in the files. This ticket adds no post.

## Acceptance criteria

1. `_layouts/post.html` contains, after the `</div>` that closes `class="post-content"` and before `</article>`, exactly this element: `<p class="post-home"><a href="{{ '/' | prepend: site.baseurl }}">home</a></p>`. The anchor's only text is `home`.
2. That paragraph is outside `<div class="post-content">`. The body is still only `{{ content }}` inside that div.
3. The `<header class="topbar">` in `_layouts/post.html` still contains this nav, with the same four hrefs and the same four labels, in this order: `home` to `{{ '/' | prepend: site.baseurl }}`, `GitHub` to `https://github.com/SlobodanBogdanovic`, `LinkedIn` to `https://www.linkedin.com/in/bogdanovics`, `feed` to `{{ '/feed.xml' | prepend: site.baseurl }}`.
4. `_layouts/post.html` contains no `style=` attribute and no `<style` tag.
5. `assets/css/site.css` includes `.post-home` in the selector list that sets `font-family: var(--font-mono)` together with `.topbar nav`.
6. `assets/css/site.css` has a `.post-home` rule whose declarations are `margin: 1.5rem 0 0`, `font-size: 0.82rem`, and `line-height: 1.4`. That rule sets no `color`.
7. `assets/css/site.css` still sets `a` to `color: var(--blue)`. `:root` still sets `--blue: #1c5fe6`. The `@media (prefers-color-scheme: dark)` block still sets `--blue: #89b4fa`.
8. A diff against the default branch for this ticket lists only `specs/001-add-a-home-link-at-the-end-of-each-post.md`, `_layouts/post.html`, and `assets/css/site.css`. It does not list `index.html`, `404.html`, `_includes/head.html`, `_config.yml`, `Gemfile`, or any file under `_posts/`.

## Out of scope

- `index.html`, `404.html`, and any file under `_posts/`.
- `_includes/head.html`, `_config.yml`, `Gemfile`, fonts, images, and the favicon.
- A second copy of the GitHub, LinkedIn, or feed links after the article.
- A prompt line, an arrow, or any label other than `home` on the new link.
- A new color, a new font file, or an inline style.
- A redirect, a permalink change, or a change to the top bar.

## Assumptions

- The link belongs in `_layouts/post.html` because that layout is what the post page shows around the body. `index.html` and `404.html` set `layout: none`, so they do not receive it. Each current post sets `layout: post` (`_posts/2026-04-11-testing-vs-qa.md`, `_posts/2026-10-01-my-book-reading-list.md`, `_posts/2026-11-28-api-mock-interceptor.md`), so one layout edit covers a long post and a short post.
- The visible label is the lowercase word `home`, the same word the top bar already uses. The issue wrote "home" in lowercase.
- "The same place" means the same `href` expression as the top-bar home link, `{{ '/' | prepend: site.baseurl }}`, not a hardcoded path.
- The issue gives no spacing or type. The new link uses the top bar's mono face and `0.82rem` size, with `line-height: 1.4` and `margin: 1.5rem 0 0`, so it sits on its own line after the article. Link color stays the existing `var(--blue)` in both themes. No new color is introduced.
- The link is the only content of `<p class="post-home">`.

## Review

1. **Low — still open.** Criterion 8 is a `git diff` against the default branch. Opening `_layouts/post.html` or `assets/css/site.css` does not show it. Criteria 1–7 already name the markup and the CSS values. The files criterion 8 keeps out of the diff are already under **Out of scope**, and the test's scope check compares `git diff --name-only` to **Allowed files**.

Suggested rewrite: delete criterion 8.

Verdict: **APPROVE**

Biggest risk: `.post-home` is `font-size: 0.82rem` in the mono face, the same size as the top bar, under an 18px body. On a long post that small underlined `home` can sit unnoticed after the last paragraph. The issue set no size; the spec records this size as an assumption, and the implementer will follow it.

## Test

Round 1

Verdict: **PASS**

**Scope.** pass. `git status --porcelain` lists only the spec and the two allowed files:

```
 M _layouts/post.html
 M assets/css/site.css
?? specs/001-add-a-home-link-at-the-end-of-each-post.md
```

`git diff --name-only main` lists `_layouts/post.html` and `assets/css/site.css`. No `_site/`, `.jekyll-cache/`, `.jekyll-metadata`, `vendor/`, or `Gemfile`.

**Acceptance criteria.** pass.

1. pass. `_layouts/post.html` has, after the `post-content` close and before `</article>`: `<p class="post-home"><a href="{{ '/' | prepend: site.baseurl }}">home</a></p>`. The anchor text is `home`.
2. pass. That paragraph is outside the div. The div body is `{{ content }}`:

```
    <div class="post-content">
      {{ content }}
    </div>
    <p class="post-home"><a href="{{ '/' | prepend: site.baseurl }}">home</a></p>
  </article>
```

3. pass. The top bar nav is unchanged, in this order:

```
      <a href="{{ '/' | prepend: site.baseurl }}">home</a>
      <a href="https://github.com/SlobodanBogdanovic">GitHub</a>
      <a href="https://www.linkedin.com/in/bogdanovics">LinkedIn</a>
      <a href="{{ '/feed.xml' | prepend: site.baseurl }}">feed</a>
```

4. pass. Search of `_layouts/post.html` for `style=` and `<style` printed `no style attr or style tag`.
5. pass. `.post-home` is in the same selector list as `.topbar nav`, and that list sets `font-family: var(--font-mono)`:

```
.prompt,
.topbar,
.topbar nav,
.post-home,
```

6. pass. The rule after `.post` is only these three declarations and sets no `color`:

```
.post-home {
  margin: 1.5rem 0 0;
  font-size: 0.82rem;
  line-height: 1.4;
}
```

7. pass. `a { color: var(--blue); }`. `:root` sets `--blue: #1c5fe6`. The dark block sets `--blue: #89b4fa`.
8. pass. The status and `git diff --name-only main` output under **Scope** names only `specs/001-add-a-home-link-at-the-end-of-each-post.md`, `_layouts/post.html`, and `assets/css/site.css`. It does not name `index.html`, `404.html`, `_includes/head.html`, `_config.yml`, `Gemfile`, or any file under `_posts/`.

**Post.** pass. **Allowed files** has no `_posts/` path, and the spec deletes no post. The three posts that remain match filename day to `date`: `date: 2026-04-11` in `_posts/2026-04-11-testing-vs-qa.md`, `date: 2026-10-01` in `_posts/2026-10-01-my-book-reading-list.md`, and `date: 2026-11-28` in `_posts/2026-11-28-api-mock-interceptor.md`. Each still has `layout: post`, a title, non-empty categories and tags, and a one-sentence excerpt.

**Existing posts.** pass. `git diff --name-only main -- _posts/` printed no paths. `ls _posts/` still lists the same three files.

**Site files.** pass. `_layouts/post.html` and `assets/css/site.css` are on the site-conventions list and under **Allowed files**. The layout adds no `style=` attribute and no `<style` tag. `git diff --numstat main` is `1	0	_layouts/post.html` and `7	0	assets/css/site.css`: text only, no font, image, or other binary. The CSS diff adds `.post-home` and does not change a color. Both themes still define `--blue`, quoted under criterion 7.

**Build.** pass. Jekyll 3.9.0 from the existing Gemfile wrote the site to `/tmp/blog-dest-dxtu` with `JEKYLL_CACHE_DIR` outside the repo. The log says `Destination: /tmp/blog-dest-dxtu` and `done in 2.166 seconds.` Exit code was `BUILD_EXIT=0`. Ruby 3.2.3 cannot run liquid 4.0.3 as-is (`undefined method 'tainted?'` in `/_layouts/post.html`). The same error happens with the layout from `main`. The successful build used a preload outside the repo that defines `tainted?` as false. No site file was edited for that. Built post pages include the title and the link, and they load the stylesheet under `/blog`. From `/tmp/blog-dest-dxtu/2026/04/11/testing-vs-qa/index.html`:

```
<title>Testing vs. QA: Feedback vs. Process — Slobodan Bogdanović — Quality &amp; Delivery Lead</title>
<link rel="stylesheet" href="/blog/assets/css/site.css" />
    <p class="post-home"><a href="/blog/">home</a></p>
```

`/tmp/blog-dest-dxtu/2026/10/01/my-book-reading-list/index.html` has `<title>My Book Reading List — Slobodan Bogdanović — Quality &amp; Delivery Lead</title>` and `<p class="post-home"><a href="/blog/">home</a></p>`. `/tmp/blog-dest-dxtu/2026/11/28/api-mock-interceptor/index.html` has `<title>API Response Simulator — Slobodan Bogdanović — Quality &amp; Delivery Lead</title>` and the same home paragraph after `</div>`. The home page and `404.html` link `/blog/assets/css/site.css` and contain no `post-home`. Built `assets/css/site.css` has the `.post-home` rule quoted under criterion 6. The temp destination and cache were deleted after inspection. `git status` then showed no `_site/`, `.jekyll-cache/`, `.jekyll-metadata`, or `vendor/`.

**Links.** pass. The HTTP URLs in the changed files are the top-bar GitHub and LinkedIn links. `curl` reported `github_http=200` for `https://github.com/SlobodanBogdanovic` and `linkedin_http=999` for `https://www.linkedin.com/in/bogdanovics`. 999 is not a clear HTTP 404. The new href is `{{ '/' | prepend: site.baseurl }}`, which the build renders as `/blog/`.

**Browser.** pass. Headless Chrome opened the built pages through a local static server, not the live site. Built page `/tmp/blog-dest-dxtu/2026/04/11/testing-vs-qa/index.html` showed the title `Testing vs. QA: Feedback vs. Process — Slobodan Bogdanović — Quality & Delivery Lead` and the article tail was `Getting Familiar with QA home`. The link text was `home`, the href was `/blog/`, and it was the element immediately after `.post-content`. Light scheme color was `rgb(28, 95, 230)`. Dark scheme color was `rgb(137, 180, 250)`. Computed style was JetBrains Mono, `font-size: 13.12px` (0.82rem on a 16px root), `line-height: 18.368px`, `margin: 24px 0px 0px`. The long post `/tmp/blog-dest-dxtu/2026/11/28/api-mock-interceptor/index.html` had the title `API Response Simulator — Slobodan Bogdanović — Quality & Delivery Lead` and the tail `Existing rules are not modified or removed. home`, with the same colors in both schemes. The home page title was `Slobodan Bogdanović — Quality & Delivery Lead` and `postHomeCount` was `0`.

**Not verified**

- `https://slobodanbogdanovic.github.io/blog` was not opened. This change is not on that URL.
- `jekyll serve` was not run.
- `bundle exec jekyll build --disable-disk-cache` did not build. Jekyll 3.9.0 printed `invalid option: --disable-disk-cache`. The build above used `--destination` and `JEKYLL_CACHE_DIR` outside the repo, without that flag.

Biggest risk: `.post-home` is `font-size: 0.82rem` in JetBrains Mono. In Chrome that computed to 13.12px, under body text at 18px. On the long API Response Simulator page the underlined `home` sits on its own line after the last paragraph and is easy to miss. The spec required this size.
