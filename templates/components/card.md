# Component spec: Card

A Card is a contained surface that groups related information and actions for a single entity or topic. It creates visual separation and enables scanning across multiple items in a grid or list.

## When to use a card

- Display a collection of similar items (products, articles, users, projects).
- Group related information that belongs together on a dashboard.
- A preview of an entity that links to a detail view.

Do NOT use for:
- Single, isolated pieces of information (use a section or inline layout).
- Long-form content (use an article layout).
- Actions with no associated content (use a button or list item).

## Anatomy

- **Media** — optional. Image, video thumbnail, icon, or avatar at the top or left.
- **Header** — title of the entity. Optional subtitle. Optional badge or tag.
- **Body** — the main content: description, metadata, stats, key details.
- **Footer** — actions (buttons, links) and/or secondary metadata (date, author, category).
- **Overflow menu** — optional kebab/ellipsis menu for secondary actions (edit, delete, share).

All sections are optional — a minimal card can be title + body only.

## Variants

| Variant | Use case |
|---|---|
| `default` | Static card — displays information, not clickable as a whole. |
| `clickable` | The entire card is a link or button — navigates to a detail view. |
| `selectable` | Card can be selected (checkbox behavior) — used in multi-select lists. |
| `elevated` | Drop shadow for visual depth. |
| `outlined` | Border instead of shadow. Better for dense layouts. |
| `flat` | No border, no shadow — differentiated by background color only. |
| `horizontal` | Media on the left, content on the right. For list-style layouts. |

## States

| State | Behavior |
|---|---|
| `default` | Resting state. |
| `hover` | Subtle elevation change or border highlight (for clickable/selectable cards). |
| `focus` | Visible focus ring (for keyboard navigation — clickable/selectable cards). |
| `selected` | Checked state for selectable variant — distinct visual treatment (highlighted border, checkmark overlay). |
| `loading` | Skeleton placeholder (see skeleton spec). Media, title, body replaced with shimmer shapes. |
| `disabled` | Reduced opacity. Not interactive. |
| `error` | Something failed related to this card's content — show inline error message. |

## Clickable card behavior

- The entire card surface is interactive.
- Use `<a>` wrapping the card if it navigates, or `<button>` if it triggers an action.
- Do NOT nest interactive elements (buttons, links) inside an `<a>` card — that's invalid HTML. Move actions to an overflow menu or use `stopPropagation` carefully.
- Cursor: pointer.
- Focus ring around the entire card.
- Hover state must be visually distinct.

## Actions inside cards

- Primary action: a button or link in the footer, or the card itself (clickable variant).
- Secondary actions: overflow menu (three dots) for edit, delete, share, etc.
- Destructive actions (delete): confirm before executing (inline confirmation or modal).
- When using an overflow menu, trap focus inside the menu when open. Close on Escape.

## Loading / skeleton state

Show a skeleton card (see skeleton spec) while data is loading:
- Replace media slot with a gray rectangle of the same dimensions.
- Replace title with a gray bar (~60% width).
- Replace body text with 2–3 gray bars of varying widths.
- Replace footer with a smaller gray bar.
- Animate with shimmer or pulse.
- Maintain the same card dimensions as the loaded state — no layout shift.

## Grid layout

Cards typically appear in a responsive grid:
- Auto-fill with a minimum card width (e.g. `minmax(280px, 1fr)`).
- All cards in a row should be the same height (use CSS Grid, not Flexbox wrap, for this).
- Gap between cards: 16–24px.

## Accessibility

- Clickable card: `<a href="...">` or `<button>`. `aria-label` if the title alone is not descriptive enough (e.g. "View John Doe's profile").
- Selectable card: add a visually hidden `<input type="checkbox">` or use `role="checkbox"` with `aria-checked`.
- Overflow menu: trigger button with `aria-label="More options for [card title]"`. Menu: `role="menu"`, items: `role="menuitem"`.
- Images: `alt` text that describes the entity, not the image decoratively ("Profile photo of Jane Smith", not "photo").
- Loading state: `aria-busy="true"` on the card container. Screen reader-only text: "Loading [entity name]".

## What NOT to do

- Do not put too much information in a card — it defeats the purpose of scannable previews.
- Do not make every card the same height artificially if the content varies — use a grid that handles variable heights gracefully, or enforce equal-height intentionally.
- Do not nest `<a>` inside `<a>`.
- Do not omit hover/focus states on clickable cards.
