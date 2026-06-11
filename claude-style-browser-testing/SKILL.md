---
name: claude-style-browser-testing
description: Workflow-compatible rewrite of Claude Playwright/browser testing behavior for Codex. Use when a task needs browser automation, UI inspection, screenshots, responsive checks, accessibility checks, local dev-server verification, Playwright tests, or debugging frontend behavior in a browser.
---

# Claude-Style Browser Testing

Use this skill for browser verification and Playwright-style workflows in Codex.

## Tool Routing

- Prefer repo-native test scripts if Playwright, Cypress, Vitest browser mode, Storybook, or similar tools already exist.
- Use Playwright from the project dependency when present.
- If browser tooling is missing and installation is required, ask before installing packages.
- For frontend data visualizations, combine this skill with Build Web Data Visualization skills.

## Workflow

1. **Discover**
   - Inspect `package.json`, lockfiles, test config, app framework, and existing test commands.
   - Find the dev-server command and default port.
   - Check whether screenshots, snapshots, or accessibility tooling already exist.

2. **Run Locally**
   - Start the app using the repo's existing command.
   - If the port is occupied, use the framework's supported alternate port.
   - Keep running sessions under control and stop helper processes when no longer needed.

3. **Inspect**
   - Test the user-critical path, not only page load.
   - Check desktop and mobile viewport behavior.
   - Verify text does not overlap, important images render, controls are reachable, and errors are visible.
   - For canvas/WebGL, confirm nonblank pixels and expected framing when practical.

4. **Automate**
   - Add Playwright tests only when the repo already uses browser tests or the user approves adding them.
   - Keep tests deterministic: stable selectors, explicit waits for app state, no arbitrary sleeps when event-based waits are possible.
   - Capture screenshots only when they help diagnose or verify UI.

5. **Report**
   - State tested browser flows, viewport sizes, commands run, and failures.
   - Include screenshot paths only when files were created.

## MCQ Clarifications

When tooling is absent, ask:

- "Use existing manual browser verification (recommended)"
- "Add Playwright test dependency"
- "Only inspect code, no browser run"

When visual acceptance is subjective, ask:

- "Prioritize correctness and responsiveness (recommended)"
- "Prioritize pixel-level matching"
- "Prioritize accessibility audit"
