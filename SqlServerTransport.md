#### SQL Server Transport

The SQL Server transport uses SQL tables to store messages. It supports the following features:

- Delayed messages
- Message expiration
- Message priority
- Routing
- History tracking
- User-defined metadata columns
- Transactional, status-based, or FIFO processing

You must create the queue before you use the SQL Server transport. You can create it manually or with the queue creation classes.

###### Creating queues

* [Queue Creation Options](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerQueueCreationOptions)

```csharp
//Create the queue if it doesn't exist
var queueName = "testing";
var connectionString = "Server=V-SQL;Application Name=SQLProducer;Database=TestR;Trusted_Connection=True;";
var queueConnection = new QueueConnection(queueName, connectionString);
using (var createQueueContainer = new QueueCreationContainer<SqlServerMessageQueueInit>())
{
	using (var createQueue = createQueueContainer.GetQueueCreation<SqlServerMessageQueueCreation>(queueConnection))
	{
		if (!createQueue.QueueExists)
		{
        	//set specific queue options here before calling create
			createQueue.CreateQueue();
		}
	}
}
```

###### Usage

* [SQL Server Options](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerOptions)

[**Producer**]

```csharp
using (var queueContainer = new QueueContainer<SqlServerMessageQueueInit>())
{
	using (var queue = queueContainer.CreateProducer<SimpleMessage>(queueConnection))
    {
		queue.Send(new SimpleMessage {Message = "Hello World"});
    }
}
```

[**Consumer**]

```csharp
using (var queueContainer = new QueueContainer<SqlServerMessageQueueInit>())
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

To enqueue a queue message inside your own business transaction (transactional outbox pattern), see [Outbox Pattern](https://github.com/blehnen/DotNetWorkQueue/wiki/OutboxPattern).

[**Using a Schema other than 'dbo'**]

By default, the transport creates and accesses the queue in the 'dbo' schema. You can specify a different schema on the connection properties. If you do, you must set the same schema each time you access the queue.

```csharp
var queueName = "testing";
var connectionString = "Server=V-SQL;Application Name=SQLProducer;Database=TestR;Trusted_Connection=True;";
var schema = "test1";
var settings = new Dictionary<string, string>();
settings.SetSchema(schema); //use built in ext. method to set schema
var queueConnection = new QueueConnection(queueName, connectionString, settings);
using (var queueContainer = new QueueContainer<SqlServerMessageQueueInit>())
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
```

This example uses a schema named 'test1' instead of 'dbo'.

###### Full samples

See the [SQL Server samples](https://github.com/blehnen/DotNetWorkQueue.Samples/tree/main/Source/Samples/SQLServer) in the DotNetWorkQueue.Samples repository.