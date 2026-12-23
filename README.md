# DevSecOps GitOps

Declarative Kubernetes application configuration managed by Argo CD.

## Environment

- Lab

## Applications

- devsecops-app

## Deployment principles

- Git is the source of desired application state.
- Container images are pinned by digest.
- Deployment changes are submitted through pull requests.
- Argo CD reconciles application state.
- Credentials are excluded from this repository.
