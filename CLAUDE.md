# CLAUDE.md

## What this is

A Docker Compose deployment of Immich: server (NVENC transcoding), machine learning (CUDA), Postgres with VectorChord and Valkey. There is no application code. `docker-compose.yml` follows the compose file that upstream attaches to every release, with the deviations listed under "Upstream reference files".

`.env` is gitignored and copied from `.env.example`. The repo is public: tracked files carry placeholders (`example.com`, `changeMe`), real domains, addresses and secrets live in `.env` on the host.

## Validating changes

```bash
# Services read env_file: .env, so a fresh clone needs: cp .env.example .env
docker compose --env-file .env.example config --quiet
```

## Updating Immich

`<old-tag>` is `IMMICH_VERSION` in `.env.example`. `<new-tag>` is the highest stable upstream release. While `IMMICH_VERSION` still says `release`, ask the user which version is deployed and use that as `<old-tag>` (v3.4.2 on 2026-12-29).

The routine ends in this repo. The user updates the hosts.

1. **Update the local repo.** Check out `main` and run `git pull --rebase`. If the working tree is dirty or `main` has diverged from `origin/main`, stop and ask the user.
2. **Find `<new-tag>`.**
   `gh api "repos/immich-app/immich/releases?per_page=50" --jq '[.[] | select(.prerelease == false and .draft == false) | .tag_name] | sort_by(ltrimstr("v") | split(".") | map(tonumber)) | reverse | .[0]'`
   `releases/latest` can point at a backport on an older major, so sort by version. If `<new-tag>` equals `<old-tag>`, report that the stack is current and stop. Then confirm both images are published with a `linux/amd64` manifest:
   `docker manifest inspect ghcr.io/immich-app/immich-server:<new-tag>` and
   `docker manifest inspect ghcr.io/immich-app/immich-machine-learning:<new-tag>-cuda`.
   If one is missing, report "released, image pending" and stop.
3. **Read the release notes** of every release after `<old-tag>` up to `<new-tag>`: `gh release list --repo immich-app/immich`, then `gh release view <tag> --repo immich-app/immich --json body`. Collect every "Breaking changes" section and read each migration guide it links.
4. **Diff the upstream reference files.** Download the assets of both tags into a scratch directory and diff them:
   `gh release download <tag> --repo immich-app/immich --dir <scratch>/<tag> --pattern docker-compose.yml --pattern example.env --pattern 'hwaccel.*.yml' --pattern prometheus.yml`
   `diff -ru <scratch>/<old-tag> <scratch>/<new-tag>`
   Map every hunk to its counterpart with the table under "Upstream reference files".
5. **Report, then gate.** Report the findings of steps 2 to 4 and the open drift list. Stop and wait for the user's decision if any of these holds:
   - the Immich major version changes;
   - the Postgres image changes its major version (the database is migrated; follow upstream's guide and have the user confirm a current database dump first);
   - the upstream compose file changes beyond an image tag or digest (services, volumes, environment, commands, healthchecks);
   - a breaking change touches something this stack uses (NVENC, CUDA, the external library mount, the reverse proxy network, a variable in `.env.example`).

   Otherwise continue.
6. **Apply.** Set `IMMICH_VERSION` in `.env.example` to `<new-tag>`, with the `v`. Copy every changed image tag or digest of `redis` and `database` from the upstream compose file into `docker-compose.yml`. Replace `hwaccel.ml.yml` and `hwaccel.transcoding.yml` with the `<new-tag>` assets. Apply the changes the user agreed to in step 5.
7. **Validate** as described in "Validating changes".

Done when:

- `.env.example` has `<new-tag>` and `docker-compose.yml` has every changed service image;
- your report lists each version bump (old → new);
- your report lists each breaking change, with the ones that affect this stack highlighted, or says there were none;
- your report lists each upstream reference-file change and what happened to it here, or says there were none;
- validation passes;
- you reminded the user to pull on the host, set `IMMICH_VERSION` in its `.env` and run `docker compose pull && docker compose up -d`.

Commit only when asked, as `chore: bump Immich to <new-tag>`.

### Upstream reference files

| Upstream asset | Here | Deviations to keep |
|---|---|---|
| `docker-compose.yml` | `docker-compose.yml` | Named bind volumes (`immich-data`, `immich-external`, `postgres-data`) instead of path mounts. The upload volume is mounted at `/usr/src/app/upload` where upstream uses `/data` (kept on purpose, the database stores these paths). The named volume `immich-cache` instead of `./cache` for `/cache`. Networks `net` and the external `proxy` instead of the published port 2283. `logging` limits on every service. `extends` with `nvenc` and `cuda`, and the `-cuda` machine-learning image. `restart: unless-stopped`. The Caddy, Prometheus and Grafana blocks are additions of this repo and are commented out. |
| `example.env` | `.env.example` | Extra sections for Caddy, Docker logging and Grafana. `TZ` is set. `IMMICH_VERSION` is an exact tag where upstream uses the major tag. |
| `hwaccel.ml.yml`, `hwaccel.transcoding.yml` | same names | None. They are verbatim copies. |
| `prometheus.yml` | none | Monitoring is disabled. Relevant once Prometheus is enabled again. |

### Open drift

The diff in step 4 only shows what changed between two tags, so drift that already existed stays invisible to it. These items differ from upstream v4.0.1 without a reason. Raise them in the step 5 report and delete an item here once it is resolved:

- None as of v4.0.1.
