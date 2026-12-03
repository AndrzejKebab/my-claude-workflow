## Never edit files with bash

**Edit and Write are the only ways to change a file.** Not `sed -i`, not `python3 - <<PY`, not `node -e`, not `printf > file`, not a heredoc that writes source, not `>>` on a tracked file.

- Post-edit hooks (format, lint, verify) fire on `Edit|Write|MultiEdit|NotebookEdit` and cannot fire on Bash. A file written through the shell is the one file nothing checked. Measured 2026-07-23: of two copies of the same content, the Write copy came back formatted and linted, and the `printf` copy was untouched.
- A tricky escape or a repetitive rename is not a reason: use Edit, and Read the file first when the string is awkward.
- Scripted writes are only for generated artefacts and throwaway scratch files.
- If a shell write is unavoidable, run the repository's formatter and linter over exactly the files it touched, in the same turn, and report the result.
