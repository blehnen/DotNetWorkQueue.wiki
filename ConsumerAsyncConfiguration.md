#### Consumer Async Configuration

Set all configuration settings before you start the queue.

* [Time Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TimeConfiguration)
* [Worker Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/WorkerConfiguration)
* [HeartBeat Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/HeartBeatConfiguration)
* [Message Expiration Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageExpirationConfiguration)
* [Transport Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TransportConfiguration)
* [Task Scheduler Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TaskSchedulerConfiguration)
* [Message History](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageHistory): you enable message history at queue creation time (`EnableHistory = true`), not at consumer runtime
* Message Error Configuration: controls automatic removal of messages in error status. The settings are `Enabled`, `MessageAge` (how old an error message must be before deletion) and `MonitorTime` (how often the queue checks). The defaults are: enabled, 30-day age, checked daily.
