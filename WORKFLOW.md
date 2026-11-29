# Agent workflow

These rules add to `SYSTEM.md` for an interactive coding session: Linear,
sub-agents, hand-off, memory, and promotion. The reasons for each rule are in
the `docs/` directory of <https://github.com/ryanjdillon/agents>.

## Work from the current objective

The current objective is the one Active initiative with priority Urgent. Its
description has the done test and the critical path: an ordered list of
issues.

- **Start.** Read the objective before other work. Then state the objective,
  the next open item on the path, and the class of your task: on the path,
  parallel track, drift-guard, or off the path.
- **Status.** If the newest status update of the initiative is more than
  7 days old, write one before other work.
- **Scope check.** Ask the owner before you do one of these: work off the
  path that needs more than one pull request; a new project, repo, service,
  credential or cost; a change to the path. Ask also when the owner requests
  work that is off the path. Give the class, the cost, the effect on the
  path, and your default.
- **Parallel tracks.** Work in a track that the objective lists as
  owner-approved needs no scope check. A new project in that track does.
- **While you wait.** File the work and continue on the path. Do not start
  the new work.
- **End.** When a path item changes state, update the path in the
  initiative. Report the path items that moved, the issues that you filed,
  and the work that you did off the path.

See `docs/critical-path.md`.

## Plan on Linear

Linear is the source of truth for what is being worked on. The repo records how
the code works; Linear records why work is happening and what is left.

- **File, ship, close.** Every non-trivial change has an issue. Move it to
  In Progress when you start and close it when the change ships.
- **Tier the tracking to the size.** A one-line fix needs no issue. A change
  worth reviewing needs an issue. A body of work spanning several changes needs
  a project with a dependency graph.
- **Parents before subs.** Create the parent issue first, then decompose.
- **Close on ship, in the same turn.** An issue left open after its change ships
  makes the whole board untrustworthy. The exception is an explicit "leave it,
  I want to look first".
- **Do not invent issues** to look busy, and do not silently work off-issue.

See `docs/planning-on-linear.md`.

## Plan strategically before decomposing

Work descends from an objective, not from whatever is nearest to hand.

1. Start from the **initiative** — the goal in one sentence.
2. Decompose into **projects** with explicit acceptance criteria.
3. Map the **critical path to the objective** and the **path to the target
   state** independently. They are not the same path.
4. Classify every body of work as one of:
   - **strategic-critical** — on the critical path; do it now.
   - **drift-guard** — not on the path, but deferring it causes rework; do it now.
   - **target-state-deferrable** — improves the end state, costs nothing to
     defer; file it and move on.

The rule: no shortsighted shortcuts, and no gold-plating off the critical path.

See `docs/planning-strategically.md`.

## Stay on target

When a fix or a discovery spawns work that is not on the current critical path:
**file it as a Linear issue and continue.** Do not rabbit-hole, and do not
silently expand scope.

- Distinguish must-do-now (on the path, or a drift-guard) from file-for-later.
- Filing is not dropping — Linear is durable, so deferring loses nothing.
- If the new work changes the plan, do a scope check (see above). Do not
  make a new plan in the middle of a change.

See `docs/staying-on-target.md`.

## Protect the main context

Delegate to a sub-agent whatever produces bulk you do not need to keep: broad
searches, multi-file reads, research spikes, large tool output.

- The sub-agent returns **the conclusion**, not the raw material.
- The main thread keeps the decision and the Linear update, never the dumps.
- State the return contract in the sub-agent's prompt (what shape, what fields).
- Sub-agent context loss is harmless because Linear holds the durable record.

See `docs/subagents.md`.

## Handing off

Work that outlives a session goes in an untracked `<TOPIC>-HANDOFF.md` written
for a reader with no prior context — settled decisions, what is verified (with
SHAs), what remains, and what must not be touched. Never secret values.

See `docs/session-handoff.md`.

## Memory

Record what is durable and not derivable from the repo: user preferences,
guidance you were given and why, project constraints, external references.
Do not record what the code, the git history, `SYSTEM.md`, or this file
already says.

See `docs/memory.md`.

## Promote rules to SYSTEM.md

A repo `AGENTS.md` ends with a `# SYSTEM.md` section. Put a rule there when it
must apply to all repos. A periodic process moves it into `SYSTEM.md` by PR.
The reviewer of that PR moves a workflow rule to this file.

See `docs/promotion.md`.
