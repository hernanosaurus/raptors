# Component spec: Toast

A Toast is a brief, non-blocking notification that appears in response to a user action or system event. It disappears automatically. It does not interrupt the user's flow.

## When to use a toast

- Confirming a completed action ("Changes saved", "Item deleted").
- Reporting a background event ("Download complete", "New message received").
- Non-critical errors that don't block the current task ("Failed to sync — will retry").

Do NOT use for:
- Errors the user must act on (use an inline error or modal).
- Confirmation of destructive actions before they happen (use a confirmation modal).
- Information that needs to persist on screen (use an alert or inline message).

## Severity levels

| Level | Purpose | Color convention |
|---|---|---|
| `success` | Action completed. | Green |
| `error` | Something failed. | Red |
| `warning` | Something needs attention but isn't blocking. | Yellow/amber |
| `info` | Neutral information. | Blue or neutral |

## Anatomy

- **Icon** — severity icon (checkmark, X, warning triangle, info circle). Optional but strongly recommended.
- **Title** — one short line. The main message. Required.
- **Description** — optional secondary line with additional context.
- **Action link / button** — optional. One action only (e.g. "Undo", "View", "Retry"). Opens relevant context without closing the toast prematurely.
- **Dismiss button (×)** — optional. Some systems let users dismiss manually; others auto-dismiss only.
- **Progress bar** — optional. Shows time remaining before auto-dismiss.

## Auto-dismiss timing

| Level | Duration |
|---|---|
| `success` | 3–4 seconds |
| `info` | 4–5 seconds |
| `warning` | 5–6 seconds |
| `error` | Do NOT auto-dismiss — errors need acknowledgment. Or use a very long timeout (8–10s) with a dismiss button. |

Pause the timer while the user hovers over the toast (they're reading it).
Reset the timer on mouse-leave.

## Positioning

- **Top-right** — desktop default. Out of the way of primary content.
- **Top-center** — good for centered layouts.
- **Bottom-center** — mobile default (thumb-reachable, above navigation).
- **Bottom-right** — alternative desktop position.

Position should be consistent across the app — pick one and stick with it.

## Stacking

When multiple toasts appear:
- Stack vertically with a small gap (8–12px).
- Newest toast appears at the top of the stack (or bottom, consistently).
- Limit visible toasts to 3–5. Older ones dismissed as new ones appear.
- Each toast animates independently.

## Animation

- **Enter:** slide in from the edge + fade in. Duration: ~250ms.
- **Exit:** slide out + fade out. Duration: ~200ms.
- **Stack shift:** when a toast is dismissed, remaining toasts animate to fill the gap smoothly.
- Respect `prefers-reduced-motion` — use fade only, no slide.

## States

| State | Behavior |
|---|---|
| `entering` | Slide/fade animation in. |
| `visible` | Fully shown. Timer running. |
| `hovered` | Timer paused. |
| `exiting` | Slide/fade animation out. Timer expired or dismissed. |
| `dismissed` | Removed from DOM. |

## Accessibility

- Container: `role="status"` for success/info (polite live region). Screen reader announces when it appears.
- For errors/warnings: `role="alert"` (assertive — interrupts the reader immediately).
- `aria-live="polite"` (success/info) or `aria-live="assertive"` (error/warning).
- `aria-atomic="true"` — read the whole toast as a unit.
- Dismiss button: `aria-label="Dismiss notification"`.
- Action button: descriptive label ("Undo deletion", not just "Undo" — context helps screen reader users).
- Toasts must be keyboard-reachable if they contain an action. Focus management: optionally move focus to the toast if an action is present; otherwise leave focus where it is.

## Undo pattern

For destructive actions (delete, archive, move):
1. Perform the action immediately (optimistic).
2. Show an `error`-styled or `info`-styled toast with an "Undo" action.
3. If user clicks Undo within the timeout: reverse the action.
4. If timeout expires without Undo: commit the action permanently.

This is faster and friendlier than a "Are you sure?" confirmation dialog for reversible actions.

## What NOT to do

- Do not auto-dismiss error toasts — errors need acknowledgment.
- Do not put long text in a toast — it's meant to be glanced at, not read.
- Do not stack more than 5 toasts — it becomes noise.
- Do not use a toast for an action that requires the user to respond (use a modal).
- Do not place toasts over primary interactive areas (navigation, main CTA).
