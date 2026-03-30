#### SQL Server Options

**Time source**

The SQL Server transport obtains the current time directly from SQL Server (`GetUTCDate()`). There is no configuration required for this; the transport always uses the server clock for delayed processing, message expiration, and heartbeat timestamps. This ensures time consistency across multiple application instances connecting to the same SQL Server.

**Feature flags**

Queue feature flags — such as `EnableHistory`, `EnableStatus`, `EnableHeartBeat`, `EnableDelayedProcessing`, and others — are configured at queue creation time and cannot be changed afterwards. See [SqlServerQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerQueueCreationOptions) for the full list.
