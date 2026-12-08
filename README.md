# zentrepreneur.life

The live site. Everything in `public/` is served as-is at the root of the domain.

## How it deploys

Cloudflare builds and deploys this repo on every push to `main`. There is no
build step; `npx wrangler deploy` uploads `public/` to the Worker.

Worker: `zentrepreneurship` (Cloudflare account `Toby@zentrepreneur.life's Account`).

## Two things that will break the site if you change them

**The Worker name in `wrangler.jsonc` must stay `zentrepreneurship`.** It is the
name of the Worker that actually serves the domain. Rename it and the next
deploy creates a second, empty Worker and leaves the live one untouched, so the
site silently stops updating while every deploy reports success.

**`public/_redirects` is what forwards www to the bare domain.** Cloudflare
consumes that file rather than serving it, so you cannot see it by loading the
site. Delete it and www starts serving a duplicate copy of the site at a second
address, which search engines treat as duplicate content.

## What is in public/

| File | What it does |
|---|---|
| `index.html` | The whole site, one page |
| `_redirects` | www forwards to the bare domain |
| `robots.txt` | Points crawlers at the sitemap |
| `sitemap.xml` | The one URL |
| `llms.txt` | Plain-text summary for AI crawlers |
| `og.png` | Share card for social and chat previews |
| `favicon.ico`, `apple-touch-icon.png`, `icon-512.png` | Icons |

## Changing the page

Edit `public/index.html`, open a pull request, merge it. `main` is protected, so
it does not take a direct push.
