# TypeScript API handlers (Experimental)

## Native V8 runtime

Enable the optional `handlers` feature to use `rustjx::handler::install_web`
in a fresh V8 context for trusted server code. Page rendering does not install
these globals. The initial subset includes buffered Request and Response,
Headers with separate Set-Cookie values, URL and URLSearchParams, UTF-8 codecs
and base64 helpers. Streams, multipart bodies and full browser compatibility
are outside this subset. This API is not a security boundary.

`Handler::new(source, env)` accepts a trusted IIFE with a
`RustJXHandler.default(request, env)` export returning a Response or promise.
`run` creates a fresh isolate, with at most eight active calls per handler,
a 15-second deadline and 256 host operations. AsyncLocalStorage supports
run and getStore. Timers are request-local. Fetch requires an explicit
`allow_origin("https://example.com")` per origin and buffers up to 1 MiB.
Aborting rejects the JS promise and cancels pending host work on the next
drain. A remote server may already have received the request. No background
work is guaranteed after return. When embedding in a custom Tokio runtime,
set `thread_stack_size(rustjx::SSR_STACK_SIZE)` as the built-in server does.

## Web Crypto

Web Crypto includes secure random values, UUID v4, SHA-256/384/512, HMAC
with those hashes, and AES-GCM with 128 or 256-bit keys, 96-bit IVs and
128-bit tags. Use a fresh unique IV for every encryption with a given key.
Only raw non-extractable secret keys are accepted. Unsupported algorithms
and usages reject. The isolate and its scripts must be trusted with all key material.

## PostgreSQL

Enable `postgres` and pass a dedicated, least-privileged DSN to
`handler.postgres(dsn)?` to expose `RustJX.postgres()`. Only a literal loopback
address or absolute Unix socket is supported, without TLS. The DSN stays in Rust.
The trusted bundle can run arbitrary SQL as this role. Never grant this
capability to untrusted code. The adapter implements connect, query and release
for the Kysely PostgreSQL driver. Transactions must use one checked-out client.
Commands run in order per client. Each request allows up to four clients,
1,024 rows and 1 MiB of serialized row data per query. Supported result types
include text, booleans, integers (bigint as string), floats, JSON and timestamps.
Unsupported result column types are rejected before execution. If multiple
columns have the same name, only the last one is returned and checked.
Infinite timestamps return JavaScript `Infinity` or `-Infinity`. If a value cannot be
decoded, the query rejects with `RUSTJX_RESULT_DECODE`. Check the outcome before
retrying a write, since the server may already have applied it.
The command field assumes a simple leading SQL verb. A failed transaction
reports ROLLBACK on COMMIT. Result limits reject with `RUSTJX_RESULT_LIMIT`.
The statement may already have taken effect. Roll back an explicit transaction
or check the outcome before retrying a write. To bound driver buffering,
a single server message over 1 MiB plus 64 KiB of protocol headroom closes
the connection. After a result limit or decoding error, the adapter spends
up to 250 ms discarding up to 1,024 more rows. If the response is still
incomplete, it closes the connection. When `error.connectionClosed` is true,
release that client and obtain a new one. No cursors or COPY.

To exercise the database tests, set `RUSTJX_TEST_DATABASE_URL` to a disposable
local database and run
`cargo test --locked --features postgres handler::postgres::tests -- --ignored`.

## Mounting a TypeScript handler

The optional `handlers` feature supports trusted server code only. Compile
the entry using the native CLI and embed it in your Rust executable.
Keep the output outside public assets. The CLI uses the pinned native
esbuild binary and expects imported packages to be available during the build.

```sh
cargo rustjx server-bundle handlers/auth.ts target/private/auth.js
```

For [the Better Auth example](../examples/better-auth/auth.ts), enable
`postgres` (which includes `handlers`). In the Rust startup function,
mount the handler on the existing app. Supply only the required environment
values. Use a canonical public HTTPS origin and the provider callback
`/api/auth/callback/github`.

```rust,ignore
use rustjx::handler::Handler;
use std::env::var;

let origin = var("BETTER_AUTH_URL")?;
let auth = Handler::new(
    include_str!(concat!(env!("CARGO_MANIFEST_DIR"), "/target/private/auth.js")),
    serde_json::json!({
        "BASE_URL": origin,
        "SECRET": var("BETTER_AUTH_SECRET")?,
        "GITHUB_CLIENT_ID": var("GITHUB_CLIENT_ID")?,
        "GITHUB_CLIENT_SECRET": var("GITHUB_CLIENT_SECRET")?,
    }),
)?
.postgres(&var("AUTH_DATABASE_URL")?)?
.allow_origin("https://github.com")?
.allow_origin("https://api.github.com")?;
let app = app.api("/api/auth/{*path}", auth.routes(&origin)?);
```

The HTTP adapter builds URLs from the configured origin, removes forwarding
headers, preserves multiple cookies and limits buffered bodies to 1 MiB.
Use a reverse proxy with request limits. Run migrations separately and
configure persistent rate limiting for production. Request-local isolates
do not share in-memory rate counters. This experimental runtime does not
provide tenant isolation. Never pass customer projects or unreviewed code to it.

### Reproduce the OAuth integration test

With Better Auth 1.7.30 available to the example's module resolver,
compile the example and point the test at an **empty, disposable** local
PostgreSQL database. The test creates tables in that database. The SQL
fixture is only for the test. Use your installed version's migrations for
application data.

```sh
cargo run --locked --manifest-path cli/Cargo.toml -- server-bundle examples/better-auth/auth.ts target/test-auth.js
export RUSTJX_TEST_AUTH_BUNDLE="$PWD/target/test-auth.js"
# Set RUSTJX_TEST_DATABASE_URL to the disposable database.
cargo test --locked --features postgres --lib github_session -- --ignored
```

The test drives the app router, OAuth state persistence, callback and
session lookup. A test-only script supplies GitHub responses. No provider
credentials or network access are needed for the test.

## Optional Node endpoints

Build each endpoint separately. The default `auto` mode selects native V8
unless the bundled output imports a Node built-in, or the entry explicitly
requests Node. The CLI uses the TypeScript syntax tree and esbuild metadata.
It never starts Node to analyze code. Type-only imports and comments do
not opt in. The native build resolves installed packages such as `process`
and `process/browser` first. Use `node:process` to explicitly request the
built-in module. Each file can export a default function or named HTTP methods
such as `GET` and `POST`. A named method takes precedence over the default.

```sh
cargo rustjx server-bundle examples/hybrid/native.ts target/private/native.js
cargo rustjx server-bundle examples/hybrid/node.ts target/private/node.js
```

For dynamic dependencies, native addons and packages exposing different
browser and Node implementations, select the runtime explicitly in the entry.

```ts
export const runtime = "nodejs";
```

The same modes are available as `--runtime=auto`, `--runtime=native` and
`--runtime=nodejs` after the output path. A conflicting selection or a
detected Node import in native mode fails the build. Automatic detection
cannot infer every dependency on Node globals or computed imports. A
failed native request is never retried in Node.

Enable the opt-in `node-handlers` Cargo feature to mount mixed endpoints.
`Handler::new` stays native-only and rejects Node bundles. Only use
`Handler::auto` for reviewed server entries that may run with **full Node
permissions**. The executable path is supplied by the Rust application.
No request header, URL or query parameter chooses the runtime.

```rust,ignore
use rustjx::handler::Handler;
use serde_json::json;

let node = "/usr/bin/node";
let native = Handler::auto(
    include_str!(concat!(env!("CARGO_MANIFEST_DIR"), "/target/private/native.js")),
    json!({}), node,
)?;
let hash = Handler::auto(
    include_str!(concat!(env!("CARGO_MANIFEST_DIR"), "/target/private/node.js")),
    json!({}), node,
)?;
let app = app
    .api("/status", native.routes(&origin)?)
    .api("/hash", hash.routes(&origin)?);
```

- Native routes and SSR run without a Node installation. A Node route
  starts one private Node 22+ worker on its first request, reuses it
  serially across calls and retires it after 30 seconds idle. Register a
  fresh handler per endpoint. Clones share a worker and module globals.
  Keep request-specific data out of globals.
- Local code is compiled to CommonJS. External packages must be installed
  in the application working directory and loadable via require. Top-level
  await in bundled sources is unsupported. The worker starts with a cleared
  process environment except for Windows startup paths (`SystemRoot`, `TEMP`,
  `TMP`) on Windows. Read explicitly passed configuration from the second
  handler argument. The worker receives a one-time handshake over stdin.
  Framed messages use a private Unix socket or Windows named pipe. Application
  stdout and stderr are discarded. The host writes a fixed failure category to stderr
  without exception text, request data or configuration. Frames are capped
  at 32 MiB in and 5 MiB out.
- Each request has a 15-second execution budget including worker queueing.
  A crashed or interrupted worker is discarded. The next request can
  start a new one. The native fetch allowlist and native PostgreSQL grant
  are unavailable to Node endpoints. Node can access the filesystem and
  network with the service account's privileges. **Never load tenant code
  into this host process.** Enforce tenant resource and network restrictions
  outside the runtime in the deployment sandbox.

To run the mixed-router and worker lifecycle tests, build the CLI, set
`RUSTJX_TEST_CLI` to its absolute path and `RUSTJX_NODE_BIN` to the absolute
Node executable path, then run
`cargo test --locked --features node-handlers --lib handler::node -- --include-ignored`.
