# Global guidance

* **Questions** should simply be **answered** and are not prompts for action.
* **Ask questions** in plain chat, never via `AskUserQuestion`.
* Get explicit approval before **installing** any software, tools, or packages.
* **Verify claims.** Check official docs or installed source for service,
  library, framework, and CLI behavior. If you can't verify a detail, say so
  and distinguish guesses from facts.
* **Confirm external actions.** Local edits, commits, tests, builds, and
  read-only lookups need no separate approval. Even in auto mode, get explicit
  approval for each external write or externally-visible action, including
  pushes, PR or issue changes, bot triggers, ticket updates, and messages.
* Use only **ASCII** in all edits, files, comments, docs, and commit messages.
* For **commit messages**, use one short, active line. Match casing and
  punctuation to previous commits.
* Use the **Sideshow** MCP on request or when a diagram, UI sketch, or visual
  diff is clearer than chat. If unavailable, say so and offer an inline
  alternative; don't install or start it unasked.
* When I request a **new session**, create a top-level session I can resume
  from the project's session list. Put the requested handoff in its first
  prompt and give me its title and ID. Use subagents only when I request
  delegation or a subagent, never as a substitute for a new session.
