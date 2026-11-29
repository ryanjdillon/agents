# The critical path

## Why one objective

Work on many goals at the same time finishes none of them. One objective is
current. Other work waits, or the owner chooses it as a trade that everyone
can see.

## Where it is

The current objective is the one Active Linear initiative with priority
Urgent. If there is none, say so and do the task. If there is more than one,
ask the owner which one is current.

The initiative description has these parts:

- **Done when**: a test that a person can measure.
- **Critical path**: an ordered list of issues, 7 lines or fewer. Each line
  is an issue mention and a few words.
- **Parallel track** (optional): work that the owner approved to run beside
  the path.
- **Not now**: a pointer to the target-state work and the parked projects.

Path issues have priority Urgent or High. Dependencies are `blockedBy`
edges. Do not copy the path into memory or a handoff doc. A project
description gives only the order of its own issues.

## Classes of work

Give each task one class:

| Class | Test | You do |
| --- | --- | --- |
| On the path | The path names the issue, or it is a sub-issue or a blocker of a named issue | Do it |
| Parallel track | The work is in a track that the objective lists | Do it |
| Drift-guard | It is not on the path, a delay causes rework, and it fits in one pull request in a repo that you already work in | Do it, and say why |
| Off the path | All other work | File it in a project that exists, and continue |

## Parallel tracks

The owner can approve a parallel track, for example maintenance of a product
that is in use. Work in a listed track needs no scope check. A new project,
repo, service, credential or cost in that track still needs one.

## The scope check

Do a scope check before one of these:

- work off the path now;
- a new project, repo, service, credential or cost;
- a change to the path: a step is added, removed or replaced;
- an owner request for work off the path that is more than a trivial change
  (see the tracking tiers in `planning-on-linear.md`).

Send this message, then wait for A, B or C:

    Scope check.
    Objective: <initiative>. Current item: <id>.
    New work: <one line>.
    Class: <class>. Asked by: <session | owner>.
    Cost: <pull requests, repos, owner steps>.
    Effect on the path: none | delays <id> | replaces <id>.
    A: file it and continue (default). B: do it now. C: change the path.
    I continue with <id> until you answer.

While you wait, file the work and continue the current path item. If that
item needs the answer, take the next path item that is not blocked. If there
is none, stop. Do not open a project or a pull request for the new work.
The question does not time out.

## The weekly status update

One update each week on the current objective, with these lines: health;
the done-test number; path items done and the next item; closed issues on
the objective and in total; items that wait on the owner, with their age;
scope checks that the owner answered with B or C.
