# Client architecture

**Deliberately not the server hexagon.** The client gets the hexagon's spirit, pure behavior
testable without UI and IO behind interfaces, through hooks rather than layers.

- **Import ban:** the client tree never imports `modules/`, `kernel/` or `composition/` at
  runtime. Its only server contract is the calls it makes and the DTOs they return, named by
  type-only imports from a module's `index.ts`. Whatever answers those calls is a driving adapter:
  it parses, calls a module through that same `index.ts`, and returns.
- **Decompose on seams, not size:** re-render cadence, data dependency, nameability, rule-of-three
  reuse. Over-decomposition, meaning pass-through wrappers and `*Inner` names, is a first-class
  failure.
- **Hooks are the only home for client behavior.** Extract on a **closed loop** of state,
  transitions and effects, nameable as a capability and **testable without rendering**. Layer them
  primitives, domain, feature. Reuse for shared *behavior*, not shared *lines*. Widely-reused hooks
  return stable identities.
- **Feature-first vertical slices:** `features/<feature>/` holds its Components and hooks together.
  A slice backed by one server module takes that module's name, so `features/billing` is the face
  of `modules/billing`. A slice composing several modules, such as an account page, is named for
  what the user sees.
  Layer-first global folders are rejected. Shared primitives live in `components/ui/` plus a
  layer-1 hooks home, rule-of-three gated.
- **Client state:** no global store (Redux and Zustand rejected); local UI state in the owning
  hook; shareable and navigational state in the **URL**. The single carve-out is a genuinely
  complex editor such as a CMS or page-builder, which gets a scoped reducer or state machine.
- **Public-facing forms:** a failed submit **names and highlights** the offending fields rather than
  showing a generic error (field errors returned per field plus a shared summariser; required fields
  also gate client-side). **No raw-JSON entry** (hard rule: real inputs, add and remove rows).
  **Multi-line prose gets a shared rich-text editor** storing **server-sanitised** HTML (hard rule).
- **Styling: the project's utility CSS and one UI-primitive library only**, a single primitive
  source in `components/ui/`, themed via CSS variables. Define brand tokens once in the global
  stylesheet. **Never hardcode colors**, and use `var(--tap-target)` rather than a literal hit area.
  - **Anything pressable is a `Button`.** Declaring `cursor: pointer` in a module means you are
    styling something to be pressed. Deliberately wide, so it catches the pressable things that do
    not *look* like buttons: an underlined word, a borderless row action, a bare glyph. Some
    genuinely are not buttons, such as a `<label>` wrapping a checkbox or a file input over a
    dropzone, so say **why** in a comment when you hand-roll one.
  - **Cascade layers, wherever CSS Modules coexist with utilities:** a utility must be able to
    override module CSS, or primitives are unstylable at the call site and every author hand-rolls
    one. Modules go in their own layer, **below `utilities`** so a utility wins and **above `base`**
    so the reset cannot erase them. Unlayered CSS beats layered CSS regardless of specificity: that
    is the trap, and it fails silently. **`!important` to make a primitive look right means the
    layer order is wrong.**
  - **Vendored primitives are exempt from rule-of-three.** Installing `Card` or `Dialog` from the
    upstream registry is installing proven code. Rule-of-three gates what the project writes itself.
- **Testability:** hooks unit-tested without rendering; components tested with fake hooks and DTOs
  injected. **A hook needing a UI to test means the seam is wrong.**
