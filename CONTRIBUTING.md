# Contributing to the MagicMtn Provider SDK

Start with the [echo provider](examples/minimal-provider/README.md) to see a complete request travel from a host to a provider and back.

## Set up your checkout

Install [Rustup](https://rustup.rs/) and a native linker. On macOS, install the Xcode Command Line Tools. On Ubuntu, install `build-essential`. Rustup reads [rust-toolchain.toml](rust-toolchain.toml) and selects Rust 1.100.0 with Clippy and rustfmt.

Run these commands from the repository root.

```sh
cargo build --workspace --all-features --locked
cargo test --workspace --all-features --locked
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo doc --workspace --all-features --no-deps --locked --open
```

The [workspace](Cargo.toml) includes both libraries and the example. Run `cargo test --locked -p magicmtn-sdk --test wire` for protocol fixtures or `cargo test --locked -p magicmtn-provider-framework --features host` for the host and process boundary tests.

## Test a provider against a local SDK

For a provider that depends on both crates through crates.io, put the following overrides in the provider’s local `.cargo/config.toml`. These paths assume the provider and SDK checkouts share a parent directory.

```toml
[patch.crates-io]
magicmtn-sdk = { path = "../provider-sdk/rust/magicmtn-sdk" }
magicmtn-provider-framework = { path = "../provider-sdk/rust/magicmtn-provider-framework" }
```

Run `cargo tree -p magicmtn-provider-framework` from the provider root and confirm both paths point to your checkout. Run the provider’s tests and keep machine-specific overrides out of the pull request.

## Review compatibility

- Add a regression test for each fix. Exercise new operations through the runner and host as well as the Rust trait.
- Check serialized requests and responses against the [wire fixtures](rust/magicmtn-sdk/tests/fixtures). Document how existing hosts and providers handle new fields or protocol versions.
- Keep secrets out of fixtures, logs, and failure context. Follow the [security policy](SECURITY.md) for private reports.
- Add a one-line entry under **Unreleased** in [CHANGELOG.md](CHANGELOG.md) for user-visible changes. Include migration steps under **Breaking** when an existing provider or host must change.

Explain the behavior, compatibility impact, and checks you ran in your pull request.

## Verify distribution packages

Run `cargo package --locked --workspace --exclude minimal-magicmtn-provider` from a clean checkout. Inspect both archives in `target/package` for the Apache 2.0 license and bundled configuration files. For each release, move the unreleased entries under a linked version heading with its UTC publication date, newest first.
