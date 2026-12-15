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

## BreadcrumbList

- Each `ListItem` matches the real catalog trail (Home › Collection › Product or page).
- `item` URLs must resolve to live, non-archived pages.
- Names match the collection/product titles used across the store.

## FAQPage

- Each `Question` / `acceptedAnswer` pair must match visible on-page Q&A text.
- Answers are factual and consistent with product facts and policies.
- Do not add FAQ markup for questions that do not appear on the page.

## Validation and consistency

- Validate markup with the Rich Results Test after changes; fix errors before publishing.
- Brand name, URL, and description in markup agree with public profiles and the storefront.
- Re-check schema after bulk imports, theme updates, or collection merges, since handles and collections can change.
- Schema supports understanding and eligible rich results; it does not by itself guarantee ranking or AI citation.
