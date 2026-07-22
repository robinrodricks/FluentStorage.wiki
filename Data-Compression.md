Part of the [Data Transformation](https://github.com/robinrodricks/FluentStorage/wiki/Data-Transformation) suite of functions.

## ⚠️ Author's Note ⚠️

I'm not very happy with this being in the library and it may be phase out/removed in future versions. I believe FluentStorage should be focussed on being the best polycloud storage library and it should not go into tangental directions. If compression should be implemented, then it should be an addon package called `FluentStorage.Compression` which will use a strong library like `SharpCompress` to support a ton of formats, plus supporting native 7-zip which is the fastest possible compression/decompression engine to use for large files since it works with native C++ code. The current implementation is wrong, sub-par and is not part of my vision.

## Gzip Compression

To create the sink, call extension method `WithGzipCompression` and optionally pass a *compression level* which defaults to `Optimal`:

```csharp
IStore store = {StorageFactory}
   .FromXXX()
   .WithGzipCompression(CompressionLevel compressionLevel = CompressionLevel.Optimal)
```
