---
# ─── Tokens (machine-readable) ─────────────────────────────────────────────
# Required minimum: `name` + a `primary` color. Add sections as the design needs
# them. Any custom key is valid — the linter accepts it. Bind related values with
# {path.to.token} references so the system is explicit, not a bag of constants.
version: alpha
name: <Design System Name>
description: <one line — the reference this system is anchored on>

colors:
  primary: "#000000"        # the one value the spec requires; everything else is optional
  # secondary: "#......"
  # neutral: "#......"
  # surface: "#......"
  # on-surface: "#......"

# typography:
#   headline-lg:
#     fontFamily: <Family>
#     fontSize: 32px
#     fontWeight: 600
#     lineHeight: 1.1
#     letterSpacing: -0.02em
#   body-md:
#     fontFamily: <Family>
#     fontSize: 16px
#     fontWeight: 400
#     lineHeight: 1.6

# spacing:
#   base: 16px
#   sm: 8px
#   md: 16px
#   lg: 32px

# rounded:
#   sm: 4px
#   md: 8px
#   full: 9999px

# components:
#   button-primary:
#     backgroundColor: "{colors.primary}"
#     textColor: "{colors.surface}"
#     rounded: "{rounded.md}"
#     padding: 12px
#   button-primary-hover:
#     backgroundColor: "{colors.secondary}"
---

<!--
  Prose (human-readable) — THIS is the design. Write it first; let tokens follow.
  Section order is fixed: Overview → Colors → Typography → Layout →
  Elevation & Depth → Shapes → Components → Do's and Don'ts. Omit any; never reorder.
  Add custom ## sections (Motion, Iconography, Voice) wherever the standard ones can't hold a rule.
  See AUTHORING.md for the technique.
-->

## Overview

<Name one specific reference object — a real era, place, publication, or
instrument — not a list of adjectives. State the audience and the emotional
response. A stranger should be able to sketch the product from this paragraph
alone. What this design is *not* arrives for free from a strong enough reference.>

## Colors

<A short statement of the color strategy, then one bullet per key color binding the
token by reference and naming its job AND what it must never do.>

- **Primary** {colors.primary} — <where it lives, and where it must never appear>.

## Typography

<The family/families and the principle behind the hierarchy. Trust modest size
steps; say so if you want restraint.>

## Layout

<The grid/spacing model and the rhythm. Name the base unit and how groups are formed.>

## Elevation & Depth

<How hierarchy is conveyed — tonal layers, borders, or shadows. Be specific about
how heavy depth is allowed to feel.>

## Shapes

<The corner/shape language and why it fits the reference.>

## Components

<Per-component guidance: states, variants, and how the tokens above compose into
real UI. Reference component tokens by name.>

## Do's and Don'ts

<Keep this short. Each Don't names a *why*, not just a rule. A long list is a sign
the Overview is too vague — fix the reference instead of patching here.>

- **Don't** <non-obvious trap specific to this system> — because <why>.
- **Do** <the restraint or scarcity rule that defines the design> — because <why>.
