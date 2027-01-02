# VMs

Use a VM only when the work needs a process that keeps running, a long task or an Ubuntu package or tool. A page, an app that runs in the browser, a small API, a database, a function called on a schedule and an email address all work as artifacts (`publish.md`).

## What gives a VM

- `cool_create_computer` (`name`, up to 63 lowercase letters, digits and single hyphens; `visibility`; `auto_delete_after` such as `2h`, or left out for never) makes a new computer with a VM. It serves nothing until a program runs. For a page or a site, use `cool_publish` instead, with `visibility: "private"` for a private one.
- `cool_give_vm` (`computer`) or `cool_run_service` on a site, or a publish whose `cool.json` has `run`, gives that site an always-on VM; the result says so. Only the owner can do this. VMs need the Pro plan; on Free it fails with `pro_required`.
- Nothing else gives a VM: `cool_exec` and `cool_expose_port` on a site without a VM are refused (`needs_vm`), and the file tools never do.
- When no host has room for a new VM, the call is retried on every host for up to 30 seconds, then fails with nothing changed: try again in a minute.

What changes:

- A site's published files move to `/home/runtime/app` and keep serving at the same URL until a program's port is exposed; functions, secrets and the database keep working. `cool.json`, hidden files (names that start with a dot) and `node_modules/` are never served. Every other file in `/home/runtime/app` can be fetched on a public site, so keep code and data that must not be public outside it.
- Once a service exposes a port, the program answers every path, `/` included, except `/api` on a site with functions, and `/home/runtime/app` is never served as files again, even after the port is removed: the program serves its own static files.
- Programs get `COOL_COMPUTER` (the computer's name), `COOL_URL` and `COOL_EMAIL`; files they create are readable by the site (umask 022).
- It is one-way: `cool_publish` to the site is refused from then on. `cool_write_files` writes its files (anywhere under `/home/runtime`; a relative path starts at `/home/runtime/app`), `cool_mkdir` creates a folder, and `cool_list_files` and `cool_read_file` read them. `cool_exec` (`computer`, `command`, optional `cwd` and `timeout` in seconds, 60 by default, at most 300) runs one shell line and returns its `status`, its exit code and the end of its output. Check `status` even when the exit code is 0: a command that lost a process can go on and exit 0. `reason` `out_of_memory` means the computer ran out of memory and its kernel killed a process of the command, and `error` then says what to do. When `cool_get_computer` shows `stopped_for_memory_at`, the host stopped the whole computer for memory at that time: its files stayed, every program it ran ended, and it restarts by itself, its service with it.
- The computer stays on until it is deleted (`cool_delete_computer`, only when the user asked).

## The computer

- 2 vCPUs, Ubuntu 24.04, no swap. User `runtime` with administrator rights without a password. Preinstalled: Python 3, Node 22, Go, git, gh, build tools, Claude Code, Codex, Grok, Antigravity (`agy`) and Pi. An older VM may not have `agy`: [install it there](https://antigravity.google/docs/install/).
- Memory: one VM can use up to the account's full 8 GiB (`free` shows 8 GiB), but all the account's computers share that one 8 GiB pool, and the account has at most 20 VMs. Memory a computer frees goes back to the pool, so an idle computer holds about 110 MiB. When the pool has too little room, giving another site a VM is refused at once (`account_memory_full`); stopping a program that holds memory, or deleting a computer, makes room.
- Outbound internet is open by default; private network ranges are blocked. `cool_get_computer_network`, `cool_set_computer_network` and `cool_list_network_denials` show and change it.

## Services

- `cool_run_service` saves and starts the computer's one program and keeps it running:
  - `command`: one shell line that starts the long-running program. It runs again on every restart, so install dependencies once first with `cool_exec` instead of in this line.
  - `port`: the URL reaches the program on that port, for every path but a site's functions (`/api`); it is ready when the port accepts connections. Ports 3129, 18080 and 18088 are reserved; 8080 is free. Leave `port` out for a bot or worker: it is running once it has stayed up for 5 seconds, and the URL is left as it was. Never add a dummy port.
  - `cwd`: defaults to `/home/runtime/app` with a port and `/home/runtime` without one.
  - `secrets`: a secret set whose keys the program gets as environment variables at every start.
  - `env`: more environment variables, as `{"KEY": "value"}`; keep keys in a secret set instead.
- A crashed program is restarted automatically after 1 second, then longer after each crash, up to a minute; one that exits with code 0 stays exited. A program still installing or starting returns `status: starting` and keeps starting in the background: check it with `cool_get_service`, and do not run it again.
- `cool_get_service` shows its status (starting, running, restarting, stopped, exited or failed), readiness, restart count, last exit and last output; `cool_get_service_logs` its output. `cool_restart_service`, `cool_stop_service` (keeps its configuration) and `cool_clear_service` (removes it) change it. Calling `cool_run_service` again replaces it. After `cool_write_files` changes the program's files, restart it.
- One service per computer. Another long-running program needs its own systemd unit, created with `cool_exec`: user `runtime`, working directory `/home/runtime/app`, always restarted.

## Secrets and integrations

- `cool_request_secrets` (`secret_set`, `keys`, optional `proxy` as `{"KEY": "<host>"}` to keep a key off the computer) returns a link for the user, who types the keys on that page, never in the chat; the set's other keys stay. Never ask for your Cool Computers key; a value shaped like one is refused. `cool_list_secrets`, `cool_get_secret_metadata` (`secret_set`) and `cool_list_secret_audit` show names, keys and history, never values.
- For a single command, the `cool` program that comes with the computer gives one process a set's keys: run its `secrets exec` with `cool_exec`, and read its help first.
- Integrations (`cool_list_integrations` shows them all, `cool_connect_integration` connects one): Claude Code, Codex, Grok, Antigravity and GitHub, and services Cool Computers only reads from, such as Google Workspace, Slack, Notion, Linear and Airtable: `cool_read_integration` reads from one, with or without a VM. Claude Code and Antigravity give the owner a code to paste, so the owner connects those two in the app, in Settings → Integrations; never ask for a code or a token. Every computer that is not shared holds Claude Code's sign-in and the access that Antigravity gets from Google, good for an hour; all other credentials stay on Cool Computers' servers. Pi uses the Codex connection, and git and gh use GitHub automatically. Connect one only when the user asks.
- A shared computer gets no integrations, and only the secret sets it already uses: the one its own `cool.json` names, and those its services were started with. A service keeps its sets, also when an editor restarts it. A key limited to one host stops working in its services while the computer is shared, except in the site's functions.

## GitHub workspaces

Call `cool_plan_switch_workspace` before `cool_switch_workspace`, and apply only a ready plan that matches the requested repository and branch.
