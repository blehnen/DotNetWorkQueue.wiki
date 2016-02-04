#### Transports

Transports store the messages sent by producers. Consumers de-queue messages from the transport.

* [SQL Server](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerTransport)

SQL server 2008 or higher should be all that's required.

* [Redis](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisTransport)

Only tested on linux; version 3.0.2

No idea if this will work on the windows version; needs to be tested still to find out.

#####Potential future transports

* [SQLite](http://www.sqlite.org/)

Basic work has been started on a SQLite transport. Consuming and producing messages with multiple readers/writers is working. A fair amount of work remains to get this into a state that is ready for release.

* [NSQ](http://nsq.io/)

Have not started investigation.

* [Disque](https://github.com/antirez/disque)

Should match up pretty well; however, waiting for this to move out of alpha before investigating further.
