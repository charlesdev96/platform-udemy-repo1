# ${{ values.appName }}

Welcome to the documentation for **${{ values.appName }}**.

${{ values.appName }} is a small Python (Flask) web service created from the platform's Backstage template. It returns a greeting on its root URL and is used to demonstrate the full path from code to a running app on Kubernetes.

## Quick facts

| | |
|---|---|
| **Language** | Python 3.11 |
| **Framework** | Flask |
| **Port** | 5000 |
| **Container registry** | GitHub Container Registry (GHCR) |
| **Deployed by** | Argo CD (GitOps) |
| **Owner** | development |

## Run it locally

```bash
pip install flask
python app/app.py
```

Then open <http://localhost:5000>.

## Contents

- [Application architecture](application-architecture.md): how the pieces fit together.
- [Architecture deep dive](application-architecture-deepdive.md): what happens at each step, in detail.
