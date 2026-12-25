---
name: make-an-app
description: Build a new internal app in a connected Supersecret workspace, such as a tracker, poll, calculator, checklist, or app based on an attached spreadsheet. Also use it when someone describes, in any words, something their team keeps doing, forgetting or arguing about and wants "something" or "a thing" for it that they will use again. They mean an app they can open and share, not a list or a text in the chat, also when nothing needs saving. Use improve-an-app for changes to an existing app.
---

# Make an app

Translate the request into one observable task someone should be able to finish. For “track equipment loans and returns,” a useful check is that returning a checked-out item makes it available again. Preserve the whole requested workflow. Ask a focused question only if a missing decision affects the result, such as who should see saved entries.

## Imagine it first

Most requests are one line from someone who is not technical and cannot say what they would have liked to be asked. They judge the app in its first half minute, on a phone, and decide there whether to show it to anyone. Building the least that matches the words gets a form nobody shows. So before any code, write this plan, and save it in the deployment's `notes`:

- **Scene:** one real person at one moment: where they stand, what is in their hands, what they need in the next ten seconds, how it should feel when it works.
- **Obvious screen:** the one everybody would draw for this, usually a title over a form or a boxed list.
- **Our screen:** a better one, different in what the screen *is*, not in colour: the object itself (the key cabinet, hook by hook), the question itself ("Who has the van key?") or the moment itself (only what is due today). If the obvious one truly serves the scene best, say why.
- **First open:** what is on the screen before anyone types. Never a blank form, a greyed-out button, a dash or a zero where a result will be. A calculator opens already worked out, with ordinary values and first names, marked as an example to type over. A list without data shows two or three example rows, marked, never saved, gone after the first real one. A checklist opens ready to tick, already filled with a sensible list they can change.
- **Few words:** what on this screen is shown rather than written, and what opens only on a press. A wall of text or of fields is the most common way these apps fail. A row at rest is a name and one value; its buttons open when it is pressed. Ask how long, not from when to when.
- **Kindness:** one touch from what the app already knows, inside this task: the next sum done, a sensible start filled in, the message for the group chat ready to copy, a good sentence when all is done. One.
- **Way around:** one place needs no menu. Two to four are all in the header, named in their words. Every action ends where its result can be seen.

A detailed request is built as described; then the plan only covers how it opens and moves. Put the ambition into the task they named: no extra features, screens or fields, no rule or fact they did not give, no made-up records among real ones. Company standards still win. Tell the person in one line what you will make and what you assumed, then build it. `references/imagine.md` in the app-design skill has more on each line.

## Choose a starting point

Load the app-design skill before you write any file: its parts and distances are what makes the page look designed. Read `supersecret_guide` without a topic, then consult `company` and `ui` for current workspace rules, and `patterns` for the markup of the parts. Use the smallest supported starter that meets the request. When a gallery app fits, use its returned gallery name. Otherwise retrieve the relevant starter with `supersecret_template_get`. Read additional guide topics as needed for storage, identity or deployment.

Use the team's nouns, fields and statuses. Treat attachments as source data. If a spreadsheet request refers to a file you cannot see, ask the person to attach it or paste the relevant headers and rows. Import only the rows and columns the person asks to store, within the connected tool's limits. Use synthetic records when examples are requested. For the interface, follow the app-design skill and its `references/visual-loop.md`: the workspace's own standards first, Supersecret's defaults where they say nothing. Track the action that signals success when the workflow has one.

## Build and verify

1. For a gallery copy, send only `gallery` and an optional `name`. The copy includes its own notes. Apply any requested changes afterward with improve-an-app. For a starter or custom app, check the source against the workflow and workspace standards and include the goal and style card from the app-design skill's `references/app-notes.md` in the deployment notes.
2. Create the new app with `supersecret_app_deploy`. Use the returned identifier and link. If the call times out with an unknown outcome, check the workspace app list and status before retrying creation.
3. Follow `supersecret_app_status` until the requested version runs or the tool reports a blocker. If a build fails, use the reported step and logs to correct that app. Check the returned `who_can_open` before describing access. Label a progress link as such while setup is underway.
4. On the running app, exercise the requested task, then look at its screens with `supersecret_app_look` (the first page on a phone and a desktop, then with a row, menu or form opened by `press`) and fix what fails the bar, as `references/visual-loop.md` describes: at most three problems a round, at most three rounds, on the preview with `supersecret_app_try`. Finish with the checks in `references/accessibility.md`. If you cannot open the private link, report the version and access you confirmed, identify the untested behavior and explain how to check it at the link. Only claim browser checks you performed.

Hand over the returned app link, what it does for them in a sentence, one concrete action to try that shows it at its best, what you assumed, and in one line which screens you saw and which you did not. Mention imported data only when its presence was verified. For a sharing request, follow guide topic `sharing` and the returned sharing link so the person can confirm access.
