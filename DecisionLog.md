# Decision log

This is the technical decision log for the blog. It is append only: add a new entry at the bottom, and do not rewrite or delete an accepted one. If a decision is reversed, add a new entry that says so.

## Jekyll site on GitHub Pages

2026-04-11 22:17:51 +0200

The blog is a Jekyll site built with the `github-pages` gem and published on GitHub Pages. That setup still holds: `Gemfile` names `github-pages`, and later work should add no new dependencies and should not change `Gemfile`.

## Custom layouts, not the Minimal Mistakes pages

2026-04-11 22:45:43 +0200

The home page, the post page, and the 404 page use this repo’s own layouts and `assets/css/site.css`, not the Minimal Mistakes pages. `_config.yml` still names `remote_theme: mmistakes/minimal-mistakes`, but those pages do not use that theme. Later redesigns kept the custom layouts, so later work should not switch the site onto Minimal Mistakes unless asked.

## Ticket pipeline, human merges

2026-11-21 19:56:07 +0100

A change is one GitHub issue, one spec, and one pull request. The agent implements and opens the pull request; the human merges. That pipeline still governs ticket work, so later work should not merge a pull request or skip the spec.

## Insights design for business readers

2026-12-05 21:19:24 +0000

The site uses the Insights design for business readers: a navy band, Inter, one teal accent, and light and dark themes. The earlier terminal look is gone. Later work should keep that look unless a design change is asked for.

## Custom domain

2026-12-22 12:29:50 +0100

The blog is published at the custom domain `slobodanbogdanovic.com`. `CNAME` is `slobodanbogdanovic.com`, and the live values in `_config.yml` are `url: https://slobodanbogdanovic.com` and `baseurl: ""`. Later work should keep those values unless a domain change is asked for.
