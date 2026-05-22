# Serve

`pocker serve` exposes the local pocker cache as an OCI registry-compatible
cache.

Serve the local cache:

```bash
pocker serve --listen 0.0.0.0:5000
```

By default, `pocker serve` is cache-only and returns `404` for missing content.
Allow the serving instance to fetch missing manifests and blobs from upstream
registries:

```bash
pocker serve --listen 0.0.0.0:5000 --pull-missing
```

Clients can pull through the cache with `--cache-from`:

```bash
pocker pull --cache-from http://cache.example:5000 alpine:latest
```

Upstream auth for `pocker serve --pull-missing` is resolved on the serving
instance. Client credentials are not forwarded to the cache server.
