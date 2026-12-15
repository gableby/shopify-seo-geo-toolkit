# On-Page SEO Audit Checklist

A repeatable checklist for Shopify store pages: home, collection, product, and article. Run it after large catalog, theme, or content changes.

## 1. Page basics

- [ ] Page title matches the page type and primary topic; under roughly 60 characters where possible.
- [ ] Meta description summarizes the page clearly; under roughly 155 characters where possible.
- [ ] URL slug is short, readable, and uses relevant words rather than random IDs.
- [ ] One clear H1 per page; headings (H2/H3) follow a logical order.
- [ ] Canonical tag points to the intended preferred URL; variant (`?variant=`), filter, and paginated URLs canonical back to the parent collection/product so they do not compete as duplicates.

## 2. Product and collection pages

- [ ] Product title describes the item without keyword stuffing or filler suffixes.
- [ ] Description explains the product, dimensions, materials, and use case; no thin or duplicated copy.
- [ ] Image alt text describes the product naturally, matching the on-page content.
- [ ] Collection description explains the category and how shoppers should browse it.
- [ ] Related products and collection cross-links point to genuinely relevant pages.
- [ ] Social meta tags are present on product and collection pages: Open Graph (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`) and Twitter Card (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`).

## 3. Content and structure

- [ ] Main heading reflects what the page actually covers.
- [ ] Internal links use descriptive anchor text instead of "click here" or generic phrases.
- [ ] No orphan pages that aren't reachable from navigation, collections, or articles.
- [ ] Broken internal links and 404s are reviewed and fixed or redirected.
- [ ] Images have reasonable file sizes and descriptive filenames where possible.

## 4. Technical signals

- [ ] Structured data (JSON-LD) matches the real page facts and validates without errors.
- [ ] XML sitemap (`/sitemap.xml`) is reachable and is not disallowed by robots.txt; a custom robots does not drop the `Sitemap` directive.
- [ ] Core Web Vitals are in a reasonable range: LCP, INP, and CLS are measured rather than assumed; render-blocking scripts are deferred or async; below-the-fold images use lazy loading with explicit width/height to prevent CLS; a skip-to-content link exists for keyboard and screen-reader users.
- [ ] Mobile layout is readable; buttons, text, and images scale correctly and the viewport is set properly.
- [ ] Language and currency/locale match the intended storefront audience. hreflang alternates are added only for multi-region or multi-language stores; this single-market store does not require them.

## 5. Consistency check

- [ ] Brand name, contact email, and store description are consistent across the store and public profiles.
- [ ] Claims are supported by real product facts; no unverified performance or health promises.
- [ ] No duplicated long-form content across the store, blog, or external profiles.

## Review notes

- Record the page type, issues found, and actions taken after each audit.
- Re-check structured data and internal links after bulk imports or theme updates.
