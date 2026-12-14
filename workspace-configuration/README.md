# Kaiden Workspace Configuration

This directory contains the specification of the workspace configuration.

## What it is

A workspace configuration describes what a workspace sandbox is made of. It is a JSON file, `.kaiden/workspace.json` in the sources directory of the workspace.

It is a file format, not an HTTP API: `openapi.yaml` is an OpenAPI document only so that types can be generated from its `WorkspaceConfiguration` schema. Its single `/` path exists to carry a full example.

## What it configures

- **Sandbox**: the container image, and the features added to it
- **Host access**: the directories mounted from the host, and the exposed ports
- **Environment**: environment variables and secrets
- **Agent**: the skills and MCP servers provided to the agent
- **Network**: which hosts the workspace can reach
- **Presets**: predefined settings provided by extensions

`openapi.yaml` is the reference for the exact fields, and contains a complete example.

## Packages

- [`typescript/`](typescript/) - `@openkaiden/workspace-configuration`: types
- [`go/`](go/) - `github.com/openkaiden/kdn-api/workspace-configuration/go`: types
- [`rust/`](rust/) - `kdn-workspace-configuration`: types
