# Examples

These examples use a worked property: 3 Bedroom Flat, Lekki Phase 1, a
for-sale apartment. Intake notes say: "3 bed, 3 bath, Lekki Phase 1,
gated estate, 24hr security, POP ceiling throughout, negotiable, agent
Tunde, WhatsApp 0803 xxx xxxx. Land size not given." No price was
supplied. Five photos were attached, all interior shots.

## Example 1: Missing required field (Critical)

**Field:** `price_amount`

**Good flag:**
> **Severity:** Critical **Type:** Missing Required Field
> **Reason:** No price is present anywhere in the intake notes. Every
> platform draft needs a price and none can be generated without one.
> **Next step:** Confirm the asking price with the listing agent before
> drafting proceeds for this property.
> **Corrected version:** Not available, requires operator input.

**Bad flag (do not do this):**
> Price seems to be missing, might want to add one at some point.

This violates Rule 2 (no exact field cited) and Rule 5 (a missing
required field is never anything less than Critical).

## Example 2: Format overrun, a real requirement not a preference

**Good flag:**
> **Severity:** Medium **Type:** Format Overrun
> **Reason:** The drafted Instagram caption runs to 340 words, above the
> 150 to 300 word target in the platform format specs.
> **Next step:** Confirm whether the operator wants the caption trimmed
> or is comfortable exceeding the target for this listing.
> **Corrected version:** [shortened caption using only facts already in
> the draft, removing repeated amenity mentions]

**Bad flag (do not do this):**
> This caption is too long, Instagram captions should always be short.

The bad version states a made-up universal rule instead of citing the
actual target in `reference/apex-haven-listing-checklist.md`, and gives
no specific fix. Violates Rules 2 and 6.

## Example 3: Missing element, distinguished from a red flag

**Good flag:**
> **Severity:** Low **Type:** Missing Required Field
> **Reason:** `land_size_sqm` is not given. This is optional per the
> schema, so it does not block drafting, but PropertyPro listings
> typically include it when available.
> **Next step:** Ask the agent if land size is known; if not, proceed
> without it.
> **Corrected version:** Not applicable, this is an optional field.

**Bad flag (do not do this):**
> The agent left out the land size, which is suspicious for a listing
> this large.

The bad version assigns motive the intake notes don't support. Violates
Rule 16 (careful language).

## Example 4: Ambiguity, distinguished from an automatic violation

**Good flag:**
> **Severity:** Medium **Type:** Ambiguous Detail
> **Reason:** The notes say "negotiable" for price but do not say
> whether that applies to the asking price stated here or an unstated
> range. `price_negotiable` can be set true, but the draft should not
> imply a specific discount amount.
> **Next step:** Confirm with the agent whether "negotiable" should
> appear in the public captions or only be known internally.
> **Corrected version:** Not available, requires operator input on how
> "negotiable" should be surfaced.

**Bad flag (do not do this):**
> The word "negotiable" means the seller is desperate, this should be
> flagged as a red flag.

The bad version treats a single word as automatically meaningful instead
of surfacing it as a genuine ambiguity. Violates Rule 9.

## Example 5: Tone violation, an asymmetric case

**Good flag:**
> **Severity:** High **Type:** Tone Violation
> **Reason:** The draft description uses "24hr security" without
> glossing what that means for a diaspora reader unfamiliar with typical
> Lagos estate security arrangements, and the drafted PropertyPro copy
> contains an em dash in "gated estate -- 24hr security."
> **Next step:** Confirm the operator is comfortable with the added
> gloss, or wants it phrased differently.
> **Corrected version:** "The estate has 24-hour on-site security staff,
> a standard feature for gated developments in this part of Lagos."

**Bad flag (do not do this):**
> The description doesn't sound premium enough.

The bad version gives no sourced reason and no fixable action. Violates
Rules 2 and 6.

## Example 6: Balanced feedback, not generic praise

**Good strength note:**
> The intake notes and photos consistently support "POP ceiling
> throughout" as a genuine finish detail, visible in three of the five
> supplied photos. This is a specific, verifiable feature worth leading
> with in the PropertyPro description.

**Bad strength note (do not do this):**
> Overall this is a great property that diaspora buyers will love.

The bad version is generic praise with nothing sourced to the intake
material. Violates Rule 15.
