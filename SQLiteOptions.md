#### SQLite options

The SQLite transport provides only one way to obtain the current time

- From Local machine

The queue will obtain the current time from the local machine's clock as needed.

Queue feature flags (delayed processing, heartbeat, message expiration, priority, status, etc.) are configured at creation time via [SQLiteQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteQueueCreationOptions).

##### EnableWalMode

SQLite has a unique `EnableWalMode` option (default: `true`) that enables WAL (Write-Ahead Logging) journal mode. WAL mode generally provides better concurrent read/write performance by allowing readers and a single writer to operate simultaneously without blocking each other.

This setting only applies to file-based databases. In-memory databases ignore it.

```csharp
//Disable WAL mode (not recommended for most scenarios)
queue.Configuration.TransportConfiguration.Options.EnableWalMode = false;
```
