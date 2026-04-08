# Phase 3 Transport Research

**Source version:** 0.9.30
**Targets:** net8.0, net10.0
**Research date:** 2026-04-08

---

## NuGet Package Names

All package IDs are derived from the project file name (no explicit `<PackageId>` element in any csproj). The assembly name only differs for LiteDb.

| Transport | NuGet Package ID | Assembly Name |
|-----------|-----------------|---------------|
| SQL Server | `DotNetWorkQueue.Transport.SqlServer` | DotNetWorkQueue.Transport.SqlServer |
| Redis | `DotNetWorkQueue.Transport.Redis` | DotNetWorkQueue.Transport.Redis |
| PostgreSQL | `DotNetWorkQueue.Transport.PostgreSQL` | DotNetWorkQueue.Transport.PostgreSQL |
| SQLite | `DotNetWorkQueue.Transport.SQLite` | DotNetWorkQueue.Transport.SQLite |
| LiteDb | `DotNetWorkQueue.Transport.LiteDb` | DotNetWorkQueue.Transport.LiteDb |
| Memory | `DotNetWorkQueue.Transport.Memory` | DotNetWorkQueue.Transport.Memory |

Note: The samples csproj files confirm these package IDs exactly. The samples reference version 0.9.14 (samples repo slightly behind the source repo at 0.9.30).

---

## Connection String Formats

Confirmed from samples source code:

| Transport | Connection String Format |
|-----------|------------------------|
| SQL Server | Standard ADO.NET SQL Server connection string (e.g., `Server=localhost;Database=...;...`) |
| Redis | StackExchange.Redis connection string (e.g., `localhost`) |
| PostgreSQL | Npgsql connection string (e.g., `Server=localhost;Database=...;...`) |
| SQLite | `Data Source={path};Version=3;` |
| LiteDb | `Filename={path};Connection=shared;` |
| Memory | Any string (queue name used as identifier; no real connection) |

Source evidence:
- SQLite: `$"Data Source={fileLocation}...;Version=3;"` (SQLiteSchedulerConsumer/Program.cs line 29-30, SQLiteProducerLinq/Program.cs line 34-35)
- LiteDb: `$"Filename={fileLocation}...;Connection=shared;"` (LiteDbSchedulerConsumer/Program.cs line 29, LiteDbProducerLinq/Program.cs line 34)
- Integration tests confirm: `$"Data Source={_dbFilePath};Version=3;"` (SqliteTests.cs line 19), `$"Filename={_dbFilePath};Connection=shared;"` (LiteDbTests.cs line 19)

The `Version=3` in the SQLite connection string is the SQLite library protocol version indicator required by System.Data.SQLite.Core, not a runtime version selector.

---

## Shared `HistoryTransportOptions` Class

File: `/mnt/f/git/DotNetWorkQueue/Source/DotNetWorkQueue/Configuration/HistoryTransportOptions.cs`
Namespace: `DotNetWorkQueue.Configuration`

All transports that support `EnableHistory` expose a `HistoryOptions` property of this type.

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
| `MonitorTime` | `TimeSpan` | `TimeSpan.FromDays(1)` |

---

## SQL Server Transport

### Options Class
**File:** `Source/DotNetWorkQueue.Transport.SqlServer/Basic/SQLServerMessageQueueTransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.SqlServer.Basic`
**Class:** `SqlServerMessageQueueTransportOptions`
**Implements:** `ITransportOptions`, `IReadonly`, `ISetReadonly`, `IBaseTransportOptions`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | `false` | |
| `EnableStatus` | `bool` | `true` | Must be `false` when `EnableHoldTransactionUntilMessageCommitted = true` |
| `EnableHeartBeat` | `bool` | `true` | Must be `false` when `EnableHoldTransactionUntilMessageCommitted = true` |
| `EnableDelayedProcessing` | `bool` | `false` | |
| `EnableStatusTable` | `bool` | `false` | Auto-set to `true` if `AdditionalColumns.Count > 0` |
| `EnableRoute` | `bool` | `false` | |
| `EnableMessageExpiration` | `bool` | `false` | |
| `EnableHoldTransactionUntilMessageCommitted` | `bool` | `false` | Correct spelling with double-t. Validation enforces `EnableHeartBeat=false` and `EnableStatus=false` when enabled |
| `EnableHistory` | `bool` | `false` | |
| `HistoryOptions` | `HistoryTransportOptions` | new instance | Only relevant when `EnableHistory = true` |
| `QueueType` | `QueueTypes` | `QueueTypes.Normal` | Enum |
| `AdditionalColumns` | `ColumnList` | empty | Schema-level extension columns |
| `AdditionalConstraints` | `ConstraintList` | empty | Schema-level extension constraints/indexes |
| `AdditionalColumnsOnMetaData` | `bool` | `false` | If true, additional columns go on metadata table; if false, on status table |

**Spelling confirmation:** The property is `EnableHoldTransactionUntilMessageCommitted` (double `t` in `Committed`). The wiki page `SqlServerQueueCreationOptions.md` currently has the typo `EnableHoldTransactionUntilMessageCommited` (single `t`).

### Queue Creation Class
**File:** `Source/DotNetWorkQueue.Transport.SqlServer/Basic/SQLServerMessageQueueCreation.cs`
**Class:** `SqlServerMessageQueueCreation`

The creation class exposes `Options` (of type `SqlServerMessageQueueTransportOptions`) and `BaseTransportOptions`. There is no separate "creation options" class — all configuration goes through `SqlServerMessageQueueTransportOptions`. The queue creator uses `Options.ValidConfiguration()` before creating tables.

Public members relevant to wiki:
- `Options` — the `SqlServerMessageQueueTransportOptions` instance
- `QueueExists` — bool
- `CreateQueue()` — `QueueCreationResult`
- `RemoveQueue()` — `QueueRemoveResult`
- `CreationScript` — `QueueScript` (the DDL script)

### Samples
Located at: `/mnt/f/git/DotNetWorkQueue.Samples/Source/Samples/SQLServer/`
- `SQLServerConsumer`
- `SQLServerConsumerAsync`
- `SQLServerConsumerLinq`
- `SQLServerProducer`
- `SQLServerProducerLinq`
- `SQLServerScheduler`
- `SQLServerSchedulerConsumer`

---

## Redis Transport

### Options Class
**File:** `Source/DotNetWorkQueue.Transport.Redis/Basic/RedisQueueTransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.Redis.Basic`
**Class:** `RedisQueueTransportOptions`
**Implements:** `IReadonly`, `ISetReadonly`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `SntpTimeConfiguration` | `SntpTimeConfiguration` | injected | Nested config for SNTP time source |
| `DelayedProcessingConfiguration` | `DelayedProcessingConfiguration` | injected | Nested config for delayed processing |
| `TimeServer` | `TimeLocations` (enum) | `LocalMachine` (0) | `LocalMachine`, `RedisServer`, `SntpServer`, `Custom` |
| `MessageIdLocation` | `MessageIdLocations` (enum) | `RedisIncr` (0) | `RedisIncr`, `Uuid`, `Custom` |
| `ClearExpiredMessagesBatchLimit` | `int` | `50` | |
| `ClearErrorMessagesBatchLimit` | `int` | `50` | Undocumented in current wiki |
| `MoveDelayedMessagesBatchLimit` | `int` | `50` | |
| `ResetHeartBeatBatchLimit` | `int` | `50` | |

### DelayedProcessingConfiguration (nested class, same file)
**Class:** `DelayedProcessingConfiguration`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `MonitorTime` | `TimeSpan` | `TimeSpan.FromSeconds(1)` | How often to check for delayed messages |

**Critical path fix for wiki:** The current `RedisOptions.md` refers to `DelayedProcessingMonitorTime` as a direct property. This is incorrect. The correct path is:
```
options.DelayedProcessingConfiguration.MonitorTime
```

### SntpTimeConfiguration (nested config)
**File:** `Source/DotNetWorkQueue.Transport.Redis/Basic/Time/SntpTimeConfiguration.cs`
Extends `DotNetWorkQueue.Configuration.SntpTimeConfiguration` (which has `Server = "pool.ntp.org"`).

| Property | Type | Default | Source |
|----------|------|---------|--------|
| `Server` | `string` | `"pool.ntp.org"` | base class |
| `Port` | `int` | `123` | Redis-specific override |
| `TimeOut` | `TimeSpan` | `TimeSpan.FromSeconds(8)` | Redis-specific override |

### Base Transport Options Class (for queue creation)
**File:** `Source/DotNetWorkQueue.Transport.Redis/Basic/RedisBaseTransportOptions.cs`
**Class:** `RedisBaseTransportOptions`
**Implements:** `IBaseTransportOptions`

Redis features are all always-on (no schema to create):

| Property | Value | Notes |
|----------|-------|-------|
| `EnablePriority` | `true` (fixed) | |
| `EnableStatus` | `true` (fixed) | |
| `EnableHeartBeat` | `true` (fixed) | |
| `EnableDelayedProcessing` | `true` (fixed) | |
| `EnableStatusTable` | `true` (fixed) | |
| `EnableRoute` | `true` (fixed) | |
| `EnableMessageExpiration` | `true` (fixed) | |
| `EnableHistory` | `bool` (settable) | Default `false` |
| `HistoryOptions` | `HistoryTransportOptions` | Default new instance |

### Queue Creation
**Class:** `RedisQueueCreation`
Redis queues do not require pre-creation (schema-less). `CreateQueue()` stores the configuration JSON to a Redis key. `RemoveQueue()` deletes all queue keys. `CreationScript` is a no-op (returns `null`).

Exposed via creation: `Options` (of type `RedisBaseTransportOptions`), `BaseTransportOptions`.

### Samples
Located at: `/mnt/f/git/DotNetWorkQueue.Samples/Source/Samples/Redis/`
- `RedisConsumer`
- `RedisConsumerAsync`
- `RedisConsumerLinq`
- `RedisProducer`
- `RedisProducerLinq`
- `RedisScheduler`
- `RedisSchedulerConsumer`

---

## PostgreSQL Transport

### Options Class
**File:** `Source/DotNetWorkQueue.Transport.PostgreSQL/Basic/PostgreSQLMessageQueueTransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.PostgreSQL.Basic`
**Class:** `PostgreSqlMessageQueueTransportOptions`
**Implements:** `ITransportOptions`, `IReadonly`, `ISetReadonly`, `IBaseTransportOptions`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | `false` | |
| `EnableStatus` | `bool` | `true` | Must be `false` when `EnableHoldTransactionUntilMessageCommitted = true` |
| `EnableHeartBeat` | `bool` | `true` | Must be `false` when `EnableHoldTransactionUntilMessageCommitted = true` |
| `EnableDelayedProcessing` | `bool` | `false` | |
| `EnableStatusTable` | `bool` | `false` | Auto-set to `true` if `AdditionalColumns.Count > 0` |
| `EnableRoute` | `bool` | `false` | |
| `EnableMessageExpiration` | `bool` | `false` | |
| `EnableHoldTransactionUntilMessageCommitted` | `bool` | `false` | Double-t spelling. Validation same as SQL Server |
| `EnableHistory` | `bool` | `false` | |
| `HistoryOptions` | `HistoryTransportOptions` | new instance | |
| `QueueType` | `QueueTypes` | `QueueTypes.Normal` | |
| `AdditionalColumns` | `ColumnList` | empty | |
| `AdditionalConstraints` | `ConstraintList` | empty | |
| `AdditionalColumnsOnMetaData` | `bool` | `false` | |

The class is structurally identical to the SQL Server options class. Validation logic is identical (same transaction/heartbeat/status constraints).

### Queue Creation Class
**File:** `Source/DotNetWorkQueue.Transport.PostgreSQL/Basic/PostgreSQLMessageQueueCreation.cs`
**Class:** `PostgreSqlMessageQueueCreation`

Same pattern as SQL Server: exposes `Options` (`PostgreSqlMessageQueueTransportOptions`) and `BaseTransportOptions`. No separate creation options class.

### Samples
Located at: `/mnt/f/git/DotNetWorkQueue.Samples/Source/Samples/PostgreSQL/`
- `PostGreSQLConsumer`
- `PostGreSQLConsumerAsync`
- `PostGreSQLConsumerLinq`
- `PostGreSQLScheduler`
- `PostGreSQLSchedulerConsumer`
- `PostgreSQLProducer`
- `PostgreSQLProducerLinq`

---

## SQLite Transport

### Options Class
**File:** `Source/DotNetWorkQueue.Transport.SQLite/Basic/SQLiteMessageQueueTransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.SQLite.Basic`
**Class:** `SqLiteMessageQueueTransportOptions`
**Implements:** `ITransportOptions`, `IReadonly`, `ISetReadonly`, `IBaseTransportOptions`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | `false` | |
| `EnableStatus` | `bool` | `true` | |
| `EnableHeartBeat` | `bool` | `true` | |
| `EnableDelayedProcessing` | `bool` | `false` | |
| `EnableStatusTable` | `bool` | `false` | Auto-set to `true` if `AdditionalColumns.Count > 0` |
| `EnableRoute` | `bool` | `false` | |
| `EnableMessageExpiration` | `bool` | `false` | |
| `EnableHoldTransactionUntilMessageCommitted` | `bool` | always `false` | Property exists (implements interface) but getter always returns `false`; setter is a no-op (calls `FailIfReadOnly` only). SQLite does not support this feature. |
| `EnableWalMode` | `bool` | `true` | **SQLite-unique property.** Enables WAL journal mode. Applies to file-based databases only; in-memory databases ignore it. |
| `EnableHistory` | `bool` | `false` | |
| `HistoryOptions` | `HistoryTransportOptions` | new instance | |
| `QueueType` | `QueueTypes` | `QueueTypes.Normal` | |
| `AdditionalColumns` | `ColumnList` | empty | |
| `AdditionalConstraints` | `ConstraintList` | empty | |
| `AdditionalColumnsOnMetaData` | `bool` | `false` | |

**Key difference from SQL Server/PostgreSQL:** `EnableHoldTransactionUntilMessageCommitted` is present in the interface but permanently disabled. `EnableWalMode` is a SQLite-only property not present in other transports.

### Queue Creation Class
**File:** `Source/DotNetWorkQueue.Transport.SQLite/Basic/SqLiteMessageQueueCreation.cs`
**Class:** `SqLiteMessageQueueCreation`

Same pattern: exposes `Options` (`SqLiteMessageQueueTransportOptions`) and `BaseTransportOptions`.

### In-Memory Database Note
The `Version=3` in `Data Source=:memory:;Version=3;` is the System.Data.SQLite protocol version, not a SQLite runtime version selector. The `EnableWalMode` property is silently ignored for in-memory databases.

### Samples
Located at: `/mnt/f/git/DotNetWorkQueue.Samples/Source/Samples/SQLite/`
- `SQLiteConsumer`
- `SQLiteConsumerAsync`
- `SQLiteConsumerLinq`
- `SQLiteProducer`
- `SQLiteProducerLinq`
- `SQliteScheduler`
- `SQLiteSchedulerConsumer`

---

## LiteDb Transport

### Options Class
**File:** `Source/DotNetWorkQueue.Transport.LiteDB/Basic/LiteDbMessageQueueTransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.LiteDb.Basic`
**Class:** `LiteDbMessageQueueTransportOptions`
**Implements:** `IReadonly`, `ISetReadonly`, `IBaseTransportOptions`

Note: Does NOT implement `ITransportOptions` (unlike the relational transports).

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | always `false` | Fixed; LiteDb does not support priority |
| `EnableStatus` | `bool` | always `true` | Fixed |
| `EnableHeartBeat` | `bool` | always `true` | Fixed |
| `EnableDelayedProcessing` | `bool` | `false` | Settable |
| `EnableStatusTable` | `bool` | `false` | Settable |
| `EnableRoute` | `bool` | `false` | Settable |
| `EnableMessageExpiration` | `bool` | `false` | Settable |
| `EnableHistory` | `bool` | `false` | Settable |
| `HistoryOptions` | `HistoryTransportOptions` | new instance | |

**Key differences from relational transports:**
- No `EnableHoldTransactionUntilMessageCommitted` (not in interface, not in class)
- No `QueueType` property
- No `AdditionalColumns` / `AdditionalConstraints`
- No `AdditionalColumnsOnMetaData`
- `EnablePriority`, `EnableStatus`, `EnableHeartBeat` are fixed constants (getter-only)
- LiteDb connection string uses `Filename=...;Connection=shared;` format (the unescaped `\t` bug in the current wiki is because the path separator was written as `\t` which C# interprets as a tab)

### Queue Creation Class
**File:** `Source/DotNetWorkQueue.Transport.LiteDB/Basic/LiteDbMessageQueueCreation.cs`
**Class:** `LiteDbMessageQueueCreation`

`CreationScript` returns a no-op (`null, false`) — LiteDb does not have DDL scripts. `QueueExists` queries via the LiteDB connection manager directly.

### Samples
Located at: `/mnt/f/git/DotNetWorkQueue.Samples/Source/Samples/LiteDb/`
- `LiteDbConsumer`
- `LiteDbConsumerAsync`
- `LiteDbConsumerLinq`
- `LiteDbProducer`
- `LiteDbProducerConsumer`
- `LiteDbProducerLinq`
- `LiteDbScheduler`
- `LiteDbSchedulerConsumer`

---

## Memory Transport

### Options Class
**File:** `Source/DotNetWorkQueue/Transport/Memory/TransportOptions.cs`
**Namespace:** `DotNetWorkQueue.Transport.Memory`
**Class:** `TransportOptions`
**Implements:** `IReadonly`, `ISetReadonly`, `IBaseTransportOptions`

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `EnablePriority` | `bool` | always `false` | Fixed |
| `EnableStatus` | `bool` | always `false` | Fixed |
| `EnableHeartBeat` | `bool` | always `false` | Fixed |
| `EnableDelayedProcessing` | `bool` | always `false` | Fixed |
| `EnableStatusTable` | `bool` | always `false` | Fixed |
| `EnableRoute` | `bool` | always `false` | Fixed |
| `EnableMessageExpiration` | `bool` | always `false` | Fixed |
| `EnableHistory` | `bool` | `false` | Settable |
| `HistoryOptions` | `HistoryTransportOptions` | new instance | |

**Memory transport is feature-minimal by design.** Nearly all features are permanently disabled. The only configurable feature is `EnableHistory`.

There is no queue creation class with user-facing options; the memory transport uses `MessageQueueCreation` internally.

No samples directory exists for the Memory transport in the samples repo.

---

## Property Spelling Corrections

The following are confirmed correct spellings from source code, correcting errors in the current wiki:

| Wiki (wrong) | Source (correct) | Affected pages |
|-------------|------------------|----------------|
| `EnableHoldTransactionUntilMessageCommited` | `EnableHoldTransactionUntilMessageCommitted` | `SqlServerQueueCreationOptions.md`, `PostGreQueueCreationOptions.md` |
| `DelayedProcessingMonitorTime` (direct property) | `DelayedProcessingConfiguration.MonitorTime` | `RedisOptions.md` |

---

## Features by Transport Summary

| Feature | SQL Server | PostgreSQL | SQLite | LiteDb | Redis | Memory |
|---------|-----------|-----------|--------|--------|-------|--------|
| Priority | opt-in | opt-in | opt-in | never | always | never |
| Status | opt-in (default on) | opt-in (default on) | opt-in (default on) | always | always | never |
| HeartBeat | opt-in (default on) | opt-in (default on) | opt-in (default on) | always | always | never |
| DelayedProcessing | opt-in | opt-in | opt-in | opt-in | always | never |
| StatusTable | opt-in | opt-in | opt-in | opt-in | always | never |
| Route | opt-in | opt-in | opt-in | opt-in | always | never |
| MessageExpiration | opt-in | opt-in | opt-in | opt-in | always | never |
| HoldTransaction | opt-in | opt-in | never (stub) | never | n/a | never |
| WalMode | n/a | n/a | opt-in (default on) | n/a | n/a | n/a |
| History | opt-in | opt-in | opt-in | opt-in | opt-in | opt-in |
| AdditionalColumns | yes | yes | yes | no | no | no |
| QueueType | yes | yes | yes | no | no | no |
| CreationScript | yes | yes | yes | no-op | no-op | n/a |

---

## Sources

All findings are from direct source code inspection — no web fetching required.

1. `Source/DotNetWorkQueue.Transport.SqlServer/Basic/SQLServerMessageQueueTransportOptions.cs`
2. `Source/DotNetWorkQueue.Transport.SqlServer/Basic/SQLServerMessageQueueCreation.cs`
3. `Source/DotNetWorkQueue.Transport.SqlServer/DotNetWorkQueue.Transport.SqlServer.csproj`
4. `Source/DotNetWorkQueue.Transport.PostgreSQL/Basic/PostgreSQLMessageQueueTransportOptions.cs`
5. `Source/DotNetWorkQueue.Transport.PostgreSQL/Basic/PostgreSQLMessageQueueCreation.cs`
6. `Source/DotNetWorkQueue.Transport.PostgreSQL/DotNetWorkQueue.Transport.PostgreSQL.csproj`
7. `Source/DotNetWorkQueue.Transport.SQLite/Basic/SQLiteMessageQueueTransportOptions.cs`
8. `Source/DotNetWorkQueue.Transport.SQLite/Basic/SqLiteMessageQueueCreation.cs`
9. `Source/DotNetWorkQueue.Transport.SQLite/DotNetWorkQueue.Transport.SQLite.csproj`
10. `Source/DotNetWorkQueue.Transport.LiteDB/Basic/LiteDbMessageQueueTransportOptions.cs`
11. `Source/DotNetWorkQueue.Transport.LiteDB/Basic/LiteDbMessageQueueCreation.cs`
12. `Source/DotNetWorkQueue.Transport.LiteDB/DotNetWorkQueue.Transport.LiteDb.csproj`
13. `Source/DotNetWorkQueue.Transport.Redis/Basic/RedisQueueTransportOptions.cs`
14. `Source/DotNetWorkQueue.Transport.Redis/Basic/RedisBaseTransportOptions.cs`
15. `Source/DotNetWorkQueue.Transport.Redis/Basic/RedisQueueCreation.cs`
16. `Source/DotNetWorkQueue.Transport.Redis/Basic/Time/SntpTimeConfiguration.cs`
17. `Source/DotNetWorkQueue.Transport.Redis/DotNetWorkQueue.Transport.Redis.csproj`
18. `Source/DotNetWorkQueue/Transport/Memory/TransportOptions.cs`
19. `Source/DotNetWorkQueue.Transport.Memory/DotNetWorkQueue.Transport.Memory.csproj`
20. `Source/DotNetWorkQueue/Configuration/HistoryTransportOptions.cs`
21. `Source/DotNetWorkQueue/Configuration/SntpTimeConfiguration.cs`
22. `DotNetWorkQueue.Samples/Source/Samples/IntegrationTests/SqliteTests.cs` — SQLite connection string format
23. `DotNetWorkQueue.Samples/Source/Samples/IntegrationTests/LiteDbTests.cs` — LiteDb connection string format
24. `DotNetWorkQueue.Samples/Source/Samples/SQLite/SQLiteSchedulerConsumer/Program.cs` — SQLite connection string with Version=3
25. `DotNetWorkQueue.Samples/Source/Samples/LiteDb/LiteDbSchedulerConsumer/Program.cs` — LiteDb connection string
26. `DotNetWorkQueue.Samples/Source/Samples/IntegrationTests/IntegrationTests.csproj` — NuGet package IDs confirmed

---

## Uncertainty Flags

- **Memory transport NuGet package name:** The csproj description says "Memory transport dashboard support" which is unexpected. No `<PackageId>` element overrides the default. The package ID should be `DotNetWorkQueue.Transport.Memory` but the description text suggests it may serve a specialized role. No samples reference it by NuGet package — it may be referenced only as a project reference or inline. This should be verified against NuGet.org.

- **Redis connection string format:** Samples store the Redis connection string in app.config under the "Database" key but no app.config for the Redis samples was found with actual values. The format follows StackExchange.Redis conventions (e.g., `localhost`, `server:port,password=...`). The wiki should document this convention.

- **`QueueTypes` enum values:** The `QueueType` property appears in SQL Server, PostgreSQL, and SQLite options but the enum values and their behavioral effect were not investigated. The wiki pages for these transports may need documentation of what `QueueTypes.Normal` vs other values mean.

- **`UserDequeueColumns` for SQL Server:** The research task mentions `UserDequeueColumns.md` as a transport-specific parameter note. No class named `UserDequeueColumns` was found in the source scan. This may be a wiki-specific concept or a different class name. Further investigation needed before writing that page.
