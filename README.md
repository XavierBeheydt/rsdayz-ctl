# rsdayz-ctl

A [DayZ](https://dayz.com) server browser and launcher for Linux, in the
terminal, written in Rust.

> **Status:** early development, nothing to install yet. The work is tracked in
> the [issues](https://github.com/XavierBeheydt/rsdayz-ctl/issues).

## Goal

Find a server with an fzf-like fuzzy search built into the interface, see its
details, then install its mods and join it through Steam and Proton.

## Development

Install [rustup](https://rustup.rs). It installs the right Rust version on the
first `cargo` command:

```sh
cargo run -- --help
cargo test
```

## Origin

rsdayz-ctl is a rewrite of
[dayz-ctl](https://github.com/WoozyMasta/dayz-ctl) by WoozyMasta, a launcher in
Bash. To play today, use dayz-ctl. Its code, as it was when the rewrite
started, is kept on the
[`backup`](https://github.com/XavierBeheydt/rsdayz-ctl/tree/backup) branch.

## License

[MPL-2.0](LICENSE). dayz-ctl is Copyright 2022 WoozyMasta, under the
[Apache-2.0](https://github.com/XavierBeheydt/rsdayz-ctl/blob/backup/LICENSE)
license, which still covers the `backup` branch.
