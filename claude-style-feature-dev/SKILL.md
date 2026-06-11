---
name: claude-style-feature-dev
description: Workflow-compatible rewrite of Claude feature-dev behavior for Codex. Use when the user asks to build, modify, extend, or plan a feature and wants Claude-like exploration, architecture, implementation sequencing, parallel agents, code review, and verification while using Codex-native tools and official plugins where available.
---

# Claude-Style Feature Dev

Use this skill to run feature work with a Claude-like shape while staying native to Codex.

## Operating Rules

- Start by reading the existing repo shape: docs, config, package files, relevant source, tests, and recent local state.
- Use `superpowers:brainstorming` before changing behavior when design choices are open.
- Use `superpowers:writing-plans` for multi-step work after the design is clear.
- Use `superpowers:test-driven-development` for bugfixes or features where a focused test can define the behavior.
- Use `superpowers:using-git-worktrees` when the work should be isolated from a dirty workspace or long-running branch.
- Prefer official Codex plugins over personal workflow text: GitHub for repo/PR context, Codex Security for security-sensitive changes, CodeRabbit for review, and Build Web Data Visualization for visualization/frontend analytics work.
- Ask MCQ-style questions when clarification is needed. Keep each question to one decision with 2-3 options and put the recommended option first.

## Workflow

1. **Explore**
   - Inventory the relevant files with `rg --files`, `rg`, and targeted reads.
   - Identify existing conventions, framework, tests, scripts, package manager, and risky areas.
   - Check whether the task decomposes into independent slices.

2. **Frame**
   - State the goal, constraints, likely files, and success criteria.
   - If the user has not specified an important choice, ask one MCQ-style question.
   - For substantial work, propose 2-3 approaches with tradeoffs and a recommendation.

3. **Plan**
   - Use a written plan for multi-step work.
   - Define disjoint implementation slices when parallel agents can help.
   - Include verification commands before coding.

4. **Implement**
   - Keep edits scoped to the requested behavior.
   - Follow local patterns instead of introducing new architecture by default.
   - Use subagents only for independent, bounded work with non-overlapping write scopes.

5. **Review**
   - Run focused tests first, then broader tests when risk justifies it.
   - Use `superpowers:verification-before-completion` before claiming success.
   - For larger changes, use CodeRabbit or a focused review pass before final response.

## Parallel Agent Pattern

Use parallel agents for sidecar tasks that do not block the next local step:

- Explorer agent: map an unfamiliar subsystem.
- Test agent: inspect or improve a separate test surface.
- Review agent: check a completed patch for bugs or missing coverage.

Do not delegate the immediate critical-path task if local progress depends on it.

## Output Shape

For status updates, report:

- what was inspected
- what decision was made
- what changed
- what verification passed or could not be run

Keep final responses short and include file references when files changed.
