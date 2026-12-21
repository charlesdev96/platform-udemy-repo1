# Application architecture

This page gives a high-level view of how **${{ values.appName }}** is built, shipped and run.

## Overview

```text
 Developer
    │  git push
    ▼
 GitHub repository ──► GitHub Actions (CI)
                           │ build & push image
                           ▼
                     GitHub Container Registry (GHCR)
                           │
 CI updates the image tag in the manifest and commits it
                           │
                           ▼
                     Argo CD (watches Git)
                           │ sync
                           ▼
                     Kubernetes cluster
                     └── namespace: ${{ values.appName }}
                         └── ${{ values.appName }} pod (Flask, port 5000)
```

## Components

| Component | Role |
|---|---|
| **Flask app** (`app/app.py`) | The service itself. Serves a greeting on `/`. |
| **Dockerfile** | Packages the app into a container image based on `python:3.11-slim`. |
| **GitHub Actions** (`.github/workflows/ci.yaml`) | Builds and pushes the image on every push to `main`, then updates the image tag in Git. |
| **GHCR** | Stores the container images, tagged with the Git commit SHA. |
| **Argo CD** | Keeps the cluster in sync with what is in Git. |
| **Crossplane** | Prepares the app's environment: namespace, image pull secret and service account. |
| **Backstage** | Created this repository from a template and shows this documentation and the component in the catalog. |

## Key ideas

- **Git is the source of truth.** Nobody deploys by hand: changing Git is how you change the cluster.
- **Every image is traceable.** Images are tagged with the commit SHA, so you can always tell which code is running.
- **Self-service.** A developer gets a new repo, CI pipeline, docs and a ready environment from one Backstage form.
