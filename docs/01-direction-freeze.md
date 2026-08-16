# Direction freeze

## Current direction

This repository is a portfolio implementation of Talos Linux Kubernetes infrastructure on Google Cloud. GitHub repository lifecycle is managed by the sibling `tf-github` project. This repository currently contains planning and scaffolding only.

The eventual implementation should favor declarative Terraform/Terragrunt, Talos machine configuration, least-privilege identity, reproducible CI, and encrypted configuration managed with SOPS/age. Terraform state remains local during this bootstrap phase.

## Explicitly unresolved architecture questions

- Which GCP project, region, zones, and billing/organization boundaries will be used?
- Should the cluster be self-managed Talos on Compute Engine or use a managed control-plane alternative?
- What networking, ingress, DNS, and certificate architecture is appropriate?
- Which storage class and backup/disaster-recovery objectives are required?
- Where should CI run, and should it use GitHub OIDC Workload Identity Federation?
- What SOPS/age recipient ownership, rotation, and recovery process will be adopted?
- When is a remote, locked Terraform state backend justified?

No GCP resources, buckets, clusters, or Terraform applies are part of this bootstrap.
