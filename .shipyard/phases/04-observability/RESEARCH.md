# Research: Phase 4 API Surface — Observability, Scheduler, Dashboard

## Context

DotNetWorkQueue is a .NET message queue library with transports for SQL Server, PostgreSQL, SQLite, LiteDB, Redis, and an in-process Memory transport. Phase 4 wiki updates cover four domains: distributed tracing (Trace.md), the job scheduler (Scheduler.md and related pages), message interception (MessageInterception.md), message history (MessageHistory.md), and the Dashboard (DashboardUi.md, DashboardConfiguration.md). All findings below are drawn directly from source code at `/mnt/f/git/DotNetWorkQueue/Source/`.

---

## 1. Distributed Tracing (`Trace.md` — CRITICAL REWRITE)

### ActivitySource Name

Registered in `Source/DotNetWorkQueue/IoC/ComponentRegistration.cs` line 287–289:

```csharp
var tracer = new ActivitySource("dotnetworkqueue.instrumentationlibrary");
container.Register<ActivitySource>(() => tracer, LifeStyles.Singleton);
```

**Instrumentation library name: `dotnetworkqueue.instrumentationlibrary`** (all lowercase, no spaces).

### All Activity/Span Names (from `Source/DotNetWorkQueue/Trace/Decorator/`)

Extracted from every `StartActivity(...)` call in the source:

| Span Name | Decorator File | Kind |
|---|---|---|
| `SendMessage` | `DataStorageSendMessageDecorator.cs` (Memory transport) | — |
| `MessageSerializerMessageToBytes{DisplayName}` | `SerializerDecorator.cs` | Internal |
| `MessageSerializerBytesToMessage{DisplayName}` | `SerializerDecorator.cs` | Internal |
| `SendHeartBeat` | `SendHeartBeatDecorator.cs` | Internal |
| `SchedulerMessageHandler` | `SchedulerMessageHandlerDecorator.cs` | — |
| `RollBack` | `RollbackMessageDecorator.cs` | Internal |
| `ResetHeartBeat` | `ResetHeartBeatDecorator.cs` | Internal |
| `Remove` | `RemoveMessageDecorator.cs` | Internal |
| `PoisonMessage` | `ReceivePoisonMessageDecorator.cs` | Internal |
| `Error` | `ReceiveMessagesErrorDecorator.cs` | Internal |
| `ReceiveMessage` | `ReceiveMessagesDecorator.cs` | Internal |
| `LinqExecution` | `MessageMethodHandlingDecorator.cs` | Internal |
| `MessageInterceptorMessageToBytes{DisplayName}` | `MessageInterceptorDecorator.cs` | Internal |
| `MessageInterceptorBytesToMessage{DisplayName}` | `MessageInterceptorDecorator.cs` | Internal |
| `MessageHandler` | `MessageHandlerDecorator.cs` | Internal |
| `MessageHandlerAsync` | `MessageHandlerAsyncDecorator.cs` | Internal |
| `Commit` | `CommitMessageDecorator.cs` | Internal |
| `SendJobAsync` | `ProducerMethodJobQueueDecorator.cs` | — |

Note: `{DisplayName}` in serializer/interceptor span names is the runtime display name (e.g. `GZip`, `TripleDes`).

### Trace Context Propagation

File: `Source/DotNetWorkQueue/Trace/InjectHeaders.cs`

- **Inject**: Uses `Propagators.DefaultTextMapPropagator` (W3C TraceContext by default from OpenTelemetry SDK). Injects into `IMessage.Headers` dictionary as string key/value pairs.
- **Extract**: Uses `TraceContextPropagator` to read from `IReceivedMessageInternal.Headers`. Restores `Baggage.Current`.
- Extension methods: `Inject(this IMessage, ActivitySource, ActivityContext, IStandardHeaders)` and six `Extract(...)` overloads.
- NuGet dependency: `OpenTelemetry` (in `DotNetWorkQueue.csproj`).

### Common Span Tags

From `TraceExtensions.AddCommonTags()`:
- `Server` — from `IConnectionInformation.Server`
- `Queue` — from `IConnectionInformation.QueueName`
- `CorrelationId`
- `Route` (only if non-empty)
- Any user-defined trace tags from `IAdditionalMessageData.TraceTags`

From `AddMessageIdTag()`:
- `MessageId`

### Setup Pattern (OpenTelemetry)

```csharp
services.AddOpenTelemetry()
    .WithTracing(builder => builder
        .AddSource("dotnetworkqueue.instrumentationlibrary")
        .AddJaegerExporter()   // or OTLP, Zipkin, etc.
    );
```

No custom SDK — standard OpenTelemetry `AddSource` registration.

### IWorkerNotification.Tracer

`IWorkerNotification` exposes `ActivitySource Tracer { get; }` (line 79 of `IWorkerNotification.cs`), allowing consumer handlers to create their own child spans parented to the queue's activity context.

---

## 2. Metrics (`Metrics.md` verification)

File: `Source/DotNetWorkQueue/Metrics/Net/MetricsNet.cs`

**Meter name: `"DotNetWorkQueue"`** (PascalCase, single word).

Child contexts are created as `"DotNetWorkQueue.{contextName}"`.

### Instrument Types

| DotNetWorkQueue abstraction | System.Diagnostics.Metrics instrument | Notes |
|---|---|---|
| `ICounter` | `UpDownCounter<long>` | Can decrement |
| `IMeter` | `Counter<long>` | Monotonic, rate tracking |
| `IHistogram` | `Histogram<long>` | Value distributions |
| `ITimer` | `Histogram<double>` with unit `"ms"` | Duration tracking |
| Gauge | `ObservableGauge<double>` | Pull-based |

### Setup Pattern (OpenTelemetry)

```csharp
services.AddOpenTelemetry()
    .WithMetrics(builder => builder
        .AddMeter("DotNetWorkQueue")
        .AddPrometheusExporter()  // or OTLP
    );
```

No `OpenTelemetry.Exporter.Prometheus` package is in the main project csproj — only `OpenTelemetry` base. The integration tests reference `OpenTelemetry.Exporter.OpenTelemetryProtocol`. Prometheus export is a user-added exporter.

---

## 3. Admin API (`Admin.md` verification)

### Two-layer architecture

**Layer 1 — `IAdminFunctions`** (`Source/DotNetWorkQueue/IAdminFunctions.cs`):
- Transport-specific implementation, one per queue instance.
- `long? Count(QueueStatusAdmin? status)` — pass `null` for all items, `QueueStatusAdmin.Waiting` or `.Processing` to filter.
- Registered per-transport (e.g. `AdminFunctions` in the Memory transport).

**Layer 2 — `IAdminApi`** (`Source/DotNetWorkQueue/IAdminApi.cs`):
- Aggregates multiple queue connections under one object.
- `Guid AddQueueConnection(IQueueContainer container, QueueConnection connection)` — returns a `Guid` ID.
- `long? Count(Guid id, QueueStatusAdmin? status)` — dispatches to the correct transport's `IAdminFunctions`.
- `IReadOnlyDictionary<Guid, Tuple<IQueueContainer, QueueConnection>> Connections` — current registered connections.
- `AdminApiConfiguration Configuration` — currently a thin holder (registered as singleton via IoC).

**Internal wiring** (`AdminApi.cs` line 88): calls `container.CreateAdminFunctions(connection)` — so `CreateAdminFunctions` is a method on `IQueueContainer`, not a standalone API entry point.

`IAdminApi` is registered in the IoC container automatically (`ComponentRegistration.cs` line 296):
```csharp
container.Register<IAdminApi, AdminApi>(LifeStyles.Singleton);
```

---

## 4. Job Scheduler

### Container

`JobSchedulerContainer` creates `IJobScheduler` instances:

```csharp
using var container = new JobSchedulerContainer();
using var scheduler = container.CreateJobScheduler();
scheduler.Start();
```

Optional parameters: `queueCreation`, `queueContainer`, `queueCreationOptions`, `queueContainerOptions` (all `Action<IContainer>` delegates).

### `IJobScheduler.AddUpdateJob` — Two Overloads

**Overload 1** — with explicit queue creation type:

```csharp
IScheduledJob AddUpdateJob<TTransportInit, TQueue>(
    string jobName,
    QueueConnection queueConnection,
    string schedule,
    Expression<Action<IReceivedMessage<MessageExpression>, IWorkerNotification>> job,
    string route = null,
    Action<QueueProducerConfiguration> producerConfiguration = null,
    bool autoRun = true,
    TimeSpan window = default,
    bool rawExpression = false)
where TTransportInit : ITransportInit, new()
where TQueue : class, IJobQueueCreation;
```

**Overload 2** — with pre-created queue creator:

```csharp
IScheduledJob AddUpdateJob<TTransportInit>(
    IJobQueueCreation queueCreator,
    string jobName,
    QueueConnection queueConnection,
    string schedule,
    Expression<Action<IReceivedMessage<MessageExpression>, IWorkerNotification>> job,
    string route = null,
    Action<QueueProducerConfiguration> producerConfiguration = null,
    bool autoRun = true,
    TimeSpan window = default,
    bool rawExpression = false)
where TTransportInit : ITransportInit, new();
```

The `schedule` parameter is a **cron expression string** (not Schyntax). The old Schyntax scheduler has been fully replaced.

### `IJobSchedule` Interface

File: `Source/DotNetWorkQueue/IJobSchedule.cs`

```csharp
public interface IJobSchedule
{
    string OriginalText { get; }
    string Description { get; }        // human-readable via CronExpressionDescriptor
    DateTimeOffset Next();
    DateTimeOffset Next(DateTimeOffset after);
    DateTimeOffset? Previous();        // returns null if no occurrence in lookback window
    DateTimeOffset? Previous(DateTimeOffset atOrBefore);
}
```

### Cron Implementation (JobSchedule.cs)

- Library: **Cronos** (`using Cronos;`)
- Description: **CronExpressionDescriptor** (`using CronExpressionDescriptor;`)
- Supports **5-field** (standard: `* * * * *`) and **6-field** (with seconds: `* * * * * *`) cron expressions.
- `Previous()` scans backward over a configurable lookback window (default: **48 hours**).
- All times are UTC.

### `IScheduledJob` — Key Properties

File: `Source/DotNetWorkQueue/IScheduledJob.cs`

- `string Name`
- `IJobSchedule Schedule`
- `string Route`
- `bool IsScheduleRunning`
- `bool IsCallbackExecuting`
- `bool IsAttached { get; set; }`
- `TimeSpan Window`
- `DateTimeOffset NextEvent`
- `DateTimeOffset PrevEvent`
- `ILogger Logger`
- Methods: `StartSchedule()`, `StopSchedule()`, `UpdateSchedule(string)`, `UpdateSchedule(IJobSchedule)`

### Scheduler Events

On `IJobScheduler`:
- `OnJobQueueException` — fatal exception adding to queue
- `OnJobNonFatalFailureQueue` — job skipped (already running or already executed for that time slot)
- `OnJobQueue` — successfully enqueued

On `IScheduledJob`:
- `OnException`, `OnNonFatalFailureEnQueue`, `OnEnQueue`

Other scheduler methods:
- `IEnumerable<IScheduledJob> GetAllJobs()`
- `bool RemoveJob(string name)`
- `bool IsShuttingDown`

---

## 5. Message Interception (`MessageInterception.md`)

### `IMessageInterceptor` Interface

File: `Source/DotNetWorkQueue/IMessageInterceptor.cs`

```csharp
public interface IMessageInterceptor
{
    MessageInterceptorResult MessageToBytes(byte[] input, IReadOnlyDictionary<string, object> headers);
    byte[] BytesToMessage(byte[] input, IReadOnlyDictionary<string, object> headers);
    string DisplayName { get; }
    Type BaseType { get; }
}
```

### `MessageInterceptorResult`

```csharp
public class MessageInterceptorResult
{
    public byte[] Output { get; }
    public bool AddToGraph { get; }   // true = interceptor injected itself into pipeline
    public Type BaseType { get; }
}
```

### Built-in Interceptors

**GZipMessageInterceptor** (`Interceptors/GZipMessageInterceptor.cs`):
- `DisplayName = "GZip"`
- Configuration: `GZipMessageInterceptorConfiguration { int MinimumSize = 150; }` — data smaller than `MinimumSize` bytes is passed through uncompressed.

**TripleDesMessageInterceptor** (`Interceptors/TripleDesMessageInterceptor.cs`):
- `DisplayName = "TripleDes"`
- Configuration: `TripleDesMessageInterceptorConfiguration(byte[] key, byte[] iv)` — required; no defaults.

### Registration

Interceptors are registered via IoC collection:
```csharp
container.RegisterCollection<IMessageInterceptor>(Enumerable.Empty<Type>());
```
Users add their own via the container configuration delegate passed to `QueueContainer`.

---

## 6. Message History (`MessageHistory.md`)

### Configuration

On `IBaseTransportOptions` (all transports):
- `bool EnableHistory { get; }` — must be set to `true` to activate tracking.
- `IHistoryTransportOptions HistoryOptions { get; }` — settings object.

`HistoryTransportOptions` defaults (file: `Configuration/HistoryTransportOptions.cs`):

| Property | Type | Default |
|---|---|---|
| `RetentionDays` | `int` | 30 |
| `MaxExceptionLength` | `int` | 4000 |
| `StoreBody` | `bool` | false |
| `TrackEnqueue` | `bool` | true |
| `TrackProcessing` | `bool` | true |
| `TrackComplete` | `bool` | true |
| `TrackError` | `bool` | true |
| `TrackDelete` | `bool` | true |
| `TrackExpire` | `bool` | true |
| `MonitorTime` | `TimeSpan` | 1 day |

### `MessageHistoryRecord`

File: `Source/DotNetWorkQueue/MessageHistoryRecord.cs`

Fields: `QueueId`, `CorrelationId`, `Status` (enum), `EnqueuedUtc`, `StartedUtc?`, `CompletedUtc?`, `DurationMs?`, `ExceptionText?`, `RetryCount`, `Route?`, `MessageType?`, `Body?` (bytes, only when `StoreBody=true`), `Headers?` (bytes, only when `StoreBody=true`).

### `MessageHistoryStatus` Enum

`Enqueued=0`, `Processing=1`, `Complete=2`, `Error=3`, `Deleted=4`, `Expired=5`

### Memory Transport Support

The Memory transport fully implements history:
- `IWriteMessageHistory` → `WriteMessageHistoryHandler`
- `IQueryMessageHistory` → `QueryMessageHistoryHandler`
- `IPurgeMessageHistory` → `PurgeMessageHistoryHandler`

This is confirmed by `MemoryMessageQueueInit.cs` lines 55–57. The wiki claim that Memory transport does NOT support history is **incorrect** — Memory transport does support it. Other transports may vary; the interface exists on all via `IBaseTransportOptions`.

---

## 7. Dashboard API (`DashboardConfiguration.md`)

### Registration

File: `Source/DotNetWorkQueue.Dashboard.Api/DashboardExtensions.cs`

Two overloads of `AddDotNetWorkQueueDashboard`:

**Fluent (code-first)**:
```csharp
services.AddDotNetWorkQueueDashboard(options => {
    options.ApiKey = "secret";
    options.AddConnection<SqlServerMessageQueueInit>("conn-string", conn => {
        conn.DisplayName = "Production";
        conn.AddQueue("my-queue");
    });
});
app.UseDotNetWorkQueueDashboard();
```

**Configuration-based (appsettings.json)**:
```csharp
services.AddDotNetWorkQueueDashboard(
    builder.Configuration.GetSection("Dashboard"));
```

### `DashboardOptions` Properties (from `Configuration/DashboardOptions.cs`)

| Property | Type | Default | Notes |
|---|---|---|---|
| `EnableSwagger` | `bool` | `true` | Swagger/OpenAPI UI |
| `AuthorizationPolicy` | `string` | `null` | ASP.NET Core policy name |
| `ApiKey` | `string` | `null` | `X-Api-Key` header value |
| `ReadOnly` | `bool` | `false` | Disables all write operations |
| `EnableCors` | `bool` | `false` | |
| `CorsOrigins` | `string[]` | empty | Used when `EnableCors=true` |
| `EnableConsumerTracking` | `bool` | `true` | Consumer heartbeat registration |
| `ConsumerHeartbeatIntervalSeconds` | `int` | 30 | Recommended interval sent to consumers |
| `ConsumerStaleThresholdSeconds` | `int` | 90 | Seconds before consumer pruned |
| `AssemblyPaths` | `string[]` | empty | Extra dirs for message type resolution |

### API Key Authentication

File: `Middleware/ApiKeyAuthorizationFilter.cs`

- Header name: **`X-Api-Key`** (exact, case-sensitive match via `StringComparison.Ordinal`).
- Active only when `DashboardOptions.ApiKey` is non-null/non-empty.
- Returns `401 Unauthorized` with `{ "error": "Invalid or missing API key." }` on failure.
- Swagger UI auto-gains `ApiKey` security definition when `ApiKey` is configured.

### Supported Transports (JSON config)

Valid `Transport` values: `"SqlServer"`, `"PostgreSql"`, `"SQLite"`, `"LiteDb"`, `"Redis"`.

### Health Endpoint

Mapped at: `GET /api/v1/dashboard/health`

---

## 8. Dashboard UI (`DashboardUi.md`)

### Architecture

File: `Source/DotNetWorkQueue.Dashboard.Ui/Program.cs`

- Built with **Blazor Server** + **MudBlazor** components.
- Two modes:
  - **Self-contained**: Embeds the Dashboard API in-process when `Dashboard:Connections` section exists in config. Calls `AddDotNetWorkQueueDashboard(dashboardSection)` and `UseDotNetWorkQueueDashboard()`.
  - **Remote**: Connects to a separately hosted Dashboard API via `DashboardApi:BaseUrl`.

### Authentication

Config keys (in `appsettings.json` or environment variables):
- `DashboardAuth:Username` — login username.
- `DashboardAuth:PasswordHash` — **SHA256 hex hash** of the password (lowercase hex string).

If `Username` is set but `PasswordHash` is empty, authentication is **disabled** and a warning is printed to stdout. The hash is verified at runtime with `SHA256.HashData(Encoding.UTF8.GetBytes(password))` converted via `Convert.ToHexString(...).ToLowerInvariant()`.

**Generating a hash:**
- PowerShell: `$s=[Security.Cryptography.SHA256]::Create(); [BitConverter]::ToString($s.ComputeHash([Text.Encoding]::UTF8.GetBytes('yourpassword'))).Replace('-','').ToLower()`
- Bash: `echo -n 'yourpassword' | sha256sum | cut -d' ' -f1`

Cookie auth: `LoginPath = "/login"`, session `ExpireTimeSpan = 8 hours`.

API key for the backend API is passed as default `X-Api-Key` header on the `HttpClient`:
```
DashboardApi:ApiKey = "same-key-as-api"
```

---

## Uncertainty Flags

1. **Transport-specific history support**: Memory transport is confirmed to support history. Whether SQL Server, PostgreSQL, SQLite, LiteDB, and Redis implement their own `IWriteMessageHistory`/`IQueryMessageHistory` (or fall through to NoOp) requires checking each transport's init file — this was not researched here.

2. **Metrics decorator names**: The `Metrics/Decorator/` directory contains 17 decorator files (e.g. `ISendMessagesDecorator`, `IReceiveMessagesDecorator`). The exact metric names they emit (string literals passed to `Counter()`, `Timer()`, etc.) were not read — the `Metrics.md` page would need these specific names if it documents per-operation metric names.

3. **Prometheus integration**: No Prometheus-specific NuGet reference exists in the main project. `Monitoring.md` would need to note that users must add `OpenTelemetry.Exporter.Prometheus.AspNetCore` themselves. No Grafana dashboard link was found in the source.

4. **`SchedulerTimeSettings.md` / `SchedulerRedundancy.md`**: These pages were not researched at the source level. The scheduler uses `IGetTimeFactory`/`IGetTime` (confirmed registered in `ComponentRegistration.cs`) but the exact `BaseTimeConfiguration` properties were not read.

5. **`IDashboardApi` interface** vs `IAdminApi`: The Dashboard API project has its own `IDashboardApi` (in `DashboardApi.cs`) separate from the core `IAdminApi`. The dashboard's `IDashboardApi` was not fully read — only its file list was confirmed. The core `IAdminApi` is what application code uses directly.

---

## Sources

All findings are from direct source file reads. No external URLs were consulted.

1. `Source/DotNetWorkQueue/IoC/ComponentRegistration.cs` — ActivitySource registration, IAdminApi registration
2. `Source/DotNetWorkQueue/Trace/Decorator/*.cs` — all 17 span names
3. `Source/DotNetWorkQueue/Trace/InjectHeaders.cs` — propagation implementation
4. `Source/DotNetWorkQueue/IJobScheduler.cs` — AddUpdateJob signatures
5. `Source/DotNetWorkQueue/IJobSchedule.cs` — IJobSchedule interface
6. `Source/DotNetWorkQueue/JobScheduler/JobSchedule.cs` — Cronos implementation, 5/6-field detection, 48h lookback
7. `Source/DotNetWorkQueue/IScheduledJob.cs` — IScheduledJob interface
8. `Source/DotNetWorkQueue/JobSchedulerContainer.cs` — CreateJobScheduler factory
9. `Source/DotNetWorkQueue/IMessageInterceptor.cs` — interface + MessageInterceptorResult
10. `Source/DotNetWorkQueue/Interceptors/GZipMessageInterceptor.cs` — GZip implementation + config
11. `Source/DotNetWorkQueue/Interceptors/TripleDesMessageInterceptor.cs` — 3DES implementation + config
12. `Source/DotNetWorkQueue/IAdminFunctions.cs` — IAdminFunctions interface + QueueStatusAdmin enum
13. `Source/DotNetWorkQueue/IAdminApi.cs` — IAdminApi interface
14. `Source/DotNetWorkQueue/Admin/AdminApi.cs` — AdminApi implementation, CreateAdminFunctions call
15. `Source/DotNetWorkQueue/Metrics/Net/MetricsNet.cs` — Meter name, instrument types
16. `Source/DotNetWorkQueue/MessageHistoryRecord.cs` — all fields
17. `Source/DotNetWorkQueue/Configuration/MessageHistoryStatus.cs` — enum values
18. `Source/DotNetWorkQueue/IHistoryTransportOptions.cs` — interface properties
19. `Source/DotNetWorkQueue/Configuration/HistoryTransportOptions.cs` — defaults
20. `Source/DotNetWorkQueue/IBaseTransportOptions.cs` — EnableHistory, HistoryOptions
21. `Source/DotNetWorkQueue/Transport/Memory/TransportOptions.cs` — Memory EnableHistory setter
22. `Source/DotNetWorkQueue/Transport/Memory/Basic/MemoryMessageQueueInit.cs` — Memory history handler registrations
23. `Source/DotNetWorkQueue.Dashboard.Api/Configuration/DashboardOptions.cs` — all options
24. `Source/DotNetWorkQueue.Dashboard.Api/Middleware/ApiKeyAuthorizationFilter.cs` — X-Api-Key logic
25. `Source/DotNetWorkQueue.Dashboard.Api/DashboardExtensions.cs` — AddDotNetWorkQueueDashboard overloads, transport switch
26. `Source/DotNetWorkQueue.Dashboard.Ui/Services/DashboardAuthConfig.cs` — DashboardAuthConfig shape
27. `Source/DotNetWorkQueue.Dashboard.Ui/Program.cs` — full UI startup, SHA256 hash, cookie auth
