# AGENTS.md

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you change code. The scripts, the layering, "classes first" and the test rules live there.

Before you finish, these must pass:

1. Every command under "Before opening a PR" in CONTRIBUTING.md.
2. After a change to library code or its packaging, also the remaining steps of [the CI workflow](.github/workflows/ci.yml): distro smoke test, consumer test and E2E tests. They need `npm run build` first.

Format the files you changed with `npx prettier --write <files>`.
