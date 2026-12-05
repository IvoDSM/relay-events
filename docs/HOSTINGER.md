# Hostinger Node.js hosting notes

Relay’s private application source is not published in this repository. When the
app is deployed to Hostinger Business Node.js hosting, the platform’s LiteSpeed
/`lsnode` loader starts the process with `require()` on the configured entry
file (`PassengerStartupFile`).

## Symptom

If the ESM entry graph contains **top-level await**, Node throws:

```text
Error [ERR_REQUIRE_ASYNC_MODULE]: require() cannot be used on an ESM graph
with top-level await
```

Hostinger then serves **HTTP 503** for dynamic routes while static assets may
still respond 200.

## Required entry shape

Use a **CommonJS wrapper** as the Hostinger entry (for example `dist/boot.cjs`)
that dynamically imports the real ESM bundle:

```js
"use strict";
import("./boot.js").catch((err) => {
  console.error(err);
  process.exit(1);
});
```

And/or ensure the ESM production bootstrap does **not** use top-level `await`
(wrap startup in an async IIFE that is not awaited at module scope).

Configure Hostinger build settings with:

- `appType`: `hono`
- `nodeVersion`: `22`
- `entryFile`: `dist/boot.cjs` (or another require()-safe file)
- `buildScript`: as used by the private package (demo builds may be a no-op)

Do not commit secrets (`.env`, API keys, database URLs) into any deploy archive.
