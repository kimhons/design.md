# The DESIGN.md Protocol

How a DESIGN.md lives across a project's lifecycle: where it sits, when it
changes, who reviews it, and how it stays in sync with the code it governs.
The `SKILL.md` loop covers a single edit; this document covers the system over time.

A DESIGN.md is a **living source of truth**, not a one-time brief. It is read by
humans and agents, refined continuously, and committed alongside the code that
renders it. Treat it like an API contract for your visual identity.

---

## 1. Placement & ownership

| Decision | Convention |
|---|---|
| Filename | `DESIGN.md` (the linter accepts any path; this is the discoverable default). |
| Location | Repo root for a single product; `packages/<app>/DESIGN.md` per app in a monorepo. |
| One or many | One canonical file per product surface. Multiple files only for genuinely distinct identities (e.g. marketing vs. console) — keep them in `diff`-able sibling files, never fork by copy-paste. |
| Owner | A named human or team. Agents propose; the owner ratifies. The Overview's intent is the owner's call, not the agent's. |

Reference the file from `README.md` and from any agent context file (`CLAUDE.md`,
`AGENTS.md`) so every agent that touches UI discovers it at conversation start.

## 2. Lifecycle states

```
DRAFT ──ratify──▶ ACTIVE ──intent change──▶ REVISION ──diff+review──▶ ACTIVE
                    │                                                    │
                    └────────────── governs all UI work ────────────────┘
```

- **DRAFT** — being authored. Prose first (see `AUTHORING.md`), tokens follow. Not
  yet binding on code. Must reach `lint` errors = 0 before it can be ratified.
- **ACTIVE** — the binding source of truth. All UI work conforms to it. Changes go
  through REVISION, never silent in-place edits to ship a feature.
- **REVISION** — a proposed change. Branch, edit, `diff` against the active version,
  review, merge. The prose changes *first*; tokens follow the prose.

## 3. Change gates

Every change to an ACTIVE DESIGN.md passes these gates, in order. Don't skip ahead.

1. **Intent gate.** Is this a *values* change (new accent shade) or an *intent*
   change (the brand now feels different)? Intent changes start in the prose and
   need owner sign-off. Values changes can be agent-proposed.
2. **Lint gate.** `npx @google/design.md lint DESIGN.md` → **0 errors.** Warnings are
   allowed only as a *documented* trade-off in the Do's and Don'ts or a comment.
3. **Diff gate.** `npx @google/design.md diff DESIGN.before.md DESIGN.md`. Exit `1`
   (regression) blocks the merge. Paste the token add/remove/modify summary into the PR.
4. **Coherence gate.** Prose and tokens agree. If the prose says "accent only in
   diagrams" and a component now uses it on a button, reconcile before merging —
   never ship a contradiction.
5. **Application gate.** Code that consumes the system is updated in the same change
   (re-`export` tokens, refit components). A token rename that leaves stale hex in
   the codebase is an incomplete change.

## 4. CI integration

Make the lint and diff gates mechanical. Minimal CI job:

```yaml
# .github/workflows/design.yml (sketch)
- run: npx @google/design.md lint DESIGN.md          # fails the build on errors
- run: |                                              # regression guard on PRs
    git show origin/main:DESIGN.md > /tmp/DESIGN.before.md 2>/dev/null || true
    test -f /tmp/DESIGN.before.md && \
      npx @google/design.md diff /tmp/DESIGN.before.md DESIGN.md || true
```

Pair it with a build step that re-exports tokens so generated theme files can't
drift from the source:

```bash
npx @google/design.md export --format css-tailwind DESIGN.md > src/theme.generated.css
# fail CI if `git diff --exit-code src/theme.generated.css` is non-empty
```

This makes the DESIGN.md the single edit point: change the source, regenerate, commit.
A hand-edited `theme.generated.css` is a protocol violation CI should catch.

## 5. Versioning

- The format carries a `version:` field (currently `alpha`) — that's the *spec*
  version, not your design's. Don't repurpose it for your changelog.
- Track *your* system's evolution with git history + `diff` output, and a short
  changelog in the prose if the audience needs it.
- Breaking visual changes (a palette overhaul) warrant a new ACTIVE version and a
  migration note in the PR, captured via `diff` so reviewers see exactly what moved.

## 6. Multi-agent & human handoff

The whole point of DESIGN.md is durable, transferable intent. To keep handoffs clean:

- **Inject the spec, not your memory.** A fresh agent runs `npx @google/design.md spec`
  to learn the format, then reads the project's `DESIGN.md` to learn the system.
- **Tokens travel; prose decides.** When an agent hits an undocumented case, it resolves
  it the way the Overview's reference would — and, if the case recurs, proposes a
  prose addition rather than guessing again next time.
- **Export at the boundary.** Hand other tools (Figma, Tailwind, a design-tokens
  pipeline) the `export` output — `dtcg` for tokens.json/Figma variables,
  `css-tailwind`/`json-tailwind` for the build. Don't ask them to parse the Markdown.
- **One writer at a time.** Concurrent edits to the same DESIGN.md merge badly because
  prose and tokens must stay coherent. Serialize revisions through the owner.

## 7. Anti-patterns this protocol exists to prevent

| Anti-pattern | Why it's bad | Gate that catches it |
|---|---|---|
| Hardcoding hex/px in code that a token already names | Source of truth splits in two | Application gate + export-drift CI |
| Editing the generated theme file by hand | Bypasses the source | Export-drift CI |
| Shipping warnings with no rationale | Slow erosion of contrast/coherence | Lint gate |
| Tokens changed, prose not | Agents read stale intent | Coherence gate |
| Padding the Don'ts to compensate for a vague Overview | Treats symptoms, not cause | Intent gate (`AUTHORING.md` §2) |
| Forking the system by copy-paste | Versions drift, no `diff` | Placement convention (§1) |
