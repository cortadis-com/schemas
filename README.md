# Cortadis schemas

Machine-readable descriptions of the Cortadis API. All four SDKs
([TypeScript](https://github.com/cortadis-com/sdk-typescript),
[Python](https://github.com/cortadis-com/sdk-python),
[Go](https://github.com/cortadis-com/sdk-go),
[Rust](https://github.com/cortadis-com/sdk-rust)) pin a tag of this repo and build or
check their types against it.

Don't edit these files here. They're generated from the Rust types in the server repo
([cortadis-com/cortadis](https://github.com/cortadis-com/cortadis)), and its
`schemas-publish` workflow pushes them here with a semver tag on every contract change.
Tests in the server repo check them, so an API change that isn't reflected here fails
CI there. See [CHANGELOG.md](CHANGELOG.md) for what each tag changed.

| File | What it describes | Generated from |
|---|---|---|
| `message.schema.json` | A message as a sender writes it (`MessageDraft`). JSON Schema 2020-12 | `crates/core/src/content.rs` |
| `openapi.json` | The REST API under `/v1`, plus the OAuth endpoints. OpenAPI 3.1 | `#[utoipa::path]` on the handlers in `crates/api`, bodies from `schemars` |
| `socket.schema.json` | Realtime socket frames at `GET /v1/socket`, both directions, tagged by `op`. JSON Schema 2020-12 | `crates/socket/src/frames.rs` |

## Regenerate

In the server repo:

```sh
UPDATE_SCHEMAS=1 cargo test -p cortadis-core --test content      # message.schema.json
UPDATE_SCHEMAS=1 cargo test -p cortadis-api --test openapi       # openapi.json
UPDATE_SCHEMAS=1 cargo test -p cortadis-socket --test schema     # socket.schema.json
```

Without `UPDATE_SCHEMAS`, the same tests fail when a file is stale.

## What the tests hold

- Every route the router registers under `/v1` is in `openapi.json` with the same
  methods, and so is every OAuth route. Nothing else is. The one exception is the
  dev-only `/v1/auth/dev`, which is left out. Routes outside the auth guard are marked
  public (`security: [{}]`).
- There are no untyped schemas (`{}`, a bare `object`, `additionalProperties: true`, an
  array without `items`) outside a short allowlist. Today the allowlist has one entry:
  the Vega-Lite `spec` of a `vega` block, which is the author's own JSON.
- In `openapi.json` and `socket.schema.json`, tagged enums are `oneOf` with a
  `discriminator`: message content on `type`, blocks on `block`, actions on `action`,
  socket frames on `op`.
- Every operation answers errors with the `Error` schema (`{ "error": { code, message } }`).
  The OAuth token and registration endpoints use `OAuthErrorBody` (RFC 6749) for their
  400 and 401 instead.

## Notes for SDK authors

- A type that reads differently on the way in than on the way out gets two schemas:
  `Name` for what the server sends and `NameInput` for what a client sends. No type in
  the current contract needs this.
- IDs are strings with a fixed prefix and a `pattern` (`room_`, `ag_`, `msg_`, ...).
- An optional field the server leaves out isn't in `required`. A field it sends as
  `null` is required and nullable.

The server repo's own site generates from these files too:
`site/src/lib/message.schema.ts` and `site/src/lib/api.schema.ts`, from
`message.schema.json` and `openapi.json` (`pnpm schema` in `site/`; `pnpm check` fails
when either is stale).

## Docs and license

The docs are at [docs.cortadis.com](https://docs.cortadis.com).

MIT. See [LICENSE](LICENSE).
