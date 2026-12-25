# Topic 32 – CancellationToken in C#

## What is cancellation?
Cancellation lets a caller request that an operation stop before completion. .NET commonly uses cooperative cancellation: the operation observes a token and responds. Cancellation does not forcibly terminate a thread.

## CancellationTokenSource and CancellationToken
- `CancellationTokenSource` controls and signals cancellation.
- `CancellationToken` is passed to operations so they can observe the request.

```csharp
using var cts = new CancellationTokenSource();
CancellationToken token = cts.Token;
cts.Cancel();
```

## Cancellation-aware method
```csharp
public static async Task ProcessAsync(CancellationToken token)
{
    for (int i = 0; i < 10; i++)
    {
        token.ThrowIfCancellationRequested();
        await Task.Delay(500, token);
    }
}
```

## Handling cancellation
```csharp
using var cts = new CancellationTokenSource();
cts.CancelAfter(TimeSpan.FromSeconds(2));
try
{
    await ProcessAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Cancelled");
}
```
Cancellation commonly results in `OperationCanceledException` or derived `TaskCanceledException`.

## ASP.NET Core
An action can accept a `CancellationToken`, commonly associated with `HttpContext.RequestAborted`.

```csharp
[HttpGet]
public async Task<IActionResult> GetStudents(CancellationToken token)
{
    var students = await _db.Students.ToListAsync(token);
    return Ok(students);
}
```
Pass the token through controller, service, and repository layers to supported async operations.

## Linked tokens and timeouts
```csharp
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));
using var linked = CancellationTokenSource.CreateLinkedTokenSource(
    requestToken, timeout.Token);
await SomeOperationAsync(linked.Token);
```

## Best practices
- Pass tokens through async call chains.
- Check cancellation at sensible boundaries in CPU-bound loops.
- Use APIs that accept tokens.
- Do not swallow cancellation as ordinary success.
- Dispose token sources when finished.

## Interview questions
**Q1. What is CancellationToken?** It is a value passed to an operation so it can observe a cancellation request. It supports cooperative cancellation and does not forcibly terminate a thread.

**Q2. CancellationToken vs CancellationTokenSource?** The token is observed by operations. The source requests cancellation and creates the token.

**Q3. How is cancellation used in ASP.NET Core?** An action accepts a token commonly associated with RequestAborted. Pass it to EF Core and other asynchronous operations so work can stop when a request is aborted.

**Q4. Does cancellation kill a thread?** No. The operation must observe the token or call APIs that support it.

**Q5. What exception is associated with cancellation?** OperationCanceledException is commonly used; TaskCanceledException derives from it.

## Practice
1. Write a loop that checks a token.
2. Cancel an operation after three seconds.
3. Add a token parameter to an API endpoint.
4. Pass the token from controller to service to EF Core.
