#### Consuming Method Expressions (Async)

You may consume messages in a couple of different ways. Either via dedicated worker threads [ConsumerMethod](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethod), or via a pool of shared threads between multiple queues.

##### Creating the queue

You'll need the following

- A task scheduler instance
- The transport your connecting to, determined by the transport init module you specify when creating the container.
- The connection string to the transport
- The name of the queue

```csharp
var queueConnection = new QueueConnection(queueName, connectionString);
using (var schedulerContainer = new SchedulerContainer())
{
	using (var scheduler = schedulerContainer.CreateTaskScheduler())
        {
        	var factory = schedulerContainer.CreateTaskFactory(scheduler);
            factory.Scheduler.Configuration.MaximumThreads = 8;
            factory.Scheduler.Configuration.MinimumThreads = 0;
            factory.Scheduler.Start();
            using (var queueContainer = new QueueContainer<QueueInit>())
            {
            	using (
                var queue = queueContainer.CreateConsumerMethodQueueScheduler(queueConnection, factory)
                 )
                {
                	var notifications = new ConsumerQueueNotifications(
                        (n) => Console.WriteLine($"Error: {n.Error}"),
                        (n) => Console.WriteLine($"Receive error: {n.Error}"),
                        (n) => Console.WriteLine($"Moved to error queue: {n.MessageId}"),
                        (n) => Console.WriteLine($"Poison message: {n.MessageId}"),
                        (n) => Console.WriteLine($"Rollback: {n.MessageId}"),
                        (n) => Console.WriteLine($"Completed: {n.MessageId}"));
                	queue.Start(notifications);
                    Console.WriteLine("Processing messages - press any key to stop");
                    Console.ReadKey((true));
               }
 		}
	}
}
```

You may use a default scheduler and factory by not passing one to the creation logic. However, this means you will be unable to change their configuration. It also means you won't be able to re-use the scheduler with multiple queues.

When your method expression finishes with no errors, the expression will be acked and considered finished. However, you may wish to check for a condition in your logic

- The queue shutting down. A cancel token is provided for this.
	- If the transport supports rollback, you may throw an operation canceled exception to requeue the message

For example, here is how you can check to see if cancellation is requested, and also force a requeue. Note that we are verifying that the transport supports rollbacks first.

You will have to pass the IWorkerNotifications instance to your method expression in order to check these flags.

i.e.

```csharp
var result = queue.Send((m, w) => Console.WriteLine(w.TransportSupportsRollback));
```


```csharp
if (w.TransportSupportsRollback && w.MessageCancellation.Token.IsCancellationRequested)
{
	logger.LogDebug("Cancel has been requested - aborting");
	w.MessageCancellation.Token.ThrowIfCancellationRequested();
}
```

You could register a delegate with the Cancel token instead, so that you don't have to constantly check the token throughout your code.

##### Stopping the queue

To stop the queue, call dispose on it.

```csharp
queue.Dispose();
```

Calling dispose on the queue container will dispose all queues created by that container as well. If you created a task scheduler, you should dispose of it after all queues have been disposed.

```csharp
scheduler.Dispose();
```

Dispose is blocking operation. Depending on your configuration settings and how quickly your message consuming code responds to cancels, it may take a while to return.

> For a complete working example, see [SQLServerConsumerLinq](https://github.com/blehnen/DotNetWorkQueue.Samples) in the samples repository.
