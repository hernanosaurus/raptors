# Component spec: Alert

An Alert is an inline, persistent notification. Unlike a toast, it stays on the page until dismissed or the condition that triggered it is resolved. It lives in the document flow, not floating above it.

## When to use an alert

- Page-level feedback after an action (form submission success/error).
- System status messages (maintenance mode, degraded service, quota warning).
- Contextual warnings inline with content (e.g. "This record has unsaved changes").
- Required reading before the user can proceed (account verification needed, trial expiring).

Do NOT use for:
- Brief confirmations of actions (use a toast).
- Decisions the user must make in a modal flow (use a modal).

## Severity levels

| Level | Purpose | Icon | Color convention |
|---|---|---|---|
| `info` | Neutral information or context. | ℹ info circle | Blue or neutral |
| `success` | Action completed or status is healthy. | ✓ checkmark | Green |
| `warning` | Something needs attention; not blocking. | ⚠ triangle | Yellow/amber |
| `error` | Something failed or is blocked. User action required. | ✗ or circle X | Red |

## Anatomy

- **Icon** — severity icon on the left. Reinforces the level visually.
- **Title** — optional but recommended for multi-line alerts. One short, scannable phrase.
- **Body** — the message. Can be a single sentence or a short paragraph. For errors, include what went wrong AND what to do.
- **Action** — optional. One or two text links or small buttons ("Retry", "Learn more", "Dismiss", "Upgrade now").
- **Dismiss button (×)** — optional. Present when the alert is dismissible. Not all alerts should be dismissible (e.g. a billing block should stay until resolved).

## Variants

| Variant | Description |
|---|---|
| `inline` | Flows with the document. Appears near the content it relates to. |
| `banner` | Full-width at the top or bottom of a section or page. For system-wide messages. |
| `toast-like` | Positioned inline but styled prominently. For action feedback within a form. |

## States

| State | Behavior |
|---|---|
| `visible` | Rendered in the document flow. |
| `dismissing` | Fade/slide out animation on dismiss. |
| `dismissed` | Removed from DOM or hidden. |

## Dismissibility rules

- **Dismissible:** `info`, `success`, and some `warning` alerts. The information is helpful but not blocking.
- **Non-dismissible:** `error` alerts that block action, and critical `warning` alerts (e.g. trial expired, required action). Remove them programmatically when the condition is resolved.
- When an alert is dismissed, that preference should persist for the session (or longer for truly dismissed notices).

## Accessibility

- `role="alert"` for errors and warnings — announces immediately to screen readers (`aria-live="assertive"`).
- `role="status"` for info and success — polite announcement (`aria-live="polite"`).
- `aria-live` region should be present in the DOM before the alert content is injected — otherwise some screen readers miss the announcement.
- Dismiss button: `aria-label="Dismiss"` (or "Dismiss [title]" for specificity).
- Do not rely on color alone to convey severity — always pair with an icon and/or text label.
- Links inside alerts must have descriptive text ("View billing settings", not "click here").

## Placement

- **Form-level errors:** at the top of the form, above all fields. Focus moves here on failed submit.
- **Field-level errors:** use the input's error state (see input spec), not an alert.
- **Page-level feedback:** just below the page header or at the top of the content area.
- **System banners:** very top of the page, above the primary navigation.

## Multiple alerts

- Group related alerts together.
- If multiple errors occur simultaneously, prefer a single consolidated alert with a list over multiple separate alerts.
- Sort by severity: errors first, then warnings, then info.

## What NOT to do

- Do not use `alert` role for non-urgent info — it interrupts screen reader users without warning.
- Do not auto-dismiss error alerts.
- Do not use alerts as a substitute for inline field validation.
- Do not use color as the only differentiator between severity levels.
