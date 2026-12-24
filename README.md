# Supersecret for Claude

Describe a tool your team needs, and Claude builds it as an internal web app in your company's [Supersecret](https://www.supersecret.ai) workspace, behind your company's sign-in. The plugin connects Claude to that workspace and teaches it to make well-designed apps that follow your company's standards.

You need a Supersecret account in a workspace on platform.supersecret.ai.

## What you can ask

- "Help me get started with Supersecret"
- "Make a tracker for our contracts"
- "Turn this spreadsheet into an app"
- "This page is confusing, can you improve it?"
- "Is the equipment list live?"

New apps come back as a link. Changes to an app other people already use go to a preview first, and go live only when you say so.

## Install

In Claude Code:

```
/plugin marketplace add Supersecret-Technologies/claude-plugin
/plugin install supersecret@supersecret
```

Claude then asks you to sign in to Supersecret in your browser. The plugin contains no keys or passwords.

## What is in it

| Part | What it does |
|---|---|
| `get-started` | Shows which workspace you are in and your apps, and suggests a first one |
| `make-an-app` | Builds a new app from a short request or a spreadsheet |
| `improve-an-app` | Changes an app you already have |
| `app-design` | The design guidance and stylesheet the other skills use |
| `app-reviewer` | An agent that checks an app's screens before it is handed over |
| Supersecret connection | A remote MCP server at `https://platform.supersecret.ai/mcp` |

## The data it sends

The plugin runs no code on your computer: it has no hooks, scripts or local servers. It connects to one address, `https://platform.supersecret.ai/mcp`.

When Claude uses a Supersecret tool, it sends what that tool needs, which can include:

- the source code of the app it is making or changing
- the app's name, notes and design choices
- content you ask it to put in the app, such as rows from a spreadsheet you attached
- searches and questions about your apps, such as their status or history

Supersecret sends back your workspace's standards and the apps, code, logs and app data your account is allowed to see. Claude then handles that as part of your conversation, under your agreement with Anthropic.

Everything runs with the permissions of the Supersecret account you sign in with. What is stored in a workspace is handled under your company's agreement with Supersecret, where your company is the controller and Supersecret its processor.

- [Privacy policy](https://www.supersecret.ai/privacy)
- [Terms of use](https://www.supersecret.ai/terms)

To stop sending data, uninstall the plugin or disconnect Supersecret in Claude's settings.

## Help

Write to [hello@supersecret.ai](mailto:hello@supersecret.ai) or use the [contact page](https://www.supersecret.ai/contact).

## License

Proprietary. See [LICENSE](LICENSE).
