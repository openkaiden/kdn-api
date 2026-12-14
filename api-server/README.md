# Kaiden local API server

This directory contains the OpenAPI specification of the local API server of the Kaiden application.

## What it is

A running Kaiden application exposes a REST API on `127.0.0.1`. `openapi.json` describes it.

- The Kaiden application builds its routes and validates requests from this specification.
- Clients, such as the Kaiden CLI (kdn), use the types generated from it.

## What it offers

- **Gateways**: discover the gateways known to Kaiden
- **Sandboxes**: manage the Kaiden sandboxes of a gateway
- **Terminal**: connect to a terminal in a sandbox, over a WebSocket that is outside of the specification

`openapi.json` is the reference for the exact operations. A running Kaiden also serves it at `/api/openapi.json`.

## Calling the API

The port changes at each start, and every request needs a bearer token.
Both are in the owner-only `api-port` file of the Kaiden data directory (`~/.local/share/kaiden` unless `KAIDEN_HOME_DIR` is set): the port on the first line, the token on the second.

```shell
{ read -r PORT; read -r TOKEN; } < ~/.local/share/kaiden/api-port
curl -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:$PORT/api/gateways"
```

## Packages

- [`typescript/`](typescript/) - `@openkaiden/api-server-openapi-spec`: types, the specification and schema validators
- [`go/`](go/) - `github.com/openkaiden/kdn-api/api-server/go`: types
- [`rust/`](rust/) - `kdn-api-server`: types
