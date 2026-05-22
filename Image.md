# Image

`pocker image` provides small Docker image helper commands. These commands are
available, but they are not pocker's main workflow.

```bash
pocker image ls
pocker image inspect alpine:latest
pocker image save alpine:latest --output alpine.tar
pocker image load --input alpine.tar
```

`pocker images` is an alias for `pocker image ls`.
