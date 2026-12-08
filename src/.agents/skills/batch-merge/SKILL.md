---
name: batch-merge
description: Merge reviewed PRs/MRs in batches of ten, after a check of each change's underlying idea. Only when the user invokes it by name.
disable-model-invocation: true
---

# Merge reviewed PRs/MRs in batches

A loop on top of `review-branches`. Follow `git-forge` for CLI choice and the glab `--repo` rule. Run forge calls one at a time.

A review rates the code, not whether the change should exist. Someone can open an issue that says "make all the buttons yellow"; an agent will build it, and the review will call it well tested. So before each merge, judge the idea too, and show the user where to look.

## Modes

- **`report`** (the default) — report on each batch, then merge what the user names.
- **`auto`** — merge the Merge group without asking, and comment on the rest of the batch.
- **`simple`** — `auto`, but it merges only simple changes, and skips the others.

Use `auto` or `simple` only when the user asks for it. If that is not clear, use `report`.

## 1. Build the queue

Run `review-branches` in report-only mode, or use its report if this conversation already has one. For each row, also record who posted the newest review: a review by the PR/MR's own author or pipeline is a self-review.

The queue is the rows rated High confidence and Trivial difficulty that are open, are not drafts, and target the primary branch, in report order. Say how many there are.

In `auto` and `simple`, then drop the targets that an earlier run already passed over, and say how many. Find the §5 comments as `review-branches` finds reviews, with one search for `Batch Merge: not merged`. A target is passed over when its newest such comment names its current head, and no review, comment, or CI run came after it. A Skip counts only in `simple` mode: `auto` may merge what `simple` skipped.

## 2. Analyse a batch

Take the next ten from the queue, unless the user gave another size. Read the live state of each: head commit, CI, conflicts. Then read the issue it closes, the description, the newest review, every comment after that review, and the diff.

In `simple` mode, first put each target that is not simple in the **Skip** group. A simple target is one of these:

- a bug fix that needs no design: the defect is plain, and the fix is the obvious one;
- a documentation update;
- another very small request that is trivial to verify and makes no design decision.

If in doubt, Skip.

Put each of the others in a group:

- **Hold** — do not merge without the user's own look.
- **Your call** — sound, with a trade-off the user must accept.
- **Merge** — nothing to flag.

These move a target out of Merge:

- **The idea** — nobody asked for it (the pipeline filed the issue itself), it makes a product or design choice, or its size is out of proportion to its value.
- **The rollout** — it changes behavior on upgrade, deletes data, or commits binaries or vendored files.
- **The review** — it is stale, it covers only part of the change, or a later comment names a defect or an open decision. If the user asks for their own review, a rating that is not theirs counts too.
- **The state** — conflicts, failed CI, or overlap with another open PR/MR.

Check that the batch merges cleanly in order: chain `git merge-tree --write-tree` from the primary branch. In `auto` and `simple`, chain only the Merge group, and move a target that conflicts with an earlier one to Hold. Change nothing in this step: no conflict resolution, no fixes, no labels.

## 3. Report

Print one table, ordered Hold, Your call, Merge, Skip: number with link, title, author, reviewer (the username that posted the newest review, marked **self** for a self-review), that review's date and current or stale, findings as `B/S/N`, and the group. Under it, give the reason for each Hold and Your call, and one line for each Merge and Skip.

In `report` mode, end with the set you suggest, then stop. Merge nothing until the user says which. In `auto` and `simple`, do not wait.

## 4. Merge

In `report` mode, merge exactly the targets the user names. If it is not clear whether "all" covers the Holds, merge the rest and ask. In `auto` and `simple`, merge the Merge group and nothing else.

Merge one at a time:

- Read the head again before each merge. If it moved, skip the target and say so.
- Squash with the newest review's suggested squash message. If that review has none, use the fenced message in the description, and say so. Rewrap lines over 72 columns; change no words.
- Leave the merge commit message to the forge's default. Delete the source branch. Pin the merge to the head you analysed.
- Read the squash commit back and check its message.

## 5. Comment

In `auto` and `simple`, comment on each Hold, Your call, and Skip. In `report` mode, comment only on the targets the user names.

After the attribution header, the comment starts with this line, in these exact words, so that a later run can find it:

    Batch Merge: not merged in <mode> mode - <group> - <head commit>

Then it gives each reason, and what would make the target mergeable. For a Your call, name the trade-off that waits for the user's decision. For a Skip, say why the change is not simple, and that this is no verdict on the change: another mode may still merge it.

Post nothing when the target's newest `Batch Merge:` comment already has the same group, head, and reasons.

## 6. Report and repeat

Report: a table of the merged targets with squash commit and subject, the ones left open with the comment's link or why there is none, and the state of CI on the primary branch (its last run covers the whole batch).

Go back to §2 for the next batch, until the queue is empty or the user stops. In `auto` and `simple`, do not ask between batches, but stop if the newest finished CI run on the primary branch failed.
