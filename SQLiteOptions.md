#### SQLite Options

**NuGet package:** `DotNetWorkQueue.Transport.SQLite`

**Options class:** `SqLiteMessageQueueTransportOptions`

**Namespace:** `DotNetWorkQueue.Transport.SQLite.Basic`

##### Time source

The SQLite transport uses the local machine's clock for all time-dependent operations (delayed processing, expiration, heartbeat). If consumers run on multiple machines, you should synchronize their clocks.

##### EnableWalMode

SQLite has an `EnableWalMode` option (default: `true`) that turns on WAL (Write-Ahead Logging) journal mode. In WAL mode, readers do not block the writer, and the writer does not block readers. This improves throughput.

This setting only applies to file-based databases. In-memory databases ignore it.

```csharp
createQueue.Options.EnableWalMode = false;
```

##### Queue creation options

You set all of the feature flags below through the creation class when you create the queue. You cannot change them after the queue exists. See [SQLiteQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteQueueCreationOptions) for usage examples.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | `false` | Adds a priority column |
| `EnableStatus` | `bool` | `true` | Required when `EnableHeartBeat` is `true` |
| `EnableHeartBeat` | `bool` | `true` | Enables dead message recovery |
| `EnableDelayedProcessing` | `bool` | `false` | Required for retry delays |
| `EnableStatusTable` | `bool` | `false` | Auto-set to `true` if `AdditionalColumns` are present |
| `EnableRoute` | `bool` | `false` | Tag messages with a route string |
| `EnableMessageExpiration` | `bool` | `false` | RPC queues force this to `true` |
| `EnableWalMode` | `bool` | `true` | SQLite-specific. Ignored for in-memory databases |
| `EnableHoldTransactionUntilMessageCommitted` | `bool` | always `false` | Present in the interface but permanently disabled. SQLite does not support this feature. The setter is a no-op. |
| `EnableHistory` | `bool` | `false` | Creates a history table for message lifecycle tracking |
| `QueueType` | `QueueTypes` | `Normal` | `Normal`, `RpcSend`, or `RpcReceive` |
| `AdditionalColumns` | `ColumnList` | empty | Custom columns on the status or metadata table |
| `AdditionalConstraints` | `ConstraintList` | empty | Custom indexes on user columns |
| `AdditionalColumnsOnMetaData` | `bool` | `false` | If `true`, user columns go on the metadata table |

When `EnableHistory` is `true`, the `HistoryOptions` property (type `HistoryTransportOptions`) controls retention:

| Property | Type | Default |
|----------|------|---------|
| `RetentionDays` | `int` | `30` |
| `MaxExceptionLength` | `int` | `4000` |
| `StoreBody` | `bool` | `false` |
| `TrackEnqueue` | `bool` | `true` |
| `TrackProcessing` | `bool` | `true` |
| `TrackComplete` | `bool` | `true` |
| `TrackError` | `bool` | `true` |
| `TrackDelete` | `bool` | `true` |
| `TrackExpire` | `bool` | `true` |
| `MonitorTime` | `TimeSpan` | `1 day` |

See [MessageHistory](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageHistory) for details on history tracking behavior.

See [SQLiteInMemoryDB](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteInMemoryDB) for in-memory database usage.
