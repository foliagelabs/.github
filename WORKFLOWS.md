# Reusable GitHub Actions Workflows

Organization-wide reusable workflows (`on: workflow_call`) shared across Foliage Labs repositories. All third-party actions are pinned to full commit SHAs, jobs declare minimal `permissions`, and runtime secrets are pulled from Infisical (`prod`) via Universal Auth environment variables (never argv).

## Workflows

| Workflow | Purpose | Required Secrets |
|---|---|---|
| `.github/workflows/deploy-dashboard.yml` | Builds and deploys the dashboard Cloudflare Worker from `foliagelabs/web` + `foliagelabs/foliage-engine` + Seedbank locks (`library`, `flora`, `trees`, `records`). | `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`, `FOLIAGE_REPO_READ_TOKEN` |
| `.github/workflows/deploy-cloudflare-worker.yml` | Generic Cloudflare Worker / Pages deployer (`pnpm`/`npm` install, optional build command, `wrangler deploy` under `infisical run`). | `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET` |
| `.github/workflows/collect-costs.yml` | Runs `tools/costs/collect.py` from `foliagelabs/foliage-engine` with `seed` CLI on `PATH` and posts RunPod, Cloudflare, Meshy, PlanetScale, and Modal cost rows to dashboard D1. | `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`, `FOLIAGE_REPO_READ_TOKEN` |

## Required GitHub Secrets

Configure these at the organization level (Settings -> Secrets and variables -> Actions) for private org repositories:

| Secret | Scope / Purpose |
|---|---|
| `INFISICAL_CLIENT_ID` | Read-only Infisical machine identity client ID for project `415970b9-4cd5-4554-a9f0-f91f3bb10b1b` (`prod`). |
| `INFISICAL_CLIENT_SECRET` | Corresponding Infisical Universal Auth client secret. |
| `FOLIAGE_REPO_READ_TOKEN` | Fine-grained PAT with **Contents: Read** across Foliage Labs repositories (`web`, `foliage-engine`, `seedbank`, `atlas`). Never grant write permissions to this token. |
| `FOLIAGE_DISPATCH_TOKEN` *(optional, for cross-repo deploy triggers)* | Fine-grained PAT scoped **only** to `foliagelabs/web` with **Actions: Write** (for `POST /repos/foliagelabs/web/actions/workflows/deploy.yml/dispatches`). Prefer `workflow_dispatch` (`Actions: Write`) over `repository_dispatch` (`Contents: Write`). |

### Runtime Secrets Expected in Infisical (`prod`)

The workflows inject secrets from Infisical at runtime (`infisical run --env=prod`):

- **Dashboard deploy (`deploy-dashboard.yml`)**: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`, `STATUS_WRITE_SECRET`.
- **Cloudflare Worker deploy (`deploy-cloudflare-worker.yml`)**: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` (plus any Worker-specific env vars needed at deploy time).
- **Costs collector (`collect-costs.yml`)**: `RUNPOD_API_KEY`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_BILLING_TOKEN`, `STATUS_WRITE_SECRET`, `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`.

## Example Callers

### Deploy the dashboard (`foliagelabs/web`)

```yaml
name: deploy

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      foliage_ref:
        type: string
        default: 'main'
      run_check:
        type: boolean
        default: true
  repository_dispatch:
    types: [engine-updated]

permissions:
  contents: read

jobs:
  deploy:
    uses: foliagelabs/.github/.github/workflows/deploy-dashboard.yml@main
    with:
      foliage_ref: ${{ inputs.foliage_ref || 'main' }}
      run_check: ${{ github.event_name != 'workflow_dispatch' || inputs.run_check }}
    secrets: inherit
```

### Deploy a Cloudflare Worker (e.g. `foliagelabs/atlas` or `foliagelabs/seedbank`)

```yaml
name: deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    uses: foliagelabs/.github/.github/workflows/deploy-cloudflare-worker.yml@main
    with:
      worker_dir: worker
      build_command: pnpm build
      wrangler_args: --config wrangler.jsonc
    secrets: inherit
```

### Hourly costs collection (`foliagelabs/web`)

```yaml
name: costs

on:
  schedule:
    - cron: '5 * * * *'
  workflow_dispatch:
    inputs:
      since:
        type: string
        default: ''
      dry_run:
        type: boolean
        default: false

permissions:
  contents: read

jobs:
  collect:
    uses: foliagelabs/.github/.github/workflows/collect-costs.yml@main
    with:
      since: ${{ inputs.since || '' }}
      dry_run: ${{ github.event_name == 'workflow_dispatch' && inputs.dry_run }}
    secrets: inherit
```
