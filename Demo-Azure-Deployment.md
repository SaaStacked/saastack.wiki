# Azure deployment

Follow the instructions in [DEPLOYMENT.md](https://github.com/jezzsantos/saastack/blob/main/docs/DEPLOYMENT.md) to setup the infrastructure in Azure or AWS.

> Note: these deployments are low-cost environments, but not the lowest cost possible.


# Azure Demo environment (ultra low cost)

Many resources created by default in Azure are low-cost, but costs per month are still in the 100's dollars per month!
This is too expensive to run a Demo site fulltime.

We need to reduce the cost even further, in this way:

### Azure SQL Server

1. 1. 1. Do NOT use Elastic Pools (v-Core based) pricing models, use a Single Database (DTU-based).
1. 1. 1. Select Basic (B plan), use DTU, and move to lowest Data max size (like 1GB)
1. 1. 1. Set backup storage redundancy to Local redundancy
1. 1. 1. Delete the elastic pool that was created.

### Azure App Services

Change to the F1 plan, which is Free, but very limited

### Azure Service Bus

Change to Standard plan (minimum required for Topics)

### Azure Storage

Use no redundancy, or local redundancy LRS