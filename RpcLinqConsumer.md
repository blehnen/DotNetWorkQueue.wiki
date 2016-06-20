#### RPC - Consuming Linq statements

The Linq consumer queues have built in support for generating Linq statement replies.

[ConsumerLinq](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerLinq)

You just need to point at the correct queue. No explict handling of RPC is needed. The following shows how to generate replies for the example listed in [RpcLinqSend](https://github.com/blehnen/DotNetWorkQueue/wiki/RpcLinqLinqSend)

```csharp
 static void Main(string[] args)
        {
            var connectionString = "192.168.0.212";
            var queueName = "testingS";

            using (var schedulerContainer = new SchedulerContainer())
            {
                using (var scheduler = schedulerContainer.CreateTaskScheduler())
                {
                    scheduler.Configuration.MaximumThreads = 8;
                    scheduler.Configuration.MinimumThreads = 0;
                    var factory = schedulerContainer.CreateTaskFactory(scheduler);
                    scheduler.Start();
                    using (var queueContainer = new QueueContainer<RedisQueueInit>())
                    {
                        using (
                        var queue = queueContainer.CreateConsumerMethodQueueScheduler(queueName, connectionString, factory)
                         )
                        {
                            queue.Start();
                            Console.WriteLine("Processing messages - press any key to stop");
                            Console.ReadKey((true));
                        }
                    }
                }
            }
        }
```