# Runtime Requirements

Requirements depend on the command.

| Command | Requires Docker daemon? | Requires upstream registry access? | Notes |
| --- | --- | --- | --- |
| `pocker pull IMAGE` | Yes | Yes | Default mode imports the image into Docker after download. |
| `pocker pull --no-load IMAGE` | No | Yes | Downloads manifests, config, and layer blobs into pocker's cache only. |
| `pocker compose pull` | Yes, unless `--no-load` is used | Yes | Resolves Compose service images, then runs the same pull workflow. |
| `pocker compose config ...` | No | No | Reads local Compose files and environment files only. |
| `pocker serve` | No | No | Listens for registry API clients and serves only existing cache content. |
| `pocker serve --pull-missing` | No | Yes, on cache misses | Uses auth and registry settings from the serving machine. |
| `pocker cache clean` | No | No | Only modifies pocker's local cache directory. |
| `pocker image ...` and `pocker images` | Yes | No | These commands talk to Docker's local image API. |

Docker access uses `DOCKER_HOST` when it is set. Otherwise pocker uses the
platform default Docker endpoint: `/var/run/docker.sock` on Unix-like systems and
`npipe:////./pipe/docker_engine` on Windows.

Private registry pulls require either explicit `--username` with
`--password-stdin` or usable Docker config-based auth. Plain HTTP upstream
registries require `--plain-http`. Plain HTTP pocker cache servers are allowed by
using an `http://` URL with `--cache-from`.

The Docker CLI and Docker Compose CLI are not required. If your Docker config
uses a credential helper, the matching `docker-credential-*` helper binary must
still be available for pocker to read those credentials.

`--load-mode registry` is experimental and requires the Docker daemon to reach
pocker on `127.0.0.1`. Use the default `stream` mode for remote Docker daemons or
unsupported environments.
