# Patterns

Every class here is defined in the starters' `ui.css`. Compose these; add to
`app.css` only what a pattern truly lacks.

These are the defaults. If the company's standards (`supersecret_guide`, topic
`company`) describe their own shape for something here (a page header, a list
row, a chip, an empty state, where the logo goes), build theirs instead and
keep the rest.

## The page frame (every page)

```html
<body>
  <header class="app-header">
    <a class="app-brand" href="./">
      <img src="_supersecret/logo" alt="" id="logo">
      <span>Contracts</span>
    </a>
    <nav class="app-nav" aria-label="Pages">
      <a href="./" aria-current="page">All</a>
      <a href="soon.html">Ending soon</a>
    </nav>
    <button class="btn primary" data-track="add-contract">Add contract</button>
  </header>

  <main class="page">            <!-- add "wide" for tables and dashboards -->
    <div class="page-head">
      <div>
        <h1>Contracts</h1>
        <p class="muted">42 active · 5 ending in the next 30 days</p>
      </div>
    </div>
    <!-- sections go here, each a <section class="stack"> -->
  </main>
</body>
```

Hide `#logo` when `_supersecret/brand.json` has `logo: null`. On phones the
header's primary button moves into `.action-bar` at the bottom of the page.

## Building blocks

```html
<!-- A list of things: one line, one muted line, a status, an action -->
<ul class="list">
  <li class="item">
    <div class="item-main">
      <strong>Acme Freight</strong>
      <span class="muted">Sam Sample · renews 3 March</span>
    </div>
    <span class="chip warning">Ending soon</span>
    <button class="btn quiet" data-track="mark-renewed">Mark renewed</button>
  </li>
</ul>

<!-- A list a status splits: what people can act on first, each part named -->
<section class="group">
  <h2>Arriving today <span>4</span></h2>
  <ul class="list"><!-- .item rows; no chip where the heading already says it --></ul>
</section>
<section class="group later">
  <h2>Later this week <span>9</span></h2>
  <ul class="list"><!-- .item rows, each with its chip: Delayed, On its way --></ul>
</section>

<!-- A form -->
<form class="form">
  <div class="field">
    <label for="name">Company</label>
    <input id="name" name="name" required>
    <p class="hint">As it is written on the contract.</p>
  </div>
  <div class="field-row"> <!-- two short fields side by side; stacks on phones -->
    <div class="field"><label for="owner">Owner</label><select id="owner"></select></div>
    <div class="field"><label for="date">Renewal date</label><input id="date" type="date"></div>
  </div>
  <div class="form-actions">
    <button class="btn primary" data-track="save-contract">Save contract</button>
    <button class="btn quiet" type="button">Cancel</button>
  </div>
</form>

<!-- States -->
<div class="empty">
  <h2>No contracts yet</h2>
  <p>Add the first one, or attach your spreadsheet in the chat and ask for it to be loaded.</p>
  <button class="btn primary">Add contract</button>
</div>
<!-- The first open, before any data: under .empty, what it will look like.
     Part of the page, never saved, gone after the first real entry -->
<section class="group later">
  <h2>Example</h2>
  <ul class="list open"><!-- two or three .item rows in the real layout, no buttons --></ul>
</section>
<!-- A filter or search that leaves nothing: say so, and offer the way back -->
<div class="empty" id="none" hidden>
  <h2>No contract matches "freight"</h2>
  <button class="btn" type="button">Show all contracts</button>
</div>
<div class="notice danger" role="alert">Could not save. Check your connection and try again.</div>
<li class="item skeleton" aria-hidden="true"></li>

<!-- Numbers -->
<div class="stats">
  <div class="stat"><span class="stat-value">42</span><span class="stat-label">Active</span></div>
  <div class="stat"><span class="stat-value">5</span><span class="stat-label">Ending soon</span></div>
</div>

<!-- Parts with a shape of their own: pick the one the data asks for (taste.md) -->
<p class="figure">42 <small>of 60 seats taken</small></p>

<dl class="facts">
  <div><dt>Active</dt><dd>42</dd></div>
  <div><dt>Ending soon</dt><dd>5</dd></div>
</dl>

<!-- An app that does one job (a calculator, a checklist, a countdown): the
     answer on the company's colour, first on the page. One per screen; not
     over a list of records. Steppers, ticks and amounts go under it -->
<section class="stage" aria-live="polite">
  <p>Still to do before the audit</p>
  <p class="figure">7 <small>of 18</small></p>
  <div class="progress" style="--v: 0.61" aria-hidden="true"></div>
</section>
<ul class="ticks">
  <li><label><input type="checkbox"> Fire doors checked</label></li>
</ul>
<ul class="list open">
  <li><details class="fold">
    <summary><strong>Room 2</strong> <span class="muted">6 seats</span> <span class="amount">€ 72</span></summary>
    <div class="row">
      <div class="stepper" role="group" aria-label="Seats in room 2">
        <button type="button" aria-label="Fewer">−</button><output>6 seats</output><button type="button" aria-label="More">+</button>
      </div>
      <button type="button" class="btn quiet">Remove</button>
    </div>
  </details></li>
</ul>

<!-- Time: --at is 0 to 1 along the line. <i> a moment (.danger, .warning,
     .later), with class now it is today, <span> a label. The list below says it in words -->
<div class="track" role="img" aria-label="Two renewals in March, one in May">
  <i class="now" data-label="Today" style="--at: 0.05"></i>
  <i class="warning" style="--at: 0.12"></i><i style="--at: 0.7"></i>
  <span style="--at: 0">March</span><span style="--at: 1">May</span>
</div>

<!-- Amounts: --v is 0 to 1 of the largest; .is-key is the one that matters -->
<ul class="bars">
  <li class="is-key"><span>Acme Freight</span><span class="bar" style="--v: 1"></span><span>€ 12 400</span></li>
  <li><span>Acme Storage</span><span class="bar" style="--v: 0.4"></span><span>€ 4 960</span></li>
</ul>

<!-- A row in an open list (hairlines, no box): the day, the name, how it ends -->
<ul class="list open">
  <li class="item">
    <time class="when" datetime="2027-03-03"><b>3</b> Mar</time>
    <div class="item-main"><strong>Acme Freight</strong><span class="muted">Sam Sample</span></div>
    <div class="item-side"><strong>in 12 days</strong><span class="muted">€ 12 400</span></div>
  </li>
</ul>

<!-- Over a list of more than about 15: a search, and one switch -->
<div class="filters">
  <div class="field"><label for="find">Find a company</label><input id="find" type="search"></div>
  <div class="seg" role="group" aria-label="Show">…</div>
</div>

<!-- Two things worth seeing at once, on a wide page; one column on a phone -->
<div class="split"><section class="stack">…</section><aside class="stack">…</aside></div>

<!-- Filter or switch between views of the same list -->
<div class="seg" role="group" aria-label="Show">
  <button type="button" aria-pressed="true">All</button>
  <button type="button" aria-pressed="false">Mine</button>
</div>

<!-- A table: only when people compare values down a column. Name first. On a
     phone it becomes a list by itself: the name, its chip, one muted line; a
     .num cell keeps its data-label there -->
<table class="table">
  <thead><tr><th>Company</th><th>Owner</th><th class="num">Value</th><th>Status</th></tr></thead>
  <tbody><tr>
    <td data-label="Company">Acme Freight</td>
    <td data-label="Owner">Sam Sample</td>
    <td data-label="Value" class="num">€ 12 400</td>
    <td data-label="Status"><span class="chip success">Active</span></td>
  </tr></tbody>
</table>
```

Chips: `.chip` (neutral), or with `.success`, `.warning`, `.danger` or `.info`
added. Always a word. Buttons: `.btn.primary` (one per screen), `.btn`
(ordinary), `.btn.quiet` (row actions), `.btn.danger` (destructive, never the
default).

## Which pattern

| The request sounds like | Pattern | Main screen | Primary action |
|---|---|---|---|
| "keep track of…", anything with a status | **Tracker** | `.seg` filter + `.list` (or `.table` over five columns), newest or most urgent first | Add ‹noun› |
| "vote", "which do we prefer" | **Poll** | The question as `h1`, options as large `.choice` buttons, live result bars after voting | Vote |
| "who's coming", "sign up" | **Sign-up** | What, when, places left as `.stats`; the list of names under it | Sign me up (one tap, they are signed in already) |
| "requests", "approve" | **Queue** | Two `.seg` views: Waiting for me, Everything; each `.item` has its decision buttons | Approve (and a quiet Decline) |
| "what's due", "which are left", "is it ready" | **Lookup** | The answer as `h1.answer` ("4 deliveries arrive today"), then a `.group` of what they came for and a `.group.later` of the rest | none: the answer is on the page |
| "who does what", "contacts" | **Directory** | Search field on top, `.list` of people with role as the muted line | none: search is the action |
| "numbers", "how are we doing" | **Dashboard** | `.facts`, then one chart or table per question, `page wide` | Add this week's numbers |
| "fill in and get a text" | **Form** | The `.form` on the left, the result in a `.card` beside it (under it on phones) | Copy text |
| "checklist", "onboarding steps" | **Checklist** | What is left in a `.stage` with its `.progress`, sections as `h2`, steps as `ul.ticks` | none: ticking is the action |
| "calculate", "how much" | **Calculator** | The answer in a `.stage`, worked out from the first open and updating as they type; when each row has its own answer, the total typed on the stage and an `.amount` in each row | none |
| "documents", "files" | **Library** | `.list` of files with type and date as the muted line, drop area on top | Upload file |

Rules that hold for all of them:

- The title says something. When the screen answers a question, the answer is
  the `h1.answer` and the app's name stays in the header; never the same word
  in both.
- The main screen is the list or the form. No landing page, no dashboard in
  front of a tracker.
- Adding or editing happens in a `.sheet` (side sheet on desktop, full screen
  on phones) or on its own page, never inline in the row.
- After a save, return to the list with the new row first and marked
  `.is-new`.
- Deleting asks once, inline (`.btn.danger` replaces the row's actions with
  "Delete this contract?" Yes / Keep).
- If they gave data, the app opens with it. If not, the empty state is the
  first thing they see, and it must be good (`references/imagine.md`, "The first
  open").
- One place needs no `.app-nav`: leave it out of the frame. Two to four places
  are all in it. A filter is a `.seg`, not a page.
