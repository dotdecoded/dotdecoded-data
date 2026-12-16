# dotdecoded-data

Static data files for [dotdecoded.com](https://dotdecoded.com), served by GitHub Pages so the main
site stays well under the 1 GB Pages limit.

- **Nothing is committed here but this README, `.nojekyll`, `.gitignore` and the workflow.** The data
  comes from the newest `data-*` release of [dotdecoded/dotdecoded](https://github.com/dotdecoded/dotdecoded)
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

## Custom domain (not set yet)

To serve from `https://data.dotdecoded.com/`:

1. DNS: `CNAME  data  ->  dotdecoded.github.io`
2. Settings -> Pages -> Custom domain `data.dotdecoded.com` (or
   `gh api -X PUT repos/dotdecoded/dotdecoded-data/pages -f cname=data.dotdecoded.com`), then Enforce HTTPS
   once the certificate is issued. Optionally add a `CNAME` file containing `data.dotdecoded.com`
   (the workflow copies it into the site).
3. In the main repo change `DATA_BASE` in `assets/js/config.js` to `https://data.dotdecoded.com/` and deploy.
