# talos-gcp-infra

Portfolio direction and future infrastructure-as-code for a low-cost Kubernetes learning platform on Google Cloud.

## Intent and approach

This project will describe a declarative GCP tenancy and self-managed Talos Kubernetes platform, with Terraform/Terragrunt, least-privilege identity, reproducible CI, Flux for workload reconciliation, and SOPS/age for bootstrap encryption. The initial Talos node topology and control-plane endpoint remain under evaluation.

The sibling `tf-repos` project manages this public repository's GitHub lifecycle. GitLab is unused for now.

## Current status

Planning and repository scaffolding only. No GCP resources, projects, billing links, buckets, clusters, credentials, or Terraform applies are included.

## Initial platform checklist

The checklist records the current direction. Decisions become ADRs when they are made.

### Locked in

- [x] Google Cloud as the target platform.
- [x] Talos Linux for self-managed Kubernetes nodes on Compute Engine.
- [x] Terraform and Terragrunt for infrastructure-as-code.
- [x] mise and pre-commit for a reproducible local toolchain.
- [x] Flux for GitOps reconciliation.
- [x] Kyverno for Kubernetes policy enforcement.
- [x] cert-manager for certificate lifecycle management.
- [x] SOPS and age for bootstrap-secret encryption.

### Evaluate before implementation

- [ ] GCP tenancy: folders, project, billing, APIs, naming, region, and zones.
- [ ] Terraform state: local bootstrap workflow and criteria for moving to locked remote state.
- [ ] Talos image supply chain: version, schematic, verification, private GCS staging, and immutable Compute Engine custom images.
- [ ] Node topology: control-plane and worker count, machine types, disk sizing, zone, and whether workloads may run on the control plane.
- [ ] Control-plane endpoint: direct static IP or TCP proxy load balancer, with a restricted administrator access path.
- [ ] Networking: VPC, subnets, Pod/Service ranges, private access, DNS, firewall rules, and a NetworkPolicy-capable CNI.
- [ ] IAM: least-privilege deployer, node, workload, CI-federation, and secret-access identities.
- [ ] Storage: GCS image staging/backups, persistent disks, GCP cloud-controller-manager/CSI integration, and lifecycle controls.
- [ ] Application exposure: Gateway API, NGINX Ingress, or private-only access.
- [ ] Capacity: worker autoscaling, Spot workloads, resource limits, and Compute Engine cost caps.
- [ ] Runtime secrets: GCP Secret Manager and External Secrets Operator.
- [ ] Observability: a costed metrics/logs/traces approach; Grafana Alloy and Grafana Cloud remain candidates.
- [ ] Kine and Kamaji: defer unless a specific datastore or hosted-control-plane experiment requires them.
- [ ] Service mesh: defer Istio, Linkerd, and similar tooling until a concrete requirement exists.
