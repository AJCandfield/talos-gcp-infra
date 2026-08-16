# Direction freeze

## Current direction

This repository is a portfolio implementation of Talos Linux Kubernetes infrastructure on Google Cloud, currently limited to planning and scaffolding. The GCP organization is **alex-candfield-org**, organization ID **12751890829**. Future tenancy should use explicit folders and projects rather than placing all resources directly in the organization, with folder/project naming and ownership reviewed before any bootstrap.

The eventual implementation should favor declarative Terraform/Terragrunt, Talos machine configuration, least-privilege identity, reproducible CI, Flux for workload reconciliation, and encrypted configuration managed with SOPS/age. A Kamaji or other centralized control-plane possibility should be evaluated alongside self-managed Talos control planes.

GitHub repository lifecycle is managed by the sibling `tf-repo-management` project. GitLab is unused for now. No dates have been committed.

## Required prerequisites before GCP project creation

No GCP mutation is authorized in this bootstrap. Before creating a project, record and review:

- billing account ID and authorization to link it;
- folder ID and approved folder/project naming convention;
- project ID, project name, region, and zones;
- credentials or a CI identity with least-privilege permissions;
- provider configuration and an explicit, reviewed Terraform/Terragrunt bootstrap plan;
- networking, DNS, IAM, state, and ownership decisions.

The organization ID above is known; the other values are intentionally unresolved. Do not guess them or create resources until all required values and an unambiguous bootstrap are present.

## Explicitly unresolved architecture questions

- Which billing account, folder, project ID/name, region, and zones will be used?
- Should the cluster be self-managed Talos on Compute Engine or use Kamaji/another centralized control-plane alternative?
- What networking, ingress, DNS, and certificate architecture is appropriate?
- Which storage class and backup/disaster-recovery objectives are required?
- Where should CI run, and should it use GitHub OIDC Workload Identity Federation?
- What Flux tenancy, bootstrap ownership, and promotion workflow are required?
- What SOPS/age recipient ownership, rotation, and recovery process will be adopted?
- When is a remote, locked Terraform state backend justified?

No GCP resources, buckets, clusters, or Terraform applies are part of this bootstrap.
