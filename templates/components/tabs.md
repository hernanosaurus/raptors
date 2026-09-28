# Component spec: Tabs

Tabs organize content into sections within the same page context. They allow navigation between views without a full page load. The active tab's content is visible; inactive tabs' content is hidden.

## When to use tabs

- Multiple views of the same entity (e.g. user profile: Overview / Activity / Settings).
- Parallel content sets that don't need to be compared (e.g. Monthly / Quarterly / Annual).
- Reducing vertical scrolling by separating content into logical sections.

Do NOT use for:
- Sequential steps or workflows (use a stepper/wizard).
- Navigation between entirely different pages (use primary navigation).
- More than 5–7 tabs — consider a different layout (sidebar nav, dropdown).
- Nesting tabs within tabs — almost always a sign the information architecture needs rethinking.

## Variants

| Variant | Use case |
|---|---|
| `line` | Underline indicator. Default for most product UIs. Clean, minimal. |
| `pill` | Filled/rounded active tab. Slightly heavier visual weight. |
| `boxed` | Tab looks like a folder tab. Classic, high contrast. |
| `vertical` | Tabs on the left side. Better for many tabs or long labels. |
| `underline-full` | Full-width underline spans the tab bar. Used for top-level page tabs. |

## Anatomy

- **Tab list** — the row of tab triggers. `role="tablist"`.
- **Tab trigger** — individual tab label. `role="tab"`. Active indicator (underline, fill, etc.).
- **Active indicator** — visual marker for the selected tab. Can animate between tabs.
- **Tab panel** — the content associated with the active tab. `role="tabpanel"`.
- **Badge / count** — optional. Number or status indicator inside a tab label ("Messages (3)").
- **Icon** — optional. Icon before or instead of label (icon-only tabs require `aria-label`).

## Controlled vs uncontrolled

- **Uncontrolled** — internal state manages the active tab. Simplest for static content.
- **Controlled** — parent component controls the active tab via props/state. Required when:
  - The active tab must be set programmatically (e.g. from URL query params).
  - Tab selection triggers side effects (data fetch, route change).
  - Deep-linking: active tab reflected in the URL (`?tab=settings`).

Deep-linking is strongly recommended — users should be able to share a URL that opens a specific tab.

## States

| State | Behavior |
|---|---|
| `active` | Current tab. Content visible. Visual indicator applied. `aria-selected="true"`. |
| `inactive` | Other tabs. Content hidden (`hidden` attribute or `display: none`). `aria-selected="false"`. |
| `hover` | Subtle color change on inactive tab hover. |
| `focus` | Visible focus ring on the focused tab trigger. |
| `disabled` | Tab cannot be selected. Reduced opacity. `aria-disabled="true"`. Show a tooltip explaining why. |
| `loading` | Tab content is fetching. Show a skeleton or spinner inside the panel. The tab itself is active. |

## Keyboard navigation (ARIA tabs pattern)

This is a hard requirement for accessibility:

- `Tab` key — moves focus into and out of the tab list (to the first/active tab, then to the panel).
- `Left arrow` / `Right arrow` — moves focus between tabs. Wraps around.
- `Up arrow` / `Down arrow` — for vertical tab lists.
- `Enter` / `Space` — activates the focused tab (in manual activation mode).
- **Automatic vs manual activation:**
  - Automatic (default): focus + arrow key immediately activates the tab. Simpler, better for small content.
  - Manual: focus moves with arrows, but `Enter`/`Space` is required to activate. Better for tabs that trigger heavy data fetches.
- `Home` — focus first tab.
- `End` — focus last tab.

## Animation

- Active indicator slides/transitions to the new tab position (don't just snap).
- Duration: ~150–200ms ease.
- Tab panel content: optional fade in. Keep it subtle — heavy animations on tab switch feel slow.
- Respect `prefers-reduced-motion`.

## Content loading

- If tab content is loaded lazily (on first activation): show a skeleton or spinner inside the panel.
- Once loaded, content is cached — switching back to a previously visited tab shows it instantly.
- If content must always be fresh (live data): reload on each activation, but show the previous content while loading to avoid blank flashes.

## Overflow handling

When there are too many tabs to fit the container width:
- **Scroll** — the tab list scrolls horizontally. Show scroll shadow hints at edges. Avoid — users don't know there are more tabs.
- **Dropdown overflow** — visible tabs + a "More" dropdown for the rest. Cleaner than scroll.
- **Wrap** — tabs wrap to a second line. Avoid — breaks the visual alignment.

Best approach: if you have > 5–6 tabs, reconsider the IA. A left sidebar navigation handles many items much better.

## Accessibility

- Tab list: `role="tablist"`, `aria-label="[section name]"`.
- Tab trigger: `role="tab"`, `aria-selected`, `aria-controls="[panel-id]"`, `id="[tab-id]"`.
- Tab panel: `role="tabpanel"`, `aria-labelledby="[tab-id]"`, `id="[panel-id]"`, `tabindex="0"` (so panel receives focus and is keyboard-scrollable).
- Inactive panels: `hidden` attribute (not just CSS `display: none` — use the HTML attribute).
- Icon-only tabs: `aria-label` on the tab trigger.
- Disabled tabs: `aria-disabled="true"` (not the `disabled` attribute — that removes it from keyboard navigation).

## What NOT to do

- Do not use tabs for a sequential process — use a stepper.
- Do not nest tabs inside tabs.
- Do not hide content that should always be visible — tabs are for optional views.
- Do not implement arrow-key navigation wrong — this is the most common accessibility failure in custom tab components.
- Do not use `display: none` alone on inactive panels without also setting `hidden` — some screen readers still read hidden panels.
