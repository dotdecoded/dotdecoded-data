# dotdecoded-data

Static data files for [dotdecoded.com](https://dotdecoded.com), served by GitHub Pages so the main
site stays well under the 1 GB Pages limit.

- **Nothing is committed here but this README, `.nojekyll`, `.gitignore` and the workflow.** The data
  comes from the newest `data-*` release (by `publishedAt`; `-f tag=` picks another) of [dotdecoded/dotdecoded](https://github.com/dotdecoded/dotdecoded)
  (`data.tar.gz`, which unpacks to `data/`). Never commit data files to this repo.
- `.github/workflows/deploy.yml` downloads that release, publishes the contents of `data/` at the site
  root, and fails if the site is over 1 GB. `release.txt` at the root names the release that is live.
- URL layout mirrors `data/`: `data/meta.json` is served at `https://dotdecoded.github.io/dotdecoded-data/meta.json`,
  `data/carriers/1800.json` at `.../carriers/1800.json`, and so on. GitHub Pages sends
  `Access-Control-Allow-Origin: *`, so dotdecoded.com fetches these cross-origin.

## Deploy order

1. Publish a new `data-*` release in dotdecoded/dotdecoded.
2. Deploy this repo: Actions -> Deploy data -> Run workflow (or `gh workflow run deploy.yml -R dotdecoded/dotdecoded-data`).
   The main repo's deploy also sends a `data-release` repository_dispatch here when it has a
   `DATA_DISPATCH_TOKEN` secret.
3. Deploy the main site (it reads the same release at build time).

## Custom domain

Live at `https://data.dotdecoded.com/` (set 2026-12-16). `https://dotdecoded.github.io/dotdecoded-data/` is the fallback.

- DNS: `data` is a CNAME to `dotdecoded.github.io`, currently proxied by Cloudflare (orange cloud). It works
  because GitHub Pages answers plain HTTP for the domain and Cloudflare adds HTTPS. GitHub cannot issue its own
  certificate behind the proxy, so "Enforce HTTPS" stays off here; to use GitHub's certificate instead, switch the
  record to DNS only.
- The domain is set in Settings -> Pages (`gh api -X PUT repos/dotdecoded/dotdecoded-data/pages -f cname=data.dotdecoded.com`);
  the `CNAME` file is a marker the workflow copies into the site.
- The main site reads it from `DATA_BASE` in `assets/js/core.js`.
