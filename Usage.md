#### Usage

The following queues are available

**Producers**

* [Producer](https://github.com/blehnen/DotNetWorkQueue/wiki/Producer) -- Send typed messages to a queue
* [ProducerMethod](https://github.com/blehnen/DotNetWorkQueue/wiki/ProducerMethod) -- Send lambda expressions to a queue for remote execution

**Consumers**

* [Consumer](https://github.com/blehnen/DotNetWorkQueue/wiki/Consumer) -- Process messages using dedicated worker threads
* [ConsumerAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsync) -- Process messages using a shared thread pool via the task scheduler
* [ConsumerMethod](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethod) -- Process lambda expressions using dedicated worker threads
* [ConsumerMethodAsync](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethodAsync) -- Process lambda expressions using a shared thread pool via the task scheduler

**Advanced**

* [ConsumerAsyncWorkGroup](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerAsyncWorkGroup) -- Limit thread usage per queue within the task scheduler
* [Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/Scheduler) -- Schedule recurring jobs using cron expressions
