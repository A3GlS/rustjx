# Static HTML generation

With the matching CLI and engine, `cargo rustjx build` generates static HTML by default. It runs the application's production route handlers at build time and embeds the resulting documents in the release executable. Concrete file routes without a Rust loader are discovered automatically, including variants for configured locales. Redirects keep their HTTP redirect behavior. Dev mode renders on request.

## Production URLs and SSR fallback

For a production origin, set `RUSTJX_PUBLIC_URL=https://example.com` both when building and serving. By default the build uses the configured local server address. The runtime falls back to SSR if the deployment origin or build ID differs. A static GET or HEAD bypasses the page loader and V8. Navigation JSON, query strings, mounted routes and unlisted paths keep their normal behavior.

## Disabling static HTML

To render all pages on request, set this top-level option in `.rustjx.config` and rebuild:

```toml
static_html = false
```

You can also start an existing executable with `RUSTJX_STATIC_HTML=0` to bypass its static documents. Restart without the override to serve them again.

## Routes with loaders or parameters

Use the optional top-level `static_paths = ["/pricing", "/blog/hello"]` list for public, concrete URLs backed by a loader or a parameterized route. A custom loader must use `page.session_independent()` and return a successful document. Keep authentication and visitor-specific redirects outside the exported handler. The generator rejects cookies, no-store responses and variation on request headers other than Accept.

## Custom Axum hosts and build pipelines

The built-in server handles the build command automatically. A custom Axum host can attach generated HTML with `let app = rustjx::built_html!(app);` and dispatch the CLI before binding its listener:

```rust,ignore
if rustjx::App::is_static_build() {
    return app.run_static_build().await;
}
let router = app.try_into_router(public_url)?;
```

For external build pipelines, `app.prerender(public_url, paths, directory).await?` and `app.with_static_dir(directory)` generate and serve a manifest and HTML files alongside the executable.
