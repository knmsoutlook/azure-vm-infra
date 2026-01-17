# README.md

## Prerequisites
- Azure subscription
- GitHub repository for this infrastructure
- SSH key pair

## Azure Service Principal
Create a service principal and note the output values:

```bash
az ad sp create-for-rbac --name terraform-sp --role Contributor --scopes /subscriptions/<SUBSCRIPTION_ID>
