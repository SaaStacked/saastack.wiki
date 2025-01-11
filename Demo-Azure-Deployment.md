# Deployment

Follow the instructions in [DEPLOYMENT.md](https://github.com/jezzsantos/saastack/blob/main/docs/DEPLOYMENT.md) to setup the infrastructure in Azure or AWS.

## Azure cost reduction

Many resources created by default in Azure are low cost, but costs per month are still in the 100's dollars per month! Too expensive to run a Demo site fulltime.
We need to reduce the cost even further, in this way:

### Azure SQL Server

Select DTU, and move to lowest DTU units

### Azure App Services

Change to a lower plan

### Azure Service Bus

Change to a lower plan

### Azure Storage

Use no redundancy or local redundancy