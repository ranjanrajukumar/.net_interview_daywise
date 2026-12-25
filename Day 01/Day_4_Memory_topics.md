# Day 4 – Topic 27: Advanced Garbage Collection (GC) in .NET

## 1. What is Garbage Collection?

Garbage Collection (GC) is an automatic memory-management mechanism provided by the .NET runtime.

When an object is created, memory is generally allocated for it on the managed heap. The object remains alive while it is reachable through references from GC roots. When it is no longer reachable, it becomes eligible for collection. The GC decides when to reclaim its memory.

```csharp
public class Student
{
    public string Name { get; set; } = string.Empty;
}

Student student = new Student { Name = "Raju" };
student = null; // Eligible for GC if no other references exist.
```

Setting a variable to `null` does not immediately destroy the object.

**Interview answer:** Garbage Collection is an automatic memory-management mechanism provided by the .NET runtime. The GC tracks object references, identifies objects that are no longer reachable from GC roots, and reclaims their memory. It may also compact parts of the managed heap to reduce fragmentation.

## 2. What is the Managed Heap?

The managed heap is a memory area managed by the .NET Garbage Collector. Reference-type objects are generally allocated there.

```csharp
Student student = new Student();
```

Here, `student` is a reference variable, while the `Student` object is generally allocated on the managed heap.

The runtime can allocate objects efficiently using an allocation pointer. When space becomes insufficient, the runtime may trigger garbage collection.

## 3. What are GC Roots?

GC roots are starting references used by the GC to determine which objects are reachable. The GC follows references from these roots. Reachable objects are considered alive; objects that cannot be reached are eligible for collection.

Common roots include:
1. Local variables and parameters that are live according to the runtime.
2. Static fields.
3. References in CPU registers and active thread stacks.
4. Handles maintained by the runtime.
5. Certain runtime-managed references.

```csharp
public class Student
{
    public string Name { get; set; } = "";
}

public class Program
{
    static Student? student;

    public static void Main()
    {
        student = new Student { Name = "Raju" };
    }
}
```

The static field can keep the object reachable for the lifetime of the application.

**Interview answer:** GC roots are the starting references used by the Garbage Collector to determine object reachability. The GC follows references from these roots. Objects that cannot be reached from any GC root are eligible for collection.

## 4. What are GC Generations?

.NET uses generational garbage collection because many newly created objects have short lifetimes. It divides objects into three primary generations.

### Generation 0
Contains newly allocated objects and is collected frequently. Examples include temporary strings, DTOs, temporary collections, and objects created during request processing.

### Generation 1
Contains objects that survived a Gen 0 collection. It acts as an intermediate generation between short-lived and long-lived objects.

### Generation 2
Contains objects that have survived earlier collections and have been promoted. Examples may include long-lived application objects, objects referenced by static fields, caches, and objects retained by singleton services.

A Gen 2 collection is generally more expensive because it examines a larger portion of the managed heap.

**Interview answer:** .NET GC uses Gen 0, Gen 1, and Gen 2. Gen 0 contains newly allocated objects and is collected frequently. Objects that survive a Gen 0 collection may be promoted to Gen 1; survivors of further collections may be promoted to Gen 2. This strategy allows the GC to focus frequently on short-lived objects instead of examining the entire heap every time.

## 5. Practical example: Object promotion

Suppose 100 Student objects are created. After some time, 80 are no longer reachable and 20 remain reachable. During a Gen 0 collection, the GC can reclaim the 80 unreachable objects. The 20 surviving objects may be promoted to Gen 1 and, if they survive further collections, eventually to Gen 2.

```csharp
public class Student
{
    public int Id { get; set; }
}

var students = new List<Student>();

for (int i = 0; i < 100; i++)
{
    students.Add(new Student { Id = i });
}

students.RemoveRange(20, 80); // Remaining 20 are still referenced.
```

Removing items from the list removes those references. Assuming no other references exist, the removed objects become eligible for collection. Promotion depends on GC activity, not simply elapsed time.

## 6. What is LOH (Large Object Heap)?

LOH stands for Large Object Heap. It is used for allocating large managed objects. In modern .NET, objects around 85,000 bytes or larger are generally allocated on the LOH; the exact threshold depends on object size and runtime implementation details.

Examples include large arrays, byte buffers, character arrays, and data-processing buffers.

```csharp
byte[] buffer = new byte[100_000];
```

Important characteristics:
1. Large objects are generally treated as Generation 2 objects for collection purposes.
2. LOH collection is associated with Gen 2 garbage collection.
3. LOH is generally not compacted during every collection.
4. Fragmentation can occur when large objects are repeatedly allocated and released.
5. LOH compaction can be requested in specific scenarios.

For APIs generating large Excel files, PDFs, or reports, repeated large byte-array allocations can create memory pressure. Consider streaming output, reusing buffers where appropriate, using `ArrayPool<T>` for temporary buffers, and avoiding unnecessary large allocations.

**Interview answer:** LOH is the Large Object Heap, used for large managed allocations, typically around 85,000 bytes or larger. LOH objects are generally treated as Gen 2 objects and are collected during Gen 2 garbage collection. Unnecessary large allocations can increase memory pressure and fragmentation, so streaming and buffer pooling may help.

## 7. Workstation GC vs Server GC

**Workstation GC** is designed primarily for client applications and workloads where minimizing interference with application responsiveness is important. It generally uses a smaller GC resource footprint than Server GC.

**Server GC** is designed for high-throughput server applications. It can use multiple GC heaps and dedicated GC threads to take advantage of multiple processors.

| Workstation GC | Server GC |
|---|---|
| Designed for client-oriented workloads | Designed for server workloads |
| Generally smaller resource footprint | Can use more memory and CPU resources |
| Focuses on application responsiveness | Focuses on throughput |
| Common in desktop scenarios | Common in high-throughput server scenarios |

Server GC can be a good choice for high-throughput ASP.NET Core APIs, but the best configuration depends on workload, hosting environment, and memory limits.

## 8. What is Background GC?

Background GC allows certain Gen 2 collections to run concurrently with application threads. This reduces the amount of time application threads must wait for garbage collection. Foreground Gen 0 and Gen 1 collections may still occur during a background Gen 2 collection.

**Interview answer:** Background GC allows the .NET runtime to perform a Gen 2 collection concurrently with application execution for much of the collection process. It is designed to improve responsiveness and throughput by reducing pauses in suitable workloads.

## 9. What is a Memory Leak in .NET?

A memory leak occurs when an application retains references to objects that it no longer needs. Because those objects remain reachable, the GC cannot reclaim their memory.

### Example: Static collection retaining objects

```csharp
public class Student
{
    public string Name { get; set; } = "";
}

public class StudentCache
{
    private static readonly List<Student> Students = new();

    public static void AddStudent(string name)
    {
        Students.Add(new Student { Name = name });
    }
}
```

The static list remains reachable for the lifetime of the application. Objects retained in it cannot be collected while those references remain. If the list grows continuously, memory usage can increase continuously.

Prevention:
1. Remove unused objects from collections.
2. Avoid unnecessary static references.
3. Unsubscribe from events when subscribers are no longer needed.
4. Dispose resources such as streams and database connections.
5. Avoid retaining unnecessary request data in singleton services.
6. Use memory profiling tools to investigate object retention.

A managed memory leak often occurs because objects remain reachable even though the application no longer needs them.

## 10. What is GC.Collect()?

`GC.Collect()` requests garbage collection.

```csharp
GC.Collect();
GC.WaitForPendingFinalizers();
```

Developers should generally avoid calling `GC.Collect()` manually in normal application code because it can trigger expensive collections, increase latency, and reduce throughput. The runtime normally manages collection timing more effectively.

**Interview answer:** `GC.Collect()` requests that the Garbage Collector perform a collection. I generally avoid calling it manually because the runtime manages collection based on memory pressure and allocation patterns. Manual collection should only be considered after profiling and for a specific reason.

## 11. Finalization vs IDisposable

### IDisposable

`IDisposable` is an interface used for deterministic resource cleanup.

```csharp
public class FileManager : IDisposable
{
    private readonly FileStream _stream;

    public FileManager(string path)
    {
        _stream = new FileStream(path, FileMode.OpenOrCreate);
    }

    public void Dispose()
    {
        _stream.Dispose();
    }
}
```

Usage:

```csharp
using (var manager = new FileManager("data.txt"))
{
    // Use file manager.
}
```

The `using` statement ensures `Dispose()` is called when execution leaves the scope, including when an exception occurs.

### Finalizer

A finalizer is a cleanup mechanism that the runtime can invoke through the GC finalization process.

```csharp
public class ResourceManager
{
    ~ResourceManager()
    {
        // Finalization logic.
    }
}
```

Finalizers are nondeterministic. We cannot predict exactly when they will execute. For unmanaged resources, prefer `SafeHandle` and the appropriate disposal pattern rather than writing finalizers unnecessarily.

| IDisposable | Finalizer |
|---|---|
| Explicit cleanup mechanism | Runtime-managed finalization |
| Called using `Dispose()` | Invoked by the GC finalization process |
| Predictable cleanup timing when used correctly | Unpredictable timing |
| Suitable for deterministic resource cleanup | Fallback for unmanaged resource cleanup |
| Can be used with `using` | Cannot be called through `using` |

## 12. How to monitor GC in .NET?

Useful tools:
- Visual Studio Diagnostic Tools.
- Visual Studio Memory Usage profiler.
- `dotnet-counters`.
- `dotnet-trace`.
- `dotnet-dump`.
- PerfView.

Useful metrics:
- GC heap size.
- Allocation rate.
- Gen 0, Gen 1, and Gen 2 collection counts.
- LOH size.
- Time spent in GC.

Example:

```bash
dotnet-counters monitor --process-id <PID> System.Runtime
```

This helps investigate allocation and GC behavior in a running .NET application.

# 13. Advanced Interview Questions with Detailed Answers

### Q1. Why does .NET use generational garbage collection?

.NET uses generational garbage collection because most objects in an application have a short lifetime.

For example, when an API processes an HTTP request, it may create temporary DTOs, strings, and other objects. Many become unreachable after the request completes.

Instead of collecting the entire managed heap frequently, the GC focuses on Generation 0 first. Objects that survive collections are promoted to older generations.

This approach improves garbage collection efficiency and application performance.

### Q2. What happens when Gen 0 collection occurs?

When a Gen 0 collection occurs, the GC identifies reachable objects using GC roots.

Objects that are no longer reachable are considered garbage, and their memory can be reclaimed.

Objects that survive can be promoted to Generation 1. This collection is generally less expensive than a full Gen 2 collection.

### Q3. Why is Gen 2 collection expensive?

Gen 2 contains long-lived objects. A Gen 2 collection involves examining a larger portion of the managed heap, including older generations. It can also involve LOH collection.

Therefore, it can take more time and cause noticeable application pauses depending on heap size and workload.

### Q4. Can memory leaks happen in C# even with Garbage Collection?

Yes. The GC collects only objects that are no longer reachable.

If an application unnecessarily retains references through static fields, event subscriptions, caches, or long-lived collections, those objects remain reachable and cannot be reclaimed by the GC.

### Q5. What is the difference between managed and unmanaged memory?

Managed memory is memory whose allocation and lifetime are managed by the .NET runtime. The GC manages reclamation of managed objects.

Unmanaged resources are resources outside the GC's direct memory-management responsibility. Examples include operating system handles, native memory allocations, and certain external resources.

Developers should release owned unmanaged resources deterministically using `IDisposable`, `SafeHandle`, and appropriate cleanup patterns.

### Q6. What is the difference between Server GC and Workstation GC?

Workstation GC is primarily designed for client-oriented workloads and responsiveness.

Server GC is designed for server workloads and can use multiple GC heaps and threads to improve throughput.

Server GC can be useful for high-throughput ASP.NET Core applications. The best configuration depends on actual workload characteristics and available resources.

### Q7. How would you troubleshoot high memory usage in an ASP.NET Core API?

First, I would monitor the application's memory usage and GC metrics.

Then I would check allocation rate, Gen 2 collection frequency, LOH size, and the number of live objects.

I would use tools such as Visual Studio Memory Profiler or `dotnet-dump` to inspect memory snapshots.

I would investigate static collections, singleton services, event subscriptions, large buffers, and unnecessary object retention.

Finally, I would optimize allocations, dispose external resources, and verify the improvement through performance testing.

# 14. Advanced GC Quiz – Questions and Answers

### Q1. What happens to an object that survives a Generation 0 collection?

**Correct answer: B – It can be promoted to Generation 1.**

An object that survives a Gen 0 collection may be promoted to Gen 1, provided it remains reachable.

### Q2. Which heap is generally used for objects around 85,000 bytes or larger?

**Correct answer: B – Large Object Heap.**

Large objects, typically around 85,000 bytes or larger, are generally allocated on the LOH.

### Q3. Why can a static List cause a memory leak?

**Correct answer: B – It can retain references to objects unnecessarily.**

A static collection can remain reachable for the lifetime of the application. Objects retained in the collection cannot be collected while those references remain.

### Q4. Which generation is associated with LOH collection?

**Correct answer: C – Generation 2.**

LOH collection is associated with Gen 2 garbage collection.

### Q5. Why should we avoid calling GC.Collect() frequently?

**Correct answer: B – It can cause unnecessary collection overhead and pauses.**

The runtime normally manages garbage collection automatically. Frequent manual collection can reduce performance and increase latency.

# 15. Quick Revision Notes

| Concept | Remember this |
|---|---|
| Garbage Collection | Automatic memory reclamation |
| Managed Heap | Memory managed by .NET GC |
| GC Roots | Starting references for reachability analysis |
| Gen 0 | Newly allocated, short-lived objects |
| Gen 1 | Intermediate generation |
| Gen 2 | Long-lived objects |
| LOH | Large Object Heap |
| Workstation GC | Client-oriented workload |
| Server GC | Server-oriented workload |
| Background GC | Concurrent Gen 2 collection support |
| Memory Leak | Unnecessary retention of reachable objects |
| GC.Collect() | Explicit request for garbage collection |
| IDisposable | Deterministic resource cleanup |
| Finalizer | Runtime-managed finalization |
| dotnet-counters | Runtime performance monitoring |

# 16. Practical Interview Scenarios

### Scenario 1: 100 Student objects

Suppose you create 100 Student objects. After some time, 20 objects are still referenced and 80 objects are no longer reachable.

**Expected answer:**

During a Gen 0 collection, the GC identifies the 80 unreachable objects and reclaims their memory.

The 20 reachable objects remain alive. Those surviving objects may be promoted to Gen 1. If they survive further collections, they may eventually be promoted to Gen 2.

### Scenario 2: Static cache

An ASP.NET Core application stores every request's data in a static List.

**Expected answer:**

The static List remains reachable for the application's lifetime. All objects referenced by the List remain reachable as well.

Therefore, the GC cannot reclaim those objects while they remain in the collection.

I would implement a bounded cache with an eviction policy and avoid retaining unnecessary request data.

### Scenario 3: Large PDF generation

An API generates large PDF files and stores the entire output in byte arrays.

**Expected answer:**

Large byte arrays may be allocated on the Large Object Heap. Repeated large allocations can increase memory pressure and LOH fragmentation.

I would investigate streaming the PDF output, reducing unnecessary allocations, and using buffer pooling where appropriate.

### Scenario 4: High memory usage

An ASP.NET Core API shows continuously increasing memory usage.

**Expected answer:**

I would first monitor allocation rate, GC heap size, generation collection counts, and LOH usage.

Then I would capture memory snapshots and compare retained objects.

I would investigate static references, singleton services, event subscriptions, and large collections.

After identifying the cause, I would optimize object lifetime and verify the fix with profiling.

## Key Interview Takeaway

1. GC collects unreachable managed objects.
2. GC roots determine object reachability.
3. Gen 0, Gen 1, and Gen 2 represent object generations.
4. Surviving objects may be promoted to older generations.
5. LOH handles large managed allocations.
6. Memory leaks can happen when unnecessary references are retained.
7. `IDisposable` is used for deterministic resource cleanup.
8. Avoid calling `GC.Collect()` without a measured reason.
9. Use profiling tools to investigate memory problems.
10. Understand GC behavior when designing high-throughput ASP.NET Core applications.



# Day 4 – Topic 28: Advanced Memory Management in C#

Experienced .NET Developer Training

## 1. Understanding Memory Management in .NET

Memory management is the process of allocating, using, and releasing memory during application execution. The two commonly discussed areas are stack memory and managed heap memory. Actual allocation depends on the runtime, JIT compiler, object lifetime, and implementation details.

### Stack memory

Stack memory is associated with method execution. The runtime manages execution frames containing information such as local variables, parameters, and return-related information.

```csharp
public void Calculate()
{
    int a = 10;
    int b = 20;
    int result = a + b;
    Console.WriteLine(result);
}
```

When the method completes, its execution frame is no longer active.

**Important:** Not every value type is always stored on the stack. A value type can be stored inside a heap object, an array, or another location depending on its context.

### Heap memory

The managed heap is used for allocating managed objects.

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}

public void CreateEmployee()
{
    Employee employee = new Employee
    {
        Id = 101,
        Name = "Raju"
    };
}
```

The Employee object is generally allocated on the managed heap. The local variable `employee` holds a reference to it. When no GC roots can reach the object, it becomes eligible for garbage collection.

### Interview question: Explain Stack vs Heap.

**Detailed answer:**

Stack memory is associated with method execution and stores execution-related information, including local variables and method parameters. Each thread has its own stack, which is used to maintain method call frames.

Heap memory is used for allocating objects whose lifetime is managed by the .NET runtime. The Garbage Collector identifies unreachable managed objects and reclaims their memory.

The important difference is that stack memory is managed through method execution, whereas managed heap object lifetime is managed through reachability and garbage collection.

---

## 2. What Is Object Allocation?

Object allocation means reserving memory for an object. In C#, we commonly create objects using the `new` keyword.

```csharp
Student student = new Student();
```

When this statement executes:

1. The runtime determines the required object size.
2. It allocates memory for the object on the managed heap.
3. It initializes the object's fields to their default values.
4. Its constructor executes.
5. A reference to the object is returned.

**Interview point:** Object allocation and object initialization are related but separate operations.

---

## 3. What Is Allocation Rate?

Allocation rate means how much memory an application allocates over a particular period. A high allocation rate can increase garbage collection frequency.

### Practical ASP.NET Core example

```csharp
[HttpGet]
public IActionResult GetStudents()
{
    var students = new List<Student>();

    for (int i = 1; i <= 10000; i++)
    {
        students.Add(new Student
        {
            Id = i,
            Name = "Student " + i
        });
    }

    return Ok(students);
}
```

This endpoint creates a List, many Student objects, strings for names, and other temporary objects used during processing and serialization. Concurrent requests can create significant allocation pressure.

### How to improve it

- Use pagination.
- Avoid unnecessary intermediate collections.
- Project only required fields.
- Avoid repeated string concatenation in large loops.
- Use streaming when appropriate.
- Measure allocations before optimizing.

Example with EF Core:

```csharp
var students = await dbContext.Students
    .AsNoTracking()
    .Select(s => new StudentDto
    {
        Id = s.Id,
        Name = s.Name
    })
    .Take(100)
    .ToListAsync();
```

This retrieves a limited number of records and avoids tracking entities when tracking is unnecessary.

---

## 4. What Is Boxing?

Boxing converts a value type into `object` or an interface type that it implements. The value is wrapped in a boxed object on the managed heap.

```csharp
int number = 100;
object obj = number; // Boxing
```

During boxing, a boxed representation is created, the value is copied into it, and an object reference is assigned to `obj`.

Boxing can introduce additional memory allocation, copying, and garbage collection pressure.

```csharp
for (int i = 0; i < 100000; i++)
{
    object value = i; // Boxing
}
```

Each iteration can create a boxed object, although actual allocation behavior can be influenced by runtime optimizations.

---

## 5. What Is Unboxing?

Unboxing extracts a value type from a boxed object.

```csharp
object obj = 100;
int number = (int)obj; // Unboxing
Console.WriteLine(number);
```

The boxed object must contain a value compatible with the requested value type.

This fails with `InvalidCastException` because the boxed object contains an `int`, not a boxed `long`:

```csharp
object obj = 100;
long number = (long)obj;
```

Unbox to the original type first, then convert:

```csharp
object obj = 100;
int value = (int)obj;
long number = value;
```

### Interview question: Explain Boxing and Unboxing.

**Detailed answer:**

Boxing is the process of converting a value type into an object or compatible interface type. During boxing, the value is wrapped in an object on the managed heap.

Unboxing is the reverse process in which the original value type is extracted from the boxed object.

Boxing and unboxing can introduce additional memory allocations and CPU overhead. Therefore, we should avoid unnecessary boxing, especially in performance-critical code.

---

## 6. How Do Generics Prevent Boxing?

Generics allow reusable, type-safe code without unnecessarily converting value types into objects.

### Non-generic collection

```csharp
ArrayList numbers = new ArrayList();
numbers.Add(10);
numbers.Add(20);
numbers.Add(30);
```

Each integer is converted into an object, so boxing occurs.

### Generic collection

```csharp
List<int> numbers = new List<int>();
numbers.Add(10);
numbers.Add(20);
numbers.Add(30);
```

Integers are stored as integers in the generic collection. Unnecessary boxing is avoided.

| ArrayList | List<int> |
|---|---|
| Non-generic collection | Generic collection |
| Stores elements as object references | Stores strongly typed integers |
| Boxing for value types | Avoids unnecessary boxing |
| Requires casting when retrieving | Type-safe retrieval |
| Less compile-time type safety | Strong compile-time type safety |

**Interview answer:**

Generics help avoid unnecessary boxing and unboxing because they preserve the actual data type. For example, `List<int>` stores integer values without converting them into object references. This improves type safety and can reduce memory allocations and CPU overhead.

---

## 7. What Is String Immutability?

Strings in C# are immutable. Once a string object is created, its contents cannot be modified. An operation that appears to modify a string generally creates a new string object.

```csharp
string name = "Raju";
name = name + " Ranjan";
Console.WriteLine(name);
```

Concatenation creates a new string containing `"Raju Ranjan"`, and `name` is updated to reference it.

### Why are strings immutable?

1. They make string sharing safer.
2. They simplify reasoning about string values.
3. They support string interning.
4. They help avoid accidental modifications to shared string instances.
5. They provide useful behavior for hashing and dictionary keys.

### String vs StringBuilder

Repeated concatenation can create many intermediate strings:

```csharp
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += i;
}
```

For repeated modifications, consider `StringBuilder`:

```csharp
var builder = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    builder.Append(i);
}
string result = builder.ToString();
```

`StringBuilder` is mutable and can reduce intermediate string allocations in suitable workloads.

### Interview question: Why is StringBuilder better than string concatenation in loops?

**Detailed answer:**

String is immutable, so every modification that produces a different value creates a new string. Repeated concatenation inside a loop can create many intermediate string objects.

StringBuilder provides a mutable character buffer that can be modified repeatedly. Therefore, it can reduce unnecessary allocations and improve performance when performing many string modifications.

---

## 8. What Is ArrayPool<T> in .NET?

`ArrayPool<T>` reuses arrays instead of repeatedly allocating new arrays. It is useful in high-performance applications where temporary arrays are created frequently.

```csharp
using System.Buffers;

public class BufferService
{
    public void ProcessData()
    {
        byte[] buffer = ArrayPool<byte>.Shared.Rent(1024);

        try
        {
            buffer[0] = 100;
            // Process the buffer.
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(
                buffer,
                clearArray: true);
        }
    }
}
```

### How does ArrayPool work?

1. Request an array from the pool.
2. The pool provides a reusable array when available.
3. Use the array for temporary operations.
4. Return the array when finished.
5. Another operation may reuse it later.

### Important points

- The returned array may be larger than the requested size.
- Do not access the array after returning it.
- Clear sensitive data before reuse when necessary.
- Always return rented arrays, preferably in a `finally` block.
- Do not return the same array multiple times.

### Where is ArrayPool useful?

File processing, network communication, large data processing, high-throughput APIs, and serialization/deserialization.

---

## 9. What Is Span<T>?

`Span<T>` is a type in .NET used to work with contiguous memory efficiently. It allows access to a region of memory without necessarily creating a new array or copying data.

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };

Span<int> span = numbers.AsSpan(1, 3);
span[0] = 200;

Console.WriteLine(numbers[1]);
```

Output:

```text
200
```

The Span represents a view over part of the original array. It does not create a separate array for the selected elements.

### Important characteristics

1. `Span<T>` is a `ref struct`.
2. It can refer to arrays, stack-allocated memory, and other supported contiguous memory.
3. It avoids unnecessary copying in many scenarios.
4. It cannot be boxed.
5. It cannot be stored in ordinary heap objects or captured by ordinary lambdas.
6. It cannot cross an `await` boundary in the same way as an ordinary local variable.

### Interview question: What is Span<T>?

**Detailed answer:**

Span is a stack-only type that represents a contiguous region of memory. It allows developers to work with portions of arrays and other memory without creating unnecessary intermediate arrays.

It is useful for high-performance programming, parsing, serialization, and memory-efficient operations.

---

## 10. What Is Memory<T>?

`Memory<T>` is similar to Span because it represents a region of contiguous memory. However, unlike Span, Memory can be stored in heap-based objects and can be used across asynchronous method boundaries.

```csharp
public async Task ProcessAsync(Memory<byte> memory)
{
    await Task.Delay(100);
    memory.Span[0] = 100;
}
```

### Span vs Memory

| Span<T> | Memory<T> |
|---|---|
| Ref struct | Regular struct |
| Stack-only | Can be stored on the heap |
| Cannot be used across await suspension as a local | Can be used across await |
| Suitable for synchronous operations | Suitable for synchronous and asynchronous workflows |
| Represents a memory view | Represents a memory view |

**Interview answer:**

Span and Memory both represent contiguous memory without requiring unnecessary copying. Span is a stack-only ref struct and is ideal for synchronous high-performance operations. Memory is more flexible because it can be stored in objects and used across asynchronous operations.

---

## 11. Real-World Memory Optimization in School ERP

Consider a School ERP application where many schools process thousands of student records. A poorly designed API can create unnecessary objects and increase GC pressure.

| Problem | Better approach |
|---|---|
| Loading 10,000 records unnecessarily | Pagination |
| Tracking read-only EF Core queries | `AsNoTracking()` |
| Repeated string modifications | `StringBuilder` |
| Repeated temporary array allocations | `ArrayPool<T>` where appropriate |
| Copying array sections | `Span<T>` |
| Creating many unnecessary DTOs | Project only required columns |
| Retaining objects in static collections | Manage cache lifetime |
| Buffering very large reports | Streaming |

### Example: Efficient student query

```csharp
public async Task<List<StudentDto>> GetStudentsAsync(
    int schoolId,
    CancellationToken cancellationToken)
{
    return await _dbContext.Students
        .AsNoTracking()
        .Where(s => s.SchoolId == schoolId)
        .Select(s => new StudentDto
        {
            Id = s.Id,
            Name = s.Name
        })
        .Take(100)
        .ToListAsync(cancellationToken);
}
```

This implementation filters records by school, avoids tracking when not required, retrieves only required columns, limits the result size, and supports request cancellation.

---

## 12. Advanced Interview Questions and Answers

### Q1. Why does .NET use Stack and Heap memory?

Stack memory is used to manage method execution and call frames. It stores execution-related information such as local variables, parameters, and return information.

Heap memory is used for allocating managed objects whose lifetimes are controlled through reachability and garbage collection.

Using separate memory-management mechanisms helps the runtime efficiently manage method execution and object lifetimes.

### Q2. Is every value type stored on the stack?

No, every value type is not necessarily stored on the stack.

A value type can be stored inside a reference-type object on the managed heap. It can also be stored inside an array or other memory locations.

For example, when an integer is a field inside a class, that integer is stored as part of the class object's memory.

### Q3. What happens when we convert int into object?

When we convert an integer into an object, boxing occurs.

The integer value is wrapped inside a boxed object on the managed heap. The object reference is then assigned to the object variable.

This conversion can introduce memory allocation and copying overhead.

### Q4. How do generics improve performance?

Generics provide type safety and reduce unnecessary boxing and unboxing.

For example, `List<int>` stores integer values without converting each integer into an object. This can reduce memory allocations and improve performance compared with non-generic collections such as ArrayList.

### Q5. What is the difference between String and StringBuilder?

String is immutable, meaning its contents cannot be changed after creation.

StringBuilder is mutable and allows repeated modifications to its internal character buffer.

When many string modifications are required, StringBuilder can reduce intermediate allocations and improve performance.

### Q6. What is ArrayPool?

ArrayPool is a memory-reuse mechanism available in .NET.

It allows developers to rent arrays for temporary operations and return them after use. Instead of repeatedly allocating and releasing arrays, the application can reuse existing arrays.

This can reduce allocation pressure in high-performance applications.

### Q7. What is the difference between Span and Memory?

Span and Memory represent regions of contiguous memory without requiring unnecessary copying.

Span is a stack-only ref struct and is useful for synchronous memory operations.

Memory is a regular struct and can be stored in heap-based objects and used across asynchronous method boundaries.

### Q8. How would you reduce memory allocations in an ASP.NET Core API?

First, I would identify allocation-heavy operations using profiling tools.

Then I would avoid unnecessary object creation, use pagination, project only required database columns, and use `AsNoTracking()` for read-only EF Core queries.

For repeated string modifications, I would consider StringBuilder. For temporary buffers, I would consider ArrayPool.

I would also avoid unnecessary collection copies and large in-memory response buffers.

Finally, I would measure performance again to verify that the optimizations actually improve memory usage and throughput.

---

## 13. Practical Coding Exercises

### Exercise 1 – Boxing and Unboxing

Write a C# program that:

- Creates an integer variable.
- Converts it into an object.
- Extracts the integer using unboxing.
- Prints both values.

### Exercise 2 – String vs StringBuilder

Write two separate loops that generate numbers from 1 to 1000:

- One using string concatenation.
- One using StringBuilder.

Explain which approach is more suitable and why.

### Exercise 3 – ArrayPool

Write a method that:

- Rents a byte array using ArrayPool.
- Writes some data.
- Processes the data.
- Returns the array safely using `finally`.

### Exercise 4 – Span

Create an integer array with 10 values. Create a Span representing elements from index 2 to index 5. Modify one element through the Span and demonstrate that the original array changes.

---

## 14. Advanced Memory Quiz

1. **Where is a reference-type object generally allocated?**
   - A. Managed heap
   - B. Always on stack
   - C. CPU register

2. **What happens during boxing?**
   - A. A reference type becomes a value type
   - B. A value type is wrapped in an object
   - C. An object is deleted

3. **Why can StringBuilder be useful in a loop?**
   - A. Strings become mutable
   - B. It can reduce intermediate string allocations
   - C. It disables garbage collection

4. **Which type is a stack-only ref struct?**
   - A. Memory<T>
   - B. Span<T>
   - C. List<T>

5. **Which API is designed to reuse arrays?**
   - A. ArrayPool<T>
   - B. GC.Collect()
   - C. String.Concat()

### Answer Key

| Question | Correct answer |
|---|---|
| 1 | A – Managed heap |
| 2 | B – A value type is wrapped in an object |
| 3 | B – It can reduce intermediate string allocations |
| 4 | B – Span<T> |
| 5 | A – ArrayPool<T> |

---

## 15. Quick Revision

| Concept | Key point |
|---|---|
| Stack | Method execution and call frames |
| Managed Heap | Memory for managed objects |
| Object Allocation | Reserving memory for an object |
| Allocation Rate | Memory allocated over time |
| Boxing | Value type converted to object/interface |
| Unboxing | Extracting value type from boxed object |
| Generics | Type safety and reduced unnecessary boxing |
| String | Immutable reference type |
| StringBuilder | Mutable string-building utility |
| ArrayPool<T> | Reuses arrays |
| Span<T> | Stack-only view over contiguous memory |
| Memory<T> | Memory view that can be stored and used asynchronously |

---

## Next Topic

**Topic 29 – Delegates, Events, Lambda Expressions and Func, Action, Predicate (Advanced Interview Preparation).**

Topics include multicast delegates, covariance, contravariance, event handling, closures, and practical implementation in C#.
