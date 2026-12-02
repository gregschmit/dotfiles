---
name: triage-issue
description: Evaluate an issue. Use when asked to triage one issue.
---

# Triage an issue

Follow `git-forge` for `gh` vs `glab` and the glab `--repo` rule. Triage reads code and changes none of it.

## 1. Read the issue

Get the title, body, author, assignees, labels, state, and every comment. Follow links to related issues and PRs/MRs.

## 2. Get the code

Judge the issue against primary as it is now. Run `git fetch origin`. If this checkout is not at `origin/<primary>`, read from a detached worktree: `git worktree add --detach <project>.worktrees/triage origin/<primary>`. If you reuse one, move it to `origin/<primary>` first.

## 3. Investigate

- **What is asked.** Say the problem or request in your own words.
- **Is it real.** Find the code involved. For a bug, trace whether it can happen. For a feature, check whether it exists already.
- **Is it reasonable.** Check whether the request is a good fit for the codebase and whether a simpler or more appropriate solution exists. Use prudent judgement to ensure we are not accepting requests that are ambiguous, unreasonable, based on a misunderstanding of the codebase, or in bad taste.
- **Does it bring back something deprecated.** Check whether the fix would make a deprecated or removed feature work again. The feature counts when the code, docs, changelog, or commit history show it was retired on purpose (deprecated, removed, or kept only for backwards compatibility) and nothing since has reversed that. A deletion in a bug fix is not enough on its own to show that a feature was retired. Any form of fix counts: restored routes or endpoints, a revert, a compatibility shim, or the old behavior rebuilt in new code. Moving a caller to the replacement does not count. Cite the marker.
- **Is it covered.** Search open and closed issues and open PRs/MRs, with a few keywords.
- **Is it in progress.** List the PRs/MRs linked to the issue, with their state (open, draft, merged, closed). An open one means someone is on it. Keep only PRs/MRs in this repo.
  - **GitHub** — the issue's timeline holds manual links (`ConnectedEvent`) and mentions, closing keywords included (`CrossReferencedEvent`):
    ```
    gh api graphql -F o=<owner> -F r=<repo> -F n=<number> -f query='
      query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){issue(number:$n){
        timelineItems(itemTypes:[CONNECTED_EVENT,CROSS_REFERENCED_EVENT],first:100){nodes{
          ... on ConnectedEvent{subject{... on PullRequest{number state isDraft url}}}
          ... on CrossReferencedEvent{source{... on PullRequest{number state isDraft url}}}}}}}}'
    ```
  - **GitLab** — `glab api "projects/<id>/issues/<iid>/related_merge_requests"` gives the MRs that mention or close the issue, with `state` and `draft`.
- **What it takes.** Note the code to change and the riskiest part.

## 4. Rate it

Three properties, the same for every issue, so that issues can be compared.

**Verdict** — what should happen next.

- `ready` — clear and valid; someone could start now.
- `needs-info` — cannot be judged or built without answers. List the questions.
- `duplicate` — another issue covers it. Name that issue.
- `done` — the code already does this. Cite it.
- `decline` — not a bug, or not worth doing. Say why.

An issue that brings back something deprecated is `needs-info`, never `ready`. Ask whether to un-deprecate it, or to keep it removed and point the reporter at its replacement.

**Priority** — how much it matters: Critical, High, Medium, or Low. A priority label, or a priority stated on the issue, wins. Otherwise infer it from who the issue affects, how badly, and whether there is a workaround. Data loss, security, and outages rate highest. Record the source: `label`, `stated`, or `inferred`.

**Difficulty** — how much work it would take. An educated guess is fine.

- **Trivial** — a one-line or obvious fix.
- **Low** — a few localized changes, no design decisions.
- **Medium** — a focused session, or a fix that is not obvious.
- **High** — cross-cutting or risky, or someone must make a design call first.

## 5. Report

Print the triage in this shape. A human reads the top first, so write it for a teammate who has not seen the issue.

```
[emoji] [verdict phrase]

[two to four plain sentences: what is asked, what you found, what should happen next]

| Verdict   | Priority              | Difficulty   | Why               |
| :-------- | :-------------------- | :----------- | :---------------- |
| [verdict] | [priority] ([source]) | [difficulty] | [one-line reason] |

**Author:** [username] · **Assignee:** [usernames, or "none"] · **PRs/MRs:** [each linked PR/MR with its state, or "none"]

<details>

<summary>Agent Triage: #[number] - [commit] - [datestamp]</summary>

[what you found, with `path:line` citations; related issues; a suggested approach; open questions]

</details>
```

`[emoji]` is 🟢 for `ready`, 🟡 for `needs-info`, 🟠 for `duplicate`, 🔴 for `decline`, and 🟣 for `done`. `[commit]` is the short SHA of the primary you read, and `[datestamp]` is today's date as `YYYY-MM-DD`.

Keep the table and the `Agent Triage:` line in exactly this shape: `triage-issues` finds triages by that line and reads the table row with a script.

## 6. Post

Show the review to the user and post it as an issue comment.

Never close, edit, or assign the issue: flag a duplicate and let a human close it. Add a label only if the user names it, and that includes `llm::` labels, which start automated pipelines on some projects.
