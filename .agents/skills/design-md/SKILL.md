---
name: design-md
description: >
  Author, validate, apply, and evolve a DESIGN.md design system. Use whenever
  a task involves creating or editing a DESIGN.md / DESIGN file, translating a
  brand or visual identity into design tokens, building UI that must follow a
  design system, exporting tokens to Tailwind/DTCG, or reviewing a design-system
  change. The hands and eyes are the `@google/design.md` CLI (lint, diff,
  export, spec); the discipline is prose-first authoring.
---

# DESIGN.md Skill

DESIGN.md is a single plain-text file that gives a coding agent a persistent,
structured understanding of a visual identity. It has two layers:

1. **YAML front matter** — machine-readable design *tokens* (the normative values).
2. **Markdown body** — human-readable design *rationale* (the prose that says *why*).

**The prose is the design. The tokens are context for the prose.** A precise
value with no reason behind it produces generic output; a specific reference
("a 1970s graduate lecture handout from an old university") produces a coherent
one. Optimize for clarity of intent first, precision of values second.

This skill covers the full lifecycle. Read the bundled references when you reach
the matching phase — do not load them all up front:

| When you are… | Read |
|---|---|
| Writing/refining the prose and choosing references | `AUTHORING.md` |
| Deciding *when* to create/evolve a DESIGN.md, review gates, CI | `PROTOCOL.md` |
| Starting a brand-new file | `templates/DESIGN.template.md` |

---

## The CLI is your hands and eyes

The `@google/design.md` CLI is agent-first: JSON output by default, structured
findings, deterministic exit codes. Never eyeball a DESIGN.md when the CLI can
tell you the truth. Run it from the repo (`npx`) — no global install needed.

```bash
npx @google/design.md lint DESIGN.md          # validate structure + tokens (JSON)
npx @google/design.md diff OLD.md NEW.md       # token + regression delta between versions
npx @google/design.md export --format css-tailwind DESIGN.md   # emit @theme block
npx @google/design.md spec --rules             # print the canonical spec + active rules
```

| Command | Use it to | Exit `1` when |
|---|---|---|
| `lint <file>` | Validate before committing or applying. Parses tokens, resolves `{references}`, checks WCAG contrast. | any `error` finding |
| `diff <before> <after>` | Prove an edit didn't regress; summarize token churn for a review. | a regression is detected |
| `export --format <fmt>` | Hand tokens to the build. `css-tailwind` (v4 `@theme`), `json-tailwind` (v3 `theme.extend`), `dtcg` (W3C tokens.json). | — |
| `spec [--rules]` | Refresh your memory of the format or inject it into a prompt. **Run this if unsure about the current schema** rather than guessing. | — |

All commands accept `-` for stdin (`cat DESIGN.md | npx @google/design.md lint -`).
Programmatic use: `import { lint } from '@google/design.md/linter'`.

> **Working inside this repo (unpublished):** run the CLI from source instead of
> npx — `bun run src/index.ts <command>` from `packages/cli/` (e.g.
> `bun run src/index.ts lint ../../DESIGN.md`). Same subcommands and output.

> **Windows / npm scripts:** use the `designmd` bin alias, not `design.md` — the
> `.md` suffix confuses Windows file association. If `npm install` reports
> `ENOVERSIONS`, the registry isn't pointed at `registry.npmjs.org`.

---

## The loop

Whatever the task — new file, edit, or applying a system to code — run this loop.
It is the contract; the phases below expand each step.

```
INTENT → TOKENS → lint → APPLY → diff → COMMIT
   ↑_______________________________________│  (evolve)
```

### 1. INTENT — write the prose first

Open with the **Overview**. Name a specific reference object, not a pile of
adjectives. "Modern, clean, premium" describes a region; "a contemporary art-gallery
wall label" describes a point. Establish audience, the emotional response, and what
this design is *not*. Everything downstream inherits from this paragraph.
→ Full technique in `AUTHORING.md`.

### 2. TOKENS — derive values from the prose

Add front matter only for what the prose has justified. Required minimum: a
`name` and a `primary` color. Then `typography`, `spacing`, `rounded`,
`components` as the design needs them. Each section's prose explains its tokens
by descriptive name and binds them with `{path.to.token}` references so the
relationships are explicit (e.g. a button's `backgroundColor: "{colors.tertiary}"`).

Section order is fixed (omit any, but never reorder):

```
Overview → Colors → Typography → Layout → Elevation & Depth → Shapes → Components → Do's and Don'ts
```

The format is open: any custom section (`## Motion`, `## Iconography`) and any
custom token key is valid and the linter will accept it. Standardize where
consistency helps; invent where flexibility helps more.

### 3. lint — let the tool find the breaks

```bash
npx @google/design.md lint DESIGN.md
```

Drive `errors` to **0** before applying anything. Treat warnings as a worklist:

| Finding | Severity | Fix |
|---|---|---|
| `broken-ref` | error | A `{reference}` points at a token that doesn't exist. Define it or fix the path. |
| `unknown-key` | warning | A top-level key looks like a typo (`colours:` → `colors:`). Rename it. Genuine custom keys stay silent. |
| `contrast-ratio` | warning | A component's text/background pair is below WCAG AA (4.5:1). Adjust a color or document the exception. |
| `missing-primary` / `missing-typography` | warning | Agents will auto-generate these — define them explicitly to stay in control. |
| `orphaned-tokens` | warning | A color is defined but never referenced. Wire it into a component or drop it. |
| `section-order` | warning | Sections are out of canonical order. Reorder. |
| `token-summary` / `missing-sections` | info | Awareness only. |

### 4. APPLY — render code that obeys the system

When building UI from a DESIGN.md:
- **Tokens are the source of truth, prose is the tiebreaker.** When a value isn't
  specified, decide the way the Overview's reference would.
- Don't hardcode hex/px that a token already names — `export` the tokens and
  consume the generated `@theme` / Tailwind config / `tokens.json` instead.
- Honor the **Do's and Don'ts** as hard constraints, and the negative constraints
  implied by the reference (a lecture handout doesn't glow or use gradients).
- Keep one font family at modest size steps unless the prose says otherwise; trust
  small contrast ratios over dramatic ones.

### 5. diff — prove you didn't regress

For any edit to an existing system, capture the before, then:

```bash
npx @google/design.md diff DESIGN.before.md DESIGN.md
```

Surface the token added/removed/modified summary in the change description.
A non-zero exit means you introduced more errors/warnings than you started with —
resolve before committing.

### 6. COMMIT / evolve

A DESIGN.md is a living source of truth, not a one-time artifact. Commit it with
the code it governs. When intent changes, return to step 1 — the prose changes
first, the tokens follow. See `PROTOCOL.md` for review gates, versioning, and
multi-agent handoff.

---

## Guardrails

- **Never invent schema.** If unsure whether a key/section is valid, run
  `npx @google/design.md spec` instead of guessing.
- **Never let prose and tokens drift.** If the prose says "single accent used only
  in diagrams" but a button uses it, one of them is wrong — reconcile, don't ship both.
- **Never ship `error` findings.** Warnings can be a documented trade-off; errors mean
  the file is structurally broken for every downstream consumer.
- **Don't pad the Don'ts.** A long rambling Don'ts list signals the reference was too
  vague to carry its own constraints. Fix the Overview instead.
- **Tokens are context, not commands.** Don't try to re-encode CSS/Tailwind semantics
  in tokens; name values and let the prose and the build tools do their jobs.
