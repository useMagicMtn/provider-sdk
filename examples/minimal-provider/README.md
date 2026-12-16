# Build your first provider

The echo provider returns its input and process ID. It runs entirely on your machine.

## Run the example

From the SDK repository root, run the [conformance tests](tests/conformance.rs).

```sh
cargo test --locked -p minimal-magicmtn-provider
```

The tests launch the executable, send repeated requests, and shut it down. They also check that the host rejects packages with the wrong checksum or platform and avoids replaying a request after a timeout.

## Follow a request

1. In [main.rs](src/main.rs), `run_inference` registers the provider as `minimal` and advertises the `echo` task.
2. The host starts the executable and calls `Operation::Infer` with an `InferenceRequest`.
3. `Echo::infer` checks the task and returns the requested model name and a JSON object containing `value` and `pid`.
4. The framework serializes the reply and waits for the next request.

Try changing the message in the test’s `infer()` helper. Run the test again and update the expected value in `persistent_requests_and_shutdown` to match.

## Create a separate project

Copy this directory outside the SDK workspace. Keep the `[package]` section in the copy’s `Cargo.toml` and replace both dependency sections with the following. Cargo downloads [magicmtn-sdk](https://crates.io/crates/magicmtn-sdk) and [magicmtn-provider-framework](https://crates.io/crates/magicmtn-provider-framework) from crates.io. The tests enable the framework’s [host API](https://docs.rs/magicmtn-provider-framework/latest/magicmtn_provider_framework/host/) to launch the executable.

```toml
[dependencies]
magicmtn-sdk = "0.1.0"
magicmtn-provider-framework = "0.1.0"
anyhow = "1"
serde_json = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
magicmtn-provider-framework = { version = "0.1.0", features = ["host"] }
flate2 = "1"
tar = "0.4"
tempfile = "3"
sha2 = "0.10"
```

From the copied directory, run the tests to generate `Cargo.lock` and verify the standalone project.

```sh
cargo test
```

All three conformance tests should pass. Rename the executable in the manifest and the test’s `CARGO_BIN_EXE_` lookup together. Replace `Echo` with your backend and update the advertised tasks and tests. See the [integration guide](../../docs/integration.md) for handling failures and discovering models.
