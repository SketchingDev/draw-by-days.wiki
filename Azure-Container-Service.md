## Setting up AKS

1. [Install Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
2. [Deploy an Azure Container Service (AKS) cluster](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)

## Setup AzureDNS

1. [Setting up ExternalDNS for Services on Azure](https://github.com/kubernetes-incubator/external-dns/blob/master/docs/tutorials/azure.md)

### Creating Service Principal
A service principal is required for ExternalDNS to modify AzureDNS with the IP of the service declaring the external DNS annotation.

1. Follow [Creating Azure Credentials Secret - (Optional) Create service principal](https://github.com/kubernetes-incubator/external-dns/blob/master/docs/tutorials/azure.md#optional-create-service-principal) to create `azure.json`.

#### Notes

Parameters for the command `az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/SUBSCRIPTION_ID/resourceGroups/externaldns" -n ExternalDnsServicePrincipal` can be found in the results of this command:

```
$az resource list
```

The JSON results of the `create-for-rbac` commands must be transformed into the following JSON with the filename azure.json so it will be mounted in the ExternalDNS container with that name.

```json
{
  "aadClientId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", <-- was appId
  "displayName": "ExternalDnsServicePrincipal",
  "name": "http://ExternalDnsServicePrincipal",
  
  # This need to be present in the file
  "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "resourceGroup": "externaldns",

  "aadClientSecret": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", <-- was password
  "tenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" <-- was tenant
}
```
