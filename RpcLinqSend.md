#### Sending a linq function and receving a response

It's possible to use the work queue to perform remote procedure calls. Performance varies; generally speaking, you would be better off using a messaging system that explictly supports this pattern. However, if you need this ability, the work queue does support it.

Here is an example of how to send a request using the Redis transport. In order for a reply to be received, an [RpcLinqConsumer](https://github.com/blehnen/DotNetWorkQueue/wiki/RpcLinqConsumer) must be running as well.

```csharp
static void Main(string[] args)
{
	var sendConnection = "192.168.0.212";
    var sendQueue = "testingS";

    using (var queueContainer = new QueueContainer<RedisQueueInit>())
    {
    	using (var rpcSend = queueContainer.CreateMethodRpc<RedisQueueRpcConnection>(
       		new RedisQueueRpcConnection(sendConnection, sendQueue)))
        {
        	rpcSend.Start();
            var keepRunning = true;
            while (keepRunning)
            {
            	Console.WriteLine(@"a) Send Request
q) Quit");
                var key = char.ToLower(Console.ReadKey(true).KeyChar);
                switch (key)
                {
                	case 'a':
                        try
                        {
                            Send(rpcSend);
                        }
                        catch (Exception error)
                        {
                            Console.WriteLine(error);
                        }
                        break;
                    case 'q':
                        Console.WriteLine("Quitting");
                        keepRunning = false;
                        break;
                 }
             }
       }
   }
}

 private static void Send(IRpcMethodQueue rpcSend)
        {
            try
            {
                //request the current tick count from the server
                var message = rpcSend.Send((m, w) => DateTime.UtcNow.Ticks, TimeSpan.FromSeconds(5));
                if (message == null)
                {
                    throw new DotNetWorkQueueException("The response timed out");
                }

                if (message.Body == null)
                { //RPC call failed
                  //do we have an exception?
                    var error =
                        message.GetHeader(rpcSend.Configuration.HeaderNames.StandardHeaders.RpcConsumerException);
                    if (error != null)
                    {
                        throw new DotNetWorkQueueException("The consumer encountered an error trying to process our request");
                    }
                    throw new DotNetWorkQueueException("A null reply was received, but no error information was found. Examine the log to see if additional information can be found");
                }
                if (message.Body is long) //verify type 
                {
                    Console.WriteLine(message.Body);
                }
            }
            catch (TimeoutException)
            {
                throw new DotNetWorkQueueException("The request has timed out");
            }
        }

```

##### Stopping the queue

To stop the queue, call dispose on it.

```csharp
rpcSend.Dispose();
```

Dispose is a blocking operation.