# AGENTS.md

## Deployment

- Production runs on Coolify with the `Dockerfile` build pack (not Nixpacks), port `3000`.
- Node.js version is pinned in the `Dockerfile` image tag (`node:24.x-bookworm-slim`); keep it in sync with `engines.node` in `package.json` and `node` in `.github/workflows/ci.yml`.
- pnpm is the only package manager: local, CI and the Docker build all run `pnpm install --frozen-lockfile` with `pnpm-lock.yaml` (do not add `package-lock.json`). The Docker build gets pnpm through Corepack from the `packageManager` field in `package.json`; do not remove it.
- Dependencies allowed to run install scripts are listed in `onlyBuiltDependencies` in `pnpm-workspace.yaml`; add new ones there if a build needs them.

## Verification

- `pnpm lint`
- `pnpm typecheck`
- `docker build -t inkuba-page-test .` to validate the production image locally.
