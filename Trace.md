#### Tracing

Tracing is provided via `System.Diagnostics.ActivitySource` and is compatible with [OpenTelemetry](https://opentelemetry.io/). DotNetWorkQueue emits activities under a single named source that you subscribe to from your telemetry pipeline.

**ActivitySource name:** `dotnetworkqueue.instrumentationlibrary`

###### Packages

You will need the OpenTelemetry hosting extension plus an exporter of your choice:

```
OpenTelemetry.Extensions.Hosting
OpenTelemetry.Exporter.Jaeger   (or any other exporter)
```

###### ASP.NET Core Setup

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("dotnetworkqueue.instrumentationlibrary")
        .AddJaegerExporter());
```

###### Non-ASP.NET Core Setup

```csharp
using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .AddSource("dotnetworkqueue.instrumentationlibrary")
    .AddJaegerExporter()
    .Build();
```

Keep the `tracerProvider` instance alive for the lifetime of your application. Disposing it flushes and shuts down the exporter.

###### Trace Context Propagation

Trace context flows automatically from producer to consumer via message headers. When a producer enqueues a message the current `Activity` context is captured and stored in the message. The consumer restores that context before executing the handler, so the full producer-to-consumer span chain appears in your tracing backend without any additional configuration.

###### Activities Reference

The following activities are emitted by DotNetWorkQueue. All activity names are emitted under the `dotnetworkqueue.instrumentationlibrary` source.

| Activity | Description |
|----------|-------------|
| `ReceiveMessage` | Dequeue of a message from the transport |
| `MessageHandler` | Synchronous user handler execution |
| `MessageHandlerAsync` | Async user handler execution |
| `LinqExecution` | LINQ handler execution |
| `Commit` | Message commit after successful handler |
| `RollBack` | Message rollback |
| `Remove` | Message removal from the queue |
| `Error` | Message moved to error state |
| `PoisonMessage` | Poison message handling |
| `ResetHeartBeat` | Stale heartbeat reset |
| `SendHeartBeat` | Heartbeat update during processing |
| `SendJobAsync` | Scheduler job enqueue |
| `MessageSerializerMessageToBytes{Name}` | Serialization (name reflects the serializer) |
| `MessageSerializerBytesToMessage{Name}` | Deserialization (name reflects the serializer) |
| `MessageInterceptorMessageToBytes{Name}` | Interceptor encode (name reflects the interceptor) |
| `MessageInterceptorBytesToMessage{Name}` | Interceptor decode (name reflects the interceptor) |
| `SchedulerMessageHandler` | Scheduler handler execution |

The `{Name}` suffix on serializer and interceptor activities is substituted at runtime with the name of the specific serializer or interceptor implementation in use.

###### Related Pages

- [Logging](https://github.com/blehnen/DotNetWorkQueue/wiki/Logging)
- [Metrics](https://github.com/blehnen/DotNetWorkQueue/wiki/Metrics)
- [Message Interception](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageInterception)
