---
type: "reference"
date: "2026-02-10"
tags: ["#devops", "#feature-env", "#deployment", "#thanos", "#argocd"]
source: "https://phildotus.atlassian.net/wiki/spaces/PE/pages/2397503530/Deploy+A+Feature+Environment"
---

# Feature Environments

Feature environments enable deployment of applications separate from dev, stage, and prod. Used for long-running projects, experiments, client launches, and testing before merging to master.

## Quick Start (via Thanos)


### Prerequisites
1. Create a branch with `feature/` prefix (e.g., `feature/my-new-branch`)
2. **Just push the branch** — no PR needed on the app repo. The push auto-builds a Docker image tagged `my-new-branch-<COMMIT_SHA>`

### Create
1. Go to [Thanos](https://thanos.dev.phil.us/) (Admin role required)
2. Click "Launch a Feature Environment"
3. Fill form — select apps, choose versions:
   - **Search for your branch suffix** in the version dropdown (e.g., `ffe-2821`) to pick your feature build
   - For apps where you don't need custom changes, select **latest SHA** (default dev version)
4. Merges a PR against `phil-cicd` repo
5. Deploys via Argo CD

### Update
- **Auto-update enabled:** push to feature branch auto-deploys
- **Manual:** Thanos > Edit icon > update versions > merge PR

### Delete
- Thanos > Delete icon > Confirm > merge PR > notify Infra team to clean Argo CD apps

## URL Pattern

```
[app].feature-[name].dev.phil.us
```

Examples:
- `ops.feature-my-branch.dev.phil.us`
- `my.feature-my-branch.dev.phil.us`
- `capi-cs.feature-my-branch.dev.phil.us`

Find links in the Thanos UI after deployment.

## Important Constraints

- Only available on **dev** and **stage** clusters
- If you don't deploy feature CAPI, links default to dev's CAPI
- CAPI queue is local-only in feature envs
- AAPI doesn't use Redis for sessions in feature envs
- Data Service export only works with minimal seed DB

## Checking in Code

```go
util.IsFeatureEnvironment()
util.IsRunningOnMinimalSeedDB()
```

## Manual Setup (phil-cicd)

For the underlying infrastructure details, the deployment involves:

1. **Branch naming:** `feature/` prefix triggers the `generate_tag` job in GitHub Actions, producing a Docker image `philinc/[app]:{SHA}-{branch-suffix}`
2. **ArgoCD app spec:** file in `argo-cd/feature-envs/my-feature.yaml` — targets `feature-*` namespace
3. **Helm chart:** `features/my-feature/Chart.yaml` — lists app dependencies
4. **Values override:** `features/my-feature/values.yaml` — image tags, URLs, env vars
5. **TLS cert:** `ops/certs/dev/feature-[name].yaml` — wildcard cert for `*.feature-[name].dev.phil.us`
6. **Fargate profile:** created by Ops team for the new namespace

Technical details: [Deploying a Portable Environment](https://phildotus.atlassian.net/wiki/spaces/PE/pages/2324758529)

## Accessing Feature Environment

- **Ops Dashboard login:** Use Sarwesh's credentials to log in
- Feature envs share the **same DB as dev** — any user registered in dev can log in to the feature env

## Debugging / Logs

- Check logs for your feature environment in **Argo CD** — view pod logs, sync status, and deployment events

## Best Practices

- Only include apps you actually need — be mindful of resources
- Use minimal seed DB for truly independent features
- Delete envs when done and notify infra team
- If using minimal seed DB, include all apps you plan to use
