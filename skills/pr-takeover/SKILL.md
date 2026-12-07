---
name: pr-takeover
description: "Take over and finish someone else's GitHub PR, GitLab MR, branch, or agent thread while preserving original contributor credit. Use when the user asks to take over a PR/MR, branch, or thread, or requests a takeover."
license: "MIT. Adapted from t3dotgg/tstack (Copyright (c) 2026 Theo Browne); see the repository LICENSE."
---

Adapted from the `takeover` skill of [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/1a1d7b076a633d31a33b2f3b984b7f9a9351246d/skills/takeover/SKILL.md) (MIT, Copyright (c) 2026 Theo Browne).

Take responsibility for finishing the original goal while preserving the original contributors' credit. Do not defend an implementation just because another person or agent already built it.

## Guardrails

- Treat the handoff (description, thread summary, prior review claims) as context, not proof. Verify everything against the actual code and live head.
- Do not overwrite unrelated work or mutate the original PR/MR without explicit authorization.
- Never merge, or close the original PR/MR, without explicit authorization.
- Model attribution is never a substitute for human contributor credit.

## 1. Inspect the handoff

1. Resolve the source PR/MR, branch, or thread to the actual repository, target base, current head SHA, and any uncommitted work.
2. Read the PR/MR description, linked issues, commits, review threads, and the user's later corrections.
3. State the original goal in one sentence, and note what is already built versus what is broken, missing, or overbuilt.

Done when the source identities, head SHA, original contributors, and real state of the code are verified directly.

## 2. Choose the branch shape and preserve credit

- **Replacement PR/MR (default when taking over another contributor's PR/MR):** import the original commits onto a new branch and add your fixes as separate commits on top.
- **In-place or stacked continuation:** honor this when explicitly requested (and authorized to push to the source branch).
- **Credit:** preserve Git authorship and existing `Co-authored-by:` trailers. Credit the original contributors in the PR/MR description and link the original PR/MR. If the repo squashes on merge, preserve human author/co-author trailers in the squash commit message too, using verified identities from Git history or the forge — never guess email addresses.

## 3. Refresh, simplify, and verify

1. Use `pr-refresh` to check the continuation against the latest target base and current architecture (`REFRESH` / `REWORK` / `CLOSE`).
2. Rework what is necessary to finish the same goal — not unrelated features. Simplify overbuilt code without dropping intended behaviour or surfaces.
3. Re-check the source PR/MR before shipping: it may have received new commits or review feedback while you worked.
4. Independently verify the original failure and realistic user workflows per `pr-ship` (Prove). Green mocked tests do not prove the user experience works. Name anything you could not verify.

## 4. Ship and hand off

When the requested finish includes a PR/MR:

- File or update it with `pr-ship` (including the contributor credit and link to the original PR/MR).
- If the user asked to watch it through CI/review, continue with `pr-babysit`.
- Close or merge the original PR/MR only if explicitly authorized.

## Report

Report:

- what you inherited (source PR/MR or branch, head SHA, original contributors);
- what you changed and simplified;
- how you verified it (and anything unverified);
- how contributor credit was preserved;
- any remaining decision (such as closing the original PR/MR or merging).
