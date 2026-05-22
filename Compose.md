# Compose

`pocker compose` reads Compose files directly. It does not shell out to the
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
