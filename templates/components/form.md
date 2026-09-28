# Component spec: Form

A Form is a container that collects multiple inputs and submits them as a unit. The form itself is structural — it orchestrates layout, validation, submission, and feedback across its child fields.

## Anatomy

- **Form container** — the `<form>` element with `novalidate` (we handle validation ourselves).
- **Field group** — logical grouping of related fields (e.g. "Billing address"). Optional heading.
- **Fields** — individual inputs, selects, checkboxes, radios, etc.
- **Validation summary** — optional area at the top/bottom listing all errors after a failed submit attempt. Critical for long forms.
- **Action bar** — submit button, optional secondary action (cancel, save draft, reset). Usually sticky on long forms.
- **Progress indicator** — for multi-step forms: step count, current step, completion percentage.

## Layout

- **Single column** — default and safest. Easiest to scan, works on all viewports.
- **Two column** — only for tightly related pairs (First name / Last name, City / Zip). Never use two columns just to save vertical space.
- **Inline** — for very short forms (search bar, email capture). Label + field + submit on one line.
- **Multi-step** — break long forms into logical steps. Show progress. Validate each step before proceeding.

Label placement:
- **Above the field** — default. Best readability, clearest association.
- **Inline left** (label to the left of field) — compact forms. Requires consistent label widths.
- Never placeholder-as-label — see input spec.

## Validation

- **On submit:** validate all fields. Show inline errors next to each field. Show a summary at the top if there are multiple errors ("Please fix 3 errors below").
- **On blur (optional):** validate individual fields when the user leaves them. Good for format checks.
- **Never on focus** — premature errors break flow.
- Errors must be specific and actionable: "Enter a valid email address" not "Email is invalid".
- Required fields: mark with `*` and explain the convention once ("* required") — do not mark every field optional.

## States

| State | Behavior |
|---|---|
| `idle` | Default — ready for input. |
| `dirty` | User has changed at least one field. |
| `submitting` | Submit button in loading state. Fields locked (or remain editable — choose consistently). Prevent double-submit. |
| `error` | Submit failed — inline errors visible. Validation summary shown. Focus moves to first error field or summary. |
| `success` | Submission accepted — show confirmation message (inline or page-level). Clear form or redirect, depending on flow. |
| `partial / draft` | For long forms: auto-save state — "Draft saved" indicator. |

## Accessibility

- `<form>` element required (not a `<div>`).
- `novalidate` on `<form>` to disable native browser validation (we control the UX).
- Each field has a `<label>` associated via `for`/`id`.
- Required fields: `aria-required="true"` or `required` attribute.
- Error messages: `aria-invalid="true"` on the field + `aria-describedby` pointing to the error message element.
- Validation summary: `role="alert"` or `aria-live="assertive"` so screen readers announce it on submit.
- Focus management on error: move focus to the validation summary or first errored field after failed submit.
- Submit button: `type="submit"`. Do not use `type="button"` with a manual submit handler unless necessary.

## Submit behavior

1. User clicks submit (or presses Enter in a single-field form).
2. Prevent default form submission.
3. Run client-side validation. If errors, show them and stop.
4. Set form to `submitting` state — lock or disable submit button immediately.
5. Call the API / handler.
6. On success: show success state, redirect, or clear the form.
7. On API error: set form to `error` state, show the server error (e.g. "Email already in use"), re-enable submit.

## Multi-step forms

- Each step is a logical unit with its own validation.
- Validate the current step before allowing forward navigation.
- Back navigation: allow without re-validating (user may be reviewing).
- Persist data between steps (in memory or localStorage for long flows).
- Show a clear progress indicator (steps: 1 of 3).
- Final step shows a review/confirmation before final submit.

## What NOT to do

- Do not submit on every keystroke.
- Do not reset the form on error — the user's data is valuable, don't lose it.
- Do not use the browser's default validation UI (`required`, `type="email"` pop-ups) — inconsistent across browsers, inaccessible.
- Do not show success and error in the same place with the same visual treatment.
