# study-app-gitops

The GitOps source of truth for [Study App](https://github.com/AhsanRahat12/Study_App) — every manifest here reflects exactly what's deployed, and exactly what's deployed reflects exactly what's here. [Flux](https://fluxcd.io/) continuously reconciles the cluster against this repository; nothing is ever deployed by running `kubectl apply` by hand.

> **This repo contains no application source code.** It exists purely to describe *what should be running, where, and at what version*. Application code, tests, and CI pipelines live in [`Study_App`](https://github.com/AhsanRahat12/Study_App) — that pipeline is what keeps this repo up to date automatically.

## How This Repo Gets Updated

This repository is not edited by hand in the normal course of operation. Every update is written by automation, driven by the CI/CD pipeline in `Study_App`:

1. A release is cut in `Study_App` (backend or frontend, versioned independently).
2. A scanned, multi-stage Docker image is built and pushed to `ghcr.io`.
3. A workflow authenticates to this repo using a **repository-scoped SSH deploy key** and updates the relevant Kustomize overlay's image tag.
4. **Dev**: the change is committed directly to `main` — fast, low-stakes, always current.
5. **Prod**: the change is opened as a **pull request** instead — requires human review and approval before merging.
6. Flux detects the change (short polling interval) and reconciles the cluster to match.

The only manual step in this entire loop is approving the production pull request.

## Repository Structure

```
.
├── apps/
│   ├── base/                  # Environment-agnostic manifests — the source of truth
│   │   ├── backend/
│   │   │   ├── deployment.yaml
│   │   │   ├── kustomization.yaml
│   │   │   └── service.yaml
│   │   ├── frontend/
│   │   │   ├── deployment.yaml
│   │   │   ├── kustomization.yaml
│   │   │   └── service.yaml
│   │   └── kustomization.yaml
│   ├── dev/                   # Dev overlay — patches base for the dev environment
│   │   ├── backend/
│   │   ├── frontend/
│   │   ├── kustomization.yaml
│   │   └── namespace.yaml
│   └── prod/                  # Prod overlay — same shape as dev, different tags/prefix
│       ├── backend/
│       ├── frontend/
│       ├── kustomization.yaml
│       └── namespace.yaml
└── clusters/
    └── dev/                   # Flux's own bootstrap config + the Kustomization
                                 # resource telling Flux to sync apps/dev
```

**Base manifests are never duplicated.** Every environment overlay uses Kustomize to *patch* the base rather than maintaining its own full copy of the Deployment/Service definitions — a change to a shared field only needs to happen once, in `base/`.

## Environments

| | Namespace prefix | Image tags | Update method |
|---|---|---|---|
| **Dev** | `dev-` | Tracks the latest release per component | Auto-committed |
| **Prod** | `prod-` | Pinned to an explicitly reviewed release | Pull request, manual merge |

Each overlay sets its own `namePrefix` (via Kustomize), so both environments can run in the same cluster and namespace scheme without resource name collisions.

## Flux Configuration

`clusters/dev/apps.yaml` defines a Flux `Kustomization` resource — distinct from a plain Kustomize `kustomization.yaml` — that tells Flux:

- Watch `./apps/dev` in this repository
- Reconcile every 30 seconds
- `prune: true` — if a resource is removed from the manifests, remove it from the cluster too; the cluster is a strict mirror of Git, not an append-only target

## Authentication

Flux authenticates to this repository using a dedicated, **repository-scoped SSH deploy key** — not a personal account credential. It has access to exactly this one repository and nothing else, limiting the blast radius if it were ever compromised.

## Related

- **[Study_App](https://github.com/AhsanRahat12/Study_App)** — application source code and the CI/CD pipeline that updates this repo
