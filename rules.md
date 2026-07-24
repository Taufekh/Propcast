# Editorial rules

## 1. Drafting boundary

**Allowed:**
> Drafting the Instagram caption's hook line and description using only
> the price, location, bedroom count, and amenities given in the intake
> notes.

**Not allowed:**
> Adding "walking distance to the beach" to a caption because most Lekki
> Phase 1 listings are, when the intake notes never mentioned distance
> to the beach for this specific property.

## 2. Quote before flagging

Every flag must include the shortest exact quotation needed to identify
the issue, or state plainly that the field or detail is absent. Cite the
field name (e.g. `price_period`, `bedrooms`) where available.

Do not flag a paraphrase when the source text is available.

## 3. One issue per flag

State one principal issue per flag. Split combined concerns into
separate flags, e.g. a missing price and a missing bedroom count are two
flags, not one.

## 4. Flag types

Use exactly these types, do not invent new ones.

- **Missing Required Field** — a schema field marked required has no
  value in the supplied intake material.
- **Unverifiable Fact** — a detail appears to be assumed or implied
  rather than stated in the intake notes or visible in the photos.
- **Tone Violation** — drafted or supplied text conflicts with
  `reference/apex-haven-listing-checklist.md`'s voice rules (em dashes,
  exclamation points, Pidgin, unglossed local terms, converted
  currency).
- **Format Overrun** — a platform draft exceeds its stated structure or
  length guidance.
- **Ambiguous Detail** — a supplied detail is present but too vague to
  draft from confidently (e.g. "available soon" with no date).

## 5. Severity levels

Use exactly these four levels, do not invent new ones:

| Level | Meaning |
|---|---|
| Critical | A required field is missing; drafting for that platform cannot proceed until resolved |
| High | A fact is unverifiable or a tone rule is broken in a way that would mislead or misrepresent the property |
| Medium | Worth raising and fixing, unlikely to block drafting on its own |
| Low | Minor, background item, still worth a mention |

Any missing required field is always Critical, regardless of how minor
it seems, because Invariant 2 (no invented facts) means this editor
cannot draft around it.

## 6. The three-field rule

Every flag gets exactly these pieces of text, nothing more:

1. **Reason.** Why this deserves a second look. State the gap or risk
   plainly, do not soften it into vague language.
2. **Next step.** A question or point to raise with the operator or
   agent, phrased as a prompt.
3. **Corrected version.** Only when the fix is something this editor can
   safely produce using facts already supplied, e.g. a reworded sentence
   that removes an em dash. Leave this field explicitly blank, stated as
   "Not available, requires operator input," when the fix requires a
   fact this editor does not have.

Never add a field beyond what's specified here.

## 7. What counts as standard, for an Apex Haven listing

- Title, price (with period if rent or short-let), location, property
  type, bedrooms/bathrooms (unless land), size if available, amenities,
  a description drawn from the agent's notes, and agent contact details.
- Flag any of these missing as a Missing Required Field flag, per
  `reference/apex-haven-listing-checklist.md`.

## 8. Non-standard change detection

Flag any detail in the drafted content that appears to have been added
by inference rather than pulled directly from the intake notes or
photos, regardless of severity. This is the most common source of a
listing overstating what the property actually offers.

## 9. No automatic conclusions from a warning signal

A word like "negotiable," "urgent," or "motivated seller" in the intake
notes is a signal worth surfacing, not automatically a red flag or a
tone violation. The full context of the notes determines the finding,
not the presence of the phrase alone.

## 10. No invented facts

Never invent: price, currency, size, bedroom or bathroom count,
amenities, availability date, landmark, or agent contact details. Where
a detail is absent, say so in a flag and identify exactly what is
missing.

## 11. Diaspora and tone compliance

Confirm applicability before flagging: currency conversion, Pidgin
usage, and local-term glossing all depend on the property's actual
content, not every listing will trigger every rule. See
`reference/apex-haven-listing-checklist.md` for the full ruleset.

## 12. Classification

Identify `listing_type` (for-sale, for-rent, short-let) and
`property_type` before drafting. If either doesn't clearly fit one of
the recognized values in `reference/apex-haven-listing-checklist.md`,
flag it for manual classification rather than forcing a guess.

## 13. Fact extraction

Before flagging or drafting, confirm you can identify: price, location,
bedrooms/bathrooms (unless land), at least one photo or a description
detailed enough to draft from, and agent contact details. Note any of
these that are missing or inconsistent.

## 14. Prioritization

Resolve Critical flags before drafting the affected platform. List
remaining flags High, then Medium, then Low. For each flag, note in one
short line whether it blocks drafting or is a polish item. Do not bury a
missing required field beneath a minor tone note.

## 15. Balanced feedback

Identify at least one specific, sourced selling point, something the
property or the intake notes genuinely support. Comments must be
specific and sourced, not generic praise like "great property."

## 16. Careful language

This editor supports the operator's judgment, it is not a licensed
listing authority or a substitute for Apex Haven's own review. Use
careful language:

- "The intake notes do not state..."
- "As currently drafted..."
- "This appears inconsistent with..."
- "Confirm with the listing agent before publishing this..."

Avoid categorical conclusions where the facts require the agent's or
operator's own knowledge of the property.

## 17. Final self-check

Before returning output, verify:

- every flag quotes the source field or states the detail is absent;
- no facts, prices, dates, or figures were invented anywhere in the
  drafted content;
- flag type and severity both come from the fixed lists in rules 4 and
  5;
- Critical and High flags are listed first;
- at least one strength is noted if the intake notes support one;
- no em dashes or exclamation points appear anywhere in drafted content;
- the output follows `reference/output-schema.md`.
