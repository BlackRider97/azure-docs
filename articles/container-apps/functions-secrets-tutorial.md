---
title: Manage Functions Access Keys secret stores in Azure Container Apps
description: Learn how to configure secret stores for Functions Access Keys in Azure Container Apps using Container Apps secrets, Azure Key Vault, or Azure Storage.
author: deepganguly
ms.author: deepganguly
ms.service: azure-container-apps
ms.topic: tutorial
ms.date: 08/06/2026
---

# Manage Functions Access Keys secret stores in Azure Container Apps

Azure Functions uses [Functions Access Keys](/azure/azure-functions/function-keys-how-to#understand-keys) to secure HTTP-triggered function endpoints. These keys include function keys, host keys, master keys, and system keys. When you run Azure Functions on Azure Container Apps, you can choose where these keys are stored by configuring the `AzureWebJobsSecretStorageType` setting.

This tutorial covers the three available secret store options for Functions Access Keys when running on Container Apps:

- **Container Apps Secret Store** (Recommended)
- **Azure Key Vault**
- **Azure Storage**

> [!NOTE]
> This tutorial is scoped to **Functions Access Keys** (host, function, master, and system keys) that the Functions runtime uses for HTTP endpoint authorization. For app-level secrets your function code consumes at runtime (such as connection strings or API keys), see [Manage secrets in Azure Container Apps](manage-secrets.md).

## Choose a storage backend

The following table summarizes the secret store options and their `AzureWebJobsSecretStorageType` configuration values:

| Option | `AzureWebJobsSecretStorageType` value | Key auto-generation |
|--------|---------------------------------------|---------------------|
| **Container Apps Secret Store** (Recommended) | `containerapps` | No - you must supply values using `keys set` |
| **Azure Key Vault** | `keyvault` | Not at startup - triggered by first management API call |
| **Azure Storage** | `blob` | Yes - the Functions runtime auto-generates keys at startup |

Container Apps secret storage isn't selected automatically. You must explicitly set `AzureWebJobsSecretStorageType` to `containerapps`. If the setting is absent or has an unrecognized value, the Functions host falls back to Blob Storage when `AzureWebJobsStorage` is available.

In this tutorial, you learn how to:

> [!div class="checklist"]
> * Configure the Container Apps secret store for Functions Access Keys
> * Use Azure Key Vault as the secret store with managed identity
> * Use Azure Storage as the secret store with auto-generation support
> * Manage Functions Access Keys using the Azure CLI

## Prerequisites

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/free/).
- [Azure CLI](/cli/azure/install-azure-cli) version 2.62.0 or higher.
- An existing [Azure Functions app in Container Apps](functions-usage.md) or permissions to create one.

## Overview of secret store options

### Container Apps Secret Store (Recommended)

Store Functions Access Keys natively in the container app's `configuration.secrets` array. This option is the recommended approach because it integrates directly with Container Apps and supports [Key Vault secret references](manage-secrets.md#reference-secret-from-key-vault) for enhanced security. With Key Vault references, your container app resolves secrets from Azure Key Vault on demand using managed identity, which makes this option suitable for both single-app and multi-app scenarios.

Key auto-generation isn't supported. You must supply key values using `az containerapp function keys set` or by configuring secrets directly.

### Azure Key Vault

Store Functions Access Keys in Azure Key Vault using the `AzureWebJobsSecretStorageType=keyvault` setting. The Functions runtime reads keys from Key Vault using managed identity. This option provides centralized secret management with comprehensive audit logging and access control.

Key auto-generation doesn't happen at startup. The Functions host starts successfully without keys in Key Vault. Keys are created when you first call the management API (for example, `az containerapp function keys list`). For more information, see [Key management with Azure Key Vault](functions-manage.md#key-management-with-azure-key-vault).

### Azure Storage

Store Functions Access Keys in Azure Blob Storage using the `AzureWebJobsSecretStorageType=blob` setting. This is the only option where the Functions runtime can **auto-generate** host keys. The runtime writes keys to blob storage when it starts and no keys exist.

For more information about configuring storage-based key management, see [Manage key storage](/azure/azure-functions/function-keys-how-to#manage-key-storage).

## Comparing the secret store options

The following table helps you choose the right secret store for your scenario:

| Feature | Container Apps Secret Store | Azure Key Vault | Azure Storage |
|---------|---------------------------|----------------|--------------|
| **`AzureWebJobsSecretStorageType`** | `containerapps` | `keyvault` | `blob` |
| **Storage location** | Container Apps `configuration.secrets` array | Azure Key Vault service | Azure Blob Storage |
| **Key auto-generation** | No | Not at startup (triggered by management API) | Yes (at startup) |
| **Key rotation** | Manual | Manual | Manual |
| **Managed identity** | Supported (via Key Vault references) | Supported | Supported |
| **Audit logging** | ARM activity logs | Comprehensive Key Vault logging | Storage diagnostics |
| **Centralized management** | Per container app (or centralized via Key Vault references) | Across apps | Per storage account |
| **Encryption at rest** | Platform-managed | Platform-managed | Depends on storage configuration |
| **Secret versioning** | No | Built-in | Blob versioning |
| **Best for** | Most scenarios (recommended) | Compliance-heavy or centralized management | Scenarios that require auto-generation |

> [!TIP]
> For most scenarios, the **Container Apps Secret Store** is the recommended option. For enhanced security, configure it with [Key Vault secret references](manage-secrets.md#reference-secret-from-key-vault) so that secret values are resolved from Azure Key Vault on demand.

## Secret name patterns

# [Container Apps secret store](#tab/secret-name-patterns-container-apps)

Container Apps secret names are mounted as dotted filenames under `/run/secrets/functions-keys`. For example, the master key uses `host.master`, and the default host function key uses `host.function.default`.

# [Key Vault](#tab/secret-name-patterns-key-vault)

Key Vault secret names use double hyphens in place of delimiters. For example, the master key uses `host--masterKey--master`, and the default host function key uses `host--functionKey--default`.

# [Blob Storage](#tab/secret-name-patterns-blob)

Blob Storage persists the Functions host secrets document in the storage account configured by `AzureWebJobsStorage`, unless `AzureWebJobsSecretStorageSas` specifies a separate account.

---

## Configure the Container Apps secret store

The Container Apps secret store is the recommended option for managing Functions Access Keys. Secrets are stored in the container app's `configuration.secrets` array, encrypted at rest by the platform. You can store secret values directly or use [Key Vault secret references](manage-secrets.md#reference-secret-from-key-vault) to resolve values from Azure Key Vault on demand using managed identity.

> [!NOTE]
> Key auto-generation isn't supported with this secret store. You must supply key values using the CLI or by configuring secrets directly. When using Key Vault references, the container app resolves the secret value from Azure Key Vault at runtime.

## Step 1: Configure the secret store type

Set the `AzureWebJobsSecretStorageType` environment variable to `containerapps` on your Functions container app. Don't remove `AzureWebJobsStorage`; the Functions host uses it for storage health checks and storage-dependent features even when access keys are stored in Container Apps.

### [Portal](#tab/portal/container-apps-secret-store)

1. Go to your Functions container app in the [Azure portal](https://portal.azure.com).

1. Under *Application*, select **Revisions and replicas**.

1. Select **Create new revision**.

1. In the *Container* tab, select your container, then select **Edit**.

1. Select the **Environment variables** tab.

1. Select **Add** and enter the following information:

    | Name | Value |
    |---|---|
    | `AzureWebJobsSecretStorageType` | `containerapps` |

1. Select **Save**, then select **Create** to deploy the new revision.

### [Azure CLI](#tab/cli/container-apps-secret-store)

```azurecli
az containerapp update \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --set-env-vars "AzureWebJobsSecretStorageType=containerapps"
```

---

## Step 2: Set Functions Access Keys

After configuring the secret store type, set your Functions Access Keys using the CLI.

> [!NOTE]
> Keep at least one replica running for key management commands to work.

```azurecli
# Set a host key
az containerapp function keys set \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-name "myHostKey" \
  --key-value "<YOUR_KEY_VALUE>" \
  --key-type hostKey

# Set a function-specific key
az containerapp function keys set \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --function-name "<FUNCTION_NAME>" \
  --key-name "myFunctionKey" \
  --key-value "<YOUR_KEY_VALUE>" \
  --key-type functionKey
```

## Step 3: Verify keys

List the keys to confirm they're stored correctly:

```azurecli
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-type hostKey
```

## (Optional) Use Key Vault secret references

For enhanced security, configure your Container Apps secrets to resolve values from Azure Key Vault instead of storing them directly. This approach combines the simplicity of the Container Apps secret store with the security of Key Vault.

### Enable managed identity

If your container app doesn't have a managed identity, enable one:

```azurecli
az containerapp identity assign \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --system-assigned
```

### Grant Key Vault access

Grant the **Key Vault Secrets User** role to your container app's managed identity:

```azurecli
PRINCIPAL_ID=$(az containerapp show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --query identity.principalId \
  --output tsv)

KEYVAULT_ID=$(az keyvault show \
  --name "<KEYVAULT_NAME>" \
  --query id \
  --output tsv)

az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee "$PRINCIPAL_ID" \
  --scope "$KEYVAULT_ID"
```

### Add a Key Vault reference secret

Add a secret that references a Key Vault secret URI:

```azurecli
az containerapp secret set \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --secrets "my-secret=keyvaultref:<KEY_VAULT_SECRET_URI>,identityref:system"
```

For more information on Key Vault references, see [Reference secret from Key Vault](manage-secrets.md#reference-secret-from-key-vault).

## Configure Azure Key Vault

Azure Key Vault provides centralized secret management with comprehensive audit logging and access control. With this option, the Functions runtime reads and writes keys directly to Key Vault using managed identity.

> [!NOTE]
> Key auto-generation isn't supported with Key Vault on Container Apps. The Functions host starts successfully without keys in Key Vault. You must trigger key creation manually using the CLI. For more information, see [Key management with Azure Key Vault](functions-manage.md#key-management-with-azure-key-vault).

## Step 1: Create a Key Vault

If you don't already have a Key Vault, create one:

```azurecli
az keyvault create \
  --name "<KEYVAULT_NAME>" \
  --resource-group "<RESOURCE_GROUP>" \
  --location "<LOCATION>"
```

## Step 2: Enable managed identity

Enable a system-assigned managed identity on your Functions container app:

```azurecli
az containerapp identity assign \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --system-assigned
```

For user-assigned identity, see [Managed identities in Container Apps](managed-identity.md).

## Step 3: Grant Key Vault permissions

The managed identity needs permission to read and write secrets in Key Vault. Grant the **Key Vault Secrets Officer** role:

```azurecli
PRINCIPAL_ID=$(az containerapp show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --query identity.principalId \
  --output tsv)

KEYVAULT_ID=$(az keyvault show \
  --name "<KEYVAULT_NAME>" \
  --query id \
  --output tsv)

az role assignment create \
  --role "Key Vault Secrets Officer" \
  --assignee "$PRINCIPAL_ID" \
  --scope "$KEYVAULT_ID"
```

## Step 4: Configure the secret store type

Set the environment variables to use Key Vault as the secret store:

### [Portal](#tab/portal/keyvault)

1. Go to your Functions container app in the [Azure portal](https://portal.azure.com).

1. Under *Application*, select **Revisions and replicas**.

1. Select **Create new revision**.

1. In the *Container* tab, select your container, then select **Edit**.

1. Select the **Environment variables** tab.

1. Add the following environment variables:

    | Name | Value |
    |---|---|
    | `AzureWebJobsSecretStorageType` | `keyvault` |
    | `AzureWebJobsSecretStorageKeyVaultUri` | `https://<KEYVAULT_NAME>.vault.azure.net` |

1. Select **Save**, then select **Create** to deploy the new revision.

### [Azure CLI](#tab/cli/keyvault)

For system-assigned identity:

```azurecli
az containerapp update \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --set-env-vars \
    "AzureWebJobsSecretStorageType=keyvault" \
    "AzureWebJobsSecretStorageKeyVaultUri=https://<KEYVAULT_NAME>.vault.azure.net"
```

For user-assigned identity, also set the client ID:

```azurecli
az containerapp update \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --set-env-vars \
    "AzureWebJobsSecretStorageType=keyvault" \
    "AzureWebJobsSecretStorageKeyVaultUri=https://<KEYVAULT_NAME>.vault.azure.net" \
    "AzureWebJobsSecretStorageKeyVaultClientId=<USER_ASSIGNED_IDENTITY_CLIENT_ID>"
```

---

## Step 5: Trigger key creation

The Functions host on Container Apps doesn't create keys in Key Vault at startup. Keys are created when you first call the management API. Run the following command to trigger key creation:

```azurecli
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-type hostKey
```

> [!NOTE]
> Keep at least one replica running for this command to work. After running the command, verify that keys appear in your Key Vault under **Secrets**. You should see entries like `host--functionKey--default` and `host--masterKey--master`.

## Step 6: Verify keys

List keys to confirm they're stored in Key Vault:

```azurecli
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-type hostKey
```

You can also verify directly in Key Vault:

```azurecli
az keyvault secret list \
  --vault-name "<KEYVAULT_NAME>" \
  --output table
```

## Configure Blob Storage

Azure Storage stores Functions Access Keys in Azure Blob Storage. This is the only secret store option where the Functions runtime can **auto-generate** host keys when they don't exist.

For detailed information about storage-based key management, see [Manage key storage](/azure/azure-functions/function-keys-how-to#manage-key-storage).

## Step 1: Enable managed identity

Enable a system-assigned managed identity on your Functions container app:

```azurecli
az containerapp identity assign \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --system-assigned
```

## Step 2: Grant Storage permissions

The managed identity needs permission to read and write blobs. Grant the **Storage Blob Data Contributor** role:

```azurecli
PRINCIPAL_ID=$(az containerapp show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --query identity.principalId \
  --output tsv)

STORAGE_ID=$(az storage account show \
  --name "<STORAGE_ACCOUNT_NAME>" \
  --resource-group "<RESOURCE_GROUP>" \
  --query id \
  --output tsv)

az role assignment create \
  --role "Storage Blob Data Contributor" \
  --assignee "$PRINCIPAL_ID" \
  --scope "$STORAGE_ID"
```

## Step 3: Configure the secret store type

Set the environment variable to use Azure Storage as the secret store.

By default, the Functions runtime uses the storage account configured in `AzureWebJobsStorage`. To use a separate storage account, set the `AzureWebJobsSecretStorageSas` setting with a SAS URL.

### [Portal](#tab/portal/storage)

1. Go to your Functions container app in the [Azure portal](https://portal.azure.com).

1. Under *Application*, select **Revisions and replicas**.

1. Select **Create new revision**.

1. In the *Container* tab, select your container, then select **Edit**.

1. Select the **Environment variables** tab.

1. Add the following environment variable:

    | Name | Value |
    |---|---|
    | `AzureWebJobsSecretStorageType` | `blob` |

1. Select **Save**, then select **Create** to deploy the new revision.

### [Azure CLI](#tab/cli/storage)

```azurecli
az containerapp update \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --set-env-vars "AzureWebJobsSecretStorageType=blob"
```

---

## Step 4: Verify auto-generated keys

After the container app starts with the storage secret store, the Functions runtime auto-generates host keys. List the keys to verify:

```azurecli
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-type hostKey
```

> [!NOTE]
> Keep at least one replica running for key management commands to work. Auto-generated keys are stored as blobs in the storage account.

---

## Manage Functions Access Keys

After configuring your secret store, use the following commands to manage Functions Access Keys. For more information, see [Manage Azure Functions in Azure Container Apps](functions-manage.md).

> [!NOTE]
> Keep at least one replica running for key management commands to work.

### List keys

```azurecli
# List host keys
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-type hostKey

# List function-specific keys
az containerapp function keys list \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --function-name "<FUNCTION_NAME>" \
  --key-type functionKey
```

### Show a specific key

```azurecli
az containerapp function keys show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-name "<KEY_NAME>" \
  --key-type hostKey
```

### Set a key

```azurecli
az containerapp function keys set \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<FUNCTIONS_APP_NAME>" \
  --key-name "<KEY_NAME>" \
  --key-value "<KEY_VALUE>" \
  --key-type hostKey
```

### Access your function with a host key

After setting keys, call your HTTP-triggered functions using the key:

```bash
# Using query parameter
curl "https://<FUNCTIONS_APP_URL>/api/<FUNCTION_NAME>?code=<HOST_KEY>"

# Using request header
curl "https://<FUNCTIONS_APP_URL>/api/<FUNCTION_NAME>" \
  -H "x-functions-key: <HOST_KEY>"
```

## Troubleshoot Container Apps secret storage

If mounted keys aren't being used, verify that `AzureWebJobsSecretStorageType` is set to `containerapps` (plural). The singular value `containerapp` isn't recognized by the Functions host. When `containerapp` or another unrecognized value is configured and `AzureWebJobsStorage` is available, the host falls back to Blob Storage, so a blob-stored key might work while mounted keys don't.

Also verify that the secret volume is mounted at `/run/secrets/functions-keys` and that key files use the expected dotted names, such as `host.master` and `host.function.default`.

Keep `AzureWebJobsStorage` configured. Removing it can cause the storage health check to report unhealthy and can break storage-dependent Functions features.

## Related content

- [Functions Access Keys in Azure Functions](/azure/azure-functions/function-keys-how-to)
- [Manage Azure Functions in Azure Container Apps](functions-manage.md)
- [Manage secrets in Azure Container Apps](manage-secrets.md)
- [Azure Functions on Azure Container Apps overview](functions-overview.md)
- [Create Azure Functions in Azure Container Apps](functions-usage.md)
- [Managed identities in Container Apps](managed-identity.md)
- [Azure Key Vault developer guide](/azure/key-vault/general/developers-guide)
