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

On `coal` (laptop), add the DNS pin override:

```sh
docker compose --env-file docker/doco-cd/coal.env -f docker/doco-cd/compose.yaml -f docker/doco-cd/coal.dns.yaml up -d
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

Secrets can be either a sops file or a file on the host.

If they are a file on the host, then the stacks `.doco-cd.<host>.yaml` lists the
absolute path as an additional `env_files` entry.
