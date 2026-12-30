---
title: "refusals"
category: note
status: final
updated: 2026-12-23
tags: [guide]
---

# refusals

> Every named refusal the control plane emits, who refuses it, what it means, and how to get
> past it.

## What it is

A refusal is an error answer with a name. The HTTP API answers `{"error": "<name>", "message":
"…"}`; the in-process tools answer the same name and message; the CLI prints them and exits
non-zero. The name is the stable part: a caller branches on it, and a person reads the message
for the detail.

This table is the index. It is not maintained by hand alone: a control test collects every
refusal name the control plane's source emits and fails when one is missing here, and when this
file names one the source no longer emits. Adding a refusal in the code therefore requires a
row here, and deleting one requires deleting its row.

The names below include the generic per-area refusals (`task-refused`, `project-refused`,
`store`, …): the specific rule is in the message, the name says which surface refused.

## The one correct way

1. Read the name first, the message second. The name says which surface and which rule; the
   message says which value.
2. Do not work around a refusal. Most are answered before anything is written; where one is
   not (`close`, `attachment-delete-failed`, `session-delete-failed`), the message says what
   did happen. Repeating a refusal unchanged repeats the refusal.
3. A refusal that names a person's authority (`task-owned-by-nobody`, `bot-action-needs-a-person`,
   `owner-needs-a-person`, `goal-refused`) is not a bug: ask a person.
4. A refusal that names a state (`task-closed`, `task-not-waiting-for-approval`,
   `session-ended`) means read the state and take the action that state allows.
5. A `store`, `temporal` or `git-failed` refusal is the environment, not the request: retry,
   and if it persists hand it to a person with the name and message.

## Refusals by name

| name | who refuses it | what it means | how to get past it |
|---|---|---|---|
| `attachment-delete-failed` | session attachment API | the row was removed but its file could not be deleted | the attachment is no longer listed; retry the delete, or report a full disk |
| `attachment-file-missing` | session attachment API | the row is there but its stored copy is not under the data directory | the copy was removed by hand or the disk lost it; the chat keeps the row and says the picture cannot be shown |
| `attachment-not-found` | session attachment API | the attachment id does not belong to this session | use an id from `GET /v1/sessions/{id}` |
| `attachment-refused` | session attachment API, message API | a generic attachment refusal: no name, bad media type, too many, an id not this session's | read the message and fix the upload |
| `attachment-store-failed` | session attachment API | the bytes could not be stored | retry; if it persists the data directory is full or unwritable |
| `bot-action-needs-a-person` | `bot_action` | this round was not started by a person, so it may not relay a person's authority | ask a person; a wake the bot gave itself cannot do it |
| `bot-action-not-a-bot` | `bot_action` | the calling session is not a bot | use `bot_action` only from a bot's session |
| `bot-action-refused` | `bot_action` | a generic action refusal; the message names the action and the rule | read the message and take the action that is allowed |
| `bot-lands-on-its-branch` | task creation, hand-over | a bot would own a task that lands on the project's declared branch: a standing `land-only` task handed to a bot, or a project whose declared landing branch is the bot's own | open the task from the bot's session (its `land-only` lands on `bot/<name>`), use quickdev, or leave the landing to a person |
| `bot-name-ambiguous` | bots API | the name exists in more than one project | pass `project` |
| `bot-name-taken` | bots API | a bot of that name already exists in the project | choose another name |
| `bot-not-found` | bots API | no bot of that name, in that project | check `sandbar bot list` |
| `bot-refused` | bots API | a generic bot-creation refusal: empty name, reserved `host`, a name illegal in a branch, a role that is not the project's bot role, no model | read the message and fix the field |
| `close` | task cancel path | cancel was sent but closing the task failed; reconciliation retries | wait for reconciliation, or retry the cancel |
| `diff` | task diff API | `git diff` did not run | check the worktree exists (`sandbar task keep <id>` says where) |
| `diff-failed` | task diff API | `git diff` in a repository failed | read the message; the worktree or the base commit is gone |
| `file-binary` | project file API | the file looks binary (it contains NUL bytes), so the API does not serve it as text | read it with a command in the checkout instead of the API |
| `file-not-a-picture` | project picture API | the file is not a png, jpg, gif or webp picture, so the Files tab does not draw it inline | it opens as a card; open it in its own application |
| `file-refused` | project file API | a generic file refusal: no `repo`, no `path`, a repository not declared, a path not readable | pass `repo` and `path` as `GET /v1/projects/{id}/files` lists them |
| `file-too-large` | project file API | the file is over 1 MiB | read it with a command in the checkout instead of the API |
| `gateway-unreachable` | control plane model catalogue | the gateway could not be asked for its models | `sandbar up`; `sandbar doctor` names which check failed |
| `git-failed` | project status API | `git status` failed in the checkout | the directory is gone or is not a checkout |
| `goal-refused` | bot goal API, `bot_action set_goal` | a goal change a person did not make, or one that cannot be recorded | a person sets or clears it; a bot may ask |
| `guide-topic-unknown` | guide route, CLI, tool | no guide topic of that name | call with no topic for the index, or one of those listed in the message |
| `history` | `POST /v1/tasks/{id}/stop` and the stop step inside cancel (`stop_round`), `POST /v1/tasks/{id}/cancel` | the task's run directory could not be located, so its history cannot be written or its stop marker placed | check the project's workspace and the history location still exist and are readable; then retry |
| `history-repository` | project load | `history_as_knowledge.repo` is not a checked-out repository with commits | point it at a repository under the workspace |
| `knowledge-refused` | project knowledge API | a knowledge entry could not be read | fix its path or permissions |
| `landing-needs-a-person` | `bot_action approve` by a bot | the task lands nowhere: it has no worktree and no branch | a person decides how that task ends |
| `landing-rebase-conflict` | `POST /v1/tasks/{id}/approve` | the landing's rebase conflicted, so nothing can land through it | `continue` starts the resolution round; then approve |
| `merge-not-found` | merges API | no merge ticket with that id | check `sandbar merge list` |
| `merge-nothing-ahead` | `bot_action open_merge_ticket` | the branch has nothing the project's branch lacks | wait for work to land on the branch |
| `merge-refused` | merge creation | a generic merge refusal, such as a repository with no such branch | read the message |
| `merge-ticket-needs-a-person` | `bot_action` on a merge ticket | a bot approved, rejected or cancelled a ticket, or the ticket is a person's now | a bot has `continue`, `resolve_rebase` and `hand_over`; only a person approves |
| `merge-ticket-not-your-branch` | `bot_action open_merge_ticket` | the named branch is not the bot's own | a bot opens only `bot/<its name>` |
| `merge-ticket-open` | `bot_action open_merge_ticket` | a merge ticket for the branch is already open | a person decides that one |
| `merge-ticket-owned-by-another-bot` | `bot_action` on a merge ticket | the ticket belongs to another bot | keep only your own ticket |
| `merge-ticket-owner-is-its-branch` | task ownership change | a merge ticket was handed to a bot | a ticket stays with the bot whose branch it is, and only a person holds it; open a ticket per branch |
| `merge-ticket-reopened-by-merge-new` | `POST /v1/tasks/{id}/reopen` | a merge ticket is reopened by opening a new ticket, not by reopen | `sandbar merge new --project <id> --owner <bot>` |
| `model-cannot-see-images` | session message API | an image was attached to a model that does not see images | use a model the catalogue marks `vision`, or remove the image |
| `no-bot-branch` | `bot_action open_merge_ticket` | the bot has no `bot/<name>` branch in any repository | land work on the branch first |
| `no-land-only-workflow` | `bot_action land` | the project declares no land-only workflow | declare one, or open the task by hand |
| `no-quickdev-workflow` | merge fix path | a red merge candidate has no quickdev workflow to open a fix task in | declare a quickdev workflow |
| `no-round-running` | `POST /v1/tasks/{id}/stop` | no agent or review round is running | `cancel` closes the task |
| `note-blank` | `POST /v1/tasks/{id}/notes` | a note with no sentence | write a sentence |
| `owner-needs-a-person` | task ownership change | a bot tried to hand a task to, or take it from, someone | only a person changes ownership |
| `path-outside-project` | project file API | the path leaves the project | use a path under the workspace |
| `path-outside-repository` | project file API | the path leaves its repository | keep the path inside the repository |
| `path-under-sandbar` | project file API | the path is under `.sandbar/`, which is never served | read the worktree with a command instead |
| `permission-invalid` | session create and change | the permission is outside the session vocabulary | use `read-only`, `workspace-write` or `full-access` |
| `project-cancel-failed` | project removal | removal found open tasks it could not cancel | retry; check the tasks it named |
| `project-file-bots` | project load | a `[bots]` limit is zero or negative where it must be positive | give a positive number |
| `project-file-fields` | project load | a required field is missing or of the wrong type | read the message and fix the field |
| `project-file-history` | project load | `history_as_knowledge` has no usable repo or path, or the path leaves the repository | use a directory name and a path inside it |
| `project-file-knowledges` | project load | a knowledge entry has no id or no path | give both |
| `project-file-name` | project load | the project name is empty or has characters outside letters, digits, `-`, `_`, `.` | rename the project |
| `project-file-parse` | project load | the file is not valid TOML | fix the syntax |
| `project-file-read` | project load | the file cannot be read | fix its path or permissions |
| `project-file-repositories` | project load | no repositories, or one with a bad id, a duplicate id, no branch, or an unknown mode | fix the `[[repositories]]` entry |
| `project-file-roles` | project load | a role entry is missing a required field, names an unknown agent or permission, or a role of its own names no prompt | read the message and fix the role |
| `project-file-sessions` | project load | `[sessions] permission` is not a session permission, or `bot_role` is empty | fix the `[sessions]` entry |
| `project-file-verifications` | project load | an item has no id, both `run` and `tool` or neither, an empty command, the old `use =`, an undeclared repo, `timeout = 0`, or `runtime = "container"` (there is no container: a command runs on the host) | fix the item; for a container one, drop `runtime` or write `"host"` |
| `project-file-version` | project load | the file's `version` is not 1 | write `version = 1` |
| `project-file-workflows` | project load | a workflow has no definition, an unknown definition or approval point, or a negative limit | fix the workflow |
| `project-has-open-tasks` | project removal | the project still has open tasks | close or cancel them, or pass `--force` |
| `project-include` | project load | the root file's `include` is not an array of paths, is empty, is absolute, missing, outside the workspace, a directory, or names a file twice | fix the include list |
| `project-link` | project load | `sandbar.project` is missing, neither a link nor a file, a dangling link, a link outside the workspace, or a real file without `include` | link it into a repository or give the real root file an include list |
| `project-not-found` | projects API | no project is registered under that id | `sandbar project add <workspace>` |
| `project-override` | project load | the untracked root file tried to set anything but a role's model, thinking and fallback | move the key into the tracked declaration |
| `project-refused` | projects API | a generic project load or creation refusal; the message names the rule | read the message |
| `project-rename` | projects API | the workspace now declares another project name | register the new name and remove the old one |
| `queue-refused` | session queue API | a message held for the session has no words, or the order sent is not the messages the session holds, once each | give the message its words, or delete it to take it back; send every held id once |
| `queue-row-missing` | session queue API (`404`) | the session no longer holds that queued message: it was sent or discarded since; the answer carries the queue as it stands | take the queue in the answer as it is; nothing is posted |
| `rebase-not-read` | `bot_action resolve_rebase` | the task's worktree cannot be read | check the worktree exists and is readable |
| `rebase-on-another-branch` | `bot_action resolve_rebase` | the rebase under way moves a branch that is not the task's landing branch | finish the rebase of your own branch; a person handles the other |
| `rebase-paths-left` | `bot_action resolve_rebase` | unmerged paths are still in the worktree | the bot resolves them and stages them itself with `git add <those files>`, then calls it again |
| `repo-not-in-project` | task creation, `repo_open`, task diff API | the named repository is not declared in the project | name a declared id; the message lists them |
| `repo-not-in-task` | task diff API | the task has no worktree for that repository | name a repository the task changed |
| `repository-checkout` | project load | a declared repository is not checked out at its directory | check it out under the workspace |
| `repository-git` | project load | the directory is not a git repository or has no commits | initialise it or point at the right directory |
| `review-still-blocking` | `POST /v1/tasks/{id}/approve` | the review still has a blocking finding | `continue` for another rework round, or `reject` |
| `root-not-a-repository` | project status API | the project root is not a git checkout | ask for a repository's status with `repo=<id>` |
| `session-busy` | session message API, `DELETE /v1/sessions/{id}`, `POST /v1/sessions/{id}/reopen` | a turn of this session is already running, or is still stopping after the session ended | wait for it, or `stop` it; a delete refused this way goes through a moment later, and a reopen once the turn has ended |
| `session-cursor-invalid` | sessions API | `before=` names a message that is not in this session | use the `cursor` of the page you hold |
| `session-delete-failed` | sessions API (`DELETE /v1/sessions/{id}`) | the session was ended, but a file of it or its row could not be removed; the message says which | the session stays in the list; free the file and delete again |
| `session-ended` | sessions API | the session has ended | open a new session |
| `session-model-missing` | session message API | the session has no model | set one with `PATCH /v1/sessions/{id}` or `sandbar session model <id> <model>` |
| `session-not-a-bot` | `POST /v1/sessions/{id}/reopen` | the session is not a bot's: in this version only a bot's session is reopened, and a person's own session is not | open a new session for your own conversation; a bot's session is reopened from its `Reopen` action or by this call |
| `session-queue` | session queue API | the session's queued messages could not be read or written (HTTP 500); a queue this version cannot read is left as it is | retry; if it persists the data directory is full or unwritable: hand the name and message to a person |
| `session-not-found` | sessions API | no session with that id | check `sandbar session list` |
| `session-refused` | sessions API | a generic session refusal; the message names the field | read the message |
| `session-reopen-failed` | `POST /v1/sessions/{id}/reopen` | the session was not reopened: its hand-over turn could not run, or its successor could not be opened; the message says which; the session stays open | read the message; the session and its goal are as they were |
| `session-title-invalid` | session create and rename | the title is empty or too long | give a short non-empty title |
| `session-title-taken` | session create and rename | another open session has that title | choose another |
| `session-token-ended` | `/v1/agent/*` | the token belongs to an ended session | open a new session and use its token |
| `session-token-invalid` | `/v1/agent/*` | the token is unknown | use the token the session was created with |
| `session-token-missing` | `/v1/agent/*` | no `Authorization: Bearer <token>` header | send the session's token |
| `session-token-refused` | the rest of the API | a session token was used outside `/v1/agent/tasks`, the one place it may go | approving, rejecting, cancelling and stopping are asked without a token: a bot signs and cancels a task it owns through `bot_action` in its own session, a person through the API or the window |
| `session-transcript` | sessions API | the session's transcript could not be created or read | check the data directory and report if it persists |
| `settings-need-a-person` | `PATCH /v1/settings` | the change named an actor that is not `host` (`X-Sandbar-Actor`, or the CLI's `--as`): the settings are a person's to change, so no bot can turn a setting on | change the settings from the window, or from the CLI without `--as` or with `--as host`; nothing was changed |
| `settings-refused` | `PATCH /v1/settings` | a setting was named that does not exist, or a value cannot be kept: the reopen switch or the merge-approval switch is not `true` or `false`, or the reopen threshold is not a whole number of tokens from 1 up | read the message; nothing was changed |
| `several-quickdev-workflows` | merge fix path | the project declares several quickdev workflows, so a fix task cannot choose | leave one quickdev workflow declared |
| `spec-files` | task creation | a `--spec-file` is not a relative path under the workspace | pass a path under the workspace |
| `stop` | `POST /v1/tasks/{id}/stop` | the task has no run directory to stop | `cancel` closes the task |
| `store` | the control plane itself | one of its database operations failed (HTTP 500) | retry; if it persists, hand the name and message to a person |
| `subscription-not-found` | subscriptions API | no subscription with that id | check `GET /v1/sessions/{id}/subscriptions` |
| `subscription-owned-by-another-session` | subscriptions API | the subscription belongs to another session | use the session's own subscription |
| `subscription-refused` | subscriptions API | a generic subscription refusal: bad source, no prompt, a bot naming another session, above the count, expiry or interval floor | read the message and fix the subscription |
| `task-already-decided` | task decision API | another decision for this wait arrived first | read the task's state; the first decision stands |
| `task-closed` | task API | the task is closed | `reopen` opens a new task carrying its subject |
| `task-in-another-project` | `bot_action take_task` | the task belongs to another project | a bot takes only its own project's tasks |
| `task-not-found` | task API | no task with that id | check `sandbar task list` |
| `task-not-mid-rebase` | `bot_action resolve_rebase` | no rebase is under way for that task | a rebase is finished here, never started; `continue` starts a round |
| `task-not-reviewed` | `POST /v1/tasks/{id}/approve` | the round stopped before any review | `continue` or `reject` |
| `task-not-queued` | `POST /v1/tasks/{id}/front`, `sandbar task front`, `bot_action front` | the task is not waiting in a round queue: a round runs or waits, it has not started, it waits for its merge ticket | only a queued task moves to the front; read the task's state and take that state's action |
| `task-not-started` | task decision API | the task has no workflow run yet | wait for it to start |
| `task-not-stopped` | `POST /v1/tasks/{id}/continue` | the task is not stopped at a round; a clean review waits for approve | approve it, or reject it |
| `task-not-waiting-for-approval` | approve and reject where the wait does not take the decision, `continue` while a round or verification still runs, a bot's own approve (`bot_sign_refusal`) | the task is not at a wait this decision takes, or its work is still running | read `waiting_for` and take that wait's decision; wait for the running step to stop; a bot signs only at a wait it did not sign itself |
| `task-open` | `POST /v1/tasks/{id}/reopen` | reopen is for a closed task | `continue`, `reject` or `cancel` the open one |
| `task-owned-by-another-bot` | task API, `bot_action` | the task belongs to another bot | a bot acts only on its own tasks |
| `task-owned-by-nobody` | task API, `bot_action` | the task is a person's | ask a person; only a person acts on it |
| `task-refused` | task creation and mutation | a generic task refusal: no title, a merge workflow opened as a task, a missing spec file, a role with no model | read the message and fix the request |
| `temporal` | task API | a Temporal client call failed | retry; if it persists check that `up` is running and Temporal is healthy |
| `thinking-invalid` | session create and change | the thinking level is not one of `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | use a level |
| `unknown-bot` | task creation and assignment, `--as` | the named bot is not in the project; a person's task takes no `--as` | name a bot the project has, or drop `--as` for a person |
| `unknown-model` | session create and change | the model is not one the gateway lists | use a model `GET /v1/models` names |
| `verification-still-red` | `POST /v1/tasks/{id}/approve` | a declared verification is still red | `continue` for a rework round; then approve |
| `workspace` | `POST /v1/tasks/{id}/cancel`, project load | the task's workspace, or the workspace the project is loaded from, could not be located | check the path still exists and is readable; re-register the project with `sandbar project add <workspace>` |
| `worktree-gone` | task diff API | the worktree is gone and nothing was landed | there is no diff; the task kept no work |

## A minimal example

```sh
curl -s -o - -w '\n%{http_code}\n' localhost:8790/v1/guide/nope
# {"error":"guide-topic-unknown","message":"guide topic \"nope\" does not exist; the topics are …"}
# 404
```

```json
{"error": "task-owned-by-nobody",
 "message": "task 261208-abCD is owned by nobody; nightwatch may not approve it"}
```

The way past the second one is not a retry: only a person approves a task nobody owns.
