# HomeLab

Self-hosted HomeLab stack: a Python core toolkit, a self-service web frontend,
Dash app base images and templates for analysis projects.

## Repositories

| Repo | What it is |
|---|---|
| [homelab](https://github.com/macmattes-homelab/homelab) | Core library + CLI (datasets, storage, secrets, infra automation). Builds the `homelab-base-image`. |
| [homelab-frontend](https://github.com/macmattes-homelab/homelab-frontend) | Self-service web frontend: projects, apps, permissions. |
| [homelab-app](https://github.com/macmattes-homelab/homelab-app) | Runtime + deployer for Dash apps. Builds the `homelab-app-base` image. |
| [homelab-app-template](https://github.com/macmattes-homelab/homelab-app-template) | Template for new Dash apps. |
| [homelab-template](https://github.com/macmattes-homelab/homelab-template) | Template for new analysis projects (pipelines + steps). |
| [homelab-mcp](https://github.com/macmattes-homelab/homelab-mcp) | MCP server exposing the frontend API to LLM agents. |
| [homelab-setup](https://github.com/macmattes-homelab/homelab-setup) | Bootstrap scripts for analysis workstations. |
| [homelab-stack](https://github.com/macmattes-homelab/homelab-stack) | One-command bootstrap for the whole stack (Traefik, Authelia, Vault, Gitea, SeaweedFS). |

## Images

Published to GitHub Container Registry:

- `ghcr.io/macmattes-homelab/homelab-base-image`
- `ghcr.io/macmattes-homelab/homelab-app-base`
- `ghcr.io/macmattes-homelab/homelab-frontend`

Build order matters: `homelab` → `homelab-base-image` → (`homelab-frontend`, `homelab-app-base`) → apps.

## License

BSD-3-Clause. See `LICENSE` in each repository.
