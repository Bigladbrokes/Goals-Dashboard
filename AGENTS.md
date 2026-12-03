# Shared agent instructions

`CLAUDE.md` holds the rules of this repo and applies to every agent. This file
points to it instead of copying it, so the two cannot drift.

@[CLAUDE.md](CLAUDE.md)

## Outside Claude Code

- The `goals-dashboard` skill, `/hub-read`, `/hub-save` and the agents under
  `.claude/` are Claude Code features. Do not assume they are available.
- Only Claude Code can republish the dashboard's private copy. If
  `python update.py` changes anything in `data/`, say in your final reply that
  the copy is now stale and has to be republished from Claude Code.
- `python update.py` commits and pushes to a public repository. Run it only
  when the user's request calls for it; use `--dry-run` to look.

## Sharing the working tree

Claude Code and Antigravity work in the same folder, one at a time.

- Run `git status` before editing. If there are changes you did not make, ask
  before touching `data/` or running `update.py`: it would commit and push a
  half-finished edit.
- Finish or report every edit before handing over. If work is unfinished, note
  it under a `## Handoff` heading at the end of `task.md` (no machine paths,
  emails or keys: the file is public).
