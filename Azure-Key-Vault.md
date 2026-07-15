<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/azure-key-vault.png" width="128" align="right"></img> In order to use Key Vault reference [FluentStorage.Azure.KeyVault](https://www.nuget.org/packages/FluentStorage.Azure.KeyVault) package first.

## Connect to Azure Key Vault

You can use the `AzureKeyVaultStorage` factory class to connect to Azure Key Vault.

```csharp
IStore store = AzureKeyVaultStorage.FromCredentials(vaultUri,tenantId,
	applicationId,applicationSecret, activeDirectoryAuthEndpoint);
```

## Connect using Connection Strings

To create with a connection string, first reference the module:

```csharp
AzureKeyVaultStorage.Use();
```

Then construct using any of these:

```csharp
IStore store = StorageFactory.FromConnectionString("azure.keyvault://vaultUri=...;msi=True;bucket=...;region=...");

IStore store = StorageFactory.FromConnectionString("azure.keyvault://vaultUri=...;tenantId=...;clientId=...;principalSecret=...");
```

## Perform storage operations

Use our simple [polycloud API](https://github.com/robinrodricks/FluentStorage#polycloud-api) to perform file and object manipulation operations.
