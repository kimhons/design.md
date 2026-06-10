# Authoring DESIGN.md prose

Load this when you are writing or refining the *body* of a DESIGN.md — the part
that does the real work. The tokens are easy; the prose is where designs are won
or lost.

> The quality of a generated design is determined less by the precision of its
> values than by how clearly the intent is described.

---

## 1. Anchor on a reference, not a mood board of adjectives

A reference is a **point**; adjectives are a **region**. Asked for "modern, clean,
trustworthy, premium," a model lands in the bland center of those words. Asked for
"a Swiss pharmaceutical packaging insert from the 1980s," it knows the grid, the
type size, the restraint, and the absence of decoration — for free.

A good reference is:
- **Concrete and namable** — a real object, place, era, publication, or instrument.
  "A graduate CS lecture handout from an old university." "An airline safety card."
  "A high-end gallery wall label." "A vintage hi-fi faceplate."
- **Singular** — one anchor, not three blended into mush. If you need two, say how
  they relate ("Architectural Minimalism meets Journalistic Gravitas") and which wins.
- **Loaded with implications** — the reference should answer questions you didn't ask.

Write the Overview so that someone who has never seen the product could sketch it.

## 2. Let negative constraints arrive for free

Naming the object names what it is *not*. A lecture handout doesn't glow, bounce,
or use a gradient — you don't have to forbid those; the reference already did.

So: **a long list of "Don'ts" is a smell.** It usually means the Overview was too
vague to carry its own constraints, and you're patching the leak downstream. When
you find yourself writing the tenth Don't, stop and sharpen the reference instead.

Keep the Don'ts you *do* write for genuine, non-obvious traps specific to this
system — the mistakes a competent designer would actually make here:

```
## Do's and Don'ts
- **Don't** color the page numeral. The accent lives in diagrams only — its
  scarcity outside is what makes its presence inside mean something.
- **Don't** reach for an italic standfirst under the title. That's the Substack
  register, not a handout.
- **Do** let a page end two-thirds down. Visible white space is correct, not unfinished.
```

Each Don't names a *why*, not just a rule. The why is what an agent generalizes from.

## 3. Make scarcity and exception explicit

Most design failures are over-application: the accent everywhere, three font weights,
shadows on everything. State the **scope and rarity** of your strongest elements.

- "Vermilion appears *only* inside diagrams — never on type, page numerals, or metadata."
- "Primary color is reserved for the single most important action per screen."
- "Bold is never used. One family, four modest sizes."

These read like restrictions but they are the actual design. The thing you use
sparingly is defined by where you *don't* use it.

## 4. Describe relationships, not just values

Tokens give the *what*; prose gives the *how they relate*. Bind tokens by reference
in the prose so an agent sees the system, not a bag of constants:

```
A single-ink-plus-accent system.
- **Paper** {colors.paper} is the canvas — warmed stock, never pure white.
- **Ink** {colors.ink} carries all type, all rules, all strokes; never pure black.
- **Accent** {colors.vermilion} is the one accent, and it earns its place by being rare.
```

Each line says what the token *is for* and what it must *never* do. That is far more
useful than `paper: "#F4F0E4"` sitting alone in front matter.

## 5. Trust modest differences

Generated designs tend toward the dramatic: 5× type jumps, maximal contrast, heavy
shadow. Real systems are subtle. Say so out loud:

- "The section title is ~1.9× body, not 5× body."
- "Depth comes from tonal layers and a 1px border, not heavy drop shadows."
- "Transitions are quick and mechanical — like a light switch, not a door closing."

If you want restraint, the prose has to ask for it; the default is loud.

## 6. Use the open format for what the spec doesn't name

The schema standardizes only the universal categories (colors, typography, spacing,
rounded, components). Everything else your system needs is yours to define — the
linter accepts any section and any key:

````
## Motion
```yaml
motion:
  feedback: 120ms
  content: 250ms
  easing: 'cubic-bezier(0.2, 0, 0, 1)'
```
Nothing bounces, overshoots, or lingers. Interactive feedback is {motion.feedback}
on {motion.easing}; content transitions {motion.content} on the same curve. Nothing
animates past 300ms. Under `prefers-reduced-motion`, all durations collapse to 0ms.
````

Reach for a custom section (`## Iconography`, `## Voice & Tone`, `## Data Viz`)
whenever the design has rules the standard sections can't hold. Don't force a
domain concept into the wrong bucket.

## 7. Self-check before you lint

- Could a stranger sketch the product from the Overview alone? If not, the reference is weak.
- Does every Don't carry a *why*? If a Don't is obvious from the reference, cut it.
- Is each strong element scoped ("only in…", "one per screen")? Unscoped = over-applied.
- Does each token appear in prose with a job, or is it an orphan?
- Did you ask for restraint where you want it? Silence defaults to loud.

Then run `npx @google/design.md lint DESIGN.md` and clear the errors.
