#### SQL Server Options

**Time source**

The SQL Server transport gets its time from `GetUTCDate()` on the server. No configuration needed. The server clock is always used for delayed processing, expiration, and heartbeat timestamps, so multiple app instances stay in sync.

**Feature flags**

Queue feature flags (`EnableHistory`, `EnableStatus`, `EnableHeartBeat`, `EnableDelayedProcessing`, etc.) are set at queue creation time and can't be changed after. See [SqlServerQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerQueueCreationOptions) for the full list.
