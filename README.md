# gh-stacked-prs

Sandbox for trying GitHub's native stacked PRs (`gh stack`) against a CI/CD flow
shaped like the remi monorepo: path-filtered preflight, fanned-out checks,
sharded e2e, one aggregate required check, label-gated preview deploy.

No real code — every job is `echo` + `sleep`.

## Layout
- `apps/portal` — touching this triggers everything incl. e2e
- `packages/core` — triggers code checks, no e2e
- `packages/db` — additionally triggers the schema check
