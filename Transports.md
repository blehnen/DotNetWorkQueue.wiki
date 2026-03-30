#### Transports



Transports store the messages sent by producers. Consumers de-queue messages from the transport.



* [SQL Server](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerTransport)



SQL Server 2014 or higher is required (via Microsoft.Data.SqlClient).



* [Redis](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisTransport)



This transport uses StackExchange.Redis.



* [SQLite](https://github.com/blehnen/DotNetWorkQueue/wiki/SQLiteTransport)


The core SQLite C# driver is used; tested on version 1.0.119


* [Postgre](https://github.com/blehnen/DotNetWorkQueue/wiki/PostGreTransport)

Postgre 9.5+ is required. Tested on windows.

* [LiteDb](https://github.com/blehnen/DotNetWorkQueue/wiki/LiteDbTransport)

LiteDb 5.0+ is required. Tested on windows.
##### Potential future transports

* [NSQ](http://nsq.io/)


Have not started investigation.


* [Disque](https://github.com/antirez/disque)


A proof of concept has been created; however, a .net async client is required for full implementation and one does not yet exist.

