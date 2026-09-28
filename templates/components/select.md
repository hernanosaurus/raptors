# Component spec: Select

A Select lets users choose one or more options from a list. Use when the option count is too large for radio buttons (> 5) or when space is constrained.

## Variants

| Variant | Use case |
|---|---|
| `single` | Pick exactly one option. Replaces `<select>` element. |
| `multi` | Pick multiple options. Shows selected count or tags. |
| `searchable` | Filterable list — required when option count > ~10. |
| `creatable` | User can type a value not in the list to create a new option. |
| `grouped` | Options organized into labeled sections. |

## Anatomy

- **Trigger** — the closed state: shows current value (or placeholder), chevron icon.
- **Dropdown panel** — appears on trigger click. Contains the option list.
- **Option** — individual selectable item. Can include icon, description, badge.
- **Search field** — appears inside the dropdown for searchable variant.
- **Selected indicator** — checkmark or highlight on the active option.
- **Clear button** — appears in the trigger when a value is selected (optional, omit when selection is required).
- **Multi: tag list** — selected items shown as removable tags inside the trigger, or as a count badge ("3 selected").

## States

| State | Behavior |
|---|---|
| `default` | Trigger shows placeholder or current value. |
| `open` | Dropdown visible. Focus moves into the option list. |
| `focused` | Trigger has keyboard focus — visible focus ring. |
| `option-hover` | Individual option highlighted on mouse/keyboard navigation. |
| `option-selected` | Active selection marked with checkmark or fill. |
| `disabled` | Trigger not interactive. Reduced opacity. `aria-disabled`. |
| `error` | Red/destructive trigger border + error message below. `aria-invalid`. |
| `loading` | Spinner in trigger — for async option loading. |
| `empty` | No options match the search query — show "No results" message. |

## Keyboard navigation

- `Space` / `Enter` — open dropdown when trigger is focused.
- `Arrow Down` / `Arrow Up` — navigate options.
- `Enter` / `Space` — select focused option.
- `Escape` — close dropdown, return focus to trigger.
- `Tab` — close dropdown, move focus to next element.
- Type-ahead: typing a character jumps to the first matching option (non-searchable variant).

## Accessibility

- Trigger: `role="combobox"`, `aria-haspopup="listbox"`, `aria-expanded`.
- Dropdown: `role="listbox"`.
- Options: `role="option"`, `aria-selected`.
- Selected option announced on selection change via `aria-live` or focus management.
- For multi-select, each selected tag's remove button needs an `aria-label` ("Remove [option name]").
- `aria-invalid` + `aria-describedby` for error state.

## Dropdown positioning

- Open below the trigger by default.
- Flip above if insufficient space below (viewport collision detection).
- Max height with scroll — never let the dropdown overflow the viewport.
- Z-index management — must appear above other UI elements.

## Mobile behavior

- On mobile, consider deferring to the native `<select>` for single-select (native pickers are familiar and accessible). Custom selects add value mainly on desktop or when options need rich content.
- For multi-select and searchable, custom UI is necessary.

## What NOT to do

- Do not use a select for fewer than 4–5 options — use radio buttons instead.
- Do not close the dropdown on single-select before the user can see what they picked — brief flash of the selection state builds confidence.
- Do not trap focus inside the dropdown — `Escape` must always close it.
