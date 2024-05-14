<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/gcp.png" width="128" align="right"></img> In order to use [Google Cloud Storage](https://cloud.google.com/storage/) reference [![NuGet](https://img.shields.io/nuget/v/FluentStorage.GCP.svg)](https://www.nuget.org/packages/FluentStorage.GCP) package first.

You definitely want to use FluentStorage for working with Google Storage, as it solves quite a few issues which are hard to beat with raw SDK:

- Listing of files and folders
- Recursive and non-recursive listing
- Upload and download operations are continuing to be optimised

### Connect to GCP
You can initialise it in one of few ways:

#### Credentials stored in an environment variable

As described [here](https://cloud.google.com/storage/docs/reference/libraries#setting_up_authentication)

```csharp
IBlobStorage storage = StorageFactory.Blobs.GoogleCloudStorageFromEnvironmentVariable(string bucketName);
```

#### Credentials stored in an external file

```csharp
IBlobStorage storage = StorageFactory.Blobs.GoogleCloudStorageFromEnvironmentVariable(string bucketName, string credentialsFilePath);
```

#### Credentials passed in a string

```csharp
IBlobStorage storage = StorageFactory.Blobs.GoogleCloudStorageFromEnvironmentVariable(
   string bucketName,
   string credentialsJsonString,
   bool isBase64EncodedString = false);
```

This method is fairly interesting, as it allows you to pass credential file content as a string. The last parameter says whether the string is base64 encoded or not, which is handy if credentials are stored in some sort of config file.

### Connection Strings

First, don't forget to initialise the module:

```csharp
StorageFactory.Modules.UseGoogleCloudStorage();
```

Then, use the string:

```csharp
IBlobStorage storage = StorageFactory.Blobs.FromConnectionString("google.storage://bucket=...;cred=...");
```

Where **cred** is a *BASE64* encoded credential string.
