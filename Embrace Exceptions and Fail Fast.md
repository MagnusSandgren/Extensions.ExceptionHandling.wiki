# The Example

Consider this code:

```csharp
public class PersonService
{
    private readonly PersonRepository _repo;

    public PersonService(PersonRepository repo)
    {
        _repo = repo;
    }

    public async Task CreatePerson(PersonDto personDto)
    {
      var person = new Person
        {
            Name = personDto.Name,
            Age = personDto.Age
        };

        await _repo.StorePersonAsync(person);
    }
}
```

Chances are that you've seen something like this before. You have a service with some dependency that exposes some functionality. If you've been in the game for a little while you may also see the pitfalls in this code. Do you see it? 

What happens when `PersonService` is instantiated with `null` as `repo`? Well, the instance is useless. Calling `CreatePerson` will throw a `NullReferenceException` when attempting to use `_repo`. Say that the instance is instantiated correctly with its `PersonRepository` populated, but someone decides to send `null` as `personDto` into `CreatePerson`. Then what? Another `NullReferenceException` occurs, this time when trying to access `personDto.Name`. 

Is it wrong that this code throws exceptions? Well, no. Someone has been using the `PersonService` wrong, and needs to be punished by getting an exception thrown in their face. But then, "where are the pitfalls", you may ask. Well, for one we should strive to never let a `NullReferenceException` occur. What's more, we should have **failed sooner**. 

But let me get back to that in a bit. Let's analyze why `NullReferenceExceptions` are bad, m'kay? One word, uninformative:

>System.NullReferenceException: 'Object reference not set to an instance of an object.'

What object, where? True, you get a call stack, but that just points you to the general area where the exception occurred. Given that you could reproduce the exception consistently, it would still be a pain to locate the culprit. Of course, if you were in a local debug session you would just instruct your IDE to break when exceptions are thrown. But I am talking about the real world, when your code runs in some hostile environment full of users with a serious issue of PEBCAK, bending your code in ways it never was designed to bend, where you cannot inject your debugging probes, and all you have to rely on is the log that Bob sent you at 2am demanding a hotfix ASAP. Wouldn't it be nice if you got something along the lines: 

>Dear idiot, 
>
>You forgot to send the person I should save as the `personDto` parameter in the `CreatePerson` function. Please fix this so we can remain friends.
>
>Best regards `PersonService`

:point_up: A little verbose and sassy, but you get the point. Now you know exactly what to do to fix your mistake, without having to analyze where the `NullReferenceException` occurred through tedious trial and error while Bob is breathing down your neck. 

You may be asking yourself: "Are you suggesting that I throw my own exceptions?". Yes! You cannot make a system that accounts for every possible outcome or error, so don't. **Embrace exceptions**. Which brings me to my second, and most important point: **fail fast**. 

As creators of the `PersonService` we know exactly how it *should* work. We know that the instance is useless, and essentially a ticking bomb, when it gets `null` as its `repo` constructor argument. We also know that when the `CreatePerson` function receives `null` as its `personDto` argument that the function will fail at some point. So why allow the program to continue? Why not be proactive and take control of our program flow?

Let's make some adjustments to the code: 

```csharp
public class PersonService
{
    private readonly PersonRepository _repo;

    public PersonService(PersonRepository repo)
    {
        _repo = repo ?? throw new ArgumentNullException(nameof(repo));
    }

    public async Task CreatePerson(PersonDto personDto)
    {
        if (personDto == null)
        {
            throw new ArgumentNullException(nameof(personDto));
        }

        var person = new Person
        {
            Name = personDto.Name,
            Age = personDto.Age
        };

        await _repo.StorePersonAsync(person);
    }
}
```

Say hello to `ArgumentNullException` and guard clauses. The code that validates your method’s inputs is called a Guard Clause. The `if` in `CreatePerson` and null-collation (??) in the constructor is the guard clauses in our example. Not only does it state the preconditions of our code, thereby making it more understandable. It also protects us form unexpected behaviors and bugs. 

We are failing fast, not allowing armed bombs to live on in our system, which is good. We are stating our preconditions which makes the code understandable for yourself and your team. But we are still throwing an exception. Not a `NullReferenceException` but a `ArgumentNullException` with `nameof(personDto)`. How is this any better? Let us look at the exception message when attempting to send `null` to `CreatePerson`:

>System.ArgumentNullException: 'Value cannot be null.
Parameter name: personDto'

Combined with the call stack, you know exactly what's wrong and what you need to do to fix it. Much better! And bonus: it's not as sassy and verbose as our exception draft! :smile:

Now our code **embraces exceptions** and **fails fast**. It still punishes the developer that used our `PersonService` wrong, but it does so right away and with an exception that states exactly what went wrong.

# Vigilance is key

The example just focused on what would happen when `null` was sent to a context that did not expect it. There are a lot more to fast failing code. Whenever I create a piece of code, I always ask myself three questions: 

1. How can this code fail?
2. How can I be proactive about it?
3. What information do I need to identify the issue if it ever occurs?

Our code could fail with `NullReferenceException`, we could be proactive about it by introducing guard clauses, and `ArgumentNullException` gives us exactly the information we need to correct the issue should it ever arise. 

Let me be clear, if a piece of code were to break any of the system rules, that piece of code would in effect fail what it was intended to do. So, there is more to failing fast than blocking the built-in language exceptions.

What if `personDto.age` was a negative number? It won’t throw an exception out of the box as our example would throw a `NullReferenceException`, but should we allow it? How could we address it? The system could be self-correcting by doing something like `Age = Math.Max(0, personDto.Age)`. In some contexts, it may be ok that your system would self-correct, in others not. Maybe self-correcting would just help to cover up a severe bug that should be addressed. In that case the right cause of action might be to stop the program flow by throwing an error. Or maybe it's ok that the age can be negative? Sadly, there is no silver bullet. It all depends on the rules of the system, what context you are in, and how you decide to design it. 

But what about question 3: "What information do I need to identify the issue if it ever occurs?". Here is where different exception types come in. Understanding the exception tree, what exceptions exists, when they are intended to be used, and how to extend with custom exceptions is essential. Not only to get the necessary information, but also to perform good exception handing. See [Exception Hierarchy](https://github.com/sandbranch/Extensions.ExceptionHandling/wiki/Exception-Hierarchy).

# Next steps

Now that we have embraced exceptions, and our code is adhering to the fail fast principle, we potentially have a bunch of exceptions flowing up our call stack that we need to address. Enter exception handing. I've seen a lot of different approaches for handing the not-so-happy execution paths out there in the wild. Some more successful than others. Sadly, one I've seen far too often is the infamous try-catch-swallow:

```csharp
try
{
    DoSomeWork();
}
catch (Exception)
{
    // Nom-nom!
}
```

:point_up: It's the mother of all exception handling no-no's! Valuable information that can be used to diagnose your system is lost to the void. Potentially resulting in hours upon hours of work to figure out why your system is behaving unexpectedly. 

There are two things that should be done during exception handling:

1. Log it 
2. Move on

Today, with tools like Application Insights, logging is easy. It is the moving on part that can be tricky. How you should move on all depends on the systems architecture and rules. 

In my personal experience, the best approach is to do global exception handling by allowing exceptions to bubble all the way to the top before handling them. One try-catch block to rule them all, if you will. In ASP .net core, global exception handling requires some setup, but is essentially easy. You create an exception handling [middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/write?view=aspnetcore-2.2) like so:

```csharp
internal sealed class ExceptionHandlerMiddleware
{
    private readonly RequestDelegate _next;

    public ExceptionHandlerMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task Invoke(HttpContext httpContext)
    {
        try
        {
            await _next(httpContext);
        }
        catch (Exception exception)
        {
            // TODO: Log the exception
            
            // Give the consumer of the API a response
            httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;
            httpContext.Response.ContentType = "text/plain";
            await httpContext.Response.WriteAsync("Something went wrong.");
        }
    }
}
```

Add it to the top of the pipeline by adding `app.UseMiddleware<ExceptionHandlerMiddleware>();` to the `Configure` method in `Startup`. Now all exceptions will bubble up and be handled by the catch block in the code above. By using dependency injection, you can depend on your favorite logging framework to log your exception, and finally use the `HttpContext` to write some error message to your API consumers. 

Congratulations! You are failing fast, embracing exceptions, and handing those exceptions! 

But... What about when you want to do something else? Say you have created a `DomainException` that is to be thrown when requests syntax and semantic are correct, but some business logic deep down was violated. An error like that should not result in a 500 internal server error. After all, it's not the servers fault that the request failed. It was the consumers fault as they were the one to send a request that would violate the systems rules. So, the API should return in a 4** code of some kind. Maybe a 422 unpossessable entity. 

So how should you code it? You could add another catch block, but that would violate SOLIDs open-closed principle. With time, more use-cases could pile up as more exception types would need to be addressed differently. Thus, the code could get awfully crowded. What’s more, the different use-cases could end up returning different error formats to your consumers, making it harder for them to integrate with your API. 

This library was made to address these issues by
- Reducing setup time
- 



reducing the time configure and extend global exception handling, while forcing the developer to adhere to [RFC 7807](https://tools.ietf.org/html/rfc7807) ensuring the same error format for all failed requests.
