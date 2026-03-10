#### Tracing

Tracing is provided by [OpenTelemetry](https://opentelemetry.io/)

###### Usage

You will need to inject your implementation into the queue for tracing to be enabled

See [Sample](https://github.com/blehnen/DotNetWorkQueue.Samples/blob/master/Source/Samples/SampleShared/Injectors.cs) for an example on how to do this, using [Jaeger](https://www.jaegertracing.io/)