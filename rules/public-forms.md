# Public forms

Any form a signed-out visitor submits to create a record.

## Honeypot

Every unauthenticated create path carries one: a decoy field real users leave empty and
simple automation fills in. It filters volume. Layer real measures over it.

- **Conceal it with styling.** A field the markup declares hidden gets skipped by anything
  parsing the form.
- **Name it plausibly.** Use a name the form would credibly have.
- **Exclude it from keyboard navigation, autofill and assistive technology.** Catching a
  screen reader user counts as a defect.
- **Respond to a trip exactly as success responds,** then discard the submission. Any
  distinguishable response teaches the automation what to change.
- **Check on the server, on every path that writes the record.** A second entry point needs
  it too.
- **Treat a completion-speed check as a complement.** It also rejects fast humans, who
  rarely report it.

Field errors, raw-JSON entry and rich text sit in `client-architecture.md`.
