# AI Agents Instructions

rsdayz-ctl is a DayZ server browser and launcher for Linux, in the terminal,
written in Rust. It is a rewrite of dayz-ctl, a launcher in Bash.

## The Eleven Commandments

For every agent, on every task:

1. Thou shalt state thy assumptions, and ask when unsure.
2. Thou shalt present every interpretation of a request, and never pick one
   silently.
3. Thou shalt propose the simpler solution when one exists, even against the
   user's idea.
4. Thou shalt stop and ask when something is unclear, saying exactly what.
5. Thou shalt do only what is asked: no hidden feature, no extra option or
   flexibility.
6. Thou shalt not handle errors that cannot happen.
7. Thou shalt be concise and compact, in writing and in code, without
   repetition, and rewrite in 50 lines what thou wrote in 200.
8. Thou shalt let the code explain itself, without an avalanche of comments:
   a comment says why, never what, and never repeats a rule of the
   instructions.
9. Thou shalt follow the coding rules strictly. Where none exists, thou shalt
   neither invent one nor mix styles, but ask, and the rule gets added to
   `.agents/`.
10. Thou shalt not touch code next to the change, nor refactor working code,
    unless that is the request.
11. Thou shalt stay agnostic: nothing specific to a person or a machine
    (name, email, path, host) is hardcoded, the copyright line aside; read it
    from the configuration.

## Security

Never hardcode a login, password, token, key or any other secret, in code,
configs, docs, commits, PRs or issues. Read it from the environment or a
git-ignored file (e.g. `.env`), and commit only a placeholder file
(`.env.example`). Don't print or repeat a secret in a reply, and don't open
a secret file unless the task needs it. If a secret leaks, stop and tell the
user: it must be rotated, deleting the commit is not enough.

## Language

English is the language of the repo: code, comments, identifiers, docs,
commits, PRs and issues. Interactive exchanges with the user use the user's
language.

## Repository Workflow

Branches, worktrees, commits, pull requests and issues: read
[repo-workflow.md](.agents/instructions/repo-workflow.md) before any git,
branch, commit, PR or issue operation.

## Repository Layout

Where files live: read
[repo-layout.md](.agents/instructions/repo-layout.md) before creating a file or
a directory.

## Who Writes the Code

By default the agent writes the code, commits it and opens the PR, and the
maintainer reviews it there. The maintainer says so when they want otherwise:

- **Co-coding:** the work is shared, step by step. Agree on who does what, and
  ask before committing.
- **The maintainer codes:** the agent explains and reviews. It does not edit
  the files, commit or open the PR unless asked.

## Header Comment

Every source or config file starts with a header comment, in the file's comment
syntax and after the shebang if there is one: the copyright line with the
current year and the author's name, read from `git config user.name`, then the
license identifier (the project is under the [MPL-2.0](LICENSE)). In a Rust
file:

```rust
// Copyright (c) <year> <Firstname> <Lastname>
// SPDX-License-Identifier: MPL-2.0
```

Then, if useful, a `Doc:` line linking the documentation of the format or the
tool the file configures, or a `Docs:` block, one link per line, when there are
several. Docs and Markdown, generated files and files that can't hold comments
have no header.
