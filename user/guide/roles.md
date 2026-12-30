---
title: "roles"
category: note
status: final
updated: 2026-12-10
tags: [guide]
---

# roles

> Who does what: a `[roles.<id>]` entry in the project file, or one of sandbar's four built-in
> role ids and the prompt compiled into the binary.

## What it is

A role declares the agent, model, thinking level, fallback chain, permission and prompt that
one kind of round runs with. Roles live in `sandbar.project` (tracked, reviewed, landed):

```toml
[roles.developer]
prompt = "roles/developer.md"
agent = "pi"
model = "glm-5.4"
thinking = "high"
fallback = ["deepseek-v4-flash", "deepseek-v4-pro"]
permission = "workspace-write"
```

`agent` is the only agent sandbar knows today (`pi`); a role's `permission` is
`read-only`, `workspace-write` or `extended`, while a session's is `read-only`,
`workspace-write` or `full-access` (a session whose role says `extended` runs
`workspace-write`); `fallback` is an ordered list of route names, at most three. `prompt` is a path relative to the
file that declared the role; when it is absent, a built-in role id gets the default prompt
compiled into the binary (`agent/roles/default/<id>.md`).

Four role ids are built in: `assistant` (a person's chat), `bot` (the bot role), `developer`
(a task's implementer) and `reviewer` (a read-only judge of a task's change). A project may
declare any of them to override a field, and may declare roles of its own — a non-built-in id
must name its own prompt, agent, model and permission.

`[sessions] role` is the role a new session uses when the request names none. `[sessions]
bot_role` is the role a bot is created with (default `bot`); a bot created with any other role
is refused. `[sessions] permission` is the permission a session's turns run under when the
request names none (default: the role's own, else `workspace-write`).

A task always runs as the project's `developer` role; its review runs as `reviewer`. When the
project declares no `reviewer`, the review is skipped and the history says "no reviewer role;
not reviewed". A `reviewer` entry usually says `read-only`, and the reviewer round's tools are
read-only in any case: it never edits the worktree it judges. To test a hypothesis it asks
the `experiment` tool for a throwaway writable copy of the changed worktrees at the commit
under review, edits and runs the project's own checks there, and the copy goes when the
round ends.

## The one correct way

1. Declare a role in `sandbar.project` with a prompt file in the same repository, so the
   prompt is reviewed with the code that uses it.
2. Give a task's `developer` role a model and a permission; give the `reviewer` role
   `read-only`.
3. Set `[sessions] role` to the role a person's chat uses, and `[sessions] bot_role` to the
   role bots are created with (usually `bot`, whose default prompt is the bot discipline).
4. Point a bot's role at the prompt that says how it decides, signs and lands — the project's
   `knowledge/roles/bot.md` in this workspace.
5. In conversation, a person's message may relay a person's authority to `bot_action`; a wake
   a bot gave itself may not. The role prompt says when, the control plane enforces who
   started the round.

## Refusals by name

- `project-file-roles`: a role entry is missing `agent`, `model` or `permission`, names an
  unknown agent or permission, has an empty field, or a non-built-in id names no prompt.
- `project-file-sessions`: `[sessions] permission` is not a session permission, or
  `bot_role` is empty.
- `project-override`: the untracked root file tried to set anything but a role's model,
  thinking level and fallback.
- `permission-invalid`: a session was asked for a permission outside the session vocabulary.
- `thinking-invalid`: a role or session asked for a thinking level that is not one of `off`,
  `minimal`, `low`, `medium`, `high`, `xhigh`, `max`.
- `unknown-model`: the named model is not one the gateway serves.
- `bot-refused`: a bot was created with a role that is not the project's `bot_role`.

The full list is the `refusals` topic.

## A minimal example

```toml
[sessions]
role = "assistant"
bot_role = "nightwatch"
permission = "workspace-write"

[roles.developer]
prompt = "roles/developer.md"
agent = "pi"
model = "glm-5.4"
permission = "workspace-write"

[roles.reviewer]
agent = "pi"
model = "deepseek-v4-flash"
permission = "read-only"

[roles.nightwatch]
prompt = "roles/bot.md"
agent = "pi"
model = "deepseek-v4-flash"
permission = "workspace-write"
```
