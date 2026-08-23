# terraform-google-gke-spot

[![Terraform Registry](https://img.shields.io/badge/Terraform%20Registry-Matheus--Thurler%2Fgke--spot%2Fgoogle-blue?logo=terraform)](https://registry.terraform.io/modules/Matheus-Thurler/gke-spot/google/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/Matheus-Thurler/terraform-google-gke-spot/terraform-ci.yml?branch=main&label=Terraform%20CI&logo=githubactions)](https://github.com/Matheus-Thurler/terraform-google-gke-spot/actions/workflows/terraform-ci.yml)

Terraform module for deploying a **cost-effective GKE cluster** on Google Cloud Platform using the free-tier zonal cluster and spot instances.

## Why?

GKE offers **one free zonal cluster per billing account** (no cluster management fee). Combined with **spot instances** (up to 91% cheaper), you can run Kubernetes on GCP for almost nothing — perfect for learning, development, and small workloads.

## Features

- GKE zonal cluster (free management fee)
- Spot instance node pool (up to 91% cost reduction)
- On-demand **system node pool** so kube-dns / metrics-server can schedule (Spot taint)
- Configurable machine types and node count
- Auto-scaling support
- Workload Identity enabled by default
- Network policy support
- Configurable maintenance window

## Usage

### From Terraform Registry

```hcl
module "gke_spot" {
  source  = "Matheus-Thurler/gke-spot/google"
  version = "~> 1.2"

  project_id   = "my-gcp-project"
  cluster_name = "my-cluster"
  zone         = "us-central1-a"

  node_count   = 2
  machine_type = "e2-medium"
  spot_enabled = true
  disk_size_gb = 30
}
```

### Using the submodule from the Registry

When you want only the inner module (without the root wrapper), use `//` before the submodule path — see [Why `//` in module sources?](#why--in-module-sources) below.

```hcl
module "gke_spot" {
  source  = "Matheus-Thurler/gke-spot/google//modules/gke-cluster"
  version = "~> 1.2"

  project_id   = "my-gcp-project"
  cluster_name = "my-cluster"
  zone         = "us-central1-a"

  node_count   = 2
  machine_type = "e2-medium"
  spot_enabled = true
  disk_size_gb = 30
}
```

### Why `//` in module sources?

In Terraform, a module `source` has two parts:

```
<module-address>//<subdirectory-within-the-package>
```

The double slash is a **delimiter**, not a URL path. It tells Terraform: "download the package `Matheus-Thurler/gke-spot/google`, then use the code inside `modules/gke-cluster`".

| Source | What Terraform does |
|--------|---------------------|
| `Matheus-Thurler/gke-spot/google` | Uses the root module (wrapper) |
| `Matheus-Thurler/gke-spot/google//modules/gke-cluster` | Uses the `modules/gke-cluster` submodule |
| `Matheus-Thurler/gke-spot/google/modules/gke-cluster` | **Invalid** — Terraform treats the whole string as the module name and fails to resolve it |

The same rule applies to Git sources (`git::https://...//path`) and local paths are unrelated — only the Registry/Git remote syntax uses `//`.

## Spot taint and system pods

GKE (and this module) taint Spot nodes with `cloud.google.com/gke-spot=true:NoSchedule`.

Only **DaemonSets** managed by GKE (kube-proxy, fluentbit, netd, CSI, metadata-server) get that toleration automatically. **Deployments** such as kube-dns, metrics-server, Konnectivity, and GMP stay `Pending` on an all-Spot cluster.

This module therefore creates a small **on-demand** system pool by default (`e2-small` × 1). Disable with `enable_system_node_pool = false` only if you know you will tolerate every system Deployment yourself.

Workloads that should run on Spot nodes need:

```yaml
spec:
  tolerations:
    - key: cloud.google.com/gke-spot
      operator: Equal
      value: "true"
      effect: NoSchedule
```

Without that toleration, pods land on the system pool (or stay Pending if it is full).

## Examples

- [Simple](./examples/simple/) — Minimal cluster with defaults
- [Complete](./examples/complete/) — Full configuration with all options

## Cost Breakdown

Estimates from Infracost (us-central1, 2 nodes, 30 GB pd-standard disk each). Cluster management fee is $0 on the zonal free tier.

| Component | Cost |
|-----------|------|
| GKE cluster management (zonal) | **$0/month** (free tier) |
| 1x e2-small on-demand (system pool, default) | ~$12/month |
| 2x e2-micro spot nodes | ~$8.50/month |
| 2x e2-small spot nodes | ~$14.60/month |
| 2x e2-medium spot nodes | ~$27/month |

Spot prices vary by region and demand. Run [Infracost](https://www.infracost.io/) on your config for an up-to-date estimate.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5.0 |
| <a name="requirement_google"></a> [google](#requirement\_google) | >= 5.0.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| <a name="module_gke_cluster"></a> [gke\_cluster](#module\_gke\_cluster) | ./modules/gke-cluster | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | Name of the GKE cluster | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | GCP project ID | `string` | n/a | yes |
| <a name="input_disk_size_gb"></a> [disk\_size\_gb](#input\_disk\_size\_gb) | Disk size in GB for each node | `number` | `30` | no |
| <a name="input_disk_type"></a> [disk\_type](#input\_disk\_type) | Disk type for nodes (pd-standard or pd-ssd) | `string` | `"pd-standard"` | no |
| <a name="input_enable_network_policy"></a> [enable\_network\_policy](#input\_enable\_network\_policy) | Enable network policy on the cluster | `bool` | `false` | no |
| <a name="input_enable_system_node_pool"></a> [enable\_system\_node\_pool](#input\_enable\_system\_node\_pool) | Create a small on-demand node pool for GKE system Deployments (kube-dns, metrics-server, GMP). Required when the workload pool is Spot. | `bool` | `true` | no |
| <a name="input_kubernetes_version"></a> [kubernetes\_version](#input\_kubernetes\_version) | Kubernetes version (leave empty for latest) | `string` | `""` | no |
| <a name="input_labels"></a> [labels](#input\_labels) | Labels to apply to the cluster and nodes | `map(string)` | `{}` | no |
| <a name="input_machine_type"></a> [machine\_type](#input\_machine\_type) | Machine type for nodes | `string` | `"e2-medium"` | no |
| <a name="input_maintenance_start_time"></a> [maintenance\_start\_time](#input\_maintenance\_start\_time) | Maintenance window start time (UTC, format: HH:MM) | `string` | `"03:00"` | no |
| <a name="input_max_node_count"></a> [max\_node\_count](#input\_max\_node\_count) | Maximum number of nodes for autoscaling | `number` | `5` | no |
| <a name="input_min_node_count"></a> [min\_node\_count](#input\_min\_node\_count) | Minimum number of nodes for autoscaling (0 to disable) | `number` | `0` | no |
| <a name="input_network"></a> [network](#input\_network) | VPC network name | `string` | `"default"` | no |
| <a name="input_node_count"></a> [node\_count](#input\_node\_count) | Number of nodes in the node pool | `number` | `2` | no |
| <a name="input_region"></a> [region](#input\_region) | GCP region | `string` | `"us-central1"` | no |
| <a name="input_spot_enabled"></a> [spot\_enabled](#input\_spot\_enabled) | Enable spot instances for the node pool | `bool` | `true` | no |
| <a name="input_subnetwork"></a> [subnetwork](#input\_subnetwork) | VPC subnetwork name | `string` | `"default"` | no |
| <a name="input_system_disk_size_gb"></a> [system\_disk\_size\_gb](#input\_system\_disk\_size\_gb) | Disk size in GB for system pool nodes | `number` | `20` | no |
| <a name="input_system_machine_type"></a> [system\_machine\_type](#input\_system\_machine\_type) | Machine type for the on-demand system pool | `string` | `"e2-small"` | no |
| <a name="input_system_node_count"></a> [system\_node\_count](#input\_system\_node\_count) | Number of nodes in the on-demand system pool | `number` | `1` | no |
| <a name="input_zone"></a> [zone](#input\_zone) | GCP zone for the zonal cluster (free tier) | `string` | `"us-central1-a"` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_cluster_ca_certificate"></a> [cluster\_ca\_certificate](#output\_cluster\_ca\_certificate) | CA certificate of the GKE cluster |
| <a name="output_cluster_endpoint"></a> [cluster\_endpoint](#output\_cluster\_endpoint) | Endpoint of the GKE cluster |
| <a name="output_cluster_location"></a> [cluster\_location](#output\_cluster\_location) | Location (zone) of the cluster |
| <a name="output_cluster_name"></a> [cluster\_name](#output\_cluster\_name) | Name of the GKE cluster |
| <a name="output_get_credentials_command"></a> [get\_credentials\_command](#output\_get\_credentials\_command) | gcloud command to get cluster credentials |
| <a name="output_node_pool_name"></a> [node\_pool\_name](#output\_node\_pool\_name) | Name of the spot node pool |
| <a name="output_system_node_pool_name"></a> [system\_node\_pool\_name](#output\_system\_node\_pool\_name) | Name of the on-demand system node pool (null if disabled) |
<!-- END_TF_DOCS -->

## Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Commit using [Conventional Commits](https://www.conventionalcommits.org/)
4. Push and open a PR
5. Wait for CI checks to pass

## License

Apache 2.0 — see [LICENSE](./LICENSE)
