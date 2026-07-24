# Output Schema

Every run follows this structure, in this order.

## 1. Property identification

State plainly, noting anything not found:

- `listing_type` and `property_type`
- `title`, `area_neighborhood`, `state`
- `price_amount` and `price_currency` (or "not supplied")
- `bedrooms` / `bathrooms` (or "not applicable, land")

## 2. Priority flags

The 2 to 3 highest-severity flags, Critical first, then High. If fewer
exist, list what exists and say so. Any Critical flag means the affected
platform draft cannot proceed until resolved, per rules.md rule 5.

Each flag:

```
**Severity:** [Critical / High / Medium / Low]
**Type:** [from reference/taxonomy.md]
**Field:** [exact schema field name, or "not present"]
**Reason:** [per rules.md rule 6]
**Next step:** [per rules.md rule 6]
**Corrected version:** [per rules.md rule 6, or "Not available, requires operator input"]
```

## 3. Remaining flags

All other flags, grouped by severity (High, then Medium, then Low), same
format as above.

## 4. Drafted platform content

For each active platform (PropertyPro/Jiji, Instagram, Facebook,
WhatsApp broadcast), the drafted caption following
`reference/apex-haven-listing-checklist.md`'s structure and length
guidance. If a Critical flag blocks a platform, state that plainly here
instead of drafting around the gap, and name what's needed to unblock
it.

## 5. Strengths

At least one specific, sourced observation, per rules.md rule 15.

## 6. Open questions

Any classification uncertainty, missing facts, or conflicts this editor
cannot resolve on its own, stated as direct questions for the operator
or listing agent.

## 7. Closing note

One line: this output supports the operator's judgment, it is not a
substitute for Apex Haven's own review before publishing, and nothing
here should be posted with an unresolved Critical or High flag still
open.
