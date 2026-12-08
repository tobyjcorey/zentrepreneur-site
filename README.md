# zentrepreneur.life

The Zentrepreneurship site. One static page, served from Cloudflare Workers.

- `public/` is what ships. Everything in it is served at the site root.
- Every push to `main` deploys automatically. There is no build step.
- Changes go through a pull request; `main` is protected and the Cloudflare
  build has to pass before anything can merge.
