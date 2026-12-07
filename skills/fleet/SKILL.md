---
name: "fleet"
description: "Fleet profiles for remote agent hosts: host, operator, models, harness commands, forge, paths, concurrency cap, incident log. Use when `dispatch`, `dispatch-status`, `burn-window` or `review-fix-loop` needs a fleet value, or when adding or changing a dispatch host."
---

# Fleet

The single source of fleet-specific values. `dispatch`, `dispatch-status`, `burn-window` and `review-fix-loop` write placeholders; a **profile** fills them for one host.

## Profiles

| Host | Profile |
|---|---|
| `ar-3` | [references/ar-3.md](references/ar-3.md) |

Pick the profile for the host the user named or the host you run on; a single profile is the default. No matching profile → ask the user for every key below, write `references/<host>.md` with all of them filled, and add it to this table.

## Profile keys

A profile defines every key; skills never guess one.

| Key | Meaning |
|---|---|
| `<HOST>` | ssh name of the dispatch host (`localhost` for this machine) |
| `<OPERATOR>` | who sets strategy and receives reports |
| `<IMPLEMENTER_MODEL>`, `<REVIEWER_MODEL>` | full `provider/id`, from different model families |
| Forge | GitHub (`gh`) or GitLab (`glab`), authenticated on `<HOST>` |
| `<RUN>` | headless harness command with slots `{model}`, `{budget}` (minutes), `{session_dir}`, `{prompt_file}`. It reads the brief from the file, enforces `{budget}` as a hard ceiling and writes session records under `{session_dir}` |
| `<MODEL_CHECK>` | command over `{session_dir}` that prints the model the harness actually resolved, plus its pass condition. A harness without such a record gets `none`: dispatch records then say `model: unverified` |
| `<RECORDS>` | dispatch record directory |
| `<RUN_LOGS>` | glob of raw run logs that hygiene passes may prune |
| `<MENU>`, `<WINDOW_LOCK>`, window cadence | `burn-window` work menu, lock file, schedule |
| Concurrency cap | most model sessions `<HOST>` runs at once |
| Collector | scheduler for one-shot collectors (a `pr-babysit` variant) |
| Signature | `<model>, <harness>` line ending every public comment |

Each profile ends with its incident log: incident, owning rule. A new incident on that host gets a row; a rule change in a skill updates the row it owns.
