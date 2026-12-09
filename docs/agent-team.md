# Agent team

The Mona's Project Pulse dashboard will be built by a coordinated team of custom agents, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the work, delegates tasks to specialists, manages file ownership and dependencies, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies risks and dependencies, and produces an ordered implementation plan without writing code. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic, fixes bugs, creates assigned runnable-app support files, and validates deterministic, testable behavior. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines and implements the dashboard's user experience, accessibility, information hierarchy, responsive behavior, and visual design. | `.github/agents/designer.agent.md` |

The Orchestrator starts with the Planner, then assigns implementation and design work to the Coder and Designer in parallel where their file scopes do not overlap, and finally verifies that the complete dashboard works together.
