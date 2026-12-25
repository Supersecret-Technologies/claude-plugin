# The notes every app carries

Save this with every publish (`notes` on `supersecret_app_deploy` or
`supersecret_app_edit`, or `supersecret_app_notes_save`). The next session
reads it through `supersecret_app_resume` and keeps the app's goal and look.
Keep it short: it is a card, not a diary. Replace it each time; do not append.

An example, as the card is saved (without the quote marks):

> ## Goal
> Who: the sales team (about 12 people)
> Job: see which contracts renew soon and who owns them
> Success: nobody misses a renewal. Watch the button `mark-renewed`.
> Scene: Sam, Monday 9:00, before the sales meeting: which ones do I raise today? Should feel: certain
> Not doing: invoicing, e-signing
>
> ## Style card
> Company standards: followed (their tokens, pill buttons, no logo in the header); ui.css fills the rest
> Stylesheet: ui.css from the Supersecret starter, unchanged (version 2), company values mapped in app.css
> Pattern: tracker (list first, form in a side sheet)
> Signature: the next 90 days as a line, each renewal marked on it
> Kindness: the sentence for the meeting, ready to copy
> First open: opens on their list; empty, two example rows that go after the first contract
> Page width: wide (table)
> Density: one line per contract, owner as the muted line
> Header: "Contracts" · pages: All, Ending soon, Archive
> Primary action: "Add contract" (top right; bottom bar on phones)
> Nouns: contract, owner, renewal (never "agreement", "item")
> Statuses: Draft (neutral) · Active (success) · Ending soon (warning) · Ended (neutral)
> Dates: "3 March", and "in 12 days" when under 30 days
> Extra decisions: rows ending within 30 days sort first
>
> ## Next
> - Offered: a warning 30 days before renewal (not answered yet)
> - Asked by Sam in a comment: export to a spreadsheet

Rules:

- **Goal** changes only when the person changes it. If a request does not
  serve the goal, do it anyway, and say so in "Extra decisions".
- **Company standards** says whether the company had its own and which parts
  you took from them. Read the standards again each session: they change, and
  the current ones win over an old card.
- **Style card** records decisions, never CSS. Anything you decided once and a
  later session could decide differently belongs here.
- **Next** holds what you offered and what people asked for, so the next
  session can open with it.
