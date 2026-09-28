# Component spec: Skeleton

A Skeleton is a placeholder that mimics the shape and layout of content while it loads. It prevents layout shift, signals that content is coming, and feels significantly faster than a blank screen or a centered spinner.

## When to use skeleton vs spinner

| Use skeleton | Use spinner |
|---|---|
| Content has a known shape (cards, tables, text blocks, images) | Content shape is unknown (e.g. a dialog that could be anything) |
| Loading takes > ~300ms | Quick operations (< 300ms) — show nothing, then the content |
| Multiple items load together (a list, a grid) | A single isolated element loads (a button submitting, a modal opening) |
| First page load, route transition | Action feedback (button click, form submit) |

Rule of thumb: **skeleton for layout-level loading, spinner for element-level loading**.

## Anatomy

A skeleton is a set of gray shapes that reproduce the layout of the real content:
- **Rectangle** — represents images, video thumbnails, banners, and containers.
- **Circle / avatar** — represents profile photos and avatar icons.
- **Text line** — represents a line of text. Width varies to simulate natural text lengths.
- **Short text line** — represents a heading (wider and slightly taller than body lines).

## Shape sizing rules

- Match the dimensions of the real content as closely as possible — the skeleton's job is to prevent layout shift.
- Text lines: use the actual `line-height` and approximate the width (titles: 60–80% of container width; body lines: 80–100% with the last line 40–60% to simulate a natural paragraph end).
- Images: exact dimensions of the `<img>` or media container.
- Cards: skeleton fills the same bounding box as the loaded card.
- Tables: skeleton rows match the table's actual row height.

## Animation

Two standard options — pick one and use it consistently:

| Animation | Description | When to use |
|---|---|---|
| `shimmer` | A sheen of light sweeps left to right across all skeleton shapes. The shimmer is a gradient that moves. | Default. Communicates active loading clearly. |
| `pulse` | All shapes fade between full opacity and ~50% opacity. Slower, gentler. | When shimmer feels too busy (e.g. many cards side by side). |

**Shimmer implementation:** a pseudo-element or wrapper with a moving linear-gradient (`background-position` animation from -100% to 200%). The gradient should sweep all skeletons in sync — a single animation keyframe shared across all shapes, not per-element.

**Pulse implementation:** `opacity` keyframe animation (1 → 0.5 → 1). Shared timing across shapes.

Duration: 1.2–1.8 seconds per cycle for both.

**`prefers-reduced-motion`:** disable all animation. Skeleton shapes remain static gray. This is a WCAG requirement.

## Color

- Base: a light gray tone (e.g. `#E0E0E0` on white, `#3A3A3A` on dark backgrounds).
- Shimmer highlight: slightly lighter than the base.
- The skeleton should use the same background as the surrounding surface — don't use pure white skeletons on a gray background.
- Respect the design system's gray scale — use existing tokens.

## Component skeletons

Each major component that loads data has a corresponding skeleton shape:

### Card skeleton
- Rectangle for media/image slot.
- Short wide bar for title.
- 2–3 text lines of varying width for body.
- Small bar for footer/metadata.

### Table skeleton
- Header row: real column labels (no skeleton for headers — they're static).
- Body rows: 5–10 skeleton rows. Each row has short bars in each column cell.
- Keep column widths consistent with the loaded state.

### Text block skeleton
- 3–5 text lines at body text height.
- Last line: 40–60% width (natural paragraph ending).

### Avatar + name (list item)
- Circle for avatar.
- Short bar for name.
- Longer bar for subtitle/email.

### Page header skeleton
- Wide short bar for page title.
- Medium bar for subtitle.

## Timing

- Show skeleton **immediately** when a fetch begins (no delay, no flash of loading).
- If data resolves in < 300ms, skip the skeleton — transition directly to content (avoid a flicker of skeleton for very fast responses). Implement with a minimum skeleton duration or a short delay before showing the skeleton.
- Skeleton disappears when content is ready — replace it with real content. The transition should be smooth (fade in the content, fade out the skeleton) to avoid jarring switches.

## Accessibility

- Skeleton containers: `aria-busy="true"` on the parent element while loading.
- Add a visually hidden live region or text: `aria-label="Loading [content description]"` or a screen-reader-only element that says "Loading content…".
- When content loads, `aria-busy` is set to `false` or removed. The `aria-live` region announces "Content loaded" (or the screen reader detects the focus/DOM change).
- Skeleton shapes themselves: `aria-hidden="true"` — they carry no meaningful information.
- Do not put skeleton shapes in focus order (no `tabindex`).

## Common mistakes to avoid

- **Layout shift on load:** the skeleton must match the real content dimensions exactly. If the real content is taller, the page jumps when it loads — this is the most common skeleton failure.
- **Skeleton persisting after error:** if a fetch fails, replace the skeleton with an error state — don't leave it spinning forever.
- **Too many independent shimmer phases:** all visible skeletons should animate in sync (same phase), not each on its own offset. A forest of independent shimmers looks chaotic.
- **Skeleton on static content:** don't skeleton-ify content that is always available (navigation, page chrome, static labels).
- **Missing `prefers-reduced-motion` support:** animated skeletons must respect this OS-level preference.
