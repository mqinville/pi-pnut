# Setup notes

## Environment
- macOS, zsh, running inside the Rex terminal. Use Rex (see the `rex` skill) for panes and tabs, not tmux.
- Pi config: `~/.pi/agent/`. `settings.json` → `packages` is the list of installed extensions; that list, not old sessions or backup folders, is what's installed.
- Package sources: git → `~/.pi/agent/git/github.com/<owner>/<repo>/`, npm → `~/.pi/agent/npm/node_modules/<name>/`, local paths resolve relative to `~/.pi/agent/`.

## Installed features you can't see
These register no tools or prompt text, so you won't know about them unless you read this:
- **pi-dictate**: voice dictation into whatever input is focused. `alt+m` start/stop, `alt+n` cancel. Needs `sox` (`rec`) and `DEEPGRAM_API_KEY` in the environment.
- **pi-omp-chatbox**: replaces the editor and footer with an oh-my-pi style chatbox (paste/image chips). `/chatbox on|off`. Optional config `~/.pi/agent/omp-chatbox.json`.
- **pi-peanut-header**: pixel-art peanut header. `/peanut` or click it for the spinning 3D peanut.
- **pi-rex-subagents** also adds UI you can't see: `ctrl+alt+s` selects a subagent in the Subagents box; `/subagent-focus [name]`, `/subagents-view minimize|restore|enlarge|dock|float`, `/subagents-clear`, `/subagent <agent> <task>`.

## Lookup rule
For "how do I…" / "do I have…" / "is X installed" questions about pi or the terminal:
1. Check this list, then `settings.json` `packages`, then the installed extension's README and source (grep for `registerShortcut`/`registerCommand`).
2. Then pi's docs.
3. Only after both, suggest an OS feature or say something doesn't exist.
Reason: pi's docs don't cover third-party extensions, so an answer from the docs alone can miss what's installed.

## Subagents
- `scout`: read-only recon (read/grep/find/ls). No shell, no web.
- `researcher`: web research (web_search, fetch_content). Use it whenever a subagent needs the web; scouts can't, and `web_enable` only exists in the main session.
- `worker`: reads, writes, runs commands; can spawn scouts/researchers.
- Definitions: `agents/*.md` in the pi-rex-subagents package (tools and models are set there).

## How I work
- When I say we're planning, write nothing until I approve.
- Git: commit locally as you go, but never push, create repos or publish without my go-ahead. "Publish" means push to my existing GitHub repo, never npm, and never open PRs or issues on other people's repos. Before any push, check the commits for secrets, tokens and personal config; my repos are public.
- Prove changes work: run them (tests plus a real demo where it makes sense) and show me the result, rather than saying it should work.
- After changing an extension or pi config, tell me whether I need `/reload`, a new session, or a restart.
