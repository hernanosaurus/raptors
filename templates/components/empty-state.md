# Component spec: Empty State

An Empty State is the UI shown when a list, table, or section has no content to display. A good empty state explains why there's nothing, what the user can do about it, and makes the blank slate feel intentional — not broken.

## When it appears

- First use: the user has not yet created any data (no projects, no items, no messages).
- Filtered/searched: data exists but none matches the current filter or search query.
- Error: data failed to load.
- Completed: all items have been actioned (inbox zero, all tasks done).

Each scenario needs a different message and action.

## Anatomy

- **Illustration or icon** — visual anchor. Not decorative noise — it reinforces the state.
  - First use: a spot illustration or simple icon representing what would fill this space.
  - Filtered: a "no results" icon (magnifying glass with ×, empty search).
  - Error: a warning icon or broken connection illustration.
  - Completed: a celebration or "all done" illustration.
- **Headline** — one short line. Names the state clearly. Never "No data found" — write for a human.
- **Sub-copy** — 1–2 sentences of context. Why is it empty? What can they do?
- **Primary CTA** — the most useful next action. Often "Create your first X" or "Clear filters".
- **Secondary link** — optional. "Learn more" or "See an example."

## Copy guidelines

| Scenario | Headline | Sub-copy | CTA |
|---|---|---|---|
| First use | "No projects yet" | "Create a project to start organizing your work." | "Create project" |
| Filtered / search | "No results for '[query]'" | "Try different keywords or clear your filters." | "Clear filters" |
| Error | "Couldn't load projects" | "Something went wrong on our end. Try again." | "Retry" |
| Completed | "You're all caught up" | "New items will appear here when they arrive." | — |

Write specific, friendly copy. Avoid:
- "No data." — cold and unhelpful.
- "Nothing here yet." — explains nothing.
- "An error occurred." — doesn't help the user fix it.

## Sizes

| Size | Use case |
|---|---|
| `full-page` | The main content area of a page is empty. Large illustration, prominent copy. |
| `section` | A panel, card, or sidebar section is empty. Medium icon, compact copy. |
| `inline` | Inside a table body, dropdown list, or search results. Small icon or none, one-line message. |

## States

| State | Behavior |
|---|---|
| `first-use` | User has never added data. Inviting, encouraging tone. |
| `filtered` | Data exists but is hidden by filters. Show the filter state. Offer "Clear filters". |
| `error` | Data fetch failed. Show error icon. Offer retry. |
| `completed` | All items actioned. Celebratory or calm-complete tone. No CTA needed (or a subtle "View archive"). |

## Placement

- Centered in the available space (horizontally and vertically).
- Fill the same bounding box that the content would occupy — don't collapse the layout.
- In a table: spans all columns inside `<tbody>`. Use `<td colspan="[n]">`.
- In a list: replaces the list entirely (not an additional item).

## Illustration vs icon

- **Illustration** — for full-page empty states. A small spot illustration (100–200px) with personality. Use consistently across all empty states in the product.
- **Icon** — for section and inline empty states. A 24–48px icon from the product's icon set.
- **No image** — acceptable for inline empty states (inside a dropdown, a table toolbar). Text alone is fine.

## Accessibility

- Illustration or icon: `aria-hidden="true"` if purely decorative (the text is the content). Or `alt` text if the image adds meaning.
- CTA button: descriptive label. "Create project" not "Get started" (vague on screen reader).
- If the empty state appears dynamically (after a search or filter): announce it via `aria-live="polite"` so screen readers know the content changed.

## What NOT to do

- Do not show a blank white space with no explanation — it looks broken.
- Do not use the same empty state copy for all scenarios — first-use vs. filtered vs. error are meaningfully different.
- Do not make the CTA vague ("Click here to begin").
- Do not show a heavy illustration inside a tiny inline context — scale the empty state to its container.
