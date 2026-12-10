# Shell Rules

Prefer one command per Bash call when an earlier result should decide the next command. `&&`/`||`/`;` chaining and
multi-line commands are fine when the commands are tightly coupled.

## Syntax Rules

| Syntax | Rule |
|--------|------|
| `\|` (pipe) | OK for cheap local one-shot transforms (e.g. `go list ./... \| wc -l`). Expensive/large output → store to `.tmp/` first (see Output Storage below) |
| `$(...)` backticks | OK for trivial values (e.g. `$(git rev-parse --show-toplevel)`). Intermediate result matters or should inform later commands → separate Bash call |
| `for` `while` `if/then` `case` | OK when each item's result is printed, so a failure on one item stays visible (e.g. `echo "== $f"` before each). For a few items whose failures need separate handling, parallel tool calls are clearer |

## Shell or Dedicated Tool

Use whichever is simpler. Bash (`cat`, `sed -n`, `grep`, `find`, short scripts) is fine for reading, searching, and
small mechanical edits.

- Exact or multi-line replacements → `Edit` tool. `sed` escaping makes these easy to get wrong.
- New or fully rewritten files → `Write` tool, or a heredoc for scratch files.
- One-shot JSON parsing → `jq`, not `python`.

Check the session's tool list before using any tool named here; some sessions have no `Grep` or `Glob` tool.

## Working Directory

- Prefer dir flags or absolute paths over `cd`: `git -C <dir>`, `go -C <dir>`, `make -C <dir>`, absolute file arguments.
- No flag/absolute-path option → `cd <dir>` as its own Bash call, then the command as a separate call. `cd` back afterward.

## Killing Processes

Other agents, other sessions, and the user share this machine. Name/pattern kills match their processes too.

| Command | Rule |
|---------|------|
| `pkill`, `killall` | Banned: a name pattern cannot tell your process from someone else's |
| `kill $(pgrep …)`, `kill $(lsof -t -i:PORT)`, `kill $(jobs -p)` | Banned. Same problem: the PID set is not yours |
| `kill -9 -1`, `kill 0`, `kill -- -<pgid>` | Banned. Kills whole sessions/groups |
| `kill <PID>` | Only for a PID from a process you started in this session and whose PID you captured at launch |

Background processes started via the Bash tool → stop with the `TaskStop` tool, never a shell kill.

Port in use, stale server, hung process you did not start:

- Do not kill it. It is very likely another agent's.
- Pick a different port, or work around it.
- Genuinely blocked → report to the user with the PID and command line, and let them decide.

## Safe Deletes

Rule owner: `CLAUDE.md.global` "Deletes on computed paths — fail closed". This section gives the pattern + why.

- Temp dir → create with `mktemp -d`, keep the path in a variable at once, delete only that variable:
  `work=$(mktemp -d); …; rm -rf -- "${work:?}"`.
- Any other computed path → run it through a guard like this before deleting:

```bash
set -eu
target=$(realpath -e -- "${1:?target path required}")
owned=$(realpath -e -- "${OWNED_ROOT:?set OWNED_ROOT to the dir this task owns}")
case "$owned" in
  / | "$HOME") echo "refuse: owned root is $owned" >&2; exit 1 ;;
esac
case "$target" in
  "$owned"/?*) ;;                      # strictly inside the owned dir
  *) echo "refuse: $target is not inside $owned" >&2; exit 1 ;;
esac
rm -rf -- "$target"
```

- Never `rm -rf "$dir"/*` → empty `$dir` turns it into `rm -rf /*`. Delete the dir itself with `${dir:?}`.

Why (dated incident, 2026-12-10): an agent's test wrapper ran `here=$(pwd); rm -rf "$here"/* …` from an already
deleted working dir. `$here` was empty, the command became `rm -rf /*`, and it deleted parts of the owner's home dir
(`~/.local/bin`, `~/.local/share`, `~/.local/go`, podman storage, `~/.cache`) before it was killed.

## Output Storage

Store output to `$PROJECT_DIR/.tmp/<tool>-<slug>.<ext>` first, then Read/Grep the file, when output is any of:

- **Expensive to regenerate** — network/remote calls (`gh`, `curl`, `wget`, `gcloud`/`aws`/`az`, `kubectl`/`helm`, `docker` logs/inspect, `ssh`), full build/test/lint runs.
- **Potentially large** — API/JSON responses, logs, `git log`/`git diff` against remote refs. Large piped output gets silently truncated; a stored file re-reads without re-fetching.
- **Needed more than once** — repeated inspection or multi-step processing.

Small single-value output (`git rev-parse HEAD`, `gh pr view --json state --jq .state`, `wc -l` counts) → use directly, no file.

Example: `gh api /repos/owner/repo/issues > $PROJECT_DIR/.tmp/gh-issues.json`, then Read/Grep/jq the file.

## Temp Files

- Never use `/tmp/`. Use `$PROJECT_DIR/.tmp/` — create if missing; applies outside worktrees too.
- Never commit `.tmp/` or its contents to git.
- Clean up when noticed: delete `.tmp/` files older than 7 days, or largest-first when total size exceeds 50 MB.
