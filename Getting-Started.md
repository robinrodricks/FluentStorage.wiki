## Nugets

To get started, add the main [FluentStorage](www.nuget.org/packages/FluentStorage) Nuget package into your .NET application.

Then add the [packages you need](https://github.com/robinrodricks/FluentStorage#packages) as per the cloud storage providers you want to use.

## Connect to blob storage

To construct storage classes, you need to use the [factory methods as per the provider](https://github.com/robinrodricks/FluentStorage#storage-providers).

In addition, you can use these in-built providers:

| Package                                                                 | Factory method                                                   | Purpose                                                                                               |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [Package](https://nuget.org/packages/FluentStorage)                     | `StorageFactory.FromConnectionString`                      | Creates a blob storage instance from a connection string                                              |
| [Package](https://nuget.org/packages/FluentStorage)                     | `StorageFactory.Disk`                            | Creates a storage for a specific disk directory                                                       |
| [Package](https://nuget.org/packages/FluentStorage)                     | `StorageFactory.InMemory`                                  | Creates a storage which stores everyting in memory                                                    |

## Connect to message queues

To construct storage classes, you need to use the [factory methods as per the provider](https://github.com/robinrodricks/FluentStorage#storage-providers).

In addition, you can use these in-built providers:

| Package                                                              | Factory method                                          | Purpose                                                                        |
| -------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [Package](https://nuget.org/packages/FluentStorage)                  | `QueueFactory.FromConnectionString` | Creates a message publisher from connection string                             |
| [Package](https://nuget.org/packages/FluentStorage)                  | `QueueFactory.InMemory`                      | Creates a message publisher which holds messages in memory                     |
| [Package](https://nuget.org/packages/FluentStorage)                  | `QueueFactory.Disk`                          | Creates a message publisher that uses local disk directory as a backing store. |
