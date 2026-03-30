#### LiteDb options

The LiteDb transport provides only one way to obtain the current time

- From Local machine

The queue will obtain the current time from the local machine's clock as needed.

###### Configurable options

These options are set on `LiteDbMessageQueueTransportOptions` before the queue is started.

- **EnableStatusTable** (default: `false`)

Adds a separate status table you can query to check what's in the queue without touching the main queue table directly.

```csharp
createQueue.Options.EnableStatusTable = true;
```

- **EnableRoute** (default: `false`)

Lets you tag messages with a route. Consumers can then filter to only process messages on a specific route.

```csharp
createQueue.Options.EnableRoute = true;
```

- **EnableDelayedProcessing** (default: `false`)

Messages can be scheduled for future processing instead of being available immediately.

```csharp
createQueue.Options.EnableDelayedProcessing = true;
```

- **EnableMessageExpiration** (default: `false`)

Messages that sit unprocessed past a configured time span get removed automatically.

```csharp
createQueue.Options.EnableMessageExpiration = true;
```

- **EnableHistory** (default: `false`)

Keeps processed messages in a history table so you can look up what happened after the fact.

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
