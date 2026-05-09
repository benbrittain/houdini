---
'houdini-svelte': patch
---

forward `abortController` through the network path of `query.fetch` (it was already typed and forwarded on the cache-prefetch path, but dropped on the main request)
