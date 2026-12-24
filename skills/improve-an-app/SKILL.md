---
name: improve-an-app
description: >-
  Inspect, fix, or extend an existing Supersecret app. Use for requests about usage, release history, feedback, previews, or a change to an app someone already runs.
---

# Improve an app

Use a supplied slug directly. Otherwise resolve the name with `supersecret_app_list` and clarify if several results fit.

## Match the request

- **Status.** Call `supersecret_app_status` and answer with the current state and returned link. For a preview request, use the preview state and link. If startup is underway, describe the reported progress. A status question alone authorizes inspection.
- **Usage or releases.** Read `supersecret_app_adoption` or `supersecret_app_history` as appropriate. Answer from the returned period, counts or release flags. Use `supersecret_app_resume` if you need the app's goal to interpret the result. A question ends with the answer.
- **Feedback.** Read relevant threads with `supersecret_app_comments`. Reply with `supersecret_app_comment_reply` when the person asks you to post.
- **Change.** Resume the app, read the goal and style card, then consult `supersecret_guide` topic `company` and any topic needed for the change. Use source search and `supersecret_app_source_get` for affected files. For visible changes use app-design, its `references/visual-loop.md` and `references/accessibility.md`; a wording or single-value change takes the loop's short path. If the requested replacement is missing (for example, a new title), ask for it before editing. Preserve existing data, terminology and unrelated behavior. For a vague complaint, look at the screen they mean at the size they use, score it against the bar, and fix what fails there, worst first: the cause they named and any bare browser control beside it. Leave the rest of the app alone. Use a design proposal when choosing between substantially different redesigns would help the owner.

## Apply the change

For a focused versioned change, use `supersecret_app_edit` with the latest base commit and a targeted patch. For iterative work on a preview, use `supersecret_app_try`, exercise the preview and run available tests with `supersecret_app_test`. Pass the returned revision on subsequent tries. Save completed tries as one version with `supersecret_app_save`. Saving includes the entire working copy. If it contains unrelated edits from another person, clarify before including or discarding them. On a conflict, read current source and revision before reapplying your change.

An owner-only app can go live on edit or save. When the person requests preview only, use a try if saving would make it live. For a shared app, check the saved version's preview status and link. Promote only on the person's request and use the exact `preview.running.version` they tried. If they explicitly ask to skip trying it, explain who will receive the change, give the preview link and seek confirmation first.

## Verify and hand over

Exercise the changed behavior on the returned version where possible. For visible changes check the relevant screen on the platform, including keyboard and phone layout. Report what you verified, any remaining blocker, and whether the link opens unsaved work, a saved preview or the live app. Include updated goal and style notes with a saved change.
