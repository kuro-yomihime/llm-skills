# llm-skills

LLM [Agent Skills](https://agentskills.io) consumed by multiple LLM harnesses: **omp**, **opencode**, **openclaw**, **hermes**, etc.

## Install

```sh
make install    # or: ./tools/install.sh
```

Idempotent; re-run after every `git pull`. It:

1. lints every skill (aborts on problems),
2. symlinks `skills/<name>` into the shared hub `~/.agents/skills`, pruning links for removed skills,
3. wires harnesses that don't read the hub natively (hermes: adds the hub to `skills.external_dirs` in `~/.hermes/config.yaml`).

omp, opencode and openclaw read `~/.agents/skills` on their own.

Override the hub with `SKILLS_HUB=/path ./tools/install.sh`.

Other targets: `make uninstall`, `make lint`, `make link` (link + prune without full install).

## The skills

| Skill | Use when |
|---|---|
| `agent-implement` | Acting as the implementation subagent; executing a plan step by step |
| `agent-review` | Acting as the independent reviewer/QA subagent |
| `burn-window` | Running one scheduled quota window: probe, reconcile menu, dispatch, report |
| `dispatch` | Launching, verifying, collecting or scrubbing a background agent thread on a dispatch host |
| `dispatch-status` | Reporting fleet status; reaping verified dispatch threads, checking memory and clearing debris on a dispatch host |
| `fleet` | Per-host fleet profiles (models, harness commands, forge, paths, caps) used by the dispatch skills |
| `impact-review` | Finding what a change could break outside its diff, and proving the fact it is safe because of |
| `imperative-commits` | Committing changes, splitting work into commits, writing commit messages |
| `pr-babysit` | Watching one PR/MR until merge (t3-code, hermes, openclaw, local timer, remote host) |
| `pr-catch-up` | Getting back into an old thread/branch/PR: drop and clean up obsolete work, or refresh and give a 15-second ELI5 |
| `pr-comments` | Triaging review comments on a GitHub PR / GitLab MR |
| `pr-full-stop` | Autonomous end-to-end delivery (implement, prove, review, ship, babysit) stopping open and unmerged at the merge gate |
| `pr-refresh` | Rebasing a stale PR/MR and deciding whether it should still exist (refresh, rework, or close) |
| `pr-ship` | Finishing a branch: verify green, tidy history, push, open PR |
| `pr-summary` | Writing a PR summary/description for the current branch |
| `pr-takeover` | Taking over someone else's PR/MR, branch, or thread while preserving original contributor credit |
| `quick-code-review` | Fast read-only review of uncommitted working-tree changes |
| `quick-fix` | Fixing issues identified earlier in the conversation (user-invoked only) |
| `review-fix-loop` | Implementer-driven independent review rounds (single reviewer or 3-provider council) until MERGE CLEAN |
| `visual-code-review` | Rendering a PR/branch review as a step-by-step HTML walkthrough |

## External skills

Some external skills that I highly recommend:

- [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- [mattpocock/skills](https://github.com/mattpocock/skills)
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- [life-alignment-agent](https://clawhub.ai/lakendocean/skills/life-alignment-agent)

And some others that seem interesting:

- [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
- [blader/humanizer](https://github.com/blader/humanizer)
- [cursor/plugins: pstack](https://github.com/cursor/plugins/tree/519d36aa98955bf680db01bcde5fdfba686dc901/pstack)

## Credits

Parts of the `pr-*` skills and `review-fix-loop` are adapted from Theo Browne's [t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/1a1d7b076a633d31a33b2f3b984b7f9a9351246d) (MIT, revision `1a1d7b0`); its copyright and license notice are kept in [LICENSE](LICENSE).

| tstack | here |
|---|---|
| `modernize` | `pr-refresh` (close adaptation) |
| `takeover` | `pr-takeover` (close adaptation) |
| `catch-up` | `pr-catch-up` (close adaptation), `pr-refresh` |
| `full-stop`, `full-send` | `pr-full-stop`, `pr-ship` (Proof) |
| `file-pr` | `pr-ship`, `pr-summary` |
| `sol-loop`, `council` | `review-fix-loop`, `pr-comments` |
| `babysit-pr`, `leaving-pr-comments` | `pr-babysit`, `pr-comments`, `review-fix-loop` |

Parts of `impact-review`, `agent-implement`, `agent-review`, and `quick-code-review` are adapted from Lauren Tan's [cursor/plugins: pstack](https://github.com/cursor/plugins/tree/519d36aa98955bf680db01bcde5fdfba686dc901/pstack) (MIT, revision `519d36a`); its copyright and license notice are kept in [LICENSE](LICENSE).

| pstack | here |
|---|---|
| `blast-radius` | `impact-review` (close adaptation) |
| `prove-it-works` | `agent-implement`, `agent-review` |
| `fix-root-causes` | `agent-implement`, `agent-review`, `quick-code-review` |
| `attack-the-premise` | `agent-implement` |
| `test-behavior-not-implementation` | `agent-review`, `quick-code-review` |
| `in-your-own-words` | `agent-review` |

## License

[MIT](LICENSE)
