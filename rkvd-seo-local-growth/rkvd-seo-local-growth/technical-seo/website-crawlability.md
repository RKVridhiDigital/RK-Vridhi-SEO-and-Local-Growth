# Website Crawlability

## What crawlability means

Crawlability concerns whether search engine crawlers can discover and fetch important URLs. It is distinct from indexability: a fetched page may still be excluded from the index.

## Review checklist

- Robots.txt is accessible and does not block critical assets or pages.
- Important pages are linked through crawlable navigation.
- XML sitemaps contain preferred, canonical URLs.
- Redirect chains and loops are resolved.
- Internal links do not point unnecessarily to redirects or errors.
- Faceted navigation and parameters are controlled where needed.
- JavaScript rendering does not hide essential content.
- Orphan pages are identified.
- Server errors and crawl spikes are investigated.

## Practical process

1. Crawl the site with an appropriate configuration.
2. Compare crawl URLs with sitemap and Search Console data.
3. Inspect key templates and rendered pages.
4. Sample server logs if available and authorised.
5. Prioritise important pages and crawl waste.
6. Re-test after changes.

## Caution

Do not block a URL in robots.txt if search engines need to see its noindex directive. Understand the interaction between robots rules, canonical tags and indexing directives before changing them.

---

*Repository note: Validate platform-specific guidance against current official documentation before implementation. Record project-specific evidence, dates and limitations; do not present illustrative examples as verified results.*
