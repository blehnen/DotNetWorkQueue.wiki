#### Transports

Transports store the messages sent by producers. Consumers dequeue messages from the transport.

| Transport | NuGet Package | Init Class |
|-----------|--------------|------------|
| [SQL Server](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerTransport) | `DotNetWorkQueue.Transport.SqlServer` | `SqlServerMessageQueueInit` |
| [Redis](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisTransport) | `DotNetWorkQueue.Transport.Redis` | `RedisQueueInit` |
| [PostgreSQL](https://github.com/blehnen/DotNetWorkQueue/wiki/PostGreTransport) | `DotNetWorkQueue.Transport.PostgreSQL` | `PostgreSqlMessageQueueInit` |
| [SQLite](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteTransport) | `DotNetWorkQueue.Transport.SQLite` | `SqLiteMessageQueueInit` |
| [LiteDb](https://github.com/blehnen/DotNetWorkQueue/wiki/LiteDbTransport) | `DotNetWorkQueue.Transport.LiteDb` | `LiteDbMessageQueueInit` |
| [Memory](https://github.com/blehnen/DotNetWorkQueue/wiki/MemoryTransport) | `DotNetWorkQueue` (built-in) | `MemoryMessageQueueInit` |

All transports target .NET 10.0 and .NET 8.0.
