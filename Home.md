This is a simple little library built to ensure consistent global error handling, supporting [RFC 7807] in ASP .net core APIs. Want to know why this library exists, and what it tries to solve? See [Embrace Exceptions and Fail Fast][failFast].

# Getting Started
Install the library through the package manager console:
```
PM> Install-Package Sandbranch.Extensions.ExceptionHandling
```

Then [register exception handlers][registerExceptionHandlers] through Startup.ConfigureServices:
```csharp
// Adds all non-abstract classes implementing IExceptionHandler<TException>
// in the current assembly.
services.AddExceptionHandlers();

// OR

// Adds all non-abstract classes implementing IExceptionHandler<TException>
// in the target assembly. You can add multiple target assemblies. 
services.AddExceptionHandlers(typeof(ExceptionHandler).Assembly);

// OR

// Manually add exception handlers by type. You can add multiple types.
services.AddExceptionHandlersByTypes(typeof(ExceptionHandler));
```

Next add the [exception handler middleware][exceptionHandlerMiddleware] through Startup.Configure:
```csharp
app.UseExceptionHandlerMiddleware();
```

Finally create your [exception handlers][exceptionHandlers] by implementing [`IExceptionHandler<TException>`][IExceptionHandler]:
```csharp
public class ExceptionHandler : IExceptionHandler<Exception>
{
    public Task<ProblemDetails> Handle(Exception exception, ExceptionHandlerContext context)
    {
        return Task.FromResult(new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An unexpected error occurred.",
            Detail = "Something went wrong during the request. Please contact " +
                     "system administrators with the Instance value.",
            Instance = context.TraceId
        });
    }
}
```

Alternatively you can create an exception handler by inheriting [`AbstractLoggerExceptionHandler<TSelf, TException>`][AbstractLoggerExceptionHandler] like so:

```csharp
public class ExceptionHandler : AbstractLoggerExceptionHandler<ExceptionHandler, Exception>
{
    public ExceptionHandler(ILogger<ExceptionHandler> logger) : base(logger)
    {
    }

    public override Task<ProblemDetails> Handle(Exception exception, ExceptionHandlerContext context)
    {
        return Task.FromResult(new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An unexpected error occurred.",
            Detail = "Something went wrong during the request. Please contact " +
                     "system administrators with the Instance value.",
            Instance = context.TraceId
        });
    }
}
```
## Optional
Configure invalid model state response to adhere to [RFC 7807] by using [ConfigureInvalidModelStateResponse] through Startup.ConfigureServices:

```csharp
services.ConfigureInvalidModelStateResponse();
```

<!-- # Wiki contents

To get an understanding why this library exists, and what it tries to solve, read [Embrace Exceptions and Fail Fast][failFast]. 

More interested in its internal rules, how it decides which `ExceptioHandler` to use, or what it does when an `ExceptionHandler` itself throws an exception? Read all about it at [Under the hood](https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/3.-Under-the-hood).

Want to get an introduction to .nets exception hierarchy, and a possible way to extend it with your own exceptions? Go to [Exception Hierarchy](https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/4.-Exception-Hierarchy). -->


<!-- Links -->
[registerExceptionHandlers]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Register-exception-handlers
[exceptionHandlerMiddleware]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Exception-handler-middleware
[exceptionHandlers]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Exception-handlers
[configureInvalidModelStateResponse]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Misc#configureInvalidModelStateResponse
[failFast]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Embrace-Exceptions-and-Fail-Fast
[AbstractLoggerExceptionHandler]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Exception-handlers#AbstractLoggerExceptionHandler
[IExceptionHandler]: https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Exception-handlers#IExceptionHandler
[RFC 7807]: https://tools.ietf.org/html/rfc7807
