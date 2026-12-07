---
name: pr-full-stop
description: "Complete a change end-to-end autonomously — implement, prove, review, ship, and babysit until the merge gate passes — then stop with the PR/MR open and unmerged. Trigger when the user says 'full stop', even as a closing 'Full stop.'."
license: "MIT. Adapted from t3dotgg/tstack (Copyright (c) 2026 Theo Browne); see the repository LICENSE."
---

Adapted from the `full-stop` and `full-send` skills of [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/1a1d7b076a633d31a33b2f3b984b7f9a9351246d/skills/full-stop/SKILL.md) (MIT, Copyright (c) 2026 Theo Browne).

Own the work from its current state to a verified, review-clean, CI-green PR/MR ready for the user to merge — and **never merge it**. Do not assume this autonomy unless the user explicitly requested "full stop".

## Permissions and boundaries

An explicit "full stop" request authorizes:

- Committing, pushing, rebasing, fixing conflicts, and pushing this task's own branch with `--force-with-lease`.
- Running the direct test methods that Proof needs (running the app or dev server, browser automation, simulators/devices, screenshots, visual checks) without asking first, even if a project file normally leaves those checks to the user. Repo rules on *how* to test and the keep bar for permanent CI tests still apply, and this never bypasses harness/system approval prompts or authorizes destructive/production actions.

**No merging (hard rule):**

- Never merge, enable auto-merge, enter a merge queue, push to the default branch, bypass branch protection (`--admin`, etc.), or delegate any of those actions.
- Before starting work — and again before each push — check if the PR/MR already has auto-merge enabled or is queued, and disable it:
  - GitHub: `gh pr merge <n> --disable-auto` (or remove from merge queue)
  - GitLab: `glab api -X PUT projects/:fullpath/merge_requests/<iid> -F merge_when_pipeline_succeeds=false` (and cancel auto-merge if active)
  Report any auto-merge change; if you cannot prevent automatic merging, stop and report the blocker first.

## Workflow

Stay active through every step; do not end your turn while checks or reviews are still pending unless waiting via the harness's watcher.

1. **Finish the change.** Implement the smallest change that meets the goal (`agent-implement`). Fix the case that happened, not every hypothetical. If you are on the default branch, create a branch first.
2. **Prove every change.** Observe direct evidence in this session (`pr-ship` Prove): before/after repro for bug fixes, real app/runtime check for UI/UX, CI checks green. Ephemeral proof (e.g. a throwaway repro test deleted before commit) is valid when no permanent test clears the repo's testing bar.
3. **Independent review.** Run `review-fix-loop` until `MERGE CLEAN` (or stop on a blocker/stuck dispute).
4. **Ship or update the PR/MR.** Rebase onto the latest default branch, confirm auto-merge is off, and publish with `pr-ship` (include a brief Verification note; `Tests kept: none` is fine when no permanent test cleared the bar).
5. **Babysit to the gate.** Watch CI and review threads with `pr-babysit` (in T3 Code, use `references/t3-code.md` with `watch_pull_request`). Fix real findings and CI failures, proving each fix before pushing; decline out-of-scope asks with a written reason.
6. **Stop at the merge gate.** Never merge.

## Merge gate (readiness check)

Fetch the target branch and inspect the live PR/MR on the final head SHA. Confirm all of the following:

- Proof and review cover the **final** diff (re-verify after behaviour changes or meaningful conflict resolutions).
- Required CI checks are green on the current head.
- Review threads are fixed or declined with a written reason; no human review requests changes.
- Branch is up to date with the target base (`not BEHIND`, `not DIRTY`, no post-green base commits touching this PR's files) and the forge reports it mergeable.
- PR/MR is open, not a draft, and auto-merge / merge queue is disabled. (If someone else already merged it, report that instead.)

Classify the handoff:

- **Ready to merge:** the merge gate passes. Leave the PR/MR open and unmerged.
- **Waiting for required approval:** only human approval remains. Confirm that is the sole blocker.
- **Blocked:** explain what prevents readiness, what you tried, and what decision or action is needed.

## Asking the user

If you cannot continue alone (cannot prove a change, unfixable gate failure, destructive/out-of-grant action, ambiguous goal, or superseded by another PR/MR):

- In T3 Code, call `unwatch_pull_request` first.
- Use the harness's question tool (`ask_question`, `AskUserQuestion`, etc.) with the PR/MR link, the blocker, and options with your recommendation first. If no question tool exists, leave the PR/MR open and unmerged and start your final reply with the question.
- Make sensible defaults for routine engineering calls and list them in the report.

## Handoff report

In T3 Code, call `unwatch_pull_request` before ending your turn. Report:

- PR/MR link and final head SHA;
- verdict (**Ready to merge** / **Waiting for required approval** / **Blocked**) and explicit confirmation that the PR/MR is **open and unmerged**;
- proof for each change (and `Tests kept: none` if applicable);
- review outcome, declined follow-ups, and any decisions made for the user;
- remaining risks or unverified items.
