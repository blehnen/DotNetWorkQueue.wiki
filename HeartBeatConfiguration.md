#### Heartbeat Configuration

The heart beat configuration controls how often heartbeats are issued, and how long before a record is considered to be outside of the heartbeat window.

The interval controls how often the heartbeat will be updated, inside of the heartbeats time. A value of 2 is usually acceptable here.

```csharp
queue.Configuration.HeartBeat.Interval = 2;
```

Once the heartbeat is outside of this window, the record is considered for re-queuing to another worker
```csharp
queue.Configuration.HeartBeat.Time = TimeSpan.FromSeconds(60);
```

How often the queue will check for records that need to be re-queued, because they are outside of the time window.
```csharp
queue.Configuration.HeartBeat.MonitorTime = TimeSpan.FromSeconds(30);
```

How many threads to use to update heartbeats. If you will de-queue many records at once, and you are using a short heartbeat window, you may need more than 1 thread.
```csharp
queue.Configuration.HeartBeat.ThreadPoolConfiguration.ThreadsMax = 1;
```

The minimum amount of threads to keep alive to use for updating heartbeats
```csharp
queue.Configuration.HeartBeat.ThreadPoolConfiguration.ThreadsMin = 1;
```

Heartbeat threads that have not processed anything in this amount of time will be considered idle. Idle threads are removed until the ThreadsMin count is reached.
```csharp
queue.Configuration.HeartBeat.ThreadPoolConfiguration.ThreadIdleTimeout  = TimeSpan.FromSeconds(30);
```