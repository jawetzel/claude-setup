---
name: git-summary
description: Survey the working tree and turn it into prose, saying what changed and why, then prepare a commit subject and body for the user to review. Use when asked what changed, to summarize the diff or the session's work, or to write a commit message. Never runs git write commands.
---

# Git summary

Two jobs, in this order: **understand the diff**, then **describe it**.

## Reading the changes

```
git status --short          # including untracked
git diff                    # unstaged
git diff --staged           # staged
git diff --stat             # shape of it first, when the diff is large
git log --oneline -10       # what the recent history looks like
```

For a large diff, read `--stat` first, then open the files that carry behavior. Config bumps,
lockfiles and generated output rarely need reading line by line, though say they changed.

**Untracked files are part of the change.** `git diff` won't show them; `git status` will. A new
file is usually the most important thing in a checkpoint.

## What you're extracting

Not a file list, since the diff already is one:

- **Behavioural changes**: what a user or operator would now experience differently.
- **The why**: the problem each change solves. Where the diff doesn't say, the session does; where
  neither does, ask rather than invent a rationale.
- **Decisions and rejections**: what was chosen over what, the part that cannot be recovered from
  the code later.
- **Risk**: anything touching data, money, auth or an external contract.

## Writing the commit message

**Subject**: imperative, under 70 characters, no trailing period, completing "if applied, this
commit will...". Lead with the outcome:

- `fix: send magic link to new signups` is good
- `update magic-link.ts and auth.ts` is useless
- `changes` is worse

Match the project's convention: check `git log --oneline -20` for Conventional Commits prefixes,
and introduce none where it doesn't use them.

**Body**: what changed and why, in prose or short bullets, covering the reasoning rather than
restating the diff. Note docs and test updates. Wrap at ~72 columns. End with a `Co-Authored-By:`
trailer naming the current model.

## Style

Write terse. One point, stated once.

- Skip em-dashes. A colon, a semicolon, a comma or a second sentence carries the same break.
- Skip stanzas: a bolded lead sentence followed by a rhythmic explanatory sentence, repeated down
  the page.
- State what a thing is and what to do with it. Stacked "X is not Y" phrasing reads as padding.

## Guardrails

- **Read-only.** `git status`, `diff`, `log` and `show` are fine. Never `add`, `commit`, `push`,
  `stash`, `reset`, `checkout --` or `clean`. Output the text and let the user commit: git is their
  review mechanism.
- **Don't inflate.** A one-line fix gets a one-line message. A padded body trains the reader to
  skip bodies.
- **Don't claim what you didn't verify.** Where tests weren't run, the message doesn't say they
  pass.
