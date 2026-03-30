#### Postgre options

The PostgreSQL transport obtains the current time from the PostgreSQL server rather than the application host. This ensures consistent time handling across multiple consumers running on different machines.

- **Time source**: PostgreSQL server

Queue feature flags (delayed processing, heartbeat, message expiration, priority, status, etc.) are configured at queue creation time and cannot be changed afterward. See [PostGreQueueCreationOptions](https://github.com/blehnen/DotNetWorkQueue/wiki/PostGreQueueCreationOptions) for the full list of creation-time options.
