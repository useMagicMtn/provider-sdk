# MagicMtn Provider Framework

Run a MagicMtn provider as a persistent process or call providers from a Rust application.

## Run a provider

```sh
cargo add magicmtn-provider-framework magicmtn-sdk
```

Implement a backend from [magicmtn-sdk](https://docs.rs/magicmtn-sdk) and pass it to the matching runner. For example, the [echo provider](https://github.com/useMagicMtn/provider-sdk/tree/main/examples/minimal-provider) passes its inference backend and supported tasks to `run_inference`. The runner handles discovery, dispatch, and shutdown. Send logs to stderr because the runner uses stdout for replies.

## Embed a host

```sh
cargo add magicmtn-provider-framework --features host
```

The [host module](https://docs.rs/magicmtn-provider-framework/latest/magicmtn_provider_framework/host/) lets you install provider packages, inspect manifests, and call providers. The [conformance test](https://github.com/useMagicMtn/provider-sdk/blob/main/examples/minimal-provider/tests/conformance.rs) shows how to send multiple requests to one process.
