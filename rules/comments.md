# Comments (normative)

**A comment explains why the code is the way it is.** The code says what it does, the changelog
says when it changed, history says who asked. A comment answering anything but *why* has a better
home, and putting it here means it will be read forever and updated never.

These are standing rules. They apply while the line is being written.

## The four homes

Every fact about a piece of code lives in exactly one of these. Never duplicate down.

| The fact | Its home | In a comment? |
| --- | --- | --- |
| **Why** this shape, this order, this exception | The comment | Yes: this one only |
| **When** it changed, **who** asked, which task or ticket | Git history and the changelog | Never |
| **What** the behaviour is, the rules that govern it | The docs tree | Never, not even as a link |
| **How** the project is built: conventions, standards | Steering files and rules | Never, not even as a link |
| **What's next**: deferred, planned, unbuilt | The TODO or steering file | State what the code *doesn't* do; never cite the file |

Git records when and who, perfectly and for free. A date typed into a comment starts rotting
immediately and nothing will catch it.

### References run one way: prose describes code

Docs, changelog and steering files are written about the code. A comment pointing up at them makes
the product depend on its own paperwork, and three things make it worse than it looks:

- Docs are implementation-agnostic, holding no paths or symbol names, so the link can never be
  reciprocated and nothing on the far end knows to keep it in sync.
- The docs tree is reorganised as behaviour changes, and every citation from code breaks silently.
- It answers the wrong question. Docs describe what the system does; a comment explains why this
  code is shaped this way, a local constraint that is always statable locally.

Compress what the reader needs into the constraint that applies here:

```
// Bad:  see docs/application/content/creating-a-page.md for slug rules
// Bad:  per .claude/rules/architecture.md, list reads project at the port
// Good: slugs are immutable once live; a rename retires the old one and redirects,
//       so this never rewrites in place
```

## Never write

- **A date.** No `Added 2026-08-03`, `as of <date>`, `since <date>`, `Rewritten <date>`. A comment
  needing a date to make sense is narrating history.
- **A ticket or task number.** They point at trackers that outlive nothing.
- **A person's name or a quote from them.** Who asked for a feature never explains the code's
  shape, and it dates the comment as surely as a timestamp.
- **Narration of the previous implementation.** Where the old behaviour matters, state the
  constraint it teaches in the present tense.
- **Restatement.** `// increment the counter` above `count++`. If the code needs this, rename
  something.
- **Commented-out code.** Delete it. Git has it.
- **Banner art.** A file needing visual dividers needs splitting.

**The test:** delete every date, name and ticket number from a draft comment. What remains is the
comment. If nothing remains, it was provenance.

**One date is allowed: a future one that binds.** A vendor API sunset, a certificate expiry, a
migration window after which a compatibility branch can be deleted.

## Always write

Comment what a careful reader could not deduce and will cost real time to rediscover:

- **Landmines**, the thing that silently breaks. "Returning the URL untouched is load-bearing:
  rewriting a third-party image URL turns a working image into a 404."
- **Roads not taken**, why the obvious approach is wrong here. "Not the request's own origin: that
  re-enters this same rewrite and loops forever."
- **Deliberate asymmetry.** Comment it at both ends, or someone will "fix" the inconsistency.
- **External behaviour you had to discover**: a vendor quirk, a framework internal, a spec edge.
- **A constraint the types cannot express**: an ordering requirement, an invariant held elsewhere.

## Claims about outside code need a citation

A comment asserting how a third-party API, framework internal or spec behaves carries a URL to the
vendor's documentation, or a path into `node_modules/` where the behaviour is visible. Those
claims are the likeliest to be wrong, the least likely to be caught by a test, and trusted anyway.

## Cross-references to other code are expensive

Naming another file creates a link nothing checks. References to prose are banned outright, above;
references to code are permitted and have to earn it.

- **Prefer the symbol over the path.** `see StoreOrderListResult` survives a file move.
- **Only across a real seam**: the other side of a port, the matching read for a write.
- **Say what the reader will find there and why.** `// see foo.ts` earns nothing.
- **Deleting or moving a file includes grepping for comments naming it.**

## Length

Comment volume is not a virtue. A file where comments outweigh code is usually carrying history
rather than reasoning.

- **Most comments are one or two lines.** Say the constraint and stop.
- **A block past ~10 lines leads with the point**, so a reader who stops after one line still has
  the load-bearing fact.
- **Prose describing behaviour belongs in the docs tree.** Move it there and leave no forwarding
  address.
- **A file needing an essay to be usable is a design problem.** Fix the seam.

## Style

Write terse. One point, stated once.

- Skip em-dashes. A colon, a semicolon, a comma or a second sentence carries the same break.
- Skip stanzas: a bolded lead sentence followed by a rhythmic explanatory sentence, repeated down
  the page.
- State what a thing is and what to do with it. Stacked "X is not Y" phrasing reads as padding.

## A wrong comment is a defect

A comment contradicting the code is a bug rather than documentation debt: it is trusted, so it is
worse than no comment. Fix it in the session it is found in, as you would a failing assertion.

**Changing code means re-reading the comments around it**, not only the lines being edited.
