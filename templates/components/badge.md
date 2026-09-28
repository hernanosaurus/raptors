# Component spec: Badge

A Badge is a small, non-interactive label that communicates status, category, or count. It draws attention to metadata without requiring user action.

## When to use a badge

- Status of a record (Active, Pending, Expired, Draft).
- Category or type label (Pro, Beta, New, Deprecated).
- Count of unread items or pending notifications (3, 99+).
- Visual tagging (user roles, plan tier, feature flags).

Do NOT use for:
- Interactive controls (use a button or chip).
- Long text — badges are scannable labels, not sentences.
- Primary navigation items — status belongs near the content, not in nav (exception: notification count on a nav icon).

## Variants

| Variant | Use case |
|---|---|
| `default` / `neutral` | No particular sentiment. Category labels. |
| `success` | Positive status (Active, Verified, Complete). Green. |
| `warning` | Needs attention (Pending, Expiring, Degraded). Yellow/amber. |
| `error` / `destructive` | Problem state (Failed, Suspended, Overdue). Red. |
| `info` | Informational (Beta, New, In Progress). Blue. |
| `outline` | Bordered, no fill. Subtler than filled. Useful when color is not needed. |

## Shapes

| Shape | Use case |
|---|---|
| `rounded` (pill) | Default. Status labels, category tags. |
| `square` (slight radius) | Count badges, tight layouts. |
| `dot` | No text — colored dot indicates status at a glance. Pair with a text label nearby for accessibility. |
| `icon + text` | Icon on the left of the label (e.g. ✓ Active, ⚠ Pending). |

## Sizes

- `sm` — compact. Inside table cells, alongside dense text.
- `md` — default. Standalone labels, card headers.
- `lg` — prominent. Pricing plans, prominent feature labels.

## Count badge (notification indicator)

A count badge is overlaid on an icon (nav item, button, avatar) to show a number:
- Position: top-right corner of the parent element.
- Shape: circle/pill.
- Content: a number. Cap at `99+` for values over 99.
- Empty: when count is 0, either hide the badge entirely or show a dot (depending on design intent).
- Overflow: when the number grows, the badge width expands — lock the min-width to avoid layout jumping for small counts.

## Dot badge (status indicator)

A dot badge is a small colored circle with no text:
- Used when color alone communicates the status clearly in context (e.g. user presence: green = online, gray = offline).
- Must always have an accessible text equivalent — either a visible label nearby or `aria-label` / `aria-describedby` on the parent.
- Never rely on color alone without a text fallback.

## States

| State | Behavior |
|---|---|
| `default` | Static display. |
| `pulsing` | Animated pulse on the dot badge — draws attention to real-time status changes (e.g. live, recording). Use sparingly. Respect `prefers-reduced-motion`. |

Badges themselves don't have hover, focus, or active states (they are non-interactive). If a badge is clickable (acts as a filter), it becomes a **chip** — a separate pattern.

## Truncation

- Badges should not wrap to multiple lines.
- Set `max-width` and truncate with ellipsis for unexpectedly long values.
- Consider a tooltip showing the full value on hover.

## Accessibility

- Badges are display-only — they do not receive keyboard focus.
- Do not rely on color alone to convey meaning — always pair with a text label or icon.
- For dot badges: the parent element or a nearby label must convey the meaning to screen readers. Use `aria-label` on the parent icon button ("3 unread notifications") or `aria-describedby` pointing to a visually hidden text element.
- Count badge on a nav icon: `aria-label="Inbox, 3 unread"` on the nav item — don't put the count in a separate badge element that screen readers stumble over.
- Status badges in a table: screen readers read cell content sequentially, so "Active" in a status cell is sufficient. No extra markup needed.

## Positioning (count badge overlay)

```
position: absolute
top: -4px / -6px (adjust per design)
right: -4px / -6px
```

Parent must have `position: relative`.

## What NOT to do

- Do not use more than 2–3 badge variants in the same view — visual noise.
- Do not put interactive behavior on a badge — use a chip or button.
- Do not use a badge for text longer than ~20 characters.
- Do not rely on color alone (red = error, green = ok) without text.
