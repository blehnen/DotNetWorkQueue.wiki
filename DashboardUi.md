#### Dashboard UI

The Dashboard UI is a Blazor Server app for monitoring and managing queues. It talks to the [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) over HTTP.

##### Features

- Connection and queue overview with message counts by status
- Feature indicators per queue (Status, HeartBeat, Priority, Delayed, Expiration, Routing)
- Paginated message listing with status filtering
- Message detail drawer with body, headers, retry history, and error stack traces
- Edit message bodies
- Requeue individual or all error messages
- Reset individual or all stale messages
- Delete messages and bulk-delete errors
- Active consumer tracking with machine name, PID, and uptime
- Consumer count badges on queue cards
- Scheduled job listing
- Queue configuration display
- Maintenance status display (when host maintenance is enabled)
- Configurable auto-refresh (default 10 seconds)
- Optional login with cookie-based authentication
- Dark theme via MudBlazor
- Message history tab with status filtering, duration display, expandable exceptions, pagination, and purge
- Per-message cancellation button for messages in Processing status (requires in-process consumer)
- Multi-source support: connect to multiple Dashboard API instances from one UI
- Per-source health monitoring with background polling
- Collapsible source panels on the home page with health indicators
- Partial failure resilience: offline sources show warnings without blocking healthy ones

##### Screenshots

The home page shows one row per Dashboard API source, with connection/queue counts at a glance:

![Dashboard home](images/dashboard/dashboard-home.png)

The queue detail page with the History tab shows status counts, feature indicators, and a paginated message history with expandable exception rows for error entries:

![Queue detail with history](images/dashboard/queue-detail.png)

The message detail drawer shows the deserialized POCO body, the headers, and action buttons (delete, reset, cancel):

![Message body deserialization](images/dashboard/message-body.png)

##### Installation

```
Install-Package DotNetWorkQueue.Dashboard.Ui
```

##### Setup

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();
builder.Services.AddMudServices();

// Multi-source configuration is read from appsettings.json (see Configuration below).
// HttpClient instances are created per source automatically.

var app = builder.Build();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
app.Run();
```

> **Note:** Use `https://` in staging and production so that the API key and session cookies are encrypted in transit.

##### Configuration

Configure API sources and optional authentication in `appsettings.json`:

```json
{
  "DashboardApi": {
    "Sources": [
      {
        "Name": "Local",
        "BaseUrl": "http://localhost:5000",
        "ApiKey": ""
      }
    ]
  },
  "DashboardAuth": {
    "Username": "",
    "PasswordHash": ""
  }
}
```

| Setting | Description |
|---------|-------------|
| `DashboardApi:Sources` | Array of Dashboard API sources to connect to |
| `Sources[].Name` | Display name for this source (must be unique, used to derive the URL slug) |
| `Sources[].BaseUrl` | URL of the Dashboard API service |
| `Sources[].ApiKey` | API key sent as `X-Api-Key` header (must match the API's `ApiKey` setting) |
| `DashboardAuth:Username` | Login username (leave empty to disable login) |
| `DashboardAuth:PasswordHash` | SHA256 hash of the login password |

> **Breaking (0.9.31):** The flat `DashboardApi:BaseUrl` / `DashboardApi:ApiKey` format is no longer supported. See the [Migration Guide](https://github.com/blehnen/DotNetWorkQueue/wiki/MigrationGuide#0931----multi-source-dashboard-config) for upgrade steps. If you use the old format, the UI throws an `InvalidOperationException` at startup. The exception includes a migration example.

##### Multi-Source

The UI can connect to multiple Dashboard API instances from a single deployment. Each entry in the `Sources` array gets its own API client and cached health state.

```json
{
  "DashboardApi": {
    "Sources": [
      {
        "Name": "Production",
        "BaseUrl": "https://dashboard-api.prod.example.com",
        "ApiKey": "prod-key"
      },
      {
        "Name": "Staging",
        "BaseUrl": "https://dashboard-api.staging.example.com",
        "ApiKey": "staging-key"
      }
    ]
  }
}
```

The UI converts each source name to a URL slug. It lowercases the name and replaces non-alphanumeric characters with hyphens. All page URLs include a `/source/{slug}` prefix:

| URL | Page |
|-----|------|
| `/` | Home, all sources grouped in collapsible panels |
| `/source/production` | Home filtered to a single source |
| `/source/production/connections/{id}` | Connection detail |
| `/source/production/queues/{id}` | Queue detail |

For single-source deployments, the home page shows a flat connection list without panels.

##### Health Monitoring

The UI polls each source every 30 seconds (5-second timeout per source). The UI caches the health state and shows it on the home page:

- **Healthy**: the API responded successfully.
- **Unhealthy**: the API is unreachable or timed out. The UI shows an error message.

Offline sources show a warning banner without blocking healthy ones. A per-source **Retry** button triggers an immediate re-poll.

##### Generating a password hash

PowerShell:

```powershell
$s = [System.Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($s.ComputeHash([Text.Encoding]::UTF8.GetBytes("yourpassword"))).Replace('-','').ToLower()
```

Bash:

```bash
echo -n 'yourpassword' | sha256sum | cut -d' ' -f1
```

> **Security warning:** SHA256 is a general-purpose digest, not a password hash. It offers no resistance to brute-force attacks. This authentication is intended for internal/intranet tooling. For internet-facing deployments, prefer a proper identity solution configured via `DashboardOptions.AuthorizationPolicy`. If you use the built-in login, choose a long, random password (16+ characters).

##### Authentication

When `DashboardAuth:Username` and `DashboardAuth:PasswordHash` are configured, the UI displays a login page at `/login`. Sessions expire after 8 hours. When both values are empty, the UI does not require a login.

##### Architecture

The UI is a standalone web app that talks to one or more [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) services. You can host UI and API together or separately. The UI never connects to queue databases directly. All access goes through the API.

In self-contained / Docker mode, the in-process API auto-registers as a "Local" source and resolves its own listen address via `IServer`. You do not need to manually add a "Local" entry when the UI and API run in the same process. See [Dashboard Docker Deployment](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardDocker) for details.
