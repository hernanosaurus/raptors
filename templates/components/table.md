# Component spec: Table

A Table displays structured data in rows and columns. It enables comparison, scanning, and action across a set of records.

## When to use a table

- Displaying multiple records of the same type with comparable attributes.
- When the user needs to compare values across rows.
- When users need to act on individual records (edit, delete, view detail).

Do NOT use for:
- A single record (use a detail/description layout).
- Non-comparable content (use a list or cards).
- Very few columns with few rows (a simple list is cleaner).

## Anatomy

- **Header row** — column labels. Sortable headers have a sort indicator icon.
- **Body rows** — one row per record.
- **Cell** — individual data point. Can contain text, badges, avatars, actions.
- **Action column** — optional rightmost column with per-row actions (edit, delete, view). Can be an overflow menu.
- **Checkbox column** — optional leftmost column for multi-row selection.
- **Pagination** — controls for navigating pages of data (below the table).
- **Empty state** — shown when the table has no rows (see empty-state spec).
- **Loading skeleton** — shown while data is fetching (see skeleton spec).
- **Toolbar** — optional area above the table: search, filters, bulk actions, column visibility.

## Sorting

- Sortable columns: clicking the header toggles sort direction (asc → desc → none).
- Sort indicator: arrow icon in the header. Up arrow = ascending, down arrow = descending. Neutral/both-direction icon for unsorted-but-sortable columns.
- Only one column sorted at a time (default). Multi-sort is advanced — add only if required.
- `aria-sort="ascending"` / `"descending"` / `"none"` on `<th>` elements.

## Pagination

| Type | Use case |
|---|---|
| `numbered` | "1 2 3 … 10" — when total page count is known. Default. |
| `prev/next` | "Previous / Next" — when total is unknown (cursor-based pagination). |
| `load-more` | "Load more" button appends rows — for feeds and infinite lists. |
| `infinite scroll` | Rows load automatically as user scrolls — use sparingly, harms accessibility. |

Show: rows per page selector (10 / 25 / 50 / 100) and total record count ("Showing 1–25 of 248").

## Row selection

- Checkbox in the first column for row-level selection.
- Header checkbox: checks/unchecks all rows on the current page. Indeterminate state when some (not all) rows are selected.
- Bulk action toolbar appears above the table when rows are selected ("3 records selected — Delete / Export / Archive").
- `aria-checked` on checkboxes. `aria-label="Select all"` on header checkbox. `aria-label="Select [row identifier]"` on row checkboxes.

## Filtering and search

- Search field above the table filters by a primary field or across all fields.
- Filter chips or dropdowns for categorical filters (Status: Active / Inactive).
- Active filters shown as dismissible tags.
- Clearing all filters resets the table to its default state.
- Filter state should be reflected in the URL (query params) for shareability.

## States

| State | Behavior |
|---|---|
| `loading` | Show skeleton rows (5–10 placeholder rows). Header remains visible. Same column widths as loaded state. |
| `empty` | No rows exist. Show empty-state component inside the table body area. |
| `empty-search` | Rows exist but none match the filter/search. Show "No results for '[query]'" with a clear-filters action. |
| `error` | Data failed to load. Show error message inside table body with a retry action. |
| `row-loading` | Individual row updating (e.g. inline edit saving). Spinner in the row. Row locked. |
| `row-selected` | Highlighted row background. Checkbox checked. |
| `row-hover` | Subtle background change on hover (when rows are clickable). |

## Responsive behavior

Tables break on small screens. Options:
- **Horizontal scroll** — wrap the table in a scrollable container. Show a scroll hint shadow on the right edge. Simplest, preserves table semantics.
- **Card transform** — below a breakpoint, each row becomes a card with label:value pairs. More work but more readable.
- **Priority columns** — hide less-important columns below a breakpoint. Use `aria-hidden` on hidden cells (not `display: none` alone — screen readers still read them).
- **Sticky first column** — freeze the identifier column (name, ID) when scrolling horizontally.

## Accessibility

- Use semantic `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`.
- `<th scope="col">` for column headers, `<th scope="row">` for row headers.
- `aria-sort` on sortable `<th>` elements.
- `caption` or `aria-label` on the `<table>` to describe what it contains.
- For interactive rows (clickable to navigate): `role="link"` or wrap in `<a>` — don't use `onClick` on `<tr>` alone.
- Loading state: `aria-busy="true"` on `<tbody>`.
- Empty/error states: announced via `aria-live` region or focus management.

## Column widths

- Content columns: let content determine width where possible.
- Fixed-width columns: action columns, checkbox columns, status badges.
- Avoid fixed widths on text-heavy columns — truncate long text with ellipsis + tooltip instead.

## What NOT to do

- Do not show a table with no empty state — "nothing here" must be communicated clearly.
- Do not paginate with only 5 rows — use a simple list.
- Do not make `<div>` tables — use semantic HTML.
- Do not hide the loading state — always show skeletons while fetching.
- Do not truncate important data silently — provide a tooltip or expand mechanism.
