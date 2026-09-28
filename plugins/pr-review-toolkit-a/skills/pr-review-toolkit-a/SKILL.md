---
name: pr-review-toolkit-a
description: Comprehensive PR review using specialized agents. Use when reviewing a pull request or a set of changes with the review toolkit. Replaces the pr-review-toolkit plugin.
---

# Comprehensive PR Review (Toolkit A)

Run a pull request review using multiple specialized agents, each covering a
different aspect of code quality.

## Agents

All agents are prefixed `pra-`. Installed as a plugin, their agent type is
namespaced, e.g. `pr-review-toolkit-a:pra-code-reviewer`:

- `pra-code-reviewer` — general quality and project-guideline adherence
- `pra-pr-test-analyzer` — test coverage quality and completeness
- `pra-comment-analyzer` — comment accuracy and maintainability
- `pra-silent-failure-hunter` — silent failures and error handling
- `pra-type-design-analyzer` — type encapsulation and invariants
- `pra-code-simplifier` — simplification and polish

## Never steer an agent

What you pass is scope, never attention.

Naming *which* files, diff, branch or PR to review is scope. It is required —
the agent cannot work without it. Telling an agent what to look for *inside*
that scope is steering: "pay close attention to X", "check whether Y is safe",
"focus on the Z branch", naming a function or line you suspect, describing the
change's behaviour in your own words, or passing along a finding you or another
agent already made.

Steering poisons the result. The agent stops looking and starts confirming, and
you lose the independent read that was the only reason to launch it. A steered
run is void: kill it with TaskStop and relaunch clean. Do not try to discount a
steered report, and do not try to inoculate the agent against a hint you are
about to give it — there is no wording that makes steering safe.

**Every agent gets this input set and nothing else:**

- How to obtain the diff, and how to read files at that revision
- The PR description
- The repo's own guidance: AGENTS.md / CLAUDE.md, CONTRIBUTING.md, and any
  style guide it ships
- Its own agent instructions, which already ship in the agent definition — do
  not restate or summarise them in the prompt
- Constraints that *remove* work from the agent's plate, e.g. "do not judge the
  translated text". A constraint subtracts. It never points.
- Always this constraint, verbatim: "No filesystem-wide searches (`find /`,
  recursive scans outside the worktree, background shells). Read upstream
  sources — whatever the repo depends on, e.g. Home Assistant core — with
  `gh api` / `gh search code`."

Read the diff yourself in parallel if you want, but keep every conclusion of
yours out of the agent prompts. Cross-check their reports against your own read
*after* they land, never before.

## Never run tests locally

Neither you nor any agent runs the test suite, a build, or a linter locally. CI
runs all of them on every push and its result is authoritative. Read status with
`gh pr checks <number> --repo <owner>/<repo>`.

## Workflow

1. **Determine scope**
   - Identify the changed files (`git diff --name-only`, or the PR's file list)
   - Check whether a PR already exists: `gh pr view`
   - Parse arguments for specific review aspects; default is all applicable

2. **Pick the applicable agents**
   - Always: `pra-code-reviewer`
   - Test files changed: `pra-pr-test-analyzer`
   - Comments or docs touched: `pra-comment-analyzer`
   - Error handling touched: `pra-silent-failure-hunter`
   - Types added or modified: `pra-type-design-analyzer`

   `pra-code-simplifier` edits files. Run it only on our own in-progress work,
   after review passes. Never on a contributor's PR, where the only deliverable
   is a review.

3. **Launch them in one message** so they run concurrently, each with the input
   set above and nothing else.

4. **Verify before reporting.** Agents are fallible. Confirm each finding
   against the actual source before repeating it. An agent's own
   recommendation to skip something is input, not a verdict.

5. **Report** every surviving finding with file:line, what breaks, and the
   concrete failure scenario.
