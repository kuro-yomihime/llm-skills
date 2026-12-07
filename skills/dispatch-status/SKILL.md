---
name: "dispatch-status"
description: "Report fleet status and reap stale threads on a dispatch host: classify every tmux session and dispatch record, reap verified threads, check memory against the concurrency cap, clear /tmp debris. Use when the operator asks what is running or for fleet status, when sessions accumulate or memory runs tight, or after heavy dispatch rounds."
---

# Dispatch status

Reads and tidies what `dispatch` launched. One inventory, two modes:

- **Report**: `<OPERATOR>` asks what is running. Steps 1–3, then 6. Read-only: no kills, no deletions, no probes.
- **Reap**: sessions accumulate, memory runs tight, or a heavy round just ended. Steps 1–6.

Fleet values (`<HOST>`, `<OPERATOR>`, `<RECORDS>`, `<RUN_LOGS>`, `<MENU>`, concurrency cap): the `fleet` skill's profile for the host. Delivery verification (Step 6), scrub and reap (Step 8) belong to `dispatch`; this skill decides which threads to hand to them and reports the ledger.

**SHA and API state are facts; agent reports are hypotheses.** A `DONE:` line or a bare shell prompt is a claim until `dispatch` Step 6 confirms it.

## Step 1: Inventory

On `<HOST>`, collect three lists:

1. Sessions: `tmux ls -F '#{session_name} #{session_created} #{session_attached}'`.
2. Open records: every `<RECORDS>/*.json` not marked `scrubbed` or `reaped`.
3. Live harness processes per session: inspect the pane's process tree (`pstree -ap <pane_pid>`, pane PID from `tmux list-panes -t <session> -F '#{pane_pid}'`). A finished session sitting at `exec bash` has no harness child.

Done when every session is matched to a record or marked unmatched, and every open record is matched to a session or marked **orphan** (session gone: finished and never reaped, or lost to a reboot).

## Step 2: Classify

Check top to bottom; the first match wins. Orphans skip straight to `dispatch` Step 6 (it reads remote state, not the log): pass → VERIFIED, fail → FAILED.

| State | Evidence | Reap mode |
|---|---|---|
| **FOREIGN** | no record, or the session is attached (`<OPERATOR>`'s own work) | never touch, even if idle |
| **RUNNING** | harness process alive, age within the record's budget | never touch |
| **STALLED** | harness process alive past the record's budget (hung; the ceiling failed) | report; killing is `dispatch` Step 8 on `<OPERATOR>`'s call |
| **BLOCKED** | log's final line starts with `BLOCKED:` | report the evidence; leave the session for `<OPERATOR>` |
| **VERIFIED** | log's final line starts with `DONE:` **and** `dispatch` Step 6 passes for the record's `kind` | reap (Step 4) |
| **FAILED** | `dispatch` Step 6 fails, or the harness exited without `DONE:`/`BLOCKED:` | report; scrub only per `dispatch` Step 8 on `<OPERATOR>`'s call |

Age is now minus `session_created`. Done when every session and orphan carries exactly one state and its evidence line: the last log line (RUNNING, STALLED, FAILED), the `BLOCKED:` line, or the SHA / verdict comment URL from Step 6 (VERIFIED).

## Step 3: Check memory against the concurrency cap

`free -m`. Live model sessions = RUNNING + STALLED + FOREIGN sessions with a live harness process. Headroom = concurrency cap − live model sessions. Memory tight or headroom 0 → the report says "hold dispatches"; in reap mode, reap VERIFIED threads first (their shells hold memory too).

## Step 4: Reap the verified, one by one (reap mode)

For each VERIFIED session and orphan, follow `dispatch` Step 8 "Finished threads", one `tmux kill-session -t <session>` per call (a single kill with multiple `-t` flags silently no-ops). Done when `tmux ls` shows only RUNNING, STALLED, BLOCKED, FAILED and FOREIGN sessions, and every reaped record reads `reaped`.

## Step 5: Clear transient debris (reap mode)

- Prompt file, log and session dir named in a record only once it reads `reaped` or `scrubbed`; probe session dirs (`/tmp/agent-sess/probe-*`) older than a day; one-off scratch clones in `/tmp`.
- `<RUN_LOGS>` when they accumulate: keep `<MENU>`, triage reports and review verdicts; the raw run-chatter goes.
- Delivered bundles, stale screenshots, superseded working copies.

Keep every report, decision record, dispatch record and live work product. A file you cannot place stays; passes recur.

## Step 6: Report

`<OPERATOR>` wants the ledger, not the process. One header line, one row per thread, then what needs a decision:

```
<HOST>: <live>/<cap> model sessions, <used>/<total> MiB used[, hold dispatches]
| Session | Task | Kind | Model | State | Age / budget | Evidence |
Reaped: <session, …>                (reap mode)
Needs <OPERATOR>: <STALLED, BLOCKED, FAILED threads, one line each with evidence>
```

FOREIGN sessions get one row each with `foreign` as evidence and no further detail. A record marked `model: unverified` shows it in the Model column. Nothing open and nothing reaped → one line: `<HOST>: idle, <used>/<total> MiB used`.

## Failure modes

| Incident | Rule | Check |
|---|---|---|
| Shell sprawl after busy rounds | Step 4 | `tmux ls` |
| OOM killed live work mid-gate | Step 3 headroom | `free -m`, cap |
| `/tmp` filled with dispatch corpses | Step 5 | `reaped`/`scrubbed` records only |
| Foreign session killed | Step 2 FOREIGN first | attached flag, record match |
| Thread reaped on an unverified `DONE:` | Step 2 VERIFIED needs `dispatch` Step 6 | `ls-remote`, PR comments |
| Hung thread reported as running | Step 2 STALLED | age vs record budget |
| Orphans after a reboot never resolved | Step 1 orphan list | open records vs `tmux ls` |
