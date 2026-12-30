---
title: "models"
category: note
status: final
updated: 2026-12-10
tags: [guide]
---

# models

> Which model a round or a turn runs on: the five places one is chosen, the order between
> them, and how to change one without touching the tracked declaration.

## What it is

A model is a route the gateway serves. `GET /v1/models` lists each provider's route as
`provider/model` (`zai-coding-cn-b/glm-5.4`) and each model name once bare; a route that is out of
quota carries `exhausted_until` and, when the provider stated one, `exhausted_reset_at`. A bare
name goes to the first provider whose list carries it; `provider/model` picks the account, so one
model on two accounts is two routes with two quotas. Both forms are legal wherever a model is
named. Which account a bare name landed on is a field only the gateway's own proxy adds —
`resolves_to` on a bare entry, `owned_by` on every entry; the control plane's `GET /v1/models`
answers each route's facts and its marks and carries no such field, so read the proxy's answer
when the account matters.

Five places choose one:

| place | how it is set | what it decides |
|---|---|---|
| a task's `model_overrides` | `POST /v1/tasks`, the body's `model_overrides`: `{"developer": "x"}`, `{"developer": {"model": "x"}}`, `{"model": "x"}` or a bare `"x"` | that task's `developer` round, and never `reviewer` |
| a session's own model | `sandbar session new --model <id>`, then `sandbar session model <id> [<new-model>]` | that session's turns |
| the untracked root `sandbar.project` | a real file at the workspace root: `include = [...]` plus `[roles.<id>]` with `model` (required), `thinking` and `fallback`, and nothing else | the same keys of the tracked declaration |
| the tracked project file | `[roles.<id>]` in `knowledge/sandbar.project` in this project | every task, session and bot the project opens |
| `sandbar bot new --model` | `sandbar bot new --project <id> --model <id> --name <name>` | that bot's session turns, and the round that resolves its merge ticket's rebase conflict |

`sandbar task new` has no `--model` and the `open_task` tool takes none, so a task's override is
an API call. `{"model": "x"}` and the bare `"x"` name no role, so they apply to the task's own
role (`developer`) however the table is keyed. Neither form reaches the review: the developer
round is followed by a review round run as the project's `reviewer` role (skipped when the
project declares none), and that role's model comes from the files alone — no override, keyed or
role-less, moves a reviewer.

The order is a task's override, then a session's own model, then the root file, then the tracked
file, and it holds key by key: the root file's `model` replaces the tracked `model` and leaves
`prompt`, `agent`, `permission` and the keys it does not name alone, and an override that names
`developer` leaves the `reviewer` entry as the files declare it.

None of these is a live lookup. `POST /v1/tasks` reads the merged declaration once, and the
model and the chain it picked travel with that task's run; a session's row is written when the
session is created, or by `sandbar session model`. Changing a file therefore moves the next
task, session or bot, not one that is already open: an open task moves only along the chain it
was opened with, and an open session moves with `sandbar session model <id> <new-model>`.

## The one correct way

1. Read the catalogue first: `GET /v1/models` on the control plane (port 8790, `sandbar status`
   prints it) or on the gateway's proxy; the proxy's answer is the one that says which provider a
   bare name resolves to. An `exhausted_until` marks one route, not the model — the same model on
   another account is another route and may still answer. Against a route you mean to use,
   `sandbar check --model <id>` sends three small live requests and exits non-zero when one fails.
2. Change the model where the work is, not where a file happens to be: work that has not
   started — the root file (the whole role, at once) or a task's `model_overrides` (one task);
   a session or a bot already open — `sandbar session model <id> <new-model>`; a new bot —
   `sandbar bot new --model`.
3. Expect the change at the next round boundary and nowhere earlier. A running round keeps the
   model it started with; the session row keeps the model it declares (a move along a fallback
   never rewrites it); each assistant message keeps the model that answered it. Nothing is
   re-sent to a second model inside a round: the round's tool calls already ran on this machine
   and the transcript must keep who said what.
4. Let `fallback` make the automatic move, and keep it to what you can check. `fallback` is an
   ordered list of at most three route names, consulted at the start of every task and review
   round: an entry the gateway does not serve is passed over, an entry marked out of quota is
   passed over, and the first entry left runs. A route whose calls kept breaking — a timeout, a
   dropped connection — is marked the same way, but later: the mark is written only once the
   task's count of interrupted rounds reaches three, so the chain moves at the fourth round, not
   at the next one. The mark a 429 leaves carries the reset time the provider named. When no entry
   qualifies, the declared model runs anyway: a chain never refuses to start, it just does not
   help. The chain belongs to the task and review rounds; a session turn has none, so a session
   whose model is out of quota fails its turn and you change its model.
5. Name the route you mean: bare when the first provider that lists that model is the account
   you want — the gateway proxy's `resolves_to` names which one that is — and `provider/model`
   when it is not. A bare name is not "any account that still has quota" — it is the first one,
   every time.
6. Never let the move be silent. The round's row carries the route it ran on (`model_route`, the
   same string as its `model`), the model the declaration or the task's override asked for
   (`declared_model`) and, when the chain moved, the switch with its cause and reset time.
   `sandbar task show` prints them once a round has run: the model it ran on (that route), the
   declared model, the chain when it has more than one entry, and one `model switch` line per
   move naming the route left, the route entered, the cause and the reset time. The history gets
   one line. The reviewer's model is a judgement on the change, not a piece of the work: a review
   answered by another model is a different judge, so every reviewer switch is recorded on the
   review row and in the task's history the same way.
7. Check it, with the command that answers the question you have:

| check | what it proves |
|---|---|
| `GET /v1/models` | the routes the gateway serves, which see images, and which are marked out of quota until when; on the gateway's proxy, the provider each bare name resolves to |
| `sandbar project show <id>` | the merged declaration: one `override <file> …` line per file after the first — every include but the first, and the workspace root's own file when that root is a real file with `include`; a root that is a link into a repository is the only source (`overrides` is the sources after the first), so such a project prints no `override` line at all — each naming the keys that file set (`sets roles.developer.model`, or `sets nothing` when it set none), plus each role's resulting `model` |
| `sandbar session model <id>` | the model this session's next turn will use; with a second word it changes it |
| `sandbar task show <id>` | the task's `model` (the route the last round ran on), its `declared` model, its `chain` when it has more than one entry, and one `model switch turn N: … cause …` line per move |
| `sandbar request <session> --verify` | what the model was actually sent, from a session's transcript (a person's or a bot's, never a task's): the settings frame of every model call, `--request N` for one exact body, and `--verify` to rebuild every recorded request and name the first that differs — silent and exit 0 when they all match |

## Refusals by name

- `project-override`: the untracked root file's own shape broke: a key that is not a role's
  `model`, `thinking` or `fallback`; a role that is neither declared by the included files nor
  one of the built-in `assistant`, `bot`, `developer`, `reviewer`; a `[roles.<id>]` entry with no
  `model`, a `model` that is not a non-empty name, a `thinking` that is not a string, or a
  `fallback` that is not an ordered list of at most three non-empty route names. All of these
  are checked as that file is read, before the merged declaration is validated, so a fallback
  mistake there is this name and not `project-file-roles`. A key of the tracked declaration does
  not go there.
- `unknown-model`: a session was created with, or changed to, a model the catalogue does not
  list. Creation checks the role's own model too when the request names none, so a typo in the
  project file — or in the root file's override of it — is refused when a session is created on
  that role, not deferred to its first turn. The other places do defer: a task's role model and
  a task's `model_overrides` are checked only for emptiness at `POST /v1/tasks`, and
  `sandbar bot new --model` is not checked against the catalogue either, so a name those carry
  shows up later, at the round or the turn that runs on it — a task's round passes an unserved
  name over to its next `fallback` entry, and fails on it when the chain has none.
- `thinking-invalid`: a session was asked for a thinking level outside `off`, `minimal`, `low`,
  `medium`, `high`, `xhigh`, `max`. A `thinking` in a project file is not this name: a level the
  code does not know is `project-file-roles`, refused when the project loads, and a `thinking`
  that is not a string at all in the root file is `project-override`.
- `project-file-roles`: a role entry in the tracked declaration breaks a rule: an unknown agent
  or permission, a `thinking` that is not a level, a `fallback` that is not an ordered list of at
  most three non-empty route names, or a field the role cannot do without where it has no
  built-in default — the four built-in ids may leave `model`, `agent` and `permission` out, any
  other role id may not. The root file's shape is refused earlier as `project-override`.
- `session-model-missing`: the session's row has no model and its role declares none either;
  set one with `sandbar session model <id> <new-model>`.
- `model-cannot-see-images`: an image was attached to a model the catalogue does not mark
  `vision`; name a model that sees images or drop the image.

The full list, with who refuses each name and how to get past it, is the `refusals` topic.

## A minimal example

`glm-5.4` is out of quota and the developer role has to move now. The tracked
`knowledge/sandbar.project` stays untouched: the root file beside it is untracked, and only it
changes.

```sh
curl -s localhost:8790/v1/models \
  | python3 -c 'import json,sys; [print(json.dumps(m)) for m in json.load(sys.stdin)["models"] if "glm-5.4" in m["id"]]'
# one line per entry naming glm-5.4: a route entry per provider that lists it (in the example
# gateway config, zai-coding-cn/glm-5.4 and zai-coding-cn-b/glm-5.4), which are the entries that
# carry "exhausted_until" (and the reset time, when the provider stated one), and one bare
# glm-5.4, which resolves to the first provider that lists it and carries no mark of its own —
# the mark is the route's, not the model's. The same call for deepseek-v4-flash is the route to
# move to, and shows no "exhausted_until".
```

The workspace root's `sandbar.project` is a real file (not a link into a repository):

```toml
include = ["knowledge/sandbar.project"]

[roles.developer]
model = "deepseek-v4-flash"
```

Two commands prove it took effect:

```sh
sandbar project show sandbar
#   override /…/sandbar.project  (the workspace root's own file, in no repository)  sets roles.developer.model
#   role developer  built in, declared by /…/knowledge/sandbar.project  agent pi  model deepseek-v4-flash  permission workspace-write
sandbar task show <id>
#   model deepseek-v4-flash  declared deepseek-v4-flash
```

The second one is the next task opened after the edit, once its first round has run: the task
reads the merged declaration at `POST /v1/tasks`, so the edit reaches it. A task opened before
the edit keeps `glm-5.4` and moves only if its role declared a `fallback`; an open session keeps
its own model until `sandbar session model <id> deepseek-v4-flash`, which is the command for
"this conversation, now".

The way back is the same file: delete the `[roles.developer]` table (the `include` line must
stay; a real root file without one is refused as `project-link`), or set
`model = "glm-5.4"` again. Either way the root file stays a real file with an `include`, so it
is still one of the files `sandbar project show` lists after the first and that line stays:
after deleting the table it reads `sets nothing` instead of `sets roles.developer.model`, and
the role's `model` is the tracked one again; setting the old model back leaves it reading
`sets roles.developer.model` (the file is listed for the keys it names, whether or not they
differ from the tracked value). No trace is left in the repository: nothing was committed, `git
status` in every repository is clean and the declaration's commit is what it was.
