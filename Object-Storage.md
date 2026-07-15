## Providers

- [AWS S3 Storage](/robinrodricks/FluentStorage/wiki/AWS-S3-Storage)
- [Cloudflare R2 Storage](/robinrodricks/FluentStorage/wiki/Cloudflare-R2-Storage)
- [MinIO Storage](/robinrodricks/FluentStorage/wiki/MinIO-Storage)
- [DigitalOcean Spaces Storage](/robinrodricks/FluentStorage/wiki/DigitalOcean-Spaces-Storage)
- [Wasabi Storage](/robinrodricks/FluentStorage/wiki/Wasabi-Storage)
- [Backblaze B2 Storage](/robinrodricks/FluentStorage/wiki/Backblaze-B2-Storage)
- [Hetzner Storage](/robinrodricks/FluentStorage/wiki/Hetzner-Storage)
- [Vultr Storage](/robinrodricks/FluentStorage/wiki/Vultr-Storage)
- [Google Cloud Storage](/robinrodricks/FluentStorage/wiki/Google-Cloud-Storage)
- [Alibaba OSS Storage](/robinrodricks/FluentStorage/wiki/Alibaba-OSS-Storage)
- [Azure Blob Storage](/robinrodricks/FluentStorage/wiki/Azure-Blob-Storage)
- [Azure File Storage](/robinrodricks/FluentStorage/wiki/Azure-Files-Storage)
- [Azure Data Lake](/robinrodricks/FluentStorage/wiki/Azure-Data-Lake)
- [Azure Key Vault](/robinrodricks/FluentStorage/wiki/Azure-Key-Vault)
- [In-Memory, Local Disk & ZIP](/robinrodricks/FluentStorage/wiki/Standard-Storage)
- [FTP & FTPS Storage](/robinrodricks/FluentStorage/wiki/FTP-Storage)
- [SFTP Storage](/robinrodricks/FluentStorage/wiki/SFTP-Storage)

## API

All of the API methods are defined in the `IStore` interface.

However Azure Blob Storage supports blob leasing, shared access signatures, and implements `IAzureBlobStorage` that extends the functionality further.

## Getting Started

### Connecting using Factory API

All the storage implementations can be created directly using [factory API in the factory classes](https://github.com/robinrodricks/FluentStorage#storage-providers).

### Connecting using connection strings

You can also use connection strings to create blob storage instances. Connection strings are often useful if you want to completely abstract yourself from the underlying implementation. Please read the appropriate implementation details for connection string details.

For instance, to create an instance of Azure Blob Storage provider you could write:

```csharp
IStore storage = StorageFactory.FromConnectionString("azure.blobs://...parameters...");
```

In this example we create an Azure blob storage, then upload and download a text string to a blob.

```csharp
    IStore storage = AzureBlobStorage.FromSharedKey("storage name","storage key");

    // upload it
    await store.SetText("mycontainer/someid", "test content");

    // download it
    string content = await store.GetText("mycontainer/someid");
```