#### Tracing

Tracing is provided by [OpenTracing](https://opentracing.io/)

######Usage

You will need to inject your implementation into the queue for tracing to be enabled

**Example using opening tracing jeager implementation**

```csharp
var loggerFactory = new LoggerFactory();

var configuration = new ConfigurationBuilder()
	.AddJsonFile("tracesettings.json")
    .Build()
    .GetSection("Jaeger");

var tracer = Configuration.FromIConfiguration(loggerFactory, configuration).GetTracer();
container.RegisterNonScopedSingleton(tracer);
```

See [Sample](https://github.com/blehnen/DotNetWorkQueue/blob/master/Source/Samples/SampleShared/Injectors.cs)