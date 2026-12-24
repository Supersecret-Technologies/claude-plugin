# Taste

Clean is the floor. A page with even spacing, a title and a boxed list is
tidy, and looks like every other page. This is how to get past that on the
first try. The company's standards win wherever they speak; this is for the
choices they leave to you.

## Decide the look before the code

Write three lines, in the style card, before any HTML:

1. **Shape.** What does this subject look like when nobody designs it: a week
   on a wall, a queue at a counter, a price list, a map of a floor, a ledger?
2. **Signature.** The one thing on the screen that only this app could have,
   drawn from its own data (the table below). One, not three.
3. **Loud and quiet.** The single loudest thing, and what you turn down so it
   can be.

Test them by swapping the nouns. If the page would serve another team just as
well with the words changed, the shape is still missing.

## From the data to a signature

| The data is mostly | Draw it as | Part in `ui.css` |
|---|---|---|
| dates | a stretch of time with the moments marked on it; the day as a large numeral at the start of each row | `.track`, `.when` |
| amounts to compare | a bar inside each row, all on one scale, the one that matters in colour | `.bars` |
| one number that decides something | that number, huge, with the sentence that explains it | `.figure` |
| a few totals that go together | one line of figures divided by hairlines, not a row of tiles | `.facts` |
| something with a next step | the next step large, what is done and what is ahead small around it | `h1.answer`, `.group.later` |
| words people read | a measured column, generous line height, nothing beside it | `.prose` |
| places or slots | a small plan or a week grid, each cell the size of what it stands for | your own, in `app.css` |
| people and what they do | the names set large, one per line, details muted | `.list` with `.open` |

Never decorate instead. If no signature fits, large type and good order carry
the page by themselves, and that is a fine result.

## Compose

- **Contrast in scale.** The loudest text is at least twice the size of the
  body. Sizes that are close together look like a mistake.
- **Uneven space.** Much more room above a group than inside it. The top of
  the page can breathe; rows should be close.
- **Lines before boxes.** Separate with space first, a hairline second, a box
  last. A `.list` with `.open` has no box. At most one boxed thing on a screen, and it
  is the one people act in.
- **Use the desktop.** A wide screen is not a phone with margins. When there
  is a second thing worth seeing at the same time (a summary, the form, a key),
  put it beside the first with `.split`. When there is not, keep the narrow
  column and do not fill the rest.
- **One edge.** Everything starts on the same left edge; numbers end on the
  same right edge.
- **Order is design.** The first row is the one that matters most today.

## Set the type

- Change one thing at a time to make a level: size, or weight, or colour. Big
  and bold and coloured shouts.
- Numbers people compare are tabular and right-aligned. A unit is smaller or
  quieter than its number.
- Short dates in rows ("6 Jan"), full ones in sentences ("6 January 2027").
  Leave out the year when it is this one or obvious.
- Say each fact once. The header has the app's name, the title has the answer,
  a heading names its part, and the rows under it have no chip that repeats
  it. A date at the start of a row is not written out again in the row.
- Keep a number and its unit on one line (a non-breaking space in "340 kWh"), and the title to
  one or two lines on a desktop, three at most on a phone.
- A line of reading text is 45 to 70 characters. A title breaks into even
  lines, and never leaves one word alone.
- Write the title as you would say it across a desk: a full, natural sentence
  with a verb.

## Colour

- Nine parts neutral, one part the company's colour, and status colour only
  where a status is bad or waiting. "All fine" needs no colour.
- The company's colour goes to one thing: the action, or the mark that
  matters in the signature. A default filter is never the darkest thing on
  the page: use `.seg`.
- With no brand set, do not invent one. Black, white and good proportions
  look deliberate; a purple accent does not.

## Finish

- Every press answers at once: a pressed state, then the result in place.
- Radii nest: an inner corner is smaller than the one around it.
- Icons only where they are faster than the word, one set, one weight.
- Check the page with one item, with forty, and with the longest name in
  their list.

## What gives a page away as generated

A row of equal cards. Icons in tinted squares. A gradient or a glow. A pill
on every row. Three filters over seven rows. "Welcome back". A subtitle that
repeats the title. Everything centred. Every section in its own box. A
dashboard in front of a list. An accent colour nobody chose. If you see one,
take it out before adding anything.

## Last look

Squint at the picture: one thing should still stand out, and it should be the
right one. Then take one element away. If nothing is lost, leave it out.
