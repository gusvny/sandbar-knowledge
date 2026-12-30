---
title: "gateway"
category: note
status: final
updated: 2026-12-14
tags: [guide]
---

# gateway

> `sandbar-gateway`: the loopback process that holds the provider key, hands out task-bound
> tokens, and records usage per token, task and route.

## What it is

The gateway is a separate process (`sandbar-gateway serve`) with two loopback listeners: the
**proxy** (default `127.0.0.1:8793`) and the **admin** API (default `127.0.0.1:8794`). It reads
its configuration from `<state-dir>/gateway.toml` (mode 600, holding the real provider keys)
and re-reads it whenever the file changes; a file that does not parse or validate is not
applied, the old configuration stays, and `GET /admin/identity` reports `config: "stale: …"`.

Proxy routes:

| route | what it does |
|---|---|
| `POST /v1/chat/completions` (and the other `/v1/*` chat shapes) | forwards to the provider that serves the requested model, with the provider key swapped in; streams the answer back |
| `GET /v1/models` | the catalogue: each model's id, `owned_by`, `vision`, `max_output_tokens`, `thinking_format`, `reasoning_efforts`, and any active quota mark (`exhausted_until`, `exhausted_reset_at`); a bare name also carries `resolves_to` |
| `POST /v1/search` | the gateway's search provider, so the agent's `web_search` never holds a key |

Admin routes: `GET /admin/identity` (state directory, configuration state), `POST
/admin/reload`, `GET`/`POST /admin/tokens`, `DELETE /admin/tokens/{id}`, `GET
/admin/tokens/{id}/usage`.

A **route name** is `provider/model`, for example `zai-coding-cn-b/glm-5.4`. A bare model name
goes to the first provider whose `models` list carries it; `[provider.rename]` maps caller
names the provider does not know. An unknown provider or a model the provider does not list is
refused by the gateway with the route that led nowhere. A request's `max_tokens` above the
provider's declared `max_output_tokens` is clamped down before it goes upstream.

**Prompt caching is the provider's prefix heuristic, not a key the engine sends.** The
OpenAI-completions path the agent uses has no `prompt_cache_key` field, and the gateway copies
only a fixed set of request headers upstream (`content-type`, `accept`, `openai-organization`,
`openai-beta`, `http-referer`, `x-title`), so a `session_id` header would not reach the
provider today. The measured behaviour is good without one: Orca's last turn was 841,280 input
tokens with 839,808 cached (99.8%). The cost is a rewrite: a `context_edit` changes the prefix,
so the first request after a trim pays one full-price cache write. That cost is stated on the
edit's row (`context edited: … (312k → 96k); one full-price cache write`) rather than hidden.
If a later ticket pins the cache to the session, it must carry the key in the request body (the
gateway passes bodies through untouched) and add the session header to the upstream allow-list;
until then this is the decision, not an omission.

**Tokens** are short-lived and scoped to one job: the control plane issues one through the
admin API, the agent presents it as `Authorization: Bearer`, and the control plane revokes it
the moment that job is over. A task round's token is revoked when the agent or review step
ends, before verification, landing or a wait for approval, so a task waiting for a person
holds no live credential. A session turn's token is issued for `session:<id>` and revoked when
the session ends or its bounded lifetime passes. The provider key never leaves the gateway; a
task round or a session turn only ever sees its own token.

A **quota mark** is recorded when a route answers 429: the route (never the model, never
another account serving the same model) is marked `exhausted_until` and, when the provider
stated one, `exhausted_reset_at` on `GET /v1/models`. The mark clears when that route answers
again, and a 429 with no stated reset is marked for the gateway's own short bound. The control
plane's `GET /v1/models` is this catalogue re-served, with the same fields.

## The one correct way

1. Put provider keys only in the gateway's `gateway.toml` or its environment; never in a
   repository, a task, a transcript or a commit.
2. Name a model by the route that should serve it (`provider/model`) when more than one
   provider carries it; name it bare only when the first provider is the one you mean.
3. Read `GET /v1/models` before blaming a model: a route marked `exhausted_until` is out of
   quota until the reset, and the fallback chain moves to the next route.
4. Add a provider or change its models in the file; no restart is needed. Listener addresses
   are read at start-up only.
5. Let the control plane issue and revoke tokens. Do not call the proxy with a hand-made token
   or put one in a document.

## Refusals by name

- `gateway-unreachable`: the control plane cannot read the gateway's model list.
- `unknown-model`: a session, bot or task asked for a model the gateway does not list.
- `model-cannot-see-images`: an image was attached to a model without `vision`.
- `store`: the control plane's own database, not the gateway, failed while recording a token
  or usage.

The gateway's own refusals are HTTP errors with `{"error": {"message": …, "type":
"gateway_error"}}`; the message names the model, the route or the provider. The full list of
the control plane's names is the `refusals` topic.

## A minimal example

```sh
curl -s localhost:8794/admin/identity
curl -s localhost:8793/v1/models | head -c 400
# ask for one model through a route the catalogue lists
curl -s localhost:8793/v1/chat/completions \
  -H "Authorization: Bearer <task token>" \
  -d '{"model": "zai-coding-cn-b/glm-5.4", "messages": [{"role": "user", "content": "hi"}]}'
```
