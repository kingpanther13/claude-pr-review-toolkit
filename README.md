# pr-review-toolkit-a

A Claude Code plugin for multi-agent PR review. Seven specialized review agents
(`pra-*`) plus a `pr-review-toolkit-a` skill that orchestrates them.

What differs from the official `pr-review-toolkit`:

- **No steering.** Agents get scope (diff, PR description, repo guidance) and
  nothing else — no hints about what to look for.
- **No local tests.** Agents read CI status via `gh pr checks` instead of
  running suites, builds or linters.
- **Repo guidance first.** Every agent reads `AGENTS.md` / `CLAUDE.md` /
  `CONTRIBUTING.md` / style guides and reports explicit-rule violations.
- **Compliance pass.** `pra-guidelines-compliance` checks the PR and the draft
  review against the repo's own rules and produces the final review.
- **Live-verify before reporting.** The orchestrator reproduces each finding
  against a live environment before surfacing it, comment and doc claims
  included.

## Install

```
/plugin marketplace add kingpanther13/claude-pr-review-toolkit
/plugin install pr-review-toolkit-a@kingpanther13-tools
```

Then ask Claude to review a PR, or invoke `/pr-review-toolkit-a`.

## License

Apache-2.0. Derived from `pr-review-toolkit` in
[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)
(Apache-2.0); the agent prompts and orchestration have been modified.
