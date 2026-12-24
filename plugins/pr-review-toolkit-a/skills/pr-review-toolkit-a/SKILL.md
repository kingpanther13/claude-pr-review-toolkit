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
- `pra-guidelines-compliance` — one run checks the PR and the draft review
  against every rule the repo under review ships, and produces the final
  review (step 5)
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
- For projects that run on a platform's firmware, also this constraint,
  verbatim: "Review the platform's firmware code directly, along with any
  platform code and docs vendored in the repo. Confirm the firmware you use
  is the newest version available and at least the minimum version the
  project supports; never use older firmware. Never mention firmware, its
  source or decompilation in review text — state behaviour only."

Read the diff yourself in parallel if you want, but keep every conclusion of
yours out of the agent prompts. Cross-check their reports against your own read
*after* they land, never before.

## Never re-run CI's checks locally

Neither you nor any agent re-runs the test suite, a build, or a linter locally
to confirm what CI already reports. CI runs all of them on every push and its
result is authoritative. Read status with
`gh pr checks <number> --repo <owner>/<repo>`.

This does not cover step 6: verifying a test finding means running the tests
it names, in the test harness, to show the gap or the wrong result.

## Workflow

1. **Determine scope**
   - Identify the changed files (`git diff --name-only`, or the PR's file list)
   - Check whether a PR already exists: `gh pr view`
   - Parse arguments for specific review aspects; default is all applicable
   - The user may narrow the scope to the diff between two commits
     (`git diff <base>..<head>`) instead of the whole PR. Then that diff is the
     scope for every agent and every later step.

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

4. **Draft the review from every finding, as reported.** Once every step-3
   agent has reported, put all of their findings into one draft review, each
   with its file:line, what breaks, and the concrete failure scenario. Do
   not verify, filter, drop, merge away or re-rank anything yet: a finding
   an agent called out of scope, minor or optional goes in like any other.
   Never sort findings into blocking vs non-blocking, "optional", "smaller
   items", "nothing blocks" or similar buckets; scope is the user's call,
   and many repos' own rules ban that framing outright.

5. **Compliance check, which produces the final review.** Launch one
   `pra-guidelines-compliance` agent with the standard input set plus the
   draft review written to a file. In a single run it checks the PR and the
   draft against the repo's rules, removes the findings those rules
   contradict (a demand to support versions the repo does not support, for
   example), adds the PR violations the draft missed, and returns the final
   review. It is the only step that drops a finding before verification,
   and it drops only on a cited rule. Its job is to say whether a finding
   is within what the repo's docs ask for, not whether the defect is real.

   The compliance run can take a long time. While it runs, start
   live-verifying the draft's findings (step 6) so the wait is not idle,
   but change no code. Stop the moment it reports, and continue from its
   final review.

6. **Live-verify everything in the final review, in one pass.** Agents are
   fallible, the compliance agent included, and its own findings are
   verified like any other. Do this yourself.

   Live-verify means reproducing the finding against a live environment
   with the PR's code installed (the dev environment, a test hub), by
   doing what a user or agent would do through the product:
   - A behaviour claim: make the call and read what comes back.
   - A comment, docstring, doc or tool-text claim: run the behaviour the
     text describes and compare. These can ALWAYS be live-verified and MUST
     be: what a comment or doc says, or what it leaves out, is behaviour you
     can run (the call, the import, the restart, the test with the stated
     dependency removed). Never dismiss one as "hypothetical", "wording
     only" or "verified by reading", and never count one among the findings
     that cannot be run.
   - A test claim (a gap, a vacuous or wrong test): run the tests. Put the
     defect back in the production code and show the existing tests still
     pass, or show the wrong behaviour in a run.

   Reading the code is not verification. It tells you where to look and
   what call to make. It stands alone only for the few findings that
   cannot be run at all (a licence or repo-rule question about a file's
   contents, for example; never a comment, docstring or doc claim), and
   the report names each of those and says why it could not be run. Expect that to be about one finding in twenty.
   Writing a verdict from the finding's text or from the source, or
   telling a fixer to "confirm it first", is not verification. An agent's
   own recommendation to skip something is input, not a verdict.

   A finding that cannot be reproduced live may not be a real defect. Treat
   it with suspicion, and dismiss it when the attempts below fail.

   A finding is invalid, and is dismissed with what was tried, when:
   - it cannot be reproduced in normal use, even if the code suggests a
     path to it. The burden is to show the edge case can be reached at
     all; try every route a real user or install could take before
     calling it unreachable;
   - reproducing it shows the product does not do what the finding said;
   - it is wrong or without substance.

   "May not be reachable" is not a disposition: unreachability is proved by
   trying every route a real user or install could take, and the report
   says what was tried. A finding proved unreachable is dismissed, except
   when its fix is a small guard that breaks no other behaviour; then the
   guard is made anyway.

   This holds whoever raised the finding; the compliance agent only
   removes what the repo's rules contradict. Fixing a bug that does not
   exist tends to create real ones, so an unreproduced finding gets no
   code change beyond such a guard.

7. **Act on what was verified.** On our own work, fix every finding that
   survived verification, and start no fix, yours or a delegated one,
   before step 6 is finished. On a contributor's PR, report the verified
   review. A finding that failed verification is dropped with the evidence
   that refutes it.

   A finding the compliance agent removed is normally dropped. The
   exception: it was verified as a real defect, fixing it breaks none of
   the repo's rules, and the fix is small. Then the fix is kept.
