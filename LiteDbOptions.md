#### LiteDb options

The LiteDb transport provides only one way to obtain the current time

- From Local machine

The queue will obtain the current time from the local machine's clock as needed.

###### Configurable options

These options are set on `LiteDbMessageQueueTransportOptions` before the queue is started.

- **EnableStatusTable** (default: `false`)

Creates and maintains a separate status table that can be queried to observe the current state of enqueued items without touching the main queue table. Safer than querying the queue directly since it avoids potential blocking.

```csharp
createQueue.Options.EnableStatusTable = true;
```

- **EnableRoute** (default: `false`)

Enables message routing. When enabled, messages can be tagged with a route and consumers can be configured to process only messages matching a specific route.

```csharp
createQueue.Options.EnableRoute = true;
```

- **EnableDelayedProcessing** (default: `false`)

Enables delayed message processing. When enabled, messages can be scheduled for processing at a future time.

```csharp
createQueue.Options.EnableDelayedProcessing = true;
```

- **EnableMessageExpiration** (default: `false`)

Enables message expiration. When enabled, messages that have not been processed within a configured time span are automatically removed from the queue.

```csharp
createQueue.Options.EnableMessageExpiration = true;
```

- **EnableHistory** (default: `false`)

Enables history tracking. When enabled, processed messages are retained in a history table so that completed work can be audited or inspected after the fact.

```csharp
createQueue.Options.EnableHistory = true;
```

###### Fixed / non-configurable options

The following options are hardcoded in the LiteDb transport and cannot be changed:

| Option | Fixed value | Notes |
|---|---|---|
| `EnablePriority` | `false` | Priority queuing is not supported by LiteDb transport |
| `EnableStatus` | `true` | Status tracking is always on |
| `EnableHeartBeat` | `true` | Heartbeat is always on; crashed workers will have their messages recovered |
