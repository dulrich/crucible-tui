# Host setup: Rust prerequisites and install

Moved out of the root `AGENTS.md` (read on demand).

## Rust host prerequisites and install

One-time, on a fresh host (`verify` never runs `rustup` or `cargo install`):

```bash
rustup toolchain install 1.99.1 --profile minimal -c clippy,rustfmt -t x86_64-unknown-linux-musl
cargo install cargo-auditable --locked
```

Use the explicit install (rustup's auto-install from `rust-toolchain.toml` fails on a default profile). Build with `bun run build:rust`; install is a symlink per binary that does not track source — **rebuild after any edit**, or the command silently runs the old code:

```bash
ln -sfn "$PWD/target/x86_64-unknown-linux-musl/release/mdview" ~/.local/bin/mdview       # from the repo root
ln -sfn "$PWD/target/x86_64-unknown-linux-musl/release/jsonedit" ~/.local/bin/jsonedit   # from the repo root
```
