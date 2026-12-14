# Kaiden

This repository contains the specifications shared between Kaiden components, and the code generated from them.

## Which one do I need?

| Directory | What it describes | Use it when |
|---|---|---|
| [`api-server/`](api-server/) | The REST API that a running Kaiden application exposes on `127.0.0.1`: list gateways, list and delete sandboxes | You write a client that talks to a running Kaiden, such as the Kaiden CLI (kdn) |
| [`workspace-configuration/`](workspace-configuration/) | The format of a workspace configuration file (`.kaiden/workspace.json`): image, mounts, environment, MCP servers, network, ... | You read, write or validate a workspace configuration |

`api-server/` is an HTTP API. `workspace-configuration/` is a file format: its specification is written as an OpenAPI document only to generate types from it.

## Packages

Each directory holds the specification and one package per language, generated from it.

| Directory | Specification | TypeScript (npm) | Go | Rust |
|---|---|---|---|---|
| [`api-server/`](api-server/) | `openapi.json` | [`@openkaiden/api-server-openapi-spec`](api-server/typescript/) | [`github.com/openkaiden/kdn-api/api-server/go`](api-server/go/) | [`kdn-api-server`](api-server/rust/) |
| [`workspace-configuration/`](workspace-configuration/) | `openapi.yaml` | [`@openkaiden/workspace-configuration`](workspace-configuration/typescript/) | [`github.com/openkaiden/kdn-api/workspace-configuration/go`](workspace-configuration/go/) | [`kdn-workspace-configuration`](workspace-configuration/rust/) |

The packages contain types only, except `@openkaiden/api-server-openapi-spec`, which also ships the specification and schema validators.

The Go and Rust sources are generated when a release is tagged, so use a release tag rather than `main`:

```toml
# Cargo.toml
kdn-api-server = { git = "https://github.com/openkaiden/kdn-api", tag = "vX.Y.Z" }
```

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
