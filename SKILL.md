---
name: html-doc-presentation
version: 1.4.0
description: |
  Build a self-contained HTML one-pager or slide-deck that augments or replaces a long document, leveraging HTML's affordances (interactive tables, syntax-highlighted code, SVG diagrams, tabs, accordions, quizzes, light/dark theme) for higher accessibility, scannability and shareability.

  Use when: (1) User has a long doc and wants to make it digestible/shareable as HTML, (2) User asks for a "doc HTML", "presentation HTML", "one-pager", "HTML companion", "slide deck", "presentation support" of an existing reference, (3) User wants to leverage HTML over Markdown for a PR review artifact, onboarding doc or knowledge transfer, (4) User wants an interactive version of a static doc, (5) User wants a deck to present work live (sprint review, demo).

  Triggers: "doc HTML", "presentation HTML", "HTML one-pager", "slide deck", "support de présentation", "augment markdown", "markdown to HTML", "HTML companion", "HTML version".
---

# HTML Doc Presentation

Transform a long Markdown source into an interactive, scannable HTML one-pager. The HTML doesn't replace the Markdown — it gives readers a faster, richer way to consume the same content.

## Core principle

**Audit content first, design second, engineer third.** Most of the iteration cost when building HTML doc companions comes from missing content gaps that surface only after the visual is built. Front-load the audit.

## Workflow

### Phase 1 — Content audit (before any HTML)

Read the source material in full. The source is usually a Markdown doc, but it
can also be a codebase, git history, an issue tracker, or a conversation — when
there is no single document, **gather and ground the content first** (read the
files, run `git log` / list PRs / read configs) so claims are verifiable, then
apply the same audit. Never assert a fact in the HTML you have not confirmed in
the source.

Apply this checklist:

1. **Prerequisite vocabulary** — does the doc use terms readers may not know? List them. Plan an explicit primer section. Don't assume vocabulary based on the doc's domain — assume a reader who knows the project but not the field.

2. **Ex-nihilo references** — does the doc mention files, rules, concepts, or tools that were created by the work it describes, without saying so? Every such reference needs grounding:
   - "didn't exist before"
   - "created at step/commit X"
   - "replaces Y"
   - or explicit "this was already there before".

3. **Tool / rule introductions** — for every tool, library, lint rule, or convention mentioned, check coverage of the 4-step template:
   - **What** it does (one sentence).
   - **Why** it exists (the invariant it protects, not just its mechanics).
   - **Concrete example** — minimal before/after.
   - **What to do when it triggers** (workflow).
   A bare table or list of rules is surface, not pedagogy.

4. **Refactor narration coherence** — for any "X is now in Y" or "we extracted Z" claim, verify the narrative pipeline: problem observed → solution applied → pattern generalised. Skip any of these and the reader can't reproduce the reasoning.

5. **TL;DR sizing** — count the substantive ideas in the source. A 3-bullet TL;DR for a 700-line doc is undersized. Heuristic: ~1 TL;DR bullet per 100 lines of substantive prose. Test: a reader who only reads the TL;DR should understand the core thesis and decisions.

6. **Metric & status honesty** — before promoting any number to a hero metric or a chart, ask what story it tells. A metric can be accurate yet misleading: commit counts, lines changed, or ticket counts often misrepresent contribution and create a false impression. Prefer metrics that reflect *value* (scope owned, decisions made, problems solved); drop or reframe any that mislead even when correct. **Source-of-truth check** — when the source is itself a *secondary summary* (a worklog, a recap, an earlier deck/analysis), treat its numbers and status claims as unverified: re-derive metrics from the primary record (git, issue tracker, code), and distinguish *shipped* from *claimed*. "Done" / "resolved" in a summary is frequently architectural intent, not delivered state — verify each before showing it as resolved (a face-to-face *before → today* table with honest "shipped / in progress / not yet" beats a row of green checks).

7. **Attribution honesty** — when the doc credits work to a named person (especially one who may be in the audience), verify authorship from the primary record (`git show <commit> --format=fuller`: author vs committer, dates), not from a second-hand claim. Contribution is sensitive and routinely misattributed in summaries; getting it wrong in front of the person is a real failure. When two sources disagree on who did what, resolve it with one authoritative command before asserting. Credit the *structuring* base concretely (what existed, its scope) rather than vaguely ("not starting from zero").

Output of Phase 1: a list of gaps to fix in the HTML output (and ideally also in the source).

### Phase 2 — Doc architecture (skim path)

**First, pick the format.** Two layouts carry the same content:

- **Scroll-doc** (default) — reader scrolls and scans freely, sticky nav +
  scroll-spy. Best for solo reading at the reader's own pace.
- **Slide-deck** — one section visible at a time, sidebar step list, keyboard
  advance. Best when the doc will be *presented live*, or the user asks for a
  "deck", "slides", or "presentation support".

If you choose the slide-deck, read `references/slide-deck-format.md` for the
navigation mechanics, the display-collision gotcha, and the print stylesheet —
the steps below still apply, with the sidebar replacing the sticky scroll-nav.

Every HTML doc longer than one viewport needs an explicit skim path. Design it before writing sections:

1. **Reading-time chip** in the hero — both skim and full-read durations. Reader chooses depth on entry.
2. **Hero metrics** — 5–8 key numbers that frame scope, impact, and reassurance ("0 regressions", "N rules enforced"). Counters can animate on intersection if appropriate.
3. **TL;DR card** — the calibrated bullets from Phase 1 step 5, placed above the fold or directly after hero metrics.
4. **Three entry points** — a doc should serve three reader profiles:
   - **Concept-first** (TL;DR + key ideas) — for the skim reader.
   - **Search-first** (interactive table with filter) — for the reader who knows what they're looking for.
   - **Narrative-first** (sequential sections with anchors) — for the deep reader.
5. **Sticky nav with scroll-spy** — anchor links per section, active state on current scroll position. Mandatory above ~5 sections.
   - **Horizontal top-bar** when there are ≤6 short labels.
   - **Vertical left sidebar** beyond ~6 sections, or when labels are long, or when sub-entries are needed — a top-bar wraps to a second line and becomes unreadable past ~7 entries (verified failure mode). Sidebar: sticky full-height column + its own scroll if the list overflows + active-link indicator on the left edge + collapse to a top hamburger under ~900px. Sub-entries indent under their parent for `§N.x` nesting. Don't retrofit: pick the layout in Phase 2 from the planned section count, since switching mid-build forces a CSS rewrite.
6. **Section numbering** — §0, §1, §2… helps readers track depth and reference sections in discussion.

### Phase 3 — Interactive UX

For every interactive element, design all the visual states explicitly:

| Element type | States to design |
|---|---|
| Clickable card / link | idle, hover, focus, visited (if meaningful) |
| Tab / segmented control | idle, hover, selected, focus-visible |
| Quiz option | idle, hover, selected, correct (selected), correct (revealed-but-not-selected), wrong (selected), disabled (other) |
| Toggle (theme, filter) | each state + transition |
| Input (search) | empty, focused, with-value, no-results |
| Decision / action checkbox | unchecked, checked, persisted-across-reload |

For state-rich elements (quiz, multi-state toggles), use **explicit labels or icons** to distinguish similar states:
- "Your answer" badge on the option the user clicked.
- "Correct answer" badge on the right option when revealed.
- ✓ / ✗ icons. Color alone is insufficient (accessibility + similar-state confusion).

**Visual metaphor honesty** — don't ship a metaphor that doesn't render well. If a "timeline" line is too subtle to see, drop the line and use numbered cards. If a "flow diagram" is too cramped, simplify or split. A clean simple layout beats a fancy broken metaphor.

**Design restraint — avoid the generic-AI look.** A doc that screams "generated" loses trust. Default away from the tells:
- No purple/violet gradient hero, no full-bleed gradient backgrounds.
- A system font stack reads less templated than the ubiquitous `Inter`.
- Don't centre everything — left-align body text, tables, and long-form content.
- Don't pill-round every element; pick one restrained radius and hold it.
- Encode severity/status with a thin coloured side-border or a small dot, **not** a loud full-fill badge on every row — reserve saturated fills for the rare real alert, so the signal stays meaningful.
- Restraint over decoration: every colour, border, and shadow earns its place. A calm, editorial layout reads as more credible than a busy one — and degrades better when classes are stripped.

**Decision / action tracking (review & audit docs).** When the doc exists to *drive decisions* (PR review, audit, RFC), make it a working surface, not a passive read: render a checkbox per open decision/action, persisted to `localStorage` (same mechanism as the theme) so ticks survive a reload. Surface the open decisions in their own block above the findings, and let the findings table filter to a "to decide" view. The reader leaves with a tracked checklist, not just an impression.

### Phase 4 — HTML engineering checklist

Single-file HTML one-pager, Tailwind via CDN, vanilla JS, optional Prism for syntax highlighting:

1. **Unique IDs everywhere** — never have `<section id="X">` and `<div id="X">` together. `document.getElementById` returns the first match; `innerHTML = ...` wipes the parent silently. Use distinct IDs (e.g. section anchors vs data containers).

2. **Theme init inline in `<head>`** — before any paint. Inline script reads localStorage + `prefers-color-scheme`, sets `document.documentElement.dataset.theme`. If you defer this to the end of the body, you get a flash of unstyled theme (FOUC).

3. **CSS variables for theme tokens** — define them on `:root` AND `[data-theme="light"]` (or whatever variants). Every component reads tokens via `var(--name)`. Avoid hardcoded colors in component CSS.

4. **SVG with hardcoded fills → wrap in a fixed-theme container** — SVGs with `fill="#xxx"` don't adapt to theme. Either rewrite to `currentColor` and use stroke/fill via CSS, or wrap the SVG in a `force-dark` (or `force-light`) container that overrides the parent theme.

5. **Prism component load order** — when using Prism with dependent components: `core → typescript → jsx → tsx`. Components that extend others (tsx extends jsx, jsx extends markup) fail silently if their dependency isn't loaded yet. Verify by counting tokens: `document.querySelectorAll('.token').length` should be non-zero after page load.

6. **`closest()` with specific selectors** — when looking for an ancestor, beware that `closest()` matches the element itself if it matches the selector. If both parent and child carry the same data attribute, `closest('[data-X]')` returns the child. Use a more specific selector (`closest('.card[data-X]')`) or distinct attributes for parent and child.

7. **External links for shareable references** — for commits, branches, issues, design files: add `target="_blank" rel="noopener noreferrer"`. Use full hashes when possible (short hashes resolve but full is bulletproof). Add a subtle "↗" indicator so users know it leaves the doc. If `target="_blank"` hangs on a blank tab (popup blocker / extension), fall back to same-tab navigation.

8. **CDN dependencies trade-off** — Tailwind play CDN, Prism CDN, Google Fonts CDN make the doc lightweight and portable BUT network-dependent. Acceptable for review artifacts and onboarding docs. Not acceptable for archived/offline-first docs — in that case bundle.

9. **Toggled-element display collision** — a tab-panel or slide hidden with `.panel { display: none }` / `.panel.active { display: block }` breaks if another class on the same element sets `display` (e.g. `.card { display: grid }`): the non-active panel still renders. Only the `.active` selector may set `display` on a toggled element — see `references/slide-deck-format.md`.

10. **Print stylesheet** — if the doc may be printed or exported to PDF (decks especially), add an `@media print` block: hide nav chrome, force every `<details>` open and every hidden tab-panel/slide visible, give slides page breaks. A print that shows only the active tab is a broken export.

### Phase 5 — Verification discipline

Don't build the whole doc then test at the end. Smoke-test in browser every 2–3 sections:

1. **Render check** — open the file via local HTTP server (browsers block file:// XHR + some MCP setups can't load file://). Use `python -m http.server PORT` or `npx serve`.
2. **JS console check** — read console for warnings/errors after each test pass.
3. **Interactive flows** — click every tab, every toggle, answer every quiz question. Don't trust your own JS — verify DOM state transitions.
4. **Theme toggle** — click both directions. Inspect SVGs, charts, code blocks in both modes.
5. **Responsive sanity** — resize the window. At minimum check mobile (~375px) and desktop (~1280px).
6. **Defeat stale cache** — after editing the file, a plain reload may serve the cached old version and make you debug a bug you already fixed (or miss one you didn't). Force a fresh load: append a cache-busting query (`?v=<timestamp>`) or hard-reload. If a fix "didn't work", re-check with a busted cache before investigating further.

7. **Smooth-scroll vs screenshot timing** — with `scroll-behavior: smooth`, a screenshot taken immediately after a wheel-scroll (especially via browser automation) can capture a transient blank frame mid-animation, making you chase a layout bug that isn't there. Wait for the scroll to settle (or re-screenshot), or jump by anchor click rather than wheel-scroll. The page is fine; the capture caught it moving.

Track findings as you go. Fix immediately, don't batch. Build order: hero + TL;DR → content sections → interactive elements → theme toggle → external links, testing after each — so bugs don't compound and content gaps surface early, before the structure is hard to change.

## Pre-flight checklist (before writing code)

- [ ] Read / gathered the source material in full; every claim is verifiable.
- [ ] Listed prerequisite vocabulary that needs introduction.
- [ ] Identified ex-nihilo references that need grounding.
- [ ] Verified all tool/rule introductions have the 4-step coverage.
- [ ] Sized the TL;DR proportional to source length.
- [ ] Checked every metric for honesty — none creates a false impression.
- [ ] Chosen the format (scroll-doc vs slide-deck).
- [ ] Designed the 3 entry points (concept / search / narrative).
- [ ] Decided light/dark theme strategy (if applicable).
- [ ] Listed external references that need linking (commits, tickets, design files).
- [ ] Decided whether the doc drives decisions (if so, plan a persisted decision/action tracker).

## Delivery checklist (before declaring done)

- [ ] All IDs unique.
- [ ] Theme init inline in `<head>` (if light/dark).
- [ ] All interactive elements have visual feedback for every state.
- [ ] Smoke-tested every section in browser.
- [ ] Every external link opens in new tab with `rel="noopener noreferrer"`.
- [ ] Console clean of warnings on page load.
- [ ] Tested theme toggle end-to-end (if applicable).
- [ ] Responsive check at mobile and desktop widths.
- [ ] Reading-time estimate matches actual.
- [ ] No metaphor that renders broken or invisible.
- [ ] Every tab-panel / slide toggles correctly — exactly one visible at a time.
- [ ] Print / PDF export shows all content (if a print stylesheet is in scope).
- [ ] Verified with a busted cache, not a stale reload.
- [ ] Doc still loads if a CDN is slow (graceful degradation acceptable, total failure not).
- [ ] Design-restraint pass — no generic-AI tells (gradient hero, everything centred, loud full-fill badges on every row).
- [ ] Decision/action checkboxes persist across reload (if the doc has a tracker).

## When to use HTML over plain Markdown

HTML earns its weight when:
- The doc is long enough that scrolling > scanning would be a real cost.
- The content has structured data that benefits from filtering/search (correspondence tables, lookup tables).
- Side-by-side comparisons (diffs, before/after) are central.
- The doc will be reviewed in a PR or shared as a one-off artifact.
- Light interactivity (quizzes, tabs, toggles) helps comprehension.

HTML is overkill when:
- The doc is short (one screen).
- The content is purely sequential prose.
- The reader will consume it primarily via terminal / pager / git diff.

When in doubt, write the Markdown first. The HTML companion is an augmentation, not a replacement.
