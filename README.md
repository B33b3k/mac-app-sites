# mac-app-sites

Source for four single-page Mac app sites.

| Site | Directory | Cloudflare Pages project |
| --- | --- | --- |
| https://clatter.pages.dev | `clatter/` | `clatter` |
| https://dayboss.pages.dev | `dayboss/` | `dayboss` |
| https://getloiter.pages.dev | `getloiter/` | `getloiter` |
| https://getbusted.pages.dev | `getbusted/` | `getbusted` |

## How these are deployed

These are Cloudflare Pages Direct Upload projects, not Git builds. Pushing to this repo does not publish anything. Each site is uploaded as a directory:

    npx wrangler pages deploy clatter --project-name=clatter --branch=main

Upload the whole directory every time. A deployment replaces the previous one, so any file missing from the directory disappears from the site. That is why `sitemap.xml` and `robots.txt` sit here next to `index.html`: without them in the upload, `/sitemap.xml` and `/robots.txt` fall through to the page itself, Google receives HTML where XML should be, and reports "Temporary processing error".

## Files per site

- `index.html`: the page. One self-contained file, no external assets.
- `sitemap.xml`: one URL, the site root.
- `robots.txt`: allows crawling, points at the sitemap by absolute URL.
