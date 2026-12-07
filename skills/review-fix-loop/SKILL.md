---
name: "review-fix-loop"
description: "Implementer-driven review loop: after committing, spawn an independent reviewer on a different model, fix or dispute its findings, repeat until MERGE CLEAN (max 5 rounds). Use when you implemented a large change and were told to run the review loop yourself."
---

# Review-fix loop

The implementer drives the loop; the review stays independent. PR means a GitHub pull request or a GitLab merge request.

## Rules

- **Independence**: the reviewer runs in a separate session **and** on a model family different from yours. Never review your own work.
- **Verdict log**: one place holds every verdict and dispute. A branch with an open PR uses the PR comments. Otherwise use `$(git rev-parse --git-common-dir)/review-fix-loop/<branch>.md`, one appended section per round. Fix it in round 1 and name it in every reviewer brief.
- **Head**: the PR head SHA (Forge table), or `git rev-parse <branch>` without a PR. A verdict counts only if its first line names the current head.
- **Hard cap: 5 rounds.** Round N = verdicts in the log (first line starts `**Review verdict:`) plus one, so a restarted implementer resumes the count.
- **Quota**: reviewer probe or round hits a usage limit → stop and report `BLOCKED (reviewer quota, reset <time|unknown>)`. The review is never waited out, skipped or done by you; the next run picks it up as a re-review.
- **Never merge.** MERGE CLEAN ends the loop.

## The loop

1. **Commit**: logical imperative commits; the project's lint, build and test commands green. With a PR: push to its source branch and check that the PR head equals your commit.
2. **Spawn the reviewer** with the template below and a 60-minute budget. Remote fleet → the `dispatch` skill, `kind: review`. Otherwise your harness's subagent or headless CLI, on an explicit model that differs from yours; when the harness reports the resolved model, confirm it, since a silent fallback can land on your own family.
3. **Wait** for the reviewer's final `DONE:` line. No `DONE:` within the budget, or the session died → kill it, retry the round once; second failure → report `BLOCKED (reviewer hung)`.
4. **Read the verdict** from the verdict log, never from the reviewer's output. Head in its first line ≠ current head → void, rerun the round.
5. **NEEDS CHANGES** → triage every item, like the `pr-comments` skill:
   - valid → fix exactly that item and prove the fix (repro, throwaway test, or runtime check); commit a permanent test only if it clears the repo's testing bar and delete throwaway repro tests after verifying;
   - out of scope or bare test ask below the repo's testing bar → decline in the verdict log in one line citing the boundary or testing bar (never add tests solely to satisfy a nit);
   - wrong → reply in the verdict log with file:line evidence instead of fixing.
   Gates green, commit (and push), confirm the new head, go to step 2 with N+1. The next brief lists your disputes.
6. **MERGE CLEAN** → stop and report.

## Reviewer template

Fill every placeholder; leave none.

```
Review <PR URL|clone path>: <BRANCH> into <TARGET>, head <SHA>. Round <N>/5.
Follow the agent-review skill. Fetch, review the full diff <TARGET>...<BRANCH>
as a hostile senior engineer: correctness, security, authz, injection,
data exposure, test coverage. Flag low-value or redundant tests the intent
does not need; ask for a permanent test only when naming the realistic future
regression and why existing checks miss it. Run the project's lint, build and
test commands yourself.
Disputes from the implementer on earlier rounds (accept each or re-raise it with evidence):
<DISPUTES|none>
Any Critical finding → always NEEDS CHANGES; otherwise MERGE CLEAN.
Write exactly one verdict to <VERDICT LOG: PR comment | file path>. First line:
**Review verdict: <MERGE CLEAN|NEEDS CHANGES>** — head `<SHA>` — round <N>/5
Then numbered findings with file:line and severity. Last line: _<model>, <harness>_
(use the human-readable model name reported by the harness; never substitute another).
Never commit, push, approve or merge. Final line of your output starts with DONE:
and names where the verdict landed (comment URL or file path).
```

## Forge

Run inside the clone; `dispatch`, `dispatch-status` and `burn-window` use the same lookups.

| Need | GitHub | GitLab |
|---|---|---|
| PR head SHA | `gh pr view <n> --json headRefOid` | `glab api projects/:fullpath/merge_requests/<iid>`, field `.sha` |
| PR state, source repo and branch | `gh pr view <n> --json state,headRepository,headRepositoryOwner,headRefName` | same call: `.state`, `.source_project_id`, `.source_branch` |
| Comments | `gh pr view <n> --json comments` | `glab api 'projects/:fullpath/merge_requests/<iid>/notes?sort=desc&order_by=created_at'` |
| Post a comment | `gh pr comment <n> --body-file <file>` | `glab api -X POST projects/:fullpath/merge_requests/<iid>/notes -F body=@<file>` |
| Delete a branch | `gh api -X DELETE repos/{owner}/{repo}/git/refs/heads/<branch>` | `glab api -X DELETE projects/:fullpath/repository/branches/<branch>` (URL-encode `/`) |

## Report

Rounds run, each round's verdict location, final head SHA, disputed items and their outcome, and the `BLOCKED` reason if any.

## Failure modes

| Incident | Rule |
|---|---|
| "Verdict landed" claimed, nothing written | step 4 reads the verdict log |
| Review of a stale head | head SHA in the verdict's first line |
| Wrong finding "fixed" or looped to the cap | disputes with evidence |
| Reviewer skipped under quota pressure | quota rule: BLOCKED, never skipped |
| Endless fix rounds | 5-round cap counted from the verdict log |
