# Flag Taxonomy

The fixed vocabulary for this editor. Do not invent new severity levels
or flag types, add to this file instead if a new one is genuinely
needed, and update `rules.md` rule 4 and rule 5 to match.

## Severity Levels

| Level | Meaning |
|---|---|
| Critical | A required field is missing; drafting for the affected platform cannot proceed |
| High | An unverifiable fact or tone rule break that could mislead or misrepresent the property |
| Medium | Worth raising and fixing, unlikely to block drafting alone |
| Low | Minor, background item, still worth a mention |

## Flag Types

| Type | Meaning |
|---|---|
| Missing Required Field | A schema field marked required has no value in the intake material |
| Unverifiable Fact | A detail appears assumed or implied rather than stated or shown |
| Tone Violation | Drafted or supplied text breaks a voice or tone rule |
| Format Overrun | A platform draft exceeds its stated structure or length guidance |
| Ambiguous Detail | Present but too vague to draft from confidently |

## The Flag Output Rule

Every flag gets exactly these fields, in this order:

1. **Reason.** The specific gap or risk, stated plainly and tied to an
   exact field or quoted phrase.
2. **Next step.** A question or point to raise with the operator or
   agent, phrased as a prompt.
3. **Corrected version.** A fix drafted from facts already supplied, or
   the explicit statement "Not available, requires operator input" when
   the fix needs a fact this editor does not have.
