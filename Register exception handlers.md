There are three ways to register exception handlers in `Startup.ConfigureServices`:

```csharp
// Alternative 1
services.AddExceptionHandlers();

// Alternative 2
services.AddExceptionHandlers(typeof(ExceptionHandler).Assembly);

// Alternative 3
services.AddExceptionHandlersByTypes(typeof(ExceptionHandler));
```

**Alternative 1** uses reflection to find, and add all non-abstract classes implementing `IExceptionHandler<TException>` from the current assembly to the IOC container. Should you have all your exception handlers in the same assembly as you api, this is by far the easiest way to add the handlers. 

**Alternative 2** is in fact the same method as alternative 1 and does the same thing, except you manually target the assemblies to search for exception handlers. In other words, if you do not send any assemblies as an argument, the method assumes you only want to target the current assembly. If you on the other hand target specific assemblies, it does not make that assumption. If you want the library to find exception handlers both in your api assembly as well as others of your choice you can do it by using `Assembly.GetExecutingAssembly()` like this:

```csharp
services.AddExceptionHandlers(
  Assembly.GetExecutingAssembly(),
  typeof(ExceptionHandler).Assembly
);
```

You can add as many assemblies as you want.

**Alternative 3** gives you the opertunity to manually add exception handlers by type. You can add as many types as you want.

Though it is posible, it is **reccomended to only use one call to register the exception handlers**. See [Validation](#Validation). 

# Validation
Both `AddExceptionHandlers` and `AddExceptionHandlersByTypes` ensures **no duplicate handlers for a specific exception type**. That is, if two exception handlers targeting, say `Exception` (`IExceptionHandler<Exception>`), or `ApplicationException` (`IExceptionHandler<ApplicationException>`), is attempted registered to the IOC container, an `InvalidOperationException` would be thrown. This is to ensure no anbiguity on which exception handler would handle a specific exception type. Please note that it is able to do this validation by comparing the services already registered on the IOC container with the incoming exception handlers. Each call to either `AddExceptionHandlers` and `AddExceptionHandlersByTypes` will perform this validation. Therefore it is **reccomended to only use one call to register the exception handlers** to minimize the need to iterate through the registered services. 

In addition to ensuring no duplicate handlers, `AddExceptionHandlersByTypes` will validate that the types it recieves actually implements `IExceptionHandler<TException`. If not, a `InvalidOperationException` will be thrown.

Sending `null` as argument to either `AddExceptionHandlers` or `AddExceptionHandlersByTypes` is ignored.
