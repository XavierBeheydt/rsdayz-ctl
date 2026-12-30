# Repository layout

Where things live. Read this before creating a file or a directory; if nothing
fits, ask instead of adding a top-level directory.

| Path                    | Content                                         |
| ----------------------- | ----------------------------------------------- |
| `.agents/instructions/` | Agent instructions                              |
| `.worktrees/`           | Git worktrees, ignored by git                   |
| `src/`                  | The crate                                       |
| `.editorconfig`         | Indentation and line length, for every editor   |
| `.gitattributes`        | Line endings                                    |
| `.gitignore`            | Files git ignores                               |
| `AGENTS.md`             | Entry point of the agent instructions           |
| `Cargo.lock`            | Exact dependency versions, written by Cargo     |
| `Cargo.toml`            | The crate: metadata, dependencies, lints        |
| `clippy.toml`           | Clippy settings that Cargo.toml cannot hold     |
| `LICENSE`               | MPL-2.0                                         |
| `README.md`             | Presentation of the project                     |
| `rust-toolchain.toml`   | Rust version, installed by rustup               |

## Rules

- Build outputs and generated files are never committed.
- A new directory or a new kind of file updates this page in the same change.
