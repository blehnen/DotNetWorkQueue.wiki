---
phase: 05-polish
plan: 01
wave: 1
dependencies: []
must_haves:
  - MigrationGuide.md covers all breaking changes 0.9.13 through 0.9.30 with before/after code
  - DashboardDocker.md covers Docker image, self-contained mode, plugin assemblies, DashboardConnectionConfig, IConfiguration overload
  - Both new pages are linked from sidebar
files_touched:
  - MigrationGuide.md
  - DashboardDocker.md
  - _Sidebar.md
tdd: false
---

# Plan 01 — New Pages + Sidebar Finalization (Wave 1)

## Context

Phase 5 requires two new wiki pages (`MigrationGuide.md` and `DashboardDocker.md`) and sidebar updates to link them. The new pages must exist before the consistency pass (Plan 02) can verify all internal links resolve. Home.md findings (#1-#4 in MANIFEST) were already fixed in Phase 2.

### Source Material

**MigrationGuide.md** — organized chronologically by version per CONTEXT-5.md decision. Breaking changes from CHANGELOG.md:

| Version | Breaking Change |
|---------|----------------|
| 0.8.0 | `System.Data.SqlClient` changed to `Microsoft.Data.SqlClient` |
| 0.9.1 | `App.Metrics` replaced with `System.Diagnostics.Metrics`; `SamplingTypes` removed; `dynamic CollectedMetrics` replaced with typed `MetricsSnapshot` |
| 0.9.13 | `Thread.Abort()` and `AbortWorkerThreadsWhenStopping` removed; shutdown is cancellation-only |
| 0.9.19 | .NET Framework 4.8 / .NET Standard 2.0 dropped; dynamic LINQ (`LinqExpressionToRun`) removed; `#if NETFULL` conditionals removed |
| 0.9.30 | Schyntax replaced with cron (Cronos); `IJobSchedule.Previous()` returns `DateTimeOffset?` instead of `DateTimeOffset`; heartbeat/schedule strings now cron format |

**DashboardDocker.md** — content from source code inspection:

- Docker image: `blehnen74/dotnetworkqueue-dashboard` (CHANGELOG 0.9.14)
- Dockerfile: `mcr.microsoft.com/dotnet/aspnet:10.0` base, publishes `DotNetWorkQueue.Dashboard.Ui.dll`, port 8080
- Self-contained mode: UI + API in one process (CHANGELOG 0.9.14)
- `/app/plugins` directory for user POCO assemblies (Dockerfile line 57; `DashboardOptions.AssemblyPaths` from 0.9.15)
- `DashboardConnectionConfig` POCO (from `Configuration/DashboardConnectionConfig.cs`): `Transport` (string), `ConnectionString` (string), `DisplayName` (string), `Queues` (string[])
- `IConfiguration` overload: `AddDotNetWorkQueueDashboard(IServiceCollection, IConfiguration)` in `DashboardExtensions.cs` lines 158-186; reads `Dashboard:Connections[]`, `Dashboard:EnableSwagger`, `Dashboard:ApiKey`, `Dashboard:AssemblyPaths`, `Dashboard:Interceptors`
- Valid transport names: `SqlServer`, `PostgreSql`, `SQLite`, `LiteDb`, `Redis`

**Sidebar** — current state from `_Sidebar.md`:

- Dashboard section exists (lines 19-23) with Configuration, API Reference, Dashboard UI, Dashboard Client
- Migration Guide and Dashboard Docker entries do NOT exist
- Sidebar typos ("Additonal", "Posion") already fixed in previous phases

---

## Tasks

<task id="1" files="MigrationGuide.md" tdd="false">
  <action>
  Create `/mnt/f/git/dotnetworkqueue.wiki/MigrationGuide.md` with the following structure:

  **Title:** `# Migration Guide`

  **Introduction paragraph:** Explain this guide covers breaking changes from version 0.8.0 through 0.9.30, organized chronologically. Users should find their current version and read forward.

  **Section: 0.8.0 -- SQL Client Change**
  - `System.Data.SqlClient` package replaced with `Microsoft.Data.SqlClient`
  - Before/after: NuGet package reference change
  - Connection string impact: mostly compatible, but `Encrypt=True` is now the default in `Microsoft.Data.SqlClient`

  **Section: 0.9.1 -- Metrics Migration**
  - `App.Metrics` replaced with built-in `System.Diagnostics.Metrics`
  - `DotNetWorkQueue.AppMetrics` NuGet package removed
  - Before: `App.Metrics` setup code / After: OpenTelemetry.Metrics exporter setup
  - `SamplingTypes` enum removed from `IMetrics.Histogram()` and `IMetrics.Timer()`
  - `dynamic CollectedMetrics` replaced with typed `MetricsSnapshot GetCollectedMetrics()`
  - Link to [Metrics](https://github.com/blehnen/DotNetWorkQueue/wiki/Metrics) and [Monitoring](https://github.com/blehnen/DotNetWorkQueue/wiki/Monitoring) pages

  **Section: 0.9.13 -- Thread.Abort Removal**
  - `AbortWorkerThreadsWhenStopping` property removed from `IWorkerConfiguration`
  - Worker shutdown now uses `CancellationToken` only (cooperative cancellation)
  - Before: `configuration.Worker.AbortWorkerThreadsWhenStopping = true;` / After: remove the line; use `TimeToWaitForWorkersToCancel` and `TimeToWaitForWorkersToStop` for shutdown timing
  - `Thread.Sleep` replaced with `ManualResetEventSlim` internally
  - Link to [WorkerConfiguration](https://github.com/blehnen/DotNetWorkQueue/wiki/WorkerConfiguration)

  **Section: 0.9.19 -- .NET Framework Drop and Dynamic LINQ Removal**
  - .NET Framework 4.8 and .NET Standard 2.0 targets removed; library now targets .NET 10.0 and .NET 8.0 only
  - Dynamic LINQ expression support (`LinqExpressionToRun` string-based expressions) removed -- was net48-only via JpLabs.DynamicCode
  - Before: `new LinqExpressionToRun("...", new[] { "SomeAssembly.dll" })` / After: use compiled lambda expressions with `ActionMethodReceiver` (link to [ProducerMethod](https://github.com/blehnen/DotNetWorkQueue/wiki/ProducerMethod))
  - `#if NETFULL` / `#if NETSTANDARD2_0` conditional compilation removed from all source files

  **Section: 0.9.30 -- Schyntax to Cron Migration**
  - Schyntax schedule format replaced with standard cron expressions via [Cronos](https://github.com/HangfireIO/Cronos)
  - Both 5-field (`* * * * *`) and 6-field with seconds (`* * * * * *`) supported
  - Before: `"seconds(0/5)"` / After: `"*/5 * * * * *"` (6-field) or `"* * * * *"` (5-field, minute granularity)
  - `IJobSchedule.Previous()` return type changed from `DateTimeOffset` to `DateTimeOffset?` -- callers using `.Previous()` must handle null
  - New `IJobSchedule.Description` property returns human-readable cron description
  - All heartbeat configuration strings now use cron format
  - Link to [Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/Scheduler) and [JobScheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/JobScheduler)

  **Format notes:** Each section should use `##` heading with version number and short description. Before/after code in fenced code blocks with `csharp` language tag. Keep each section concise (5-15 lines of prose + code). No references to Schyntax, dynamic LINQ, or .NET Framework as current features -- they are only mentioned historically as "what to migrate from."
  </action>
  <verify>ls /mnt/f/git/dotnetworkqueue.wiki/MigrationGuide.md && grep -c "cron\|Cronos\|Thread\.Abort\|AbortWorkerThreadsWhenStopping\|net48\|Schyntax\|LINQ.*removed\|LinqExpressionToRun\|Previous()\|Microsoft\.Data\.SqlClient\|App\.Metrics" /mnt/f/git/dotnetworkqueue.wiki/MigrationGuide.md</verify>
  <done>MigrationGuide.md exists. Grep count returns 8+ matches confirming all 5 breaking change sections are covered. Each section has before/after code examples. No section presents removed features as current.</done>
</task>

<task id="2" files="DashboardDocker.md" tdd="false">
  <action>
  Create `/mnt/f/git/dotnetworkqueue.wiki/DashboardDocker.md` with the following structure:

  **Title:** `# Dashboard Docker Deployment`

  **Introduction:** The DotNetWorkQueue Dashboard is available as a pre-built Docker image that runs the API and Blazor Server UI in a single self-contained process.

  **Section: Docker Image**
  - Image: `blehnen74/dotnetworkqueue-dashboard`
  - Base: `mcr.microsoft.com/dotnet/aspnet:10.0`
  - Port: 8080 (set via `ASPNETCORE_URLS=http://+:8080`)
  - Quick start: `docker run -p 8080:8080 blehnen74/dotnetworkqueue-dashboard`

  **Section: Self-Contained Mode**
  - Explain that the Docker image runs `DotNetWorkQueue.Dashboard.Ui.dll` which hosts both the API endpoints and the Blazor Server UI in one ASP.NET Core process
  - No separate API deployment needed when using the Docker image

  **Section: Configuration with appsettings.json**
  - The `IConfiguration` overload `AddDotNetWorkQueueDashboard(IServiceCollection, IConfiguration)` reads from JSON configuration
  - Show `appsettings.json` example with `Dashboard` section:
    ```json
    {
      "Dashboard": {
        "EnableSwagger": true,
        "ApiKey": "",
        "AssemblyPaths": ["/app/plugins"],
        "Connections": [
          {
            "Transport": "SqlServer",
            "ConnectionString": "Server=myserver;Database=mydb;...",
            "DisplayName": "Production SQL",
            "Queues": ["orders", "notifications"]
          }
        ]
      }
    }
    ```
  - Document `DashboardConnectionConfig` POCO properties: `Transport` (string -- valid values: `SqlServer`, `PostgreSql`, `SQLite`, `LiteDb`, `Redis`), `ConnectionString` (string), `DisplayName` (string, optional -- defaults to transport name), `Queues` (string[])
  - Document top-level `Dashboard` properties: `EnableSwagger` (bool, default true), `ApiKey` (string), `AssemblyPaths` (string[])
  - Mount custom config: `docker run -v ./appsettings.json:/app/appsettings.json -p 8080:8080 blehnen74/dotnetworkqueue-dashboard`

  **Section: Plugin Assemblies (/app/plugins)**
  - The dashboard deserializes message bodies for display; it needs your POCO type assemblies to do so
  - The Dockerfile creates `/app/plugins` by default
  - `DashboardOptions.AssemblyPaths` (or `Dashboard:AssemblyPaths` in JSON) tells the dashboard where to scan for DLLs at startup
  - Volume mount: `docker run -v ./my-types:/app/plugins -p 8080:8080 blehnen74/dotnetworkqueue-dashboard`
  - Assemblies are loaded via `Assembly.LoadFrom()` at startup; the dashboard can then deserialize any types defined in those assemblies
  - Alternative: extend the Docker image with a custom Dockerfile that copies your DLLs into `/app/plugins`

  **Section: Security Notes**
  - Reference [DashboardConfiguration](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardConfiguration) for API key setup
  - Reference [DashboardUi](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardUi) for UI authentication
  - Note: production deployments should use HTTPS via a reverse proxy (nginx, Traefik, etc.) since the container serves HTTP on port 8080
  - Link to [DotNetWorkQueue.Samples](https://github.com/blehnen/DotNetWorkQueue.Samples) for a working Docker Compose example if one exists

  **Section: SQLite Native Library**
  - Note that the Docker image includes `libsqlite3-0` and a `libdl.so` symlink for `System.Data.SQLite.Core` compatibility
  - This is handled automatically in the official image; no user action needed unless building a custom image

  **Format notes:** Use `##` headings. Keep code blocks short. Include `> **Note:**` callout for security items.
  </action>
  <verify>ls /mnt/f/git/dotnetworkqueue.wiki/DashboardDocker.md && grep -c "blehnen74\|DashboardConnectionConfig\|IConfiguration\|/app/plugins\|self-contained\|8080" /mnt/f/git/dotnetworkqueue.wiki/DashboardDocker.md</verify>
  <done>DashboardDocker.md exists. Grep count returns 5+ matches confirming Docker image name, DashboardConnectionConfig, IConfiguration overload, /app/plugins, and self-contained mode are all covered. Page includes JSON configuration example and volume mount commands.</done>
</task>

<task id="3" files="_Sidebar.md" tdd="false">
  <action>
  Edit `/mnt/f/git/dotnetworkqueue.wiki/_Sidebar.md` to add two new entries:

  1. **Dashboard Docker** -- add as a new sub-item under the Dashboard section (after "Dashboard Client" on line 23):
     ```
     	* [Dashboard Docker](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardDocker)
     ```

  2. **Migration Guide** -- add as a new top-level entry. Place it after the last "Job Scheduler" sub-item (after line 42, before end of file) as a new numbered item:
     ```
     1. [Migration Guide](https://github.com/blehnen/DotNetWorkQueue/wiki/MigrationGuide)
     ```

  No other sidebar changes needed -- the "Additonal" and "Posion" typos were already fixed in previous phases.
  </action>
  <verify>grep -c "DashboardDocker\|MigrationGuide" /mnt/f/git/dotnetworkqueue.wiki/_Sidebar.md</verify>
  <done>Grep returns 2, confirming both DashboardDocker and MigrationGuide entries are present in the sidebar. DashboardDocker appears under the Dashboard section. MigrationGuide appears as a top-level entry.</done>
</task>
