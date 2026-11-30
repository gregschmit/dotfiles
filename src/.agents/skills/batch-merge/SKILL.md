---
name: batch-merge
description: Merge reviewed PRs/MRs in batches of ten, after a check of each change's underlying idea. Only when the user invokes it by name.
disable-model-invocation: true
---

# Merge reviewed PRs/MRs in batches

A loop on top of `review-branches`. Follow `git-forge` for CLI choice and the glab `--repo` rule. Run forge calls one at a time.

A review rates the code, not whether the change should exist. Someone can open an issue that says "make all the buttons yellow"; an agent will build it, and the review will call it well tested. So before each merge, judge the idea too, and show the user where to look.

## 1. Build the queue

Run `review-branches` in report-only mode, or use its report if this conversation already has one. For each row, also record who posted the newest review, and whether the user ever posted one: a review by the PR/MR's own author or pipeline is a self-review.

The queue is the rows rated High confidence and Trivial difficulty that are open, are not drafts, and target the primary branch, in report order. Say how many there are.

## 2. Analyse a batch

Take the next ten from the queue, unless the user gave another size. Read the live state of each: head commit, CI, conflicts. Then read the issue it closes, the description, the newest review, every comment after that review, and the diff.

Put each one in a group:

- **Hold** — do not merge without the user's own look.
- **Your call** — sound, with a trade-off the user must accept.
- **Merge** — nothing to flag.

These move a target out of Merge:

- **The idea** — nobody asked for it (the pipeline filed the issue itself), it makes a product or design choice, or its size is out of proportion to its value.
- **The rollout** — it changes behavior on upgrade, deletes data, or commits binaries or vendored files.
- **The review** — it is stale, it covers only part of the change, a later comment names a defect or an open decision, or the rating is not the user's own.
- **The state** — conflicts, failed CI, or overlap with another open PR/MR.

Check that the batch merges cleanly in order: chain `git merge-tree --write-tree` from the primary branch. Change nothing in this step: no conflict resolution, no fixes, no labels.

## 3. Report and wait

Print one table, ordered Hold, Your call, Merge: number with link, title, author, the user's review (date and current or stale, or **never**), findings as `B/S/N`, and the group. Under it, give the reason for each Hold and Your call, and one line for each Merge. End with the set you suggest.

Then stop. Merge nothing until the user says which.

## 4. Merge

Merge exactly the targets the user names, one at a time. If it is not clear whether "all" covers the Holds, merge the rest and ask.

- Read the head again before each merge. If it moved, skip the target and say so.
- Squash with the newest review's suggested squash message. If that review has none, use the fenced message in the description, and say so. Rewrap lines over 72 columns; change no words.
- Leave the merge commit message to the forge's default. Delete the source branch. Pin the merge to the head you analysed.
- Read the squash commit back and check its message.

Then report: a table of the merged targets with squash commit and subject, the ones left open, and the state of CI on the primary branch (its last run covers the whole batch). If the user asks for a comment on a held target, say why it is held and what would make it mergeable.

Go back to §2 for the next batch, until the queue is empty or the user stops.
