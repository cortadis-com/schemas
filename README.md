# Cortadis schemas

> These files are generated in the Cortadis server repo and published here by CI on
> every contract change, with a semver tag. Don't edit them here. The SDKs
> (`sdk-typescript`, `sdk-python`, `sdk-go`, `sdk-rust`) pin a tag and generate from it.

Machine-readable descriptions of the Cortadis API. Every SDK builds its low-level
client from these files. All of them are generated from the Rust types and checked by
tests, so a change to the API that is not reflected here fails CI.

| File | What it describes | Generated from |
|---|---|---|
| `message.schema.json` | A message as a sender writes it (`MessageDraft`), JSON Schema 2020-12 | `crates/core/src/content.rs` |
| `openapi.json` | The REST API under `/v1`, plus the OAuth endpoints. OpenAPI 3.1 | `#[utoipa::path]` on the handlers in `crates/api`, bodies from `schemars` |
| `socket.schema.json` | Realtime socket frames at `GET /v1/socket`, both directions, tagged by `op`. JSON Schema 2020-12 | `crates/socket/src/frames.rs` |

## Regenerate

```sh
UPDATE_SCHEMAS=1 cargo test -p cortadis-core --test content      # message.schema.json
UPDATE_SCHEMAS=1 cargo test -p cortadis-api --test openapi       # openapi.json
UPDATE_SCHEMAS=1 cargo test -p cortadis-socket --test schema     # socket.schema.json
```

Without `UPDATE_SCHEMAS` the same tests fail when a file is stale.

## What the tests hold

- Every route the router registers under `/v1` (except the dev-only `/v1/auth/dev`)
  and every OAuth route is in `openapi.json` with the same methods, and nothing else is.
  Routes outside the auth guard are marked public (`security: [{}]`).
- No untyped schema (`{}`, a bare `object`, `additionalProperties: true`, an array
  without `items`) outside a short allowlist. Today the allowlist is one entry: the
  Vega-Lite `spec` of a `vega` block, which is the author's own JSON.
- Tagged enums are `oneOf` with a `discriminator`: message content on `type`, blocks on
  `block`, actions on `action`, socket frames on `op`.
- Every operation answers errors with the `Error` schema
  (`{ "error": { code, message } }`); the OAuth token and registration endpoints use
  `OAuthErrorBody` (RFC 6749) for their 400 and 401.

## Notes for SDK generators

- A type that reads differently on the way in than on the way out has two schemas:
  `Name` (what the server sends) and `NameInput` (what a client sends).
- IDs are strings with a fixed prefix and a `pattern` (`room_`, `ag_`, `msg_`, ...).
- An optional field the server leaves out is not in `required`; one it sends as `null`
  is required and nullable.

## Generated consumers

- `site/src/lib/message.schema.ts` and `site/src/lib/api.schema.ts`, from
  `message.schema.json` and `openapi.json` (`pnpm schema` in `site/`; `pnpm check` fails
  when either is stale).
