# talos-gcp-infra

Portfolio scaffolding for Talos Kubernetes infrastructure on Google Cloud.

> **Bootstrap status:** planning and repository scaffolding only. This project creates no GCP resources, buckets, clusters, or cloud state.

## Direction

Read [docs/01-direction-freeze.md](docs/01-direction-freeze.md) for the current direction and unresolved architecture questions. The SOPS/age handling policy is intentionally a placeholder in [docs/sops-age-policy.md](docs/sops-age-policy.md); no secrets are stored here.

## Layout

- `modules/`: future reusable infrastructure modules.
- `live/portfolio/`: future Terragrunt entry point.
- `docs/`: design decisions and security policy placeholders.

## Local checks

Use `mise install` on a fresh machine, then run:

```sh
terraform fmt -check -recursive
pre-commit run --all-files
```

CI runs checks only. Apply operations are deliberately absent from this repository.
