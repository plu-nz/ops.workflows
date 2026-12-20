# PLUNZ shared workflows

Reusable GitHub Actions workflows for PLUNZ repositories. Product repositories keep their own event triggers, deployment gates, and product-specific steps. This repository supplies the common pnpm checks and Cloudflare deployment jobs for Workers and static assets.

## Workflows

- [pnpm-ci.yml](.github/workflows/pnpm-ci.yml): install locked dependencies, run an optional verification script, and build.
- [cloudflare-worker.yml](.github/workflows/cloudflare-worker.yml): build and deploy a root-level Wrangler Worker to production.
- [cloudflare-static-assets.yml](.github/workflows/cloudflare-static-assets.yml): build a static site and deploy its assets directory with the Cloudflare `cf` CLI.

See the [workflow index](.github/workflows/README.md) for caller examples and required secrets. Reference a reviewed commit SHA or release tag from callers. A change here affects consumers only when they update their reference.

Capture currently uses `vp` and product-specific D1 migration and smoke-test steps. Its deployment is deliberately outside the generic Worker workflow until those responsibilities can be expressed safely. Split and web.home are pnpm-based candidates for adoption.

## Development

Review the GitHub Actions syntax and the command names in each caller before updating a reusable workflow. Test a change through a consumer repository before moving a stable tag. Keep credentials in caller repository or organization secrets; never commit them here.
