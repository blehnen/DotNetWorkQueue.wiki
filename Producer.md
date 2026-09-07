#### Producing messages

The message can be any serializable class.

##### Creating the queue

Creating the queue is pretty straightforward. You'll need to specify the transport you want to use.

```csharp
var queueConnection = new QueueConnection(queueName, connectionString);
using (var queueContainer = new QueueContainer<InitModule>())
{
	using (var queue = queueContainer.CreateProducer<YourMessageClass>(queueConnection))
	{
		...
	}
}
```

If you dispose of the container, all queues created from the container will be disposed as well. If you will be sending many messages over time, you should hang on to the container/queues instead of constantly creating them.

The send commands are thread safe.

Messages can be sent in a few different ways.

###### A single message with no additional message metadata

```csharp
var result = queue.Send(new SimpleMessage {Message = "Hello World"});
```

###### A single message with additional metadata, such as a message delay

```csharp
var data = new AdditionalMessageData();
data.SetDelay(TimeSpan.FromMinutes(1));
var result = queue.Send(new SimpleMessage {Message = "Hello World"}, data);
```

###### A collection of messages, with or without additional metadata

```csharp
var result = queue.Send(messageList);
```

**The batch is all-or-nothing on most transports.** SQL Server, SQLite, PostgreSQL and LiteDb send the whole batch in one connection and one transaction: any failure rolls back every message in the batch, and each returned `IQueueOutputMessage` reports the failure. If you need one bad message to fail on its own while the rest commit, call `Send(message)` in a loop instead.

The two exceptions:

- **Memory** sends the batch as an ordered loop rather than as a single unit
- **Redis** sends it as one Lua script, which Redis executes atomically

Results come back **in the order you supplied the messages**, on every transport, so you can match a generated id back to the message it belongs to by position.

**Scheduled jobs are not supported on the batch path** and are rejected with a `NotSupportedException`. Send those one at a time — the "is this job already queued?" check is a check-then-act that the batch path deliberately does not take a lock for.

SQL Server, SQLite and PostgreSQL expose a `BatchSize` transport option, an optional ceiling on the chunk size. It is clamped down to a safe maximum derived from the transport's own limits, and `0` means "use that maximum". You do not normally need to set it.

> A large batch holds a single write transaction until it commits. On SQLite that matters more than elsewhere: readers continue during the transaction under the default WAL journal mode, but SQLite still serializes writers, so another writer can wait behind a large batch.

For sending a batch inside a transaction **you** own, see [Outbox Pattern](https://github.com/blehnen/DotNetWorkQueue/wiki/OutboxPattern) — that path reports failures differently, by throwing so you can roll back.

###### All of the above commands have async methods as well

```csharp
var result = await queue.SendAsync(new SimpleMessage {Message = "Hello World"});
```

All methods return the result of the operation. This includes the following:

- A boolean indicating if an error occurred
- An exception containing the error, if an error occurred.
- Information about the sent message, assuming no errors
	-The message ID
    -The correlation ID

Methods that take in a collection of messages return a collection of results. The collection contains a boolean named 'HasErrors' that will indicate if any result failed.