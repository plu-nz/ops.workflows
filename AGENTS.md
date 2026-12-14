# Shared workflows agent instructions

This repository contains reusable GitHub Actions for PLUNZ. Read `README.md` and `.github/workflows/README.md` before editing workflows.

- Architecture: each file in `.github/workflows/` is an independently callable workflow. Callers own event triggers, permission grants, concurrency, and product-specific checks.
- Conventions: use English in code, comments, docs, and commit messages. Keep inputs narrow and quote shell variables. Do not interpolate caller-provided strings into shell code.
- Dependencies: use pnpm for JavaScript and TypeScript projects. Pin third-party actions to reviewed versions and update them deliberately. Do not add runtime dependencies without a demonstrated need.
- Checks: validate YAML and `workflow_call` interfaces, then exercise changes in a consumer repository. Confirm production gates, secret handling, and caller compatibility before release.
- Directory indexes: update `.github/workflows/README.md` when adding or removing files. The root README indexes `.github/`, so `.github/README.md` does not exist.
