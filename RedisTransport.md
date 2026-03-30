#### Redis Transport

The redis transport uses LUA scripting to enqueue and dequeue records.

It uses [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis) and is tested against modern Redis versions.

It supports the following

- Priority
- Status
- HeartBeat
- Delayed Processing
- Status Table
- Route
- Message Expiration
- Message Delay

###### Configuration

Unlike the SQL server transport, the queues do not need to be created before usage.

* [Redis Options](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisOptions)

###### Usage

[**Producer**]

```csharp
var queueName = "example";
var connectionString = "192.168.0.212";
var queueConnection = new QueueConnection(queueName, connectionString);
using (var queueContainer = new QueueContainer<RedisQueueInit>())
{
	using (var queue = queueContainer.CreateProducer<SimpleMessage>(queueConnection))
	{
		queue.Send(new SimpleMessage{Message = "hello world"});
	}
}
```

[**Consumer**]

```csharp
var queueConnection = new QueueConnection(queueName, connectionString);
using (var queueContainer = new QueueContainer<RedisQueueInit>())
{
	using (var queue = queueContainer.CreateConsumer(queueConnection))
    {
		var notifications = new ConsumerQueueNotifications(
			(n) => Console.WriteLine($"Error: {n.Error}"),
			(n) => Console.WriteLine($"Receive error: {n.Error}"),
			(n) => Console.WriteLine($"Moved to error queue: {n.MessageId}"),
			(n) => Console.WriteLine($"Poison message: {n.MessageId}"),
			(n) => Console.WriteLine($"Rollback: {n.MessageId}"),
			(n) => Console.WriteLine($"Completed: {n.MessageId}"));
		queue.Start<SimpleMessage>(HandleMessages, notifications);
        Console.WriteLine("Processing messages - press any key to stop");
        Console.ReadKey((true));
    }
}

private void HandleMessages(IReceivedMessage<SimpleMessage> m, IWorkerNotification n)
{
	n.Log.Log(DotNetWorkQueue.Logging.LogLevel.Debug, () => $"Processing Message {m.Body.Message}");
}

```