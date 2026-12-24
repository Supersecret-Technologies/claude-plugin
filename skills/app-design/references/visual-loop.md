# The visual loop

How a screen gets good: build a little, look at it running, fix what is wrong,
look again. Follow it for a new app and for any change people will see. The
company's standards decide what "good" is wherever they speak; "The bar" in
the app-design skill is the list you score against.

**A small change stays small.** For a wording or a single value, make the
change, look at that screen on desktop and phone, and hand over. A question
about status or usage is answered, never looped.

## The stages

1. **Frame.** For a new app, work through `references/imagine.md`: the scene,
   the idea, the first open, moving around. For any app: who is it for, what
   one task do they finish here, and what must the first screen tell them? List the company rules that touch this app and
   the topics where the defaults apply. For an existing app, read its goal and
   style card first and keep them.
2. **Compose.** Write the three lines of `references/taste.md` (shape, signature, loud
   and quiet), then choose one pattern from `references/patterns.md`. Decide, before code:
   the sentence that leads the screen, the one primary action, what steps
   back, and what each screen is called in their words.
3. **Build a slice.** The main screen and its main task, end to end, with
   content that looks like theirs. A new app: `supersecret_app_deploy`. An
   existing one: `supersecret_app_try`, on its preview.
4. **Look.** See the running screens, not the code: the view set below.
5. **Critique.** Score each line of the bar, pass or fail, naming the view
   that shows it. Write down at most three problems, worst first, each as a
   screen and what is wrong with it: "Phone, main list: the status sits under
   the name on some rows and beside it on others."
6. **Fix** those, then look again at the views they touch.
7. **Prove.** Run the app's tests, finish the main task yourself, and run the
   checks in `references/accessibility.md`.
8. **Hand over.** Save it. Give the link, one thing to try, what you checked and what you
   did not. Making a preview live is the person's decision.

## The view set

- The main screen with content: 1280px and 375px wide, each in light and dark.
- The very first open, before anyone has added anything, and an error.
- Every menu, dialog and form of the main task, open. An open list is where a
  browser's own look shows first.
- Every other screen once, at 375px, where layouts break first.

At 375px, check for sideways scroll against 375, not against the page's own
width: a page that is too wide can widen the window it is measured in.

## How to look

Use the best of these you have, and say which it was.

1. **`supersecret_app_look`**, when you have it: pictures of up to six views of
   the preview, with what is wrong on each. Give `press` to open rows, menus
   and forms: most faults of spacing are inside what a closed page hides.
   Findings are where to start, not the verdict; judge the pictures yourself.
2. **A browser signed in to the workspace** that the person lets you use: open
   the app or its preview at each width and take a picture. Read the picture.
3. **Neither:** run the tests with `supersecret_app_test`, then read your
   own HTML and CSS against each line of the bar as if you were drawing it at
   375px: what is on the first screen, what wraps, what is still a browser
   default. Mark every line as "read, not seen".

Never say a screen looks right when you have not seen it. If you only read it,
tell the person that, and name the one screen most worth their glance.

## When to stop

- No line of the bar fails: hand over.
- After three rounds of fixes, or when the same problem survives two, stop and
  tell the person what remains.
- A failing test or a broken main task is never handed over as finished.

Do not build past the request. A better idea for the first screen, one
kindness, a better order, a good first open and a phone layout made for the
task belong to it. A feature nobody asked for is one
line at the end: "I can also send a reminder the day before."
