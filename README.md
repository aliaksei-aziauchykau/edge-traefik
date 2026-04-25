# Edge Traefik (monorepo)

Optional **machine-level** reverse proxy that sits in front of application gateways (for example StreamApp’s `gateway` service). It joins the **same external Docker network** as the StreamApp stack so it can forward to `streamapp-gateway:80` with the original `Host` header preserved.

## Prerequisites

- Docker and Docker Compose.
- StreamApp deploy has been run at least once so the **external** network exists (see `BACKEND_DOCKER_NETWORK` in `.env`), or create it manually to match `STREAMAPP_NETWORK_NAME` in StreamApp’s `.deploy` folder.

## Port conflict

StreamApp’s gateway often publishes **host :80**. This edge uses **9080→80** by default so both can run. For a single public entry on :80, stop publishing 80 on the app gateway and set `EDGE_HTTP_PORT=80` here (and run only one listener on 80).

## Usage

From `src/edge-traefik/.docker/local` or `.docker/development`:

1. Copy `.env.example` to `.env` and align `BACKEND_DOCKER_NETWORK` with StreamApp.
2. `docker compose up -d`

Or use `automation/deploy/local/Deploy-Local.ps1` / `automation/deploy/development/Deploy-Development.ps1` from the repository root.

## Configuration

- **HTTP routing:** edit `traefik-dynamic.yml` in the same folder as the compose file.
- **Dashboard:** Traefik API (insecure) on container port 8080, mapped to `EDGE_DASHBOARD_PORT` on the host (default 18080).
