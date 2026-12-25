# Patterns

Every class here is defined in the starters' `ui.css`. Compose these; add to
`app.css` only what a pattern truly lacks.

These are the defaults. If the company's standards (`supersecret_guide`, topic
`company`) describe their own shape for something here (a page header, a list
row, a chip, an empty state, where the logo goes), build theirs instead and
keep the rest.

## The markup

The markup of every part (the page frame, lists, forms, empty and failed
states, numbers, dates, amounts, tables) is in `supersecret_guide`, topic
`patterns`. Read it before the first page, and start every page from its page
frame.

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
