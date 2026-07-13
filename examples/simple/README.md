# Simple example

Minimal GKE zonal cluster with spot nodes using module defaults.

## What this deploys

- 1 zonal GKE cluster (`us-central1-a`)
- Spot node pool with default machine type and node count
- Workload Identity enabled

## Usage

Copy this example (or clone the repo) and run it locally. Do **not** consume `examples/*` as a Registry module source.

```bash
cp terraform.tfvars.example terraform.tfvars
# edit project_id
terraform init
terraform plan
terraform apply
```

Required input: `project_id`.

## After apply

```bash
# use the printed get_credentials_command, or:
gcloud container clusters get-credentials gke-spot-simple --zone us-central1-a
```
