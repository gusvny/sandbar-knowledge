---
title: "workflows"
category: note
status: final
updated: 2026-12-29
tags: [guide]
---

# workflows

> The named sequence a task runs: `quickdev`, `merge` and `land-only`, declared in
> `sandbar.project` and implemented by the control plane.

## What it is

A workflow is a key in the project file's `[workflows.<key>]` table. Its `definition` names a
built-in workflow, and the key is what `sandbar task new --workflow <key>` and the `open_task`
tool's `workflow` argument name when a project declares several.

| key (usual) | definition | what it does |
|---|---|---|
| `quickdev` | `builtin.quickdev` | agent round, the verifications and the review together, a person's approval, landing, history |
| `merge` | `builtin.merge` | brings a bot branch up to date, verifies the candidate, a person's approval, then local fast-forward (`off` / pinned `off`) or GitHub batch PR delivery (`merge-pr`) |
| `land-only` | `builtin.land-only` | records a change made by hand as a commit — on the project's branch for a person, on `bot/<name>` for a bot — with no checks |

Two fields shape a workflow: `approve = "landing"` puts the person's approval between the
green evidence and the landing (the only approval point today); `rework_limit` (5 by default)
is how many rework rounds a task may be sent back for: a red verification, a blocking review
finding and a red in what the developer chose to run each start one, and each counts; a red
answer once the limit is reached stops the task for a person. The `agent_*` and `review_*`
fields set a round's wall-clock limit, stall window and cost NOTICE points; a cost point is
counted and named, and stops nothing.

`quickdev`, in order:

```
run_agent (its home repository, plus any pre-declared; `repo_open` adds another at run time)
  -> the control plane commits the round's tree
  -> verify (every declared item for every changed repository) and review (the project's
     reviewer role; skipped when it declares none) start together on that one commit
     -> the first red answer (a red item or a blocking finding) and under rework_limit: a
        run_agent rework starts at once; the other runs on to its end, and its answer stays
        on the task for the rework
        -> the rework round runs the checks its developer judges relevant, and none of the
           control plane's own; its receipt says what it ran and what it did not
        -> verify and review together again, on the tree that would land
     -> both green: approve = "landing": a bot's task is signed by the bot that owns it (on
        bot/<name> or on the project's branch); any other task waits for a person
  -> rebase onto the current branch tip when the project's branch moved
     -> on a bot's own branch a clean rebase keeps the receipts the task earned and the
        landing says so; on any other branch every item runs again on the rebased tree
  -> a merge ticket is open for the branch this landing moves: queued until it is approved
     or closed (the ticket's own fix task does not wait)
  -> land -> close(completed)
```

A task that never reworks runs the two once: that first run is the one it lands on. Wherever
the whole set runs, the verifications and the review run together, so a fix never lands
unreviewed and a review is never waited for on its own. A red item and a blocking finding open
a rework round the same way; a verification rework carries the red rows in the developer's
brief. A red answer once `rework_limit` is reached stops the task, and it waits for a person. An
infrastructure interruption (the control plane restarted, a lost heartbeat, a provider 429)
resumes by itself, at most three times per task; a stall or the agent's own failure waits for a
person. The same holds for a verification item: one whose activity lost its heartbeat is
started again once before its `no receipt` becomes a red row, wherever the set runs, in a task
and in a merge ticket alike (the gate may have run green and only its heartbeat gone missing,
261221-gqfN). A landing whose rebase conflicts gets a resolution round of its own, and at its limit
waits at a `rebase` wait.

`merge`, for a ticket whose source is `bot/<name>` and whose target is the project's branch.
A person opens it, and so does the bot, whether or not the bot's tasks are still running:

1. rebase `bot/<name>` onto the project's branch; a conflicting rebase starts a resolution
   round for the bot, and the ticket waits for `bot_action resolve_rebase` when the round is
   over and paths are still unmerged;
2. that rebased tip is the ticket's candidate, the commit every verdict is measured on and
   the one a person approves; run the declared verifications on it;
3. a red candidate opens a fix task on the bot's branch (created by the bot, owned by it,
   titled from the red items); when it lands, the ticket brings the branch up to date and
   verifies again; at the fix limit the ticket waits for a person;
4. a person approves — or, with the setting `auto_approve_merges` on, the control plane does
   when every declared verification is green and no fix task of the ticket is still running,
   and records the setting as the one who approved; a red or unfinished verification still
   waits for a person. What happens next depends on the delivery mode pinned when the merge
   ticket was opened (see below).

While the ticket is open no other landing moves `bot/<name>`: a task that would land there
is queued until the ticket is approved or closed, the ticket's own fix task excepted. The
bot keeps working; only its landings wait.

## How tasks and merge tickets finish in each delivery mode

- **`off` (default):** a bot task finishes on local `bot/<name>` and a merge ticket fast-forwards
  the project's branch to the pinned candidate (never to a moved branch tip; a
  non-fast-forward is refused). No GitHub PR is opened by sandbar.
- **`task-pr`:** a bot task's own branch is `task/<id>` and the task finishes on GitHub: after
  local checks and review pass, sandbar opens one GitHub PR per repository with changes and
  keeps the task open until all of them are merged on GitHub. While it tracks them it stays in
  `awaiting_ruling` (close_state is still empty), releases its round slot, wakes ordinary agent
  rounds on new CI failures, review feedback or conflicts, and stops touching a repository's
  branch once that repository's PR is merged. Find the PR links on the task card's PR chips, in
  the task detail's *Pull Requests* section, and in `prs` on `GET /v1/tasks/{id}` and
  `GET /v1/tasks`. After merge sandbar deletes the remote `task/<id>` branch best-effort and
  closes the task `completed`. Merge tickets cannot be opened for a `task-pr` bot
  (`merge-refused`).
- **`merge-pr`:** tasks finish onto local `bot/<name>` as in `off`; the merge ticket finishes on
  GitHub instead of local `main`. After approval sandbar opens `pr-batch/<merge_id>` PRs to
  `main` only for repositories where the pinned candidate differs from `origin/<base>`, and
  enters the same tracking loop on those branches in separate batch worktrees. Later landings
  on that bot branch still queue behind the open merge ticket. When the last batch PR merges
  externally, sandbar closes the merge ticket `completed`, emits one `landed` event, deletes
  remote batch branches best-effort, and aligns `bot/<name>` to `origin/<base>` with a merge
  commit that keeps any newer local commits. If GitHub PRs fail to publish because `origin` is
  missing or another GitHub step fails, the merge ticket reports it and waits for manual
  handling or `continue` — it never silently merges locally instead. Canceling never closes
  GitHub PRs.

`github_auto_merge` and `stacked_on` are reserved and not implemented.

`land-only` runs no verification item and writes "no checks" into the task's history. It opens
no worktree and no branch: it examines the main checkout of every repository its input lists
and commits only the checkouts that have changes, naming the skipped ones in its close. The
`land` action lists every repository the project declares, because a bot cannot know which
main checkout a person's hand edit was left in; a person's `sandbar task new --workflow
land-only` lists its home unless `--repo` names more. When the project has session turns
running it waits for them rather than refusing; the wait has a bound,
and a wait that reaches it commits nothing and closes the task `canceled`, naming who was busy.
What lands is the tree as it is when the wait ends.

`land-only` is also how an agent puts a hand fix straight onto the project's branch. When a
defect is urgent — a broken landing, a stale checkout, anything that must not wait for a bot's
queue or a merge ticket — the agent edits the main checkout by hand, opens a `land-only` task
naming that repository, and the control plane commits the edit onto the branch. Because it runs
no check, keep it for changes a verification would not cover (documents, a one-line correction,
a repair to the checkouts themselves); a change with logic in it belongs in a `quickdev` task
without an owner, which the lane runs and verifies before it lands.

A bot's own `land-only` task — `open_task` with workflow `land-only`, for a small hand edit a
verification would not cover — never writes the project's branch: the control plane commits
what the bot left uncommitted in the declared repositories' main checkouts onto `bot/<name>`
(a new branch at the declared tip, or on top of the tip the branch already has; a diff that
does not apply cleanly is skipped with the reason, nothing committed), leaves the main
checkout clean on its branch, and closes the task with a record that no checks were run. The
bot then opens the merge ticket for its branch as usual, and only a person approves it. The
main checkout's `.git` is read-only to a bot's shell, so `git commit` there fails; the commit
is the control plane's.

## The one correct way

1. Declare the workflows the project uses in `sandbar.project`; declare every verification the
   project demands once, and every workflow runs it.
2. Open a task with the workflow key when the project defines several. Without a key a
   single declared workflow is used; with several, name one.
3. Work the task where it waits: approve at `approval`, continue at `round`, `rework` and
   `rebase`. A red or blocking candidate is the developer's work, not an approval.
4. Let the control plane land, rebase and commit. A bot opens a `land-only` task for a change
   made by hand with `bot_action land`, which covers every declared repository without the bot
   naming one and lands on the project's branch; for a small hand edit of its own it opens the
   task with `open_task` and workflow `land-only`, which lands the edit onto `bot/<name>`; a
   person does the same through `sandbar task new --workflow land-only`.
5. A repository with no declared verification item lands directly; its land row and the
   history say "no verification declared for this repository", never that a check passed.
6. Work only in the repositories the task lists. A round that needs one more calls
   `repo_open` with its declared id; that is how a repository not opened at creation is
   opened. Do not assume every declared repository is checked out — it is not, by default.

## Refusals by name

- `project-file-workflows`: a workflow key has no `definition`, names one sandbar does not
  know, sets an approval point it does not know, or a limit that makes no sense.
- `no-quickdev-workflow`: a red merge candidate has no quickdev workflow to open a fix task in.
- `several-quickdev-workflows`: a red merge candidate cannot choose between several quickdev
  workflows.
- `no-land-only-workflow`: `bot_action land` where the project declares no `land-only`
  workflow.
- `landing-needs-a-person`, `landing-rebase-conflict`, `review-still-blocking`,
  `verification-still-red`: an approval where the candidate is not landable.
- `merge-nothing-ahead`, `merge-ticket-open`, `no-bot-branch`,
  `merge-refused`: the merge ticket cannot be opened as asked.

The full list is the `refusals` topic.

## A minimal example

```toml
[workflows.quickdev]
definition = "builtin.quickdev"
approve = "landing"
rework_limit = 5

[workflows.merge]
definition = "builtin.merge"
approve = "landing"

[workflows.land-only]
definition = "builtin.land-only"
```

```sh
sandbar task new --project sandbar --title "…" --desc "…" --workflow quickdev
```
