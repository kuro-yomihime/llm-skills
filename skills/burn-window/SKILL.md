---
name: "burn-window"
description: "Run one scheduled quota window for an agent fleet: probe model quotas, reconcile the work menu with the forge, dispatch ready PR work in priority order, close with a silent or one-paragraph report. Use when a scheduled window fires or the operator says to run the burn window."
---

# Burn window

A window is one scheduled run that spends available model quota on queued PR work (GitHub pull requests or GitLab merge requests). This skill owns scheduling, menu state and priority. Launching, probing, collecting and verifying belong to the `dispatch` skill; review rounds and forge lookups to `review-fix-loop`. Fleet values (`<HOST>`, models, `<MENU>`, `<WINDOW_LOCK>`, concurrency cap): the `fleet` skill's profile for the host.

Only `<OPERATOR>` decides strategy; the window executes the menu.

## The menu

`<MENU>` holds one line per item:

```
- [ ] <tier> <ref> <STATE> head=<sha|-> owner=<tmux-session|-> | <ISO time> <outcome>
```

`<tier>` is `fix`, `review` or `issue`; `<ref>` is the forge-native reference (`group/repo!12` for a GitLab MR, `owner/repo#12` for a GitHub PR or any issue). A `## Eligible issues` section lists the issues `<OPERATOR>` has cleared for new work; nothing else is eligible.

```mermaid
stateDiagram-v2
  NEEDS_CHANGES --> FIX_DISPATCHED: window dispatches fix
  FIX_DISPATCHED --> FIXED: collector verifies push (head)
  FIXED --> REVIEW_DISPATCHED: window dispatches review
  REVIEW_DISPATCHED --> MERGE_CLEAN: verdict at head
  REVIEW_DISPATCHED --> NEEDS_CHANGES: verdict at head
  FIX_DISPATCHED --> BLOCKED: BLOCKED/FAILED/STALLED
  REVIEW_DISPATCHED --> BLOCKED: BLOCKED/FAILED/STALLED
  BLOCKED --> NEEDS_CHANGES: blocker cleared
  BLOCKED --> FIXED: blocker cleared
  MERGE_CLEAN --> FIXED: head moved
  MERGE_CLEAN --> DONE: merged or closed
```

The window may make every transition above except `BLOCKED → *` for non-quota blockers, which need `<OPERATOR>`. Step 3 may also overwrite any state with what the forge shows (merged or closed → `DONE`; a verdict at the current head → its state). When an issue thread opens a PR, add a `review` line in state `FIXED` with `owner` = the implementer session (its `review-fix-loop` owns the reviews) and mark the issue line `DONE`.

## Step 1: Take the lock

`exec 9>"<WINDOW_LOCK>"; flock -n 9 || exit 0`. A busy lock means the previous window is still running: exit silently. Hold the lock until Step 5.

## Step 2: Probe

Probe `<IMPLEMENTER_MODEL>` and `<REVIEWER_MODEL>` per the `dispatch` skill (Step 4, probe). Both can wall.

| Implementer | Reviewer | This window |
|---|---|---|
| live | live | dispatch everything ready |
| live | limited | fix and issue work only |
| limited | live | reviews only; treat silent running implementer threads as suspect and verify them (Step 3) before declaring them lost |
| limited | limited | no dispatch; report quota-blocked at close |

Limit without a reset time → record `retry: next window` and continue.

## Step 3: Reconcile the menu with the forge

The forge is the source of truth; fix `<MENU>` before dispatching anything. For each PR line, read the PR head SHA, state and latest verdict comment (first line names the head, per `review-fix-loop`), and check top to bottom:

- Merged or closed → `DONE`.
- `BLOCKED` at the same head: non-quota blocker → skip (needs `<OPERATOR>`); quota blocker whose model is still limited → skip; quota blocker whose model is now live (Step 2) → fall through to the forge state below.
- `owner` set and its harness process is still alive (per `dispatch-status` Step 1) → skip the line this window.
- `owner` set and its harness exited (or session gone) → read its dispatch record, verify delivery per `dispatch` Step 6 for the record's `kind`, clear `owner`. Verification failed or log ended `BLOCKED:` → `BLOCKED` (stop here); otherwise queue the session for reaping (Step 5) and fall through to the forge state below.
- Verdict at the current head → its state (`NEEDS_CHANGES` or `MERGE_CLEAN`), whatever the menu says.
- No verdict at the current head (head moved, or none yet) → `FIXED`.

The menu is never exhausted while any `NEEDS_CHANGES` line stands.

## Step 4: Dispatch in priority order

1. **Fix** — `NEEDS_CHANGES` lines → `<IMPLEMENTER_MODEL>`, brief says to fix the verdict items and run `review-fix-loop` after pushing.
2. **Re-review** — `FIXED` lines → `<REVIEWER_MODEL>` with the `review-fix-loop` reviewer template, one round.
3. **Issue** — only when tiers 1–2 are empty: issues in `## Eligible issues` with no related PR → `<IMPLEMENTER_MODEL>`, new PR, `review-fix-loop` after pushing.

Each dispatch follows the `dispatch` skill, Steps 1–5, including the collector; record `kind: implement` for Fix and Issue lines, `kind: review` for Re-review lines. Set `owner=<session>` and the `*_DISPATCHED` state the moment the session launches. Stop dispatching when live model sessions on `<HOST>` reach the fleet concurrency cap; the rest waits for the next window.

## Step 5: Close

1. Write outcomes and ISO timestamps to `<MENU>`; reap sessions whose delivery Step 3 verified.
2. Report only meaningful change (a verdict, a merge, a new blocker) in one paragraph: `<n> dispatched; <PR: verdict, …>; <blockers>`. No meaningful change → no report.
3. Release the lock.

## Failure modes

| Incident | Rule |
|---|---|
| Hung probes reported as outages | Step 2 bounded probe |
| Menu declared exhausted while NEEDS CHANGES verdicts stood | Step 3 reconcile |
| Two implementers pushing one branch | Step 3 owner check, Step 1 lock |
| Implementer threads assumed quota-proof | Step 2 probes both models |
| Windows wasted on dispatch spam | Step 5 silence rule |
| Unsanctioned issue work | Step 4 eligible-issues allowlist |
