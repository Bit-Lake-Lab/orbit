# orbit

[Español](README.es.md)

`orbit` brings an [OrbitApp](https://orbitapp.bitlakelab.com) app to a folder
on your computer. You or your coding agent change it, run it and test it
there, and send to OrbitApp only what is ready.

This repository has the guide to install it and the plugin for coding agents.
The command itself is downloaded from orbitapp.bitlakelab.com.

## Install

On macOS and Linux:

```sh
curl -fsSL https://orbitapp.bitlakelab.com/cli/install.sh | sh
```

On Windows, run it inside [WSL](https://learn.microsoft.com/windows/wsl/install).

The installer checks the download against its published sum and puts `orbit`
in `~/.local/bin`. If that folder is not in your `PATH`, it says how to add
it. To update, run the same line again.

## Start

You need an app in OrbitApp that you can build. If you have none, create it
there first.

```sh
orbit clone my-app      # your browser opens: choose the app and what this computer may do
cd my-app
orbit dev               # runs the app here and follows the files as you save them
orbit test              # runs its tests here
orbit push -m "What changed and why"
```

`orbit push` changes the draft, which the people who use the app do not see.
You review it and publish it from the web.

The first time, `orbit dev` and `orbit test` download what runs the app (about
20 MB) and, if you do not have version 7 or later, MongoDB.

## Commands

| Command | What it does |
|---|---|
| `orbit status` | what changed here, and in OrbitApp |
| `orbit check` | compiles the app on this computer |
| `orbit dev` | runs it on this computer; `--with <test id>` begins with that test's records |
| `orbit test` | runs its tests on this computer; `--remote`, in OrbitApp |
| `orbit pull` / `orbit push` | brings what changed / sends it to the draft |
| `orbit publish` | publishes the draft, if this computer was allowed to |
| `orbit docs` / `orbit modules` | the language apps are written in / what they can be made with |
| `orbit logout` | takes this computer's permission away |

## With a coding agent

An app's folder already has what an agent needs: a guide (`AGENTS.md`) and the
tools (`.mcp.json`). Open your agent there and ask for the change.

To begin from any folder in Claude Code, install the plugin:

```sh
claude plugin marketplace add Bit-Lake-Lab/orbit
claude plugin install orbitapp@orbitapp
```

In Codex:

```sh
codex mcp add orbit -- orbit mcp
```

## Without installing anything

If your agent cannot install `orbit`, connect it over the internet to this MCP
server:

```
https://orbitapp.bitlakelab.com/mcp
```

When it connects, your browser opens: sign in, choose one app and what the
agent may do. It works on the draft in OrbitApp, with no files on your
computer. In Claude Code:

```sh
claude mcp add --transport http orbitapp https://orbitapp.bitlakelab.com/mcp
```

and approve it with `/mcp`. With a computer, `orbit` is still the better way:
it runs the whole app and its tests there.

## What it may do

- The permission is for one app, expires, and can be taken away in your account.
- It does not open the app's real records, your account or your other apps.
- Publishing is a separate permission, and it is never ticked beforehand.
- What you run with `orbit dev` stays on your computer: no e-mails, webhooks
  or charges are sent.

## Help

Open an issue here. Do not include tokens or data of your app.
