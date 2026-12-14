# Provider integration guide

## Web search

Web search requests include a natural-language `query`, result limit, and domain filters. Optional `search_queries` supply short keyword hints for backends that separate retrieval queries from a research objective. `SearchRequest::new` leaves these hints empty, and empty hints are omitted from serialized requests. Use the constructor when building requests, then set the fields you need.

## Report actionable failures

Return [`ProviderFailure`](../rust/magicmtn-sdk/src/plugin.rs) with a safe message, stable reason, corrective action, and optional upstream status, retry delay, and context. Exclude credentials, prompts, response bodies, and raw exception text.

Set `package.metadata.magicmtn.protocol-version` to `4` for credentialed providers or `5` for credential-free providers, and use a host supporting that version. The framework preserves the legacy error format for v1/v2 sessions.

## Model discovery

Implement `InferenceBackend::list_models` and advertise `Capabilities::inference_model_discovery` to provide a configured backend's selectable chat models. Return `plugin::DiscoveredModel` values with model identity, display name, context/output limits, and `deployment_required`. Hosts invoke `Operation::InferenceModelsList` after connection or provider changes and cache its `Value::InferenceModels` result. Provider package inspection continues to work without contacting the backend.

The framework's inference runners dispatch this operation automatically. Custom credentialed dispatchers route it to the backend's `list_models` method. Providers using package-owned model choices can continue supplying `Capabilities::inference_models`; these choices remain separate from runtime discovery.

## Configure provider RPC message limits

Set message limits in `magicmtn.toml` before starting the server:

```toml
[defaults.transport]
max_message_bytes = 67_108_864

[provider.google.transport]
max_message_bytes = 134_217_728

[provider.aws.transport]
max_message_bytes = 134_217_728
```

Run `magic server start` in the directory containing the file, or select it with `magic server start --config /path/to/magicmtn.toml`. An absent default file uses the shared 64 MiB budget. An explicit path must exist. Each provider override replaces the global bound; other providers inherit it. Restart the server to apply changes.

Limits are positive integer byte counts for serialized messages, including the RPC frame newline. Invalid values, unknown fields, and unsupported settings prevent startup. Model context windows remain separate token limits.

SDK hosts load `host::configuration::Configuration` once, then pass its `message_limits()` result to `Registry::with_message_limits` before using the registry. The registry enforces the selected limit for each provider and supplies it to the child process, including when the child environment is cleared. Custom RPC dispatchers use `plugin::rpc::MessageLimit` for frame reads and writes.
