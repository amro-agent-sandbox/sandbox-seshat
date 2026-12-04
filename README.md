# sandbox-seshat

Reproducible container image for [Seshat](https://github.com/amrelhusseiny/seshat)
— a self-hosted notebook for memos, tasks and calendar with an auditable memory
layer (MIT-licensed fork of [Memos](https://github.com/usememos/memos)).

The upstream project publishes images only from release tags and has no
releases yet, so there is no pullable image upstream. This repository contains
nothing but a GitHub Actions workflow that builds the upstream source at a
**pinned commit** and pushes the result to the GitHub Container Registry:

```
ghcr.io/amro-agent-sandbox/sandbox-seshat:<version>
ghcr.io/amro-agent-sandbox/sandbox-seshat:latest
```

It exists so the `sam7oonLaptop` k3s cluster (GitOps:
[`sandbox-k8s-deployment`](https://github.com/amro-agent-sandbox/sandbox-k8s-deployment))
can pull an image without shipping local build artefacts or running a private
registry.

## Build inputs

| Input | Value |
|---|---|
| Source | `amrelhusseiny/seshat` |
| Pinned commit | see `SESHAT_COMMIT` in `.github/workflows/build-image.yml` |
| Dockerfile | `scripts/Dockerfile` (upstream) |
| Frontend | `pnpm release` in `web/`, baked into the Go binary via `go:embed` |
| Platforms | `linux/amd64` (the cluster node) |

## Rebuilding

Actions → **Build Seshat image** → *Run workflow*. Bump `SESHAT_COMMIT` to move
to a newer upstream commit; the image tag carries the upstream development
version (`YY.MM.N-dev.<sha>`), so deployments are identifiable.

## Licence and credit

Seshat and Memos are MIT licensed. This repository only wraps their build; no
source is modified. Image contents remain the work of the Seshat/Memos authors.
