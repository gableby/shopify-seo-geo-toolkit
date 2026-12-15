# GEO / AI Visibility Audit Checklist

Checklist for how discoverable, understandable, and quotable the store is to AI systems (ChatGPT, Claude, Perplexity, Gemini, Google AI Overviews, Bing Copilot) and to search crawlers. GEO complements on-page SEO; it does not replace real storefront content or earned links.

Scoring note: the categories below are a heuristic rubric, not a guarantee of real platform visibility. Report fetch failures and unassessed items as unknown rather than zero.

## 1. AI Citability (how extractable the facts are)

- [ ] Homepage leads with a clear one-sentence definition of the store (what it sells, market, offer).
- [ ] Key facts are in tables or lists: categories, collections, delivery, returns, contact channel.
- [ ] High-value pages carry question-and-answer pairs that AI can quote directly.
- [ ] Headings are descriptive and follow a logical `#` / `##` order; section names use common terms.
- [ ] Brand name, website URL, and category wording match across the store and public profiles.
- [ ] Public reference material is indexed, public, and behind no login wall.
- [ ] Content blocks are concise and factual; no hollow marketing phrasing or unverifiable claims.

## 2. Brand Authority (entity recognition signals)

- [ ] Brand name is spelled and capitalized the same everywhere.
- [ ] Primary website URL is consistent (https://gableby.com).
- [ ] `sameAs` references only public, completed brand profiles; inactive or half-finished accounts are not listed.
- [ ] Third-party mentions and references reinforce the same entity rather than conflicting with it.
- [ ] No profile mixes the brand with unrelated personal or third-party identities.
- [ ] Logo, display name, and branding are consistent across platforms.

## 3. Content E-E-A-T

- [ ] Product descriptions explain the item, dimensions, materials, and use case; no thin or duplicated copy.
- [ ] Claims are backed by real product facts and published policies; no unverified health, safety, or performance promises.
- [ ] Policy pages (privacy, terms, returns, shipping) are present, reachable, and consistent with the storefront.
- [ ] Content is original, current, and kept fresh; outdated or conflicting descriptions are corrected.
- [ ] Guide and article pages show a readable publication date and last-updated date; facts, prices, or screenshots that changed are refreshed rather than left stale.
- [ ] Where expertise is claimed, sources or credentials support it; reviews reflect genuine post-sale feedback only.

## 4. Technical GEO

- [ ] robots.txt allows public product, collection, page, article, and policy HTML for crawlers.
- [ ] Transactional/account/cart/checkout and filter/sort crawl traps are disallowed.
- [ ] Agent-facing entry files exist and are readable (`/llms.txt`, `/agents.md`).
- [ ] Pages render server-side or in a way crawlers can read; key content is not JavaScript-only.
- [ ] Security response headers are present and reasonable (e.g., content-type, frame/click-framing, basic transport); no broken or overly restrictive header blocks public crawlers.
- [ ] Mobile layout is readable; text, buttons, and images scale correctly.
- [ ] Page load is reasonable; oversized media and render-blocking assets are reviewed.
- [ ] Key pages carry relevant images (and video where applicable) with descriptive alt text; structured data references the real media rather than a placeholder.
- [ ] Language, currency, and locale match the intended audience (en, USD, America/Los_Angeles).
- [ ] Search/reference crawlers (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`) are checked separately from training-only crawlers (`GPTBot`, `ClaudeBot`, `CCBot`, `Google-Extended`, `Applebot-Extended`); do not use one bot's robots status to claim the other. Training-crawler policy is set deliberately, not by default.
- [ ] XML sitemap is reachable and not disallowed; canonical tags resolve to the preferred URL; variant, filter, and paginated duplicates are handled; key pages carry no accidental noindex or duplicated long-form content.

## 5. Schema & Structured Data

- [ ] Organization markup matches the real store: name, URL, logo, description, contact point, `sameAs`.
- [ ] Product markup includes brand, category, image, SKU, offer (price, currency, availability, condition).
- [ ] Offer carries shipping details and return policy where the store advertises free delivery and 30-day returns.
- [ ] `aggregateRating` / review markup appears only from genuine verified reviews; no fabricated scores.
- [ ] BreadcrumbList matches the real catalog hierarchy.
- [ ] FAQPage markup backs on-page Q&A blocks; FAQ text matches the visible page.
- [ ] Markup validates without errors in the Rich Results Test; no placeholder or unverified values are live.
- [ ] Schema facts agree with public profiles and the storefront description.

## 6. Platform Optimization

- [ ] The brand has a coherent, completed presence on platforms AI systems read and cite.
- [ ] Profile bios reference the same collections and offer, without conflicting claims.
- [ ] Website links in profiles resolve to the correct store or collection.
- [ ] Presence on Q&A, community, and reference platforms is built by genuine value contribution, not bulk posting.
- [ ] Any external mention uses the consistent brand spelling and URL format.

## Review routine

- After registering or completing a profile, record name, URL, handle, bio, and website in the account ledger.
- Re-check public profiles and schema after bulk imports, theme updates, or collection merges.
- Note any platform where the entity could not be verified, and why; do not treat unknown coverage as zero.
- Scores are heuristic; real AI visibility must be checked against actual query results over time.
