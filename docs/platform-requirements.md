# Platform requirements

The site is a Jekyll blog on GitHub Pages. `Gemfile` names the `github-pages` gem.

The custom domain is `slobodanbogdanovic.com`. `CNAME` holds that name. The live values in `_config.yml` are `url: https://slobodanbogdanovic.com` and `baseurl: ""`.

Later work adds no new dependencies and does not change `Gemfile`.

`docs/`, `specs/`, `AGENTS.md`, and `README.md` stay out of the public Jekyll build. `_config.yml` already excludes those paths.

Do not read or write `.env` files or secrets.
