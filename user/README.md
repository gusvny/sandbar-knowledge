---
title: "The sandbar guide: what it is and how to read it"
category: note
status: final
updated: 2026-12-10
tags: [guide, entry]
---

# The sandbar guide

This is the manual for the person who uses sandbar — the product's own answer to "what does this
name mean, and what do I do next". It is written to be read, not to be searched: every page states
what a thing is and the one correct way to use it, so a page you read end to end leaves no second
interpretation behind.

The guide ships with the product you are running. Your copy is the one that goes with your version;
if this product and its guide ever disagree, the guide is the promise and one of them is wrong.

## The pages

| Page | What it answers |
|---|---|
| `tasks` | what a task is, who opens one, what its states mean |
| `workflows` | the sequences a task runs and which one to pick |
| `bots` | what a bot is and how it works on its own |
| `sessions` | a conversation with a role, and how it is woken |
| `roles` | who does what, and what a role declares |
| `models` | which model a round or a turn runs on |
| `verifications` | the checks nothing lands without |
| `gateway` | the process that holds the model provider's key |
| `project` | the one file that declares a workspace |
| `cli` | the commands, and the few that run without the control plane |
| `refusals` | every error the product answers with a name, and how to get past it |

## How to read it

Read `project` first if you are setting a workspace up: it names the pieces the other pages use.
Read `tasks` and `workflows` next if you are here to get work done. Keep `refusals` for the moment
something answers with a name you do not recognise — it lists every refusal, who refuses it and why.

There are three ways to reach a page, all showing the same text:

- `sandbar guide <page>` — on the machine running sandbar;
- `GET /v1/guide/<page>` — the running product's own API, on its loopback port; `GET /v1/guide`
  answers the index;
- the `guide` tool, for an agent working on your behalf, with `{"topic": "<page>"}`.

With no page named, the index lists every page and the one line that says what it is about.
