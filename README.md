# Docker Projects Portfolio

Hands-on container engineering examples focused on small images, reproducible builds, non-root execution, health checks and multi-stage builds.

## Projects

1. **Python web service** — minimal HTTP service with a health endpoint.
2. **Multi-stage build** — separate build and runtime layers for compiled applications (template to extend).
3. **Compose stack** — application plus Redis for local development.

## Quick start

```bash
docker build -t docker-portfolio:local .
docker run --rm -p 8080:8080 docker-portfolio:local
curl http://localhost:8080/health
```

## Compose demo

```bash
docker compose up --build
docker compose ps
docker compose down
```

## Engineering practices demonstrated

- Minimal base images and explicit versions.
- Non-root container user.
- Health checks and resource limits.
- Configuration through environment variables.
- .dockerignore to keep build context small.
- No secrets baked into image layers.

## Security checklist

Run `docker scout` or your preferred image scanner, review base-image updates, use read-only filesystems where possible, drop unnecessary Linux capabilities and never mount the Docker socket into an untrusted container.

## Evidence

Record image size, vulnerability scan results, startup time and health-check output in `docs/` after testing on your machine.
