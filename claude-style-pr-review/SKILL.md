---
name: claude-style-pr-review
description: Workflow-compatible rewrite of Claude PR review toolkit behavior for Codex. Use when reviewing pull requests, branches, commits, diffs, or review comments and when Codex should combine GitHub context, CodeRabbit review, security scanning, test analysis, and actionable findings.
---

# Claude-Style PR Review

Use this skill to review changes with a Claude-like PR toolkit flow while using Codex-native tools.

## Tool Routing

- Use the official GitHub plugin or `gh` skill for PR metadata, files, comments, unresolved threads, CI status, and logs.
- Use `coderabbit:code-review` when the user wants AI review feedback or a second pass.
- Use `codex-security:security-diff-scan` when the change touches auth, access control, secrets, deserialization, command execution, file handling, network calls, SQL, templates, dependencies, CI, or deployment.
- Use local `git diff`, tests, and source reads for ground truth.

## Review Workflow

1. **Scope**
   - Identify base/head, changed files, test status, and user intent.
   - If scope is ambiguous, ask one MCQ-style question:
     - "Review all changes (recommended)"
     - "Review only security-sensitive changes"
     - "Review only comments/CI failures"

2. **Read**
   - Inspect the diff before judging.
   - Read surrounding source for each risky hunk.
   - Check tests affected by the changed behavior.

3. **Analyze**
   - Prioritize correctness, regressions, security, data loss, race conditions, broken contracts, and missing tests.
   - Avoid style-only findings unless they hide a real maintainability or behavior risk.
   - Calibrate severity by exploitability, user impact, and likelihood.

4. **Verify**
   - Run focused tests or static checks when available.
   - If CI failed, inspect failing logs before proposing fixes.
   - If verification cannot run, say exactly why.

5. **Report**
   - Findings first, ordered by severity.
   - Include file and line references.
   - Explain the impact and a concrete fix direction.
   - If no findings, say so and mention residual test gaps.

## Comment Handling

When addressing review comments:

- Use GitHub thread context when available.
- Separate actionable comments from questions, duplicates, and stale comments.
- Implement only technically valid changes.
- If feedback is questionable, explain the risk and ask before changing behavior.

## Output Format

Use this structure:

1. Findings
2. Open questions
3. Verification
4. Short summary

Do not bury findings under a broad summary.
