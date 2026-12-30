# Azure DevSecOps Lab (Terraform)
![Terraform CI](https://github.com/sflorinm/azure-devsecops-lab/actions/workflows/terraform.yml/badge.svg)

Infrastructură de rețea în Azure creată ca cod (IaC) folosind Terraform.

## Resurse deployate
- **Resource Group**: `rg-devops-lab-dev` (`germanywestcentral`)
- **Virtual Network**: `vnet-devops-lab` (`10.0.0.0/16`)
  - `snet-public` (`10.0.1.0/24`)
  - `snet-private` (`10.0.2.0/24`)
- **Network Security Group**: `nsg-private` (asociat cu `snet-private`, regula `Deny-Internet-Inbound` pe prioritatea 100)

## Utilizare
```powershell
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply