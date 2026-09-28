# Component spec: Modal

A Modal interrupts the current view to present critical content or a focused task. Use sparingly — modals break flow. Prefer inline UI, drawers, or page navigation when possible.

## When to use a modal

- Confirmation of a destructive or irreversible action.
- A short, focused task that doesn't deserve a full page (e.g. rename, quick form, preview).
- Information the user must acknowledge before proceeding.

Do NOT use for:
- Complex multi-step flows (use a dedicated page or wizard).
- Non-critical information (use a toast or inline message).
- Content the user didn't explicitly request (use a banner or notification).

## Anatomy

- **Backdrop / overlay** — semi-transparent layer behind the modal, covering the page. Clicking it closes the modal (with exceptions — see behavior).
- **Container** — the modal box. Centered in the viewport or anchored to a trigger.
- **Header** — title + optional close button (×). Title describes the task or question clearly.
- **Body** — the modal content. Can scroll if content exceeds max-height.
- **Footer** — action buttons. Primary action on the right (or left, follow platform convention). Secondary/cancel on the left.

## Sizes

| Size | Use case |
|---|---|
| `sm` | Confirmation dialogs. Simple yes/no. |
| `md` | Default. Short forms, quick tasks. |
| `lg` | Rich content, longer forms, previews. |
| `full-screen` | Complex tasks that need all available space. Mobile drawer equivalent. |

## States

| State | Behavior |
|---|---|
| `closed` | Not rendered or `display: none`. |
| `opening` | Transition in — fade + scale up or slide in. Duration: ~150–200ms. |
| `open` | Visible. Backdrop active. Page scroll locked. Focus trapped inside. |
| `closing` | Transition out — reverse of open. |
| `loading` | Body shows a loading skeleton while content fetches asynchronously. |
| `error` | Content failed to load — show error message with retry option. |

## Opening behavior

- Triggered by a user action (button click) — never open a modal automatically without user intent.
- Record the trigger element (the button that opened the modal) to restore focus on close.
- On open: lock body scroll (`overflow: hidden` on `<body>`), trap focus inside the modal, move focus to the first interactive element or the modal container itself.

## Closing behavior

- **Close button (×)** in the header.
- **Escape key** — always.
- **Backdrop click** — for informational and confirmation modals. Do NOT close on backdrop click for forms (user might click outside accidentally and lose their input). Make this configurable.
- **Primary action** — completing the task closes the modal.
- **Cancel / secondary action** — closes without action.

On close: unlock body scroll, restore focus to the trigger element.

## Focus trap

Focus must not leave the modal while it is open. Tab and Shift+Tab cycle through focusable elements inside the modal only. This is a hard accessibility requirement.

Focusable elements: `<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `[tabindex="0"]`.

## Scroll behavior

- Short content: modal is vertically centered, no internal scroll.
- Long content: modal has a max-height (e.g. 85vh). The **body** section scrolls; header and footer remain fixed.
- Never let the modal itself scroll the page — the backdrop must always be visible.

## Accessibility

- Container: `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing to the header title.
- For alert/confirmation dialogs: `role="alertdialog"`.
- `aria-describedby` if there's a description element.
- Focus trap implemented correctly (see above).
- `Escape` closes the modal.
- Focus returns to trigger on close.
- Backdrop must not receive focus (`aria-hidden="true"` or `tabindex="-1"`).
- Announce the modal opening to screen readers via focus management (moving focus to the modal).

## Animation

- Backdrop: fade in (opacity 0 → 1).
- Container: fade + subtle scale (0.95 → 1) or slide from bottom on mobile.
- Exit: reverse. Duration 150–200ms.
- Respect `prefers-reduced-motion` — skip animation, show/hide immediately.

## Stacking / nested modals

Avoid. If a second modal is needed from inside a modal, prefer an inline state change or use a drawer for the parent. If unavoidable: stack z-index correctly, each modal gets its own focus trap.

## What NOT to do

- Do not open modals on page load.
- Do not use a modal for navigation.
- Do not let the user scroll the page while the modal is open.
- Do not skip the focus trap.
- Do not forget to restore focus to the trigger on close.
