# HomeLab

Self-hosted platform for data-analysis work: a Python core library, a web
frontend, Dash-app hosting and a one-command stack bootstrap.

Maintained by [@macmattes](https://github.com/macmattes) · the same stack is what
runs this organisation's own infrastructure.

![HomeLab frontend — project overview](https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/dashboard-light.jpg)

## What it does

- **Projects** — one git repo becomes one analysis project with branches, pipelines and datasets.
- **Pipelines & lineage** — DAG view per pipeline, with step status, dataset age/size and left-to-right or top-to-bottom layout.
- **Apps** — Dash apps are built from a repo, deployed as containers and routed per path.
- **Storage** — SeaweedFS/S3, Delta Lake and SQL mirror backends behind one API.
- **Secrets** — everything is Vault-backed; nothing sensitive lives in the repos or the images.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/lineage.jpg" alt="Pipeline lineage (DAG)"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/project-app.jpg" alt="Project detail: Dash app plus its analysis repo with pipelines"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/pipelines.jpg" alt="Pipeline runs"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/storage.jpg" alt="Storage backends: MinIO, SeaweedFS, Seafile, PostgreSQL"></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/dataset-table.jpg" alt="Dataset preview as a table"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/dataset-files.jpg" alt="Dataset stored as Parquet files"></td>
  </tr>
</table>

Each dataset can be inspected two ways: the underlying Parquet files per version, and a table preview with column filters.

<details>
<summary>Dark theme</summary>

![HomeLab frontend — dark theme](https://raw.githubusercontent.com/macmattes-homelab/.github/main/docs/assets/dashboard-dark.jpg)

</details>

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
