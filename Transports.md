#### Transports

Transports store the messages sent by producers. Consumers de-queue messages from the transport.

* [SQL Server](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerTransport)

SQL server 2008 or higher should be all that's required.

* [Redis](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisTransport)

This has been tested on

Ubuntu / Redis 3.0.2
Windows Server 2008R2 / Redis 3.0.501

* [SQLite](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteTransport)

The core SQLite C# driver is used; tested on version 1.0.99

#####Potential future transports
* [NSQ](http://nsq.io/)

Have not started investigation.

* [Disque](https://github.com/antirez/disque)

Should match up pretty well; however, waiting for this to move out of alpha before investigating further.
