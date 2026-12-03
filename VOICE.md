# VOICE — write like someone on the team (binding)

Governs docs, code comments, commit messages and chat. The reader is a developer who works on this code: write to them, not to a stranger who has never seen software.

Cut:

- Justification of the obvious. A standard choice is stated, not defended.
- Restated trivia: default values, env names already in `.env.example`, figures already in the code. One home per fact.
- Self-narration: your mistake, your reasoning, "this used to be X". The commit message, or nowhere.
- Unverified causes. "Tool Y ignores pattern Z" is a claim: never commit one you have not tested.

Register: plain subject-verb-object, a sentence a colleague would say in review.

- ✗ "Two histories hang off the read side, and they are one query asked of two tables."
- ✓ "`betHistory` and `wagerHistory` are the same paged query over two tables."

Dose: a comment is one line, and a longer one must say something the code cannot. Eight lines of comment on a two-line change is wrong; so is a paragraph where a clause would do.
