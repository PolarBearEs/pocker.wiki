# Usage

Each command has its own page:

- [Pull](Pull)
- [Compose](Compose)
- [Serve](Serve)
- [Cache](Cache)
- [Image](Image)

Most users start with `pocker pull`:

```bash
pocker pull alpine:latest
```

For Compose projects:

```bash
pocker compose pull
```

For a shared cache:

```bash
pocker serve --listen 0.0.0.0:5000
```
