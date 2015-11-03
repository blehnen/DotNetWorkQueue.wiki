#### Metrics

Metrics are provided via [Metrics.net](https://github.com/etishor/Metrics.NET). This is provided via a seperate assembly - DotNetWorkQueue.Metrics.Net

######Usage

Add a reference to both DotNetWorkQueue.Metrics.Net and Metrics.net. You'll need to create an instance, and inject it into the queue container. Each queue will then report metrics to this instance of metrics.net.  You may share the same instance of metrics.net among any number of containers/queues.

```csharp
using (var metrics = new Net.Metrics("prefix." + queueName))
{
	//Set metrics.net configuration options here

	using (var queueContainer = new QueueContainer<InitModule>(
    	serviceRegister =>
                        serviceRegister.Register<IMetrics>(() => metrics, 				LifeStyles.Singleton))
	{
		using (var queue = queueContainer.CreateProducer<YourMessageClass>				(queueName, connectionString))
		{
			...
		}
	}
}
```

The above code creates a new meterics.net module and injects it into the queue container. Any queue created from this container will report metrics to this instance.