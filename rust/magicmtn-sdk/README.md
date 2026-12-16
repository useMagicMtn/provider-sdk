# MagicMtn SDK

Implement a MagicMtn provider in Rust. This crate defines the backend traits and the request and response types shared by providers and hosts.

```sh
cargo add magicmtn-sdk magicmtn-provider-framework
```

Choose the trait for your service. A single provider can implement several traits.

| Service              | Trait                        |
| -------------------- | ---------------------------- |
| Model inference      | `InferenceBackend`           |
| Inference deployment | `InferenceDeploymentBackend` |
| Sandbox compute      | `SandboxBackend`             |
| Image registry       | `ImageRegistryBackend`       |
| Web search           | `SearchEngineBackend`        |

Use [magicmtn-provider-framework](https://docs.rs/magicmtn-provider-framework) to run your backend as a provider executable. The [echo provider](https://github.com/useMagicMtn/provider-sdk/tree/main/examples/minimal-provider) implements inference and includes a test that calls it from a host.

[API reference](https://docs.rs/magicmtn-sdk) · [Integration guide](https://github.com/useMagicMtn/provider-sdk/blob/main/docs/integration.md)
