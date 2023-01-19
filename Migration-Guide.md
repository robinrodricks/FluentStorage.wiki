## Migrating from Storage.NET

### Packaging changes

Change your **NuGet packages** and your **imports** using this mapping:

| Old name                                          | New name               |
| ------------------------------------------------- | --------------------------------- |
| Storage.Net                                       | FluentStorage                     |
| Storage.Net.Amazon.Aws                            | FluentStorage.AWS                 |
| Storage.Net.Gcp.CloudStorage                      | FluentStorage.GCP                 |
| Storage.Net.Databricks                            | FluentStorage.Databricks          |
| Storage.Net.Ftp                                   | FluentStorage.FTP                 |
| Storage.Net.Microsoft.Azure.Storage.Blobs         | FluentStorage.Azure.Blobs         |
| Storage.Net.Microsoft.Azure.Storage.Files         | FluentStorage.Azure.Files         |
| Storage.Net.Microsoft.Azure.EventHub              | FluentStorage.Azure.EventHub      |
| Storage.Net.Microsoft.Azure.ServiceBus            | FluentStorage.Azure.ServiceBus    |
| Storage.Net.Microsoft.Azure.KeyVault              | FluentStorage.Azure.KeyVault      |
| Storage.Net.Microsoft.Azure.ServiceFabric         | FluentStorage.Azure.ServiceFabric |
| Storage.Net.Microsoft.Azure.Queues                | FluentStorage.Azure.Queues        |
| Storage.Net.Microsoft.Azure.DataLake.Storage.Gen1 | FluentStorage.Azure.DataLake      |

### API changes

No other breaking changes to the API have been made at present.