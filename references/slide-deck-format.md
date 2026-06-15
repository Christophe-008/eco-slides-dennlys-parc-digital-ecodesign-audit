# Slide-deck format

The scroll-doc and the slide-deck are two layouts for the same content. Pick
the format **before** designing the Phase 2 architecture — it changes the
navigation model.

## Scroll-doc vs slide-deck — when to use which

**Scroll-doc (default).** Reader controls pace, scrolls and scans freely,
sticky nav + scroll-spy. Use for reference docs, onboarding, PR artifacts —
anything consumed solo at the reader's own speed.

**Slide-deck.** One section visible at a time, sidebar step list, keyboard
advance. Use when:

- the doc will be **presented live** — someone narrates while an audience
  watches a screen,
- the user asks for a "deck", "slides", "presentation support", "support de
  présentation".

The deck format enforces *one idea per slide* structurally. A deck can still
be read solo — the sidebar doubles as a table of contents.

## Deck mechanics

Layout: CSS grid `[sidebar | slide-area]`. The sidebar is a fixed step list.
The slide-area holds every slide absolutely positioned and stacked; only the
`.active` slide is shown (toggle `opacity` + `pointer-events`).

Provide the **whole** navigation surface — readers and presenters differ:

- sidebar items (jump to any slide),
- prev / next buttons,
- keyboard: `←` / `→` (plus `PageUp` / `PageDown`, `Space`), `Home` / `End`,
  digit keys `1`–`9` for direct jump,
- a progress bar (slide N of total),
- hash sync (`#s3`) via `history.replaceState` so a slide is linkable and
  survives a reload. Also add a `hashchange` listener that jumps to the target
  slide — without it a deep-link only works on a *fresh* load, and URL-driven
  navigation (including test automation) can't change the slide in place.

Guard the keyboard handler: ignore key events when focus is in an
`input` / `textarea`, and when a modifier (`ctrl` / `meta` / `alt`) is held —
otherwise you hijack browser shortcuts.

On every slide change, reset the slide's `scrollTop`. A slide taller than the
viewport otherwise keeps its old scroll position when revisited.

## Display-collision gotcha (decks AND tabbed content)

A slide or tab-panel hidden with `display: none` / `.active { display: block }`
**breaks** when another class on the same element also sets `display`:

```css
.panel { display: none; }
.panel.active { display: block; }
.card { display: grid; }   /* element has class="panel card" */
```

`.card` has equal-or-higher specificity and no `.active` qualifier, so a
non-active panel still renders as `grid` — every panel shows at once.

Fix: only the `.active` selector may set `display` on a toggled element.

```css
.panel { display: none; }
.panel.card { gap: 14px; }            /* non-display props only */
.panel.card.active { display: grid; } /* display set only when active */
```

## Testing a deck via browser automation

Driving a deck through a browser-automation tool (Chrome MCP / CDP) has three
traps that quietly waste time:

- **Synthetic key events need page focus.** A digit / arrow keypress sent right
  after load often no-ops — the document isn't focused, so the keyboard handler
  never fires. Click into the page (or click a sidebar item) once before relying
  on keys, or just drive navigation by clicking nav links.
- **Nav coordinates drift.** If the sidebar styles "visited" items differently
  (a `·` marker, a border, bold), each visit changes item heights and the whole
  list shifts a few pixels — coordinate clicks then land one item off.
  Re-screenshot before every click, or click by element ref / scroll-into-view
  rather than fixed coordinates.
- **Hash-only navigation won't re-render.** Pointing the tab at `#sN` while the
  page is already loaded does nothing without a `hashchange` listener (see Deck
  mechanics). To force a specific slide in a test, append a *changing*
  cache-buster query (`?v=12#s12`) so the page actually reloads and reads the
  hash on load.

## Print / PDF

A deck should export to PDF cleanly — reviewers and examiners print. Add an
`@media print` block:

- `display: none` on sidebar, nav controls, progress bar,
- slides become `position: relative`, `opacity: 1`, `page-break-after: always`,
- force every collapsed `<details>` open and every hidden tab-panel visible —
  a print must show **all** content, not just the active slide/tab,
- strip the `↗` external-link affordance (meaningless on paper).

Bind a key (e.g. `P`) to `window.print()` and advertise it in the sidebar.
