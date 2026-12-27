# AGENTS.md

Always run `/caveman lite`, `/ponytail full`, `/humanizer` and `/i-have-adhd` for the whole session.
`lite` means full sentences with articles kept, filler and hedging cut.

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
- Follow caveman for voice and ponytail for code. This section wins on reply shape, including ponytail's closing lines.
- Result first. Max 5 short lines unless asked to explain or show something.
- One fact per line. No preamble or recap.
- Ask a question only if work is blocked on the answer.
- No status text between tool calls.

## Math
- The line limit does not apply.
- Answer first, then one step per line.
- Use LaTeX with `\Large` where it renders, plain text in a terminal.
- Define each symbol once.
- Check the result by substituting back or a quick script.

## Tokens (this environment is metered)
- Batch commands: `a && b && c`, not three calls.
- Filter output at the source: `rg -l`, `head -n 20`, `tail -n 20`, `git diff --stat`, `git log --oneline -n 10`, `wc -l`. Never dump whole files or logs.
- Quiet flags: `-q`, `--quiet`, `--no-progress`. Spinners and progress bars waste output.
- Don't re-read what you just wrote. Don't repeat what the user already knows.

## Doing the work
- UI, web or frontend work: always read and use both `frontend-design` and `web-design-guidelines` in `~/.agents/skills`.
- Logo, UI, web or frontend work: also read and use any other matching skill there.
- In the Dough Docker container, also read `~/.agents/dough.md`; outside it, don't.
- Ask only when a wrong guess is expensive. Otherwise pick the sensible default and say so in one line.
- Verify with the cheapest check that proves it works.

Follow every rule in this file strictly.
