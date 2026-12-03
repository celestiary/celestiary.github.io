# celestiary.github.io

This repository holds **only the built site** that is served at
[celestiary.org](https://celestiary.org/).  It has no source, and nothing
here is edited by hand.

- **Source, issues and pull requests:** [celestiary/web](https://github.com/celestiary/web).
- **How it gets here:** each merge to `main` in `celestiary/web` runs its
  `deploy-prod.yml`, which builds the site and force-replaces the contents of
  this repository's `gh-pages` branch (`clean: true`).  Anything pushed to
  `gh-pages` by hand is overwritten by the next deploy.
- **The domain:** this is the organisation's user page, so its Pages settings
  hold the custom domain `celestiary.org` (the `CNAME` file on `gh-pages`),
  and `celestiary/web`'s own Pages site (the PR previews, a redirect stub)
  is served under it at `celestiary.org/web/`.  Why it is built this way:
  [DESIGN.md, Hosting and the domain](https://github.com/celestiary/web/blob/main/DESIGN.md#hosting-and-the-domain).

This `main` branch is deliberately nearly empty.  The old source tree that
used to live here was a stale copy of `celestiary/web`.
