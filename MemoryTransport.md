#### Memory Transport

The Memory transport stores messages in-process using concurrent collections. No external dependencies needed. Good for testing, prototyping, and single-process scenarios.

It supports the following features:

- Delayed messages
- Job scheduler

Queues don't need to be created before usage; storage is allocated on demand.

###### Limitations

- All data is lost when the application exits
- Producers and consumers must be in the same process
- No heartbeat, message expiration, priority, or status tracking
- No message rollback on failure

###### Usage

The init type is `MemoryMessageQueueInit`, included in the core `DotNetWorkQueue` NuGet package. No separate transport package needed.

[**Producer**]

```csharp
var queueConnection = new QueueConnection(queueName, connectionString);
using (var queueContainer = new QueueContainer<MemoryMessageQueueInit>())
{
    using (var queue = queueContainer.CreateProducer<SimpleMessage>(queueConnection))
    {
        queue.Send(new SimpleMessage { Message = "Hello World" });
    }
}
```

[**Consumer**]

```csharp
var queueConnection = new QueueConnection(queueName, connectionString);
using (var queueContainer = new QueueContainer<MemoryMessageQueueInit>())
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
        Console.ReadKey(true);
    }
}

private void HandleMessages(IReceivedMessage<SimpleMessage> message, IWorkerNotification notifications)
{
    notifications.Log.LogDebug($"Processing Message {message.Body.Message}");
}
```

###### Delayed messages

```csharp
var data = new AdditionalMessageData();
data.SetDelay(TimeSpan.FromMinutes(5));
queue.Send(new SimpleMessage { Message = "Delayed" }, data);
```

###### Dashboard support

The Memory transport can be monitored via the [Dashboard](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) using `MemoryDashboardInit` as the transport init type.
