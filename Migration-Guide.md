## Migrating from FluentStorage v7 to v8+

### 1. Exclusively async API

All methods should be async by now. The old goal of supporting sync and async makes no sense since all cloud transfer APIs are async and the handful of edge cases like local memory storage and local disk storage do not matter. So we need to drop "Async" in all API names, for example `WriteAsnc -> Write`, and `ListAsync -> List`.

### 2. Remove extension methods

I see no reason why extension methods are needed as a means for users to call functions within the factory classes. I think it would be better to directly access the factory classes to create instances. Also the factory method API names should be shortened. My solution is to allow direct access to the factory classes:

- `StorageFactory.Blobs.AwsS3` -> `S3Factory.AwsS3`
- `StorageFactory.Blobs.CloudflareR2` -> `S3Factory.CloudflareR2`
- `StorageFactory.Blobs.AzureFilesWithSharedKey` -> `AzureFilesFactory.SharedKey`
- `StorageFactory.Blobs.AzureFilesWithTokenCredential` -> `AzureFilesFactory.TokenCredential`

### 3. Improve API names

"Write" and "GetList" are strange and undescriptive. I want API names that are meaningful and give way for higher level APIs.

This will be the new API surface of `IBlobStorage`.

- `GetObject` / `SetObject` to read/write blobs in buckets (with overloads for `byte[]` and `Stream`)
- `ListBuckets` to get a list of buckets
- `DeleteObject` to delete a blob
- `ObjectExists` to check if a blob exists
- `GetObjectInfo` to get blob info like size, modified date, content type, storage class, metadata, etag
- `SetObjectInfo` to change blob metadata
- `OpenRead` to open a read stream to a blob

### 4. New high level APIs

Easy to implement for S3/S3-compatible/Azure Blob/Azure Files:

- `GetClient` will return the internal AWS/Azure client object that can be used for platform specific API calls
- `GetPresignedUrl` should be a new top level API and not just provider specific
- `ListObjects` to get a list of all objects inside a bucket
- `ListDirectory` to get a list of objects inside a bucket's virtual folder (supported by many cloud providers)
- `DeleteObjects` to delete multiple blobs
- `DeleteDirectory` to delete all objects in a bucket's virtual folder
- `CopyObject` to copy object from one filename to another
- `CopyObjects` to copy multiple objects
- `MoveObject` to copy object from one filename to another
- `UploadObject` to upload a file into a bucket
- `DownloadObject` to download a object into the file system
- `UploadDirectory` to transfer an entire folder from disk to the bucket
- `DownloadDirectory` to download an entire virtual folder from bucket to disk

As per suggestion from @gumbarros:

- `ListObjectsEnumerable` to get a list of all objects inside a bucket with `IAsyncEnumerable`
- `ListDirectoryEnumerable` to get a list of all objects inside a virtual directory with `IAsyncEnumerable`

And future planned API:

- `CreateBucket` - create bucket if does not exist
- `DeleteBucket` - delete bucket if it exists
- `BucketExists` - check if bucket exists

### 5. New file system APIs

For FTP/SFTP we will have a new interface called `IFileServer` which will introduce these filesystem APIs, focusing on a unified API between both FTP and SFTP servers.

- `Connect` - connect/[auto connect](https://github.com/robinrodricks/FluentFTP/wiki/Automatic-Connection) to the server
- `Disconect` - disconnect from the server
- `Execute` - arbitrary FTP/SSH command execution
- `GetServer` - get server metadata (see [this](https://github.com/robinrodricks/FluentFTP/wiki/Server-Information))
- `GetCapabilities` - get server capabilities
- `OpenWrite` - open a write stream to a file
- `OpenAppend`  - open a append stream to a file
- `DirectoryExists` 
- `MoveDirectory` 
- `RenameDirectory` 
- `GetFileChecksum` - compute a hash/checksum for a file
- `GetFilePermissions` - get chmod
- `SetFilePermissions` - set chmod

### 6. Improve interface names

Short and descriptive interface names.

- `IBlobStorage` -> `IBucket` because it manages a single bucket's contents
- `IBlob` -> `IObject` as it caters to a single object within a bucket

The reasoning is that "bucket" and "object" are more common terminology across our providers:

| Provider | Top-level container | Stored item | Virtual folder |
|----------|----------------------|-------------|-----------------|
| AWS S3 | Bucket | Object | Prefix |
| Azure Blob Storage | Container | Blob | Virtual Directory |
| GCP | Bucket | Object | Prefix |
| Cloudflare R2 | Bucket | Object | Prefix |
| MinIO | Bucket | Object | Prefix |
| Wasabi | Bucket | Object | Prefix |
| DigitalOcean Spaces | Space | Object | Prefix |

### 7. Concrete stores

All Factory API will now return the concrete Store class rather than a generic IBucket. The advantages are:

- Store class implements multiple interfaces therefore returning a single interface does not suffice
- Store class implements special API outside interfaces which is now easily accessible
- Future interfaces are automatically available
- Full IntelliSense with no casting required

### 8. Improve code organization

- All projects have been organized into folders.
- Exceptions moved into the `FluentStorage.Exceptions` NS
- Enums moved into the `FluentStorage.Enums` NS

### 9. Deleted libraries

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

### Encryption changes

We now accept the IV and Key in the constructors of the `*EncryptionSink` classes.

Since most of the time we will be using Dependency Injection (DI) to instantiate our objects, each time the `SymmetricEncryptionSink`, the IV is set

```
		public AesSymmetricEncryptionSink(string key) {
			_cryptoAlgorithm = Aes.Create();
			_cryptoAlgorithm.Key = Convert.FromBase64String(key);
			_cryptoAlgorithm.GenerateIV();
		}
```

This means that if a blob is stored, then it can only be unencrypted using the same instance of the Sink or with an instance of the Sink with the same IV (secret key)

If you are storing to AWS/Azure storage, then if you try and retrieve the blob at another time, you can't read the blob even though the original key might be the same, the secret generated at the time of encryption is no longer the secret that the sink is trying to use the decrypt.

Storage.Net has got this wrong and has used a pattern like this, which creates a transient class, however we [fixed it](https://github.com/robinrodricks/FluentStorage/pull/36) to accept the IV and Key in the constructors of the sinks.