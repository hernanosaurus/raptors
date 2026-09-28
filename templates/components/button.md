# Component spec: Button

A Button triggers an action. It is the most fundamental interactive element — every state must be correct or users lose trust in the interface.

## Variants

| Variant | Purpose |
|---|---|
| `primary` | Main call-to-action. One per view. |
| `secondary` | Supporting action. Lower visual weight than primary. |
| `destructive` | Irreversible or dangerous action (delete, remove, cancel subscription). |
| `ghost` | Minimal chrome — icon buttons, toolbar actions, inline links that behave as buttons. |
| `outline` | Bordered, no fill — sits between secondary and ghost in hierarchy. |

## Sizes

- `sm` — compact (icon buttons, table row actions, tags)
- `md` — default
- `lg` — hero CTAs, prominent actions

## States

| State | Behavior |
|---|---|
| `default` | Resting appearance. |
| `hover` | Subtle visual feedback — lightened/darkened background or border. |
| `focus` | Visible focus ring for keyboard navigation. Must meet WCAG contrast. |
| `active` / `pressed` | Slight depression or color shift on mousedown. |
| `loading` | Spinner replaces or joins the label. Button stays the same width — no layout jump. Pointer events disabled. Label should optionally change (e.g. "Saving…"). |
| `disabled` | Reduced opacity. Pointer events removed. `aria-disabled` set. Tooltip explaining why it's disabled (when reason is non-obvious). |
| `success` | Optional — brief checkmark after a successful async action before returning to default. |

## Loading state — detail

The loading state is critical and often done wrong:
- **Width lock:** measure the button at rest; lock `min-width` to that value so the layout never reflows when the spinner appears.
- **Spinner placement:** spinner either replaces the label entirely (clean), or appears to the left of the label (if preserving the label aids the user — e.g. "Saving…").
- **Accessible announcement:** `aria-busy="true"` on the button. Optionally pair with a visually-hidden live region announcing the result ("Saved").
- **Re-entry prevention:** button must be `disabled` (or `aria-disabled`) during loading — double-submit is a real bug.

## Icon support

- `icon-only` — icon with `aria-label` (no visible text). Tooltip required.
- `icon-left` — icon before label.
- `icon-right` — icon after label (use for directional actions: "Next →").

## Accessibility

- Element: `<button type="button">` (or `type="submit"` inside a form). Never `<div>` or `<a>` unless behavior truly requires it.
- `aria-label` when label is icon-only.
- `aria-busy="true"` during loading.
- `aria-disabled="true"` when disabled (keep in tab order with explanation) vs `disabled` attribute (removes from tab order — use when disabling is self-explanatory).
- Focus ring must be visible and high-contrast.
- Minimum touch target: 44×44 px (WCAG 2.5.5).

## Behavior

- Clicking a `type="submit"` button inside a `<form>` submits the form — don't add redundant `onClick` submit handlers.
- Prevent double-submit: disable or set loading on click before the async call resolves.
- For destructive variants, consider a confirmation step (modal or popover) before the irreversible action fires.

## What NOT to do

- Do not use `<a href="#">` as a button — broken semantics, broken keyboard nav.
- Do not remove the focus ring (`outline: none`) without a custom replacement.
- Do not change button width during loading — it causes layout shift.
- Do not leave a destructive action one click away with no confirmation.
