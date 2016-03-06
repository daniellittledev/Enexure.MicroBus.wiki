The Interceptors are a fundamental concept in MicroBus that allows you to easily tackle cross cutting concerns within an application. An interceptor implements the `IInterceptor` interface required you to implements the Handle method. This method takes the next Interceptor in the chain as well as the message as inputs and asynchronously returns a collection of results. 

A typical implementation does the following:

1. Process the incoming message.
2. Call `next.Handle` to send the request to the inner handler.
3. The inner handler (asynchronously) returns a result.
4. Process the result and return it to the caller.

Here's an example of what that looks like in code.

    public class SomeInterceptor : IInterceptor
    {
        public async Task<IReadOnlyCollection<object>> Handle(IInterceptorChain next, object message)
        {
            // Process message
            var result = await next.Handle(message);
            // Process result
            return result;
        }
    }

If an returns without calling the next handler, the message skips the remainder of the pipeline. This can be useful for an interceptor that performs validation.

Another common use case for interceptors is for handling database transactions or the Unit of Work.

    public class UnitOfWorkInterceptor : IInterceptor
    {
        public async Task<IReadOnlyCollection<object>> Handle(IInterceptorChain next, object message)
        {
            using (var transaction = unitOfWork.Begin()) {
                return await next.Handle(message);
            }
        }
    }

Now that we have all our Interceptors declared it's time to register them to MicroBus. For this we use the generic `RegisterInterceptor` method.

    busBuilder.RegisterInterceptor<UnitOfWorkInterceptor>();

If multiple interceptors are registers they will execute in the order they appear. So the first Interceptor registered will be the first to process a message and the last to process the result.
