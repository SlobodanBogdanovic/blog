# Decision log

This is the technical decision log for the blog. Copy the `#0` template for each new entry. Newest entries go at the bottom. Do not rewrite an accepted decision. If a decision is reversed, add a new entry and mark the old status `superseded by #n`.

## #0 Template (copy this block)

- **Date:** YYYY-MM-DD
- **Author:** name / agent
- **Status:** proposed | accepted | superseded by #n | assumption
- **Problem:** what had to be decided and why now
- **Decision:** what we chose
- **Reasons:** why
- **Alternatives:** what else was considered and why not

---

## #1 Jekyll site on GitHub Pages

- **Date:** 2026-04-11
- **Author:** agent
- **Status:** accepted
- **Problem:** The blog needed a publishing stack when the repository was created.
- **Decision:** Build the site with Jekyll and publish it on GitHub Pages, using the `github-pages` gem.
- **Reasons:** The first commit added `Gemfile` with `github-pages`. Later work still adds no new dependencies and does not change `Gemfile`.
- **Alternatives:** The repository does not record another publishing stack.

---

## #2 Custom layouts, not the Minimal Mistakes pages

- **Date:** 2026-04-11
- **Author:** agent
- **Status:** accepted
- **Problem:** The home page needed its own markup and look, rather than a theme page.
- **Decision:** Use this repo’s own layouts and `assets/css/site.css` for the home page, the post page, and the 404 page.
- **Reasons:** `index.html` set `layout: none` on 2026-04-11. Later redesigns kept the custom layouts. `_config.yml` still names `remote_theme: mmistakes/minimal-mistakes`, but those pages do not use that theme.
- **Alternatives:** Minimal Mistakes remains named in `_config.yml`. The site conventions say not to switch the site onto that theme unless asked.

---

## #3 Insights design for business readers

- **Date:** 2026-12-05
- **Author:** agent
- **Status:** accepted
- **Problem:** The site needed a look for business and management readers.
- **Decision:** Use the Insights design: a navy band, Inter, one teal accent, and light and dark themes.
- **Reasons:** The 2026-12-05 change replaced the terminal look. `site-conventions` and `assets/css/site.css` still describe that Insights look.
- **Alternatives:** The earlier terminal look, with shell prompts and a terminal 404, is the recorded previous design.

---

## #4 Ticket pipeline, human merges

- **Date:** 2026-11-21
- **Author:** agent
- **Status:** accepted
- **Problem:** Changes needed a repeatable path from a GitHub issue to a reviewed pull request.
- **Decision:** A change is one issue, one spec, and one pull request. The agent implements and opens the pull request. The human merges.
- **Reasons:** The agent pipeline landed on 2026-11-21. `AGENTS.md` and `docs/agent-workflow.md` still require that path.
- **Alternatives:** The repository does not record a later replacement for this pipeline.

---

## #5 Custom domain

- **Date:** 2026-12-22
- **Author:** agent
- **Status:** accepted
- **Problem:** The blog needed a public host after the custom domain was chosen.
- **Decision:** Publish at `slobodanbogdanovic.com`.
- **Reasons:** `CNAME` is `slobodanbogdanovic.com`. The live values in `_config.yml` are `url: https://slobodanbogdanovic.com` and `baseurl: ""`.
- **Alternatives:** The earlier GitHub Pages URL `https://slobodanbogdanovic.github.io/blog` is the recorded previous host.

---
