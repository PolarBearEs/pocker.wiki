# Platform Support

pocker is primarily developed and tested on Linux, with prebuilt releases for
Linux, macOS, and Windows.

The core registry, cache, and Compose behavior is platform-independent. Commands
that import into Docker depend on the local Docker daemon being reachable through
the platform's normal Docker endpoint or `DOCKER_HOST`.

Linux `x86_64` and `arm64` are the best-supported targets.
