<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/mongo.png" width="128" align="right"></img> In order to use **MongoDB GridFS** storage you need to reference the [FluentStorage.Mongo](https://www.nuget.org/packages/FluentStorage.Mongo/) package first. The provider wraps around the standard MongoDB Driver.

## Connect to MongoDB GridFS

You can use the `MongoGridStorage` factory class to connect to [Alibaba Object Storage Service](https://www.alibabacloud.com/en/product/object-storage-service) servers.

```csharp
IStore store = MongoGridStorage.FromCredentials(
    host,port,username,password,databaseName,bucketName,authDatabase,useSsl);
```

## Perform storage operations

Use our simple [polycloud API](https://github.com/robinrodricks/FluentStorage#polycloud-api) to perform file and object manipulation operations.

## Connect using Connection Strings

Not yet supported. Create a ticket if you need this.

## Native operations

Call the `IStore.GetClient()` method to return the native SDK client and perform any native operations.