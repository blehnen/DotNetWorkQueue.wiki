#### Message Interception

Messages can be intercepted after seriaization, but before the transport stores them. This can be used to compress or encrypt messages as needed. The queue will keep track of which messsage interceptors a message used, and re-create them as best it can. In order for that to work

- The queue must be able to create the interceptor class
- Any configuration classes must created and injected into the queue container

There are two built in message interceptors

- Gzip (GZipMessageInterceptor)

This interceptor will use the build in gzip compression class to compress messages after serialization and decompress on dequeue.

- 3DES encryption (TripleDesMessageInterceptor)

This interceptor will encrypt the message after serialization and decrypt on dequeue. This class requries that the configuration module be created and injected into the queue container. The configuration module indicates the key and initalization vector to use. Consumers must use the same key and vector in order to decyrpt the message.  The queue will never save your key; you must provide it on both the producer and consumer.

Message interceptors are ran in the order you provide. So, if you are using both compression and encryption, make sure you specify the compression module first.

###### Registering the interceptors - Producer

```csharp
var queueContainer = new QueueContainer<TTransportInit>(serviceRegister => serviceRegister.RegisterCollection<IMessageInterceptor>(new[]
{
 typeof (GZipMessageInterceptor), //gzip compression
 typeof (TripleDesMessageInterceptor) //encryption
}).Register(() => new TripleDesMessageInterceptorConfiguration((
Convert.FromBase64String("aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa")),
Convert.FromBase64String("aaaaaaaaaaa=")), LifeStyles.Singleton));
```

In the above example, we are

- registering the gzip compression first
- registering the encryption second
- registering the encryption configuration so that we have a key/vector to use

###### Registering the interceptors - Consumer

```csharp
var queueContainer = new QueueContainer<TTransportInit>(
serviceRegister => serviceRegister.Register(() => new TripleDesMessageInterceptorConfiguration((
Convert.FromBase64String("aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa")),
Convert.FromBase64String("aaaaaaaaaaa=")), LifeStyles.Singleton));
```

The consumers only need the configuration. They will re-create the interceptors used by the producers as needed. You may register them just like the producer, but it's not required.

###### Creating your own interceptors

You can create your own message interceptors. Inherit from the IMessageInterceptor interface. Usage is the same as above; however, for the consumer, you may need to inject your custom interceptor to ensure that the queue can create it.

Note that interceptors can opt out of the graph. The Gzip interceptor does this if the message size is less than 150 bytes.