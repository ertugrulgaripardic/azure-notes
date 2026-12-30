# Azure CLI cheatsheet

All names, locations and IDs are placeholders.

## Sign in and context

~~~bash
az login
az account list -o table
az account set --subscription "<subscription-name-or-id>"
az account show -o table              # check before every change
az configure --defaults group=rg-demo location=westeurope
~~~

## Resource groups

~~~bash
az group create -n rg-demo -l westeurope --tags env=test owner=me
az group list -o table
az resource list -g rg-demo -o table
az group delete -n rg-demo --yes --no-wait      # removes everything inside
~~~

## Virtual machine with a network

~~~bash
az network vnet create -g rg-demo -n vnet-demo \
  --address-prefixes 10.10.0.0/16 --subnet-name snet-app --subnet-prefixes 10.10.1.0/24

az vm create -g rg-demo -n vm-demo \
  --image Ubuntu2204 --size Standard_B2s \
  --vnet-name vnet-demo --subnet snet-app \
  --admin-username azureuser --generate-ssh-keys

az vm list -g rg-demo -d -o table               # with power state and IPs
az vm deallocate -g rg-demo -n vm-demo          # stop paying for compute
az vm start -g rg-demo -n vm-demo
az vm open-port -g rg-demo -n vm-demo --port 443
~~~

## Network security groups

~~~bash
az network nsg list -g rg-demo -o table
az network nsg rule create -g rg-demo --nsg-name nsg-demo -n allow-https \
  --priority 200 --access Allow --protocol Tcp --direction Inbound \
  --destination-port-ranges 443
az network nsg rule list -g rg-demo --nsg-name nsg-demo -o table
~~~

## Storage

~~~bash
az storage account create -g rg-demo -n stdemo12345 --sku Standard_LRS --min-tls-version TLS1_2
az storage container create --account-name stdemo12345 -n backups --auth-mode login
az storage blob upload --account-name stdemo12345 -c backups -f ./file.txt -n file.txt --auth-mode login
~~~

## Identity and access

~~~bash
az ad signed-in-user show --query id -o tsv
az role assignment list --assignee <user-or-principal-id> -o table
az role assignment create --assignee <principal-id> --role "Reader" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-demo
az keyvault create -g rg-demo -n kv-demo-12345 --enable-rbac-authorization true
az keyvault secret list --vault-name kv-demo-12345 -o table     # names only
~~~

## AKS

~~~bash
az aks create -g rg-demo -n aks-demo --node-count 2 --generate-ssh-keys
az aks get-credentials -g rg-demo -n aks-demo       # writes the kubeconfig
kubectl config current-context
az aks nodepool scale -g rg-demo --cluster-name aks-demo -n nodepool1 --node-count 3
az aks stop -g rg-demo -n aks-demo                   # stop a test cluster to save cost
~~~

## Monitoring

~~~bash
az monitor metrics list --resource <resource-id> --metric "Percentage CPU" --interval PT5M -o table
az monitor activity-log list -g rg-demo --offset 1d -o table
az monitor action-group create -g rg-demo -n ag-oncall --action email oncall oncall@example.com
az monitor metrics alert create -g rg-demo -n high-cpu --scopes <resource-id> \
  --condition "avg Percentage CPU > 85" --window-size 5m --evaluation-frequency 1m \
  --action ag-oncall
~~~

## Output and querying

~~~bash
az vm list -o table
az vm list --query "[].{name:name, size:hardwareProfile.vmSize}" -o table   # JMESPath
az vm show -g rg-demo -n vm-demo --query "powerState" -o tsv
az <command> --help
az find "create a storage account"
~~~

## Habits

- Check `az account show` before creating or deleting anything.
- Use `--no-wait` for long operations and check the result later.
- Put test resources in their own resource group so one command cleans up everything.
- Never put keys or passwords in scripts; use Key Vault and managed identities.
