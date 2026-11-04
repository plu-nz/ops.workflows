# Reusable workflows

## pnpm-ci.yml

Call from a product repository's CI workflow. Set `verify-script` to an existing package script such as `test` or `check`; leave it empty to run only the build.

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  quality:
    uses: plu-nz/ops.workflows/.github/workflows/pnpm-ci.yml@<reviewed-ref>
    with:
      verify-script: test
```

## cloudflare-worker.yml

The caller must gate this job to a trusted production event and pass a Cloudflare API token with Workers deployment rights. The called job also checks for `main` and a push or manual dispatch. `CLOUDFLARE_ACCOUNT_ID` is an input because it is not secret; `wrangler.jsonc` remains authoritative for the Worker name, routes, and bindings. Set `healthcheck-url` for a public endpoint that returns success after deployment. The build assumes a root-level `pnpm run build` and `pnpm exec wrangler deploy`.

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: production
  cancel-in-progress: false
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    uses: plu-nz/ops.workflows/.github/workflows/cloudflare-worker.yml@<reviewed-ref>
    with:
      account-id: ${{ vars.CLOUDFLARE_ACCOUNT_ID }}
      healthcheck-url: https://split.plu.nz/api/healthz
    secrets:
      cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

Use a reviewed commit SHA or release tag in place of `<reviewed-ref>`. Add repository-specific tests or migrations in the caller before deployment. For repositories with different build or migration needs, use a product-specific workflow until a safe shared interface exists.

See the [repository overview](../../README.md).
