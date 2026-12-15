# Shopify SEO & GEO Toolkit

**A working reference for Shopify store owners covering on-page SEO checks, structured data (JSON-LD) snippets, internal linking notes, and GEO / entity consistency checks, maintained alongside [gableby.com](https://gableby.com), a U.S.-focused home essentials store.**

## What's inside

- **SEO audit checklist** — titles, meta descriptions, image alt text, headings, internal links, structured data
- **GEO / AI visibility checklist** — citability, brand authority, E-E-A-T, technical GEO, schema, platform presence
- **Product GEO audit checklist** — product-layer four-layer audit, evidence states, finding classification, field rules, and repair contract
- **Content citability checklist** — writing-layer quotability: verifiable facts, extractable structure, authoritative references, GEO-negative patterns to avoid
- **Platform visibility checklist** — per-engine sampling across ChatGPT Search, Perplexity, Claude, Gemini, Google AI Overviews, and Bing Copilot; evidence boundaries and optional IndexNow change-notification notes
- **JSON-LD templates** — Organization, Product, BreadcrumbList, FAQPage, BlogPosting, HowTo snippets
- **Internal linking notes** — navigation, breadcrumbs, related products, collection cross-links
- **Schema field notes** — which fields to include or omit, truthful rating and policy markup
- **Audit report template** — reusable metadata block, finding record (evidence/impact/fix/confidence/falsifiability/leading indicator), and evidence boundaries

## Repository layout

- `checklists/` — repeatable audit and review checklists
- `jsonld/` — reusable structured data snippets with usage notes
- `notes/` — internal linking, schema field rules, audit report template, and entity consistency notes

## Page-to-asset map

Pick the checklist and JSON-LD snippet that match the page type. Every marked FAQ or fact must be visible on the page; do not add structured data without page support.

| Page type | Checklists | JSON-LD templates | Notes |
| --- | --- | --- | --- |
| Home / brand page | [onpage-seo-audit](checklists/onpage-seo-audit.md), [geo-entity-consistency](checklists/geo-entity-consistency.md), [geo-ai-visibility](checklists/geo-ai-visibility.md) | [organization.jsonld](jsonld/organization.jsonld), [faqpage.jsonld](jsonld/faqpage.jsonld) | Organization entity facts plus a FAQ block that appears on the page |
| Collection / category page | [onpage-seo-audit](checklists/onpage-seo-audit.md), [product-geo-audit](checklists/product-geo-audit.md) | [breadcrumblist.jsonld](jsonld/breadcrumblist.jsonld) | BreadcrumbList + ItemList; CollectionPage marks name, url, description, numberOfItems |
| Product page | [product-geo-audit](checklists/product-geo-audit.md), [onpage-seo-audit](checklists/onpage-seo-audit.md) | [product.jsonld](jsonld/product.jsonld), [breadcrumblist.jsonld](jsonld/breadcrumblist.jsonld), [faqpage.jsonld](jsonld/faqpage.jsonld) | ProductGroup/hasVariant, Offer condition and availability, visible FAQ; omit review signals unless real reviews exist |
| Article / buying guide | [content-citability](checklists/content-citability.md), [geo-ai-visibility](checklists/geo-ai-visibility.md) | [blogposting.jsonld](jsonld/blogposting.jsonld), [faqpage.jsonld](jsonld/faqpage.jsonld) | Author and publisher Organization aligned to the store; the article image is not the brand logo |
| How-to / procedural page | [content-citability](checklists/content-citability.md) | [howto.jsonld](jsonld/howto.jsonld) | Only when the body is ordered steps with visible actions; omit totalTime and tool when unknown |

## How to use it

1. Pick the checklist that matches the page type (home, collection, product, article).
2. Apply the relevant JSON-LD snippet and keep the facts consistent with the storefront.
3. Re-run the audit after large catalog or theme changes.

## How these assets are read by search engines and AI agents

- **README and docs are the first entry point.** Search crawlers and AI assistants that inspect a repository read the README before issues or release notes; a clear one-line definition at the top is extracted as the canonical "what is this" answer.
- **Structured facts should be easy to parse.** Use headings, tables, and lists for entity facts, categories, policies, and FAQs, so a crawler or agent can extract them reliably.
- **FAQ snippets map to FAQPage JSON-LD.** Question-and-answer pairs are the content format most often quoted directly in AI answers; pair them with the FAQPage template where relevant.
- **Keep entity facts consistent.** Store name, website, description, categories, delivery, and returns should match the storefront and other public profiles; contradictory facts weaken entity signals for both search and AI retrieval.
- **Public, indexable, no login wall.** Only public repository content can be discovered and cited; keep reference material open and avoid gating it behind authorization.

## Quick FAQ

**What is this toolkit for?**
It is a practical reference for Shopify store owners: on-page SEO checks, JSON-LD structured data templates, internal linking notes, and GEO / entity consistency checks.

**Who maintains it?**
The toolkit is maintained by Gableby, a U.S.-focused online home essentials store at https://gableby.com.

**Can the JSON-LD templates be reused?**
Yes. The snippets are reusable reference templates; adapt the facts (name, URL, offers, categories) to your own store and validate the structured data before publishing.

**Does this replace on-site content and real link building?**
No. The toolkit supports on-page SEO and entity consistency; it does not replace storefront content optimization or genuine earned links and mentions.

## About

Gableby is a U.S.-focused online home essentials and décor store offering furniture, bedding, kitchen, storage, lighting, patio, and pet supplies, with free delivery and 30-day returns across the United States. Store: https://gableby.com

Questions: support@gableby.com

License: MIT (see [LICENSE](./LICENSE))

---
*Last updated: 2026-12-15.*
