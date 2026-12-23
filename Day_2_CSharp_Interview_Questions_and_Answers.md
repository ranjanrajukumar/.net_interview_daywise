# Day 2 -- C# and .NET Interview Questions with Answers

**Level:** Experienced .NET Developer\
**Purpose:** Interview revision notes\
**Topics:** C# fundamentals, memory management, OOP, LINQ, asynchronous
programming, and core .NET concepts.

------------------------------------------------------------------------

## 1. What is the difference between Value Types and Reference Types?

### Answer

A **value type** stores its value directly. When a value-type variable
is assigned to another variable, the value is copied.

Examples include `int`, `bool`, `char`, `decimal`, `struct`, and `enum`.

A **reference type** stores a reference to an object. Assigning a
reference-type variable to another variable copies the reference, so
both variables can refer to the same object.

Examples include `class`, `string`, arrays, delegates, and interfaces.

``` csharp
int a = 10;
int b = a;
b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
```

For reference types:

``` csharp
public class Student
{
    public string Name { get; set; } = "";
}

Student first = new Student { Name = "Raju" };
Student second = first;

second.Name = "Amit";

Console.WriteLine(first.Name); // Amit
```

**Memory note:** It is an oversimplification to say that all value types
are stored on the stack and all reference-type objects are stored on the
heap. Local variables and references may be in stack frames, while
value-type fields can be stored inline inside heap objects. The runtime
and JIT compiler can also optimize storage.

------------------------------------------------------------------------

## 2. What is the difference between Stack and Heap memory?

### Answer

**Stack memory** is used for method-call frames and local execution
state. It generally follows LIFO (Last In, First Out): the most recently
created stack frame is removed first when a method returns.

**Heap memory** is used for dynamically allocated objects, including
most class instances. The .NET Garbage Collector manages the memory
occupied by managed heap objects.

``` csharp
public class Student
{
    public int Id { get; set; }
}

public void Test()
{
    int age = 25;
    Student student = new Student();
}
```

-   `age` is a local value. Its storage depends on runtime
    implementation and optimization.
-   `student` is a local reference.
-   The `Student` object is normally allocated on the managed heap.

The Garbage Collector reclaims managed objects when they are no longer
reachable.

------------------------------------------------------------------------

## 3. What is Garbage Collection (GC) in .NET?

### Answer

Garbage Collection is an automatic memory-management service provided by
the .NET runtime. It reclaims memory occupied by managed objects that
are no longer reachable from the application's GC roots.

### Why do we need GC?

-   It automatically manages managed-object memory.
-   It reduces the need for manual memory deallocation.
-   It helps prevent many memory-management errors.
-   It supports application reliability.

### GC generations

1.  **Generation 0:** Usually contains newly allocated, short-lived
    objects. Objects that survive a Gen 0 collection may be promoted.
2.  **Generation 1:** Acts as a buffer between short-lived and
    long-lived objects.
3.  **Generation 2:** Contains longer-lived objects that have survived
    earlier collections.

The **Large Object Heap (LOH)** stores large objects. It is generally
collected as part of Gen 2 collections.

### What is an unreachable object?

An object is unreachable when there is no active reference path to it
from a GC root, such as a static reference, a local reference on a live
stack, or a handle.

### Scenario: 100 Student objects

If 20 objects remain reachable and 80 are no longer reachable:

-   The 80 unreachable objects become eligible for garbage collection.
-   The 20 reachable objects remain alive.
-   The GC reclaims eligible objects when it performs a relevant
    collection; reclamation is not necessarily immediate.

### Can we force GC?

``` csharp
GC.Collect();
```

This requests a collection, but it is generally not recommended in
normal application code. The runtime's GC is designed to manage
collections automatically.

------------------------------------------------------------------------

## 4. What is IDisposable?

### Answer

`IDisposable` is an interface that provides a standard mechanism for
deterministic cleanup of resources.

It is commonly used with resources such as:

-   Database connections
-   File streams
-   Network resources
-   Handles to operating-system resources

It defines the `Dispose()` method.

``` csharp
public class DatabaseService : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Resources released");
    }
}
```

Use it with a `using` statement:

``` csharp
using (var service = new DatabaseService())
{
    Console.WriteLine("Working with the resource");
} // Dispose() is called here
```

A `using` statement ensures `Dispose()` is called when control leaves
the scope, including when an exception occurs.

**Important:** `Dispose()` does not force Garbage Collection and does
not directly mean "free all managed memory." It releases resources owned
by the object. The GC manages managed-object memory separately.

For asynchronous cleanup, .NET also provides `IAsyncDisposable` and
`await using`.

------------------------------------------------------------------------

## 5. What is the difference between Dispose() and a Destructor/Finalizer?

### Answer

  -----------------------------------------------------------------------
  Dispose()                           Finalizer
  ----------------------------------- -----------------------------------
  Called explicitly or through        Invoked by the GC finalization
  `using`                             process

  Provides deterministic cleanup      Runs at an unspecified time

  Implemented through `IDisposable`   Declared using destructor syntax

  Commonly releases owned resources   Can provide fallback cleanup for
                                      unmanaged resources
  -----------------------------------------------------------------------

Example finalizer:

``` csharp
public class ResourceOwner
{
    ~ResourceOwner()
    {
        // Fallback cleanup for unmanaged resources, if required.
    }
}
```

A finalizer should not be used as a replacement for `Dispose()`. If a
class owns unmanaged resources directly, the recommended pattern is to
implement the Dispose pattern correctly, often using `SafeHandle`.

**Interview answer:** `Dispose()` provides deterministic resource
cleanup, while a finalizer is executed by the GC's finalization
mechanism at an unpredictable time. We generally prefer `IDisposable`
and `using` for predictable cleanup.

------------------------------------------------------------------------

## 6. What are Boxing and Unboxing?

### Answer

**Boxing** converts a value type to `object` or to an interface type it
implements. The value is wrapped in a boxed object.

**Unboxing** extracts the value type from that boxed object and requires
an explicit cast.

``` csharp
int number = 100;

// Boxing
object obj = number;

// Unboxing
int result = (int)obj;

Console.WriteLine(result); // 100
```

### Performance impact

-   Boxing creates an object allocation.
-   Excessive boxing can increase allocation and GC pressure.
-   Incorrect unboxing can throw `InvalidCastException`.
-   Generics can avoid unnecessary boxing in common cases.

``` csharp
// Non-generic collection can box an int
ArrayList list = new ArrayList();
list.Add(100);

// Generic collection stores int without boxing the element
List<int> numbers = new List<int>();
numbers.Add(100);
```

------------------------------------------------------------------------

## 7. What are Generics in C#?

### Answer

Generics allow developers to create reusable, type-safe classes,
interfaces, methods, and delegates that work with different data types.

`T` is a type parameter. The actual type is supplied when the generic
type or method is used.

``` csharp
public class Repository<T>
{
    public void Add(T item)
    {
        Console.WriteLine(item);
    }
}

Repository<int> intRepository = new Repository<int>();
intRepository.Add(100);

Repository<string> stringRepository = new Repository<string>();
stringRepository.Add("Raju");
```

### Advantages

-   Code reusability
-   Compile-time type safety
-   Less duplicated code
-   Better maintainability
-   Avoidance of unnecessary boxing for value types in common generic
    collection scenarios

### ASP.NET Core example

``` csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}
```

The same generic repository contract can be used with entities such as
`Student`, `Employee`, and `Teacher`.

------------------------------------------------------------------------

## 8. What are Delegates in C#?

### Answer

A delegate is a type-safe reference to a method. The method's signature
must match the delegate's signature.

``` csharp
public delegate void MyDelegate(string message);

public class Program
{
    public static void Display(string message)
    {
        Console.WriteLine(message);
    }

    public static void Main()
    {
        MyDelegate del = Display;
        del("Hello Raju");
    }
}
```

Output:

``` text
Hello Raju
```

### Why use delegates?

-   Callbacks
-   Passing methods as arguments
-   Event handling
-   Flexible method invocation

A **multicast delegate** can reference multiple methods. Invoking it
invokes its subscribed methods in invocation-list order.

Built-in delegate types include:

-   `Action`: represents a method that returns `void`.
-   `Func`: represents a method that returns a value.
-   `Predicate<T>`: represents a method that returns a Boolean for an
    input of type `T`.

------------------------------------------------------------------------

## 9. What are Events in C#?

### Answer

An event is a notification mechanism based on delegates. It commonly
follows the Publisher--Subscriber pattern.

-   **Publisher:** Declares and raises the event.
-   **Subscriber:** Registers an event handler to receive the
    notification.

``` csharp
public class Student
{
    public event Action<string>? StudentRegistered;

    public void Register()
    {
        Console.WriteLine("Student registered");
        StudentRegistered?.Invoke("Raju");
    }
}

public class Program
{
    public static void Main()
    {
        Student student = new Student();

        student.StudentRegistered += name =>
            Console.WriteLine($"Email sent to {name}");

        student.StudentRegistered += name =>
            Console.WriteLine($"SMS sent to {name}");

        student.Register();
    }
}
```

### Delegate vs Event

-   A delegate is a type that represents method references.
-   An event exposes a controlled subscription mechanism based on a
    delegate.
-   External code can normally subscribe and unsubscribe using `+=` and
    `-=`.
-   Only the declaring type can normally raise its event.

Events are useful for notifications and loosely coupled communication.

------------------------------------------------------------------------

## 10. What are Lambda Expressions?

### Answer

A lambda expression is a concise way to define an anonymous function. It
uses the `=>` lambda operator to separate input parameters from the
expression or statement body.

Syntax:

``` csharp
(parameters) => expression
```

Example:

``` csharp
Func<int, int> calculate = x => x * x;

Console.WriteLine(calculate(5)); // 25
```

### Lambda with LINQ

``` csharp
List<int> numbers = new List<int> { 10, 20, 30, 40, 50 };

var result = numbers
    .Where(x => x > 20)
    .ToList();
```

The result contains `30`, `40`, and `50`.

Lambda expressions are commonly used with LINQ, delegates, callbacks,
and event handlers.

------------------------------------------------------------------------

## 11. What is LINQ? Explain IEnumerable and IQueryable.

### Answer

LINQ stands for **Language Integrated Query**. It allows developers to
query and manipulate data using C# syntax. The main LINQ
extension-method namespace is `System.Linq`.

Common operations include filtering, projection, sorting, grouping,
joining, and aggregation.

### Where() vs Select()

-   `Where()` filters elements based on a condition.
-   `Select()` projects each element into a new form.

``` csharp
var names = students
    .Where(s => s.Marks >= 60)
    .Select(s => s.Name)
    .ToList();
```

### IEnumerable vs IQueryable

  -----------------------------------------------------------------------
  IEnumerable`<T>`{=html}             IQueryable`<T>`{=html}
  ----------------------------------- -----------------------------------
  Represents a sequence of elements   Represents a queryable data source

  LINQ-to-Objects uses delegates      Query providers receive expression
                                      trees

  LINQ-to-Objects filtering runs in   A provider may translate query
  the application                     expressions into a remote query
                                      such as SQL

  Commonly used for in-memory         Commonly used with providers such
  collections                         as EF Core
  -----------------------------------------------------------------------

Neither interface alone guarantees where the data is stored or where
every operation executes. Behaviour depends on the underlying
implementation and provider.

### LINQ with Entity Framework Core

``` csharp
var students = await dbContext.Students
    .Where(s => s.Marks >= 60)
    .Select(s => new
    {
        s.Name,
        s.Marks
    })
    .ToListAsync();
```

-   `Where()` adds a filter.
-   `Select()` specifies the projected fields.
-   `ToListAsync()` executes the query asynchronously.
-   EF Core translates the supported query expression into SQL and
    materializes the results.

Conceptually, the SQL is similar to:

``` sql
SELECT Name, Marks
FROM Students
WHERE Marks >= 60;
```

------------------------------------------------------------------------

## 12. What are async and await in C#?

### Answer

Asynchronous programming allows an application to start an operation and
continue doing other work while waiting for that operation to complete.

-   `async` marks a method or lambda as asynchronous and allows the use
    of `await`.
-   `await` asynchronously waits for an awaitable operation to complete.

``` csharp
public async Task<Student?> GetStudentAsync(int id)
{
    var student = await _context.Students
        .FirstOrDefaultAsync(s => s.Id == id);

    return student;
}
```

### Synchronous vs Asynchronous

-   A synchronous call blocks the calling thread until the operation
    returns.
-   An asynchronous I/O call can release the thread while the I/O
    operation is pending, allowing the application to use that thread
    for other work.

### Does async/await create a new thread?

No. `async` and `await` do not automatically create a new thread.
I/O-bound operations such as database calls and HTTP requests can wait
asynchronously without occupying a worker thread for the entire wait.

### Why use async/await in ASP.NET Core?

-   Better thread utilization during I/O waits
-   Improved scalability under concurrent I/O workloads
-   Non-blocking request handling
-   Clearer asynchronous code

Use `Task` or `Task<T>` for most asynchronous methods. Avoid
`async void` except for event handlers.

------------------------------------------------------------------------

## 13. What is the difference between Task, Thread, and ThreadPool?

### Answer

**Thread:** An execution thread scheduled by the operating system. A
thread can be created explicitly using `Thread`.

**Task:** Represents an asynchronous operation or unit of work. It is
part of the Task Parallel Library (TPL). A Task is not itself a thread.

**ThreadPool:** A runtime-managed pool of reusable worker threads. It
avoids the overhead of creating a dedicated thread for every unit of
work.

### Examples

Create a thread:

``` csharp
Thread thread = new Thread(() =>
{
    Console.WriteLine("Thread is running");
});

thread.Start();
```

Schedule CPU-bound work using Task.Run:

``` csharp
Task task = Task.Run(() =>
{
    Console.WriteLine("Task is running");
});

await task;
```

Queue work to the ThreadPool:

``` csharp
ThreadPool.QueueUserWorkItem(state =>
{
    Console.WriteLine("ThreadPool work is running");
});
```

### Comparison

  -----------------------------------------------------------------------
  Feature           Thread            Task              ThreadPool
  ----------------- ----------------- ----------------- -----------------
  Meaning           Execution thread  Represents work   Pool of reusable
                                      or an operation   worker threads

  Main purpose      Dedicated         Composing and     Efficient reuse
                    execution and     tracking          of worker threads
                    thread control    asynchronous work 

  Creates a new     Explicit          Not necessarily   Reuses pool
  thread?           construction                        threads
                    creates a thread                    

  Abstraction       Lower-level       Higher-level      Runtime-managed
                                                        infrastructure
  -----------------------------------------------------------------------

**Does every Task create a new Thread?** No. `Task.Run()` usually
schedules CPU-bound work on a ThreadPool thread. I/O-bound asynchronous
operations can complete without occupying a worker thread while waiting.

------------------------------------------------------------------------

## 14. What is the difference between const, readonly, and static readonly?

### Answer

**const** - A compile-time constant. - Must be assigned at
declaration. - Cannot be changed. - Is implicitly static. - Must be
initialized with a constant expression.

**readonly** - A field that can be assigned at declaration or in an
instance constructor. - Cannot be reassigned after construction. - Is an
instance field unless also declared static.

**static readonly** - A field shared by the class rather than each
instance. - Can be initialized at declaration or in a static
constructor. - Cannot be reassigned after static initialization
completes.

``` csharp
public class Employee
{
    public const int RetirementAge = 60;

    public readonly int EmployeeId;

    public static readonly string CompanyName = "ABC Ltd";

    public Employee(int id)
    {
        EmployeeId = id;
    }
}
```

### Comparison

  -----------------------------------------------------------------------
  Feature           const             readonly          static readonly
  ----------------- ----------------- ----------------- -----------------
  Assignment        Declaration only  Declaration or    Declaration or
                                      instance          static
                                      constructor       constructor

  Compile-time      Yes               No                No
  constant                                              

  Shared by all     Yes               No                Yes
  instances                                             

  Reassignment      No                No                No
  after                                                 
  initialization                                        
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. What is the difference between an Abstract Class and an Interface?

### Answer

An **abstract class** is a base class that cannot be instantiated
directly. It can contain abstract members, implemented methods, fields,
properties, and constructors.

An **interface** defines a contract that a type can implement. Modern C#
interfaces can also contain default implementations and other supported
member types.

### Abstract class example

``` csharp
public abstract class Animal
{
    public abstract void MakeSound();

    public void Eat()
    {
        Console.WriteLine("Eating");
    }

    protected Animal()
    {
    }
}
```

### Interface example

``` csharp
public interface IAnimal
{
    void MakeSound();
}

public class Dog : IAnimal
{
    public void MakeSound()
    {
        Console.WriteLine("Dog is barking");
    }
}
```

### Comparison

  -----------------------------------------------------------------------
  Feature                 Abstract Class          Interface
  ----------------------- ----------------------- -----------------------
  Direct instantiation    Not allowed             Not allowed

  Constructors            Yes                     No instance
                                                  constructors

  Instance fields         Yes                     No instance fields

  Implemented methods     Yes                     Default implementations
                                                  are supported

  Class inheritance       A class can inherit one A class can implement
                          class                   multiple interfaces

  Main purpose            Share common state and  Define a
                          behaviour               contract/capability
  -----------------------------------------------------------------------

### ASP.NET Core example

``` csharp
public interface IStudentService
{
    Task<Student?> GetStudentAsync(int id);
}

public class StudentService : IStudentService
{
    public async Task<Student?> GetStudentAsync(int id)
    {
        // Database logic goes here.
        return await Task.FromResult<Student?>(null);
    }
}
```

The controller can depend on `IStudentService`, while Dependency
Injection supplies an implementation.

------------------------------------------------------------------------

## 16. What is Method Overloading and Method Overriding?

### Method Overloading

Method overloading means defining multiple methods with the same name
but different parameter lists. It is commonly described as compile-time
polymorphism.

``` csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

Changing only the return type is not enough to overload a method.

### Method Overriding

Method overriding means providing a derived-class implementation of an
inherited virtual or abstract member. It enables runtime polymorphism.

``` csharp
public class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal sound");
    }
}

public class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog barking");
    }
}

Animal animal = new Dog();
animal.Sound(); // Dog barking
```

### virtual, override, and new

-   `virtual`: Allows a base-class method to be overridden.
-   `override`: Supplies the derived-class implementation of an
    overridable member.
-   `new`: Hides an inherited member; it does not override it.

------------------------------------------------------------------------

## 17. What is Encapsulation in C#?

### Answer

Encapsulation is an OOP principle that combines data and behaviour
inside a class and controls access to the internal state.

It is commonly implemented using private fields and public properties or
methods. Validation can be applied before changing internal data.

``` csharp
public class Student
{
    private decimal _fees;

    public decimal Fees
    {
        get { return _fees; }
        set
        {
            if (value < 0)
                throw new ArgumentException("Fees cannot be negative.");

            _fees = value;
        }
    }
}
```

The private field `_fees` cannot be accessed directly from outside the
class. The public property provides controlled access and rejects
negative values.

### Access modifiers

  -----------------------------------------------------------------------
  Modifier                            Meaning
  ----------------------------------- -----------------------------------
  `public`                            Accessible wherever the containing
                                      type is accessible

  `private`                           Accessible within the declaring
                                      type

  `protected`                         Accessible within the declaring
                                      type and derived types

  `internal`                          Accessible within the same assembly

  `protected internal`                Accessible within the same assembly
                                      or from derived types

  `private protected`                 Accessible from derived types
                                      within the same assembly
  -----------------------------------------------------------------------

**Interview answer:** Encapsulation combines data and methods in a class
and restricts direct access to internal data. Private fields and public
properties or methods provide controlled access, validation, and
protection of object state.

------------------------------------------------------------------------

## 18. What is Abstraction in C#?

### Answer

Abstraction is an OOP principle that exposes essential operations while
hiding unnecessary implementation details.

It focuses on **what an object does**, rather than exposing all the
details of how it does it.

Abstraction can be achieved using: - Interfaces - Abstract classes

### Example using an interface

``` csharp
public interface IStudentService
{
    Task<Student?> GetStudentAsync(int id);
}

public class StudentService : IStudentService
{
    public async Task<Student?> GetStudentAsync(int id)
    {
        // Implementation details: retrieve the student from a database.
        return await Task.FromResult<Student?>(null);
    }
}
```

A controller can use `IStudentService` without knowing the database
implementation details.

### Abstraction vs Encapsulation

  -----------------------------------------------------------------------
  Abstraction                         Encapsulation
  ----------------------------------- -----------------------------------
  Hides implementation complexity     Controls access to internal state

  Focuses on what an object does      Focuses on protecting how data is
                                      accessed or changed

  Commonly achieved through           Commonly achieved through access
  interfaces and abstract classes     modifiers, properties, and methods
  -----------------------------------------------------------------------

### Interview answer

"Abstraction is an OOP principle that hides implementation details and
exposes only the required functionality. In C#, we commonly achieve
abstraction using interfaces and abstract classes. For example, in
ASP.NET Core, a controller can depend on an `IStudentService` interface
without knowing how the service retrieves data from the database."

------------------------------------------------------------------------

# Quick Revision -- Key Points

1.  Value types copy their values; reference types copy references.
2.  Stack generally follows LIFO; the managed heap stores managed
    objects.
3.  GC reclaims unreachable managed objects.
4.  `IDisposable` provides deterministic resource cleanup.
5.  A finalizer is not a predictable substitute for `Dispose()`.
6.  Boxing converts a value type to `object` or a compatible interface
    type.
7.  Generics provide reusable, type-safe code.
8.  Delegates are type-safe method references.
9.  Events provide a publisher--subscriber notification mechanism.
10. Lambda expressions define concise anonymous functions.
11. LINQ queries and transforms data.
12. `async`/`await` supports asynchronous programming and does not
    automatically create threads.
13. A Task represents work; it is not a thread.
14. `const` is a compile-time constant; `readonly` is assigned during
    initialization.
15. Abstract classes can contain state and implementation; interfaces
    define contracts.
16. Overloading is compile-time polymorphism; overriding enables runtime
    polymorphism.
17. Encapsulation controls access to internal data.
18. Abstraction hides implementation details and exposes essential
    functionality.

------------------------------------------------------------------------

# Suggested Practice

For each topic, practise explaining the definition, giving a short code
example, describing a real-world use case, and answering one follow-up
question. Prioritize explaining the reasoning rather than memorizing
definitions.
