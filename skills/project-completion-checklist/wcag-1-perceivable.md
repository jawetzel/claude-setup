# WCAG 2.1 AA, principle 1: Perceivable

Information and interface components are presentable in ways every user can perceive. Level A
and AA criteria are both required; each line is the requirement, then how to check it.

## 1.1 Text alternatives

- [ ] **1.1.1 Non-text content (A).** Every image, icon and control has a text alternative serving
      the same purpose. Informative images get descriptive `alt`; decorative ones `alt=""`; an icon
      button gets an accessible name; a chart gets a text summary or data table; a CAPTCHA names
      its purpose and offers another modality.
      *Check:* every `<img>` has `alt`; every icon-only button has a name in the accessibility tree.

## 1.2 Time-based media

Applies only where the project has audio or video. Mark the section not applicable otherwise.

- [ ] **1.2.1 Audio-only and video-only, prerecorded (A).** Audio-only has a transcript; silent
      video has a transcript or an audio track describing it.
- [ ] **1.2.2 Captions, prerecorded (A).** Video with sound has synchronised captions.
- [ ] **1.2.3 Audio description or media alternative, prerecorded (A).** Video has audio
      description or a full text alternative.
- [ ] **1.2.4 Captions, live (AA).** Live video with sound has captions.
- [ ] **1.2.5 Audio description, prerecorded (AA).** Video has audio description wherever the
      soundtrack does not already convey what is shown.

## 1.3 Adaptable

- [ ] **1.3.1 Info and relationships (A).** Structure shown visually is in the markup: headings
      are `h1`–`h6` in order, lists are lists, tables have `<th>` and scope, fields have
      `<label>`, groups are `<fieldset>` with `<legend>`, regions use landmarks (`header`, `nav`,
      `main`, `footer`).
      *Check:* the heading outline and landmarks list in the accessibility tree read as the page.
- [ ] **1.3.2 Meaningful sequence (A).** DOM order matches reading order; CSS reordering never
      changes the meaning.
- [ ] **1.3.3 Sensory characteristics (A).** Instructions never rely on shape, colour, size,
      position or sound alone ("the round button on the right").
- [ ] **1.3.4 Orientation (AA).** Works in portrait and landscape; nothing locks orientation
      unless essential.
- [ ] **1.3.5 Identify input purpose (AA).** Fields collecting the user's own data carry the
      matching `autocomplete` token.

## 1.4 Distinguishable

- [ ] **1.4.1 Use of colour (A).** Colour is never the only signal: errors also have text or an
      icon, links in body text are underlined or otherwise distinguishable, charts have labels or
      patterns.
- [ ] **1.4.2 Audio control (A).** Audio playing automatically for more than 3 seconds can be
      paused or stopped, or its volume controlled separately.
- [ ] **1.4.3 Contrast, minimum (AA).** Text is at least **4.5:1** against its background;
      large text (24 px, or 18.66 px bold) at least **3:1**. Placeholder text, disabled-looking but
      active controls, and text over images count. Logos and genuinely disabled controls are
      exempt.
      *Check:* every foreground/background pair, in every state (hover, focus, selected, error).
- [ ] **1.4.4 Resize text (AA).** At 200% browser zoom, nothing is cut off, overlapping or lost.
- [ ] **1.4.5 Images of text (AA).** Text is real text, never an image of text, except logos.
- [ ] **1.4.10 Reflow (AA).** At 320 CSS px wide (1280 px at 400% zoom), content reads without
      scrolling in two directions. Data tables, maps and diagrams are exempt.
- [ ] **1.4.11 Non-text contrast (AA).** Control boundaries, focus indicators, icons that carry
      meaning, and the parts of a chart needed to read it are at least **3:1** against what is
      next to them.
- [ ] **1.4.12 Text spacing (AA).** Nothing is lost or overlaps when the user sets line height
      1.5× font size, paragraph spacing 2×, letter spacing 0.12×, word spacing 0.16×.
      *Check:* apply those with a text-spacing bookmarklet; fixed-height text containers fail.
- [ ] **1.4.13 Content on hover or focus (AA).** Tooltips and popovers that appear on hover or
      focus can be dismissed without moving the pointer (Escape), can be hovered without
      disappearing, and stay until dismissed or no longer relevant.

## Sources

- WCAG 2.1: w3.org/TR/WCAG21/
- Understanding WCAG 2.1, one page per criterion: w3.org/WAI/WCAG21/Understanding/
