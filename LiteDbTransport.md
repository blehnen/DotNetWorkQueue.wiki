#### LiteDb Transport

The LiteDb transport uses LiteDb databases to store messages. It supports the following features

- Delayed messages
- Message expiration
- Heartbeat (always enabled)
- Routing
- History tracking
- Status tracking (always enabled)

Priority is not supported by the LiteDb transport.

The LiteDb transport requires that the queue be created before usage. This can be done manually, or via the queue creation classes.

###### Creating queues

* [Queue Creation Options](https://github.com/blehnen/DotNetWorkQueue/wiki/LiteDbQueueCreationOptions)

```csharp
//Create the queue if it doesn't exist
var queueName = "testing";

//only shared connections are supported
var connectionString = @"Filename=c:\temp\queue.db;Connection=shared;";

var queueConnection = new QueueConnection(queueName, connectionString);
using (var createQueueContainer = new QueueCreationContainer<LiteDbMessageQueueInit>())
{
	using (var createQueue = createQueueContainer.GetQueueCreation<LiteDbMessageQueueCreation>(queueConnection))
    {
    	if (!createQueue.QueueExists)
        {
        	createQueue.CreateQueue();
        }
    }
 }
```

###### Usage

* [LiteDb Options](https://github.com/blehnen/DotNetWorkQueue/wiki/LiteDbOptions)

[**Producer**]

```csharp
using (var queueContainer = new QueueContainer<LiteDbMessageQueueInit>())
{
	using (var queue = queueContainer.CreateProducer<SimpleMessage>(queueConnection))
    {
    	queue.Send(new SimpleMessage { Message = "Hello World" });
    }
}
```

[**Consumer**]

```csharp
using (var queueContainer = new QueueContainer<LiteDbMessageQueueInit>())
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

private void HandleMessages(IReceivedMessage<SimpleMessage> message, IWorkerNotification notifications)
{
	notifications.Log.LogDebug($"Processing Message {message.Body.Message}");
}

```

For more consumer patterns, see [ConsumerMethod](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethod) and [ConsumerAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsync).

If history tracking is enabled, see [MessageHistory](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageHistory) for retention and query options.

###### Full samples

See the [LiteDb samples](https://github.com/blehnen/DotNetWorkQueue.Samples/tree/main/Source/Samples/LiteDb) in the DotNetWorkQueue.Samples repository.