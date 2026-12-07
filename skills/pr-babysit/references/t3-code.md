# Variant: t3-code

Watcher: T3 Code's built-in `watch_pull_request` and `unwatch_pull_request` tools. No cron job or polling script is needed; T3 Code wakes this thread when the PR/MR changes.

## Watch rules

1. Handle existing checks, conflicts, and review threads first, then call `watch_pull_request` and end your turn. Never run a shell loop, `sleep`, or another watcher alongside it.
2. **Only the thread that owns the PR/MR watches it.** Delegated children (reviewers, subagents, `delegate_task` runs) never call `watch_pull_request`. Never watch PRs/MRs you are not actively working on.
3. **A wake is news, not a merge decision.** On every wake, re-check the live head, mergeability, required checks, and unresolved threads yourself.
4. **`watch_pull_request` wakes on conflicts, not on `BEHIND` or base-freshness.** Before declaring the PR/MR ready, fetch the target base and check `BEHIND` / `need_rebase` and the freshness overlap yourself (Cycle steps 4–5).
5. **Unwatch before handoff.** A watched thread stays in Working and out of the user's inbox. Call `unwatch_pull_request` before stopping as ready, escalating a blocker, or asking the user a question. Merge or close ends the watch on its own.
6. When a wake needs no action, keep watching and end your turn silently rather than posting filler status updates.

## Rate-limit recovery (GitHub)

If watching stops with `"could not read it"`, check `gh api rate_limit --jq .resources.graphql`. When `remaining` is near 0, wait for `reset` instead of re-watching in a tight loop, and use REST (`gh api repos/<owner>/<repo>/pulls/<n>`, `.../commits/<sha>/check-runs`) for one-off reads.
