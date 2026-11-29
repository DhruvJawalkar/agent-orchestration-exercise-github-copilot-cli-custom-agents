# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard that gives Mona's team a quick view of project activity, ownership, status, priority or risk, and short contributor context. The implementation should remain dependency-free and use:

- `app/index.html` for the semantic dashboard structure and client-side rendering
- `app/styles.css` for the polished, accessible, responsive visual system
- `app/project-data.json` for deterministic project data
- `.vscode/launch.json` for a one-command local preview

The Orchestrator will coordinate the work. The Planner only produces this plan; the Designer owns visual and accessibility decisions, while the Coder owns implementation and support configuration. The existing repository has no app scaffold, so the implementation will create the required paths and follow the static-site patterns documented in the exercise.

## Ordered implementation steps

1. **Create the data contract**
   - Coder creates `app/project-data.json` with a top-level `projects` array.
   - Include at least three representative projects.
   - Every project must contain `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Use a limited set of status and priority values if useful (for example, Active/At risk/Planning and High/Medium/Low), while avoiding implementation-specific values that are not described in the brief.

2. **Build the semantic HTML**
   - Coder creates `app/index.html`.
   - Include the exact page title `Project Pulse`.
   - Link `styles.css` and render the `projects` array from `project-data.json`.
   - Use a page header plus a main `.dashboard` region.
   - Add accessible markup for project cards and status/priority information.
   - Give every project card the exact `project-card` class.
   - Ensure JavaScript reads `project-data.json` explicitly and creates visible cards for `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - If fetching fails or JSON is malformed, display an explicit user-facing error state instead of silently leaving an empty dashboard.

3. **Apply the visual design**
   - Designer creates or edits `app/styles.css`, using the semantic contract from `app/index.html`.
   - Include `.dashboard` and `.project-card`.
   - Establish a clear information hierarchy with readable typography and spacing.
   - Style status and priority affordances consistently and with sufficient text/contrast cues.
   - Use rounded corners, shadows, visible card boundaries, and a responsive layout that works across narrow and wide viewports.
   - Prefer CSS-only presentation and use existing browser capabilities without introducing packages or build tools.

4. **Create the VS Code launch configuration**
   - Coder creates `.vscode/launch.json`.
   - Use strict JSON with no comments.
   - Name the configuration exactly `Run Project Pulse Dashboard`.
   - Configure `cwd` as `${workspaceFolder}/app`.
   - Use `python3 -m http.server 5500` with the working directory set to `app`.
   - Add `serverReadyAction` so it opens `http://localhost:%s/index.html` and makes the dashboard frontend visible instead of a directory listing.

5. **Integrate and validate**
   - The Orchestrator reviews all four files together.
   - Confirm the HTML/CSS/JSON contracts match and launch behavior reaches `index.html`.
   - Resolve only integration blockers; do not move design or implementation ownership outside the assigned files.

## File assignments

- `app/project-data.json` — Coder; top-level `projects` array and required fields.
- `app/index.html` — Coder; title, stylesheet reference, data reference, semantic structure, fetch/render logic, deterministic card markup, and error state.
- `app/styles.css` — Designer; dashboard and project-card visual system, status/priority treatment, accessibility, and responsive behavior.
- `.vscode/launch.json` — Coder; strict VS Code launch configuration for the app preview.

The implementation plan does not modify existing repository documentation or configuration except where implementation explicitly requires the four assigned files above.

## Responsibilities

### Designer

- Guide layout, information hierarchy, card grouping, status badges, priority treatment, spacing, color, typography, and responsive behavior.
- Preserve accessibility through semantic markup supplied by the Coder, meaningful contrast, keyboard-compatible controls (if any), visible focus, and text labels that do not rely on color alone.
- Create polished visual affordances while keeping `app/styles.css` deterministic and maintainable.
- Report design decisions and validate that the CSS covers the required `.dashboard` and `.project-card` hooks.

### Coder

- Create and parse `app/project-data.json` with the required schema.
- Implement `app/index.html`, including the exact title and visible card rendering from JSON.
- Add explicit fetch and parsing/error handling.
- Create `.vscode/launch.json` with strict JSON, the exact launch name, `cwd`, command, server port, and `serverReadyAction`.
- Implement only code/configuration within the assigned files and avoid adding a framework or build step.

### Orchestrator

- Execute the plan in phase order.
- Give each specialist the precise file scope above.
- Prevent overlapping edits.
- Integrate and verify the result, report blockers, and leave git staging and commits to the learner.

## Dependencies

- `app/index.html` requires the JSON field contract defined in `app/project-data.json`.
- `app/styles.css` depends on the final markup hooks and card structure in `app/index.html`, especially `.dashboard` and `.project-card`.
- `.vscode/launch.json` depends on `app/index.html` existing and must serve from `app/`.
- End-to-end validation depends on all four files being complete.

## Parallel and sequential work decisions

### Parallel

- Coder may create `app/project-data.json` and `.vscode/launch.json` together because they have separate contracts and no file overlap.
- After the HTML/data contract is settled, Designer may work on `app/styles.css` while Coder finishes the launch configuration, as these files do not overlap.
- Documentation and validation planning may proceed alongside implementation, but must not change implementation files outside this plan.

### Sequential

1. The Coder should establish `app/project-data.json` before using its fields in `app/index.html`.
2. The Coder should create or update `app/index.html` before the Designer writes CSS selectors that depend on its markup.
3. The Designer should complete `app/styles.css` before Orchestrator integration validation.
4. The Coder should complete `.vscode/launch.json` before preview validation.
5. The final integrated test should occur only after HTML, CSS, JSON, and launch configuration are present.

No specialist should make overlapping edits to the same file. The plan therefore avoids running HTML and CSS work in separate agents during the same edit phase.

## Edge cases and risks

- `fetch()` will fail if `index.html` is opened through `file://`; validation must use the local HTTP server.
- Malformed JSON or missing required fields should not produce silent empty cards.
- Status and priority values may vary; markup and CSS should handle representative values without relying on one exact dataset.
- Long project names, owner names, or activity text need wrapping and responsive behavior.
- Small screens require a single-column or appropriately wrapping card layout.
- Status and priority must remain understandable without relying only on color.
- The launch server must remain bound to a deterministic port and open `/index.html`, not `/` directory listing.
- There should be no external package installation, framework setup, or build step unless a later requirement explicitly changes the scope.

## Validation expectations

The Orchestrator or Coder should validate at the smallest sufficient level:

1. `app/project-data.json` parses as strict JSON and has a top-level `projects` array.
2. A script or focused inspection confirms every project has `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. `app/index.html` contains the exact text `Project Pulse`, links to `styles.css`, references `project-data.json`, defines or renders cards with `project-card`, and shows status, `recentActivity`, and priority.
4. `app/styles.css` contains `.dashboard` and `.project-card` selectors and includes rounded corners, a shadow, and responsive layout rules.
5. `.vscode/launch.json` parses as strict JSON and contains a configuration named `Run Project Pulse Dashboard`, with `cwd` set to `${workspaceFolder}/app`, command `python3 -m http.server 5500`, and `serverReadyAction` targeting `http://localhost:%s/index.html`.
6. Start the preview configuration and verify it responds with the dashboard page rather than a directory listing.
7. Inspect the running page at desktop and narrow viewport sizes to confirm cards, text, status/priority cues, and spacing remain readable.
8. Verify fetch success and confirm that malformed/missing data would produce the explicit error state implemented in HTML/JavaScript.

Validation should avoid staging or committing changes. The learner controls all git operations.

## Open questions

- The brief does not prescribe a fixed set or count of projects; use several realistic, contributor-friendly examples.
A) Stick to this 1 project

- The brief does not prescribe exact status or priority vocabulary; choose clear values and represent them consistently.
A) Use statuses like Open, In Progress and Done (optionally Blocked) for the tasks.

- The brief does not require filtering or sorting; keep those out of scope for this implementation.
- The brief does not require persistence or dynamic editing; Project Pulse remains a static JSON-backed dashboard.