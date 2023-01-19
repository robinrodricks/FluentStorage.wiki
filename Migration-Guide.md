## Migrating from Storage.NET

### Packaging changes

Change your **NuGet packages** and your **imports** using this mapping:

| Old name                                          | New name               |
| ------------------------------------------------- | --------------------------------- |
| Storage.Net                                       | [FluentStorage](https://www.nuget.org/packages/FluentStorage)       |
| Storage.Net.Amazon.Aws                            | [FluentStorage](FluentStorage.AWS)                 |
| Storage.Net.Gcp.CloudStorage                      | [FluentStorage](FluentStorage.GCP)                 |
| Storage.Net.Databricks                            | [FluentStorage](FluentStorage.Databricks)          |
| Storage.Net.Ftp                                   | [FluentStorage](FluentStorage.FTP)                 |
| Storage.Net.Microsoft.Azure.Storage.Blobs         | [FluentStorage](FluentStorage.Azure.Blobs)         |
| Storage.Net.Microsoft.Azure.Storage.Files         | [FluentStorage](FluentStorage.Azure.Files)         |
| Storage.Net.Microsoft.Azure.EventHub              | [FluentStorage](FluentStorage.Azure.EventHub)      |
| Storage.Net.Microsoft.Azure.ServiceBus            | [FluentStorage](FluentStorage.Azure.ServiceBus)    |
| Storage.Net.Microsoft.Azure.KeyVault              | [FluentStorage](FluentStorage.Azure.KeyVault)      |
| Storage.Net.Microsoft.Azure.ServiceFabric         | [FluentStorage](FluentStorage.Azure.ServiceFabric) |
| Storage.Net.Microsoft.Azure.Queues                | [FluentStorage](FluentStorage.Azure.Queues)        |
| Storage.Net.Microsoft.Azure.DataLake.Storage.Gen1 | [FluentStorage](FluentStorage.Azure.DataLake)      |

### API changes

No other breaking changes to the API have been made at present.