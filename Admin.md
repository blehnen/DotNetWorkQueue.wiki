#### Admin

**Note:** The admin module remains available but has been superseded by the [Dashboard API](https://github.com/blehnen/DotNetWorkQueue/wiki/Dashboard), which provides a full REST interface and optional [web UI](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardUi) for queue monitoring and management.

The basic admin module can be created via the queue container, and provides access to methods to interact with data in the queue itself.

```csharp
using (var admin = queueContainer.CreateAdminApi())
{
    // Register one or more queue connections; each returns a Guid identifier
    var id = admin.AddQueueConnection(queueContainer, queueConnection);

    // Count messages — pass null for all statuses, or filter by QueueStatusAdmin
    var total      = admin.Count(id, null);                               // all messages
    var waiting    = admin.Count(id, QueueStatusAdmin.Waiting);           // waiting only
    var processing = admin.Count(id, QueueStatusAdmin.Processing);        // processing only
}
```

`QueueStatusAdmin` values allow you to narrow the count to a specific message state. Passing `null` returns the total across all states.


