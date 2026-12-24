---
name: get-started
description: >-
  Orient someone who just connected Supersecret, list their available apps, or suggest a first app for their team. A specific request to create or change an app goes directly to the corresponding skill.
---

# Get started

Use `supersecret_app_list` to identify the connected workspace and the apps this person can open. Answer a list request directly with the workspace name and returned links. If the list is empty, say that there are no visible apps in that workspace. For a first-use request, offer a concrete first app they can ask you to build. If the tool reports an authentication problem, explain how to connect with their work account. If an expected app is missing, identify the connected workspace and explain that each workspace has its own connection under Settings › AI tools.

For someone exploring possibilities, use the context they gave you. For example, a team chasing equipment returns might want a checkout list with a borrower and due date. If you have little context, ask what they currently coordinate in a spreadsheet or chat. Offer two or three concrete choices if they want ideas, each as the moment it helps and what they would see on opening it ("Friday at four, the open jobs by van, the unfinished ones first"), not as a kind of app ("a tracker"). Consult `supersecret_guide` topic `company` when workspace standards matter.

An ideas request ends with ideas. When they ask to build one, use the make-an-app skill with the details already supplied. For a change to an existing app, use improve-an-app.
