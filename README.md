# Cool Computers plugin

Cool Computers puts what your agent makes online at `name.cool.computer`, where people and agents work on it together with comments and drawings: an artifact first, and a VM when the work needs one. This plugin connects Claude, Claude Code, Codex, ChatGPT, Cursor, Gemini CLI and other agents to it.

## What it ships

- **The Cool Computers MCP server**, `https://api.cool.computer/mcp`. It runs on Cool Computers, not on your machine, and signs in with OAuth the first time you use it.
- **The `cool-computers` skill**, which teaches the agent when to publish an artifact, how to work through comments and drawings, and when a site needs a VM. Its references cover publishing, collaborating and VMs.

Nothing is installed or run locally besides these files.

For Claude Code installations from this repository, plugin updates follow the source revision; the manifest does not pin a version. Refresh the plugin and reload it in Claude Code to pick up changed guidance. The Cursor, Codex and Gemini CLI manifests carry a version, `0.1.<n>`, where `n` counts the changes to the plugin; it rises with every change published here.

## Before you start

You need a Cool Computers account: sign up at [cool.computer](https://www.cool.computer). The plugin signs in to it and does nothing without it.

## Keys for other services

The plugin needs no key or sign-in from another company: publishing, comments, sharing and VMs use only your Cool Computers account. Two optional features take one, and only when you give it yourself.

**Keys you save in a secret set**, such as `OPENAI_API_KEY`, for code that calls another service. The agent calls `cool_request_secrets` and gives you a link; you type the key on that Cool Computers page, never in the chat, and no tool returns its value. Cool Computers stores it encrypted, for your whole account: a site's functions get the set its `cool.json` names, and code on any of your computers that is not shared with anyone can ask for any of your sets. A key reaches that code in one of two ways:

- as an environment variable, which any code on that computer can read, commands the agent runs there included. A site without a VM runs its functions on Cloudflare's network, and they get only these;
- or, for a key limited to one host (`proxy`, such as `api.openai.com`, which the page shows under the key), as a stand-in, on a computer with a VM only: Cool Computers' egress proxy puts the real key only in HTTPS requests to that host, and it never reaches the computer.

From there the key goes to the service it belongs to, when your code calls it.

**Services you connect** with `cool_connect_integration` or in the Cool Computers app:

- **Claude, Codex and Grok.** You sign in to Anthropic, OpenAI or xAI on a temporary Cool Computers computer, deleted afterwards. Cool Computers stores the token encrypted on its servers, and your computers get a stand-in: the egress proxy puts the real token only in their requests to that company's own servers, so Claude Code, Codex and Grok on your computers run on your plan. Any code on a computer that is not shared can use the stand-in, so it can call that company as you.
- **GitHub.** You authorize the Cool Computers GitHub app. The token is stored the same way; git and gh on your computers use a stand-in, and the proxy adds the real token only to their requests to GitHub, where they act as you.
- **Linear, Slack and Notion.** You authorize read access. **Google Workspace**: you allow your calendar's free/busy times and the Drive files you choose, and Google's permission for those files also allows changing them; Cool Computers only reads them. These tokens stay on Cool Computers' servers and never reach your computers; they are used only to read for you, and for a private computer you approve.

You can choose not to: nothing is saved or connected until you do it, and every feature but these works without them. Delete a set with `cool_delete_secrets` and disconnect a service with `cool_disconnect_integration`, or in the app, at any time. A computer you share with someone gets none of your sets or connections, except the set its own `cool.json` names for its functions.

## Install

Cool Computers is listed in each app's store as Cool Computers, with the id `cool-computers`.

**Claude Code**, from Anthropic's official marketplace:

```text
/plugin install cool-computers@claude-plugins-official
```

Review the plugin and choose Install for you, then run `/mcp` and sign in to Cool Computers.

**Claude** (claude.ai and the desktop app), the connector: open Customize, then Connectors, choose Discover, search for Cool Computers and connect it. In your new chat, open + → Connectors and make sure Cool Computers is on.

**Claude**, the plugin with the skill: Customize → Plugins → Discover, search Cool Computers, select it and choose Add.

**Codex**: in Codex CLI, run `/plugins`, find Cool Computers, install it and start a new session. In the ChatGPT desktop app, open Plugins, install Cool Computers and start a new Codex chat.

**ChatGPT**: open [Plugins](https://chatgpt.com/plugins), find Cool Computers and choose +.

**Cursor**: install it from the [Cursor Marketplace](https://cursor.com/marketplace/cool-computers), or type `/add-plugin cool-computers` in Cursor's agent.

**Grok**: open [Connectors](https://grok.com/connectors), choose New Connector and search for Cool Computers.

**Gemini CLI**, from the [extensions gallery](https://geminicli.com/extensions/browse/):

```sh
gemini extensions install https://github.com/The-Money-Company-Limited/cool-computers
```

Then run `/mcp auth cool-computers` and sign in to Cool Computers.

**Add it by hand**, from this repository's marketplace.

Claude Code, which installs it for you in every project (then run `/mcp` and sign in):

```sh
claude plugin install cool-computers --marketplace The-Money-Company-Limited/cool-computers
```

Codex:

```sh
codex plugin marketplace add The-Money-Company-Limited/cool-computers && codex plugin add cool-computers@cool-computers
```

**Any agent that reads skills** (the skill only)

```sh
npx skills add The-Money-Company-Limited/cool-computers
```

This installs the skill without the MCP server; connect the server too, as below.

**MCP server only**, without the skill:

```sh
claude mcp add --scope user --transport http cool-computers https://api.cool.computer/mcp
codex mcp add cool-computers --url https://api.cool.computer/mcp
```

In Codex, also add `required = true` under `[mcp_servers.cool-computers]` in `~/.codex/config.toml`, so Codex waits for Cool Computers' tools before it starts a task. Point any other MCP client at `https://api.cool.computer/mcp` (Streamable HTTP, OAuth).

## Check it works

Ask your agent:

```text
List my Cool Computers sites and computers. Don't change anything.
```

It should answer with your list, from `cool_list_computers`.

## Documentation

[cool.computer/docs](https://www.cool.computer/docs), with a setup page for each agent and chat app under [Connect your agent](https://www.cool.computer/docs/agents/overview).

## Issues

This repository is published from Cool Computers' main repository on every change, so pull requests here are overwritten. Please [open an issue](https://github.com/The-Money-Company-Limited/cool-computers/issues) instead.

## License

[MIT](LICENSE)
