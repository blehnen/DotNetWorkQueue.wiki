#### Usage

The following queues are available

* [Producer](https://github.com/blehnen/DotNetWorkQueue/wiki/Producer) Add records to a queue
* [Consumer](https://github.com/blehnen/DotNetWorkQueue/wiki/Consumer) Process records in a queue
* [ConsumerAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsync) Process records in a queue; threads can be shared amoong multiple async consumers. Unless you need threads dedicated to particular message types, this is the recommend way to process work.
* [RpcSend](https://github.com/blehnen/DotNetWorkQueue/wiki/RpcSend) Sends a message, and awaits a response
* [RpcConsumer](https://github.com/blehnen/DotNetWorkQueue/wiki/RpcConsumer) Processes records in a queue; sends a response