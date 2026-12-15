# Product GEO / AI Commerce Audit Checklist

Product-layer audit for how well a single Shopify item is understood, retrievable, and recommendable to AI systems (ChatGPT Shopping, AI shopping agents, Perplexity, Google AI Overviews) and search crawlers. This complements the site-level `geo-ai-visibility.md`; do not mix the two layers.

Evidence discipline: an item you could not read is **not** confirmed compliant. Mark unseen/unreadable fields as Unknown and route them to a backend check; never present inference as fact, and never fabricate attributes, materials, specs, use cases, claims, certifications, or GTINs to cover popular queries.

## 1. Core GEO model

Internally reason as: **Feature → Meaning → Shopping Intent**.

- **Feature:** what the item verifiably has or does.
- **Meaning:** what that fact means to a shopper.
- **Shopping Intent:** how a shopper may express the related need.

Test every recommendation with:

> This product is especially relevant for shoppers looking for `_____` because `_____`.

Every material claim that fills the blank must be supported by product evidence. If a recommendation leans mainly on model inference, record it as a GEO gap rather than a fact.

## 2. Four-layer audit

Work through all four layers; keep the full reasoning chain internal unless the storefront owner asks for it.

### 2.1 Eligibility (can the item enter the candidate pool)

- [ ] Product status and publication to the intended sales channels.
- [ ] Not unlisted, hidden, or removed from catalog visibility.
- [ ] Important variants are sale-ready and available where the item should be buyable.
- [ ] Inventory settings do not unexpectedly remove sale readiness.
- [ ] Any catalog/agentic-storefront access or visibility flag is checked in the backend.

Do not use a fixed inventory-count threshold.

### 2.2 Product Understanding (can machines read the item accurately)

- [ ] Category / product type / vendor are present and use Shopify standard values.
- [ ] Variant options, materials, dimensions/size, what's included, and care instructions are structured and consistent.
- [ ] Category-specific facts (fit, stretch, capacity, compatibility) are stated where relevant.
- [ ] GTIN/barcode is present only when a legitimate one exists; otherwise left blank.
- [ ] Images cover the item; variant-image assignments and alt text are consistent.
- [ ] Facts are clear, accurate, complete enough, and mutually consistent.

Do not recommend changing the product category unless it is clearly wrong.

### 2.3 Query Matching (are real shopping needs covered naturally)

Derive only the most relevant needs across six query classes:

- **Category:** what the shopper wants to buy.
- **Scenario:** where or how the item will be used.
- **Occasion:** the event or moment.
- **Style:** the desired aesthetic.
- **Value / differentiation:** why this item may be chosen.
- **Concern / filtering:** a constraint, risk, or objection.

Check whether supported needs are covered naturally by: title, product type, tags, category/metafields, description, SEO title, meta description, FAQ, and images + alt text.

### 2.4 Recommendation Readiness (does the data give an AI a factual reason to recommend)

- [ ] Clear differentiation is stated, not assumed.
- [ ] Primary scenarios are explicit and evidence-backed.
- [ ] Style judgments have supporting evidence.
- [ ] Specific purchase reasons are given, not vague marketing.
- [ ] Important specifications are complete.
- [ ] High-probability concerns are answered.
- [ ] Explicit limitations are stated where relevant.
- [ ] The description opening states what the item is, its main differentiator, and which supported needs it serves.

## 3. Evidence states

Assign every inspected item exactly one state:

- **Verified:** a reliable field or product fact was actually read and confirmed correct.
- **Gap:** the field is missing, wrong, incomplete, internally conflicting, based on an unsupported claim, or clearly improvable for AI understanding/recommendation.
- **Unknown:** the page, screenshot, permissions, source, or tool state is insufficient to judge.

Rules: not seen does not mean compliant; Unknown must not be listed under Verified; inference must not be presented as fact; a collapsed/unloaded/inaccessible field goes to Backend Checks with the note "Unable to read; not confirmed as normal."

## 4. Finding classification

Classify every finding into exactly one section:

- **Must Fix:** wrong fields, conflicting data, unsupported claims, settings that may affect sale readiness or catalog visibility, information likely to mislead understanding or recommendation.
- **Confirm Before Editing:** important objective facts still unknown — material/composition, dimensions/weight, lining, stretch/transparency, care instructions, manufacturing process, what's included.
- **Recommended Optimization:** current information is not false, but a concrete change could strengthen query matching, scenario understanding, differentiation, recommendation reasons, or readability.
- **Backend Check:** important settings or unread fields that cannot be confirmed on the current product view — catalog access, hidden flag, channel publication, inventory sync, variant status, any field collapsed/inaccessible/out of permission.

If no finding qualifies for a section, use a natural empty-state wording rather than lowering the standard to fill it.

## 5. Repair contract

Every finding completes the chain: **Problem → Exact change → Final value or confirmation task → Edit location**.

For each finding also record: **Confidence** (Confirmed / Likely / Hypothesis), **Falsifiability** (what evidence would prove the judgment wrong), and **Leading Indicator** (what to monitor after the fix). For Critical/High findings, note the dependency that blocks the change.

- **Directly editable content:** when evidence supports an edit, provide the complete final value in a fenced code block (title, product type, full tags string, SEO title, meta description, replacement description, complete FAQ entries, recommended metafield values, recommended alt text). Do not return fragments or abstract advice like "optimize the description."
- **Facts requiring confirmation:** state exactly what to confirm, the source to consult (supplier, packaging, test report, tech sheet), why it matters, and which fields to update after confirmation. Do not choose an unverified fact for the merchant.
- **Backend configuration:** state where to check, the normal target state, what to do if abnormal, and how to verify the change.
- **Effort estimate:** give a rough planning estimate (e.g., about 1–2 minutes, about 5 minutes, waiting time depends on the supplier). Never imply false precision.

## 6. Field-specific rules

### Tags
Add supported meaning not already carried by the title; prioritize occasion, scenario/location, functional/attribute, style/value. Tag quality matters more than tag count. For tag changes, show Keep / Delete-or-merge / Add analysis, then the copy-ready final tag string.

### Title, SEO title, meta description
Provide the complete replacement in a fenced code block; do not recommend merely adding a category or scenario term. Do not describe an SEO suggestion as a confirmed AI catalog ranking rule.

### Description
State the exact edit location and whether to delete, replace, or add; provide complete copy-ready text. The opening should answer, when supported: what the item is, its primary differentiator, which need or scenario it serves.

### FAQ
For verified facts, provide complete Q&A copy. For an unknown fact, mark "Merchant confirmation required: specific fact." Never generate a favorable but unverified answer.

### Metafields
Prefer Shopify standard or predefined values; do not fill a field with an inaccurate value merely for completeness.

### GTIN / barcode
Never fabricate a GTIN. Do not substitute `N/A`, `NONE`, `0`, random digits, or SKU. When no legitimate GTIN exists, blank is safer than false data.

### Images and alt text
Treat images as evidence only for directly visible characteristics. Check image coverage, variant-image consistency, and alt text. Do not infer hidden construction, material composition, performance, or included items from an image.

### Cross-field consistency
Cross-check title, description, category, product type, tags, metafields, variants, materials, what's included, images, SEO fields, and FAQ. Less information that is consistent beats many conflicting fields.

## 7. Inspection depth and stop rule

First run a basic check across all four layers. Do not automatically exhaust every variant, image, sales channel, catalog query, or public structured-data surface. Deepen only when fields conflict, a claim lacks evidence, variant price/inventory/image/naming is inconsistent, sale readiness or channel visibility is uncertain, an important fact cannot be confirmed, current evidence cannot determine whether a change is mandatory, or further evidence could directly change the repair. Stop as soon as existing evidence supports a reliable repair and more inspection would not change the next action.

## 8. Delivery contract

Record audit metadata up front: URL, page type, platform, market, language, audit date, and the sources inspected (rendered HTML, source, crawl, screenshot, schema, performance). List every material unknown rather than assuming it is normal.

Report in this order:

1. **Audit conclusion:** 1–2 sentences on the main problem and whether a key visibility/recommendation-accuracy risk exists. State **AI Visibility: Strong / Medium / Weak** plus one sentence naming the main limiting factor.
2. **Verified:** every field actually read and confirmed (field name + short status); do not list only a few positive examples.
3. **Must Fix.**
4. **Confirm Before Editing.**
5. **Recommended Optimizations.**
6. **Backend Checks.**

Do not show the full six-class query derivation, a query-coverage table, detailed Feature→Meaning→Intent analysis, long platform-mechanism explanations, or tool-operation narration. Explain each issue completely once.

Do not report readiness as measured AI visibility. Actual AI-answer evidence must record query, model, market, language, and run date. Do not forecast traffic, ranking, citation, conversion, or sales; when a metric was not measured, mark it "not measured" and name the check needed.
