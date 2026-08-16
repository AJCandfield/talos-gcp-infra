# talos-gcp-infra

Portfolio direction and future infrastructure-as-code for Talos Kubernetes on Google Cloud.

## Intent and approach

This project will describe a declarative GCP tenancy and Talos Kubernetes platform, with reusable Terraform/Terragrunt modules, least-privilege identity, reproducible CI, Flux for workload reconciliation, and SOPS/age for encrypted configuration. A Kamaji or other centralized control-plane arrangement remains a possibility to evaluate.

The sibling `tf-repo-management` project manages this public repository's GitHub lifecycle. GitLab is unused for now.

## Current status

Planning and repository scaffolding only. No GCP resources, projects, billing links, buckets, clusters, credentials, or Terraform applies are included. Open architecture and prerequisite questions are recorded in [docs/01-direction-freeze.md](docs/01-direction-freeze.md); the SOPS/age policy remains a placeholder in [docs/sops-age-policy.md](docs/sops-age-policy.md).
