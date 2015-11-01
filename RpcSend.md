#### Sending a message and receiving a response

It's possible to use the work queue to perform remote procedure calls. Performance varies; generally speaking, you would be better off using a messaging system that explictly supports this pattern. However, if you need this ability, the work queue does support it.

Here is an example of how to send a request using the SQL server transport. In order for a reply to be received, an [RpcConsumer](https://github.com/blehnen/DotNetWorkQueue/wiki/RpcConsumer) must be running as well.

You would have two message types:

- The message you are sending
- The message you are receiving back

```csharp
using (var queueContainer = new QueueContainer<SqlServerMessageQueueInit>())
{
	using (var rpcSend = queueContainer.CreateRpc<SimpleResponse, SimpleMessage, SqlServerRpcConnection>(
            new SqlServerRpcConnection(sendConnection, sendQueue, receiveConnection, receiveQueue)))
    {
    	rpcSend.Start();
        var response = rpcSend.Send(new SimpleMessage(), TimeSpan.FromSeconds(5));
        if (response.Body == null)
        {
        	//RPC call failed
            //do we have an exception?
            var error =
               response.GetHeader(
                  rpcSend[queueReceive].Configuration.HeaderNames.StandardHeaders.RpcConsumerException);
            if (error != null)
            {
            	//exception occured
            }
            else
           	{
            	//no response, but error was null. Check log file for fatal exception
            }
         }
         else
         {
         	//response received
         }
    }
}
```

You may also send the request via async
```csharp
var response = await rpcSend.SendAsync(new SimpleMessage(), TimeSpan.FromSeconds(5));
```

##### Stopping the queue

To stop the queue, call dispose on it.

```csharp
queue.Dispose();
```

Dispose is a blocking operation.