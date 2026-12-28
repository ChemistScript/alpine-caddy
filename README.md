# alpine-caddy

Minimal `linux/arm64` OCI container image running Caddy with the `github.com/caddy-dns/cloudflare` DNS-01 module on `alpine:latest`, built for MikroTik RouterOS `/container`.

## Image

- Registry: `ghcr.io/chemistscript/alpine-caddy:latest`
- Platform: `linux/arm64`
- Entrypoint: `caddy` (foreground PID 1, handles `SIGTERM` directly)
- Default command: `run --config /etc/caddy/Caddyfile --adapter caddyfile`
- Mount points:
  - `/etc/caddy` — `Caddyfile` (and optional `.env` when launched with `--envfile /etc/caddy/.env`)
  - `/data` (`XDG_DATA_HOME`) — persistent TLS certificates, keys, and ACME state
  - `/config` (`XDG_CONFIG_HOME`) — Caddy autosaved configuration state
  - `/srv` — optional static files directory
- Exposed ports: `80/tcp`, `443/tcp`, `443/udp`, `2019/tcp` (loopback admin API)

## RouterOS Compatibility Notes

- Built natively on `ubuntu-24.04-arm` via GitHub Actions (triggered on push to `main` or manual `workflow_dispatch`).
- Pushed with `provenance: false` and `sbom: false` so GHCR serves a clean single-arch manifest without OCI attestation index entries that break RouterOS `/container/add`.
- Runtime stage uses `alpine:latest` directly instead of `caddy:2-alpine` to avoid carrying a duplicate stock `caddy` binary layer and to share the base Alpine layer with other RouterOS containers.
