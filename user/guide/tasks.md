---
title: "tasks"
category: note
status: final
updated: 2026-12-29
tags: [guide]
---

# tasks

> One tracked unit of work: one brief, one branch, one outcome, opened by a person or a bot.

## What it is

A task is the control plane's unit of work. It has an id (`261208-SO2V`), a project, a title, a
brief (the `description`, which is the spec the developer and the reviewer read), the
repositories its work touches, and one branch per repository it opens: the project's declared
branch for a person's task, `bot/<name>` for a bot's.

A task opens only its **home repository** — the project's first declared one — unless its
input pre-declares more. `POST /v1/tasks` (`sandbar task new`) takes `repos = ["id", …]` (the
CLI's repeatable `--repo`); the ids are unioned with the home in declaration order, and an id
the project does not declare is refused by name with the project's repository ids. Absent,
only the home is opened. A round that needs a repository the task did not open calls the
`repo_open` tool with its id: the control plane opens that repository's worktree and branch
on the task, records it in `worktrees[]` with its `base_commit`, and answers the path. A
second call for the same repository is a no-op. A repository the project does not declare is
refused with the list. The set only grows: no tool or action removes a worktree or an entry
from `worktrees[]` while the task lives (cancelling the task is a person's on any task, and the
bot's on a task it owns: `bot_action cancel`).

A `land-only` task is the one exception to the home rule, because it opens no worktree and no
branch: it examines the main checkout `<workspace>/<repo id>` of every repository its input
lists and commits only the ones that have changes, naming the ones it skipped. The `land`
action (`bot_action land`) lists every repository the project declares — a bot cannot know
which checkout a person's hand edit was left in, and a task that listed only the home would
close `canceled` with the change still uncommitted. A person's `sandbar task new --workflow
land-only` lists its home, plus every `--repo`.

`POST /v1/tasks` (`sandbar task new`) opens one; the session tool `open_task` opens one in the
session's project and takes the same `repos` list. A task opened from a bot's session is owned
by that bot from the moment it is opened, and its `created_by` is the bot's name, never
`session:<id>`. A task a person opens for their own work has no owner, and lands on the
project's declared branch; handed to a bot (`bot_action take_task`, `sandbar task assign --to
<bot>`), it keeps that branch and the bot signs its landing as itself.

No owner does not mean nobody runs it: the project's lane runs the rounds of an ownerless task
with its own task worker, on the role's model, and the task lands on the project's branch —
`main` for `quickdev` — after the same verifications, review and a person's approval. Give a
task an owner only when a bot should be the one to work it; an urgent fix is better left
ownerless, so it goes to the branch directly and never onto a `bot/<name>` branch where it
would wait for a merge ticket.

## Pull request delivery, Jira prefix and where to see PRs

For a bot whose `delivery_mode` is `task-pr` (see the bots guide), a development task uses a
`task/<id>` branch cut from `origin/<base>` and lands on GitHub rather than on local `bot/<name>`:
sandbar opens a PR per repository with changes after local verification and review pass, and
the task closes `completed` only after those GitHub PRs are merged externally. `merge-pr` tasks
land on local `bot/<name>` as usual; only their merge tickets deliver a batch PR from
`pr-batch/<merge_id>`. In both PR modes open PR links appear in `prs` on the task detail and
list responses, on the task card's PR chips and in the task page's *Pull Requests* section —
including for a merge ticket, whose `prs` lists that batch's PRs.

Jira keys are optional. Set or clear one with `sandbar task set-jira <id> <JIRA>` (empty argument
clears it), `PATCH /v1/tasks/{id}` with `{"jira": "PROJ-123"}`, or the bot session tool
`task_jira(task, jira)`. `open_task` also accepts an optional `jira` field and extracts a Jira
key from the title or description when omitted. Changing Jira on an open PR task or a merge
ticket updates open GitHub PR titles in place, preserving everything after the old prefix.

A task is in one of eight model states: `pending`, `running`, `verifying`, `awaiting_ruling`,
`rework`, `landed`, `closed`, `queued`. `queued` is a bot's task waiting for a free round of
its bot's allowance, or a task whose landing waits for a merge ticket that is open on the
branch it lands on: `slot.reason` says which, and nothing is asked of anyone there — the slot
freeing or the ticket's decision ends it. `GET /v1/tasks/{id}` (`sandbar task show`) reports
`state`, `close_state` when it is closed, and the wait it is in: `approval.waiting_for` is one
of `approval`, `round`, `rework`, `rebase`.

A task waiting for a round slot can be moved to the front of its bot's line, in the project
the queue belongs to: `POST /v1/tasks/{id}/front` (`sandbar task front <id>`), the task page's
*Move to front* on a queued task that is not first, or `bot_action front` from the bot's own
session on its own task. The line is then the moves first, the last move in front, and after
them the wait order: the moved task starts before the ones it passed, its slot row records
who moved it (`slot.fronted` on the task, `front` on the activity row), and the place of every
task it passed is written again at once, as the next poll would have written it. Only a task
waiting for a slot moves: a round that runs or waits, a task not started and a wait for a merge
ticket are refused by name (`task-not-queued`), a closed task as `task-closed`, and nothing is
preempted — a round that runs is never stopped for a moved task.

| `waiting_for` | what happened | the way on |
|---|---|---|
| `approval` | the review found nothing blocking and every declared verification is green, both answered on the tree that lands | a person `approve`s and it lands, and the bot that owns the task may sign it; `reject` closes it |
| `round` | the agent or review round stopped (a stall, a failure, a blocked report) | `continue` starts the next round from the kept worktree |
| `rework` | `rework_limit` rework rounds have run and the tree was still red (a red verification or a blocking finding) | `continue` runs one more rework round |
| `rebase` | the landing's rebase onto the project's branch conflicted | `continue` starts the round that resolves the conflict; where the rebase is left stopped in the worktree of a task a bot owns, the bot resolves the files, stages them itself with `git add <those files>` and calls `bot_action resolve_rebase` |

How a task is checked, round by round. After each round the control plane commits the tree,
and the verifications and the review start together on that commit. The first red answer, a red
item or a blocking finding, starts a rework round at once while the other runs on to its end;
its answer stays on the task for the rework. A rework round runs the checks its developer judges
relevant, and the receipt says what it ran and what it did not; the control plane adds none of
its own. A task that reworked is checked once more before it lands, the verifications and the
review together again on the tree that lands, and waits at `approval` only when both are green.

`stop` ends the running round and keeps the task open; `cancel` closes it `canceled`, keeping
the work on its branch and writing the history. `reject` closes it `canceled` with the reason
as the record. `reopen` on a closed task opens a new task carrying the same subject and leaves
the closed one as it was. `front` moves a queued task to the head of its line. A person may
cancel, reject or front any task. A bot cancels a task it owns from its own session
(`bot_action cancel`), in any round and at any state, a wait included: the task closes the same
way, its work kept on its branch and its history written, and the bot is the actor on the
record; it fronts a task it owns that waits for a slot the same way (`bot_action front`). On
another bot's task and on a person's the action is refused by name; a merge ticket is a
person's to close; and from inside a task's round nothing is cancelled, since a session token
reaches `/v1/agent/tasks` only.

## The one correct way

1. Open the task with a title and a brief that says what must hold. The brief is the spec; a
   reviewer judges the change against it, not against the diff. Pre-declare every repository
the ticket already knows it needs; leave the rest to `repo_open` in a round.
2. Read `state` and `waiting_for` before acting. Each wait takes one decision and no other:
   `approve` only at `approval`, `continue` only at `round`, `rework` and `rebase`, `reject`
   at every wait.
3. At `round`, `rework` and `rebase`, `continue` is the way on: it starts a round from the work
   the stopped one kept, never from an empty checkout.
4. At `approval`, a person approves. A bot approves only a task it owns — on `bot/<name>`, or
   on the project's branch when a person opened the task and handed it over — and only after a
   clean review with every declared verification green (`bot_action approve`).
5. A note (`sandbar task note <id> "<text>"`) is read by the next round only; the round in
   flight is not changed.
6. A bot acts only on tasks it owns, and from its own session: there it signs a task at its wait
   (`bot_action approve`) and closes one it no longer wants (`bot_action cancel`). On another
   bot's task and on a task owned by nobody every action is refused; only a person acts there.
   `--as` is attribution, not authentication.

## Refusals by name

- `task-not-found`: no task with that id, or it was not loaded.
- `task-closed`: the task is closed; only a reopen opens a new one.
- `task-open`: reopen is for a closed task; continue, reject or cancel the open one.
- `task-already-decided`: another decision for this wait arrived first.
- `task-not-reviewed`: approve before any review; continue or reject instead.
- `task-not-started`: the task has no workflow run yet.
- `task-not-stopped`: continue on a task that is not stopped at a round.
- `task-not-queued`: front on a task that is not waiting for a round slot.
- `task-not-waiting-for-approval`: approve or reject where the task is not at a wait that takes
  the decision; `continue` while a round or verification still runs; a bot's own approve where
  nothing waits for it.
- `task-not-mid-rebase`: `resolve_rebase` where no rebase is under way.
- `review-still-blocking` and `verification-still-red`: approve with a blocking finding or a red
  declared verification.
- `landing-rebase-conflict`: approve while the landing's rebase conflicts; continue instead.
- `note-blank`: a note needs a sentence.
- `no-round-running`: stop with nothing running; cancel closes the task.
- `task-owned-by-another-bot`, `task-owned-by-nobody`, `task-in-another-project`: a bot reached
  outside its own work.
- `task-refused`: the generic creation or mutation refusal; its message names the rule.

The full list, with who refuses each name and how to get past it, is the `refusals` topic.

## A minimal example

```sh
sandbar task new --project sandbar --title "Add a health check" --desc "GET /v1/health answers 200 with the build kind."
# -> 261208-abCD, state pending
sandbar task show 261208-abCD
# waiting_for: round  -> the round stopped; start the next one from its work
sandbar task continue 261208-abCD
# waiting_for: approval -> the person lands it (a task a bot owns is signed by the bot)
sandbar task approve 261208-abCD
```
