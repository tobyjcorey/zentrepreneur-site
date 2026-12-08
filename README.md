# zentrepreneur.life

The live site. Everything in `public/` is served as-is at the root of the domain.

## How it deploys

Cloudflare builds and deploys this repo on every push to `main`. There is no
build step; `npx wrangler deploy` uploads `public/` to the Worker.

Worker: `zentrepreneurship` (Cloudflare account `Toby@zentrepreneur.life's Account`).

## The one thing that will break the site

**The Worker name in `wrangler.jsonc` must stay `zentrepreneurship`.** It is the
name of the Worker that actually serves the domain. Rename it and the next
deploy creates a second, empty Worker and leaves the live one untouched, so the
site silently stops updating while every deploy reports success.

## The www redirect is not in this repo

`www.zentrepreneur.life` forwards to the bare domain through a Cloudflare
Redirect Rule on the zone ("Redirect from WWW to root"), which runs before the
request ever reaches the Worker. Nothing in `public/` controls it.

Do not add a `_redirects` file for this. Cloudflare's Workers static assets
reject absolute URLs in that file, so the build fails outright with
`Only relative URLs are allowed [code: 100324]`.

## What is in public/

| File | What it does |
|---|---|
| `index.html` | The whole site, one page |
| `robots.txt` | Points crawlers at the sitemap |
| `sitemap.xml` | The one URL |
| `llms.txt` | Plain-text summary for AI crawlers |
| `og.png` | Share card for social and chat previews |
| `favicon.ico`, `apple-touch-icon.png`, `icon-512.png` | Icons |

## Changing the page

Edit `public/index.html`, open a pull request, merge it. `main` is protected, so
it does not take a direct push.
