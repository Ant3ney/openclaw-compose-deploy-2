# OpenClaw Docker Compose Deploy

This repository contains a standalone OpenClaw stack with:

- `coollabsio/openclaw:2026.2.6`
- `coollabsio/openclaw-browser:latest`
- Hardcoded credentials/tokens in compose for fully non-interactive deployment.

## Local run

```bash
cd openclaw-compose-deploy-2
docker compose up -d
```

OpenClaw should be available at `http://localhost:30080/`.
