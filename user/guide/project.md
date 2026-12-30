---
title: "project"
category: note
status: final
updated: 2026-12-11
tags: [guide]
---

# project

> The workspace's `sandbar.project`: the one file that declares the repositories, roles,
> workflows, verifications, knowledge and history of a project.

## What it is

`sandbar.project` sits at the workspace root and is read every time the project is loaded. It
has one of two shapes:

- a **link** into one of the project's repositories (`ln -s knowledge/sandbar.project
  sandbar.project`), so the declaration is tracked and reviewed like code; or
- a **real file** at the workspace root with `include = ["<repo>/sandbar.project", ...]` and,
  optionally, a role's `model`, `thinking` and `fallback`. This root file is untracked and
  unreviewed, so it may set only those three things per role and nothing else: it cannot
  declare repositories, workflows, verifications, permissions or prompts, because narrowing a
  check or widening a sandbox from an unreviewed file would be a way around the rules.

The tracked declaration may set:

| key | what it declares |
|---|---|
| `version` | `1`; any other version is refused |
| `name` | the project id, letters, digits, `-`, `_`, `.` |
| `[[repositories]]` | `id`, `branch`, `mode` (`fast-forward` or `merge-request`) |
| `[workflows.<key>]` | `definition` (`builtin.quickdev`, `builtin.land-only`, `builtin.merge`), `approve = "landing"`, `rework_limit`, timeouts, stall windows, cost notice points |
| `[[verifications]]` | `id`, `run` or `tool`, `repo` (or `"*"`), `timeout`, `description` (what a check of the project's own rejects; required), `note` (how the project applies a built-in tool; never the rule) |
| `[roles.<id>]` | `prompt`, `agent`, `model`, `thinking`, `fallback`, `permission` |
| `[sessions]` | `role`, `bot_role`, `permission` |
| `[bots]` | `max_subscriptions`, `expiry_days`, `max_running_tasks`, `min_interval_s` (`daily_budget_tokens` is accepted and ignored: no daily ceiling is enforced) |
| `[[knowledges]]` | `id`, `path` relative to this file |
| `[history_as_knowledge]` | `repo` (a directory in the workspace) and `path` relative to it |

Includes are relative to the workspace root, must exist, must stay inside the workspace, and
may not name the same file twice. Loading refuses with a named check and the field at fault;
`GET /v1/projects/{id}` returns the merged declaration together with its `commit` and the
`overrides` list: for each file an include added beyond the first, its repository, commit and
the keys it contributed, so "the declaration is that commit" is checkable.

## The one correct way

1. Keep the tracked declaration in a repository (`knowledge/sandbar.project` here) and link
   the workspace root at it. A workspace whose root file is real and untracked may only
   override a role's model, thinking level and fallback chain.
2. Declare every repository the project changes, with the branch work lands on.
3. Declare verifications once; every workflow runs every item on every changed repository.
4. Declare roles with prompts in the same repository, and set `[sessions] role`/`bot_role`.
5. Keep `[[knowledges]]` and `history_as_knowledge` inside the workspace; they are read, never
   landed on.
6. Register the workspace once (`sandbar project add <workspace>`); after that the project id
   is what every command names. Editing the file is enough for the next load; no restart.

## Refusals by name

- `project-file-parse`, `project-file-fields`, `project-file-read`: not TOML, a missing or
  mistyped field, or the file cannot be read.
- `project-file-version`, `project-file-name`, `project-file-repositories`,
  `project-file-workflows`, `project-file-verifications`, `project-file-knowledges`,
  `project-file-sessions`, `project-file-bots`, `project-file-history`,
  `project-file-roles`: a field in that table breaks its rule; the message names the entry.
- `project-include`, `project-link`, `project-override`: the root file's shape, an include
  that is absolute, missing, outside the workspace, a directory or named twice, a link that
  dangles or leaves the workspace, or a key the untracked root file may not set.
- `workspace`, `repository-checkout`, `repository-git`, `history-repository`: the workspace
  directory, a repository's checkout or git state, or the history repository is not usable.
- `project-not-found`, `project-refused`, `project-rename`: the registered project does not
  exist, fails to load, or its workspace now declares another name.
- `project-has-open-tasks`, `project-cancel-failed`: a removal while tasks are open, or a
  cancellation that failed during it.
- `spec-files`: a task's `--spec-file` is not a relative path under the workspace.

The full list is the `refusals` topic.

## A minimal example

```toml
version = 1
name = "acme"

[[repositories]]
id = "acme"
branch = "main"
mode = "fast-forward"

[[repositories]]
id = "acme-docs"
branch = "main"
mode = "fast-forward"

[workflows.quickdev]
definition = "builtin.quickdev"
approve = "landing"

[[verifications]]
id = "tests"
repo = "acme"
run = "./verify.sh"
timeout = 1200

[[knowledges]]
id = "specs"
path = "specs"

[history_as_knowledge]
repo = "acme-docs"
path = "history"
```
