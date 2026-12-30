---
title: "verifications"
category: note
status: final
updated: 2026-12-14
tags: [guide]
---

# verifications

> The checks a project declares once; every workflow runs them and nothing lands without their
> green receipts.

## What it is

A verification item is a `[[verifications]]` entry in `sandbar.project` that puts a tool on a
scope:

```toml
[[verifications]]
id = "control-tests"
repo = "sandbar"
run = "./verify.sh"
timeout = 1200

[[verifications]]
id = "no-secrets"
tool = "builtin.no-secrets"
repo = "*"
```

- `id` names the item; receipts and rework briefs use it.
- `run` is a command, run on the host in the task's worktree, inside a sandbox profile; exit
  0 is green. `tool` is a built-in that runs inside the control plane: `builtin.no-secrets`,
  `builtin.no-comments`, `builtin.frontmatter`, `builtin.ui-events`, `builtin.process-table`,
  `builtin.mac-sandbox`. Exactly one of the two.
- `repo` is a declared repository id, or `"*"` for every repository the task changed. Without
  it the item runs for the first declared repository.
- `timeout` is seconds; absent, a command gets 540 s and a built-in keeps its own short
  default (`builtin.ui-events`, `builtin.process-table` and `builtin.mac-sandbox` each build and
  run one test suite on the host and keep the project's timeout, which is that suite's whole
  budget).
- `runtime` says where a command runs, and the host is the only place: `"host"`, or the key
  left out. `"container"` is refused when the project is loaded.
- `description` says what a check the project declares for itself (`run = ...`) rejects. It is
  required: the round opens with it, so an agent knows the rule before it writes.
- `note` says how this project applies a built-in tool, beside the `tool`. It never restates
  the rule: the tool states its own, generated from the rules it enforces. A note is refused
  on a check of the project's own, and a `description` on a built-in tool.

When sandbar accepts a project for the first time, and whenever the project's declaration
changes after that, every check the project declares for itself must carry a `description`; a
declaration that has not changed since sandbar first accepted it keeps working as it is, and
its checks appear by name alone.

Every item runs on every task that changed its repository, after the agent round and again
after a rebase; a merge ticket runs them on its rebased candidate. A repository with no
declared item lands directly, and its land row and the history say so. A built-in tool a newer
release added but this binary does not know is
`not-run` with the reason "unknown to this control plane": never green, and the landing keeps
that row. A tool that cannot run is red with the reason.

A receipt's verdict is `green`, `red` or `not-run`. A red names the item, the repository and
each finding (file, line, rule, excerpt) or the command's output tail. On a red item, or on a
blocking review finding, the developer gets a rework round with the red rows in its brief; at
the rework limit the task waits for a person. A red after a rebase, or a landing failure, keeps
the worktree and goes back to a wait instead of closing.

Three built-ins each run one test suite on the host, in the task's worktree, and are named for
what they run: `builtin.ui-events` the front-end's real-event tests, `builtin.process-table` the
tests that read the process table with `ps`, and `builtin.mac-sandbox` the tests of the command
runner under `/usr/bin/sandbox-exec`. They cannot run everywhere: the event tests and the sandbox
tests build only on the Mac, and the process-table tests need a working `ps`. On a host that is
not the Mac each item says "not run here" in a note on a green row, so it is red only where it
can run and fails. A test of one of these suites that cannot measure itself on the host it ran
on says so and is skipped, and the item's note on a green row carries its words after
`unmeasured on this host`: the suite is green, and the row says what it did not measure.

## The one correct way

1. Declare each check once, with the narrowest `repo` that makes sense and a timeout it can
   meet. The task's landing gate runs every item on every changed repository.
2. Make the command runnable in the project's checkout with no arguments and no network it
   does not need; put what it needs in the repository.
3. Read a red's receipt before acting: it names the item, the repository and the findings. A
   red is the developer's work, not something to approve past.
4. Never edit `sandbar.project` to make a red go away without changing what the check means;
   a narrowed check is how a project stops being checked.
5. A `not-run` row is not a pass. Say why it did not run, and run it where it can.

## Refusals by name

- `project-file-verifications`: the item has no id, both `run` and `tool` or neither, an empty
  `run`, uses the old `use =`, names an undeclared repository or `timeout = 0`; a check of the
  project's own carries no `description` (the refusal names every one that carries none), a
  built-in tool carries a `description` or a note that restates its rule, a check of the
  project's own carries a `note`, a `description` or `note` is empty, or an item declares
  `runtime = "container"` (there is no container: the message says to use the host).
- `verification-still-red`: approve while a declared item is red.
- `project-file-workflows`: a workflow's `approve` is not an approval point sandbar knows, or a
  limit is negative.

The full list is the `refusals` topic.

## A minimal example

```sh
# what the item runs, by hand, in the same checkout
cd .sandbar/runs/<task>/<repo> && ./verify.sh
```

```toml
[[verifications]]
id = "control-tests"
repo = "sandbar"
run = "./verify.sh"
timeout = 1200
description = "any test of the workspace that fails"

[[verifications]]
id = "frontmatter"
tool = "builtin.frontmatter"
repo = "knowledge"
note = "knowledge files live under knowledge/"
```
