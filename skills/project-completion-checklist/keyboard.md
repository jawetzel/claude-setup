# Keyboard navigation

Everything a mouse or finger can do, the keyboard can do, with focus always visible and never
lost. WCAG criteria 2.1.1, 2.1.2, 2.1.4, 2.4.1, 2.4.3, 2.4.7 and 3.2.1 set the floor; this file is
how to meet them in practice.

## Every page

- [ ] **Tab reaches every interactive element**, in the order they appear visually, and nothing
      that is not interactive. No positive `tabindex`.
- [ ] **Focus is always visible**: a focus ring with at least 3:1 contrast against what surrounds
      it, never removed by `outline: none` without a replacement. Prefer `:focus-visible`.
- [ ] **Focus is never hidden** behind a sticky header, footer, cookie banner or chat widget.
- [ ] **A "Skip to main content" link** is the first Tab stop and moves focus to `<main>`.
- [ ] **No keyboard trap**: Tab and Shift+Tab always lead out, except inside a modal, which Escape
      closes.
- [ ] **Native elements first.** A `<button>` for actions, an `<a href>` for navigation. A `div`
      with a click handler is a defect.
- [ ] **Enter and Space activate buttons; Enter follows links.**
- [ ] **Single-key shortcuts** (a letter, digit or symbol alone) can be turned off or remapped, or
      only fire while their component has focus.
- [ ] **Focusing something never triggers navigation, submission or a context change.**

## Focus management

- [ ] **Opening a dialog moves focus into it** (first field, or the dialog's heading), keeps Tab
      inside it, closes on Escape, and **returns focus to the control that opened it**.
- [ ] **Client-side route changes move focus** to the new page's `h1` or main region and announce
      the new title, so a screen reader user knows the page changed.
- [ ] **Removing the focused element** (deleting a row, closing a panel) moves focus somewhere
      sensible: the next row, the list, or the trigger.
- [ ] **A failed submit moves focus** to the error summary or the first invalid field.

## Composite widgets

Custom widgets follow the WAI-ARIA Authoring Practices pattern for their role, including its
keyboard model. The ones that come up most:

| Widget | Keys |
| --- | --- |
| Menu / menu button | Enter, Space or ↓ opens; ↑ ↓ move; Home / End; Escape closes and returns focus; typing a letter jumps |
| Tabs | Tab enters the tab list once; ← → move between tabs; Home / End; Tab leaves to the panel |
| Combobox / autocomplete | ↓ opens the list; ↑ ↓ move; Enter selects; Escape closes, then clears |
| Listbox, radio group, toolbar | One Tab stop for the group (roving `tabindex`); arrows move within it |
| Accordion / disclosure | Enter or Space toggles; state in `aria-expanded` |
| Date picker, slider | Arrows change by one step; Page Up / Down by a larger step; Home / End to the limits |
| Drag and drop | A keyboard alternative exists: move buttons, or select then choose a destination |

A vendored primitive library (Radix, shadcn/ui, React Aria) already implements these; check the
project has not overridden its behaviour.

## How to check

Unplug the mouse. For every page and flow: Tab from the address bar to the end and back, operate
every control, open and close every dialog and menu, submit every form with an error and without.
Watch where focus is at every step.

## Sources

- WAI-ARIA Authoring Practices, patterns and keyboard interaction: w3.org/WAI/ARIA/apg/patterns/
- WCAG 2.1 Understanding documents for each criterion named above: w3.org/WAI/WCAG21/Understanding/
