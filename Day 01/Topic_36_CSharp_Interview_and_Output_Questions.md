# Topic 36 – C# Interview Questions and Output-Based Practice

# Part A – 30 interview questions with answers

1. **What is C# and what is .NET?** C# is a strongly typed, object-oriented programming language. .NET is the platform and runtime ecosystem used to build and execute applications. The C# compiler generates an assembly that runs with the .NET runtime.

2. **Value types vs reference types?** Value types represent their data directly; reference variables refer to objects. Examples include int and structs versus classes, arrays, delegates, and strings. Storage location depends on context, so it is incorrect to say all value types are on the stack and all reference objects are on the heap.

3. **Explain stack and heap.** The stack is used for call frames and execution data. The managed heap stores managed objects. A value-type field can be stored inline inside a heap object, so storage is not determined only by declared type.

4. **What is GC?** GC identifies managed objects unreachable from GC roots and reclaims their memory. Generations help optimize collection work.

5. **What is IDisposable?** It defines deterministic cleanup through Dispose. It is used for resources such as streams and database connections. `using` ensures disposal when leaving scope.

6. **Dispose vs finalizer?** Dispose is deterministic; a finalizer is scheduled by the runtime at an unpredictable time. Prefer IDisposable and SafeHandle for cleanup.

7. **Boxing and unboxing?** Boxing converts a value type to object or an implemented interface and creates a boxed representation. Unboxing extracts the value using an explicit compatible cast.

8. **What are generics?** Generics allow reusable, type-safe classes and methods using type parameters. They reduce casts and can avoid boxing for value types.

9. **What is a delegate?** A type-safe reference to one or more methods with compatible signatures. It supports callbacks and passing behavior.

10. **What is an event?** A publisher-subscriber mechanism built on delegates. Subscribers register handlers; the declaring type controls when the event is raised.

11. **What is a lambda?** An anonymous function written with `=>`. It can target a delegate or expression tree.

12. **What is LINQ?** LINQ provides query operators for filtering, projection, ordering, grouping, and aggregation. Providers such as EF Core may translate supported IQueryable expressions into SQL.

13. **IEnumerable vs IQueryable?** IEnumerable represents in-process enumeration. IQueryable represents an expression tree and provider; translation depends on provider capabilities.

14. **What is async/await?** It composes asynchronous operations. Awaiting an incomplete task suspends the async method; it does not automatically create a new thread.

15. **Task vs Thread vs ThreadPool?** Thread is an OS execution thread. Task represents an operation, not necessarily a thread. ThreadPool manages reusable worker threads. I/O-bound async work generally does not occupy a thread while waiting.

16. **const vs readonly vs static readonly?** const is a compile-time constant and implicitly static. readonly can be assigned at declaration or instance constructor. static readonly can be assigned at declaration or static constructor.

17. **Abstract class vs interface?** Abstract classes can contain instance state and constructors. Interfaces define contracts and support multiple interface implementation; modern interfaces can have default implementations.

18. **Overloading vs overriding?** Overloading uses different parameter lists and is resolved at compile time. Overriding replaces an inherited virtual or abstract implementation and supports runtime polymorphism.

19. **What is encapsulation?** It controls access to internal state and keeps data and behavior together. Private fields and controlled methods help enforce invariants.

20. **What is abstraction?** It exposes essential operations while hiding implementation details. Interfaces and abstract classes are common tools.

21. **Casting and conversion?** Implicit conversions are allowed when defined as safe. Explicit casts may lose information or fail. Parse throws for invalid text; TryParse reports failure without an exception.

22. **Array vs List<T>?** An array has fixed length. List<T> is resizable and offers methods such as Add and Remove.

23. **Why is string immutable?** A string cannot be modified after creation; operations create another string. StringBuilder is useful for repeated modifications.

24. **What is inheritance?** A class derives from another class to reuse or extend accessible behavior. C# supports single class inheritance and multiple interface implementation.

25. **What is polymorphism?** Code uses a common base type or interface while concrete types provide different behavior. Virtual and override members provide runtime polymorphism.

26. **What is exception handling?** try, catch, finally, and throw provide controlled responses to exceptional runtime conditions. Catch exceptions you can handle meaningfully.

27. **throw vs throw ex?** `throw;` preserves the original stack-trace information when rethrowing. `throw ex;` resets the stack-trace origin to the rethrow location.

28. **Explain CLR, CTS and CLS.** CLR is the runtime execution environment. CTS defines common types. CLS defines a common subset of language features for interoperability.

29. **Explain C# execution pipeline.** Roslyn compiles source into IL and metadata in an assembly. The runtime loads it; in the JIT model, methods' IL is converted to native machine code for execution.

30. **JIT vs AOT?** JIT generates native code during execution. AOT generates native code before execution. Native AOT can improve startup and deployment but has limitations for some dynamic features.

# Part B – 30 output-based questions

Write the output before checking Part C.

### Q1
```csharp
int a = 10; int b = a; b = 20;
Console.WriteLine(a);
```

### Q2
```csharp
string name = "CSharp";
name.Replace("C", "D");
Console.WriteLine(name);
```

### Q3
```csharp
string name = "CSharp";
name = name.Replace("C", "D");
Console.WriteLine(name);
```

### Q4
```csharp
int[] a = { 1, 2, 3 }; int[] b = a;
b[0] = 99; Console.WriteLine(a[0]);
```

### Q5
```csharp
int x = 5;
Console.WriteLine(x++);
Console.WriteLine(x);
```

### Q6
```csharp
int x = 5;
Console.WriteLine(++x);
```

### Q7
```csharp
int age = 20;
Console.WriteLine(age >= 18 ? "Adult" : "Minor");
```

### Q8
```csharp
string? name = null;
Console.WriteLine(name ?? "Guest");
```

### Q9
```csharp
string? name = null;
Console.WriteLine(name?.Length);
```

### Q10
```csharp
for (int i = 1; i <= 3; i++) Console.Write(i + " ");
```

### Q11
```csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 3) continue;
    Console.Write(i + " ");
}
```

### Q12
```csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 4) break;
    Console.Write(i + " ");
}
```

### Q13
```csharp
int[] values = { 2, 4, 6, 8 };
Console.WriteLine(values.Length);
```

### Q14
```csharp
string text = "Hello";
Console.WriteLine(text.Length);
```

### Q15
```csharp
var sb = new System.Text.StringBuilder("A");
sb.Append("B"); sb.Append("C");
Console.WriteLine(sb);
```

### Q16
```csharp
class Demo { public Demo() => Console.Write("Constructor "); }
var d = new Demo();
Console.WriteLine("Main");
```

### Q17
```csharp
class Calc
{
    public int Add(int a, int b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
var c = new Calc();
Console.WriteLine(c.Add(2, 3));
```

### Q18
```csharp
class Base { public virtual void Show() => Console.WriteLine("Base"); }
class Child : Base { public override void Show() => Console.WriteLine("Child"); }
Base item = new Child();
item.Show();
```

### Q19
```csharp
class Base { public void Show() => Console.WriteLine("Base"); }
class Child : Base { public new void Show() => Console.WriteLine("Child"); }
Base item = new Child();
item.Show();
```

### Q20
```csharp
class Counter { public static int Count; public Counter() => Count++; }
var a = new Counter(); var b = new Counter();
Console.WriteLine(Counter.Count);
```

### Q21
```csharp
int number = 10;
object boxed = number;
number = 20;
Console.WriteLine(boxed);
```

### Q22
```csharp
static T Echo<T>(T value) => value;
Console.WriteLine(Echo<int>(42));
```

### Q23
```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
var result = numbers.Where(x => x > 3);
Console.WriteLine(string.Join(",", result));
```

### Q24
```csharp
var numbers = new List<int> { 1, 2 };
var query = numbers.Where(x => x > 1);
numbers.Add(3);
Console.WriteLine(string.Join(",", query));
```

### Q25
```csharp
var numbers = new List<int> { 1, 2 };
var result = numbers.Where(x => x > 1).ToList();
numbers.Add(3);
Console.WriteLine(string.Join(",", result));
```

### Q26
```csharp
try { Console.Write("Try "); throw new InvalidOperationException(); }
catch (InvalidOperationException) { Console.Write("Catch "); }
finally { Console.Write("Finally"); }
```

### Q27
```csharp
int? age = null;
Console.WriteLine(age ?? 18);
```

### Q28
```csharp
public record Person(int Id, string Name);
var p1 = new Person(1, "A");
var p2 = new Person(1, "A");
Console.WriteLine(p1 == p2);
```

### Q29
```csharp
int code = 404;
string text = code switch { 200 => "OK", 404 => "Not Found", _ => "Other" };
Console.WriteLine(text);
```

### Q30
```csharp
static async Task<int> GetValueAsync()
{
    await Task.Delay(10);
    return 100;
}
Console.WriteLine(await GetValueAsync());
```

# Part C – Answer key with explanations

1. **10** – int assignment copies the value.
2. **CSharp** – Replace returns a new string; the result was ignored.
3. **DSharp** – The returned string was assigned back.
4. **99** – Both variables refer to the same array.
5. **5**, then **6** – Post-increment returns the old value first.
6. **6** – Pre-increment increments before use.
7. **Adult** – The condition is true.
8. **Guest** – The left side of `??` is null.
9. **Blank line** – Null-conditional access returns null; WriteLine prints an empty line.
10. **1 2 3** – The loop runs from 1 through 3.
11. **1 2 4 5** – Continue skips the iteration where i is 3.
12. **1 2 3** – Break exits when i reaches 4.
13. **4** – The array has four elements.
14. **5** – Hello contains five characters.
15. **ABC** – StringBuilder appends B and C.
16. **Constructor Main** – Constructor runs during object creation.
17. **5** – The two-parameter overload is selected.
18. **Child** – Virtual dispatch invokes the override.
19. **Base** – Hidden non-virtual method is selected using the compile-time reference type.
20. **2** – Static field is shared by both objects.
21. **10** – Boxing copied the value into a boxed object.
22. **42** – The generic method returns the supplied integer.
23. **4,5** – Values greater than 3.
24. **2,3** – Deferred query observes the source after the addition.
25. **2** – ToList materialized a snapshot before 3 was added.
26. **Try Catch Finally** – Matching catch runs, then finally.
27. **18** – Nullable value is null, so fallback is used.
28. **True** – Records use value-based equality by default.
29. **Not Found** – The 404 arm matches.
30. **100** – Async method completes with the integer result.

## Final Day 1 self-assessment
- [ ] Explain C# fundamentals and type behavior.
- [ ] Explain and implement OOP principles.
- [ ] Understand delegates, events, generics and LINQ.
- [ ] Understand async/await and cancellation.
- [ ] Explain CLR, CTS, CLS, IL, JIT and AOT.
- [ ] Explain GC generations and memory leaks.
- [ ] Build the Library Management console application.
- [ ] Answer all 30 theory questions aloud.
- [ ] Solve all 30 output questions.
- [ ] Explain code and trade-offs in an interview.
