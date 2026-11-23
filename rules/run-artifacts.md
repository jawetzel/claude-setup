# Run artifacts (normative)

**Every screenshot goes in `/screenshots/`.** Smoke runs, UX audits, browser checks, "here's
what it looks like" captures: all of them, whoever took them and whatever they were for. Group
them in a subfolder when a run produces more than a couple (`/screenshots/<run-or-topic>/`).

**`/screenshots` must be git-ignored**, which is the point. A capture written anywhere else
lands in `git status` as an untracked file that looks like part of the change, and gets
committed by whoever runs `git add .` next. The same goes for any other artifact a tool drops:
traces, HAR files, console logs, a browser tool's own scratch directory. Nothing from a run
belongs at the repo root.

The **only** thing that leaves that folder is an image a document actually embeds. Commit that
deliberately, to wherever the document lives.
