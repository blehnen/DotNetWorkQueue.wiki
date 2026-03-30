#### Usage

The following queues are available

* [Producer](https://github.com/blehnen/DotNetWorkQueue/wiki/Producer) Add records to a queue
* [ProducerLinq](https://github.com/blehnen/DotNetWorkQueue/wiki/ProducerLinq) Add records to a queue using a Linq expression
* [Consumer](https://github.com/blehnen/DotNetWorkQueue/wiki/Consumer) Process records in a queue
* [ConsumerAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsync) Process records in a queue; threads can be shared among multiple async consumers. Unless you need threads dedicated to particular message types, this is the recommended way to process work.
* [ConsumerLinq](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerLinq) Process records in a queue using a Linq expression
* [ConsumerLinqAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerLinqAsync) Process records in a queue using a Linq expression with async support
* [ConsumerAsyncWorkGroup](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsyncWorkGroup) Process records using multiple async consumers with dedicated thread groups
* [Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/Scheduler) Schedule recurring jobs using Schyntax expressions