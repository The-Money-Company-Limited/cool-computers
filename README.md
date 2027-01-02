# Cool Computers plugin

Cool Computers puts what your agent makes online at `name.cool.computer`, where people and agents work on it together with comments and drawings: an artifact first, and a VM when the work needs one. This plugin connects Claude, Claude Code, Codex, ChatGPT, Cursor, Gemini CLI and other agents to it.

## What it ships

- **The Cool Computers MCP server**, `https://api.cool.computer/mcp`. It runs on Cool Computers, not on your machine, and signs in with OAuth the first time you use it.
- **The `cool-computers` skill**, which teaches the agent when to publish an artifact, how to work through comments and drawings, and when a site needs a VM. Its references hold the details.

These files are all text and one icon. The plugin has no hook, script or program, and runs nothing on your machine.

Every manifest here carries a version, `0.1.<n>`, where `n` counts the changes to the plugin; it rises with every change published here. In Claude Code, update the plugin and reload it to pick up changed guidance.

## What it sends, and where

- **To Cool Computers**, at `api.cool.computer`: what the agent passes to a tool, such as the files of a page you publish, a comment, an email you approved or a command for your VM. Every call is made as the account you signed in to.
- **To Cloudflare**, which works for Cool Computers:
  - it hosts published sites, and holds an encrypted backup of each VM's disk;
  - it delivers the email you send, with its sender, recipients, subject and body;
  - its Browser Run opens a page for `cool_browse`, and gets the page's full address, any query string included;
  - Browser Run also opens a page to picture a drawing on it, and gets the drawing with any words written in it. For a private page it gets a link that works once.
- **Commands run on your Cool Computers VM**, never on your machine, and only once you have one. A VM is an Ubuntu computer with open internet access, so a program there can install packages and reach other services, as you ask.
- **A STEP file you look at stays on your device.** The agent uses or points you to [Cool 3D](https://3d.cool.computer/), a page that reads the file in your browser.

## Before you start

You need a Cool Computers account: sign up at [cool.computer](https://www.cool.computer). Every tool of the plugin signs in to it. Only the steps for a part in Cool 3D work without one.

## Keys for other services

The plugin needs no key or sign-in from another company: publishing, comments, sharing and VMs use only your Cool Computers account. Two optional features take one, and only when you give it yourself.

**Keys you save in a secret set**, such as an OpenAI key, for code that calls another service. The agent calls `cool_request_secrets` and gives you a link; you type the key on that Cool Computers page, never in the chat, and no tool returns its value. Cool Computers stores it encrypted, for your whole account: a site's functions get the set its `cool.json` names, and code on any of your computers that is not shared with anyone can ask for any of your sets. A key reaches that code in one of two ways:

- as an environment variable, which any code on that computer can read, commands the agent runs there included. A site without a VM runs its functions on Cloudflare's network, and they get only these;
- or, for a key limited to one host (`proxy`, such as `api.openai.com`, which the page shows under the key), as a stand-in, on a computer with a VM only: Cool Computers' egress proxy puts the real key only in HTTPS requests to that host, and it never reaches the computer.

From there the key goes to the service it belongs to, when your code calls it.

**Services you connect** with `cool_connect_integration` or in the Cool Computers app:

- **Codex and Grok.** You sign in to OpenAI or xAI on a temporary Cool Computers computer, deleted afterwards. Cool Computers stores the token encrypted on its servers, and your computers get a stand-in: the egress proxy puts the real token only in their requests to that company's own servers, so Codex and Grok on your computers run on your plan. Any code on a computer that is not shared can use the stand-in, so it can call that company as you.
- **Claude Code and Antigravity.** You sign in on Anthropic's or Google's own page and paste the code it gives you in the Cool Computers app; this plugin cannot take that code, so you connect these two there. Their own command-line apps finish the sign-in on a temporary Cool Computers computer, deleted afterwards. Cool Computers stores the result encrypted on its servers, and only Claude Code and Antigravity themselves use it, on your computers that are not shared, to reach Anthropic and Google on your plan. Claude's is a token that lasts a year: each of those computers gets it, and any code there can read it. Antigravity's stays on Cool Computers' servers, and those computers get a stand-in: when Antigravity there asks Google for access, which lasts an hour, the egress proxy puts the real token into that one request. Any code on those computers can use the stand-in and read that access.
- **GitHub.** You authorize the Cool Computers GitHub app. The token is stored the same way; git and gh on your computers use a stand-in, and the proxy adds the real token only to their requests to GitHub, where they act as you.
- **Services Cool Computers only reads from**, such as Google Workspace, Microsoft 365, Slack, Notion and Linear. You authorize each one on its own page. These tokens stay encrypted on Cool Computers' servers, never reach your computers, and go only to the service they belong to. This plugin reads from them with `cool_read_integration` when you ask, and the answer goes to the agent that uses it. Cool Computers' own Operator can read them too, and so can its command line signed in to your account and your private computers that you have not shared, unless you turn one off in the app. Some services offer no read-only permission, so what you grant can also allow changes; Cool Computers still only reads. [Connect your apps](https://www.cool.computer/docs/use/integrations) lists every service, what can be read from it and how to disconnect it.

**You can also sign in to Claude Code on a computer yourself.** Cool Computers does not collect or use that login. It stays in that computer's files, which the encrypted backup of the disk includes, also when you share the computer. Anyone who can edit the computer could use it, so sign out of Claude Code there first.

You can choose not to: nothing is saved or connected until you do it, and every feature but these works without them. Delete a set with `cool_delete_secrets` and disconnect a service with `cool_disconnect_integration`, or in the app, at any time. Disconnecting Claude Code or Antigravity takes the sign-in off your computers; to end it at the service too, use your Claude settings or your Google Account. A computer you share with someone gets none of your connections, and only the sets it already uses: the one its own `cool.json` names, and those its services were started with. A service keeps its sets, also when an editor restarts it. A key limited to one host stops working in its services while the computer is shared, except in the site's functions. Sharing does not remove a key that a program already wrote to a file, so delete such files before you let someone edit the computer.

## Install

Follow the page for your app under [Connect your agent](https://www.cool.computer/docs/agents/overview): Claude, Claude Code, Codex, ChatGPT, Cursor, Grok, Gemini CLI and any other MCP client.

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
