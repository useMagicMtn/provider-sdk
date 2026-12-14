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

Copy this directory outside the workspace. In the copied `Cargo.toml`, replace each SDK `path` entry with the same Git source, preserving the host feature for tests. Add a `rev` field with the same commit hash to all three entries to pin a revision.

```toml
[dependencies]
magicmtn-sdk = { git = "https://github.com/useMagicMtn/provider-sdk" }
magicmtn-provider-framework = { git = "https://github.com/useMagicMtn/provider-sdk" }
anyhow = "1"
serde_json = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
magicmtn-provider-framework = { git = "https://github.com/useMagicMtn/provider-sdk", features = ["host"] }
flate2 = "1"
tar = "0.4"
tempfile = "3"
sha2 = "0.10"
```

Run `cargo test` in the new project to generate its lockfile. Rename the executable in the manifest and the test’s `CARGO_BIN_EXE_` lookup together. Replace `Echo` with your backend and update the advertised tasks and tests. See the [integration guide](../../docs/integration.md) for handling failures and discovering models.
