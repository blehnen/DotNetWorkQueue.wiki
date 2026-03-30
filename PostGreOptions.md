#### Postgre options

The PostgreSQL transport gets its time from the PostgreSQL server, not the application host. If you have consumers on multiple machines, they'll all agree on what time it is.

- **Time source**: PostgreSQL server

Queue feature flags (delayed processing, heartbeat, message expiration, priority, status, etc.) are configured at queue creation time and cannot be changed afterward. See [PostGreQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/PostGreQueueCreationOptions) for the full list of creation-time options.
