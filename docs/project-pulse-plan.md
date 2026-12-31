# Mona's Project Pulse implementation plan

## Summary

Build a small, static Project Pulse dashboard for contributors. The repository currently contains no `app/` implementation or `.vscode/launch.json`; the requirements are defined in `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, and the custom agent definitions.

The dashboard must:

- Show the exact title **Project Pulse**.
- Display multiple project cards.
- Show each project's name, owner, status, recent activity, priority/risk, and contributor-friendly summary.
- Load project data from `app/project-data.json`.
- Use polished, responsive, accessible styling.
- Run through **Run Project Pulse Dashboard** from `.vscode/launch.json`.
- Open `index.html`, not a server directory listing.

No frontend framework or package installation is required. The app should use HTML, CSS, JSON, and inline browser JavaScript if needed to render JSON data.

## Ordered implementation steps

### 1. Confirm requirements and ownership

**Owner:** Orchestrator, informed by Planner

Review:

- `.github/project-pulse-brief.md`
- `.github/agents/planner.agent.md`
- `.github/agents/designer.agent.md`
- `.github/agents/coder.agent.md`
- `.github/agents/orchestrator.agent.md`
- `.github/steps/2-step.md`
- `.github/steps/3-step.md`
- `scripts/validate-exercise.sh`

Confirm the required fields, CSS hooks, launch name, server command, URL, and file boundaries before implementation.

### 2. Define the visual and accessibility direction

**Owner:** Designer  
**Assigned file:** `app/styles.css`

Designer responsibilities:

- Establish the Project Pulse visual hierarchy.
- Style the dashboard shell through `.dashboard`.
- Style every project card through `.project-card`.
- Provide visible status badges and clear priority/risk treatment.
- Use readable typography, spacing, rounded corners, contrast, and shadows.
- Define responsive behavior for narrow and wide screens.
- Preserve accessible focus states and readable color contrast.
- Ensure the first viewport clearly resembles a dashboard rather than a plain HTML page.
- Report design decisions and assumptions to the Orchestrator and Coder.

The Designer should not modify `app/index.html`, `app/project-data.json`, or `.vscode/launch.json` in this phase.

### 3. Create the project data

**Owner:** Coder  
**Assigned file:** `app/project-data.json`

Coder responsibilities:

- Create valid JSON with a top-level `projects` array.
- Include several representative projects.
- Give every project `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Include a concise contributor-facing `summary` field if the team confirms that the brief's summary requirement should be represented separately from `recentActivity`.
- Use consistent, human-readable status and priority values.
- Avoid empty or misleading data that would make the UI appear unfinished.

This can run in parallel with the Designer's CSS work because the files do not overlap.

### 4. Implement the dashboard page

**Owner:** Coder  
**Assigned file:** `app/index.html`

Coder responsibilities:

- Add the exact page title and visible **Project Pulse** heading.
- Reference `styles.css`.
- Load `project-data.json`.
- Render project cards with the `project-card` class.
- Display each project's name, owner, status, recent activity, priority, and summary where available.
- Use semantic HTML, accessible headings, labels, and meaningful status text.
- Include a loading state and a clear error state if JSON loading fails.
- Keep rendering deterministic and avoid requiring a build step.
- Ensure the page retains useful structural content if JavaScript or data loading is unavailable.

The Coder should consume the Designer's CSS hooks and layout decisions rather than introducing conflicting selectors.

### 5. Create the VS Code launch configuration

**Owner:** Coder  
**Assigned file:** `.vscode/launch.json`

The configuration must:

- Be strict JSON with no comments.
- Use the exact name **Run Project Pulse Dashboard**.
- Set `cwd` to `${workspaceFolder}/app`.
- Run `python3 -m http.server 5500`.
- Use a server-ready action to open `http://localhost:%s/index.html`.
- Open `index.html`, not the app directory root.
- Use a deterministic port and configuration structure compatible with VS Code.

This can be drafted in parallel with the HTML and CSS, but final validation must occur after all files exist.

### 6. Integrate and review

**Owner:** Orchestrator with Coder and Designer input

Review:

- Whether HTML class names match CSS selectors.
- Whether JSON field names match the rendering logic.
- Whether optional summary handling is consistent.
- Whether the launch working directory and URL resolve correctly.
- Whether the dashboard remains usable at mobile widths.
- Whether no agent modified files outside its assigned scope.

## File assignments

| File | Primary owner | Responsibilities |
|---|---|---|
| `app/index.html` | Coder | Semantic page structure, Project Pulse heading, data loading, card rendering, loading/error states |
| `app/styles.css` | Designer | Visual system, responsive layout, `.dashboard`, `.project-card`, badges, spacing, contrast, focus states |
| `app/project-data.json` | Coder | Valid `projects` array and project records with required fields |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named **Run Project Pulse Dashboard** |
| `docs/project-pulse-plan.md` | Planner/Orchestrator | Implementation plan and coordination record |

The Designer provides visual decisions to the Coder without editing Coder-owned files.

## Dependencies

1. The project brief and custom agent definitions must be read before implementation.
2. The Designer's CSS hooks and layout decisions must be available before the Coder finalizes markup.
3. `app/index.html` depends on the data contract in `app/project-data.json`.
4. The HTML's JSON loading requires a local HTTP server; opening the file directly with `file://` may fail due to browser security restrictions.
5. `.vscode/launch.json` depends on the final app location being `app/` and must launch from that directory.
6. Full integration validation depends on all four required files being present.

## Parallel work decisions

After requirements are confirmed, these tasks can run in parallel because their file scopes do not overlap:

- Designer creates `app/styles.css`.
- Coder creates `app/project-data.json`.
- Coder drafts `.vscode/launch.json`.

`app/index.html` should be finalized after the data contract is agreed and the Designer has established the CSS hooks and layout direction. Final integration and browser validation must remain sequential after all implementation files are complete.

## Sequential work decisions

1. Requirements review before delegation.
2. Data contract agreement before finalizing JSON rendering in `index.html`.
3. Designer's CSS hook decisions before final HTML/CSS integration review.
4. HTML, data, and CSS completion before browser validation.
5. Launch configuration validation after the app files are available.
6. Final Orchestrator review after all implementation work is complete.

## Edge cases and risks

- **JSON fetch failure:** Show an informative error message rather than an empty dashboard.
- **Malformed JSON:** Validate parsing and ensure the UI fails visibly and gracefully.
- **Missing fields:** Use safe fallback text such as "Not provided."
- **Empty projects array:** Show an empty-state message instead of rendering a blank page.
- **Direct file opening:** Document that the launch configuration or an HTTP server is required for JSON loading.
- **Status and priority contrast:** Do not rely on color alone; include visible text.
- **Long project names or activity text:** Allow wrapping without breaking card layout.
- **Small screens:** Use a single-column layout and avoid horizontal scrolling.
- **Port conflicts:** Port `5500` may already be occupied; report this clearly or document the expected remediation.
- **Directory listing risk:** Ensure `serverReadyAction` opens `/index.html`.
- **Scope drift:** The Designer must not overwrite Coder-owned files, and the Coder must not replace design decisions without coordination.
- **Summary ambiguity:** The brief requests a contributor-friendly summary but the required schema does not list `summary`. Decide whether to add an optional `summary` property or treat `recentActivity` as the summary.

## Validation expectations

### Static validation

- Confirm all required files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Parse both JSON files with `python3 -m json.tool`.
- Confirm `index.html` references `styles.css` and `project-data.json`.
- Confirm `index.html` contains `Project Pulse`, `project-card`, and visible status, recent activity, and priority output.
- Confirm `styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Confirm `project-data.json` contains a top-level `projects` array and all required project fields.
- Confirm `launch.json` contains:
  - `Run Project Pulse Dashboard`
  - `python3 -m http.server 5500`
  - `${workspaceFolder}/app`
  - `index.html`
  - `http://localhost:%s/index.html`

The repository's `scripts/validate-exercise.sh` validates repository scaffolding and related workflow expectations, but it is not a complete browser test for learner-created app behavior.

### Runtime validation

Using VS Code Run and Debug:

1. Select **Run Project Pulse Dashboard**.
2. Confirm the server starts from `app/`.
3. Confirm the browser opens `index.html`.
4. Confirm the dashboard, not a directory listing, appears.
5. Confirm multiple project cards render.
6. Confirm each card shows owner, status, recent activity, priority, and summary where supported.
7. Test a narrow viewport.
8. Inspect keyboard focus and readable contrast.
9. Stop the server after validation.

## Open questions

1. Should the contributor-friendly summary be a separate optional `summary` field, or should `recentActivity` serve as the summary?
2. Should status and priority values use a fixed vocabulary such as `Active`, `Blocked`, `At Risk`, `High`, and `Low`?
3. Is `python3` guaranteed in every learner's Codespace, or should the launch plan document a fallback?
4. Should the dashboard be purely static with inline JavaScript, or is adding a separate JavaScript file acceptable? The current exercise explicitly names only the three app files, so inline JavaScript is the least disruptive choice.
5. Should visual review be limited to manual browser inspection, or should a future iteration add automated accessibility or browser tests?
