# AGENTS.md

## Deployment

- Production runs on Coolify with the `Dockerfile` build pack (not Nixpacks), port `3000`.
- Node.js version is pinned in the `Dockerfile` image tag (`node:24.x-bookworm-slim`); keep it in sync with `engines.node` in `package.json` and `node` in `.github/workflows/ci.yml`.
- Both the Docker build and CI use `npm ci` with `package-lock.json`; it is the only lockfile (do not add `pnpm-lock.yaml`). Do not remove `packageManager`.

## Verification

- `npm run lint`
- `npm run typecheck`
- `docker build -t inkuba-page-test .` to validate the production image locally.
