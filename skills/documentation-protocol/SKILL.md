---
name: documentation-protocol
description: Sync the project's living documents with what the code actually does, covering the spec or source-of-truth doc, README, journey and flow maps, and any test-plan or research docs. Use when the user asks to update the docs or spec, when shipped behavior has drifted from what's written, or as the documentation step of a checkpoint protocol.
---

# Documentation protocol

Keep the project's living documents true. Docs that lie get trusted, which makes them worse than
missing docs.

## First: find out what this project keeps

Read `CLAUDE.md`. Projects declare their own living documents, and that declaration is
authoritative. Typical shape:

| Role | Common name | Owns |
|---|---|---|
| **Journey / flow map** | `docs/key-journeys/`, `flows/` | End-to-end journeys, one arc per file. Often the **source of truth** |
| **Spec / source of truth** | `<product>.md`, `docs/application/` | Product behavior, data models, flows, edge cases |
| **Onboarding** | `README.md` | What it is, how to run it, project layout |
| **Test plan** | `smoke.md`, `docs/qa.md` | User stories to verify manually |
| **Research / strategy** | `compete.md`, `*-plan.md` | Market, keyword, or design research |
| **Changelog** | `changelog/` | What changed and why. **Not** this skill's job |

A doc `CLAUDE.md` names that this table doesn't still counts. A doc `CLAUDE.md` doesn't name gets a
question about whether it is load-bearing before you maintain it.

## The rules

### 1. The spec is the source of truth, so it must be true

Behavior changing means the spec changes **in the same checkpoint**. A spec describing last month's
behavior is the most expensive kind of stale, because it is the document everyone reasons from.

Update it where the behavior lives rather than appending a "changes" section. A removed rule comes
out of the rule list; where it is worth recording that it once existed, say so **inline where the
rule was**, with when it went and why.

### 2. Search for every place a claim is repeated

One behavior change usually invalidates copy in several files. Before declaring the docs synced,
grep for the **old claim's distinguishing phrases**: the number, the feature name, the price, the
limit. Fix every hit, including surfaces that aren't obviously "docs":

- marketing and landing copy, pricing sections, FAQ entries
- comparison or competitor pages
- machine-readable files (`llms.txt`, `sitemap`, structured data / JSON-LD)
- test plans instructing a human to verify the removed behavior
- email templates and in-app help text

### 3. Keep the trees consistent with each other

Parallel docs, user-facing against technical, cover the same roles and sections. One describes
**experience**, the other the **rules behind it**. Internal mechanics stay out of user-facing docs,
and a business rule never lives only in the user docs.

### 4. Indexes stay link-clean

Any `index.md` links every section, with no dead links and nothing unlisted. Check after writing.

### 5. Implementation-agnostic where the doc says so

A spec whose stated bar is "a competent team could rebuild this from the doc alone" carries no file
paths, class names or code: those rot on the first refactor and tempt the reader to read the code
instead. Describe **starting state, ending state, rules and edge cases**, including logic the user
never sees.

`README.md` is the exception. It is *about* the implementation, so paths and commands belong there.

### 6. Maintain incrementally

Update the existing document. Never regenerate one from scratch, and never drop content that is
still accurate because it wasn't part of this change.

### 7. Respect doc *altitude*

A project may keep **journey / flow maps** above rule-level **spec** docs, and may treat the map as
the source of truth that code is built to satisfy. Altitude and the direction of authority both
matter.

- **Stay at the doc's altitude. Adding detail is a change of scope, so do it only when asked.**
  Naming a vendor, technology, price or file, enumerating finer gaps, splitting a milestone: each
  is a zoom-in, and unrequested specificity is wrong even when accurate. A specific name belongs
  only where it is a *stated requirement*.
- **A source-of-truth map is self-contained**, referencing nothing in the derived spec beneath it,
  which would point authority the wrong way. A merely-descriptive map may link down; know which
  kind the project keeps.
- **Update the altitude that owns the change.** A screen-level rule lands in the spec. Touch a map
  only where the change alters the *shape* of an arc: a milestone added, removed or reordered.
- **A map may carry alignment status**, the target against how far the build is from it.
- **Two triggers, handled differently.** Where the *definition* is dictated, author the map first
  as the source of truth, then set its alignment against what the build does today. Where *code*
  moves the big picture, update the map's **alignment status** and **index**, and the arc itself
  only where its *shape* changed.
- **An arc may extend past the product's boundary.** Keep the milestone and **flag the handoff**
  rather than truncating at the edge.

### 8. Style

Write terse. One point, stated once.

- Skip em-dashes. A colon, a semicolon, a comma or a second sentence carries the same break.
- Skip stanzas: a bolded lead sentence followed by a rhythmic explanatory sentence, repeated down
  the page.
- State what a thing is and what to do with it. Stacked "X is not Y" phrasing reads as padding.

## Done means

- Every behavioural change from this session is reflected in the spec.
- Every repeated claim of the old behavior is found and fixed, and you can name what you grepped.
- README reflects any new command, env var or structural change.
- Journey and flow maps reflect any arc whose *shape* changed; unchanged arcs left alone.
- No unrequested zoom-in: no vendor, technology, price or finer detail the task didn't ask for.
- Indexes link everything, with no dead links.
- Prose is terse, free of em-dashes and stanza rhythm, and states things positively.
- You can state which docs you touched and which you deliberately left alone.
