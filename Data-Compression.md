Part of the [Data Transformation](https://github.com/robinrodricks/FluentStorage/wiki/Data-Transformation) suite of functions.

## Gzip Compression

To create the sink, call extension method `WithGzipCompression` and optionally pass a *compression level* which defaults to `Optimal`:

```csharp
IStore store = {StorageFactory}
   .FromXXX()
   .WithGzipCompression(CompressionLevel compressionLevel = CompressionLevel.Optimal)
```
