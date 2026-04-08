#### SQLite Queue Creation Options

When creating a new SQLite queue, there are various features that you can enable and disable. Most of these options will change the schema of the queue. All of these options must be set before creating the queue. The database file can either already exist, or the queue creator will create it at the location specified by the connection string for you.

- Additional columns

You may add additional columns to the queue status table. When sending messages, you can then include data to populate your custom columns. User columns are stored on the status table.

Add a user defined column named 'OrderID'
```csharp
createQueue.Options.AdditionalColumns.Add(new Column("OrderID", ColumnTypes.Integer, true, null));
```

Sending user defined data with a message. Note that this data is not returned with the message when de-queuing
```csharp
var data = new AdditionalMessageData();
data.AdditionalMetaData.Add(new AdditionalMetaData<Int64>("OrderID", 1234));
queue.Send(message, data);
```

- Additional constraints

Add an index on the OrderID column. Note that every column and index you add will degrade performance.

```csharp
createQueue.Options.AdditionalConstraints.Add(new Constraint("OrderID_IX", ContraintType.Index, "OrderID"));
```

- EnableDelayedProcessing

The queue can be configured to support delayed processing. If you won't use this for a particular queue, you can increase performance by setting this to false. Note that the retry behavior uses this. If you disable it, and enable retries they will not be delayed.

If you pass a delay with a message, and this setting is false, the delay will be ignored.

```csharp
createQueue.Options.EnableDelayedProcessing = true;
```

- Enable Heartbeat

The queue can be configured to support heart beats. If a worker dies, other workers will be able to dequeue the message. This option cannot be enabled if transactions are being held.

```csharp
createQueue.Options.EnableHeartBeat = true;
```

- Enable Message Expiration

The queue can be configured to support expiration of messages. If you won't use this for a particular queue, you can increase performance by setting this to false. RPC queues will set this to true when created, even if set to false.

If you pass an expiration with a message, and this setting is false, the expiration will be ignored.

```csharp
createQueue.Options.EnableMessageExpiration = true;
```

- Enable Priority

The queue can be configured to support message priority. This allows you to move messages to the front of the queue. Otherwise, the queue behaves as a loose FIFO queue.

If you pass an priority with a message, and this setting is false, the priority will be ignored.

```csharp
createQueue.Options.EnablePriority = true;
```

- Enable Route

Tag messages with a route string. Consumers can filter to process only messages with a specific route.

```csharp
createQueue.Options.EnableRoute = true;
```

- Enable Status

You can enable a status column on the queue. This is required if heartbeat is enabled. This allows the queue to rollback messages, and recover from crashed workers.

If the status is disabled, the queue acts as a FIFO queue with no message recovery possible. This might be what you want if speed is important, and it doesn't matter if some messages are lost if a worker crashes or power is lost, etc.

```csharp
createQueue.Options.EnableStatus = true;
```

- Enable Status Table

The queue can create and update a separate table that you can query to see the status of queue. This is safer then querying the queue itself, as you may block operations and cause deadlocks.

This table is automatically enabled if user columns are added to the queue. They are stored in this table.

```csharp
createQueue.Options.EnableStatusTable = true;
```

- Queue Type

There are three types of queues

Normal

RPCSend

RPCReceive


When using RPC, you'll need to create two queues. An RpcSend and an RpcReceive. When running the RPC queue, you'll pass it both queues so that it knows where to write requests and listen for responses

- Enable History

When enabled, a message history table is created that tracks message lifecycle events (enqueue, processing, complete, error, etc.). Defaults to false.

```csharp
createQueue.Options.EnableHistory = true;
```

- Enable Hold Transaction Until Message Committed

If true, a transaction will be held open until the message has finished processing. This prevents other workers from seeing the message until processing is confirmed complete. Note that this option cannot be combined with heartbeat.

```csharp
createQueue.Options.EnableHoldTransactionUntilMessageCommitted = true;
```

See [SQLiteOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteOptions) for the complete property reference.

See [MessageHistory](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageHistory) for history retention configuration.

See [UserDequeueColumns](https://github.com/blehnen/DotNetWorkQueue/wiki/UserDequeueColumns) for using additional columns in dequeue queries.
