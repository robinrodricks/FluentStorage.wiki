## Migrating from FluentStorage v7 to v8+

### Major API behavioral changes

1. All methods are `async`. The old goal of supporting sync and async makes no sense since all cloud transfer APIs are async and the handful of edge cases like local memory storage and local disk storage do not matter.
2. `CreateDirectory` will no longer create a "dummy file" in a cloud storage bucket
3. `ExistsAsync` is renamed to `ObjectExists` and will consistently return true/false if the file or folder exists on the bucket/FTP/SFTP server.
4. `DeleteAsync` is renamed to `DeleteObject` and will consistently delete a single file or folder from the bucket/FTP/SFTP server.
5. `DeleteObjects` will consistently delete multiple files or folders from the bucket/FTP/SFTP server.
6. Extension methods are no longer required as a means for users to call functions within the factory classes. Henceforth, users can directly access to the factory classes: `StorageFactory.Blobs.AwsS3` -> `AwsS3Storage.FromCredentials`

### Major new API

#### One factory class per provider

- `AwsS3Storage`
- `AwsSqsStorage`
- `BackblazeB2Storage`
- `CloudflareR2Storage`
- `DigitalOceanSpacesStorage`
- `HetznerStorage`
- `MinlOStorage`
- `VultrStorage`
- `WasabiStorage`
- `AzureBlobStore`
- `AzureDataLakeStore`
- `AzureFilesStore`
- `AzureKeyVaultStorage`
- `AzureQueueStorage`
- `AzureServiceBus`
- `GoogleCloudStorage`
- `FtpStorage`
- `SftpStorage`

#### New FTP/SFTP API

* `GetServer`
* `GetCapabilities`
* `CreateDirectory`
* `DirectoryExists`
* `MoveDirectory`
* `GetFilePermissions`
* `SetFilePermissions`

### Type changes

Collections returned by APIs will always be `List` instead of `IReadOnlyCollection`. 

### Renamed API

The entire FluentStorage API surface was redesigned from scratch to keep it meaningful, simple and consistent.

### Improved code organization

- All projects have been organized into folders.
- Exceptions moved into the `FluentStorage.Exceptions` NS
- Enums moved into the `FluentStorage.Enums` NS

### Deleted libraries

The following libraries have been deprecated and deleted from our codebase, reducing the maintenance effort and helping us focus on the important parts of our offering.

|     | Package | Reason |
|-----|---------|--------|
| <img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/databricks.png" width="32"></img>| **[FluentStorage.Databricks](https://www.nuget.org/packages/FluentStorage.Databricks)**  | We will no longer maintain this package because DBFS is not a mainstream storage backend for a storage abstraction library. |
| <img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/azure-event-hub.png" width="32"></img>| **[FluentStorage.Azure.EventHub](https://www.nuget.org/packages/FluentStorage.Azure.EventHub)** | Due to low community usage, we will no longer maintain this library. |
| <img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/azure-data-lake.png" width="32"></img>| **[FluentStorage.Azure.DataLake](https://www.nuget.org/packages/FluentStorage.Azure.DataLake)** | We are no longer maintaining this package as it only caters to DataLake Gen 1, which has been superseded by DataLake Gen2. Gen1 is considered a legacy service and is no longer the direction Microsoft recommends for new development. |
| <img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/azure-service-fabric.png" width="32"></img>| **[FluentStorage.Azure.ServiceFabric](https://www.nuget.org/packages/FluentStorage.Azure.ServiceFabric)** | We will no longer maintain this package because ServiceFabric is not a first-class object storage or messaging service, which is outside our current scope, and it also has extremely low community usage. |

## Migrating from Storage.NET

### Packaging changes

Change your **NuGet packages** and your **imports** using this mapping:

| Old name                                          | New name               |
| ------------------------------------------------- | --------------------------------- |
| Storage.Net                                       | [FluentStorage](https://www.nuget.org/packages/FluentStorage)       |
| Storage.Net.Amazon.Aws                            | [FluentStorage.AWS](https://www.nuget.org/packages/FluentStorage.AWS)                 |
| Storage.Net.Gcp.CloudStorage                      | [FluentStorage.GCP](https://www.nuget.org/packages/FluentStorage.GCP)                 |
| Storage.Net.Databricks                            | No longer supported          |
| Storage.Net.Ftp                                   | [FluentStorage.FTP](https://www.nuget.org/packages/FluentStorage.FTP)                 |
| Storage.Net.Microsoft.Azure.Storage.Blobs         | [FluentStorage.Azure.Blobs](https://www.nuget.org/packages/FluentStorage.Azure.Blobs)         |
| Storage.Net.Microsoft.Azure.Storage.Files         | [FluentStorage.Azure.Files](https://www.nuget.org/packages/FluentStorage.Azure.Files)         |
| Storage.Net.Microsoft.Azure.EventHub              | No longer supported      |
| Storage.Net.Microsoft.Azure.ServiceBus            | [FluentStorage.Azure.ServiceBus](https://www.nuget.org/packages/FluentStorage.Azure.ServiceBus)    |
| Storage.Net.Microsoft.Azure.KeyVault              | [FluentStorage.Azure.KeyVault](https://www.nuget.org/packages/FluentStorage.Azure.KeyVault)      |
| Storage.Net.Microsoft.Azure.ServiceFabric         | No longer supported |
| Storage.Net.Microsoft.Azure.Queues                | [FluentStorage.Azure.Queues](https://www.nuget.org/packages/FluentStorage.Azure.Queues)        |
| Storage.Net.Microsoft.Azure.DataLake.Storage.Gen1 | No longer supported      |