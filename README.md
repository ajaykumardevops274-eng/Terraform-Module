# Terraform Azure Modules — Infrastructure Lab

Terraform learning repository covering Azure resource groups, storage accounts, virtual networks and subnets.

> **Status:** Hands-on lab. Review the Terraform source before deployment. This README documents intended learning outcomes, not a claim of production deployment.

## Goals

- Practice Terraform provider and resource configuration for Azure.
- Understand how resources relate: resource group → VNet → subnet; resource group → storage.
- Evolve repeated resources into reusable child modules.
- Validate infrastructure changes before applying.

## Prerequisites

- Terraform CLI installed.
- Azure subscription and permissions to create lab resources.
- Azure CLI authentication (`az login`) or another supported provider authentication method.
- A separate, non-production Azure resource group or subscription for testing.

## Suggested workflow

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan
# Inspect proposed changes and estimated costs before proceeding.
terraform apply
```

Run these commands **in the directory containing the root Terraform configuration**. Supply required variables as defined by the existing code.

## Recommended module structure (future refactor)

```text
.
├── modules/
│   ├── resource-group/
│   ├── virtual-network/
│   ├── subnet/
│   └── storage-account/
├── environments/
│   ├── dev.tfvars
│   └── qa.tfvars
├── main.tf
├── variables.tf
├── outputs.tf
└── versions.tf
```

This is a **target structure**, not necessarily the current repository layout.

## Security and quality checklist

- Never commit passwords, client secrets, `.tfstate`, `.tfvars` containing secrets, or `.terraform/`.
- Prefer OIDC/managed identity over long-lived credentials.
- Use a protected remote backend with separate state keys for environments.
- Run `terraform fmt`, `terraform validate` and a security scanner in pull requests.
- Review `terraform plan` before applying; avoid automatic production applies.
- Limit public network exposure and review storage account access settings.

## Cleanup

After reviewing dependent resources, run `terraform destroy` **only against the intended lab state/workspace**. Confirm the plan before deleting anything.

## Next improvements

- Document actual root module inputs/outputs.
- Add module-level examples and validation.
- Add CI checks and an architecture diagram.
- Verify a complete deployment in a disposable Azure environment.
