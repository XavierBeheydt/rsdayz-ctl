# Repository workflow

Branches, worktrees, commits, pull requests and tracking.
Read this before any git, branch, commit, PR or issue operation.

## Branches

- `main`: the default branch, protected. It changes only through pull requests.
  Never commit directly on it.
- `backup`: the Bash code of dayz-ctl as it was when the rewrite started,
  protected and read-only. It is the reference for the features to port. Never
  commit to it, merge it or rebase it.
- Working branches: one per change, created from `origin/main`, named
  `<type>/<short-description>`, where `<type>` is a Conventional Commits type:
  `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`,
  `style` or `revert` (e.g. `feat/server-list`).

Never delete a branch, locally or on the remote, without asking the user first.
`main` and `backup` are permanent.

## Worktrees

All work happens in worktrees under `.worktrees/`, ignored by git, one per
branch and named after it:

```sh
NAME="feat/my-new-feature"
git fetch origin
git worktree add --no-track -b "$NAME" ".worktrees/$NAME" origin/main
```

Once the branch is merged and the user agrees, remove both:

```sh
git worktree remove ".worktrees/$NAME"
git branch -d "$NAME"
```

To read the Bash code: `git worktree add .worktrees/backup backup`.

## GitHub protections

The repository settings and the rulesets `main` and `backup` enforce the rules
of this page; read them with `gh api repos/{owner}/{repo}/rulesets`. Change
them only when the user asks.

## Commits

- Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):
  `type(scope): description`, with `!` before the colon or a `BREAKING CHANGE:`
  footer for a breaking change. The scope is the area touched (`agents`,
  `readme`, `tui`...).
- One commit is one change, as small as it can be. It builds and passes the
  tests on its own, so it can be reverted or bisected alone.
- An agent that writes the code commits, pushes the working branch and opens the
  PR without asking, unless the user chose to co-code or to code (see
  [AGENTS.md](../../AGENTS.md#who-writes-the-code)).

## Pull requests

- One PR is one subject. If its title needs an "and", split it.
- It targets `main`, its title follows Conventional Commits, and its description
  closes its issue (`Closes #<n>`).
- It is merged by the user, with a merge commit: never a squash, which would
  lose the atomic commits, nor a rebase, which would change their hashes.
- A review fix goes into the commit it corrects, not into a new one:

  ```sh
  git commit --fixup <commit>
  git rebase --autosquash origin/main
  git push --force-with-lease
  ```

- Unfinished code worth keeping lives in a draft PR, with the findings in its
  description.

## Tracking

The plan lives in the GitHub issues, not in a file of the repository. Milestones
group them.

- Every PR has an issue. An issue states its goal and how to verify it
  ("Done when").
- The issue "Porting inventory" lists the features of dayz-ctl that are not
  ported yet. A feature gets its own issue when the user chooses to build it.
- Do not create issues ahead of the user's decisions: propose them.
