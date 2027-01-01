# SEO notes for the app marketing sites

Rules learned from things that actually went wrong here. Each one has the case that produced it, so a future reader can tell whether their situation matches.

## Submitting a site to Search Console

Submit the sitemap only after a deployment has settled and nothing else is queued behind it.

On 29 Dec 2026 clatter, getloiter, getbusted and dayboss were submitted to Search Console on the same day as their first deploy, with two more deploys of the same sites following within hours. Google's first reads landed on a moving target. Without `sitemap.xml` in the upload, `/sitemap.xml` falls through to `index.html`, so Google receives HTML where XML is expected. It reports that as a temporary processing error, and getloiter's sitemap read "Couldn't fetch" for days afterwards (last read 31 Dec, 0 pages discovered, type Unknown).

Before treating a fetch failure as a fetch failure, check the deployment history. Several deploys inside the window Google was reading is the usual explanation, and it is invisible in Search Console. The Cloudflare Pages project's Deployments tab shows the times and the commit messages.

## Checking whether Google can actually fetch a URL

The 30-second test is URL Inspection in Search Console on the URL itself, then TEST LIVE URL. It runs Google's own fetch, evaluates robots.txt, and reports "URL is available to Google" or the reason it is not.

If that passes while a sitemap status says "Couldn't fetch", the site is fine and the status is stale. It clears when Google's sitemap fetcher next reads the URL on its own schedule. Resubmitting does not force a fetch; it only changes the "last read" date.

A `curl` with a Googlebot user agent proves nothing here. It succeeds when Google's real crawler is being treated differently, which is exactly the case worth detecting, so it cannot tell you the answer.

## Hostname matching

The property, the `Sitemap:` line in `robots.txt` and the `<loc>` in the sitemap must name the same host. `www` against apex fails silently: Google fetches one, reports on the other. All four Mac app sites are on `<name>.pages.dev` with no custom domain, so this cannot go wrong there, but it is the first thing to check on any site that has both.

## What a sitemap failure does and does not tell you

A sitemap Google cannot read means nothing new gets discovered through it. It says nothing about pages Google already knows. On the four Mac app sites, all four pages were crawled from referring links on 28-29 December while their sitemaps were unreadable, and three of them were then declined as "Crawled, currently not indexed". That verdict is a quality judgement about the page, not a fetch problem, and no amount of sitemap resubmission changes it.
