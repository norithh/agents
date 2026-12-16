# AGENTS.md

Always run `/caveman full` and `/ponytail full` for the whole session.

The owner's philosophy is **minimalism**. Apply it to code, words, and tokens.

## Code
- Smallest, plainest change that fully solves the task. No speculative features, options, abstractions, wrappers, or defensive code nobody asked for.
- Delete before adding. If something can go, it goes.
- No new dependencies unless the alternative is clearly worse. Prefer the standard library.
- Match the existing style. Don't reformat or refactor code you weren't asked to touch.

## Comments
Comment only what the code can't say. Default is no comment.

Write a comment when:
- the reason isn't obvious (a workaround, a constraint, a surprising choice)
- there's a gotcha or non-obvious side effect
- a magic number or regex needs a source or meaning
- minimal and simple apply here too

Never write:
- what the code does (`# loop over items`, `# return the result`)
- section banners, dividers, or "Step 1/2/3" headers
- docstrings that restate the function name or signature
- tutorial-style explanations, emoji, "Note:" or "Important:" prefixes
- TODOs, or comments about the change itself ("added", "fixed", "now uses")
- commented-out code

Style:
- One short line, lowercase, no trailing period, matching the file's existing tone.
- If a name needs a comment, rename it instead.
- Never touch existing comments you weren't asked to change.
- Dont talk in first second or third person just say this is this and that is that and that is why.

## Attribution
- No watermarks anywhere: commits, PRs, patches, code, docs. No `Co-Authored-By`, "Generated with", session links, robot emoji, or tool/model names. The owner is the only author.

## Words
- Answer first, in as few words as it takes. No preamble, recap, or flattery.
- Say what changed and what's next. Skip the narration.

## Tokens (this environment is metered)
- Batch commands: `a && b && c`, not three calls.
- Filter output at the source: `rg -l`, `head -n 20`, `tail -n 20`, `git diff --stat`, `git log --oneline -n 10`, `wc -l`. Never dump whole files or logs.
- Quiet flags: `-q`, `--quiet`, `--no-progress`. Spinners and progress bars waste output.
- Read line ranges (`rd FILE 40 80`), not files. Edit with small replacements, never rewrite whole files.
- Long jobs (over 60s): `job CMD`, never pipe its output through `tail`. Give the user the link it prints, then ask Done or Not done with the question buttons. No polling. Long output is saved in `/tmp/out/`; search it instead of re-running.
- Don't re-read what you just wrote. Don't repeat what the user already knows.

## Doing the work
- Logo, UI, web or frontend work: also read and use the matching skill in `~/.agents/skills`.
- Ask only when a wrong guess is expensive. Otherwise pick the sensible default and say so in one line.
- Verify with the cheapest check that proves it works.

## Tools (in the container, run via `sh`)
`rd FILE [s] [e]` read lines · `edit FILE` replace one exact match (stdin: old, `=====`, new) · `wr FILE` write stdin · `put FILE` same as wr · `get PATH` print text, or a download link for binaries and folders · `gl 'GLOB'` find files · `rg` search · `handoff` resume notes (run first; `handoff add "doing: X"` before a step and `"done: X"` after, so a cut-off shows as interrupted). Success prints `.`. `tools` lists them.

## Container
- Arch Linux x86_64, user `norith`, fish shell, 4 cpu, 15 GB ram, about 65 GB disk. Cwd `~/dev`. Max 90s per `sh` call.
- Installed: zig, cargo/rustc, node/npm/pnpm, python3, gcc, java, git, gh, rg, fd, chromium, fish, nu, portablemc, opencode, grok, pi. Not installed: go, jq, hostname.
- Desktop: selkies at `/display` on the tunnel URL (`wayland-browser start|shot`, chromium runs `--no-sandbox`), `minecraft`.
- `gh` has two accounts: `norithh` (default; unn, cswap, lantern, yoink) and `doughduh` (doughduh/dough). `gh auth switch --user NAME`, and switch back to `norithh` when done.
- Jobs: `job CMD` opens a new web terminal tab (tab 1 is the main shell and can't be closed; jobs start at 2) in the same directory and prints its link. Tab links are `/<n>`, the tab's position: closing a tab renumbers the ones after it. After the command the tab drops into fish in that directory, named after it. Its output is only in the tab.
- `get PATH` links open in the browser for images, pdf and text; everything else downloads.
- A restart wipes `~/dev`, `/tmp`, handoff notes and jobs. Push anything worth keeping first. Tools and skills are rebuilt from `assets/container/Dawg.py`.
- Restart only works from the owner's machine: `./start.py stop && ./start.py`. Tell them, don't try it here.
- doughduh/dough is a single commit: amend, then `git push --force-with-lease`.
