# Structured Data Field Notes

Usage notes for the JSON-LD templates in `jsonld/`. Keep markup truthful: omit a field when the fact does not exist rather than leaving a placeholder or inventing a value.

## Organization

- `name`, `url`, `description`, `logo` must match the public storefront.
- `contactPoint.email` is the published support channel (`support@gableby.com`); internal or login-only addresses are not used in public markup.
- `sameAs` lists only completed, public brand profiles. Do not add half-finished, inactive, or throwaway accounts to `sameAs`; a weak or conflicting profile can dilute the entity signal.
- `logo` should be the actual brand logo, not a collection cover or marketing banner.
- Registration details are handled according to the privacy policy and are not over-disclosed in public schema.

## Product

- Required core: `name`, `image`, `description`, `sku` when available, `brand`, and `offers` with `price`, `priceCurrency`, `availability`, `itemCondition`.
- Identifiers: `gtin13` and `mpn` are included only when the product actually has them; otherwise remove the field. Do not reuse a SKU in an identifier field.
- `offers.shippingDetails` reflects the real delivery offer (free delivery, 3–5 day transit). Keep `shippingRate` and `deliveryTime` truthful to the storefront policy.
- `offers.hasMerchantReturnPolicy` reflects the real return window (30 days). `merchantReturnDays` and the return category must match the published return policy.
- `aggregateRating` and review counts come only from genuine verified post-sale reviews. Do not seed, estimate, or copy ratings; if there are no real reviews, omit the whole `aggregateRating` block.
- `image` should be a real product image; use an array when multiple images exist.
- `priceValidUntil` is present only for a time-limited price; otherwise omit it.

### Multi-variant group (ProductGroup / hasVariant)

- When a product has multiple variants, use `ProductGroup` with `productGroupID`, `variesBy`, and `hasVariant`; each variant is a `Product` carrying its own `Offer`.
- `variesBy` references the option name; where possible use the schema.org property URI (e.g., `https://schema.org/color`, `/size`, `/material`) instead of a free-text label.
- Variant `offers.url` may use the `?variant=` deep link to that specific option; the main group offer carries the base product URL.
- Every offer, main and variant, carries `itemCondition` (e.g., `https://schema.org/NewCondition`); condition must match the real goods.
- Do not add a variant-level `aggregateRating` unless the rating genuinely applies to that variant; group ratings belong on the group where supported.

## BreadcrumbList

- Each `ListItem` matches the real catalog trail (Home › Collection › Product or page).
- `item` URLs must resolve to live, non-archived pages.
- Names match the collection/product titles used across the store.

## FAQPage

- Google retired the FAQPage rich result for all sites on May 7, 2026; keep it only where accurate for non-SERP consumers (AI/answer engines). Do not add FAQ markup for Google rich-result benefit.
- Each `Question` / `acceptedAnswer` pair must match visible on-page Q&A text.
- Answers are factual and consistent with product facts and policies.
- Do not add FAQ markup for questions that do not appear on the page.

## HowTo

- Google retired the HowTo rich result in September 2023: the vocabulary remains but produces no SERP effect, and any AI-citation benefit is unconfirmed. Treat HowTo markup as a content-structuring reference only, never as a ranking lever.
- Use HowTo only when the visible page is an ordered, step-by-step procedure (e.g. assembling a piece, layering bedding, organizing a closet). Buying guides, comparison dimensions, and "mistakes to avoid" are not HowTo procedures and should stay BlogPosting + FAQPage.
- Each `HowToStep` matches a real visible step: a clear action, a name, and text present on the page; do not invent steps to fill the schema.
- Omit `totalTime` and `tool` when the task does not actually take a measurable time or need a named tool; do not estimate durations.
- Steps follow a real order (`position` 1, 2, …); URLs in a step resolve to the page anchor, not a dead link.

## BlogPosting / Article

- Use `BlogPosting` for evergreen guides, buying checklists, and how-tos; use `NewsArticle` only for time-sensitive news.
- `image` must be a real article-relevant cover image (16:9, at least 1200px wide). Do not use the brand logo as the article image; the logo belongs only in `publisher.logo`.
- `datePublished` and `dateModified` must be ISO 8601 with an explicit timezone (e.g. `2026-12-15T08:00:00-08:00`). A plain date without timezone is reported as an invalid date by the Rich Results Test.
- Include `articleSection`, `keywords`, `wordCount`, and `articleBody`; these help answer engines and AI agents parse and cite the article. `wordCount` must be an integer count of the body words, not a sentence or a placeholder.
- `author` and `publisher` should point to the same Organization entity via `@id` (e.g. `{{homepage}}#organization`) so the brand entity stays consistent across pages.
- `articleBody` should be plain text taken from visible on-page content, not invented or duplicated promotional copy.

## Validation and consistency

- Validate markup with the Rich Results Test after changes; fix errors before publishing.
- Brand name, URL, and description in markup agree with public profiles and the storefront.
- Re-check schema after bulk imports, theme updates, or collection merges, since handles and collections can change.
- Schema supports understanding and eligible rich results; it does not by itself guarantee ranking or AI citation.
