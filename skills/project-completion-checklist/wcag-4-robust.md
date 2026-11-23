# WCAG 2.1 AA, principle 4: Robust

Content works reliably with browsers and assistive technology. Level A and AA criteria are both
required. This file also holds how to test the whole of WCAG.

## 4.1 Compatible

- [ ] **4.1.1 Parsing (A).** W3C's 2023 errata to WCAG 2.1 treats this as always satisfied for
      HTML; its failures are caught by 1.3.1 and 4.1.2. Duplicate `id`s still break label and
      ARIA references, so they are checked under those.
- [ ] **4.1.2 Name, role, value (A).** Every control exposes an accessible name, a role, and its
      current state (`aria-expanded`, `aria-checked`, `aria-selected`, `aria-pressed`,
      `aria-current`), and changes to them are announced. Native elements do this for free; custom
      widgets follow the WAI-ARIA pattern for their role. No ARIA is better than wrong ARIA.
- [ ] **4.1.3 Status messages (AA).** Messages that appear without taking focus ("Saved",
      "3 results", "Added to cart", a toast, an inline form error summary) are announced by
      assistive tech through `role="status"`, `role="alert"` or an `aria-live` region present in
      the page before the message is inserted.

## Testing the whole of WCAG

Automated tools find a minority of failures; a page passing them is a start, not a pass.

1. **Automated scan** of every page and state: axe (browser extension, `@axe-core/playwright`, or
   Lighthouse's accessibility audit). Zero violations.
2. **Keyboard walk** per [keyboard.md](keyboard.md).
3. **Screen reader walk** of every flow: NVDA with Firefox or Chrome on Windows, VoiceOver with
   Safari on macOS and iOS, TalkBack on Android. Headings, landmarks, form labels, errors and
   status messages all read correctly.
4. **Zoom and reflow:** 200% zoom, then 320 px wide, then the text-spacing override.
5. **Contrast** of every colour pair in every state, including focus rings and control borders.
6. **Media**, where present: captions and transcripts reviewed for accuracy.

Record which pages and flows were tested, with which tools and assistive tech, in the report.

## Sources

- WCAG 2.1, with the 4.1.1 errata note: w3.org/TR/WCAG21/
- Understanding WCAG 2.1, one page per criterion: w3.org/WAI/WCAG21/Understanding/
- WAI-ARIA Authoring Practices: w3.org/WAI/ARIA/apg/
