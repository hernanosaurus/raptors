# Component spec: Input

A text input collects a single line of user data. It is the atomic unit of every form — get the states right here and the whole form benefits.

## Anatomy

- **Label** — always visible (never placeholder-only). Positioned above the field.
- **Input field** — the interactive element.
- **Helper text** — optional guidance below the field (character count, format hint, requirements).
- **Error message** — replaces or sits below helper text when validation fails. Always specific ("Must be at least 8 characters" not "Invalid").
- **Leading icon / trailing icon** — optional decorative or functional icons inside the field (search icon, clear button, password toggle, currency symbol).

## Types

| Type | Use case |
|---|---|
| `text` | General single-line text. |
| `email` | Email address — triggers email keyboard on mobile. |
| `password` | Masked text + show/hide toggle. |
| `number` | Numeric input — consider stepper controls for small ranges. |
| `search` | With clear button and search icon. |
| `tel` | Phone number — triggers numeric keyboard on mobile. |
| `url` | URL — triggers URL keyboard on mobile. |

## States

| State | Behavior |
|---|---|
| `default` | Resting — label, field, optional helper text. |
| `focus` | Visible focus ring or highlighted border. Helper text remains visible. |
| `filled` | User has entered a value. |
| `disabled` | Field is not editable. Reduced opacity. `aria-disabled`. Cursor: not-allowed. Label and field both visually muted. |
| `readonly` | Value is visible but not editable. Different from disabled — value is still selectable/copyable. |
| `error` | Red/destructive border. Error icon (optional). Error message appears below — specific, actionable. `aria-invalid="true"` + `aria-describedby` pointing to the error message. |
| `success` | Green/positive border + checkmark. Used sparingly — only when real-time validation adds value (e.g. username availability check). |
| `loading` | Spinner in the trailing position — for async validation (e.g. checking if username is taken). Field remains editable. |

## Validation timing

- **On submit** — default. Validate all fields when the form is submitted. Show errors inline.
- **On blur** — validate a field when the user leaves it. Good for format checks (email, phone).
- **On change** (real-time) — use only when the feedback is genuinely helpful and not distracting (e.g. password strength meter, character count).
- **Async on blur** — for server-side checks (username taken, email exists). Show loading spinner, then success or error.

Never validate on focus — it's jarring and creates errors before the user has had a chance to type.

## Accessibility

- `<label>` element associated via `for` / `id` or wrapping. Never skip the label.
- `aria-required="true"` for required fields (or `required` attribute).
- `aria-invalid="true"` when in error state.
- `aria-describedby` pointing to the helper text and/or error message element IDs.
- Error messages must be programmatically associated — screen readers announce them automatically.
- Placeholder text is NOT a substitute for a label. Placeholder disappears on input, fails contrast requirements, and is not reliably read by screen readers.
- Autocomplete attributes (`autocomplete="email"`, `autocomplete="current-password"`) for common field types — improves UX and is required for WCAG 1.3.5.

## Sizing

- Full width by default inside a form layout.
- `sm` / `md` / `lg` size variants matching the button scale.
- Minimum touch target height: 44px.

## What NOT to do

- Do not use placeholder as the label.
- Do not show all validation errors before the user has interacted with the field.
- Do not use generic error messages ("Invalid input" — say what's wrong and how to fix it).
- Do not remove focus styles.
