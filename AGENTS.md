# Agent instructions — surefirev2/github

This is the org automation hub. It distributes shared GitHub Actions via
`surefirev2/repo-sync-action`. It is YAML + docs, not an application runtime.

## Local setup

Requires Python 3.12+ with `pre-commit`.

```bash
make init    # pre-commit install
make check   # pre-commit run --all-files
```

Do **not** use `git commit --no-verify`. CI is authoritative; local hooks exist
so agents fail fast before push.

## What is syncable vs local-only

**Template-synced** (safe to land via PR):

- `.github/workflows/automerge-gate.yml` (all sync targets)

**Never sync** (per-repo):

- `.pre-commit-config.yaml`
- `AGENTS.md` / `CLAUDE.md` / `.cursorrules`

## Repo onboarding

When a repo is added or renamed, follow the two-PR pattern in
[docs/onboarding.md](docs/onboarding.md) and `.cursor/rules/repo-onboarding.mdc`:

1. `terraform-github`: `variables.tf` + `moved` block + `branch_protection_status_checks`
2. This hub: `.github/template-sync.yml` (use `scripts/onboard-repo.sh <repo-name>`)
