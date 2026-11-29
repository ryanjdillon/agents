# The critical path

## Why one objective

Work on many goals at the same time finishes none of them. One objective is
current. Other work waits, or the owner chooses it as a trade that everyone
can see.

## Where it is

The current objective is the one Active Linear initiative with priority
Urgent. If there is none, or more than one, tell the owner and stop.

The initiative description has three parts:

- **Done when**: a test that a person can measure.
- **Critical path**: an ordered list of issues, 7 lines or fewer. Each line
  is an issue mention and a few words.
- **Not now**: a pointer to the target-state work and the parked projects.

Path issues have priority Urgent or High. Dependencies are `blockedBy`
edges. Do not copy the path into memory, a handoff doc or a project.

## On the path

An issue is on the path when the list names it, or when it is a sub-issue
or a blocker of a named issue. A drift-guard is work that unblocks the
current path item and fits in one pull request in a repo that you already
work in. All other work is off the path.

## Parallel tracks

The owner can approve a parallel track: work that runs beside the path, for
example maintenance of a product that is in use. The objective lists each
track under "Parallel track". Work in a listed track needs no scope check.
A new project, repo or service in that track still needs one.

## The scope check

Send this message, then wait for A, B or C:

    Scope check.
    Objective: <initiative>. Current item: <id>.
    New work: <one line>.
    Class: on the path | drift-guard | deferrable | owner-directed.
    Cost: <pull requests, repos, owner steps>.
    Effect on the path: none | delays <id> | replaces <id>.
    A: file it and continue (default). B: do it now. C: change the path.
    I continue with <id> until you answer.

While you wait, file the work and continue the current path item. If that
item needs the answer, take the next path item that is not blocked. If there
is none, stop. Do not open a project or a pull request for the new work.
The question does not time out.

A small discovery that is off the path needs no question. File it with a
project, and continue.

## The weekly status update

One update each week on the current objective, with these lines: health;
the done-test number; path items done and the next item; closed issues on
the objective and in total; items that wait on the owner, with their age;
scope checks that the owner answered with B or C.
