---
name: "dispatch"
description: "Dispatch one headless agent thread to a host in tmux and confirm delivery by evidence: brief as a file, dispatch record, resolved-model check, one-shot collector, scrub on kill. Use when handing implement, review, fix or research work to a background thread, probing whether a model has quota, or killing a thread."
---

# Dispatch

One thread, one tmux session, one dispatch record, one collector. This skill owns launch, model verification, probing, collection and scrub; `burn-window` and `review-fix-loop` point here instead of restating them. Fleet status and bulk reaping: `dispatch-status`.

Fleet values (`<HOST>`, `<OPERATOR>`, models, `<RUN>`, `<MODEL_CHECK>`, `<RECORDS>`, collector, forge): the `fleet` skill's profile for the host. PR means a GitHub pull request or a GitLab merge request; forge lookups (head SHA, comments, branch deletion): `review-fix-loop` § Forge. Always pass models as full `provider/id`; a short name invites fuzzy matching, which is how silent substitution happens.

**SHA and API state are facts; agent reports are hypotheses.** A `DONE:` line is a claim until Step 6 confirms it.

## Step 1: Write the brief

Write it to a local file, `chmod 600`, `scp` to `<HOST>:/tmp/prompt-<session>.txt`. Briefs never contain tokens; the thread uses the host's existing `gh`/`glab` auth. A brief contains, in order:

1. **Grounding**: workdir/clone path; "read README.md and docs/ first"; facts it must not re-derive (current heads, merged PRs, prior verdicts), marked "verify, do not trust this summary".
2. **Deliverables**: files, branch, imperative commits, the project's lint, build and test commands green. Large tasks add: "after the first push, run the `review-fix-loop` skill".
3. **Guardrails**:
   - Push target: `<exact remote URL>` `<branch>`, the PR's source repository and source branch. Pushing anywhere else counts as failure.
   - Never push the default branch; never merge; never print secrets.
   - Inspect before adding: a link, file or line must not already exist.
   - Time budget: `<N>m`, the same `{budget}` the launch uses.
4. **Closure**: "If blocked, stop and print `BLOCKED: <evidence>` as the final line; do not improvise scope. Otherwise print `<specifics>`; final line starts with `DONE:`."

Vague intent from `<OPERATOR>` loosens *Deliverables* only. Grounding, Guardrails and Closure are mandatory.

## Step 2: Record the baseline

Write `<RECORDS>/<session>.json` atomically (temp file + rename): session, task, `kind` (`implement` or `review`; selects the Step 6 evidence), model, budget (minutes), host, workdir, session dir, push URL, branch, PR number, baseline `git ls-remote <push URL> refs/heads/<branch>` SHA (or `absent`), prompt path, log path, collector ID (filled in Step 5), artifacts created (appended as they appear). This record is the only memory a restarted operator has: after a host reboot, `dispatch-status` matches `<RECORDS>` against `tmux ls` and the forge.

## Step 3: Launch

Fill `<RUN>` with `{model}`, `{budget}`, `{session_dir}` = `/tmp/agent-sess/<session>` and `{prompt_file}` = `/tmp/prompt-<session>.txt`, then:

```sh
tmux new-session -d -s <session> -c <workdir> "<RUN> 2>&1 | tee /tmp/<session>.log; exec bash"
```

- The brief travels as a file: no `$(cat …)`, heredocs or nested quoting.
- `{budget}` is the hard ceiling against hung threads.
- `tee` keeps the `DONE:` line after the pane scrolls.
- Corrections to a running thread: write a new prompt file and launch a follow-up the same way; never type prompts through `send-keys`.

## Step 4: Verify the resolved model

Run `<MODEL_CHECK>` against the session dir. Done when its first resolved-model record meets the profile's pass condition: the exact `provider/id` you passed, no fallback. Never grep the log for the model name: briefs mention model names. Missing record or mismatch → kill, relaunch; silent fallback is a defect. Profile says `none` → mark the record `model: unverified` and carry that into every report on the thread.

**Probe** (quota check before dispatching to a model): write `Reply with OK` to a prompt file, then `timeout 150 <RUN>` with `{budget}` = 2 and `{session_dir}` = `/tmp/agent-sess/probe-<id>-<run>`, where `<run>` is fresh per invocation (`$(date +%s)-$$`); a probe session dir is never reused. Live = output contains `OK` **and** `<MODEL_CHECK>` passes against that invocation's dir only. A fallback answer is not live. Usage-limit error → record the reset time if given, else `retry: next window`.

## Step 5: Arm the collector

A scheduled check that reports exactly once, then disables itself. Use `pr-babysit`'s scheduler mechanics for the profile's collector (its `references/`). Record the job ID in the dispatch record. Fill every placeholder:

```
You are collector for <session> on <HOST>. Log: /tmp/<session>.log
Kind: <implement|review>. PR <PR ref>. Implement: expected push <push URL> <branch>, baseline <BASELINE_SHA|absent>. Review: expected verdict comment, no push.
Each ssh check finishes in ≤5s; never attach to or type into the session.
Run once; increment `collector_firings` in <RECORDS>/<session>.json first.
- No DONE:/BLOCKED: line, harness alive, firing < <K> (default 3) → reply NO_REPLY.
- No such line, harness alive, firing <K> → reply once "<task>: STALLED <last log line>"; disable job <JOB_ID>.
- No such line, harness exited or session gone → reply "<task>: FAILED: <last log line>"; disable job <JOB_ID>.
- DONE: → verify per the dispatch skill Step 6, then reply one line
  "<task>: <sha> <verdict comment URL|push URL>" or "<task>: FAILED: <evidence>"; disable job <JOB_ID>.
- BLOCKED: → reply "<task>: BLOCKED: <evidence>"; disable job <JOB_ID>.
```

Timing: first firing at 15–30 min for simple tasks, 40+ min for builds or web research. No collector available → check inline at the next opportunity.

## Step 6: Verify delivery

Evidence depends on the record's `kind`.

**`implement`:**

1. `git ls-remote <PR source repo URL> refs/heads/<branch>` returns a SHA that differs from the baseline.
2. PR head SHA equals that SHA (a push to any other remote leaves it unchanged).
3. Claimed comments exist on the PR; claimed deletions are absent (`ls`, `ls-remote`).

**`review`** (reviewers never push; an unchanged head is expected):

1. The verdict exists in the verdict log (PR comment or verdict file); record its URL or path.
2. The SHA the verdict names as reviewed equals the current head SHA.

Any check fails → report `FAILED: <evidence>`, never the thread's claim.

## Step 7: Review hand-off

Large tasks: the implementer runs the `review-fix-loop` skill itself (its brief says so, Step 1). Small tasks: dispatch one reviewer thread on `<REVIEWER_MODEL>` with the `review-fix-loop` reviewer template, one round, recorded as `kind: review`.

## Step 8: Scrub

When a thread is killed, in this order:

1. Cancel the collector (the only part that can fire mid-scrub).
2. `tmux kill-session -t <session>`.
3. Delete only artifacts listed in the dispatch record: pushed branch (`git push --delete`, else the forge API), prompt file, log; close the PR if the thread opened one.
4. Done when `tmux has-session -t <session>` fails, `ls-remote` is empty, and the collector reads back as cancelled. Mark the record `scrubbed`.

Finished threads: once delivery is verified, cancel any active collector, reap the session (if still alive), delete the prompt file and mark the record `reaped`.

## Failure modes

| Incident | Rule | Check |
|---|---|---|
| Nested quoting crashed launches | Step 3 brief as file | session alive, log non-empty |
| Silent model fallback | Step 4 | `<MODEL_CHECK>` |
| Pushes to a fork while the PR tracked upstream | Step 1 push target | Step 6.2 PR head SHA |
| Unverified `DONE:` claims; verdicts never posted | Step 6 | `ls-remote`, PR comments |
| Duplicate footer links | Step 1 inspect-before-adding | reviewer round |
| Collector delivered a scrubbed corpse | Step 8 order | collector cancelled |
| Hung probes | `{budget}`, `timeout 150` | process exits |
