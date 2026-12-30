---
title: "The sandbar constitution"
category: constitution
status: final
updated: 2026-12-12
tags: [constitution, decisions]
---

# The sandbar constitution

A constitution holds what this project decided where no check can decide it for us. Anything a tool
can prove is a spec or a verification item instead; anything true of every project is a habit, not a
constitution.

A decision here is a choice, not a virtue. Each one says what it forbids and what it costs; the cost
is paid on purpose, and a reader who wants to change a decision is arguing with that price. Only a
person changes this file; a bot may propose a change, to a person.

## The decisions

1. **A person approves every landing onto the project's branch.** A bot prepares its branch and asks;
   a merge ticket is a person's to approve, never a bot's (decision 2). One shape is excepted: a task
   a person opened and then handed over to a bot may be signed by that bot and land on the project's
   branch, with no person in the loop after the hand-over (host, 2026-12-11). What it forbids: a bot
   merging to the project's branch, and a workflow that lands there without a person — except that
   one shape, where the person was there when the task was opened and handed over. What it costs: a
   person's attention at every merge, and the work waits for it; we pay that on purpose. The
   exception costs the same as decision 2's: the person chose the bot, and the signature on the
   landing is that bot's judgement, with its name on it.

2. **A bot answers to its spec and to the project's knowledge, and stops for no one else.** The
   spec says what must be true when the work is done; everything else is the bot's to decide. A bot
   chooses how to get there: it opens the tasks the work needs, runs them in parallel, keeps its
   branch current, and finds a way round an obstacle instead of stopping. It stops only where a
   person is named — the landing onto the project's branch, a merge ticket, a check, a permission, a
   budget, the constitution itself, and a spec a person wrote. What it forbids: a bot waiting for a
   person where the choice was its own; a bot changing what a person's spec asks for; a bot signing
   a task that is not its own, or signing as a person or for a person; a bot approving a merge; a
   bot landing anywhere but the branch that carries its name; a bot opening a task it does not own;
   and a bot giving a task back. A task a bot no longer wants is the bot's to close, not to hand
   over; where a person's step is what it waits for, it keeps the task and waits. What it costs: a
   bot's judgement stands where a second pair of eyes would have been, so a wrong call lands on its
   own branch with its name on it, and the person's look comes at the merge; and a bot's tasks are
   its own to close, so a stale one is its own mess to clear (host, 2026-12-12; no ownerless tasks
   and no hand-backs, host, 2026-12-13).

3. **The control plane commits; a round never moves HEAD.** History is written in one place. A round
   that changes HEAD has failed, whatever it reports. What it forbids: a round that commits, amends,
   rebases, resets, checks out or cherry-picks. What it costs: a round that sees a bad commit cannot
   repair it itself; it hands the tree over and the repair waits for the control plane's next step.

4. **A bot never loosens a check, a permission or a budget on its own.** Those are a person's to
   grant; an agent may ask, and the asking is on the record. What it forbids: a bot editing a
   verification declaration, widening a permission or raising a budget to get past a red. What it
   costs: when a check is genuinely too strict, a permission too narrow or a budget too small, the
   work stops and waits for a person.

5. **One shared build cache, owned once.** The control plane starts and owns the one build cache
   daemon. Every other process — a round's sandbox, a session, a verification run on the host — may
   use it and may never start or own one; a process that cannot reach the daemon builds plain and
   says so. What it forbids: any sandbox, round or session starting a daemon that holds a shared
   cache, socket or port, and any of them keeping such a process alive after it ends. What it
   costs: one process's failure is everyone's — when the daemon is down every build is cold
   (host, 2026-12-11).

6. **Not measured is not passed.** A check that produced no verdict is `not run`: never red, never
   green, never counted among the green. What it forbids: reading a missing, skipped or empty result
   as a pass, and counting it among the checks that landed a change. What it costs: a check that
   could not run holds the landing even when the change is probably fine; nothing is passed on hope.

7. **One fact has one home.** A document links to another; it does not restate it. What it forbids:
   a second copy of a fact or a reason, however convenient the copy. What it costs: a reader follows
   a link instead of finding everything on one page, and every fact has to be kept in its one place.

8. **A document is for its reader.** A user document knows nothing of our internals; our own manual
   never asks a person to read it in order to use the product. What it forbids: internal words,
   refusal names and implementation terms in a user document, and a manual that explains the system
   instead of telling the reader what to do. What it costs: two documents where one might do — the
   internal explanation and the user's — are written and kept separately.

9. **Clear structure and names are half the work; a long file without a reason is a defect.** A file's
   size and its place are part of its design: a source file that crosses the limit the project sets is
   split rather than left to grow, and a name says what the file holds. What it forbids: a file left
   over the limit with no entry where the project records the ones still to split, a name or a
   directory that needs the file's contents to be understood, and a change that makes such a file
   longer. What it costs: time that would have gone into behaviour goes into structure, and a change
   that only moves code is still a change that has to be reviewed (host, 2026-12-11).

## The kinds, and who wins

| Kind | Holds | Wins over | Changed by |
|---|---|---|---|
| constitution (this file) | the decisions above | everything | a person only |
| spec | what must hold, and the check that proves it | design | a task; a person at merge |
| user document | what a person does and must know | — | a task; a person at merge |
| design | the shape now, and why — living | nothing; it explains | the change it describes |
| history | what happened, and why then | nothing; a record | a task |

Two things do not exist as documents. No separate **contract**: "others rely on this" is a property
of a spec clause, and changing it carries a migration note in the task that changes it. No separate
**decision record**: the reason a shape was chosen at a moment lives in that moment's history entry
and commit — a second document would be the second home decision 7 forbids. The spec that keeps the
kinds honest gives the marker its form.

## The rules that keep the kinds honest

1. Every spec clause names what it serves — `why: design/… §3`, `why: constitution 4`. Missing, or
   pointing at nothing, and it is a wish rather than a specification.
2. Every spec clause has a check that proves it. A clause no check can reach is a wish too.
3. A contradiction between a spec and the design is a defect, settled by a person.
4. The reverse index — which clauses rest on which design section — is generated, never hand-kept.

## What is deliberately not here

Secrets, comments, frontmatter, refusal names, document references, the internal words a user
document may not use: each is checked by a tool, so each is a spec or a verification item. Writing
one here would break decision 7 and teach a reader that this file is a checklist.
