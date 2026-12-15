# Audit Report Template

Reusable report structure for a product-layer or site-layer SEO/GEO audit. It pairs with `checklists/product-geo-audit.md` and `checklists/geo-ai-visibility.md`; use the same evidence discipline: unseen or unreadable fields are Unknown, never presented as fact.

## 1. Audit metadata

Record up front, before findings:

| Field | Value |
| --- | --- |
| URL | |
| Page type | product / collection / home / article / policy |
| Platform | Shopify Online Store 2.0 |
| Market | |
| Language / locale | en / USD / America/Los_Angeles |
| Audit date | ISO 8601 date |
| Sources inspected | rendered HTML, source, crawl, screenshot, schema, performance (mark which) |
| Open unknowns | list every material unknown; do not assume it is normal |

## 2. Conclusion

- **AI Visibility:** Strong / Medium / Weak
- Main limiting factor: one sentence naming the biggest blocker to discoverability or recommendation accuracy.

## 3. Findings

Group each finding into exactly one classification: **Must Fix**, **Confirm Before Editing**, **Recommended Optimization**, **Backend Check**.

For every finding record:

| Field | Description |
| --- | --- |
| ID | short stable reference (e.g., P-01) |
| Problem | what is wrong or missing, in plain terms |
| Evidence | the field, fact, or source actually read; quote or name it |
| Impact | why it matters to understanding, eligibility, or recommendation |
| Proposed fix | exact change or the confirmation task needed |
| Confidence | Confirmed / Likely / Hypothesis |
| Falsifiability | what evidence would prove this judgment wrong |
| Leading indicator | what to monitor after the fix |
| Dependency | what blocks the change, if anything (Critical/High) |
| Edit location | file/section/field where the change lands |

### Finding record template

```text
ID: P-01
Classification: Must Fix
Problem:
Evidence:
Impact:
Proposed fix:
Confidence: Confirmed | Likely | Hypothesis
Falsifiability:
Leading indicator:
Dependency:
Edit location:
```

## 4. Boundaries and evidence discipline

- Do not report readiness as measured AI visibility. Actual AI-answer evidence must record query, model, market, language, and run date.
- Do not forecast traffic, ranking, citation, conversion, or sales. When a metric was not measured, mark it "not measured" and name the check needed.
- Evidence states: **Verified** (read and confirmed), **Gap** (missing/wrong/conflicting/improvable), **Unknown** (insufficient to judge). Not seen does not mean compliant; Unknown is not listed under Verified.
- Never fabricate GTIN, ratings, reviews, sales, scale, certifications, or expert quotes. Omit a field when the fact does not exist rather than leaving a placeholder or inventing a value.
- Route backend or unreadable fields to a Backend Check with the note "Unable to read; not confirmed as normal."
- After any fix, re-validate the markup and internal links; record the action taken and the follow-up check.
