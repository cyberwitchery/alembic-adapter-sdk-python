# protocol reference

an external adapter exchanges one json request and one json response over
stdin/stdout. every request carries a `version` (currently `1`) and a `method`.
the sdk parses the payload into typed objects and serializes your results back,
so you rarely touch the raw json.

## methods

| method           | you receive                | you return                  |
| ---------------- | -------------------------- | --------------------------- |
| `read`           | `schema`, `types`, `state` | `list[ExternalObject]`      |
| `write`          | `schema`, `ops`, `state`   | `ApplyReport`               |
| `ensure_schema`  | `schema`                   | `ProvisionReport`           |
| `preview_schema` | `schema`                   | `ProvisionReport` or `None` |
| `capabilities`   | nothing                    | `Capabilities`              |

`ensure_schema` is called before `write`: on every `apply` in alembic 0.14, only
on `apply --provision` from 0.15 on.

`preview_schema` is called at plan time, and again on apply, to show what
`ensure_schema` would provision without writing; from 0.15 on, a plain `apply`
refuses when the preview lists anything. the default is an empty report,
matching the default `ensure_schema`, so override both or neither. `None` says
the adapter cannot preview, and the host then refuses every apply unless
`--allow-delete` is passed, from 0.15 on together with `--provision`.

`capabilities` is called once when the host constructs the backend. it reports
the adapter's role: `adapter` (read+write, the default), `emitter` (write-only),
or `observer` (read-only). an adapter that answers `capabilities` with an error
defaults to `adapter` on the host side.

`setup` is the `setup:` block from the backend config (parsed json, usually a
dict); `Adapter.setup` is called once before each request, ahead of the method.

a version mismatch, malformed json, or a non-object request is answered with an
`{"ok": false, "error": ...}` response rather than a crash.

## the model

the typed model mirrors alembic's ir:

- **`Op`** is `Create`, `Update`, or `Delete`; dispatch with `isinstance`.
  `Create` and `Update` carry the full desired `Object`. `Update` also carries
  `changes` (a list of `FieldChange`) and `backend_id`. `Delete` carries `key`
  and `backend_id`.
- **`Object`** has `uid`, `type_name`, `key`, and `attrs`.
- **`ExternalObject`** is what `read` returns: `type_name`, `key`, `attrs`, and
  an optional `backend_id`.
- **`AppliedOp`** records one applied operation in an `ApplyReport`: `uid`,
  `type_name`, an optional `backend_id`, and `adopted`, set when a create bound
  an existing object with the same key instead of creating one. the host
  refuses that under a `--no-adopt` plan, and needs alembic 0.14 or later to
  read it.
- **`Capabilities`** is what `capabilities` returns: a `role` of `"adapter"`,
  `"emitter"`, or `"observer"`.
- **`State`** holds the engine's `uid -> backend_id` mappings.
  `state.backend_id(type_name, uid)` looks up an object's existing backend id,
  so renames stay stable.
- **`Schema`** parses into `TypeSchema` / `FieldSchema` / `FieldType`, so
  schema-driven adapters can, for example, find reference fields via
  `field.type.kind == "ref"` and `field.type.target`.

## wire shapes

the request envelope flattens the method-specific fields next to `version`,
`setup`, and `method`. a `read` request looks like:

```json
{
  "version": 1,
  "setup": { "host": "http://localhost:8080" },
  "method": "read",
  "schema": { "types": {} },
  "types": ["dcim.device"],
  "state": { "mappings": {} }
}
```

a successful response wraps the result:

```json
{ "ok": true, "result": [ /* ExternalObject list, ApplyReport, ... */ ] }
```

and a failure carries a message instead:

```json
{ "ok": false, "error": "explain what went wrong" }
```

for the full request/response shapes of every method, see alembic's
[external adapter documentation](https://github.com/cyberwitchery/alembic/blob/main/docs/external-adapters.md).
