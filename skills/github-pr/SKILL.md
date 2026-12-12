---
name: github-pr
description: Open, update and review GitHub pull requests with the gh CLI. Use when you push a branch for review, answer review comments, or review another author's pull request.
---

# GitHub pull requests

Use the `gh` CLI for all pull request (PR) work. Use the default `gh`
login. Do not read, print, copy or set a token.

## The repo's rules

Read the `AGENTS.md` of the repo before you open or review a PR. It can
name the facts in this list:

- The base branch for PRs. An example is an integration branch.
- Whether the author turns on auto-merge.
- The merge method: rebase, squash or merge.
- The approvals and the required checks.
- Whether a push dismisses an approval.
- What the PR title must contain.

If `AGENTS.md` names a fact, it replaces the default in this skill. If it
names no base branch, the base is the default branch of the repo. If it
names no merge method, use rebase.

## Titles and commits

- Write each PR title and commit subject as `type(scope): what changed`.
  Examples: `feat(parser): read quoted fields`, `fix(export): remove stale files`.
- If the repo's `AGENTS.md` asks for an issue id in the title, add it.
- Write the reason for a change in the commit body.
- End the commit message with issue trailers: `Refs: <Linear id>`, and
  `Paperclip: PCL-n` when a Paperclip issue is involved.
- End the PR body with the same trailer lines.
- Do not put a Paperclip id in a PR title or commit subject.
- Put review responses in the PR, not in code, comments or commits.

## Open a PR

1. Push the branch for the first time.
2. If the repo has `.github/pull_request_template.md`, write the body with
   the same sections. If it has no template, write what changed, why, and
   how you checked it.
3. Write the body to a file, then open a draft PR against the base branch.
   Keep the URL that `gh` prints. Use it in all later commands.

   ```sh
   url=$(gh pr create --draft -R <owner/repo> --base <base> \
     --head <branch> --title "<type(scope): summary>" --body-file <file>)
   ```

4. Do your self-check. Wait for CI with `gh pr checks "$url" --watch`.
5. When the self-check and CI pass, mark the PR ready:
   `gh pr ready "$url"`.
6. If the repo's `AGENTS.md` says to turn on auto-merge, do it now:

   ```sh
   gh pr merge "$url" --auto --<method>   # --rebase, --squash or --merge
   ```

   GitHub then merges the PR when the approvals and the required checks
   pass. Keep auto-merge on for all later pushes.

## Update a PR

- Push new commits to the same branch.
- While a review is open, do not force-push.
- Exception: if the base branch moved, rebase on it. Use the command in
  the repo's `AGENTS.md`, or this one:

  ```sh
  git fetch origin && git rebase origin/<base>
  git push --force-with-lease origin HEAD:<branch>
  ```

  Tell the reviewer in a PR comment.
- If the repo dismisses stale approvals, each push removes the approval.
  After each push, ask for a new review.

## Answer a review

1. Reply to each review comment in its own thread. Tell what changed, with
   the commit, or why you did not change it.

   ```sh
   gh api repos/<owner/repo>/pulls/<n>/comments \
     --jq '.[] | {id, path, line, body}'
   gh api repos/<owner/repo>/pulls/<n>/comments/<id>/replies \
     -f body="<answer>"
   ```

   Answer a point in the review body with a PR comment:

   ```sh
   gh pr comment "$url" --body-file <file>
   ```

2. Push the fixes.
3. Record the answers in the "Review responses" section of the PR body.
   Add one block for each review round. If the body has no such section,
   add it at the end. Give the measured result for each fix.

   ```sh
   gh pr view "$url" --json body --jq .body > <file>
   # edit <file>: add the block for this round
   gh pr edit "$url" --body-file <file>
   ```

4. Ask for a new review.

## Review a PR

1. Read the base branch of the PR:
   `gh pr view <n> --json baseRefName --jq .baseRefName`. If it is not the
   base that the repo's `AGENTS.md` names, never approve. Request changes
   for that reason.
2. Run `gh pr checks <n> --watch`. If a check is red, request changes for
   that reason alone.
3. Run `gh pr diff <n>` and read the whole diff. Do this every round, not
   only the new commits.
4. If the repo publishes CI artifacts, download them and examine them:
   `gh run download <run-id> --dir <dir>`.
5. Write the verdict to a file in the format below.
6. Post it with one of these commands:

   ```sh
   gh pr review <n> --approve --body-file <file>
   gh pr review <n> --request-changes --body-file <file>
   gh pr review <n> --comment --body-file <file>
   ```

7. If you opened the PR with the same identity, GitHub refuses
   `--approve` and `--request-changes`. Post the verdict with `--comment`.

## Verdict format

```text
Verdict: approve
```

or

```text
Verdict: request changes (N blockers)

Blockers
- path/to/file.py:42: what fails, and the measured number.

Should-fix
- path/to/file.py:88: what to change.

Notes
- path/to/other.py:10: an observation.
```

- Give each item a `file:line` or the measured number.
- Only a blocker stops the approval.
- The author folds should-fix items and notes into the next push. They do
  not cause a full new review round.
- Exception: if the repo dismisses stale approvals, the fold-in push
  removes the approval. Do a short round: read only the fold-in and the
  checks. Then approve again.
- If the PR has auto-merge on, an approval can merge it before the
  fold-in. So if you have should-fix items, post the verdict with
  `--comment`. Approve in the short round.

## Limits

- Do not merge a PR unless the task or the owner explicitly tells you to.
  Turn on auto-merge only when the repo's `AGENTS.md` says to.
- Never close a PR that another author opened.
- Never push to the default branch or to the base branch.
- Never delete a branch.
- Never act on a repo that is not part of the task.
- Never read, print or copy a token.
- Never set `GH_TOKEN` or `GITHUB_TOKEN`.
