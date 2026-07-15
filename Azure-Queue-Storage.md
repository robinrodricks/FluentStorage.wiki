<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/azure-queue-storage.png" width="128" align="right"></img> In order to use Azure Queue Storage reference [FluentStorage.Azure.Queues](https://www.nuget.org/packages/FluentStorage.Azure.Queues) package first.

## Connect to Azure Queue

You can use the `AzureQueueStorage` factory class to connect to Azure Queue Storage.

```csharp
IQueue publisher = AzureQueueStorage.FromCredentials();
```

## Connect using Connection Strings

To create with a connection string, first reference the module:

```csharp
AzureQueueStorage.Use();
```

Then construct using the following format:

```csharp
IQueue publisher = QueueFactory.FromConnectionString("azure.queue://account=...;key=...;queue=...");
```
