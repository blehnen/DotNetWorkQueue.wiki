#### Job Scheduler Queue Creation

By default, the scheduler will create queues using the transport default settings.  However, you may pass in your own queue creation module.  This lets you pick the options that will be used. For instance, here is how you would have the scheduler use a SQL server queue in which transactions are enabled.

This example assumes a scheduler instance named 'scheduler' has already been created.

```csharp
var queueConnection = new QueueConnection("sampleSQL", connectionString);
using (var jobQueueCreation =
	new JobQueueCreationContainer<SqlServerMessageQueueInit>())
{
	using (var createQueue = jobQueueCreation.GetQueueCreation<SqlServerJobQueueCreation>(queueConnection))
	{
    	createQueue.Options.EnableDelayedProcessing = false;
        createQueue.Options.EnableHeartBeat = false;
        createQueue.Options.EnableHoldTransactionUntilMessageCommitted = true;
        createQueue.Options.EnableStatus = true;
        scheduler.AddUpdateJob<SqlServerMessageQueueInit>(createQueue,
        "test job5",
        queueConnection,
        "min(*)",
        (message, workerNotification) => Console.WriteLine(message.MessageId.Id.Value));
    }
}
```

If the queue does not already exist, it will be created with the above options.