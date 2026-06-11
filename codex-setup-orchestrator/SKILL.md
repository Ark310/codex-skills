---
name: codex-setup-orchestrator
description: Codex workflow router for this machine's Claude-compatible setup. Use when choosing between official Codex plugins, personal compatibility skills, connectors, parallel agents, planning, TDD, review, security scans, browser checks, or MCQ-style clarification for complex work.
---

# Codex Setup Orchestrator

Use this skill as the top-level routing layer for this machine's Codex setup.

## Priorities

1. Obey the user's request and newest instruction.
2. Prefer official OpenAI-curated Codex plugins when they cover the task.
3. Use personal compatibility skills only as workflow guidance, not as a replacement for official tools.
4. Use MCQ-style questions when clarification is needed.
5. Use parallel agents for independent sidecar work when the user asks for multi-agent or parallel-agent handling.

## Official Plugin Routing

- Planning, debugging, TDD, verification, worktrees, branch finishing: `superpowers`.
- GitHub issues, PRs, CI, comments, releases, publishing: `github`.
- AI review of code changes: `coderabbit`.
- Security scans, validation, threat modeling, attack paths, fixes: `codex-security`.
- Data visualization, dashboards, charts, maps, Gantt, UML, scrollytelling: `build-web-data-visualization`.

## Personal Compatibility Routing

- Feature build or behavior change: `claude-style-feature-dev`.
- PR review or review-comment handling: `claude-style-pr-review`.
- Browser, screenshot, responsive, or Playwright-style checks: `claude-style-browser-testing`.
- Airflow, dbt, warehouse, SQL, lineage, freshness, pipeline debugging: `claude-style-data-engineering`.
- Background coding delegation through external CLIs: `coding-agent`, only when its notification and runtime requirements are satisfied.

## Multi-Agent Policy

Use subagents when:

- the user explicitly asks for multi-agent, parallel-agent, or delegation;
- the work decomposes into independent subtasks;
- each subtask has a clear scope and output;
- agents will not edit the same files unless one is read-only.

Keep the immediate critical-path task local. Do not wait on subagents unless their result blocks the next step.

## Clarification Style

When a decision is required, ask one MCQ-style question:

- Put the recommended option first.
- Offer 2-3 mutually exclusive options.
- Include the impact of each option in one sentence.
- Do not ask several questions at once.

Example:

**Scope?**

1. **Official plugins plus personal workflow skills (recommended)** - Best Claude-like behavior without copying third-party plugin code.
2. **Official plugins only** - Strictest trust boundary, fewer Claude-like workflows.
3. **Personal skills plus connector installs** - More capability, but more setup and approvals.

## Safety Defaults

- Do not copy secrets from Claude or Codex config.
- Do not print tokens, OAuth caches, credentials, session transcripts, or history logs.
- Ask before installing packages, enabling connectors, running production commands, or writing outside the workspace.
- Rotate any plaintext token discovered in config rather than reusing it.

## Completion Standard

Before final response:

- Run the relevant verification commands when possible.
- State exactly what changed.
- State what could not be verified.
- Keep the answer concise and actionable.
