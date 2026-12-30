# azure-notes

Notes on Azure fundamentals and the Azure CLI. These are study and reference notes; names, regions and IDs in the examples are placeholders.

## Contents

| File | What's inside |
|---|---|
| [az-cli-cheatsheet.md](az-cli-cheatsheet.md) | Azure CLI commands for resource groups, VMs, networking, AKS, monitoring |

## The mental model

~~~text
Tenant (Microsoft Entra ID: users, groups, apps)
  '- Management group (optional, groups subscriptions)
       '- Subscription (billing and access boundary)
            '- Resource group (lifecycle container)
                 '- Resource (VM, storage account, AKS cluster, database, ...)
~~~

- **Subscription**: where resources are billed and where quotas apply.
- **Resource group**: resources that are created, managed and deleted together. A resource lives in exactly one group.
- **Region**: where a resource physically runs. Pick one close to users and keep related resources together to avoid cross-region traffic cost and latency.
- **Tags**: key-value labels (`env=prod`, `owner=team-a`) used for cost reports and automation.

## Identity and access

| Concept | Short explanation |
|---|---|
| Microsoft Entra ID | The identity service (formerly Azure AD): users, groups, service principals |
| RBAC | Role assignments = who (principal) + what role + which scope (subscription, group, resource) |
| Built-in roles | Owner, Contributor (no access management), Reader, plus many service-specific roles |
| Managed identity | An identity for an Azure resource, so apps can call other services without stored secrets |
| Key Vault | Stores secrets, keys and certificates; access is controlled by RBAC or access policies |

Principle: give the least access at the smallest scope, and use managed identities instead of passwords in config files.

## Networking

- **Virtual network (VNet)** with **subnets**: the private network for your resources.
- **Network security group (NSG)**: allow/deny rules at subnet or NIC level (priority-ordered, lowest number first).
- **Load balancing**: Load Balancer (layer 4), Application Gateway (layer 7, WAF), Front Door (global, layer 7).
- **Private endpoints**: reach a PaaS service (storage, database) over a private IP in your VNet.
- **DNS**: Azure DNS for public zones, private DNS zones for names inside VNets.

## Compute options

| Service | When |
|---|---|
| Virtual Machines | Full control over the OS, lift-and-shift |
| VM Scale Sets | Identical VMs that scale in and out |
| App Service | Web apps and APIs without managing servers |
| AKS | Managed Kubernetes (the control plane is managed by Azure) |
| Container Apps | Containers with less Kubernetes overhead |
| Functions | Event-driven code, pay per execution |

## Monitoring

- **Azure Monitor**: metrics and platform logs for all resources.
- **Log Analytics workspace**: where logs are stored and queried with KQL.
- **Application Insights**: application performance monitoring (requests, dependencies, exceptions).
- **Alerts**: metric alerts, log alerts and activity-log alerts, routed through **action groups** (email, SMS, webhook).

A small KQL example (failed requests per 5 minutes):

~~~text
requests
| where timestamp > ago(1h) and success == false
| summarize failures = count() by bin(timestamp, 5m)
| order by timestamp asc
~~~

## Cost habits

- Tag everything, set budgets with alerts, and delete test resource groups when finished.
- Stop (deallocate) VMs you are not using: a stopped-but-allocated VM still costs.
- Use Azure Advisor recommendations for right-sizing.

## Study plan

- [ ] AZ-900 fundamentals
- [ ] AZ-104 administrator topics: identity, networking, storage, compute, monitoring
- [ ] Hands-on: a small VNet, a VM and a storage account built with the CLI, then deleted
