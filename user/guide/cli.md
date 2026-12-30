---
title: "cli"
category: note
status: final
updated: 2026-12-29
tags: [guide]
---

# cli

> `sandbar`: one program for people and bots. Most commands call the local control plane; a
> few run on their own.

## What it is

`sandbar <command> [flags]`, run from anywhere; it finds the build's data directory and port
on its own. `sandbar help` prints the usage; `sandbar version` prints the build's version.

| group | commands |
|---|---|
| host | `setup`, `up`, `down`, `status`, `doctor`, `check`, `migrate-dev`, `ui` |
| project | `project add <workspace>`, `project list`, `project show <id>`, `project remove <id> [--force]` |
| tasks | `task new` (`--repo <id>` pre-declares one more), `task list`, `task show`, `task stop`, `task cancel`, `task approve`, `task continue`, `task reject`, `task reopen`, `task front`, `task note`, `task assign`, `task diff`, `task keep`, `task wait`, `task set-jira` |
| bots | `bot new`, `bot list`, `bot show`, `bot goal`, `bot set-delivery` |
| merges | `merge new`, `merge list`, `merge show` |
| sessions | `session new`, `session say`, `session model`, `session rename`, `session stop`, `session list`, `session show`, `session end` |
| releases | `release cut`, `release install`, `release use`, `release list`, `release notes`, `release shortcut`, `shortcut` |
| other | `events`, `request`, `history backfill`, `guide`, `serve` |

The commands that talk to the control plane (projects, tasks, bots, merges, sessions, events)
need `sandbar up` running; they answer with the API's named refusal when it is not. `guide`,
`help`, `version`, `setup`, `up`/`down`/`status`, `doctor`, `check`, `migrate-dev`, `ui` and
`release` run without it. The `release` commands sign the binaries they install with a
code-signing identity sandbar makes for itself, so macOS keeps a person's privacy answers from
one release to the next. `serve` is the control-plane process itself,
started by `up`.

PR delivery and Jira options on the CLI and bot tools:

- `sandbar bot set-delivery <name> <off|task-pr|merge-pr> [--project <id>]` sets the bot's
  `delivery_mode` (default `off`). It affects newly opened tasks and merge tickets only; PRs
  already tracked keep their branch and credential track to completion. In `task-pr`, opening
  a merge ticket (`POST /v1/merges` or `bot_action open_merge_ticket`) is refused with
  `merge-refused`. `open_merge_ticket` takes an optional `jira` field in the bot tool and the
  API body. `github_auto_merge` and `stacked_on` are not implemented.
- `sandbar merge new --project <id> --owner <bot> [--title <t>] [--jira <key>]` opens a merge
  ticket; `--jira` pins its Jira prefix (otherwise it inherits the latest landed batch member's
  non-empty Jira key by task modification time).
- `sandbar task set-jira <id> <JIRA>` (or the bot tool `task_jira(task, jira)`, or
  `PATCH /v1/tasks/{id}` with `jira`) stores the Jira key on a task or merge ticket. If its PR is
  already open on GitHub — either a `task-pr` task PR or a `merge-pr` batch PR — sandbar immediately
  retitles it with `gh pr edit`, keeping the title text after the old prefix.

`--as <actor>` is attribution, not authentication, on the commands that take it: it says who
claims to act (`host` by default) and the control plane enforces ownership on the claim. A bot
signs with its own name; a person signs as `host`.

Exit status is 0 on success and non-zero on any refusal or failure, with the message the
control plane gave. A command that cannot reach the control plane says so.

`sandbar guide [topic]` prints the same text as `GET /v1/guide` and `GET /v1/guide/<topic>`,
from the binary itself, with no control plane, no data directory and no project knowledge
repository needed.

## The one correct way

1. Run `sandbar status` first when something looks wrong: it names the data directory, the
   ports, the build kind and what is not up.
2. Open work through a task; never edit shared branches by hand. A change made by hand is
   recorded with a `land-only` task.
3. Read `task show` for the wait before deciding: `approve` at approval, `continue` at round,
   rework and rebase.
4. Use `--as` only to attribute work to a bot; do not claim to be someone else.
5. When unsure how a command or a rule behaves, read the `guide` topic instead of `help` alone
   or the source.

## Refusals by name

- `unknown-bot`: `--as` named a bot the project does not have (a person's task takes no
  `--as`).
- `task-not-found`, `project-not-found`, `bot-not-found`, `merge-not-found`,
  `subscription-not-found`: the id or name does not exist.
- `goal-refused`, `owner-needs-a-person`: a bot tried to change a goal or an owner; only a
  person does.
- `project-has-open-tasks`, `project-cancel-failed`: `project remove` with open tasks, or a
  cancellation that failed during it.
- `guide-topic-unknown`: `sandbar guide` with a topic that does not exist; the message lists
  the topics.
- Everything the API refuses keeps its name on the command line; the full list is the
  `refusals` topic.

## A minimal example

```sh
sandbar status
sandbar project add ~/work/acme
sandbar task new --project acme --title "Add a health check" --desc "GET /v1/health answers 200."
sandbar task show 261208-abCD
sandbar guide refusals
```
