<img src="https://raw.githubusercontent.com/robinrodricks/FluentStorage/develop/.github/providers/aws-sqs.png" width="128" align="right"></img> In order to use [AWS Simple Queue Service](https://aws.amazon.com/sqs/) you need to reference
[FluentStorage.AWS](https://www.nuget.org/packages/FluentStorage.AWS/) first. The provider wraps around the standard AWS SDK.

## Connect to AWS SQS

To construct a SQS publisher use the following:

```csharp
IMessagePublisher queuePublisher = AwsSqsStorage.PublisherFromCredentials(
  accessKeyId,
  secretAccessKey,
  serviceUrl,
  queueName,
  regionEndpoint);
```

To construct a SQS consumer use the following:
```csharp
IMessagePublisher topicPublisher = AwsSqsStorage.ReceiverFromCredentials(
  accessKeyId,
  secretAccessKey,
  serviceUrl,
  queueName,
  regionEndpoint);
```

- **accessKeyId** and **secretAccessKey** are credentials to access the queue.
- **serviceUrl** indicates the service URL, for instance `https://sqs.us-east-1.amazonaws.com`
- **queueName** is the name of the queue
- **retionEndpoint** is optional and defaults to `USEast1`
