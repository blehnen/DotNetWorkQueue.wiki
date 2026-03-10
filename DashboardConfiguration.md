#### Dashboard Configuration

##### DashboardOptions

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `EnableSwagger` | bool | `true` | Enables Swagger/OpenAPI UI at `/swagger` |
| `AuthorizationPolicy` | string | `null` | ASP.NET Core authorization policy name applied to all dashboard endpoints |
| `ApiKey` | string | `null` | When set, all endpoints require an `X-Api-Key` header matching this value |

##### Adding connections

Use `AddConnection<TTransportInit>()` to register a transport connection. Each connection requires a connection string and can contain multiple queues.

```csharp
builder.Services.AddDotNetWorkQueueDashboard(options =>
{
    options.AddConnection<SqlServerMessageQueueInit>(
        "Server=myserver;Database=mydb;Trusted_Connection=true;",
        conn =>
        {
            conn.DisplayName = "Production SQL Server";
            conn.AddQueue("OrderQueue");
            conn.AddQueue("NotificationQueue");
        });
});
```

The transport init types are:

| Transport | Init Type |
|-----------|-----------|
| SQL Server | `SqlServerMessageQueueInit` |
| PostgreSQL | `PostgreSqlMessageQueueInit` |
| SQLite | `SqLiteMessageQueueInit` |
| LiteDb | `LiteDbMessageQueueInit` |
| Redis | `RedisQueueInit` |

##### Message interceptors

If your queues use [message interceptors](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageInterception) (compression or encryption), you must register the same interceptors on the dashboard queue so it can decode message bodies.

```csharp
conn.AddQueue("EncryptedQueue", container =>
{
    container.RegisterCollection<IMessageInterceptor>(new[]
    {
        typeof(GZipInterceptor),
        typeof(EncryptionInterceptor)
    });
});
```

Without matching interceptors, message body inspection will return encoded/encrypted data.

##### Authorization

To restrict access to dashboard endpoints, set `AuthorizationPolicy` to the name of a registered ASP.NET Core authorization policy:

```csharp
builder.Services.AddAuthorization(auth =>
{
    auth.AddPolicy("DashboardPolicy", policy =>
        policy.RequireRole("Admin"));
});

builder.Services.AddDotNetWorkQueueDashboard(options =>
{
    options.AuthorizationPolicy = "DashboardPolicy";
});
```

When set, all dashboard controllers require the specified policy. When `null` (default), endpoints are open with no authorization.

##### API key authentication

To secure endpoints with an API key, set the `ApiKey` option:

```csharp
builder.Services.AddDotNetWorkQueueDashboard(options =>
{
    options.ApiKey = "my-secret-key";
});
```

All requests must then include the `X-Api-Key` header with the matching value. When Swagger is enabled and an API key is configured, the Swagger UI will include an API key input field.

##### Error handling

The dashboard includes a global exception filter that maps exceptions to HTTP status codes:

| Exception | HTTP Status |
|-----------|-------------|
| `InvalidOperationException` | 404 Not Found |
| `NotSupportedException` | 501 Not Implemented |
| `ObjectDisposedException` | 503 Service Unavailable |
