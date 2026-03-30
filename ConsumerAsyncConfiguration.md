#### Consumer Async Configuration

All configuration settings should be set before starting the queue.

* [Time Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TimeConfiguration)
* [Worker Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/WorkerConfiguration)
* [HeartBeat Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/HeartBeatConfiguration)
* [Message Expiration Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageExpirationConfiguration)
* [Transport Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TransportConfiguration)
* [Task Scheduler Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TaskSchedulerConfiguration)
* [Message History](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageHistory)
* Message Error Configuration — controls automatic removal of messages in an error status (`Enabled`, `MessageAge` to set how old an error message must be before deletion, `MonitorTime` to set how often the queue checks; defaults: enabled, 30-day age, checked daily)
