#### Message Interception

Messages can be intercepted after serialization, but before the transport stores them. This can be used to compress or encrypt messages as needed. The queue will keep track of which message interceptors a message used, and re-create them as best it can. In order for that to work

- The queue must be able to create the interceptor class
- Any configuration classes must created and injected into the queue container

There are two built in message interceptors

- Gzip (GZipMessageInterceptor)

This interceptor will use the build in gzip compression class to compress messages after serialization and decompress on dequeue.

- 3DES encryption (TripleDesMessageInterceptor)

This interceptor will encrypt the message after serialization and decrypt on dequeue. This class requires that the configuration module be created and injected into the queue container. The configuration module indicates the key and initialization vector to use. Consumers must use the same key and vector in order to decrypt the message. The queue will never save your key; you must provide it on both the producer and consumer.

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

> **Security warning:** The Base64 strings above are placeholder values only — never use them in production. Generate a cryptographically random key and IV using `RandomNumberGenerator.GetBytes()`. Load keys from environment variables or a secrets manager — never hardcode them in source code. TripleDES is a legacy cipher; consider implementing a custom `IMessageInterceptor` for stronger encryption.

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

> **Note:** The same key management rules apply on the consumer side — see the security warning in the producer section above.

###### Custom interceptor

You can create your own message interceptors by implementing `IMessageInterceptor`. Usage is the same as the built-in interceptors; however, for the consumer you may need to register your custom interceptor explicitly so the queue can resolve it.

```csharp
public interface IMessageInterceptor
{
    // Transforms bytes before storage (serialization path).
    // Return MessageInterceptorResult(output, addToGraph, interceptorType).
    // Set addToGraph = false to opt out (e.g., when compression is not beneficial).
    MessageInterceptorResult MessageToBytes(byte[] input, IReadOnlyDictionary<string, object> headers);

    // Transforms bytes on retrieval (deserialization path).
    byte[] BytesToMessage(byte[] input, IReadOnlyDictionary<string, object> headers);

    // Human-readable name used in logging and diagnostics.
    string DisplayName { get; }

    // Base type used by the queue to re-create the interceptor on the consumer side.
    Type BaseType { get; }
}
```

`MessageInterceptorResult` carries three values:

| Parameter | Type | Purpose |
|---|---|---|
| `output` | `byte[]` | The transformed message bytes |
| `addToGraph` | `bool` | When `true`, the interceptor records itself so consumers can reverse the transformation; set `false` to skip (e.g., the GZip interceptor opts out when the compressed result would be larger than the input) |
| `interceptorType` | `Type` | The interceptor type used for re-creation on the consumer side |

Note that interceptors run in the order they are registered. If both compression and encryption are used, register compression first so it runs before encryption.