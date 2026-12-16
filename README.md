<h1 align="center">MagicMtn Provider SDK</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo-light.svg" alt="MagicMtn logo" width="180" height="180">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/useMagicMtn/provider-sdk/releases/latest"><img src="https://img.shields.io/github/v/release/useMagicMtn/provider-sdk" alt="Latest release"></a>
  <a href="https://crates.io/crates/magicmtn-sdk"><img src="https://img.shields.io/crates/v/magicmtn-sdk?label=magicmtn-sdk" alt="magicmtn-sdk on crates.io"></a>
  <a href="https://crates.io/crates/magicmtn-provider-framework"><img src="https://img.shields.io/crates/v/magicmtn-provider-framework?label=magicmtn-provider-framework" alt="magicmtn-provider-framework on crates.io"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/useMagicMtn/provider-sdk" alt="Apache 2.0 license"></a>
  <a href="https://app.codecov.io/gh/useMagicMtn/provider-sdk"><img src="https://codecov.io/gh/useMagicMtn/provider-sdk/branch/main/graph/badge.svg" alt="Code coverage"></a>
</p>

<p align="center"><a href="examples/minimal-provider">Echo example</a> &nbsp;•&nbsp; <a href="docs/integration.md">Integration guide</a> &nbsp;•&nbsp; <a href="CONTRIBUTING.md">Contributing</a> &nbsp;•&nbsp; <a href="CHANGELOG.md">Changelog</a></p>

Connect a model, sandbox, image registry, or search service to [MagicMtn](https://github.com/useMagicMtn/magicmtn) with Rust. A provider runs as a separate executable. MagicMtn starts it, discovers its capabilities, and sends requests over standard input and output.

## Add the SDK to a provider

Install [Rust and Cargo](https://rustup.rs/), then run this command in your provider’s Rust project.

```sh
cargo add magicmtn-sdk magicmtn-provider-framework
```

Implement a [backend trait](https://docs.rs/magicmtn-sdk/) and pass it to a [framework runner](https://docs.rs/magicmtn-provider-framework/). The [echo provider](examples/minimal-provider/src/main.rs) shows how to pair `InferenceBackend` with `run_inference`.

## Try the echo provider

From the root of this SDK repository, run the conformance tests. The example runs locally without an account, API key, or MagicMtn server.

```sh
cargo test --locked -p minimal-magicmtn-provider
```

The [host test](examples/minimal-provider/tests/conformance.rs) sends `{"message":"hello"}` three times. It checks that each reply contains the original message and that the same process handled all three requests. Follow the [example walkthrough](examples/minimal-provider/README.md) to adapt it to your service.

## Choose a backend

[**magicmtn-sdk**](rust/magicmtn-sdk/src/lib.rs) defines the traits and request types. Implement the traits your service supports. A single provider can handle several kinds of work.

| Interface                    | Responsibility                      | Definition                                                                 |
| ---------------------------- | ----------------------------------- | -------------------------------------------------------------------------- |
| `SandboxBackend`             | Create and operate sandboxes        | [`lib.rs`](rust/magicmtn-sdk/src/lib.rs)                                   |
| `InferenceBackend`           | Invoke local or hosted models       | [`inference.rs`](rust/magicmtn-sdk/src/inference.rs)                       |
| `InferenceDeploymentBackend` | Manage inference serving resources  | [`inference_deployment.rs`](rust/magicmtn-sdk/src/inference_deployment.rs) |
| `ImageRegistryBackend`       | Store and retrieve container images | [`image_registry.rs`](rust/magicmtn-sdk/src/image_registry.rs)             |
| `SearchEngineBackend`        | Search the web for ranked sources   | [`search_engine.rs`](rust/magicmtn-sdk/src/search_engine.rs)               |

[**magicmtn-provider-framework**](rust/magicmtn-provider-framework/src/lib.rs) handles discovery, request dispatch, and shutdown. Choose a runner such as `run_inference` or `run_sandbox` and advertise the operations your backend implements. Reserve stdout for protocol messages.

For services that require credentials, use the credential broker and [ProviderSetup](rust/magicmtn-sdk/src/provider_setup.rs). Keep connection options separate from secrets and preserve the upstream account identity when rotating credentials. The [setup and packaging guide](https://github.com/useMagicMtn/magicmtn/blob/main/docs/provider-setup.md) covers configuration and runtime bundles.

## Embed a host

To install packages, inspect manifests, and call providers from a Rust application, enable the framework’s [host API](https://docs.rs/magicmtn-provider-framework/latest/magicmtn_provider_framework/host/).

```sh
cargo add magicmtn-provider-framework --features host
```

If only your tests launch providers, add `--dev` to that command. See the [integration guide](docs/integration.md) for model discovery, search requests, error reporting, and message limits.

## Submit a provider to the Registry

Follow [Add a provider to the Registry](https://magicmtn.ai/docs/providers/add-a-provider/) to test your implementation and document each capability. Publish your provider on GitHub under an open-source license, then [submit a provider issue](https://github.com/useMagicMtn/provider-sdk/issues/new?template=provider-submission.yml) for review.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and testing. Please [report vulnerabilities privately](SECURITY.md).

Licensed under the [Apache License 2.0](LICENSE).
