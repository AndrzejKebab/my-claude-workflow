# Harness / environment quirks (binding)

Claude Code on Linux or macOS only; other harnesses ignore this. The environment is not editable (per-session shell snapshots, hook-driven tooling): adapt, and do not "fix" it by editing the shell or settings. RTK is healthy and intentional ([[RTK.md]]).

- The Bash tool runs **zsh** (`SHELL=/usr/bin/zsh`) through a per-session shell snapshot. There, `grep` is a function that routes to Claude's bundled ripgrep-backed grep.
- Never `grep --include`: ripgrep has no such flag (its flag is `-g`/`--glob`), and unquoted `--include=*.cs` fails first with zsh `no matches found`. Use `rg -g '*.cs' pat path` or plain `grep -rn pat file`. For GNU grep semantics use `command grep …` or `bash -c 'grep …'`.
- Control flow is zsh, not fish or bash: `$(seq 1 5)`, not `(seq 1 5)`. Quote every glob. Wrap loops and heredocs in `bash -c '…'` when unsure. A parse error in a parallel Bash batch cancels the whole batch.
