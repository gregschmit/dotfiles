---
name: code-review
description: Use when asked to review code changes.
argument-hint: "[branch|changes] [focus hint]"
---

# Code Review Skill

Perform a comprehensive technical review of code changes in this git repository, and draft a commit message alongside it.

## Mode

Parse `$1` as the mode; remaining tokens in `$ARGUMENTS` are an optional focus hint.

- `branch` / empty / unrecognized → diff the current branch against its base from their merge base (`git diff <base>...HEAD`): the branch the caller names, or else the repo's primary branch. If already on the base and the focus hint doesn't explain what to look at, then stop - nothing to review.
- `changes` → all working-tree changes vs. `HEAD`, untracked files included. Skip `./CODE_REVIEW.md` if it exists: it is a saved review, not part of the change.

If `$1` is unrecognized, treat all of `$ARGUMENTS` as the focus hint. If the diff is empty, say so and stop.

## Need

Judge the change before the code. A change can be correct and well tested and still not be worth merging: someone must read and maintain every line of it.

Find what asked for the change: the issue it closes, the PR/MR description, or the caller's task. Note whether a person or an agent wrote it. An agent posts from its owner's account, so look for an attribution header or a pipeline marker (`triage-issue` §1 lists the signs). Then answer three questions:

- **Who needs it.** Name the person or the customer problem at the source. A change that only agents asked for (an audit, a sweep, an issue that a pipeline filed on its own work) must show the harm it removes.
- **What is the smallest change that solves the problem.** Find the cause yourself. Try in this order: delete the code, fix the cause, change the code, add code. The fix and the scope that the issue lists are proposals, so a change can meet its issue in full and still be the wrong change.
- **Who will use what it adds.** For each thing the diff adds beyond the fix (a log line, a setting, an option, a helper, a column, an abstraction), name who will read or call it. Tests must be in proportion to the code they cover.

For example, an issue asks for a button, when a fix to the cause needs no button. Or a change rewrites a debug line that leaks request text so that it logs only metadata, when nobody reads that line and the smallest fix is to delete it.

Report a change that nobody needs, or that a much smaller change replaces, as a **Blocking** finding, first in the review. Name what to do instead. Then keep the rest of the review short: do not polish code that should not merge. Report an addition that nobody will use as **Should fix**. If the cause lies outside the diff and a person must decide whether to fix it, report that as **Should fix** too, and ask the question.

In `changes` mode, or when the user asked for the change themselves, the need is settled. The other two questions still apply.

## Review

Read the diff, then read surrounding code in each modified file.

Cover where applicable: correctness (logic, error handling, nil paths, concurrency, resource leaks), security (input validation, authn/authz, secrets, injection, SSRF), performance (complexity, N+1, blocking I/O, hot-path allocation), API design (signatures, backwards compat, error contracts), idioms and project conventions (use neighboring code as the reference, not generic style guides), tests (new-behavior coverage, edge cases, missing negatives), maintainability (clarity, duplication, lying comments, dead code), and ops (migrations, config, deploy ordering, rollback safety; a boolean DB column should be `NOT NULL` with a default unless it is genuinely a 3-state flag where `NULL` carries its own meaning).

If a focus hint was supplied, weight that area heavily but still pass over the rest.

If there is an associated issue, check that the changes fully solve its problem. Don't be afraid to scrutinize the issue too if it seems ambiguous, unreasonable, based on a misunderstanding of the codebase, or in bad taste.

If the diff changes what a user sees in the UI (views, templates, styles, frontend components), the PR/MR must show the result. Look for screenshots or a recording in its description and comments. If there are none, report a **Should fix** finding: name the screens or states to capture, and cite the main UI file changed. Skip this check when the change has no visible effect (a refactor, a renamed class). Skip it too in `changes` mode and on a branch with no PR/MR, where there is nowhere to put a screenshot yet.

## Commit Message

Always draft a commit message alongside the review, following the repo's commit conventions (terse, 50/72; body a short paragraph on the _why_).

- `branch` mode → the message for the branch as a whole (what a squash-merge would use). If the PR/MR description or a comment already supplies one (a fenced block reading like a commit message — ≤50-char subject, optional body), use it as-is.
- `changes` mode → the message for these changes as a single commit.

If a Blocking Need finding says the change should not merge, draft no message: say so in its block instead.

## Output

Print the output in this shape. The `<details>` blocks keep a copy-paste into a PR/MR comment tidy. Write no file unless the user asks for one; if they give no path, use `./CODE_REVIEW.md`.

```
[verdict emoji] [verdict phrase]

[verdict paragraph]

| Confidence   | Difficulty   | Findings (B/S/N) | Why                      |
| :----------- | :----------- | :--------------: | :----------------------- |
| [confidence] | [difficulty] |   [b]/[s]/[n]    | [one-line justification] |

<details>

<summary>Code Review: [review mode] - [reviewed commit] - [datestamp]</summary>

[review content]

</details>

<details>

<summary>Suggested Commit Message</summary>

[commit message inside a fenced code block for easy copy]

</details>
```

### Verdict

A human reads the verdict first, to understand the review before opening it. Write it for a teammate who hasn't seen the diff. Not too technical.

- `[verdict emoji]` — 🟢, 🟡, or 🔴 for High, Medium, or Low **Confidence**.
- `[verdict phrase]` — the bottom line in a few words: what to do next. E.g. "Ready to merge", "Two small fixes first", "Not ready: the new login check can be skipped", "Replace it: delete the log line instead".
- `[verdict paragraph]` — two to four plain sentences: what the change does and who asked for it, how well it does it, and what stands in the way, if anything. Name the most important finding instead of listing them all.

### Summary table

One row, so the status reads at a glance without expanding the review. `Findings` counts Blocking/Should-fix/Nits from the review. `Why` is a short technical reason for both ratings, e.g. "comments only, no code paths touched".

**Confidence** — how sure you are that this should merge as-is. You should consider primarily code correctness and completeness, but also the size/scope of the changes, and how thoroughly they can be verified.

- **High** — you can account for every behavior change and nothing material is left in doubt. Two routes get here: the change is small enough to see correct by reading, or it is large but well covered — you traced the paths that matter, tests exercise the risky behavior and pass, and the design fits the surrounding code.
- **Medium** — you read every hunk and believe it's right, but something material is unverified: tests not run or missing for a risky path, a caller not traced, or a subsystem you know less well. An open should-fix finding also lands here.
- **Low** — you cannot account for the behavior, or it plainly isn't ready. Any blocking finding, risky territory you could not verify (concurrency, authn/authz, migrations, money, data loss), behavior only a real run would prove, or unresolved review threads that change what "correct" means.

**Difficulty** — how much work it would take to get this into a mergeable state. Weigh how complex the underlying problem is, how much of it is already done, what is left to finish, and how much testing the change demands. Judge the remaining work, not the size of the diff: a 2000-line mechanical rename with no findings is Trivial, while a 10-line authz change with a blocking bug and no test is High.

- **Trivial** — merge it as it stands, or after one obvious one-line fix. Existing tests are enough.
- **Low** — a few localized fixes, no design decisions. Existing tests cover it, or one new test does.
- **Medium** — a focused session: several findings, or one fix that isn't obvious. Needs a new test or a manual run to confirm, but the approach is settled.
- **High** — the approach is wrong or unfinished, risky behavior is untested, or someone has to make a call before this can be finished.

### Review block

`[review mode]` is `branch` or `changes`, and `[datestamp]` is today's date as `YYYY-MM-DD`. `[reviewed commit]` is `git rev-parse --short HEAD`, with `+dirty` appended in `changes` mode or whenever the working tree is dirty. It pins the review to the code it read, so a later reader — or a later agent deciding whether a re-review is due — can tell at a glance whether it still applies.

`[review content]` groups findings by severity: **Blocking**, **Should fix**, **Nits**. Cite `path:line` for each; a Need finding cites the main line it would delete or replace. Be specific - say what's wrong and why. If uncertain, say so and what you'd need to verify.

Give each finding a short code and lead with it: `[K7R2] path:line`. Run `shortcode <number of findings>` once and spend the codes it prints. Codes rather than counters because GitLab autolinks `#1` to issue 1, and because a code stays unambiguous when two agents review the same branch. If `shortcode` command is not found, make your own — 4 characters from `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, the first one a letter.
