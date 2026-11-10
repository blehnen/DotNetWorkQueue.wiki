#### Producer Configuration

Set all configuration settings before you send the first message.

* [Time Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TimeConfiguration)
* [Transport Configuration](https://github.com/blehnen/DotNetWorkQueue/wiki/TransportConfiguration): includes retry delay behavior (`RetryDelayBehavior`), which maps exception types to retry delay sequences
* Policies: Polly-based resilience policies for send operations
* Header Names: well-known header name constants

You set most producer options (delayed processing, message expiration, history tracking) at **queue creation time** through `QueueCreationContainer`, not on the producer runtime configuration. See your transport's Queue Creation Options page for those settings.