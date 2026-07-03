# AI Task Processing Platform — Infrastructure Repository

Kubernetes manifests (via Kustomize) and Argo CD Application definitions for
the AI Task Processing Platform. This repo is the GitOps source of truth:
Argo CD watches it and reconciles the cluster to match.

Related repo: **Application Repository** (`ai-task-platform-app`) — its
CI/CD pipeline updates image tags here after each successful build.

## Layout

```
manifests/
  base/                  Namespace, ConfigMap, Secret, Mongo, Redis,
                          backend/frontend/worker Deployments+Services,
                          worker HPA, Ingress
  overlays/
    staging/              Reduced replicas, staging host/image tags
    production/           Production host/image tags
argocd/
  application-staging.yaml
  application-production.yaml
```

## Prerequisites

- A Kubernetes cluster (k3s is sufficient)
- `kubectl` and `kustomize` (or `kubectl apply -k`)
- Argo CD installed in the cluster

## Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Get the initial admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## Register the applications

```bash
kubectl apply -f argocd/application-staging.yaml
kubectl apply -f argocd/application-production.yaml
```

Both `Application` resources have `syncPolicy.automated` with `prune` and
`selfHeal` enabled — Argo CD auto-syncs on every commit to this repo.

Update `spec.source.repoURL` in both files to point at your fork before
applying.

## Manual preview (without Argo CD)

```bash
kubectl apply -k manifests/overlays/staging
# or
kubectl apply -k manifests/overlays/production
```

## Image tags

`manifests/overlays/*/kustomization.yaml` pins image tags via the `images:`
block. The application repo's CI pipeline runs `kustomize edit set image`
against `overlays/production` and commits the change — Argo CD picks it up
automatically.

## Secrets

`manifests/base/secret.yaml` is a placeholder. Do not commit real secret
values to git. In a real deployment, populate `app-secrets` via a secrets
manager integration (Sealed Secrets, External Secrets Operator, or SOPS) —
swap the plaintext `Secret` manifest for the corresponding sealed/external
resource before applying to a real cluster.

## Argo CD Dashboard

A screenshot of the synced Argo CD dashboard is included in the assessment
submission (see architecture document / submission email).
