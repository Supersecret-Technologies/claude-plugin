# Supersecret for Claude

Describe a tool your team needs, and Claude builds it as an internal web app in your company's Supersecret workspace, behind your company's sign-in. The plugin connects Claude to that workspace and teaches it to make well-designed apps that follow your company's standards.

You need a Supersecret account in a workspace on Supersecret's hosted platform.

## What you can ask

- "Help me get started with Supersecret"
- "Make a tracker for our contracts"
- "Turn this spreadsheet into an app"
- "This page is confusing, can you improve it?"
- "Is the equipment list live?"

New apps come back as a link. Changes to an app other people already use go to a preview first, and go live only when you say so.

## Get started

Add Supersecret from Claude's plugin directory. Claude then asks you to sign in to Supersecret in your browser. The plugin contains no keys or passwords.

## What is in it

| Part | What it does |
|---|---|
| `get-started` | Shows which workspace you are in and your apps, and suggests a first one |
| `make-an-app` | Builds a new app from a short request or a spreadsheet |
| `improve-an-app` | Changes an app you already have |
| `app-design` | The design guidance the other skills use |
| `app-reviewer` | A reviewer that checks an app's screens before it is handed over |
| Supersecret connection | Supersecret's remote MCP server |

## The data it sends

Nothing in the plugin runs on your computer: it holds written guidance and one connection. It connects to one address, Supersecret's MCP server.

When Claude uses a Supersecret tool, it sends what that tool needs, which can include:

- the source code of the app it is making or changing
- the app's name, notes and design choices
- content you ask it to put in the app, such as rows from a spreadsheet you attached
- searches and questions about your apps, such as their status or history

Supersecret sends back your workspace's standards and the apps, code, logs and app data your account is allowed to see. Claude then handles that as part of your conversation, under your agreement with Anthropic.

Everything runs with the permissions of the Supersecret account you sign in with. What is stored in a workspace is handled under your company's agreement with Supersecret, where your company is the controller and Supersecret its processor.

The privacy policy and terms of use are linked from the plugin's page in the directory.

To stop sending data, remove the plugin or disconnect Supersecret in Claude.

## Help

Use the support link on the plugin's page in the directory, or the contact page on Supersecret's website.

## License

Proprietary. See the LICENSE file.
