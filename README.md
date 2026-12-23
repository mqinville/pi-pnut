# pi-pnut 🥜

My personal setup for the [pi](https://pi.dev) coding agent: the extensions I run, the settings I use, and the system-prompt addendum that tells the agent what's installed.

> **Pre-release snapshot.** This repo is a backup and a showcase, not an installer. It records how my agent is configured so I can rebuild it and others can borrow from it. Expect it to change.

<p align="center"><img src="media/peanut.gif" width="800" alt="pi starting with the pixel-art peanut header, then the spinning 3D peanut"></p>

## What's in the stack

| Extension | What it adds | Source |
|---|---|---|
| **pi-rex-subagents** | Subagents that run in [Rex](https://www.superlogical.com/rex) floating panes, a live Subagents box, and a picker for clarifying questions | [mqinville/pi-rex-subagents](https://github.com/mqinville/pi-rex-subagents) (fork of [pi-interactive-subagents](https://github.com/amosblomqvist/pi-interactive-subagents), ported from tmux to Rex) |
| **pi-omp-chatbox** | An [oh-my-pi](https://github.com/can1357/oh-my-pi) style chatbox: rounded input, powerline status bar, paste and image chips | [mqinville/pi-omp-chatbox](https://github.com/mqinville/pi-omp-chatbox) |
| **pi-peanut-header** | A pixel-art peanut header; click it or run `/peanut` for a spinning 3D ASCII peanut | [mqinville/pi-peanut-header](https://github.com/mqinville/pi-peanut-header) |
| **pi-web-access** | Web search, page/PDF/YouTube fetching, GitHub repo cloning | [npm: pi-web-access](https://www.npmjs.com/package/pi-web-access) |
| **pi-dictate** | Voice dictation into any pi input (Deepgram streaming) | [amosblomqvist/pi-dictate](https://github.com/amosblomqvist/pi-dictate) |

## Showcase

### Subagents in Rex panes
The main agent hands work to disposable subagents. Each one runs in its own Rex pane, and the Subagents box above the input tracks them live. `ctrl+alt+s` selects one, and `/subagents-view minimize|restore|enlarge|dock|float` arranges the panes.

<p align="center"><img src="media/subagents.gif" width="800" alt="two scout subagents running in parallel, tracked in the Subagents box"></p>

| Agent | Tools | Use it for |
|---|---|---|
| `scout` | read, grep, find, ls | Fast read-only code recon |
| `researcher` | web_search, fetch_content, safe_bash | Anything that needs the web |
| `worker` | read, write, edit, bash, web | Making changes; can spawn its own scouts and researchers |

### Questions as a picker
When the agent needs a decision, it asks with a picker: 2 to 4 suggested answers, the recommended one first, plus "Other" for a typed answer. Subagents can ask too, and their questions show up in the main pane.

<p align="center"><img src="media/picker.png" width="800" alt="ask_user_question picker"></p>

### The chatbox
Rounded input box, powerline status bar (model, folder, git branch, context use), and long pastes or images collapse into chips. `/chatbox off` brings back pi's default editor. The status bar icons need a [Nerd Font](https://www.nerdfonts.com/).

<p align="center"><img src="media/chatbox.png" width="800" alt="oh-my-pi style chatbox with a paste chip"></p>

### Web access
`web_search` and `fetch_content` from pi-web-access, with sources cited. Search works without API keys, and more providers can be added.

<p align="center"><img src="media/websearch.png" width="800" alt="web search answer with cited sources"></p>

### Dictation
`alt+m` starts and stops dictation into whichever input is focused, including pickers. `alt+n` cancels. Needs `sox` (`brew install sox`) and a `DEEPGRAM_API_KEY`.

## Configuration

| File | What it does |
|---|---|
| [`agent/settings.json`](agent/settings.json) | My `~/.pi/agent/settings.json`, minus machine-specific fields. My own extensions point to their GitHub repos here; on my machine I load them from local clones for development. |
| [`agent/APPEND_SYSTEM.md`](agent/APPEND_SYSTEM.md) | Added to pi's default system prompt in every session. It lists the extensions the model can't otherwise see (they register no tools), a rule to check installed extensions before pi's docs or the OS, when to use each subagent, and my working preferences. Kept short because it's sent with every request. |

Not included: credentials (`auth.json`), sessions, caches, and the generated model list.

## Rebuilding it

This isn't an installer, but the setup is small:

1. Install [pi](https://pi.dev) and sign in with `/login`.
2. Install the packages: `pi install <source>` for each entry in `agent/settings.json`, or copy its `packages` list into your own `~/.pi/agent/settings.json`.
3. Optionally copy `agent/APPEND_SYSTEM.md` to `~/.pi/agent/APPEND_SYSTEM.md` and edit it for your setup.
4. Run `/reload` or start a new session.

Subagents need the [Rex](https://www.superlogical.com/rex) terminal. Dictation needs `sox` and a Deepgram key. The prompt addendum assumes macOS and Rex.

## Credits

pi-rex-subagents builds on [pi-interactive-subagents](https://github.com/amosblomqvist/pi-interactive-subagents) by amosblomqvist (and HazAT before it). pi-dictate is by amosblomqvist, and pi-web-access is by its npm authors. The chatbox follows the style of oh-my-pi.

## License

[MIT](LICENSE)
