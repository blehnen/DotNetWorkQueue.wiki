#### Redis Options

The Redis transport has a few options, specific to this transport.

The clear expired messages batch limit controls how many messages will be processed in a single execution of the LUA script.

```csharp
queue.Configuration.Options().ClearExpiredMessagesBatchLimit = 10;
```

The Move delayed message batch limit controls how many delayed records will be processed in a single exceution of the LUA script.

```csharp
queue.Configuration.Options().MoveDelayedMessagesBatchLimit = 10;
```

The Reset heart beat batch limit controls how many dead records will be processed in a single exceution of the LUA script.

```csharp
queue.Configuration.Options().ResetHeartBeatBatchLimit = 10;
```

The Delayed processing monintor time setting controls how often the script that moves delayed records will be run.  Note that higher values add addtional latancy to delayed messages.

```csharp
queue.Configuration.Options().DelayedProcessingMonitorTime = TimeSpan.FromSeconds(1);
```