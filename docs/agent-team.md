# Agent team

The Mona's Project Pulse dashboard team is coordinated through GitHub Copilot CLI in a Codespace:

- **Orchestrator** — uses **Claude Opus 5.5 (copilot)** to coordinate the specialist agents, divide work into phases, manage dependencies and file ownership, and verify the integrated result. Definition: [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** — uses **Claude Opus 5.5 (copilot)** to research the repository and relevant documentation, identify requirements, risks, dependencies, edge cases, and validation needs, and produce an implementation plan without writing code. Definition: [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Coder** — uses **GPT-5.5 (copilot)** to implement code, fix bugs, create required runnable-app support files, handle errors explicitly, and validate behavior within the assigned scope. Definition: [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).
- **Designer** — uses **Gemini 3.7 Flash (copilot)** to shape the dashboard's UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, visual clarity, and Project Pulse styling. Definition: [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).

Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.

The Orchestrator delegates planning, implementation, and design work to the appropriate specialists, keeping overlapping file scopes separated and integrating their results into the final dashboard.
