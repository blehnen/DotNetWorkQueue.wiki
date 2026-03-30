#### Introduction

This library was created to handle distributed work. It was also created due to a specific requirement; the only service guaranteed to be available was Microsoft SQL server.

A redis transport was added afterwards. Lua scripting is used to handle the operations. A SQLite transport was added in 2016.

The following features are available. Transports may also support additional features. Note that some features depend on how you have configured the transport. For instance, if Redis crashes, you may lose messages not yet committed to disk.

1) Durable. When sending a message, once you receive the ack, the transport has acknowledged receipt of the message.

2) 'At least once' delivery. Work will be delivered at least once. You may receive duplicate messages depending on various factors. For instance, if a network partition occurs right before a message is completed, that message may be delivered again. You should consider this when implementing message processing logic.

3) Heartbeat - Work held by failed workers can be picked up by other workers.

4) Expiration - Work can be expired; it will not be sent to a worker.

5) Delay - work can be delayed. Depending on the transport, the delay may be approximate.

6) Message history — opt-in lifecycle tracking (enqueue, processing, complete, error, expire) with configurable retention and dashboard integration.

7) Per-message cancellation — cooperative cancellation of running messages via the dashboard or programmatically.

8) Message ID logging scope — MessageId and CorrelationId are automatically pushed into ILogger scope during handler execution for structured log correlation.

9) Message interception — compress or encrypt messages in transit via pluggable interceptors. See [MessageInterception](https://github.com/blehnen/DotNetWorkQueue/wiki/MessageInterception).

10) Job scheduler — schedule recurring work using Schyntax expressions with redundancy support. See [Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/Scheduler).

11) Dashboard — monitor and manage queues via a REST API and Blazor Server UI. See [DashboardApi](https://github.com/blehnen/DotNetWorkQueue/wiki/DashboardApi).

12) Maintenance mode — run maintenance monitors independently of consumers. See [MaintenanceMode](https://github.com/blehnen/DotNetWorkQueue/wiki/MaintenanceMode).

13) Transports — SQL Server, Redis, PostgreSQL, SQLite, LiteDB, and in-memory backends.

#### License

Copyright © 2016-2026 Brian Lehnen

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Lesser General Public License as published by
the Free Software Foundation, either version 2.1 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License
along with this program.  If not, see [http://www.gnu.org/licenses/](http://www.gnu.org/licenses).