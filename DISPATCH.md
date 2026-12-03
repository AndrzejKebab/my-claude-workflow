# DISPATCH — how subagents deliver work (binding)

Governs every use of the Agent tool.

- **A dispatched agent writes its report to a file and returns the path.** The brief names the path. The final message holds only the path, a one-line verdict, and what the agent could not determine.
- **Why:** the message bus caps a report and delivers its tail; relaying an agent's bytes spends the orchestrator's context; a large fan-out produces more than a message can carry.
- **Where:** a tracked location in the repository under work (`.scratch/<topic>/NN-<slug>.md` where it exists), so the finding survives the session and is reviewable in a diff. Check that it is not gitignored. When no tracked location fits, use the session scratchpad and say so.
- **Pick a write-capable agent type at dispatch** (`general-purpose`, `claude`, a project's own agents). `Explore` cannot write or redirect, so it cannot deliver a report file, and resuming it afterwards does not help. Use `Explore` only when the answer fits in a message.
- The orchestrator reads the file when it needs the contents, and summarizes.
