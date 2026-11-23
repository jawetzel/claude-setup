# WCAG 2.1 AA, principle 3: Understandable

Information and the operation of the interface are understandable. Level A and AA criteria are
both required.

## 3.1 Readable

- [ ] **3.1.1 Language of page (A).** `<html lang="…">` names the page's main language.
- [ ] **3.1.2 Language of parts (AA).** A passage in another language carries its own `lang`.
      Proper names, technical terms and words absorbed into the surrounding language are exempt.

## 3.2 Predictable

- [ ] **3.2.1 On focus (A).** Receiving focus never changes context: no navigation, submission,
      new window or focus jump.
- [ ] **3.2.2 On input (A).** Changing a setting (selecting an option, ticking a box, typing)
      never changes context unless the user was told beforehand. A `<select>` that navigates on
      change fails; one with a "Go" button passes.
- [ ] **3.2.3 Consistent navigation (AA).** Navigation repeated across pages appears in the same
      relative order on each.
- [ ] **3.2.4 Consistent identification (AA).** Components with the same function are identified
      the same way everywhere: the same label, icon and accessible name.

## 3.3 Input assistance

- [ ] **3.3.1 Error identification (A).** An input error detected automatically names the field
      and describes the problem in text, linked to the field (`aria-describedby`,
      `aria-invalid="true"`).
- [ ] **3.3.2 Labels or instructions (A).** Every field has a label or instructions, including
      the expected format where one is required ("DD/MM/YYYY").
- [ ] **3.3.3 Error suggestion (AA).** Where the system knows how to fix an error, it says so
      ("Enter a date in the past", "Did you mean gmail.com?"), unless that would compromise
      security.
- [ ] **3.3.4 Error prevention, legal, financial, data (AA).** Submissions that commit the user
      legally or financially, change or delete their stored data, or submit test answers are at
      least one of: reversible, checked with a chance to correct, or confirmed on a review step
      before final submission.

## Sources

- WCAG 2.1: w3.org/TR/WCAG21/
- Understanding WCAG 2.1, one page per criterion: w3.org/WAI/WCAG21/Understanding/
