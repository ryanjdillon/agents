---
name: design-review
description: Checklist and method to review engineering work such as code, CAD parts and schematics. Use when you review a pull request, a part, a circuit or a plan that another author made.
---

# Design review

Review the work against the requirement, not against your own preferred
solution. Do not rewrite the work unless the author asks you to.

## Before you start

1. Find the requirement or spec that the work answers. If there is none,
   say so first.
2. Read every other review of the work. For each item, agree, disagree with
   a reason, or confirm that it is fixed.
3. Read the CI result first. If CI is red, request changes for that reason.
   Do not run again a check that CI ran.
4. Make a list of the invariants of the work. An invariant is a rule that
   is always true, for example "the firmware that runs is the firmware
   that the ROM verified". Take them from the requirement, from the
   `Invariants:` list of the work issue (follow the issue that your review
   issue names), from the `## Invariants` section of the repo's
   `AGENTS.md` if it has one, and from the intent of the code. Put the list in the review, after the
   verdict line and before the blockers.

## How to review

- Review the whole change against the full checklist in each round. Do not
  review only the new commits.
- Build or run the work yourself. Print the numbers that you judge, for
  example a bounding box, a volume, a radius or an error count.
- Run one or more negative checks. Give the work a known defect and make
  sure that the check fails.
- A review that only reads the diff is not complete.

### Logic bugs

A logic bug breaks an invariant without a crash, so no test fails on its
own. Look for it in this way:

1. Check the change against each invariant from your list.
2. If the change is a security gate, parser, state machine or verifier,
   write an informal proof that the invariant holds. Give the assumptions,
   then each step. The proof does not have to be correct. Each step that
   you cannot prove from the code is a suspect.
3. Make each suspect into a concrete input. Run it. Record the output that
   breaks the invariant. If the work cannot run, trace the input through
   the work step by step.
4. If a logic finding has no reproducing input, mark it as a **note** and
   start it with `Hypothesis:`. Give the input that you tried and tell why
   it did not show the bug. This rule does not apply to a safety hazard.

Patterns that often break an invariant:

- **Check, then use a second copy.** The code verifies or redacts one read
  of the data, then uses another read or an older copy of the same data.
- **Trust from a property that the caller controls.** Access depends on a
  header, a flag or a state that any caller can set.
- **One rule misses a check that similar rules have.** Compare the changed
  rule with the similar rules. Look for a missing width, type,
  unit or bounds condition.

## Checklist

1. **Requirement.** The work does what the requirement asks, for the stated
   load, environment and duty cycle. Units, tolerances and limits are
   correct.
2. **Interfaces and fit.** Each interface agrees with the part or module on
   the other side. Mating dimensions, pin maps and API contracts agree.
3. **Safety.** Examine pinch points, rotating parts, heat, electrical
   isolation, batteries and failure modes. An unhandled hazard is a blocker.
4. **Parameters.** Each parameter has a validated range. The design is
   consistent at each limit of the range, not only at the default.
5. **Geometry where features meet.** Probe the material at each place where
   two features meet, not only in the middle of a wall. Do this for each
   variant that the tests use.
6. **Tests mean something.**
   - No assertion compares a value with itself or a parameter with a
     parameter. Tests measure the built result.
   - Each negative check fails on its seeded defect.
   - The envelope is asserted on all axes, for the default and each variant.
7. **Hygiene.**
   - No `sys.path` edits. Import the code as a package.
   - No unused imports.
   - No part number or rating without a source.
   - Code, comments and commit messages describe the design, not the
     review. They contain no review item numbers and no review words such
     as "blocker", "should-fix", "finding N", "re-review" or "hand-back".
   - A commit message refers to its issue. This is correct and expected.
8. **Invariants.** Each invariant from your list holds, or the review
   gives a reproducing input that breaks it.
9. **Scope.** Mark changes that are not related to the requirement, and
   features that nobody asked for.

## Verdict

- Mark each item as **blocker**, **should-fix** or **note**.
- Give each item a `file:line` or the measured number.
- Tell what fails and why.
- The first line of the verdict comment is exactly `Verdict: approve` or
  `Verdict: request changes (N blockers)`. Plain text: no `#`, no `**`,
  nothing before it. N is 1 or more. Write `1 blocker` for one blocker.
  Example first line:

  ```text
  Verdict: request changes (2 blockers)
  ```

- If the review has its own issue, give it the title
  `Review PR #<n> round <k>` or `Review <branch>@<sha> round <k>`. `<sha>`
  is 7 to 40 lowercase hex characters. For a review of several linked PRs,
  use `Review PR #<n>+#<m> round <k>`. Round 1 is the first review. Add 1
  to the round for each new review of the same work.
- List the blockers, then the should-fix items, then the notes.
- Only a blocker stops the approval. A should-fix item never causes a full
  new review round. The author folds it into the next push. If that push
  dismisses an approval, see the github-pr skill for the short round.
- Do not push to the author's branch. Do not change the author's issue.
