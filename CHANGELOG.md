# Changelog

User-visible changes grouped by SDK release, newest first. Dates are publication dates in UTC.

## Unreleased

- Build Rust providers for sandbox compute, model inference, inference deployments, image registries, and web search with `magicmtn-sdk`.
- Serve requests through persistent provider processes with `magicmtn-provider-framework`.
- Enable the framework’s `host` feature to install packages, verify checksums, discover capabilities, and manage provider processes.
- Test the echo provider against the workspace SDK with `cargo test --locked -p minimal-magicmtn-provider`.
