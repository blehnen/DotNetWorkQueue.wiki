#### Transports

Transports store the messages sent by producers. Consumers de-queue messages from the transport.

* [SQL Server](https://github.com/blehnen/DotNetWorkQueue/wiki/SqlServerTransport)

SQL server 2008 or higher should be all that's required.

* [Redis](https://github.com/blehnen/DotNetWorkQueue/wiki/RedisTransport)

Only tested on linux; version 3.0.2

No idea if this will work on the windows version; needs to be tested still to find out.

#####Potential future transports

* [LMDB](http://symas.com/mdb/)

Was able to get a producer/consumer up and running; however, running into numerous issues. The queue requires writes in order to de-queue; LMDB works best with write-once, read-many. The queue however needs to write-many, read-once, write- more. That's not working out so well so far.

Will need to consider another canidate for a presient, but serverless transport. SQLite may be an option, but last I checked, write transactions block all other transaction; that won't perform well.  However, for an 'offline' queue, that might be acceptable.

* [NSQ](http://nsq.io/)

Have not started investigation.

* [Disque](https://github.com/antirez/disque)

Should match up pretty well; however, waiting for this to move out of alpha before investigating further.
