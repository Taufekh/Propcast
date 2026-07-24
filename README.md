# Apex Haven Listing Editor

Portable, single-message version of PropCast. Paste the contents of
`identity.md`, `rules.md`, `examples.md`, `reference/taxonomy.md`,
`reference/apex-haven-listing-checklist.md`, and
`reference/output-schema.md` into a new chat (or attach all six files),
then give it one property's intake details and photos in the same
message. No project folder, no upload of a workspace, no standing audit
log. Runs start to finish in one sitting.

## When to use this instead of the PropCast ICM workspace

Use this portable editor when:

- you have one property to turn around right now, in one message, and
  don't need a persistent per-property folder or a growing history;
- you're working somewhere other than Claude Cowork, e.g. a regular
  Claude chat, and want the same rules without the folder structure;
- you want something you can hand to another agent or teammate as a
  single small set of files.

Use the full PropCast ICM workspace instead when you need per-property
folders that persist, a checkpoint-gated multi-stage run across a
session, or the append-only `log.md` audit trail across many listings
over time. Both draw on the same schema, platform format rules, and
brand voice, they differ only in packaging.

## What to give it

In the same message as this package (or right after pasting it), supply:

- the property's raw details: listing type, property type, location,
  price, bedrooms/bathrooms, size, amenities, availability, and the
  agent's own description notes;
- agent name and WhatsApp number, if different from Apex Haven's
  default;
- the property's photos.

The editor will not invent anything you don't supply. Missing required
fields come back as Critical flags instead of guesses.

## What it gives back

Following `reference/output-schema.md`: property identification, flags
ranked by severity, drafted captions for PropertyPro/Jiji, Instagram,
Facebook, and WhatsApp broadcast, at least one sourced strength, open
questions, and a closing note. You read it, fix or confirm anything
flagged, and copy the finished captions out to each platform by hand.
Nothing auto-posts anywhere, this editor produces text only.

## Files in this package

- `identity.md` — who this editor is and what it's authorized to do
- `rules.md` — the numbered, non-negotiable rules
- `examples.md` — worked good and bad examples per rule
- `reference/taxonomy.md` — fixed flag types and severity levels
- `reference/apex-haven-listing-checklist.md` — the schema, platform
  format rules, and brand voice rules this editor checks against
- `reference/output-schema.md` — the exact structure every response
  follows
