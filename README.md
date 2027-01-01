# deploy

Server setup shared by [babajka-backend](https://github.com/babajka/babajka-backend) and
[babajka-frontend](https://github.com/babajka/babajka-frontend).

**Status: in progress, not live yet.** `nginx/`, `cronjobs/` and `scripts/` are from the previous
setup and will be removed after the switch.

Staging and production each run three Docker containers: Caddy (HTTPS and routing), the frontend and
the backend. App images are built by CI in each app's repo.

| File           | Purpose                                                    |
| -------------- | ---------------------------------------------------------- |
| `setup-vm.sh`  | Prepares a fresh Ubuntu VM                                 |
| `compose.yaml` | The three containers                                       |
| `caddy/`       | Domains and routes                                         |
| `deploy.sh`    | Switches an app to an image tag; reverts if it's unhealthy |
| `env.example`  | Template for `.env` (no secrets)                           |
| `MOVING.md`    | Checklist for moving to a new server                       |

## Deploy or roll back

On the server:

```bash
./deploy.sh backend COMMIT_SHA
```

```bash
./deploy.sh frontend COMMIT_SHA-staging
```

Frontend tags end in `-staging` or `-production`, because the environment is built into the pages.

## Change the setup

Copy this repo to the server, run `setup-vm.sh staging` or `setup-vm.sh production` again (it keeps
data and secrets), then:

```bash
docker compose up -d && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## Logs

On the server, in `/srv/wir`:

```bash
docker compose logs --tail 100 -f backend
```

## Updates

Ubuntu and Docker update themselves. Update Caddy about once a month, in `/srv/wir`:

```bash
docker compose pull caddy && docker compose up -d caddy
```
