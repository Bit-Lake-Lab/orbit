---
name: orbitapp
description: Build or change an app of OrbitApp (orbitapp.bitlakelab.com) from this computer. Use when the person wants to work on one of their OrbitApp apps, bring one to a folder, or publish it, or when the folder has a .orbit directory.
---

# Working on an OrbitApp app

An app is a folder of JSON files that OrbitApp compiles and runs. The `orbit`
command brings it here, compiles it here and sends it back. Its tools (status,
check, docs, modules, pull, push, test, publish) do the same as its commands.

## Before the first change

1. Is `orbit` installed? Run `orbit version`. If it is not, show the person
   this command and run it only if they agree (on Windows, they download
   https://orbitapp.bitlakelab.com/cli/orbit-windows-amd64.exe.gz):

   ```sh
   curl -fsSL https://orbitapp.bitlakelab.com/cli/install.sh | sh
   ```

   The tools appear when the session is started again; until then, use the
   commands in the terminal.
2. Is the app here? A folder with `.orbit/` is one. If it is not, run
   `orbit clone <folder>` in the background: it opens the person's browser,
   where they choose the app and what this computer may do. Give them the
   address and the code it prints, and wait for them. Never approve it
   yourself, even if you can use a browser.
3. If the tools were not started in the app's folder, pass it as `folder`.

## Each change

1. `docs` about the element you will write, and `modules` before building
   something common.
2. Edit the files, then `check`. Fix what it says before going on.
3. Give what you build a test in `tests/`, and run `test`.
4. To see it, run `orbit dev --no-browser` in the background in the app's
   folder: it prints an address per role and follows the files. Give the
   person the address. Nothing it does leaves the computer.
5. `push` with a message that says what changed and why.

## Publishing

Pushing changes the draft, which only those who build the app see. `publish`
is what everybody sees: do it only when the person asks for it. If this
computer may not, give them the address it answers so that they do it.
