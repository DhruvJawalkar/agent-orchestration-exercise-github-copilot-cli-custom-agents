# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the following custom agent team for Mona's Project Pulse dashboard:

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) - Coordinates the Planner, Coder, and Designer; divides work into dependency-aware phases, assigns file scopes, avoids conflicting edits, verifies integration, and reports the final result. It does not implement the dashboard itself. Definition: `.github/agents/orchestrator.agent.md`
- **Planner** (`Claude Opus 5.5 (copilot)`) - Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. Definition: `.github/agents/planner.agent.md`
- **Coder** (`GPT-5.5 (copilot)`) - Implements application code and logic, fixes bugs, maintains predictable structure and explicit errors, validates behavior, and creates assigned runnable-app support such as `.vscode/launch.json` for Project Pulse. Definition: `.github/agents/coder.agent.md`
- **Designer** (`Gemini 3.7 Flash (copilot)`) - Defines the UI/UX direction and visual design, with focus on accessibility, information hierarchy, responsive behavior, and clear Project Pulse dashboard affordances. Definition: `.github/agents/designer.agent.md`

## How the team will work together to build Project Pulse

The Orchestrator will send the dashboard requirements to the Planner, which will research the repository and return an implementation plan with file assignments, dependencies, and validation expectations. The Orchestrator will divide that plan into phases and assign separate work scopes to the Designer and Coder; design and implementation work will run in parallel only when it does not overlap or introduce dependencies.

The Designer will establish the dashboard's layout, visual hierarchy, responsiveness, and accessibility. The Coder will implement the application logic and frontend structure, along with any assigned launch configuration. The Orchestrator will integrate and verify the completed work, resolve blockers, and present the final outcome.
