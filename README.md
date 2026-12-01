# Codex Skills: Claude-Style Workflows for OpenAI Codex

> Five personal Codex skills that give the Codex CLI the same workflow shape as a tuned Claude Code setup (feature dev, PR review, browser testing, data engineering) plus an orchestrator that routes each task to official plugins first.

![Codex](https://img.shields.io/badge/OpenAI-Codex%20CLI-412991?logo=openai)
![Skills](https://img.shields.io/badge/skills-5-blue)
![Format](https://img.shields.io/badge/format-SKILL.md%20%2B%20openai.yaml-informational)
![Validated](https://img.shields.io/badge/quick__validate-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)
![Built with Codex](https://img.shields.io/badge/Built%20with-Codex-412991?logo=openai)

<!-- showcase:banner:start -->
> 🧭 Part of **Abdul Raqeeb Khatri's portfolio**: [📂 Hub](https://github.com/Ark310/portfolio) · [🌐 Site](https://portfolio.khatris.ca) · [💼 Experience](https://github.com/Ark310/experience)
<!-- showcase:banner:end -->

## Overview

I use Claude Code and OpenAI Codex side by side. Claude Code had a mature setup: plugins such as feature-dev, pr-review-toolkit, playwright and data-engineering, plus habits like brainstorm-then-plan, parallel agents and verify-before-done. Codex had none of that. The goal was for Codex to work *like* that setup, using **official OpenAI-curated plugins only** and no copied third-party plugin code.

So these are **workflow-compatible rewrites**, not ports. Each skill describes the *process* (when to explore, when to ask, when to fan out to agents, how to report) and delegates the actual capability to official Codex plugins (`superpowers`, `github`, `coderabbit`, `codex-security`, `build-web-data-visualization`) or to repo-native tooling.

<!-- showcase:why-impact:start -->
## 💡 Why I Built It

Claude Code had a mature workflow setup and Codex had none. The goal was for Codex to work the same way using only official OpenAI-curated plugins, with no copied third-party code.

## 📈 Impact

- Gives Codex the same brainstorm → plan → verify workflow shape, so switching between the two agents doesn't change how work gets done.
- Workflow-compatible rewrites that delegate capability to official plugins instead of porting code.
- 5 of 5 skills pass the official validator.

`5/5 skills validated` · `~25 minutes to build`
<!-- showcase:why-impact:end -->

## Skills

| Skill | Use it for | Routes to |
|-------|-----------|-----------|
| **`codex-setup-orchestrator`** | Top-level router: which plugin, skill or agent strategy fits the task | all of the below |
| **`claude-style-feature-dev`** | Build, modify or plan a feature: Explore → Frame → Plan → Implement → Review | `superpowers` (brainstorming, writing-plans, TDD, worktrees, verification), CodeRabbit |
| **`claude-style-pr-review`** | Review PRs, branches, diffs or review comments; findings-first output | `github` / `gh`, `coderabbit:code-review`, `codex-security:security-diff-scan` |
| **`claude-style-browser-testing`** | UI checks, screenshots, responsive and accessibility passes, Playwright tests | repo-native Playwright / Cypress / Storybook, data-viz skills |
| **`claude-style-data-engineering`** | Airflow / Astro, dbt, warehouse SQL, lineage, freshness, pipeline debugging | read-only discovery first, then ask before any write, backfill or deploy |

Shared conventions across all five:

- **MCQ-style clarification**: one decision per question, 2 to 3 options, recommended option first, one-line impact each.
- **Multi-agent policy**: sub-agents only for independent, bounded sidecar work with non-overlapping write scopes. The critical path stays local.
- **Safety defaults**: never print tokens, OAuth caches or transcripts; ask before installing packages, enabling connectors or touching production.
- **Completion standard**: run verification, say exactly what changed and what couldn't be verified.

## Layout

```
<skill-name>/
├── SKILL.md              # YAML front-matter (name, description) + the workflow
└── agents/openai.yaml    # Codex UI metadata: display_name, short_description, default_prompt
```

## Getting Started

```powershell
git clone https://github.com/Ark310/codex-skills.git
# copy (or symlink) the skill folders into your Codex skills directory
Copy-Item -Recurse .\codex-skills\claude-style-*, .\codex-skills\codex-setup-orchestrator "$env:USERPROFILE\.codex\skills\"
```

```bash
cp -r codex-skills/claude-style-* codex-skills/codex-setup-orchestrator ~/.codex/skills/
```

Restart Codex, then invoke a skill explicitly (`Use $claude-style-feature-dev to plan, implement, review, and verify this feature.`) or let the description match it automatically. The official plugins they route to are installed separately from the Codex plugin catalogue.

Validate with the official skill-creator checker (needs PyYAML):

```bash
python ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py claude-style-feature-dev
```

## Project Journey

- **2026-06-11**: one Codex session in a "Codex Setup" workspace. The brief was to *"thoroughly analyse all the Claude files on this machine to understand the plugins and setup … the same setup I want Codex to have … official plugins only … work similar to Claude, actually even better"*.
- Codex spawned **2 read-only inventory sub-agents** in parallel: one mapped the installed official Codex plugins and skills, the other mapped the Claude setup (CLAUDE.md files, settings, commands, agents, hooks, MCP configs). Both were told not to read or report secrets.
- Two MCQ decisions followed: option **B** (a personal compatibility layer of skills on top of the official plugins), then "workflow-compatible rewrites" rather than copied plugin text.
- The drafts were written to `skill-drafts/`, installed into `~/.codex/skills`, and given `agents/openai.yaml` metadata. The official validator first could not run because PyYAML was missing. After one more prompt ("install what you need"), all five passed `quick_validate.py`.
- The drafts and the installed copies were compared for this release and are byte-identical. History was reconstructed from file modification times (10:49 for the SKILL.md files, 10:50 for the metadata).

## 🤖 Built with AI

- Generated by **OpenAI Codex** in **3 sessions** (1 main plus 2 parallel read-only sub-agents), **6 user prompts**, about 25 minutes on 2026-06-11. Reviewed and packaged for this portfolio with **Claude Code**.
- **6** content commits plus the portfolio-layer commit, all with a `Co-Authored-By: Claude` trailer.
- **5 / 5** skills pass the official `quick_validate.py` (re-run for this release).

## License

MIT, see [LICENSE](LICENSE). Plugin and skill names referenced here (superpowers, CodeRabbit, Codex Security and others) belong to their respective owners. None of their code is included.

<!-- showcase:footer:start -->
---

<p align="center"><a href="https://github.com/Ark310/portfolio">← Back to the portfolio hub</a> · <a href="https://portfolio.khatris.ca">Interactive site</a> · <a href="https://github.com/Ark310/experience">Experience</a></p>

**Related projects:** [Knowledge Base Assistant](https://github.com/Ark310/knowledge-base-assistant) · [BLNS: Sanctions Screening R&D](https://github.com/Ark310/blns-sanctions-screening-rag) · [Local LLM Setup](https://github.com/Ark310/local-llm-setup)
<!-- showcase:footer:end -->

## Author

**Abdul Raqeeb Khatri** ([@Ark310](https://github.com/Ark310))
