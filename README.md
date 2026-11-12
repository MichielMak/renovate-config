# renovate-config

Self-hosted Renovate for my repositories, and the config they share.

- `.github/workflows/renovate.yml` runs Renovate hourly for every repository in `renovate_repos`.
- `default.json` is the shared preset. Repositories use it with:

  ```json
  { "extends": ["github>MichielMak/renovate-config"] }
  ```

  They keep only their own rules in their `renovate.json`.
- `renovate.json` is the config for this repository: it keeps the Renovate version, the actions and the pre-commit hooks up to date. The Renovate version and its config validator are bumped in one PR.

## Add a repository

1. Add it to the GitHub App installation.
2. Add its name to `renovate_repos` in `.github/workflows/renovate.yml`.
3. Give it a `renovate.json` that extends this preset. Renovate skips repositories without one (`requireConfig: required`, no onboarding PRs).

## Secrets

| Secret | Used for |
| --- | --- |
| `RENOVATE_CLIENT_ID` | GitHub App client ID |
| `RENOVATE_PRIVATE_KEY` | GitHub App private key |
| `DOCKERHUB_USERNAME` | Authenticated Docker Hub lookups |
| `DOCKERHUB_TOKEN` | Docker Hub access token (read-only) |

## Run Renovate right after CI

Renovate checks automerge on its own runs. A repository that sets `platformAutomerge: false` (like `docker-stacks`) would otherwise wait for the next scheduled run after CI goes green. Such a repository can start a run itself: a `workflow_run` workflow that, for green CI on a `renovate/**` branch, creates an App token limited to this repository with `permission-actions: write` and runs `gh workflow run renovate.yml -R MichielMak/renovate-config`. See `docker-stacks/.github/workflows/renovate-trigger.yml`. The App needs the "Actions: read and write" permission for this.

Repositories with platform automerge (GitHub merges the PR itself once checks pass) don't need this.

## Manual run

Actions, then Renovate, then Run workflow. You can disable or reset the repository cache and switch to debug logging.
