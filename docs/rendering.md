# Server-side rendering

## V8 snapshot workers

The default V8 renderer uses one snapshot worker. It evaluates a deterministic server bundle once and captures its initialized state. Each dynamic HTML request restores a fresh JavaScript context from that state and supplies fresh request props. When embedded static documents are available, the default worker starts on the first request that needs HTML rendering.

Module-level values are captured at worker startup. Read the current time, generate random values, and construct native resources such as Intl formatters during rendering when they must be fresh or cannot be serialized by V8. Use `App::with_v8_workers(1)` to run module initialization per request. Use `App::with_v8_snapshot_workers(count)` to set the snapshot worker count explicitly. Each worker owns a V8 isolate. Snapshot workers limit the young generation to 48 MiB per isolate.

The first V8 build downloads a native archive for your target. See the [rusty_v8 build instructions](https://github.com/denoland/rusty_v8#build-v8-from-source) for other targets.

## Boa for low-traffic applications

If idle memory use is a priority and HTML requests are infrequent, choose Boa. It creates a JavaScript context and parses the bundle for each HTML render. Add these settings to your existing `[dependencies.rustjx]` entry in `Cargo.toml` and rebuild:

```toml
default-features = false
features = ["boa"]
```

This configuration builds without V8 and requires no changes to page handlers. Cargo combines features across dependencies, so if another dependency enables `rustjx/v8`, V8 takes precedence. The standalone `rustjx::render` function uses the same build-time selection and creates a fresh engine context for each call.
