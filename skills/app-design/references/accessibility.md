# Accessible on every device

An app is used with a mouse, a finger, a keyboard and a screen reader, on a
phone and a laptop, in Chrome, Safari, Edge and Firefox, light or dark, zoomed
in or with high contrast on. These rules come from auditing real apps on
Supersecret; each one is a mistake agents made. Guide topic `ui` has the same
rules in short. The company's standards win where they say otherwise, but
never below WCAG 2.2 AA.

## Build it right

**Names.** Every input has a `<label>`. Every icon-only button has an
`aria-label` that names the action. A button that holds a whole item (a card,
a tile) gets one `aria-label` sentence, or screen readers read the pieces run
together:

```jsx
<button className="card" aria-label="Book the venue, due tomorrow, 3 of 5 checked, for Sam Sample">
```

**Widgets.** Use the native element when the design allows. When you build
your own, follow its pattern in the WAI-ARIA Authoring Practices
(w3.org/WAI/ARIA/apg/patterns):

| Widget | Must have |
|---|---|
| Dropdown | trigger `aria-haspopup="listbox"` + `aria-expanded`; `role="listbox"` with `role="option"` + `aria-selected`; focus moves by `aria-activedescendant` or a roving `tabindex`; arrows, Home/End, Enter, Escape |
| Menu | trigger `aria-haspopup="menu"`; `role="menu"`; items `role="menuitem"`; any wrapper `role="none"`; arrows move between items |
| Toggle | `<button aria-pressed>` |
| Custom checkbox | `<button role="checkbox" aria-checked>` |
| Dialog | `<dialog>` with `showModal()`, `aria-labelledby` its title; focus returns to the opener on close |
| Calendar | the date picker dialog pattern: a `role="dialog"` labelled with the month and year, the days in a `role="grid"` of rows and `gridcell`s, each day a button named with its full date; one day in the tab order, arrows move by day and week, Page Up/Down by month, Enter picks, Escape closes |

**Escape** closes only the innermost thing: stop the event (`preventDefault`
and `stopPropagation`) in the popup, so a dialog around it stays open.

**Focus is always visible.** Never remove the outline without a replacement.
An input inside a styled box (a search with an icon) rings the box:
`.search:focus-within { outline: 2px solid …; outline-offset: 2px; }`.

**After an action, focus goes somewhere sensible.** Closing a dialog returns
to what opened it. Deleting an item moves focus to the next one (or the list).

**Dragging always has another way** (WCAG 2.5.7): a "Move to…" select or
menu, and the arrow keys (Space picks up, arrows move, Space drops, Escape
puts back), announced in a live region. On touch screens a drag starts after a
press-and-hold of about 350ms; until then a swipe scrolls.

**Canvases and anything zoomable.** Controls on the content (a frame's ⋯)
never shrink below their screen size when zoomed out:
`transform: scale(max(1, calc(1 / var(--zoom))))`. Zoomed in, they grow with
the content, which is fine.
Something that gets focus while off screen pans into view.

**Filters hide.** What does not match a search or filter is hidden, not faded:
faded text fails contrast. Say the count in a live region ("3 cards match"):
a `<p aria-live="polite">` hidden visually with the app's own `.sr-only`
class (`position: absolute; width: 1px; height: 1px; overflow: hidden;
clip-path: inset(50%); white-space: nowrap;`).

**Undo over asking.** Delete at once, keep the item for a while on the server
(a `deleted_at` column), and show "Deleted “Spring launch”. Undo" for about 8
seconds where the result shows (`role="status"`).

## Colour

- Text 4.5:1, large text and icons 3:1, in light and dark. Measure; do not
  eyeball. Status tints are the usual failure: a warning word on its own pale
  background. Pull the word toward the text colour:
  `color: color-mix(in srgb, var(--ui-warning) 65%, var(--ui-text));`
- Same-grey traps in dark mode: a chip or icon tile on a card can vanish when
  both use the same surface grey. Step the inner one up a level.
- High contrast (`@media (forced-colors: active)`) drops backgrounds and
  shadows. Give cards, inputs, popovers and dialogs `border: 1px solid
  CanvasText`, selected states `outline: 2px solid Highlight`, and keep
  meaningful colour dots with `forced-color-adjust: none`.

## Size and touch

- 375px wide with no sideways scroll; 200% zoom (a 640px window) still usable.
- Touch targets 44×44px on phones, never under 24×24px (WCAG 2.2): a ✕ on a
  chip needs its own 24px box.
- A sticky bottom bar on phones: `scroll-padding-bottom` on the scroller, so
  the focused item is never under the bar.
- Inputs 16px on phones (Safari zooms on smaller).
- Things people press and hold: `user-select: none; -webkit-user-select: none;
  -webkit-touch-callout: none;`.

## Browsers

- Use features MDN marks "Baseline: widely available". `<dialog>`, `:has()`,
  `color-mix()`, `oklch()`, `dvh` and `inert` are; anything newer needs a
  check and a fallback.
- Firefox puts scrolling areas in the tab order: style their focus, do not
  hide it.
- Feature-detect before calling what some browsers lack
  (`if ("vibrate" in navigator) …`).

## Check it

Use a browser signed into the workspace to run the checks below on the app or its preview. Fix failures you observe. If you cannot open the private link, check the target version with `supersecret_app_status` and run available app tests with `supersecret_app_test`. Give the person the returned link, identify any browser checks still pending, and describe one action they can take there and the result they should see.

1. **Scan every state.** Open each screen and each popup (menu, dialog,
   picker, filter) and run axe-core on it, or Lighthouse's accessibility
   audit. The React starter has an accessibility test that runs axe on the
   screens in `npm test`; add your screens to it. Zero violations.
2. **Keyboard only.** Tab from the top of each screen: every stop has a ring,
   the order follows the page, everything is reachable, Escape closes the
   innermost popup, and focus comes back after a dialog closes.
3. **Phone and zoom.** The main tasks at 375px with touch, and at 200% zoom.
4. **Light, dark, high contrast.** Edges, selected states and focus still show.
5. **Two browser engines at least.** Chrome, and Safari or Firefox.

With Playwright, one script covers 1–5: launch `chromium`, `firefox` and
`webkit`; use `colorScheme`, `forcedColors: "active"`, `reducedMotion`,
`hasTouch` and a 375px viewport; inject `axe.min.js` with `addScriptTag` and
call `axe.run()`; press Tab and read `document.activeElement`. Load each state
on a fresh page (`goto("about:blank")` first): a single-page app keeps what
the last step left open.
