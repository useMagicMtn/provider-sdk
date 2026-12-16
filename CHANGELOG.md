# Changelog

User-visible changes grouped by SDK release, newest first. Dates are publication dates in UTC.

## Unreleased

- Document how to build a standalone provider with the published crates and enable the host API for tests.

- Add setup guides for both Rust crates and include the optional host API in the framework’s docs.rs documentation.

## [0.1.0](https://github.com/useMagicMtn/provider-sdk/releases/tag/v0.1.0) — 2026-12-15

- Build Rust providers for sandbox compute, model inference, inference deployments, image registries, and web search with `magicmtn-sdk`.
- Serve requests through persistent provider processes with `magicmtn-provider-framework`.
- Enable the framework’s `host` feature to install packages, verify checksums, discover capabilities, and manage provider processes.
- Test the echo provider against the workspace SDK with `cargo test --locked -p minimal-magicmtn-provider`.
