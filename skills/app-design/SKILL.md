---
name: app-design
description: >-
  Apply workspace branding, layout patterns and accessibility checks when creating or changing a visible Supersecret interface. Consult the company guide for questions about workspace design standards.
---

# App design

A Supersecret app should look like a designer made it, in the company's brand,
and like every other app in the workspace. You get there by composing, not by
inventing: the brand kit gives the company's colours, fonts and shapes,
`assets/ui.css` turns them into a full set of tokens and components, and `references/patterns.md` gives the
layout for each kind of app.

## Company standards come first

Use the current workspace guidance already retrieved for this task, or call `supersecret_guide` with topic `company`. A
workspace's admins can set their own standards there: anything from a line of
guidance to a full design language with its own tokens, type sizes, radii,
patterns, wording and a checklist.

The order is fixed:

1. **Platform rules** (the guide's hard limits): enforced, always.
2. **The company's standards**, wherever they say something. Follow them
   exactly, including when they disagree with this skill: their tokens, their
   sizes, their spacing scale, their button shape, their wording, their view on
   where the logo goes, their checklist.
3. **This skill**, for everything the company's standards leave open.

So this skill is the default look, not the look. In practice:

- **No company guidance beyond the brand kit:** use everything here as written.
  Topic `company` then carries Supersecret's defaults, marked as such; this
  skill is how to build them. Tell the person once that the look is
  Supersecret's default and that an admin can set the company's own. Never
  call a default the company's rule.
- **The company set some topics and not others:** theirs exactly, and the
  defaults for the rest.
- **The company defines tokens or shapes:** still copy `ui.css` for its
  components and layout, and map the company's values onto it at the top of
  `app.css`. Never edit `ui.css` and never keep a default the company has
  replaced:

  ```css
  /* app.css: the company's standards, mapped onto ui.css */
  :root {
    --ui-surface: var(--app-subtle);
    --ui-border: var(--app-line);
    --ui-muted: var(--app-muted);
    --ui-success: var(--app-accent);
    --ui-success-soft: var(--app-accent-bg);
    --r-button: 999px;             /* pill buttons, when only their guidance says so */
    --t-title: 600 28px/1.25 var(--brand-font);
  }
  ```

  Every `--ui-*`, `--s-*`, `--t-*` and `--r-*` token can be set this way.
- **The company gives its own patterns or components** (how a status chip, a
  list row or an empty state looks): build those their way, in `app.css`, and
  use the patterns here only for what they do not cover.
- **The company's rule conflicts with a rule here** (for example "most apps
  don't show the logo" against the shell's header logo, or "light and dark must
  both work"): theirs wins. Do not average the two.
- **The company has its own pre-deploy checklist:** run it first, then "The
  bar" below for whatever it does not cover.

Record what you followed in the style card, so the next session does not
re-decide it.

## Set-up, in every app

1. Link the brand kit, then the stylesheet, then your own styles (guide topic `ui`):

   ```html
   <link rel="stylesheet" href="_supersecret/brand.css">
   <link rel="stylesheet" href="ui.css">
   <link rel="stylesheet" href="app.css">
   <script src="_supersecret/nav.js"></script>
   ```

2. The starters already have `ui.css` and an `app.css` beside it
   (`static-page`, and `react-sqlite-node`, `api-sqlite-node` and
   `api-sqlite-python`, which save data): deploy with `template` and they are
   there, linked. Do not read `ui.css` whole, send it or rewrite it; the parts
   are in `references/patterns.md` and the starter's README. The AI assistant
   starter (`agent-sqlite-node`) has a complete design of its own: build with
   its parts and do not add this file. For an app without a starter, copy
   `assets/ui.css` from this skill into the app as `ui.css`, unchanged.
   Put anything app-specific in `app.css`. An unchanged `ui.css` is what keeps
   apps in one family and lets a later session replace it with a newer one.
3. Start every page from the shell in `references/patterns.md`.

If the workspace serves its own `_supersecret/ui.css` (the guide's `ui` topic
will say so), link that instead and do not copy this one.

## Imagine, then taste

Tidy is not enough: a title over a boxed list or a stack of fields fits any
app and belongs to none. For a new app, have the plan from make-an-app
("Imagine it first") written before you start. Then decide two more things:

- **Signature:** the one thing on the screen only this app could have, drawn
  from its own data. Dates become a line of time (`.track`, `.when`); amounts
  to compare, a bar in each row (`.bars`); the number that decides, huge
  (`.figure`); totals, one line of figures (`.facts`); places or slots, a
  small plan of the real thing; people, their names set large
  (`.list.open`).
- **Loud:** the result, never the input. What people came to find out is the
  largest thing on the first screen, from the first open. Fields are small,
  few and beside or under it, with the usual answer already chosen; a value
  people nudge has big minus and plus buttons, not a field to type in. Every
  row in the same black bar, or a box round every field, is noise.
- **Stage, for an app that does one job** (works something out, ticks
  something off, counts something down): open with `.stage`, the one bold
  surface in the company's colour, holding the answer. Under it `ul.ticks`,
  `.stepper` and `.amount`, close together, with no loose text between.
  `<section class="stage"><p>line</p><p class="figure">7 <small>of 18</small></p><div class="progress" style="--v:.61"></div></section>`.
  A list of records opens with its `h1.answer` instead.

If you can open files, read `references/imagine.md` and `references/taste.md`
now, and the layout you need in `references/patterns.md`. Swap the nouns in
your plan: if it would serve another team just as well, it is not finished.

## Show, don't write

What gives an assistant's app away is a wall of text, or its twin, a wall of
fields. People look; they do not read. This is a hard limit, not a taste:

- **At most about 40 words on a phone's first screen,** besides their own
  data, and no paragraph anywhere people work. Count them.
- **No text about the page.** No subtitle, no intro, no "type over the
  numbers", no "nothing is saved". A marked "Example" is one word. What it
  does, what you assumed and what is not kept go in your reply.
- **Turn the sentence into a thing:** progress is a line, a date is a place on
  a line, a share is a number beside a name, a state is a mark and one word.
- **A row at rest is read, not filled in:** a name, one value. Its controls
  open when it is pressed (`details.fold`), and a name that can be changed is
  `input.plain`. Never the same three fields and a Remove on every row.
- **Ask for the simplest value that gives the answer:** how long, with a
  `.stepper`, not from when to when; a choice of four, not a field.
- **Fold what is done or rare.** A finished group closes to its name. Settings,
  help and the second half of a long list open on a press.

Then cut the words that are left by half and look again. The buttons and
labels must still say exactly what they do. Say a number once.

An app that does one job is these parts and nothing between them. Copy the
shape; the classes are all in `ui.css`:

```html
<main class="page">
  <section class="stage">
    <label for="seats">Seats to hand out</label>
    <input id="seats" type="text" inputmode="numeric" value="18">
  </section>
  <ul class="list open">
    <li><details class="fold">
      <summary><strong>Room 2</strong> <span class="muted">6 people</span> <span class="amount">9</span></summary>
      <div class="row">
        <div class="stepper" role="group" aria-label="People in room 2">
          <button type="button" aria-label="Fewer">−</button><output>6 people</output><button type="button" aria-label="More">+</button>
        </div>
        <button type="button" class="btn quiet">Remove</button>
      </div>
    </details></li>
  </ul>
  <div class="row"><button class="btn primary">Copy the plan</button> <button class="btn">Add a room</button></div>
</main>
```

Things to tick instead of rows: `<section class="group"><h2>Kitchen</h2><ul
class="ticks"><li><label><input type="checkbox"> Gas off</label></li></ul></section>`.

## Rules of the look

These are the defaults. Each one gives way to the company's standards where
they say otherwise.

**Colour.** Only tokens. `--ui-*` in `ui.css` are all derived from the brand
kit, so they follow a rebrand. Never write a hex value, `rgb()` or a named
colour in `app.css`. The brand colour is for the primary action, links and the
selected state: one loud thing per screen. Status uses the four status tokens,
always with a word and a dot, never colour alone.

**Rhythm.** Spacing comes from one scale: `--s-1` 4px, `--s-2` 8, `--s-3` 12,
`--s-4` 16, `--s-6` 24, `--s-8` 32, `--s-12` 48. The beats are fixed:

- 8 between a label and its field, or an icon and its word;
- 16 between fields, and between rows of a form;
- 24 between cards, and between a heading and what it heads;
- 48 between sections of a page.

`ui.css` already sets these distances between its parts. So `app.css` sets no
`margin`, `padding` or `gap` on or between them: added to ours they make the
holes and the jammed headings that look careless. Put parts straight into
`.page`, a heading with its list in a `.group`, buttons that belong together
in a `.row`, and write a distance only inside something you drew yourself.

Nothing gets a spacing value outside the scale. Related things sit closer than
unrelated things; if two gaps look the same, the grouping is unclear.

**The answer first.** The first line of the main screen says what the person
came to find out, from the app's own data: "4 deliveries arrive today", "5 contracts end
this month". It is the largest thing there (`h1.answer`). What people can act
on comes next, and what they cannot steps back (`.group`, `.group.later`).

**Type.** Four sizes only: `--t-title` for the page title (`--t-answer` when
the title is the answer), `--t-head` for
section headings, `--t-body` for everything else, `--t-small` for secondary
lines. One deciding number may be `.figure`. Two weights: 400 and 600. Sentence case everywhere. Numbers in tables
use `.num` (tabular figures, right-aligned).

**Shape.** Radii, borders and shadows come from the tokens. Cards have a border
or a shadow, not both. Do not nest a card in a card.

**Density.** One line per item with one muted secondary line under it. If an
item needs more, it gets its own page.

**Controls.** None keeps the browser's own look. `ui.css` styles selects,
dates, files, checkboxes and the `.seg` switch, with their hover, focus and
disabled states; an app that writes its own styles does the same. When you
change an app, look for a bare one and fix it.

**Its own.** The page is made for this team's work, in their words. No grid of
equal cards, no icons in tinted tiles, no gradients, no numbering that means
nothing.

**Motion.** The brand kit already provides the page entrance and transitions.
Add none of your own except `.skeleton` while loading.

## States, always

Every list and every screen that loads data has all of these that apply:

- **Nothing left**: a filter or search that matches nothing says so in a sentence and offers "Show all".
- **Empty**: `.empty` with what goes here and the primary action ("No contracts yet. Add the first one.").
- **Loading**: `.skeleton` rows in the shape of the content; keep old content visible on refresh.
- **Error**: `.notice.danger` with what to do next, in plain words.
- **Done**: after a save, the new row is visible and briefly marked (`.is-new`); no pop-up.

## Words

- Their nouns, from the request or their file. Never "item", "entry" or "record" when they said "contract".
- Buttons are a verb and a noun: "Add contract", "Mark renewed".
- No placeholder text, no lorem ipsum, no "Welcome to…", no emoji as icons.
- Dates as people say them ("3 March", "in 12 days"), money with its currency, long numbers with separators.

## The bar

Follow `references/visual-loop.md`: build a slice, look at it running, score
it here, fix, look again. Each line passes or fails on what you saw. If you
could only read the source, say so. Where the company's standards set a
different value for a point, check against theirs.

1. **Standards.** Every company rule that touches this app is met, and their own checklist passes. The defaults are met where the company is silent.
2. **Purpose.** The thing people came for is the first thing they see, with its actual data or a useful empty state.
3. **Hierarchy.** One loud thing per screen. The primary action is easy to find, and is a verb and a noun.
4. **Rhythm.** Related things sit closer than unrelated ones, edges line up from the header to the last row, only scale spacing.
5. **Type and words.** About 40 words at most on a phone's first screen besides their data, no paragraph, nothing that explains the page. Only the defined sizes; their nouns; dates, money and numbers formatted; nothing cut off; no placeholder text.
6. **Colour.** Only tokens (`--brand-*`, `--ui-*` or the company's own). A status has a word as well. Dark mode holds.
7. **Controls.** No select, date, file or checkbox with the browser's own look, closed or open. Hover, focus and disabled are designed.
8. **States.** Empty, nothing left, loading, error and done each say what to do next, in plain words.
9. **Phone.** At 375px and at 200% zoom: no sideways scroll, targets at least 44px (never under 24px), tables become lists.
10. **Its own.** It has a signature drawn from its own data, or type and order strong enough to do without. With the nouns swapped it would not suit another team. Equal card grids, tinted icon tiles and decorative numbering fail this line.

11. **First minute.** Someone sent only the link knows in five seconds what it is and what to press. The first open is designed, with or without data. Every place is one or two presses away, named in their words, with a way back.

Then, before every hand-over:

- It is accessible, checked rather than assumed (`references/accessibility.md`, "Check it").
- The app's name is in the header and the current page is marked; the logo is shown where the company's standards want it (by default, in the header).
- `nav.js` is loaded, each screen has its own link, and the buttons that matter have `data-track` names.
- The notes carry the goal and the style card (`references/app-notes.md`).

## Files in this skill

- `assets/ui.css`: the stylesheet. The starters have it; copy it only into an app without one.
- `references/visual-loop.md`: how to build, look, critique and fix, and when to stop. Read it first.
- `references/imagine.md`: how a one-line request becomes an app worth showing: the scene, the idea, the first open, moving around. Read it before any new app.
- `references/taste.md`: how to decide a look that is not generic. Read it before any new screen.
- `references/patterns.md`: the page shell and the layout for each kind of app. Read the one you need.
- `references/app-notes.md`: the goal and style card to save with every app.
- `references/accessibility.md`: the accessibility and device rules, and how to check them in real browsers. Read it before building anything interactive (menus, dialogs, drag and drop, a canvas) and before every hand-over.
