# WCAG 2.1 AA, principle 2: Operable

Every user can operate the interface and navigate it. Level A and AA criteria are both required.
The keyboard criteria are expanded into a practical spec in [keyboard.md](keyboard.md).

## 2.1 Keyboard accessible

- [ ] **2.1.1 Keyboard (A).** All functionality works from the keyboard, without timing
      requirements for individual keystrokes. Freehand drawing is the only common exemption.
- [ ] **2.1.2 No keyboard trap (A).** Focus can always be moved away from any component with
      standard keys; where a non-standard key is needed, the user is told.
- [ ] **2.1.4 Character key shortcuts (A).** A shortcut using only a letter, digit, punctuation or
      symbol key can be turned off, remapped to include a modifier, or is active only while its
      component has focus.

## 2.2 Enough time

- [ ] **2.2.1 Timing adjustable (A).** Any time limit (a session timeout, a timed form) can be
      turned off, adjusted to at least 10× its default, or extended: the user is warned before it
      expires and gets at least 20 seconds to extend with a simple action, at least ten times.
      Real-time events, essential limits and limits over 20 hours are exempt.
      *Check:* what happens when a signed-in session expires mid-form; input must survive.
- [ ] **2.2.2 Pause, stop, hide (A).** Anything moving, blinking or scrolling that starts
      automatically, lasts over 5 seconds and sits beside other content (carousels, marquees,
      animated backgrounds) can be paused, stopped or hidden. Auto-updating content (feeds,
      tickers) can be paused, stopped, hidden or have its update frequency controlled.

## 2.3 Seizures

- [ ] **2.3.1 Three flashes or below threshold (A).** Nothing flashes more than three times in any
      one second, unless below the general and red flash thresholds.

## 2.4 Navigable

- [ ] **2.4.1 Bypass blocks (A).** A skip link to the main content, or landmarks and headings
      that let assistive tech jump past repeated blocks. Both is the norm.
- [ ] **2.4.2 Page titled (A).** Every page has a `<title>` that describes its topic or purpose,
      unique within the site. In a single-page app, the title updates on every route change.
- [ ] **2.4.3 Focus order (A).** Focus moves in an order that preserves meaning: visual order,
      and into and out of dialogs as described in keyboard.md.
- [ ] **2.4.4 Link purpose in context (A).** Each link's purpose is clear from its text, or from
      its text with its sentence, list item, table cell or heading. No bare "click here" or
      "read more" without context; repeated "Edit" links get an accessible name naming the item.
- [ ] **2.4.5 Multiple ways (AA).** More than one way to find a page: navigation plus search, a
      sitemap page, or related links. Steps of a process are exempt.
- [ ] **2.4.6 Headings and labels (AA).** Headings and labels describe their topic or purpose.
- [ ] **2.4.7 Focus visible (AA).** Every keyboard-operable element shows a visible focus
      indicator.

## 2.5 Input modalities

- [ ] **2.5.1 Pointer gestures (A).** Anything done with a multipoint or path-based gesture
      (pinch, swipe, drag a path) can also be done with a single tap or click: zoom buttons beside
      pinch, arrows beside a swipeable carousel.
- [ ] **2.5.2 Pointer cancellation (A).** Actions fire on the up event, not the down event, so
      sliding off a control before releasing cancels it. Down-event activation is allowed only
      where it is undoable or essential (a piano key).
- [ ] **2.5.3 Label in name (A).** A control's accessible name contains its visible label text,
      ideally starting with it, so a voice-control user can say what they see.
      *Check:* every `aria-label` on a control with visible text includes that text.
- [ ] **2.5.4 Motion actuation (A).** Anything triggered by shaking or tilting the device also has
      an on-screen control, and motion response can be turned off.

## Beyond 2.1 AA

Not required by this topic, recorded so the choice is visible: WCAG 2.2 (W3C Recommendation since
October 2023) adds at A/AA **2.4.11 Focus not obscured**, **2.5.7 Dragging movements** (a
single-pointer alternative to every drag), **2.5.8 Target size minimum** (24 × 24 px),
**3.2.6 Consistent help**, **3.3.7 Redundant entry** and **3.3.8 Accessible authentication**. A
project meeting keyboard.md and a 44 px tap target already meets the first three.

## Sources

- WCAG 2.1: w3.org/TR/WCAG21/
- Understanding WCAG 2.1, one page per criterion: w3.org/WAI/WCAG21/Understanding/
- WCAG 2.2: w3.org/TR/WCAG22/
