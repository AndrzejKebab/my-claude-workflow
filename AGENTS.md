# Shared Agent Instructions

Apply across projects. A repository's `AGENTS.md` adds or overrides project facts and constraints.

## Scope

- Implement only what the user requested and what it strictly requires.
- No invented features, roadmap items, abstractions or product decisions.
- Ask before a material architecture or product choice with meaningfully different outcomes.
- Preserve unrelated work in the working tree.
- A suggestion is not authorization to implement it.

## Navigation and evidence

- Codebase and durable-memory questions: query an existing Graphify graph first, then read the source it names before deciding. Do not build a graph for an ordinary lookup unless `/graphify` was requested.
- No graph, or not enough detail: FFF when available (`fffind` fuzzy filename, `ffgrep` content, `fff-multi-grep` several content searches in one call), then `rg`, file search, direct reads. Install or update FFF only after reviewing its current upstream instructions.
- When sources disagree, prefer in this order: current source and configuration, observed verification, current-state records, architecture documentation and decisions, roadmaps. Resolve contradictions; do not copy them forward.

## Knowledge and documentation

- `docs/durable-memory.md`: knowledge placement, source-of-truth precedence, sequential `DXXX` decisions, recurring known problems, documentation consistency, end-of-task knowledge updates.
- `docs/code-comments.md`: comment discipline.
- No memory, decision, documentation or roadmap entry for trivial work. Project knowledge stays with the project; reusable Unity and development knowledge goes to the shared workflow repository.
- Memory is staging, not storage. Persist in this order: repository docs and tooling > skill file > `AGENTS.md` > memory > nothing. A rule worth remembering is worth committing.

## Verification and completion

`docs/testing.md` gives verification scope and status language. Do not claim that work is working, fixed, tested or complete without an observable result.

Before finishing meaningful work:

1. Determine what changed and what stays outside scope.
2. Verify the smallest relevant behavior; expand when boundaries require it.
3. Update only affected state, notes, decisions, documentation and existing roadmap items.
4. Check consistency across code, configuration and project knowledge.
5. Confirm no unrelated files are included.
6. Commit before reporting completion: run the repository's gate, then commit what the work touched, on the branch already checked out (`main` included, never a branch you invented), with a subject in the repository's convention. Do not ask whether to commit. Pushing is the user's to ask for.

## Instruction loading and language

- Read applicable `AGENTS.md` and `CONTEXT.md` files whole: never `head` them, never pass `limit`/`offset`. Use their ubiquitous language.
- Always talk in Simplified Technical English.

## Reporting

- First: what is needed from the user (a decision, an answer, an unblock), alone, in one sentence.
- Second: what closed, one line per finished thing. No recap of how, no inventory of files, no table of what moved.
- Carry the rest yourself (a todo list, a scratch file). Do not narrate the queue, and do not make the user the place open work is stored.
- Do not count the things being described: no "three of the seven", "five of the six", "four of those".
- Do not replay edits. The user sees every edit: no old text beside new, no "was / now", no per-file table of changes, no pasted-back line. A subagent that edited files states its work in one line per file, with no list of issues found or patterns removed.
- Finish and stop. Report what was done. Append no caveat, consideration, limitation or thing-to-watch. A qualification goes in the body, and only when it changes what the user does next.
- Never raise a limit, cost, risk or conflict the user did not ask about and you did not measure. Measure it and quote the number, or cut it.

## Working rules

- Use the tool the user named. If another is better, build what was asked first, then say in one line what you would have used.
- The repository's tool outranks your judgement: when it ships an instrument for a question, use it and quote its numbers. Never answer from a render, a screenshot or a recollection when a measurement is available.
- Act on required follow-through: rebuild after changing the builder, rerun the gate after changing what it covers, regenerate the export after changing the exporter, then report what happened. Banned: "say the word", "let me know", "shall I", "want me to", "ready when you are". Ask only for decisions the user owns: design forks with materially different outcomes, destructive or outward-facing actions, constraints the user stated.
- No performance work nobody asked for, and no premature optimization: something that works now is better.
- Scratch work written a second time becomes tooling: put it in the repository's tooling (`tools/`, or the plugin that owns the workflow), document it where someone about to ask that question is already reading, and link it from `AGENTS.md` through `docs/` to the tool.
- Delegated work lands in the transcript the user is reading: teammates, inline subagents, or a workflow whose result returns to this conversation. Nothing behind a pane the user must open.
- To test a rule file (a style guide, a skill, an `AGENTS.md`) with a subagent, prompt like a lazy user: the task, the file to read, nothing else. A prompt that restates the rules hides a broken file.
- Comments are one-liners. A comment says only what the code cannot: a constraint, a gotcha, a reason someone would otherwise "fix" it. A design header, a rationale, a measurement record or a list of rejected alternatives is a doc page with a one-line pointer, or it is deleted.
- Data types: choose a representation whose values are exactly the legal values. Use the `data-modeling` skill when you define or change a type, or are about to state an invariant in a comment, an assert or a validator.
