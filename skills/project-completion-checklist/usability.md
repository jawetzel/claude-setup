# Usability

Every page and flow passes a heuristic audit, carries the features below, is fully usable from the
keyboard ([keyboard.md](keyboard.md)), and meets WCAG 2.1 AA ([wcag-1-perceivable.md](wcag-1-perceivable.md),
[wcag-2-operable.md](wcag-2-operable.md), [wcag-3-understandable.md](wcag-3-understandable.md),
[wcag-4-robust.md](wcag-4-robust.md)).

## Heuristic audit

- [ ] **Every page and every flow is audited with the `ux-heuristics` skill**: Krug's laws,
      Nielsen's 10, the trunk test, severity-rated findings and a score.
- [ ] **Pass is no severity 3 or 4 finding and a score of 9 or 10.** Severity 1 and 2 findings are
      listed in the report as known, never silently dropped.
- [ ] **Where the project has a UX rule file**, nothing on its "never ship" list is present.

## Features every page and flow has

**Status and states**
- [ ] Every data view has a designed loading, empty, error and populated state. An empty state
      says what will appear there and offers the action that fills it.
- [ ] Every wait shows progress; every save says "Saving…" then "Saved", or says it failed.
- [ ] Nothing fails silently.

**Errors and recovery**
- [ ] Errors say what happened, why, and how to fix it, in plain words, beside the thing that
      caused them. Never "Invalid input" or a raw code.
- [ ] A failed submit keeps everything the user typed.
- [ ] Destructive actions can be undone; a confirmation dialog is the fallback only where undo is
      impossible.
- [ ] Leaving a form with unsaved changes warns first.
- [ ] A 404 and a server-error page exist, in the site's own layout, offering a way on.

**Navigation and orientation**
- [ ] Every page answers the trunk test cold: what site, what page, the major sections, where am
      I, what can I do here.
- [ ] A "you are here" indicator in the navigation; page heading matches the link clicked.
- [ ] Breadcrumbs wherever pages nest more than one level.
- [ ] The back button always works; filters, tabs, search and pagination live in the URL, so a
      link reproduces what the user saw.
- [ ] Search exists once content outgrows what navigation can list.

**Forms**
- [ ] Every field has a visible label, an `autocomplete` token and an input type or `inputmode`
      matching its data.
- [ ] Validation runs on blur, inline, and again on submit; optional fields are marked rather than
      required ones.
- [ ] Every form is a real `<form>` with a submit button, so Enter submits and autofill works.
- [ ] Uploads accept what phones produce: HEIC and HEIF photos from iPhones, converted before
      preview or processing, and camera-sized files. The size limit and accepted formats are shown
      inside the drop zone.

**Layout and content**
- [ ] Usable at 320 px wide through desktop, in portrait and landscape, with no horizontal scroll.
- [ ] Every pressable target is at least 44 × 44 px.
- [ ] Every icon has a text label; nothing is reachable only by hover.
- [ ] One primary action per page.
- [ ] Plain language, the user's words, one term per concept everywhere.
- [ ] Animation respects `prefers-reduced-motion`.

## How to check

Walk each flow in a real browser at desktop and at 320 px, once with the mouse and once with the
keyboard only. Screenshots go where the project's run-artifact rule says.
