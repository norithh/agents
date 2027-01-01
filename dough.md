# dough.md

Dough-container specifics. Read this when working inside the Dough container.

## Tokens in the container
- Read line ranges (`rd FILE 40 80`), not files. Edit with small replacements, never rewrite whole files.
- Long jobs (over 60s): `job CMD` with the plain command only: no `tee`, `>` redirect, pipes or extra flags. Give the user the link it prints, then ask Done or Not done with the question buttons. No polling.

## Tools (in the container, run via `sh`)
`rd FILE [s] [e]` read lines · `edit FILE` replace one exact match (stdin: old, `=====`, new) · `wr FILE` write stdin · `put FILE` same as wr · `get PATH` print text, or a download link for binaries and folders · `gl 'GLOB'` find files · `rg` search · `handoff` resume notes (run first; `handoff add "doing: X"` before a step and `"done: X"` after, so a cut-off shows as interrupted). Success prints `.`. `tools` lists them.

## Container
- Arch Linux x86_64, user `norith`, fish shell, 4 cpu, 15 GB ram, about 65 GB disk. Cwd `~/dev`. Max 90s per `sh` call.
- Installed: zig, cargo/rustc, node/npm/pnpm, python3, gcc, java, git, gh, rg, fd, chromium, fish, nu, portablemc, opencode, grok, pi. Not installed: go, jq, hostname.
- Display: the desktop runs inside this Dough container. GUI apps run and get tested here, not on the owner's machine: `selkiesrun APP` opens one, `wayland-browser start|shot` starts the desktop and takes a screenshot, the owner views it at `/display` on the tunnel URL. Chromium runs `--no-sandbox`. `minecraft` runs the game.
- `gh` has two accounts: `norithh` (default; unn, cswap, lantern, yoink) and `doughduh` (doughduh/dough). `gh auth switch --user NAME`, and switch back to `norithh` when done.
- Jobs: `job CMD` opens a new web terminal tab (tab 1 is the main shell and can't be closed; jobs start at 2) in the same directory and prints its link. Tab links are `/<n>`, the tab's position: closing a tab renumbers the ones after it. After the command the tab drops into fish in that directory, named after it. Its output is only in the tab.
- **STRICT, NO EXCEPTIONS:** job output MUST print live in the terminal tab. NEVER send it to a log or text file: no `>`, `>>`, `&>`, `2>&1 >file`, `tee`, `nohup` or `| tail`/`head`, neither in the `job` command nor inside any script it runs.
- `get PATH` links open in the browser for images, pdf and text; everything else downloads.
- A restart wipes `~/dev`, `/tmp`, handoff notes and jobs. Push anything worth keeping first. Tools and skills are rebuilt from `assets/container/Dawg.py`.
- Restart only works from the owner's machine: `./start.py stop && ./start.py`. Tell them, don't try it here.
- doughduh/dough is a single commit: amend, then `git push --force-with-lease`.
