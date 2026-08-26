# talos-gcp-infra

Portfolio direction and future infrastructure-as-code for a low-cost Kubernetes learning platform on Google Cloud.

## Intent and approach

This project will describe a declarative GCP tenancy and Kubernetes platform, with Terraform/Terragrunt, least-privilege identity, reproducible CI, Flux for workload reconciliation, and SOPS/age for bootstrap encryption. The initial compute and control-plane model remains under evaluation.

The sibling `tf-repos` project manages this public repository's GitHub lifecycle. GitLab is unused for now.

## Current status

Planning and repository scaffolding only. No GCP resources, projects, billing links, buckets, clusters, credentials, or Terraform applies are included. Open architecture and prerequisite questions are recorded in [docs/01-direction-freeze.md](docs/01-direction-freeze.md).

## Initial platform checklist

The checklist records the current direction. Decisions become ADRs when they are made.

### Locked in

- [x] Google Cloud as the target platform.
- [x] Terraform and Terragrunt for infrastructure-as-code.
- [x] mise and pre-commit for a reproducible local toolchain.
- [x] Flux for GitOps reconciliation.
- [x] Kyverno for Kubernetes policy enforcement.
- [x] cert-manager for certificate lifecycle management.
- [x] SOPS and age for bootstrap-secret encryption.

### Evaluate before implementation

- [ ] GCP tenancy: folders, project, billing, APIs, naming, region, and zones.
- [ ] Terraform state: local bootstrap workflow and criteria for moving to locked remote state.
- [ ] Compute model: zonal GKE Standard, GKE Autopilot, or self-managed Talos/k3s on Compute Engine.
- [ ] Networking: VPC, subnets, Pod/Service ranges, private access, DNS, and NetworkPolicy-capable dataplane/CNI.
- [ ] IAM: workload identities, least-privilege roles, CI federation, and secret access.
- [ ] Storage: GCS, persistent disks, backup requirements, and lifecycle controls.
- [ ] Exposure: GKE Gateway, NGINX Ingress, or private-only access.
- [ ] Capacity: autoscaling, Spot workloads, resource limits, and node-pool cost caps.
- [ ] Runtime secrets: GCP Secret Manager and External Secrets Operator.
- [ ] Observability: a costed metrics/logs/traces approach; Grafana Alloy and Grafana Cloud remain candidates.
- [ ] Kine and Kamaji: defer unless a specific datastore or hosted-control-plane experiment requires them.
- [ ] Service mesh: defer Istio, Linkerd, and similar tooling until a concrete requirement exists.
