# surefirev2/github

Org automation hub for distributing shared GitHub Actions workflows via
[`surefirev2/repo-sync-action`](https://github.com/surefirev2/repo-sync-action).

## How changes ship

1. Open a **PR against this hub** (`surefirev2/github`).
2. On merge to `main` (or `workflow_dispatch` of **Template Sync**),
   [`repo-sync-action`](https://github.com/surefirev2/repo-sync-action) opens/updates
   PRs in each repo listed in [`.github/template-sync.yml`](.github/template-sync.yml).
3. Review and merge those **downstream** PRs (do not hand-edit the synced files
   long-term — change them here and re-sync).

Do **not** open one-off PRs in target repos for files owned by this hub.

## Storage GC

Org-wide Actions artifact + GitHub Packages prune runs from this hub
([`Storage GC`](.github/workflows/storage-gc.yml)) using
`gh-artifact-purge`, `actions/delete-package-versions`, and
`dataaxiom/ghcr-cleanup-action`. See [docs/storage-gc.md](docs/storage-gc.md).
Not template-synced; one scheduled job covers the org.

## Onboarding a new/renamed repo

See [docs/onboarding.md](docs/onboarding.md) and `.cursor/rules/repo-onboarding.mdc`.

Two-PR pattern:

| # | Repo | What |
|---|------|------|
| 1 | `terraform-github` | `variables.tf` key/name + `moved` block + `branch_protection_status_checks` |
| 2 | `github` (this hub) | `.github/template-sync.yml` — add repo to `repositories:` |

Merge order: 1, 2. PR #2 cascades workflows asynchronously.

Helper: `scripts/onboard-repo.sh <repo-name>` (run from this checkout).

## Local setup

Requires Python 3.12+ with
[`pre-commit`](https://pre-commit.com/).

```bash
make init    # pre-commit install
make check   # pre-commit run --all-files
```

Do not skip hooks with `git commit --no-verify`.

## CI

|| Workflow | Role | Merge gate |
|----------|------|------------|
| `pre-commit.yaml` | YAML/actionlint, semantic PR titles, **CI Success** | required |
| `automerge-gate.yml` | `automerge-gate/all-passed` waits for required checks | required |
| `sync.yaml` | template-sync to downstream repos via PR | not a quality gate |

Actions are pinned to immutable commit SHAs. Dependabot proposes weekly SHA bumps.

## What gets synced

`repo-sync-action` **opens PRs** in targets. It does not push to the target
default branch.

| Path | Targets |
|------|---------|
| `.github/workflows/automerge-gate.yml` | custos, math-desktop, math_spike2, Meadowkin, revive, surefire-dms, terraform-cloudflare-surefire |

**Never synced:** `.pre-commit-config.yaml`, `AGENTS.md`, `CLAUDE.md`,
`.cursorrules`.

Keep at least one entry in `include_paths`. If it is empty, `repo-sync-action`
syncs every tracked file in this repo.

## GitHub App setup (manual)

Template Sync creates an installation token via
[`actions/create-github-app-token`](https://github.com/actions/create-github-app-token)
using `vars.APP_ID` and `secrets.PRIVATE_KEY`.

Org install already in use: **[surefirev2-token-app](https://github.com/organizations/surefirev2/settings/installations/65632433)**
(`app_id` **1237232**, `repository_selection: all`). A push to this hub already
ran Template Sync successfully and opened a barn-league PR, so **org-level**
App credentials are likely already available to Actions. Confirm before changing
anything.

### Verify (read-only)

1. Org installation: [Installations → surefirev2-token-app](https://github.com/organizations/surefirev2/settings/installations/65632433)
2. Org Actions variables (needs org admin): [Organization variables](https://github.com/organizations/surefirev2/settings/variables/actions) — look for `APP_ID` = `1237232`
3. Org Actions secrets (needs org admin): [Organization secrets](https://github.com/organizations/surefirev2/settings/secrets/actions) — look for `PRIVATE_KEY`
4. Or repo overrides on this hub: [github → Variables](https://github.com/surefirev2/github/settings/variables/actions) / [Secrets](https://github.com/surefirev2/github/settings/secrets/actions)

### If missing — configure on this repo (or org)

1. Open the App: [surefirev2-token-app installation](https://github.com/organizations/surefirev2/settings/installations/65632433)
   Ensure it can access `github` and every sync target (`custos`,
   `math-desktop`, `math_spike2`, `Meadowkin`, `revive`, `surefire-dms`,
   `terraform-cloudflare-surefire`).
   App permissions needed: **Contents** read/write, **Pull requests** read/write (and usually **Metadata** read).
2. Get the App ID from [GitHub Apps settings](https://github.com/settings/apps) (or the installation page) — for this org it is **1237232**.
3. Create or download a **private key** for the App (GitHub Apps → your app → Private keys → Generate).
4. Set on **this repository** (or org-wide if that is how `template-template` is wired):
   - Variable `APP_ID` = `1237232` → [Add variable](https://github.com/surefirev2/github/settings/variables/actions)
   - Secret `PRIVATE_KEY` = PEM contents → [Add secret](https://github.com/surefirev2/github/settings/secrets/actions)
5. Re-run sync: [Actions → Template Sync → Run workflow](https://github.com/surefirev2/github/actions/workflows/sync.yaml)
   Prefer **dry_run: true** first, then a real run (or merge a hub PR to `main`).

### Optional hardening

- Prefer `client-id` over deprecated `app-id` in `create-github-app-token` (workflow warns today).
- Keep Dependabot/Renovate pin bumps for `pkgdeps/automerge-gate@v5.0.0` on this hub only.

## Evaluation checklist (barn-league automerge-gate)

After the sync PR merges on barn-league and Terraform requires `automerge-gate/all-passed`:

- [ ] Gate check name is exactly `automerge-gate/all-passed`
- [ ] Enable Auto Merge waits for the gate; gate waits for real CI (`pre-commit`, `check`, …)
- [ ] Intentional red CI blocks auto-merge
- [ ] `ignore-checks` does not drop real required jobs
- [ ] Keep `automerge-gate.yml` on barn-league-hockey only until this passes

## Related

- Terraform hub + protection: https://github.com/surefirev2/terraform-github/pull/176
- Sync-opened pilot PR (not hand-authored): check barn-league for `chore(template): sync from surefirev2/github`
