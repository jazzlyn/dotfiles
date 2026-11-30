# Docker

Local container stacks, managed by [doco-cd](https://github.com/kimdre/doco-cd).

## Bootstrap doco-cd (once, manually)

Following env variables can be set in `docker/doco-cd/<host>.env`:

- `TARGET` (required)
- `DOCKER_SOCKET` (optional, defaults to `/var/run/docker.sock`)
- `DOCO_SOPS_AGE_KEY_FILE` (optional, defaults to `/dev/null`): set it when a stack on the host uses SOPS-encrypted files

```sh
docker compose --env-file docker/doco-cd/host.env -f docker/doco-cd/compose.yaml up -d
```

This runs the doco-cd agent, which:

- polls the configured repos
- uses `target` from the env provided to select `docker/.doco-cd.host.yaml`
- deploys every stack listed in that file

### Everything else is automatic

Editing files under `docker/` and pushing to `main` triggers a redeploy within ~180s. No manual interaction needed.

## Teardown

```sh
docker compose --env-file docker/doco-cd/host.env -f docker/doco-cd/compose.yaml down -v
```

## Adding a new stack

1. Create `docker/<name>/compose.yaml`
2. Add an entry to `docker/.doco-cd.<host>.yaml`

## Stack secrets

Secrets are a host file, never in git, no SOPS. The stack's `.doco-cd.<host>.yaml` lists the
absolute path as an additional `env_files` entry (doco-cd reads absolute paths from its own
container filesystem, so the host file must be mounted there — `DOCO_SECRETS_DIR`, default
`/etc/doco-cd`, in `docker/doco-cd/<host>.env`). Only the variables the compose `environment:`
block lists actually reach the container. Example — hindsight on `coal`:

```sh
sudo mkdir -p /etc/doco-cd
sudo tee /etc/doco-cd/hindsight.env > /dev/null <<'EOF'
HINDSIGHT_API_LLM_API_KEY=<clau…ken>
HINDSIGHT_API_TENANT_API_KEY=<shared tenant/CP key>
HINDSIGHT_CP_DATAPLANE_API_KEY=<same value>
HINDSIGHT_CP_ACCESS_KEY=<same value>
EOF
sudo chmod 600 /etc/doco-cd/hindsight.env
```
