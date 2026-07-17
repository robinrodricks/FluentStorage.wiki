<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/alibaba.png" width="128" align="right"></img> In order to use **Alibaba OSS** storage you need to reference the [FluentStorage.Alibaba](https://www.nuget.org/packages/FluentStorage.Alibaba/) package first. The provider wraps around the standard Aliyun SDK.

## Connect to Alibaba OSS

You can use the `AlibabaStorage` factory class to connect to [Alibaba Object Storage Service](https://www.alibabacloud.com/en/product/object-storage-service) servers.

```csharp
IStore store = AlibabaStorage.FromCredentials(
    endpoint,bucketName,accessKeyId,accessKeySecret);
```

## Perform storage operations

Use our simple [polycloud API](https://github.com/robinrodricks/FluentStorage#polycloud-api) to perform file and object manipulation operations.

## Connect using Connection Strings

Not yet supported. Create a ticket if you need this.

## Native operations

Call the `IStore.GetClient()` method to return the native SDK client and perform any native operations.