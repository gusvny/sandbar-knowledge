---
title: "bots"
category: note
status: final
updated: 2026-12-29
tags: [guide]
---

# bots

> A session with a name, a declared role, a branch of its own and an optional one-line goal.

## What it is

A bot is a session (`kind = "bot"`) with a unique name in its project, a declared role, a
model, and an optional one-line goal. It opens its own tasks, signs its own work, lands that
work on `bot/<name>`, and opens the merge ticket that brings the branch to the project's
branch. A person approves the merge.

Create one with `POST /v1/bots {project, name, role?, model?, goal?}` or
`sandbar bot new --project <id> [--role <role>] [--model <id>] --name <name> [--goal "…"]
[--watch <subscription>]`. The role is the project's `[sessions] bot_role` (default `bot`);
naming any other role is refused. The name must also be legal inside a branch name
(`bot/<name>`). A second bot of the same name in a project is refused.

A bot tends its tasks by default: when one of its tasks stops and waits for it (a stopped
round, the rework limit, a rebase conflict), the control plane wakes the bot's session itself on
its next tick, and wakes it again, with a backoff of a minute doubling to an hour, while the
task still waits after the bot's last round. A busy session gets the wake on the next tick that
finds it free, and a bot without a live session is opened one as a time wake's is — only while
the `bot_auto_reopen` setting is on, under the rule below. Its merge ticket wakes it only
for the rebase conflict it finishes with `resolve_rebase`; at the fix limit, over a fix task
handed back, and for the approval, the ticket waits for a person and the bot is not woken.
Making a bot creates no subscription; `--watch` adds a time subscription of its own, and
`waiting`, `verification_red` and `landed` stay subscriptions a bot or a person makes by hand
(the `sessions` topic).

A bot signs with its own name; a person signs as `host`. There is no "on behalf of". The
approval row and the history front matter record the actor (`approved_by`). `sandbar task show`
prints who owns a task and who approved it.

A task a bot opens lands on `bot/<name>`, never on the project's declared branch. When the
branch does not exist it is created from the project's branch after the rebase and before
landing, so the re-verification runs against the real target. A task a person opened lands on
the project's declared branch, and a hand-over changes who owns it, not where it lands. A task
with no owner keeps landing on the project's declared branch. `sandbar task show` says which
branch a task will land on.

A bot signs the landing of a task it owns, whatever branch the task lands on: on `bot/<name>`
for a task it opened itself, and on the project's branch for a task a person opened and handed
to it (`take_task`, `sandbar task assign --to <bot>`). Two limits hold: a bot cannot open, by
itself, a task that lands on the project's branch — `open_task` from a bot's session keeps
opening a `bot/<name>`-landing task — and a task that lands on the project's branch is opened
from a person's session and only handed to a bot.

### Bot delivery modes: `off`, `task-pr`, `merge-pr`

A bot has a `delivery_mode` setting (`off` by default). Set it on the Bots page or with
`sandbar bot set-delivery <name> <off|task-pr|merge-pr> [--project <id>]` (API:
`PATCH /v1/bots/{name}` with `delivery_mode`):

- **`off`** is the default when tasks should land on local `bot/<name>` and one batch merge
  ticket should fast-forward the project's branch locally.
- **`task-pr`** suits teams reviewing each task on GitHub separately. Each task from that bot
  works on `task/<id>`; once local checks and review are green, sandbar pushes the branch and
  opens a GitHub PR to `main` (or the repository's declared branch) per repository with real
  changes. The task stays open until people (or your external merge queue) merge those GitHub
  PRs, while sandbar follows CI, review and conflict signals and can run automatic agent fix
  rounds. A `task-pr` bot cannot open merge tickets: both `POST /v1/merges` and
  `bot_action open_merge_ticket` refuse with 409 `merge-refused` (that is expected, not an
  error to work around).
- **`merge-pr`** keeps stacking subtasks on local `bot/<name>` and reviewing them together.
  A merge ticket pins that mode when it is created. After the candidate is green and
  approved, sandbar does **not** fast-forward local `main`; it pushes the pinned candidate to
  a fresh `pr-batch/<merge_id>` branch per repository with changes and opens a batch PR to
  `main` per such repository. The merge ticket then tracks those PRs like a `task-pr` task
  until every one is merged on GitHub, then closes `completed` and safely aligns local
  `bot/<name>` to `origin/main` without losing commits added locally afterwards (squash
  merges included).

Changing `delivery_mode` only affects newly opened tasks and merge tickets. Work already on
its PR track keeps that track — including developer-round GitHub credentials and PR branch
pushes — until its PRs merge, even if you switch the bot back to `off`.

In the two PR modes sandbar never merges the GitHub PR itself (`auto_approve_merges` only
approves the sandbar merge ticket into publishing its batch PR). Merge on GitHub or through
your merge queue. Merged PR branches (`task/<id>` or `pr-batch/<merge_id>`) are deleted on the
remote best-effort; canceling a task or merge ticket never closes or deletes its GitHub PRs.
For both PR modes `github_auto_merge` (GitHub auto-merge) and `stacked_on` (stacked PRs) are
not implemented yet; do not plan on them.

A merge ticket is a task whose subject is `bot/<name>`: source `bot/<name>`, target the
project's declared branch, for every repository the branch exists in. A person opens it
(`sandbar merge new --project <id> --owner <name>`), and so does the bot through
`bot_action open_merge_ticket`, while tasks of the bot are still running. The ticket pins its
candidate — the branch's tip once the ticket has brought the branch up to date (rebased it
onto the project's branch) — and names it (`candidate` in the view, a `candidate` line in
`sandbar merge show`). Its description lists what a person approves: the tasks the candidate
carries, each by id and title, then the candidate commit per repository; it is written again
whenever the ticket brings the branch up to date. It runs the declared verifications on that
commit, opens a fix task on the bot's branch when the candidate is red, and waits for a person —
or, with `auto_approve_merges` on, approves the ticket itself when every declared verification
is green and no fix task of the ticket is still running. `open_merge_ticket` (and
`sandbar merge new` or `POST /v1/merges`) also accepts an optional `jira` key: when omitted, the
merge ticket inherits the Jira key of the most recently landed batch member that has one (by
task modification time descending), and later `task_jira` or `sandbar task set-jira` changes
retitle its open batch PRs as well. While the ticket is open, a task of
the bot that would land on the branch is queued until the ticket is approved or closed, so the
candidate cannot move under it; the tasks themselves go on running, and the one landing that
does not wait is the ticket's own fix task. On approval the
project branch fast-forwards to the pinned commit, never to whatever the branch's tip is by
then; a branch that would not fast-forward is refused by name and nothing moves.

`bot_action` is the bot's one tool for acting on its own work: `approve`, `cancel`, `front`,
`continue`, `hand_over`, `resolve_rebase` on its own tasks, `open_merge_ticket` for its own branch,
`set_goal`, `take_task`, `give_task_back` and `land` in conversation. The control plane reads
one fact for the conversational authority: who started the round. Only a round a person's
message started may relay a person's authority; a wake the bot gave itself may not.

A task of the bot's that should have gone first is its own to move to the front of its line:
`bot_action front` on it, in any round, does what `POST /v1/tasks/{id}/front` makes — it starts
before the tasks it passed, its slot row records the bot as the actor, and the lines it passed
are written again. Another bot's task and a person's are refused by name, a closed task as
`task-closed`, and so is a task that is not waiting for a slot (`task-not-queued`): a round that
runs or waits, a merge ticket, a task not started.

A task the bot no longer wants is its own to close, not to hand back: `bot_action cancel` on
it, in any round, closes it `canceled` with its work kept on its branch and its history
written, the bot as the actor on the record — the same close `POST /v1/tasks/{id}/cancel`
makes. Another bot's task and a person's are refused by name, a merge ticket is a person's to
close, and from inside a task's round nothing is cancelled: a session token reaches
`/v1/agent/tasks` only.

All the projects on one computer are yours, and that is the premise sandbar rests on: one
computer, one person. A bot's own tools show it the tasks of its own project only, but a bot
whose session runs commands can read the tasks of every project on that computer — a command
may read what it needs to work, and sandbar does not stand in its way. So do not put bots for
another person on the same computer: sandbar keeps no project from another project's bot, and
would keep none until that is decided anew. What a bot's tools let it change is another matter:
there it acts on its own tasks alone, and a person decides the rest.

**A bot's session and its reopening.** Every wake of a bot reads its whole conversation again,
so a long session pays for all of it on every call. Two settings decide when the control plane
starts a bot over (`GET /v1/settings`; the front-end's Settings under *Bots*): `bot_auto_reopen`,
**off** by default, and `bot_reopen_at_tokens`, 75,000 by default. With the switch off a bot's
session is never reopened on its own: it stays until you reopen it. With it on, a wake reopens
the session, after it has written its hand-over, when the input of its last model call, as the
provider counted it, reaches the threshold — never because of its age — and a goal you set
again reopens it as well. The successor is the same bot with the same model and goal, and it
starts from the hand-over; what the bot learned that stays true belongs in knowledge, not in
the next conversation. You can reopen a bot's session yourself at any time (*Reopen* on its
session, or `POST /v1/sessions/{id}/reopen`), not while a turn runs; that hand-over says a
person asked. Your own session is not reopened: open a new one instead (`session-not-a-bot`).

**Merge tickets on their own.** A third setting, `auto_approve_merges`, sits under the same *Bots* section of Settings,
**off** by default. With it on, the control plane approves a merge ticket itself when every
declared verification is green and no fix task of the ticket is still running, and the
ticket lands as your approve would make it; a red or unfinished verification still waits for
you, and the approval is recorded under the setting's name, so you can tell it from your
own. The window keeps a mark at its top right while the setting is on, so you do not forget
it. The settings are a person's to change: a change that names a bot is refused
(`settings-need-a-person`).

## The one correct way

1. Create the bot with the project's bot role and a name that is unique and legal as a branch.
2. Work only tasks you own; open them yourself so ownership is recorded from the start.
3. Sign as yourself. Never write "on behalf of" and never claim a person signed.
4. Land on `bot/<name>`; never merge main and never approve a merge ticket. A ticket is a
   person's to approve; the bot keeps it going with `continue`, finishes its rebase with
   `resolve_rebase`, and hands it to a person with `hand_over` when it cannot settle it. A
   rebase that stopped on a conflict is the bot's own work to finish, never a reason to hand
   the ticket back: the bot resolves the conflicting files in the ticket's worktree, stages
   them itself with `git add <those files>`, then calls `bot_action resolve_rebase`, and the
   control plane continues the rebase from what is staged. A task a person opened and handed
   to you lands on the project's branch, and you sign that landing as yourself.
5. Open the merge ticket when the branch is worth merging, tasks of yours running or not:
   `bot_action open_merge_ticket` names the branch itself and the candidate it pins; tasks
   that turn green meanwhile land after the ticket is decided.
6. A goal is a person's to set or clear; a bot may ask for one in its session and never change
   its own.
7. A task you no longer want is yours to close: `bot_action cancel` on it, never a hand-back for
   that and never a command. Another bot's task and a person's are not yours to close.
8. Leave `bot_auto_reopen` off unless you want sessions reopened for you. When it is on, choose
   the threshold by what your provider counts, not by what the context meter estimates; reopen
   a session yourself when you want it to start over from its hand-over.

## Refusals by name

- `bot-name-taken`: the name exists in the project; choose another.
- `bot-name-ambiguous`: the name exists in several projects; name one with `--project`.
- `bot-not-found`: no bot of that name (in that project).
- `bot-refused`: the generic bot creation refusal; the message names the rule (empty name,
  reserved `host`, a name illegal in a branch, another role, no model).
- `bot-lands-on-its-branch`: a bot's task never lands on the project's declared branch: a
  standing `land-only` task (a person's) is not handed to a bot, and a project that declares
  the bot's own branch as its landing branch cannot give a bot a `land-only` task. A bot's own
  `land-only` task lands on `bot/<name>` and is not refused.
- `landing-needs-a-person`: a bot approved a task that lands nowhere (no worktree, no branch).
- `unknown-bot`: `--as` named a bot the project does not have.
- `goal-refused`: a goal change a person did not make, or one that cannot be recorded.
- `owner-needs-a-person`: a bot tried to hand a task to, or take it from, someone; only a person
  changes ownership.
- `bot-action-needs-a-person`: the `bot_action` was called in a round a person did not start.
- `bot-action-not-a-bot`: `bot_action` on a session that is not a bot.
- `bot-action-refused`: the generic `bot_action` refusal; the message names the action and rule.
- `merge-nothing-ahead`: `open_merge_ticket` when the branch has nothing the project's branch
  lacks.
- `merge-ticket-open`: a merge ticket for the branch is already open; a person decides that one.
- `merge-ticket-not-your-branch`: `open_merge_ticket` for a branch that is not the bot's own.
- `no-bot-branch`: the bot has no `bot/<name>` branch in any repository of the project.
- `merge-ticket-needs-a-person`: a bot approved or rejected a merge ticket, or acted on one
  that is a person's now.
- `merge-ticket-owned-by-another-bot`: the ticket belongs to another bot.
- `merge-ticket-owner-is-its-branch`: someone tried to hand a merge ticket to a bot.
- `session-not-a-bot`: a reopen was asked of a session that is not a bot's.
- `session-busy`, `session-reopen-failed`: the session was reopened while a turn ran, or its
  hand-over could not run; the session stays as it was.
- `settings-refused`: a setting was given a value it cannot keep; nothing was changed.

The full list is the `refusals` topic.

## A minimal example

```sh
sandbar bot new --project sandbar --name nightwatch --goal "keep the fault suite green" --watch night
sandbar task new --project sandbar --title "Fix the flaky fault test" --desc "…" --as nightwatch
sandbar bot show nightwatch --project sandbar
sandbar task continue 261208-abCD --as nightwatch
sandbar task approve 261208-abCD --as nightwatch
# bot/nightwatch is worth merging: tasks of nightwatch may still be running, their landings wait
sandbar merge new --project sandbar --owner nightwatch
# a person decides the merge ticket
```
