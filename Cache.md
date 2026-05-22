# Cache

`pocker cache` manages pocker's local blob and partial-download cache.

Delete cached blobs and partial downloads:

```bash
pocker cache clean
```

Use `--cache-dir` to choose a non-default cache location:

```bash
pocker --cache-dir ./pocker-cache pull alpine:latest
```
