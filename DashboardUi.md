#### Dashboard UI

The Dashboard UI is a Blazor Server application that provides a web interface for monitoring and managing DotNetWorkQueue queues. It connects to the [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) over HTTP.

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

builder.Services.AddHttpClient<IDashboardApiClient, DashboardApiClient>(client =>
{
    client.BaseAddress = new Uri("http://localhost:5000");
});

var app = builder.Build();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
app.Run();
```

> **Note:** Use `https://` in staging and production so that the API key and session cookies are encrypted in transit.

##### Configuration

Configure the API connection and optional authentication in `appsettings.json`:

```json
{
  "DashboardApi": {
    "BaseUrl": "http://localhost:5000",
    "ApiKey": ""
  },
  "DashboardAuth": {
    "Username": "",
    "PasswordHash": ""
  }
}
```

| Setting | Description |
|---------|-------------|
| `DashboardApi:BaseUrl` | URL of the Dashboard API service |
| `DashboardApi:ApiKey` | API key sent as `X-Api-Key` header (must match the API's `ApiKey` setting) |
| `DashboardAuth:Username` | Login username (leave empty to disable login) |
| `DashboardAuth:PasswordHash` | SHA256 hash of the login password |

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

> **Security warning:** SHA256 is a general-purpose digest, not a password hash. It offers no resistance to brute-force attacks. This authentication is intended for internal/intranet tooling. For internet-facing deployments, prefer a proper identity solution configured via `DashboardOptions.AuthorizationPolicy`. If using the built-in login, choose a long, random password (16+ characters).

##### Authentication

When `DashboardAuth:Username` and `DashboardAuth:PasswordHash` are configured, the UI displays a login page at `/login`. Sessions expire after 8 hours. When both values are empty, the UI is accessible without login.

##### Architecture

The Dashboard UI is a standalone web application that communicates with the [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard) service. They can be hosted together or separately. The UI does not connect directly to any queue databases — all data flows through the API.
