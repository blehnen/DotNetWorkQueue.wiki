#### Admin

**Note:** The admin module remains available but has been superseded by the [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard), which provides a full REST interface and optional [web UI](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardUi) for queue monitoring and management.

The basic admin module can be created via the queue container, and provides access to methods to interact with data in the queue itself.

```csharp
 var admin = creator.CreateAdminFunctions(queueConnection);
 var count = admin.Count(null); //obtain current queue count
```


