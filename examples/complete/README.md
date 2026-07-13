# Complete example

Full configuration of the GKE spot module: custom network settings, autoscaling, network policy, maintenance window, and labels.

## What this deploys

- Zonal GKE cluster with configurable zone/region
- Spot node pool with autoscaling (`min_node_count` / `max_node_count`)
- Network policy enabled
- Maintenance window and resource labels

## Usage

Copy this example (or clone the repo) and run it locally. Do **not** consume `examples/*` as a Registry module source.

```bash
cp terraform.tfvars.example terraform.tfvars
# edit project_id and optional overrides
terraform init
terraform plan
terraform apply
```

Required input: `project_id`. All other variables have defaults — see `variables.tf` and `terraform.tfvars.example`.

## After apply

```bash
# use the printed get_credentials_command
```
