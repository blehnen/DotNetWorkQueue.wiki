---
phase: 04-observability
plan: "3"
wave: 3
dependencies: ["1", "2"]
must_haves:
  - DashboardUi.md has SHA256 security warning and HTTPS note (verify present from Phase 2/3)
  - DashboardConfiguration.md has API key and secrets-in-appsettings warnings (verify present from Phase 2/3)
  - Monitoring.md exists as new page covering OpenTelemetry wiring for metrics + tracing + Prometheus + Grafana
  - _Sidebar.md has JobScheduler and Monitoring entries in correct positions
files_touched:
  - DashboardUi.md
  - DashboardConfiguration.md
  - Monitoring.md
  - _Sidebar.md
tdd: false
---

# Plan 3 -- Dashboard Security Verification, Monitoring Page, and Sidebar

**Wave 3 -- Depends on Plans 1 and 2.** Monitoring.md cross-references Trace.md and Metrics.md (Plan 1). The sidebar needs the JobScheduler.md page to exist (Plan 2).

---

## Context for the builder

**DashboardUi.md** was rewritten in Phase 2/3 and already contains:
- SHA256 security warning (line 93): `> **Security warning:** SHA256 is a general-purpose digest, not a password hash...`
- HTTPS note (line 52): `> **Note:** Use https:// in staging and production...`
- Both findings from MANIFEST (security caveats #3 and #4) appear to be addressed.

**DashboardConfiguration.md** was rewritten in Phase 2/3 and already contains:
- API key security note (line 148): `> **Security note:** Never hardcode the API key in source code...`
- JSON interceptor secrets warning (line 114): `> **Security warning:** Do not store Key or IV values in appsettings.json files committed to source control...`
- Both findings from MANIFEST (security caveats #5 and #6) appear to be addressed.

Task 1 is a verification pass -- confirming these are present and sufficient per CONTEXT-4.md decision (visible blockquote warnings).

**Monitoring.md** is a new page. RESEARCH.md provides the building blocks:
- Metrics setup: `AddMeter("DotNetWorkQueue")` from RESEARCH section 2
- Tracing setup: `AddSource("dotnetworkqueue.instrumentationlibrary")` from RESEARCH section 1
- Prometheus export: from Metrics.md existing content (Prometheus section)
- Grafana dashboard: from Metrics.md existing content (Grafana section)
- RESEARCH uncertainty flag #3: No Prometheus-specific NuGet in the main project; users must add exporter packages themselves. No Grafana dashboard JSON ships with the core library.

This page should be an "observability quickstart" that ties together Metrics.md and Trace.md into a single setup guide, rather than duplicating their content.

**_Sidebar.md** needs two new entries:
- `JobScheduler` under the Job Scheduler section (alongside Time Settings, Queue Creation, Redundant Schedulers)
- `Monitoring` alongside Metrics/Trace in the observability section

---

## Task 1: Verify dashboard security caveats are present and complete

<task id="1" files="DashboardUi.md, DashboardConfiguration.md" tdd="false">
  <action>
  Verify that all 4 security caveats from MANIFEST findings #3-#6 are present as visible `> **Warning:**` or `> **Security warning:**` or `> **Security note:**` blockquotes. Cross-reference against CONTEXT-4.md decision: "visible warning blocks that stand out visually."

  **DashboardUi.md -- check for:**
  1. SHA256 password hash caveat: Must warn that SHA256 is not a password hash (no salt, no key stretching, brute-force vulnerable). Must recommend long random password or proper identity solution via `AuthorizationPolicy`. Must note this is suitable for intranet only.
  2. HTTPS requirement: Must note that production deployments should use `https://` so API key and session cookies are encrypted in transit.

  **DashboardConfiguration.md -- check for:**
  3. API key hardcoding caveat: Must warn against hardcoding `"my-secret-key"` in source. Must recommend environment variables, .NET User Secrets, or vault. Must note periodic key rotation.
  4. Secrets in appsettings.json: Must warn against storing TripleDES Key/IV in `appsettings.json` committed to source control. Must recommend .NET User Secrets for dev and secrets manager for production.

  **If any caveat is missing or insufficient:** Add or strengthen it using the `> **Warning:** ...` blockquote format per CONTEXT-4.md.

  **If all caveats are present and sufficient:** No changes needed. Document verification in the done criteria.

  Additionally, verify DashboardConfiguration.md documents the `ReadOnly`, `EnableCors`, `CorsOrigins`, and `AssemblyPaths` properties from RESEARCH.md section 7 (DashboardOptions). The current page lists `EnableSwagger`, `AuthorizationPolicy`, `ApiKey`, `EnableConsumerTracking`, `ConsumerHeartbeatIntervalSeconds`, `ConsumerStaleThresholdSeconds` but is missing `ReadOnly`, `EnableCors`, `CorsOrigins`, `AssemblyPaths`. Add these to the DashboardOptions table:

  | Property | Type | Default | Description |
  |----------|------|---------|-------------|
  | `ReadOnly` | bool | `false` | When true, disables all write operations (requeue, delete, edit) |
  | `EnableCors` | bool | `false` | Enable CORS for cross-origin API access |
  | `CorsOrigins` | string[] | empty | Allowed origins when CORS is enabled |
  | `AssemblyPaths` | string[] | empty | Additional directories for message type resolution (used for body display) |
  </action>
  <verify>grep -c "Security warning\|Security note\|HTTPS\|https://" /mnt/f/git/dotnetworkqueue.wiki/DashboardUi.md /mnt/f/git/dotnetworkqueue.wiki/DashboardConfiguration.md && grep -c "ReadOnly\|EnableCors\|AssemblyPaths" /mnt/f/git/dotnetworkqueue.wiki/DashboardConfiguration.md</verify>
  <done>DashboardUi.md contains SHA256 security warning and HTTPS note (2+ blockquote matches). DashboardConfiguration.md contains API key security note and secrets warning (2+ blockquote matches) plus ReadOnly, EnableCors, and AssemblyPaths in the options table (3+ matches). All 4 MANIFEST security caveats are covered.</done>
</task>

## Task 2: Create new Monitoring.md page

<task id="2" files="Monitoring.md" tdd="false">
  <action>
  Create `/mnt/f/git/dotnetworkqueue.wiki/Monitoring.md` as an observability quickstart page that ties together metrics and tracing into a unified setup. This page should NOT duplicate the detailed content already in Metrics.md and Trace.md -- instead it should provide a "wire it all up" guide and link to those pages for details.

  Content structure:

  ```markdown
  #### Monitoring

  DotNetWorkQueue emits metrics and traces via `System.Diagnostics` APIs. This page shows how to wire up observability for your queue application using [OpenTelemetry](https://opentelemetry.io/).

  For detailed reference, see:
  - [Metrics](https://github.com/blehnen/DotNetWorkQueue/wiki/Metrics) -- all available metrics and instrument types
  - [Trace](https://github.com/blehnen/DotNetWorkQueue/wiki/Trace) -- all activity/span names and trace context propagation

  ##### Quick Setup

  Add the OpenTelemetry packages for your preferred exporters:

  ```
  dotnet add package OpenTelemetry.Extensions.Hosting
  dotnet add package OpenTelemetry.Exporter.Prometheus.AspNetCore
  dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
  ```

  Wire up both metrics and tracing in one block:

  ```csharp
  builder.Services.AddOpenTelemetry()
      .WithMetrics(metrics =>
      {
          metrics.AddMeter("DotNetWorkQueue");
          metrics.AddPrometheusExporter();
      })
      .WithTracing(tracing =>
      {
          tracing.AddSource("dotnetworkqueue.instrumentationlibrary");
          tracing.AddOtlpExporter();   // or AddJaegerExporter(), AddZipkinExporter(), etc.
      });

  var app = builder.Build();
  app.MapPrometheusScrapingEndpoint();   // exposes GET /metrics for Prometheus
  app.Run();
  ```

  > **Note:** DotNetWorkQueue does not ship any exporter packages. You choose your own: Prometheus, OTLP, Jaeger, Zipkin, Console, etc.

  ##### Non-ASP.NET Core Hosts

  For console apps, Windows services, or other non-web hosts:

  ```csharp
  using var tracerProvider = Sdk.CreateTracerProviderBuilder()
      .AddSource("dotnetworkqueue.instrumentationlibrary")
      .AddOtlpExporter()
      .Build();

  using var meterProvider = Sdk.CreateMeterProviderBuilder()
      .AddMeter("DotNetWorkQueue")
      .AddPrometheusHttpListener(options =>
      {
          options.UriPrefixes = new[] { "http://localhost:9464/" };
      })
      .Build();

  // run your consumer/producer
  // dispose providers on shutdown to flush pending telemetry
  ```

  ##### Prometheus + Grafana

  A pre-built Grafana dashboard is included in the [samples repo](https://github.com/blehnen/DotNetWorkQueue.Samples). It covers message throughput, handler duration, error and retry rates, heartbeat counters, serialization time, and message sizes.

  To set it up:
  1. Configure Prometheus to scrape your app's `/metrics` endpoint
  2. Add the Prometheus data source in Grafana
  3. Import `grafana-dashboard.json` from the samples repo root
  4. Select your data source when prompted

  See [Metrics](https://github.com/blehnen/DotNetWorkQueue/wiki/Metrics) for the full Prometheus configuration and all available metric names.

  ##### What You Get

  | Signal | Source Name | What it covers |
  |--------|------------|----------------|
  | Metrics | `DotNetWorkQueue` | Send/receive timers, commit/rollback counters, error rates, serialization sizes, heartbeat counters |
  | Traces | `dotnetworkqueue.instrumentationlibrary` | 18 activity types: send, receive, handler, commit, rollback, heartbeat, serializer, interceptor, scheduler, error, poison message |

  Trace context propagates automatically from producer to consumer via message headers (W3C TraceContext format). No configuration required.

  ##### Dashboard Integration

  The [Dashboard](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) provides a web UI and REST API for real-time queue monitoring (message counts, consumer tracking, job status, message history). It is complementary to metrics/tracing -- the dashboard shows current state while metrics/tracing show historical trends.
  ```
  </action>
  <verify>test -f /mnt/f/git/dotnetworkqueue.wiki/Monitoring.md && grep -c "DotNetWorkQueue\|dotnetworkqueue.instrumentationlibrary\|Prometheus\|Grafana\|AddMeter\|AddSource" /mnt/f/git/dotnetworkqueue.wiki/Monitoring.md</verify>
  <done>Monitoring.md exists and covers unified OpenTelemetry setup for both metrics and tracing, non-ASP.NET host setup, Prometheus+Grafana quickstart, and links to Metrics.md and Trace.md for detailed reference. grep returns 6+.</done>
</task>

## Task 3: Update _Sidebar.md with JobScheduler and Monitoring entries

<task id="3" files="_Sidebar.md" tdd="false">
  <action>
  Add two entries to the sidebar:

  1. **Monitoring** -- add after the Trace entry (line 16 area), as a sibling of Logging/Metrics/Trace:

  ```markdown
  1. [Monitoring](https://github.com/blehnen/DotNetWorkQueue/wiki/Monitoring)
  ```

  Place it after `Trace` and before `Message Interception`. The observability section should read:
  ```
  1. [Logging](...)
  1. [Admin](...)
  1. [Metrics](...)
  1. [Trace](...)
  1. [Monitoring](...)
  1. [Message Interception](...)
  ```

  2. **Job Scheduler Reference** -- add under the Job Scheduler section (line 37 area), as a child of Job Scheduler alongside Time Settings, Queue Creation, and Redundant Schedulers:

  ```markdown
  	* [Job Scheduler Reference](https://github.com/blehnen/DotNetWorkQueue/wiki/JobScheduler)
  ```

  Place it as the first child item under Job Scheduler, before Time Settings. The scheduler section should read:
  ```
  1. [Job Scheduler](...)
      * [Job Scheduler Reference](...)
      * [Time Settings](...)
      * [Queue Creation](...)
      * [Redundant Schedulers](...)
  ```
  </action>
  <verify>grep -c "Monitoring\|JobScheduler" /mnt/f/git/dotnetworkqueue.wiki/_Sidebar.md</verify>
  <done>_Sidebar.md contains both a Monitoring link and a JobScheduler link. grep returns 2. Monitoring appears in the observability section (after Trace, before Message Interception). JobScheduler Reference appears as first child of Job Scheduler section.</done>
</task>
