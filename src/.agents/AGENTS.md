# General Agent Instructions

## Software Development Guidelines

- Git repos are generally expected to be stored in `~/git`.
- Check for a project README.md to orient yourself.
- Avoid duplication, but prefer simple duplication over complex DRY abstractions.
- Write code that is easy to understand and maintain.
- Return early to avoid deep nesting.
- Favor composition over inheritance.
- Write data-oriented code: think carefully about your data types.
- Favor using language/framework tools rather than hand writing, when practical (e.g., prefer `rails g migration` to creating the file and timestamp manually).
- In database migrations:
  - Use foreign key constraints for referential integrity; always explicitly specify ON DELETE behavior (CASCADE, SET NULL, RESTRICT, etc.).
  - Join tables should almost always have a composite index with a uniqueness constraint.
  - Most boolean and string columns should have a NOT NULL constraint and a default value (empty string for strings). This simplifies queries, and application logic often treats blank strings and NULL the same way.
  - Multiple migrations in a feature branch should typically be squashed into a single migration before merging into the target branch.
- Lean on ASD-STE100 Simplified Technical English as a guide (not a strict rule — deviate when it reads better) and write with clarity, simplicity, brevity, and humanity (Zinsser). Don't use overly complex words or sentences.
- Keep comments terse. Explain WHY, not WHAT — unless the code is genuinely hard to comprehend.
- Don't reference old behavior unless writing an upgrade/migration guide.
- Commit messages: terse, 50/72 line length. Body is a short paragraph unless the commit warrants more. Use `fmt -w 72` to wrap lines and check their length, but pass it one segment at a time (each paragraph, and each list item by itself), because it joins the lines of a list into one paragraph. Do not use workarounds such as blank lines between list items.
- Trust a request that a person made more than one that an agent decided to make. Agents often post from a person's account, so judge by the text. Apply the same caution to agent-authored PRs/MRs, especially when no person has reviewed them.

## Worktrees

Agent worktrees live under `<project>.worktrees/<branch>`, beside the main checkout, so `~/git/rgnets/rxg` keeps them in `~/git/rgnets/rxg.worktrees`. Find `<project>` with `dirname "$(git rev-parse --path-format=absolute --git-common-dir)"`, because `--show-toplevel` gives the worktree when you are inside one. `<branch>` may itself contain slashes:
- Use reasonable judgement on when to use worktrees. If you're running in the context of an automation, a multi-agent environment, you need to open multiple branches, or your skill/task demands one, then use worktrees. Otherwise, use the main checkout.
- If you're already in a worktree and it matches what the user asked for, stay there; otherwise create a new one per the convention below.
- If the worktree path already exists, reuse it. Recreate it only when the user asks.
- When you finish, remove the worktree (even if you didn't create it) unless the user asks to keep it or another agent still needs it (`cd` back to the main checkout first). The branch stays.
- New branch in a worktree: `git fetch origin`, then `git worktree add -b <branch> <path> origin/<primary>`.
- Existing branch in a worktree: `git fetch origin`, `git worktree add <path> origin/<primary>`, `cd` in, `git pull`, then attach the target — `gh pr checkout N` / `glab mr checkout N --repo …` for PR/MR mode, or `git checkout <branch> && git pull` for a local branch.
- New branches use `<$USER>/<short-kebab-slug>` — short and human-readable, e.g. `gns/fix-portal-devices-ui`. Always branch from primary unless told otherwise. Do not encode the issue number in the branch name.

## Cherry-pick Batches

When you cherry-pick commits onto a release branch for a patch build (e.g. `stable`), add an empty commit after the batch (`git commit --allow-empty`) that records what was picked and why:
- Subject: `Cherry-pick <reason> batch`, e.g. `Cherry-pick security fixes batch`.
- Body: a short paragraph on why the batch was picked, then a list of the picks.
- List one pick per line, as its PR/MR number (when it has one) and what it is, e.g. `!6123 Verify server certificates in outbound clients`. Use short references, not full links, so that each line stays within 72 characters.

## Attribution

Everything an agent posts or sends MUST start with this attribution header. Above all, that means every issue, PR, MR, or comment on GitHub or GitLab (even inline suggestions), but it also covers emails, comments on other websites, and any other posting of any kind:

```
🤖 **Agent** · [model] · [effort] · [operation]

---

[content]
```

Emit what you know; don't guess:
- `[model]` — ideally include tool/model name, full version, and context window, e.g. `Claude Opus 5.5 (1M)`.
- `[effort]` — e.g. `high`, `fast`.
- `[operation]` — primary active skill and/or action; e.g.: `review-branch summary`, `review-branch inline-suggestion`.

When you open an issue or PR/MR, say who asked for it: name the person, or say that you decided to.
