# app marketing pages

Source for the marketing pages of Bibek's apps. Two kinds of directory live here, and they are not the same thing.

## Published from here

These four are Direct Upload projects. The files here are what is live, and they include the sitemap and robots files:

| Site | Directory | Cloudflare Pages project |
| --- | --- | --- |
| https://clatter.pages.dev | `clatter/` | `clatter` |
| https://dayboss.pages.dev | `dayboss/` | `dayboss` |
| https://getloiter.pages.dev | `getloiter/` | `getloiter` |
| https://getbusted.pages.dev | `getbusted/` | `getbusted` |

## Captured from production

These ten were captured from the live host on 29 December 2026 so that the live version is recorded somewhere. They are **not** the same files as the older copies in `apps-website`, `cashly-website` and `backdropx-website`, and nothing here is built from them. Do not deploy from these directories without checking them against the live site first.

| Site | Directory | Captured from |
| --- | --- | --- |
| https://getcashly.pages.dev | `getcashly/` | live host, 29 Dec 2026 |
| https://getzenify.pages.dev | `getzenify/` | live host, 29 Dec 2026 |
| https://getbaghchal.pages.dev | `getbaghchal/` | live host, 29 Dec 2026 |
| https://cardtable.pages.dev | `cardtable/` | live host, 29 Dec 2026 |
| https://cuecoach.pages.dev | `cuecoach/` | live host, 29 Dec 2026 |
| https://getforge.pages.dev | `getforge/` | live host, 29 Dec 2026 |
| https://loksewa.pages.dev | `loksewa/` | live host, 29 Dec 2026 |
| https://wallstride.pages.dev | `wallstride/` | live host, 29 Dec 2026 |
| https://getqrscanner.pages.dev | `getqrscanner/` | live host, 29 Dec 2026 |
| https://sleepsounds.pages.dev | `sleepsounds/` | live host, 29 Dec 2026 |

Each captured directory holds `index.html` exactly as served plus the images it references.

## How the four Mac app pages are deployed

Cloudflare Pages Direct Upload, not a Git build. Pushing to this repo does not publish anything. Each site is uploaded as a directory:

    npx wrangler pages deploy clatter --project-name=clatter --branch=main

Upload the whole directory every time. A deployment replaces the previous one, so any file missing from the directory disappears from the site. That is why `sitemap.xml` and `robots.txt` sit next to `index.html`: without them in the upload, `/sitemap.xml` and `/robots.txt` fall through to the page itself, Google receives HTML where XML should be, and reports "Temporary processing error".

## Files per Mac app site

- `index.html`: the page. One self-contained file, no external assets.
- `sitemap.xml`: one URL, the site root.
- `robots.txt`: allows crawling, points at the sitemap by absolute URL.
- `og.png`: 1200x630 social preview image, used by `og:image` and `twitter:image`.
