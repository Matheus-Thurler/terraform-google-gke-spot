# GKE Cluster Submodule

Provisions a cost-effective GKE zonal cluster with a spot instance node pool on Google Cloud Platform.

This submodule is the core component of the [terraform-google-gke-spot](https://registry.terraform.io/modules/Matheus-Thurler/gke-spot/google/latest) module.

## Usage

```hcl
module "gke_spot" {
  source  = "Matheus-Thurler/gke-spot/google//modules/gke-cluster"
  version = "~> 1.0"

  project_id   = "my-gcp-project"
  cluster_name = "my-cluster"
  zone         = "us-central1-a"

  node_count   = 2
  machine_type = "e2-medium"
  spot_enabled = true
}
```

## Features

- GKE zonal cluster (free management fee under GCP free tier)
- Spot instance node pool (up to 91% cost reduction)
- On-demand system node pool so GKE Deployments can schedule alongside Spot
- Workload Identity enabled by default
- Optional autoscaling and network policy
- Configurable maintenance window

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5.0 |
| <a name="requirement_google"></a> [google](#requirement\_google) | >= 5.0.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_google"></a> [google](#provider\_google) | >= 5.0.0 |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [google_container_cluster.this](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster) | resource |
| [google_container_node_pool.spot](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool) | resource |
| [google_container_node_pool.system](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | Name of the GKE cluster | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | GCP project ID | `string` | n/a | yes |
| <a name="input_disk_size_gb"></a> [disk\_size\_gb](#input\_disk\_size\_gb) | Disk size in GB for each node | `number` | `30` | no |
| <a name="input_disk_type"></a> [disk\_type](#input\_disk\_type) | Disk type for nodes (pd-standard or pd-ssd) | `string` | `"pd-standard"` | no |
| <a name="input_enable_network_policy"></a> [enable\_network\_policy](#input\_enable\_network\_policy) | Enable network policy on the cluster | `bool` | `false` | no |
| <a name="input_enable_system_node_pool"></a> [enable\_system\_node\_pool](#input\_enable\_system\_node\_pool) | Create a small on-demand node pool for GKE system Deployments (kube-dns, metrics-server, GMP). Required when the workload pool is Spot: GKE only auto-tolerates DaemonSets, not Deployments. | `bool` | `true` | no |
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
