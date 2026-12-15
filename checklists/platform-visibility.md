# Platform Visibility Checklist (AI Answer Engines)

A sampling checklist for checking whether the brand is discoverable and quotable across AI answer engines. This measures what the engines actually return; it does not guarantee ranking, indexing, or a citation. It complements the site-level `geo-ai-visibility.md` and the product-level `product-geo-audit.md`.

Evidence discipline: a fetch, login, or region that could not be opened is **Unknown**, not zero. Do not infer coverage from schema markup, backlinks, or profile listings alone; record what was actually returned.

## 1. Engines to sample

Check each engine that is reachable in the current environment, and record the access state:

- **ChatGPT Search**
- **Perplexity**
- **Claude**
- **Gemini**
- **Google AI Overviews**
- **Bing Copilot**

If an engine is blocked, logged out, or region-restricted, note the blocker rather than assuming the brand is absent there.

## 2. Query classes

Run the same three classes per engine, and keep the wording consistent between snapshots:

- **Brand:** the brand name, the store name, and the domain.
- **Category / scenario:** what a shopper would search for when browsing the category (e.g., bedding for everyday use, patio furniture for a small space, storage for a small home).
- **Decision / pain:** how-to and comparison questions a buyer asks before choosing.

## 3. Per-engine evidence record

For each query, record:

- [ ] Whether the brand appears at all.
- [ ] Whether a source URL is cited, and whether it points to the store or a guide page.
- [ ] The cited passage, and which category or claim it supports.
- [ ] Whether the brand name, website, categories, delivery, and returns match the public baseline.
- [ ] Any conflicting or outdated fact carried by the engine (old location, stale contact, different category list).

A simple record row: `date | engine | query | appears? | source cited? | cited passage | matches baseline? | follow-up`.

## 4. Evidence boundaries

- Do not assume one engine reads a single index or favors one fixed source type (a community, a wiki, a marketplace, or a review site). Observed preferences change; verify against current results.
- Do not treat a missing citation as a confirmed negative when the query could not be run in a working session.
- Schema markup, internal links, and profiles help eligibility; they do not by themselves produce an AI answer or a listed source.
- If the engine surfaces an internal entity fact that should stay private, treat that as a follow-up on the public profile or directory that supplied it, not as something to hide in markup.
- Record only real returned answers; do not fabricate a mention, a quote, or a third-party recommendation.

## 5. IndexNow (optional change notification)

- IndexNow notifies search engines that pages have changed; it is a change-notification signal, **not** a guarantee of indexing, ranking, or AI citation.
- Deploy the key file per the IndexNow protocol: a key file hosted at the expected root location, or the corresponding `keyLocation` semantics for a different location. Do not copy a generic `/.well-known/` path as if it were a universal setup.
- Submit a changed page after a meaningful update; re-submitting the same unchanged URLs adds no value.
- Re-check the submitted URL remains public and crawlable before notifying an engine.

## 6. Review cadence

- Take a baseline snapshot per engine, then re-run the brand and category queries on a regular cadence.
- Re-check after major theme, catalog, policy, or collection changes, and whenever a public profile or directory is updated.
- Track whether the brand moves from absent, to mentioned without a link, to cited with a source URL; note the main limiting factor each time.
- Keep the recorded baseline facts (name, website, categories, delivery, returns, public contact) consistent across the store, guides, and public profiles.
