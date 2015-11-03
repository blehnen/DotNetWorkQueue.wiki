#### Logging

Internally, [LibLog](https://github.com/damianh/LibLog) is used to provide logging.

######Debug mode

A console logger is created by default. To change this, see 'Explictly assigning the log library' below.

######Release mode

No logger is explictly created. However, LibLog will pick up any supported logger you create automagicly.

Here is a serilog example
```csharp
var log = new LoggerConfiguration()
	.WriteTo.ColoredConsole(outputTemplate: "{Timestamp:HH:mm} [{Level}] ({Name:l}) {Message}{NewLine}{Exception}")
   .CreateLogger();

Log.Logger = log;
```

LibLog will automaticly detect and assign the logger internally - you don't need to explictly set it on the container or queue.

######Explictly assigning the log library

You can inject a log class into the library. This may be needed if you need a different logger when running in debug mode, or if you want to use a logging library that liblog does not support out of the box.

```csharp
ILogProvider logProvider = new LibLogLoggingProvider();
var queueContainer = new QueueContainer<TTransportInit>(serviceRegister => serviceRegister.Register(() => logProvider, LifeStyles.Singleton);
```

The above code will inject the object 'logProvider' into the queue container. All queues created from the container will use the overridden log provider for logging.

The integration tests uses a custom log provider to log errors - it can be found [Here](https://github.com/blehnen/DotNetWorkQueue/blob/master/Source/DotNetWorkQueue.IntegrationTests.Shared/LoggerShared.cs)
