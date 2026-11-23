---
name: changelog-protocol
description: Append a dated entry to the project's changelog, with date-partitioned day files, a mandatory why, a mandatory data-migration record, and a current index. Use when asked to log or record what changed, update the changelog, or as the changelog step of a checkpoint protocol.
---

# Changelog protocol

A durable record of **what changed over time and why**, partitioned by date so files stay small and
appends stay cheap.

## Layout

```
changelog/
├── index.md              # newest-first index, one row per day
└── {YYYY}/{MM}/{DD}.md   # one file per day, zero-padded
```

`changelog/2026/08/05.md`, not `changelog/2026/8/5.md`. Create the folders if they don't exist.

Where the project keeps its changelog somewhere else, **follow the project**. Everything below
about *content* still applies.

## Appending an entry

**Append.** Where today's file exists, add to it, leaving what is there and every prior day
untouched. A new file starts with `# {YYYY}-MM-DD`. The newest entry goes at the **top**, directly
under the date heading, matching how the index reads.

```markdown
# 2026-08-05

## <heading: same wording as the commit subject, if there is one>

### <grouped by feature, or Added / Changed / Fixed / Removed>

<what changed, outcome-focused>

**Why:** <the problem it solves; what was chosen and what was rejected>
```

## What every entry must contain

- **A heading**, kept in sync with the commit subject.
- **The behavioural changes**: what a user or operator would notice, grouped sensibly.
- **Why, required.** The problem solved, the decision behind it, and what was rejected. The diff
  already says what changed; the reader six months out needs the reasoning, the one thing not
  recoverable from the code.
- **Data migrations and processing, mandatory whenever** data was migrated, imported, backfilled,
  transformed or re-processed. Record the datasets and **source → target**, the transformation,
  **record counts and results**, whether it is idempotent, and **why** it ran. Record this **even
  when it was triggered ad hoc from a one-off script**: an unlogged backfill becomes invisible the
  moment the terminal scrolls, and it is exactly what someone needs when the numbers look wrong.
- **Verification**: test counts, type check, build. Claim only what you observed.

## Scope

A changelog, not a spec. Outcome- and reason-focused, high level. No code dumps and no exhaustive
file lists: name a file where the reader needs to know *where* something lives.

## Style

Write terse. One point, stated once.

- Skip em-dashes. A colon, a semicolon, a comma or a second sentence carries the same break.
- Skip stanzas: a bolded lead sentence followed by a rhythmic explanatory sentence, repeated down
  the page.
- State what a thing is and what to do with it. Stacked "X is not Y" phrasing reads as padding.

## The index

`index.md` is **newest-first**: date link, entry count, one-line summary of the day. Update it on
every append. No dead links, nothing unlisted.

**The summary is user-level.** Say what someone using the product would notice, in plain language,
the way you would tell the customer rather than the engineer. Leave out library names, protocols,
file paths and the why. A day with fifteen entries still gets two or three short sentences. Where a
day's work has no visible effect, say what it protects against in one plain clause.

## Guardrails

- **Append-only.** Prior days are immutable. Correct an old entry in today's, saying what it
  corrects.
- **Never fabricate a why.** Where the reason isn't in the diff or the session, ask.
- **Dates come from the system, not memory.**
