---
name: quick-catch-up
description: "Get back into flow on an old thread, branch, or PR/MR with minimal cognitive load: drop and clean up obsolete work, or refresh it and give a 15-second ELI5 summary. Trigger when the user says 'catch up' or 'catch me up'."
license: "MIT. Adapted from t3dotgg/tstack (Copyright (c) 2026 Theo Browne); see the repository LICENSE."
---

Adapted from the `catch-up` skill of [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/1a1d7b076a633d31a33b2f3b984b7f9a9351246d/skills/catch-up/SKILL.md) (MIT, Copyright (c) 2026 Theo Browne).

Get the user back into flow on an old thread or branch in seconds, or clear it out cleanly if the work is no longer needed.

## Authorization

An explicit "catch up" request authorizes:

- Closing this thread's **own** obsolete PRs/MRs and issues (never close a teammate's PR/MR).
- Posting a brief handoff comment on a teammate's open PR/MR when closing ours in favor of theirs.
- Rebasing this branch with `--force-with-lease` against the recorded pre-rebase head SHA.
- Cleaning up task-started processes and temp resources by recorded handle, and settling the thread on **DROP** (when in T3 Code).

Never merge. Check every posted comment for secrets or private details before sending.

## 1. Check if the work is still needed

Fetch the latest target default branch and verify against the live forge (GitHub via `gh`, GitLab via `glab`):

- Was our PR/MR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or obsoleted by newer architecture)?
- Is a teammate already further along (merged fix or further-along open PR/MR)?
- Is it still significant enough to deserve the user's attention?

Choose **DROP** only when the evidence is clear. Choose **CONTINUE** when the work is still needed or when dropping is a borderline call.

## 2A. DROP — close, notify, clean up, settle

1. **Close:** Close this thread's open PR/MR(s) and obsolete issues we opened, with a one-line reason. If closing in favor of a teammate's *open* PR/MR, leave the shared bug/feature issue open for their PR/MR to close.
2. **Notify:** If closed in favor of a teammate's open PR/MR, comment on theirs saying ours (link it) was closed in favor of theirs and asking them to let the user know if theirs won't merge.
3. **Clean up:** Stop task-started processes and resources (dev servers, watchers, tunnels, preview processes, temp databases/branches/worktrees) strictly by **recorded handle** (task ID, PID after checking its command line, DB/branch/worktree name) — never by port, process name, or pattern. Leave shared data, unhandled items, and user-owned dirty worktree files untouched and note them. In T3 Code, call `unwatch_pull_request` if watching.
4. **Settle:** If every close and comment succeeded, call `t3_thread_organize` with `settle` as your last tool call when in T3 Code, then post a brief receipt. On any failure, report the blocker and leave the thread unsettled.

## 2B. CONTINUE — refresh and ELI5

1. **Refresh:**
   - For an open PR/MR, run `pr-refresh` (check base changes for conceptual conflicts first; stop before pushing if **REWORK** is needed, otherwise rebase in a disposable worktree if the active checkout has uncommitted edits, verify with `git range-diff`, run focused checks, and push with `--force-with-lease`).
   - With no PR/MR yet, rebase a clean local branch onto the latest default branch and leave dirty edits untouched.
2. **ELI5:** Leave the thread unsettled and summarize in plain English so the user can scan it in 15 seconds (no commit logs or diff play-by-play):
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR/MR or issue link, what's built, refresh/rework status, and live CI/review state.
   - **What's left:** 1–3 bullets on actual blockers or remaining work.
   - **Next step:** one concrete action or single decision, recommendation first.
