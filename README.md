# Shift Wrapped

Live at **https://shiftwrapped.app** (Cloudflare Pages project `shiftwrapped`).

`www.shiftwrapped.app` sends visitors to the root domain with a 301, keeping the path and query. It's done by the "www to root" redirect rule in the Cloudflare dashboard (shiftwrapped.app → Rules → Redirect Rules), not by Pages.

## Redeploy

From this folder, run:

```bash
rm -rf dist && mkdir dist && cp -R index.html og.png tracker _headers _redirects sitemap.xml robots.txt favicon.svg favicon-48.png favicon-192.png apple-touch-icon.png dist/ && npx wrangler pages deploy dist --project-name shiftwrapped --branch main
```

This copies only the site files (`index.html`, `og.png`, `tracker/`, `_headers`, `_redirects`, `sitemap.xml`, `robots.txt`, the favicon files) into `dist/`, so `.git`, `social/` (TikTok media for Metricool, not part of the site), this README and other extra files don't get published. `_headers` stops other sites from showing this one inside a frame. `_redirects` sends `/bs` to the BS Detector app with a 302. Don't deploy the repo folder itself (`deploy .`): that would publish `social/` too.

If Wrangler says you're signed out, run `npx wrangler login` first.

## GitHub Pages only forwards now

`shiftwrapped.github.io` is still switched on, but only so old links keep working:

- `index.html` starts with a script that sends any `*.github.io` visit to the same path on `https://shiftwrapped.app`. On shiftwrapped.app the script does nothing.
- `tracker/` forwards to the Gumroad page by itself on either host.

Don't turn off GitHub Pages or delete this repo. Old links would stop working. Push changes here as well as deploying them, so both hosts serve the same files.
