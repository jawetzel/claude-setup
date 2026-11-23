# UX principles

How every view and flow gets built, while writing the screen rather than after anyone asks whether
it's usable.

*Distilled from the `ux-heuristics` skill (MIT, wondelai), which holds the evaluation method:
severity ratings, scoring, the audit template, and deep references on WCAG, dark patterns,
cultural UX and heuristic conflicts. Invoke it to evaluate; these govern building.*

## The mental model

Users scan rather than read, satisfice rather than optimize, and muddle through rather than learn
how it works. Design for that.

**Don't make me think.** Every question mark that pops into a user's head is a cost. If something
needs explaining, fix the thing.

## The four laws

1. **Clear beats clever.** Self-evident labels, action verbs, plain language. "Sign in", not
   "Access your account portal". A label needing a tooltip is a label to fix.
2. **Cognitive effort per click is the metric, not click count.** Three mindless clicks beat one
   that requires deliberation. Never shorten a flow by merging steps into one dense screen.
3. **Get rid of half the words, then half of what's left.** Cut happy-talk, instructions nobody
   reads, politeness padding. *"Please kindly note that you will need to enter your password in
   order to proceed"* becomes *"Enter your password to continue."*
4. **The trunk test.** Dropped on any page cold, a user instantly answers: what site is this, what
   page, what are the major sections, what are my options, where am I, where's search. Page titles
   match the link that was clicked, and a "you are here" indicator is always present.

## Nielsen's 10, as build rules

1. **Show system status.** "Saving..." then "Saved". Silent failure destroys trust.
2. **Match the real world.** Users' words, real-world metaphors, natural ordering.
3. **Control and freedom.** Every flow needs a visible exit. **Undo beats "Are you sure?"**,
   because users click through confirmations without reading them.
4. **Consistency.** One term per concept, everywhere. Follow platform convention too.
5. **Prevent errors.** Constrained inputs over free text, sensible defaults, autocomplete,
   unsaved-changes warnings. Prevention outranks a good error message.
6. **Recognition over recall.** Breadcrumbs, pre-filled fields, decoded values.
7. **Flexibility.** Serve novices and repeat users both, via progressive disclosure.
8. **Minimalist.** Every element earns its place. **One primary CTA per page.**
9. **Errors say what happened, why, and how to fix it.** Plain, specific, never blaming, and
   **preserve the user's input**.
10. **Help is task-focused and contextual.** "How to...", rather than a technical reference.

## Forms: autofill and keyboard

The device already knows the user's name, address, card and passwords. A form that says what each
field is gets them filled in one tap; one that doesn't makes them type it on a phone keyboard.

- **Every control declares its purpose in `autocomplete`.** A standard field-name token:
  `given-name`, `family-name`, `email`, `tel`, `organization`, `street-address`, `address-line1`,
  `address-level2` (city), `address-level1` (state), `postal-code`, `country`, `cc-name`,
  `cc-number`, `cc-exp`, `cc-csc`, `bday`, `url`. Never `on`, and never an invented token: the
  browser ignores it and it fails WCAG 1.3.5.
- **Every group of fields carries a group token.** An address, a contact block, a payment block:
  each gets one `section-<name>` shared by all its fields, and an address also gets `shipping` or
  `billing`. Identical token lists fill with identical values, so two addresses, two people or a
  repeating row without distinct sections fill each other.
- **Token order is fixed:** `section-<name>`, then `shipping`|`billing`, then `home`|`work`|
  `mobile`|`fax`|`pager` (only before `tel*`, `email`, `impp`), then the field name, then
  `webauthn`. For example `section-gift shipping postal-code`, `section-contact work email`.
- **Account fields are exact.** `username` and `current-password` to sign in; `new-password` to
  sign up, reset or change; `one-time-code` for an emailed or texted code. A swapped token stops
  password managers saving, generating or filling.
- **`off` only where filling the user's own data is wrong:** a CAPTCHA, or an admin editing
  someone else's record. Off is a feature removed, never a styling choice.
- **Autofill needs a real form.** Each control has a `name` or `id`, sits inside a `<form>` (or
  names one with `form=`), and the form has a submit button. A `div` with a click handler gets
  nothing filled and no Enter-to-submit.
- **The keyboard matches the data.** `type="email"`, `"tel"`, `"url"` where the type fits.
  `inputmode="numeric"` for digit strings that are not quantities: codes, card numbers, digit-only
  postal codes. `inputmode="decimal"` for money. Never `type="number"` for those: it drops leading
  zeros and adds a spinner.
- **The Enter key says what it does.** `enterkeyhint="next"` inside a group, then `done`, `go`,
  `send` or `search` on the last field.
- **Text helpers stay off identifiers.** `autocapitalize="none"` and `spellcheck="false"` on
  usernames, codes and handles; `autocapitalize="words"` on names. `email`, `url` and `password`
  inputs ignore autocapitalize already.
- **Groups are visible to assistive tech and the Tab key.** Each group is a `<fieldset>` with a
  `<legend>`; tab order follows visual order, with no positive `tabindex`.

Source: MDN, `autocomplete`, `inputmode`, `enterkeyhint`, `autocapitalize`
(developer.mozilla.org/en-US/docs/Web/HTML/Reference).

## Every view

- **Every data view has four states built**: loading, empty, error and filled. The empty state
  says what will appear there and offers the action that fills it.
- **Missing and broken pages stay inside the site.** A 404 and a server-error page use the site's
  own layout and offer a way on.
- **320 px wide through desktop**, portrait and landscape, with no horizontal scroll.
- **Motion respects `prefers-reduced-motion`.** Anything that slides, fades or parallaxes has a
  still alternative.
- **Uploads accept what phones produce**: HEIC and HEIF photos, converted before preview or
  processing, and camera-sized files. The drop zone shows the size limit and accepted formats.

## Focus

Focus is where the keyboard and the screen reader are. When the page changes under it, move it on
purpose.

- **A dialog takes focus when it opens**, on its first field or its heading, keeps Tab inside,
  closes on Escape, and returns focus to the control that opened it.
- **A route change moves focus** to the new page's `h1` or main region, so a screen reader
  announces the new page.
- **Removing the focused element moves focus on**: to the next row, the list, or the control that
  opened the panel.
- **A failed submit moves focus** to the error summary or the first invalid field.
- **Focus stays visible**: `:focus-visible` with a ring at 3:1 against its surroundings, never
  hidden under a sticky header or banner.

Vendored dialog and menu primitives already manage focus; check a wrapper has not overridden them.

## Never ship

Icons without labels · more than ~7 choices in one set · no "you are here" · no inline validation
(validate on blur) · **required fields marked instead of optional ones** · walls of text · jargon
labels · no loading indicator · tap targets under 44×44 px · information only reachable by hover ·
destructive action with no undo · "Invalid input" · contrast below WCAG AA 4.5:1 · navigation that
moves between pages · a broken back button · a form field with no `autocomplete` token or a
keyboard that fights its data.

## When two rules collide

- Simplicity vs. flexibility: **progressive disclosure**
- Consistency vs. context: consistent pattern, contextual prominence
- Efficiency vs. error prevention: **undo, rather than a confirmation dialog**
- Discoverability vs. minimalism: primary action visible, secondary tucked away

## Ethical floor

Plain language stays honest about unfavorable terms. Brevity keeps pricing, terms and data-use
disclosure. Cancelling stays as short as signing up. Navigation labels describe where they lead. A
nudge stays a nudge: a flow engineered so the user's own interest is the harder path is a dark
pattern regardless of how it converts.
