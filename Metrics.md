#### Metrics

Metrics are provided via `System.Diagnostics.Metrics` in the core library. No additional package is needed.

Metrics are enabled by default. The following metric types are recorded:

- **Counter** — State tracking (up/down counts)
- **Meter** — Rate measurement (events per second)
- **Histogram** — Distribution of values
- **Timer** — Duration tracking
- **Gauge** — Observable values via lambda functions

##### Collecting metrics

To collect and export metrics, configure [OpenTelemetry.Metrics](https://github.com/open-telemetry/opentelemetry-dotnet) in your host application. DotNetWorkQueue does not require any specific exporter — use whichever backend you prefer (Prometheus, OTLP, Console, etc.).

```csharp
using OpenTelemetry;
using OpenTelemetry.Metrics;

var meterProvider = Sdk.CreateMeterProviderBuilder()
    .AddMeter("DotNetWorkQueue")
    .AddPrometheusExporter()
    .Build();
```

##### Disabling metrics

If you do not configure an OpenTelemetry exporter, metrics are still recorded internally but have no performance overhead beyond the `System.Diagnostics.Metrics` instrumentation.
