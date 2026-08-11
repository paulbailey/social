# paulbailey.social

Source for the [paulbailey.social](https://paulbailey.social) blog, built with
[Jekyll](https://jekyllrb.com/) using the [Minima](https://github.com/jekyll/minima) theme
and hosted on [GitHub Pages](https://pages.github.com/).

## Local development

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Adding a post

Create a file in `_posts/` named `YYYY-MM-DD-title.md`, e.g. `_posts/2026-08-11-hello-world.md`:

```markdown
---
layout: post
title:  "Hello World"
date:   2026-08-11 09:00:00 -0700
---

Post content goes here.
```

## Deployment

This repo is published via GitHub Pages directly from Jekyll source (no build workflow needed).

In the repo's **Settings > Pages**:

1. Under "Build and deployment", set Source to "Deploy from a branch" and pick the branch
   this site lives on (root folder).
2. Under "Custom domain", enter `paulbailey.social` (this matches the committed `CNAME` file).
3. Once DNS has propagated, enable "Enforce HTTPS".

### DNS records

At your DNS provider, point the apex domain at GitHub Pages:

| Type  | Name | Value                |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| AAAA  | @    | 2606:50c0:8000::153  |
| AAAA  | @    | 2606:50c0:8001::153  |
| AAAA  | @    | 2606:50c0:8002::153  |
| AAAA  | @    | 2606:50c0:8003::153  |

Optionally add a `www` CNAME record pointing to `paulbailey.github.io` if you also want
`www.paulbailey.social` to resolve (GitHub will redirect it to the apex domain).

See [GitHub's docs on custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
for details.
