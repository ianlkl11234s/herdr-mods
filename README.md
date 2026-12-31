# herdr-mods

**See your coding agents as sea turtles, and bring them back after a reboot.**

Two mods (add-ons) for the [Herdr](https://herdr.dev) desktop app, built and tested on Herdr 0.1.16 on macOS.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/herdr-mods/issues)

| Mod | What it does |
|---|---|
| [**aquarium**](aquarium/) | A pixel-art strip under your terminals. Every agent is a sea turtle: it swims while working, floats up when done, sleeps on the sand when idle, and a shark drifts over when it is blocked and waiting for you. You can feed the turtles; fish and a distant shark pass by now and then. |
| [**agent-restore**](agent-restore/) | Brings Claude Code agents back after a reboot. It keeps a snapshot of every agent (launch flags, config dir, session id), and after a reboot lists the ones that were cut off in the right-hand panel. One click resumes them in their original panes with their original flags and account. |

<p>
  <img src="aquarium/preview.png" alt="aquarium preview" width="720"><br>
  <img src="agent-restore/preview.png" alt="agent-restore preview" width="360">
</p>

## Install

Each folder follows the herdr.dev gallery layout: `mods/<name>/`, a `RECIPE.md` (a brief an agent can rebuild it from) and a `preview.png`.

- **Ask your Herdr agent:** "Add the mod at https://github.com/ianlkl11234s/herdr-mods/tree/main/aquarium" (or `agent-restore`).
- **By hand:** copy `<folder>/mods/<name>/` into `~/.config/herdr-app/mods/`, then add the block(s) shown in that mod's `README.md` to your layout and run `herdr-app check ~/.config/herdr-app/mods/<name>`.

Read each mod's README first. **agent-restore runs `hc` and shell commands, reads Claude Code's session files and transcripts, and types `claude --resume …` into your terminals**; its README says exactly what and why.

UI text is English by default; set the block prop `"lang": "zh-TW"` for Traditional Chinese.

## How it works

- **The app does the swimming:** redrawing every frame would be wasteful. [`sea.js`](aquarium/mods/aquarium/sea.js) only sets where each turtle goes and how long it takes, and Herdr animates the move. A timer checks every 2 seconds when something is changing and every 10 seconds otherwise.
- **The shark shows how long you kept an agent waiting:** it moves closer after 1, 3, 6 and 10 minutes. [`main.js`](aquarium/mods/aquarium/main.js) saves when each status began, so a reload does not start the count again.
- **Telling a reboot from `/exit`:** both leave a terminal without Claude Code. [`bar.js`](agent-restore/mods/agent-restore/bar.js) compares the process number of the terminal's shell: a new one means the terminal was recovered. This rule follows [VladTemp27/herdr-mods](https://github.com/VladTemp27/herdr-mods).
- **Rebuilding the start command:** [`core.js`](agent-restore/mods/agent-restore/core.js) keeps your launch options, removes the ones that pick another session and the first prompt, then adds `--resume`. So the old task is not sent again.
- **Checking before it types:** the session must not be running elsewhere, which [`core.js`](agent-restore/mods/agent-restore/core.js) confirms with the process start time, not only the process number. The terminal must also be an idle shell (this check is adapted from VladTemp27/herdr-mods).

## Before you install

- **agent-restore is for macOS only.**
- **It has not been through a real reboot yet.** It was tested by killing the shell in one terminal, which Herdr treats the same way as a lost program. Its README lists what is and isn't tested.
- **It stores short parts of your conversations** on your computer, so that you can recognize each agent in the list.

## Credits and license

[MIT](LICENSE). Parts of agent-restore are adapted from [VladTemp27/herdr-mods](https://github.com/VladTemp27/herdr-mods) and follow a pattern from [Herdr Desktop's mods](https://github.com/herdrdev/herdr-app), both under the [Apache License 2.0](LICENSES/Apache-2.0.txt). aquarium was inspired by the Woolhill mod by adamentwistle. See [NOTICE](NOTICE) for details.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
