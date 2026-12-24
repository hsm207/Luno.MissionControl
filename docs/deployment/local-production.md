# Local Production Deployment

Runs the full stack locally via Docker Compose using Aspire's `deploy` pipeline.

## Quick Start

### PowerShell (Windows)
```powershell
.\scripts\deploy.ps1 -Id <LUNO_API_KEY_ID> -Secret <LUNO_API_KEY_SECRET>
```

### Bash (Linux / macOS / WSL)
```bash
./scripts/deploy.sh --id <LUNO_API_KEY_ID> --secret <LUNO_API_KEY_SECRET>
```

## Stop the stack

To stop and remove this app's containers and network, run from the repo root:

```bash
docker compose -p aspire-env-1c4b87ef --env-file aspire-output/.env.Production -f aspire-output/docker-compose.yaml down
```

- Use `aspire-output/.env.Production`, not `aspire-output/.env`. The `.env` file has an empty `WEBFRONTEND_PORT`, so Compose fails with `no port specified: <empty>`.
- Do not add `-v`. That flag removes named volumes, including the database volume. Plain `down` keeps the volume.
- Replace `aspire-env-1c4b87ef` with your own Compose project name if your path is different (see [Compose project and volume name](#compose-project-and-volume-name)).

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker](https://docs.docker.com/engine/install/)
- [Aspire CLI](https://learn.microsoft.com/dotnet/aspire/fundamentals/setup-tooling) (`dotnet tool install -g Aspire.Cli`)

## What it does

1. **Purging** — stops and removes only this app's Compose containers and networks. The scripts match containers by the Compose project name `aspire-env-<hash>` (see [Compose project and volume name](#compose-project-and-volume-name)). Containers from other Compose projects are not touched. Volumes are never removed. If no Aspire deployment state exists for this app yet, purging is skipped.
2. **Build** — builds Docker images for `webfrontend` and `settings-migrations`.
3. **Deploy** — runs `aspire deploy` to generate `aspire-output/docker-compose.yaml` and starts the stack.
4. **Health check** — runs `scripts/verify_deploy.js` using Playwright to confirm the frontend serves correctly.

## Services

| Service | Description |
|---------|-------------|
| `webfrontend` | Blazor web app (hosted at a random port, printed on success) |
| `postgres` | PostgreSQL 17.0 with a persistent named volume, `aspire-env-<hash>_mission-control-postgres-data` |
| `settings-migrations` | One-shot EF Core migrations runner, exits on completion |
| `env-dashboard` | Aspire dashboard (hosted at a random port with login token) |

## Credentials

### Luno API keys (required)
Pass via `--id` and `--secret` arguments. These are injected into the `webfrontend` container as `Luno__ApiKeyId` and `Luno__ApiKeySecret`.

### PostgreSQL password (stable)
The password is managed via a [named parameter](https://aspire.dev/integrations/databases/postgres/postgres-host/#add-postgresql-server-resource-with-parameters) in `Program.cs` that reads from the standard .NET configuration chain. The canonical value is stored as a dotnet user-secret:

```bash
dotnet user-secrets set "Parameters:postgres-password" "<password>" --project Luno.MissionControl.AppHost
```

Aspire saves parameter values to its deployment state (`~/.aspire/deployments/<hash>/production.json`) on the first deploy and reuses them on later deploys. After that, it does **not** read the user secret again. If the user secret changes later, deploys keep using the saved value. To change the password, update the state and the database password together, or delete the state entry and then reset the database password.

### Compose project and volume name

- The deployment state folder name is the SHA-256 hash of the lowercased full path of the AppHost `.csproj` file, in uppercase.
- The Compose project name is `aspire-env-` plus the first 8 hex characters of that hash, lowercased. For example, `aspire-env-1c4b87ef`.
- Docker Compose prefixes volumes with the project name. So the real database volume is `aspire-env-1c4b87ef_mission-control-postgres-data`. The name in `Program.cs` (`mission-control-postgres-data`) is only the base name.
- Another Aspire project on the same machine gets a different hash, so it gets a different full project name. The `aspire-env-` prefix alone is shared.

> **Warning:** `aspire destroy` removes containers, networks, **and volumes**, including the database volume. To redeploy and keep data, use `scripts/deploy.sh` or `scripts/deploy.ps1`.

> **If the volume already exists with a different password**, reset it:
> 1. Temporarily add a `local all all trust` entry to `pg_hba.conf` inside the container
> 2. Run `ALTER USER postgres PASSWORD '<new-password>';`
> 3. Restore the original `pg_hba.conf`

## Dependencies

The verification script uses [Playwright](https://playwright.dev) for browser-based health checks. Install it with:

```bash
npm install
```

## Architecture

- [C2 Container Diagram](../architecture/C2_Container.md) — shows the service topology
