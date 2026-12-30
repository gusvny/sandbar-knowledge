---
title: "sessions"
category: note
status: final
updated: 2026-12-22
tags: [guide]
---

# sessions

> A conversation with a role in the project's checkouts, woken by a person's message or by a
> subscription.

## What it is

A session is a conversation with one role in one project. Create it with
`POST /v1/sessions {project, role?, model?, title?, thinking?, permission?}` or
`sandbar session new --project <id> [--role <role>] [--model <id>]`. Its model defaults to the
role's model and must be one the gateway lists; its title is unique among open sessions or a
generated name; its permission is the request's, else `[sessions] permission`, else the
role's, else `workspace-write`.

A **turn** is one message and the answer it produces: `POST /v1/sessions/{id}/messages` streams
the answer as SSE. One turn runs per session at a time. A message that arrives while a turn
runs is **steered** into that turn (202 `steered`), not queued as a second turn; the turn must
answer every person's message, including the one a steer arrived during. `stop` aborts the
running turn; `end` closes the session and its subscriptions. A session token, issued at
creation, may call `/v1/agent/tasks` and nothing else; people approve, reject, cancel and stop.

The messages a person types while a turn runs and no turn has taken yet are the session's
**queue** (`/v1/sessions/{id}/queue`): the control plane holds them, with the time each was
queued, so a window that is reloaded, closed or opened a second time finds the same waiting
messages. A window posts them one at a time, top first; when a turn ends with messages waiting,
the person is asked to send them as a new turn or to discard them, and nothing is dropped
without that choice.

A chat carries **files** both ways. A person attaches images to a message; a bot hands files
to the chat with the `send` tool (`paths`, relative to the session's working directory or
absolute, an optional `note`; at most eight per call, a picture at most 20 MB and any other file
at most 200 MB). The control plane copies each file under the session's attachment directory
and keeps a row for it (`from: assistant`), so the copy outlives the checkout it came from; a
path under `SANDBAR_HOME/secrets` is refused by name, and so is a path that is not a regular
readable file. The chat shows pictures (png, jpg, gif, webp) as thumbnails that open a picture
view and other files as a card with *Open*, *Reveal in Finder*, *Copy path* and *Save as…*; the
receipt names what was sent and what was refused. Clicking a file in the rail's *Files* tab
opens it in the centre: text, markdown and code as text, a picture inline, anything else as
the same card.

**End** and **Delete** are two different acts. *End* (`POST /v1/sessions/{id}/end`: the
front-end's *End session*, or `sandbar session end <id>`) stops a running turn, closes the
session's subscriptions and revokes its token. What was said stays: the conversation, its
messages and its attachments are kept, and so is the session; an ended bot remains in the
list, saying `ended`. *Delete* (`DELETE /v1/sessions/{id}`: the front-end's *Delete* on an
ended session, which asks first) ends the session if it is still open, then removes its
transcript, its attachments and its messages for good, and it leaves the list of every window.
Nothing brings a deleted session back. A file that cannot be removed is refused by name
(`session-delete-failed`): the message says which file, and the session stays in the list. A
task the session opened is not deleted with it.

**Reopen** (`POST /v1/sessions/{id}/reopen`: the front-end's *Reopen* on a bot's session) is a
person's call on a bot's session in which no turn runs. It asks the session for its hand-over —
one turn whose answer is all the next session starts from — then opens the successor with that
hand-over and the same bot, model and goal, moves the subscriptions to it, and answers the
successor's id; the hand-over request says that a person reopened it. The control plane
reopens a bot's session on its own only while the `bot_auto_reopen` setting is on (the `bots`
topic). A person's own session is not reopened (`session-not-a-bot`), one with a turn running
answers `session-busy`, and a bot's session token cannot call it.

A session turn keeps a reserve below the model's hard context limit, so the one call a model
gets to trim its own context (`context_edit`) is always a legal request. A trim changes the
prompt prefix and pays one full-price provider cache write; the edit's row states the tokens
before and after and that cost. The cache-key decision itself is in the `gateway` topic: the
engine relies on the provider's prefix heuristic rather than sending a session key.

A **wake** is a round the scheduler starts in a session without a person's message. It comes
from the control plane itself when a bot's own task waits for it (below), or from a
**subscription**: a row `{source, condition, prompt}` on the session, which may be a time
source (`delay`, `at`, `daily`, `interval`) or a task source. A task source names exactly one
of three events:

| event | fires when |
|---|---|
| `waiting` | a watched task is waiting for a person's decision (approval, a stopped round, rework, rebase) |
| `verification_red` | a `verify:` row of a watched task ends red |
| `landed` | a `land:` row of a watched task ends, green or failed, or a merge ticket's `merge` row ends green (a merge row that fails is not a landing) |

`owned_only` defaults to true: a bot watches its own tasks unless the subscription says
otherwise. The prompt is the one line the wake-up round gets. A time subscription expires after
seven days unless it names an expiry, a one-shot deletes itself after firing, and a session
that ends closes its subscriptions. A bot may create subscriptions only on its own session,
and not one that fires more often than the project's floor (default 300 s).

A bot tends its tasks by default, with no subscription of its own: when a task with an owner
comes to wait for the owner — its round stopped, the rework limit, a rebase conflict, the
waits `continue` is the way on at — the control plane wakes the owner's session on its next
tick and keeps waking it while the wait stands; the first wake is not held back by a turn
the bot had before the wait. A busy session has the wake queued for the next tick that finds
it free; a bot without a live session is opened one as a time wake's is — only while
`bot_auto_reopen` is on, by the rule the `bots` topic gives. A wake that found
the task still waiting after the bot's last round is repeated with a backoff — a minute, then
doubling each time to an hour — and a turn the bot starts by another route (a person's
message, a subscription) starts that count over. Nothing is delivered for a task with no
owner (the lane runs it), for another bot's task, or for a wait that is a person's: the landing
approval, and on a merge ticket every wait but its rebase conflict. Making a bot creates no
subscription; `waiting`, `verification_red` and `landed` stay events a bot or a person
subscribes to by hand, and a subscription made by hand is never touched.

The scheduler guards the wake-ups: a busy session coalesces its fires into one later round that
says how many there were; a missed time subscription fires late once when it is less than ten
minutes late and is otherwise recorded as missed; a task event that happened while the control
plane was down is recorded as missed, never fired. A bot may have at most three of its
tasks running at once (the project's `[bots] max_running_tasks`); a wake-up that would exceed
it is owed, not lost, and fires when a slot frees. The old daily token ceiling is retired:
`[bots] daily_budget_tokens` is accepted and ignored, and no round stops for a day's spend.

A wake is **not** a person's message: a round the bot woke itself with may not relay a person's
authority through `bot_action`, and `set_goal`, `take_task`, `give_task_back` and `land` are
refused there by name. A wake is not a cancellation: it is added work under the same hard
lines, not a reason to drop what the last round did. A wake is not a new session or a new task:
it is one round in the same session, and a coalesced wake stands for several wakes and is one
round. The one exception is a reopening: while `bot_auto_reopen` is on, a wake whose session's
last model call reached `bot_reopen_at_tokens`, or whose goal was set again, is delivered to the
successor the hand-over opens (the `bots` topic); with the setting off that never happens.

## The one correct way

1. A person talks to a session; a bot is woken for its own waiting tasks by the control plane,
   and by its subscriptions for the rest. The turn machinery is the same, and so are the tools.
2. When you wake, read the one line the wake gives you and take the task it names: continue a
   stopped round, open the merge ticket, or hand the task to a person with the reason.
3. Answer every person message a turn received, including a steer, before the round ends.
4. Create a subscription with the smallest prompt that names the work, an event that means
   that work is ready, and `owned_only` unless a person's tasks are the point.
5. A wake that finds nothing to do says so in one line; it does not widen its scope to find
   something.
6. End a session you are done talking to: its token is revoked and what was said stays. Delete
   an ended session only when its conversation may go for good.

## Refusals by name

- `session-not-found`, `session-ended`: no such session, or it has ended.
- `session-busy`: a turn is already running; wait or stop it.
- `session-delete-failed`: the session was ended, but a file of it, or its row, could not be
  removed; the message says which, and the session stays in the list.
- `session-model-missing`: send a message before a model is set.
- `session-refused`: the generic session refusal; the message names the field.
- `session-title-invalid`, `session-title-taken`: the title is empty, too long, or used by
  another open session.
- `session-token-missing`, `session-token-invalid`, `session-token-ended`,
  `session-token-refused`: the bearer token is absent, unknown, ended, or used on a
  non-agent route.
- `session-transcript`: the transcript file could not be created or read.
- `session-not-a-bot`: a reopen was asked of a session that is not a bot's.
- `session-reopen-failed`: the session was not reopened; its hand-over could not run, and the
  session stays as it was.
- `subscription-not-found`, `subscription-owned-by-another-session`, `subscription-refused`:
  the subscription does not exist, belongs to another session, or breaks a creation rule.
- `model-cannot-see-images`: an image was attached to a model the gateway does not mark as
  seeing images.
- `thinking-invalid`, `unknown-model`, `permission-invalid`: the session was asked for a value
  outside the vocabulary.

The full list is the `refusals` topic.

## A minimal example

```sh
sandbar session new --project sandbar --role assistant --title "night watch"
sandbar session say <id> "what waits for me?"
sandbar session end <id>
# a bot's session starts over from its hand-over; the answer is the successor
curl -s -X POST localhost:8790/v1/sessions/<bot-session-id>/reopen
# the subscription is the `subscribe` tool or the API on the port `sandbar status` prints
curl -s -X POST localhost:8790/v1/sessions/<id>/subscriptions -d '{
  "source": {"kind": "task"},
  "condition": {"event": "waiting", "owned_only": true},
  "prompt": "a task of yours waits; read its line and take it"
}'
```
