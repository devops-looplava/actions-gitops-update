# actions-gitops-update

Composite GitHub Action that updates a GitOps repository's `values.yaml` with a new image tag, updates cron job tags, and triggers an ArgoCD hard refresh + sync.

Used by the `ci-dev` pipeline for dev environment deployments.

## Usage

```yaml
- name: Update GitOps & Sync ArgoCD
  uses: devops-looplava/actions-gitops-update@main
  with:
    GITOPS_REPO: onoctave/onoctave-gitops-dev
    GITOPS_TOKEN: ${{ secrets.GH_PAT_DEVOPS_DEV_GITOPS }}
    REPO: ${{ github.repository }}
    UPDATED_TAG: dev-${{ github.sha }}
    ARGOCD_PASSWORD: ${{ secrets.ARGOCD_PASS }}
    ARGOCD_APP: onoctave-dev
```

With custom values file and sync delay:

```yaml
- name: Update GitOps & Sync ArgoCD
  uses: devops-looplava/actions-gitops-update@main
  with:
    GITOPS_REPO: onoctave/onoctave-gitops-dev
    GITOPS_TOKEN: ${{ secrets.GH_PAT_DEVOPS_DEV_GITOPS }}
    REPO: ${{ github.repository }}
    UPDATED_TAG: dev-${{ github.sha }}
    VALUES_FILE: apps/values/onoctave-values.yaml
    ARGOCD_PASSWORD: ${{ secrets.ARGOCD_PASS }}
    ARGOCD_APP: onoctave-dev
    ARGOCD_SYNC_DELAY: "60"
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `GITOPS_REPO` | Yes | - | GitOps GitHub repository |
| `GITOPS_TOKEN` | Yes | - | GitHub PAT for the GitOps repo |
| `REPO` | Yes | - | Service GitHub repository (`owner/name`) |
| `REPO_NAME` | No | *(derived from REPO)* | Repository short name |
| `UPDATED_TAG` | Yes | - | New image tag |
| `VALUES_FILE` | No | `apps/values/onoctave-values.yaml` | Path to values.yaml |
| `ECR_ACCOUNT_ID` | No | `888577026587` | ECR account ID for cron updates |
| `ECR_REGION` | No | `us-west-2` | ECR region |
| `PUSH_BRANCH` | No | `main` | Branch to push changes to |
| `ARGOCD_SERVER` | No | `argocd-server.argocd.svc.cluster.local:443` | ArgoCD server address |
| `ARGOCD_USERNAME` | No | `admin` | ArgoCD username |
| `ARGOCD_PASSWORD` | Yes | - | ArgoCD password |
| `ARGOCD_APP` | Yes | - | ArgoCD application name to sync |
| `ARGOCD_SYNC_DELAY` | No | `120` | Seconds to wait between refresh and sync |

## What it does

1. Checks out the GitOps repository
2. Installs `yq` and configures git
3. Derives service name from repo (`onoctave-some-service` -> `someService`)
4. Updates the service's `.image.tag` in `values.yaml` using `yq`
5. Commits and pushes the change
6. Updates cron job image tags using `awk` pattern matching
7. Commits and pushes cron tag changes
8. Installs ArgoCD CLI (if not present)
9. Logs into ArgoCD and performs a hard refresh
10. Waits for refresh to propagate (configurable delay)
11. Syncs the ArgoCD application with `--prune --force`
