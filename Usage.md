# Usage

## Pulling Images

Pull one image into Docker:

```bash
pocker pull alpine:latest
```

Pull several images:

```bash
pocker pull alpine:latest busybox:latest
```

Download into pocker's cache without importing into Docker:

```bash
pocker pull --no-load alpine:latest
```

Pull a specific platform:

```bash
pocker pull --platform linux/arm64 ghcr.io/example/app:latest
```

Pull more than one image at a time:

```bash
pocker pull --max-parallel-images 4 alpine:latest busybox:latest
```

Increase layer download concurrency:

```bash
pocker pull --max-parallel-downloads 8 ghcr.io/example/app:latest
```

Increase blob retries on unstable links:

```bash
pocker pull --blob-retries 32 ghcr.io/example/app:latest
```

Retry retryable registry and blob failures indefinitely:

```bash
pocker pull --retry-forever ghcr.io/example/app:latest
```

Increase registry request retries for connection, pre-response, and retryable
HTTP failures:

```bash
pocker pull --request-retries 16 ghcr.io/example/app:latest
```

Pull a private image with explicit credentials:

```bash
printf '%s' "$REGISTRY_PASSWORD" | \
  pocker pull \
    --username my-user \
    --password-stdin \
    ghcr.io/example/private-image:latest
```

If explicit credentials are not supplied, pocker tries to use Docker's registry
auth configuration.

## Compose Projects

`pocker compose` parses Compose files directly. It does not shell out to the
Docker CLI or Docker Compose CLI.

Inspect the resolved pocker pull model:

```bash
pocker compose config --format json
pocker compose config --images
pocker compose config --services
pocker compose config --pull-plan
pocker compose -f docker-compose.prod.yml config --images api worker
```

`pocker compose config --format json` prints pocker's resolved pull model, not
Docker Compose's full canonical configuration. Build-only services without an
`image` are listed as skipped because there is no registry image for pocker to
pull.

Pull Compose service images:

```bash
pocker compose pull
pocker compose -f docker-compose.prod.yml pull api worker
pocker compose pull --max-parallel-images 4
```

Compose file discovery follows the usual default names and supports repeated
`-f/--file` flags. Image discovery supports service `image`, `.env`
interpolation, `include`, and `extends`.

## Cache Servers

Serve the local pocker cache as an OCI registry-compatible cache:

```bash
pocker serve --listen 0.0.0.0:5000
```

By default, `pocker serve` is cache-only and returns `404` for missing content.
Allow the serving instance to fetch missing manifests and blobs from upstream
registries:

```bash
pocker serve --listen 0.0.0.0:5000 --pull-missing
```

Pull through a pocker cache server:

```bash
pocker pull --cache-from http://cache.example:5000 alpine:latest
```

The cache server sees normalized upstream image paths, so `alpine:latest` is
served through a path like
`cache.example:5000/registry-1.docker.io/library/alpine:latest`.

By default, cache misses fall back to the upstream registry. Require all content
to come from the cache server:

```bash
pocker pull --cache-from http://cache.example:5000 --cache-only alpine:latest
```

Upstream auth for `pocker serve --pull-missing` is resolved on the serving
instance. Client credentials are not forwarded to the cache server.

## Cache Maintenance

Delete cached blobs and partial downloads:

```bash
pocker cache clean
```

Use `--cache-dir` to choose a non-default cache location:

```bash
pocker --cache-dir ./pocker-cache pull alpine:latest
```

## Docker Image Helpers

These commands are available, but they are not pocker's main workflow.

```bash
pocker image ls
pocker image inspect alpine:latest
pocker image save alpine:latest --output alpine.tar
pocker image load --input alpine.tar
```

`pocker images` is an alias for `pocker image ls`.
