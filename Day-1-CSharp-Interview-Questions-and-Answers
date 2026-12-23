# .net_interview_daywise


# Day 1 -- C# Fundamentals & Experienced Developer Interview Questions

**Training level:** Beginner → Intermediate → Experienced\
**Technology:** C# and .NET\
**Purpose:** Study notes and interview-ready answers

------------------------------------------------------------------------

## 1. What is C# and why do we use it?

**Answer:**

C# is a modern, object-oriented and type-safe programming language
developed by Microsoft. It runs on the .NET platform and is used to
build web applications, desktop applications, REST APIs, cloud
applications and enterprise software.

C# provides features such as:

-   Object-oriented programming.
-   Strong type checking.
-   Automatic memory management through Garbage Collection.
-   Exception handling.
-   Asynchronous programming.
-   Integration with the .NET libraries and runtime.

**Example:**

``` csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello, C# Developer!");
    }
}
```

**How a C# program runs:**

1.  We write C# source code.
2.  The Roslyn C# compiler compiles it into Intermediate Language (IL).
3.  The .NET runtime uses the JIT compiler to compile IL into native
    machine code when needed.
4.  The processor executes the native code.

------------------------------------------------------------------------

## 2. What is type safety in C#?

**Answer:**

Type safety means that values are used according to their declared
types. The compiler catches many invalid type operations before the
program runs.

Type safety helps prevent programming errors and makes applications more
reliable.

**Example:**

``` csharp
int age = 25;       // Valid
string name = "Raju"; // Valid

// int marks = "Raju"; // Compile-time error
```

A string cannot be directly assigned to an integer variable because the
types are incompatible.

**Interview point:** Type safety is not the same as application
security. It is a language and runtime feature that helps ensure
type-correct operations.

------------------------------------------------------------------------

## 3. What is the difference between C# and .NET?

**Answer:**

C# is a programming language. It provides syntax, keywords, data types
and language features used to write application code.

.NET is a development platform. It provides a runtime, libraries, SDKs
and tools used to build and execute applications.

  -----------------------------------------------------------------------
  C#                                  .NET
  ----------------------------------- -----------------------------------
  Programming language                Development platform

  Provides syntax and language        Provides runtime, libraries and
  features                            tools

  Examples: `int`, `class`, `if`      Examples: CLR, Base Class Library
                                      (BCL)
  -----------------------------------------------------------------------

**Example:**

``` csharp
using System;

class Program
{
    static void Main()
    {
        int age = 25;
        Console.WriteLine(age);
    }
}
```

-   `int` and `class` are C# language features.
-   `Console.WriteLine()` is functionality provided by the .NET
    libraries.
-   The CLR manages execution of the application.

------------------------------------------------------------------------

## 4. What are data types in C#?

**Answer:**

A data type specifies the kind of value a variable can store and the
operations that can be performed on that value.

C# types are commonly grouped into value types and reference types.

### Value types

Value types contain their data directly. Examples include:

-   `int`
-   `bool`
-   `char`
-   `double`
-   `decimal`
-   `struct`
-   `enum`

**Example:**

``` csharp
int a = 5;
int b = a;

b = 10;

Console.WriteLine(a); // 5
Console.WriteLine(b); // 10
```

When `a` is assigned to `b`, the value is copied. The two variables then
hold independent values.

### Reference types

Reference-type variables hold references to objects. Examples include:

-   `class`
-   `string`
-   arrays
-   delegates
-   interfaces (variables of interface type refer to implementing
    objects)

**Example:**

``` csharp
class Student
{
    public string Name = "";
}

class Program
{
    static void Main()
    {
        Student a = new Student();
        a.Name = "Raju";

        Student b = a;
        b.Name = "Amit";

        Console.WriteLine(a.Name); // Amit
        Console.WriteLine(b.Name); // Amit
    }
}
```

Both variables refer to the same Student object. Changing the object
through `b` is visible through `a`.

------------------------------------------------------------------------

## 5. What is the difference between Stack and Heap memory?

**Answer:**

The stack is used for method execution frames and associated local data.
Stack frames are managed as methods are called and return. The stack
follows a last-in, first-out (LIFO) pattern.

The managed heap is an area where .NET allocates objects. The Garbage
Collector manages the reclamation of memory occupied by unreachable
managed objects. The heap is not a FIFO or LIFO data structure.

**Example:**

``` csharp
class Student
{
    public string Name = "";
}

class Program
{
    static void Main()
    {
        int age = 25;
        Student student = new Student();

        student.Name = "Raju";

        Console.WriteLine(age);
        Console.WriteLine(student.Name);
    }
}
```

-   `Main()` has a method execution frame.
-   `age` is a local value-type variable.
-   `student` is a local reference variable.
-   The `Student` object created by `new Student()` is allocated on the
    managed heap.

**Important interview correction:** It is not accurate to say that all
value types are stored on the stack and all reference types are stored
on the heap. A value-type field inside a heap-allocated object is stored
as part of that object. Actual storage depends on context and runtime
implementation.

------------------------------------------------------------------------

## 6. What is Garbage Collection in .NET?

**Answer:**

Garbage Collection (GC) is an automatic memory-management mechanism in
.NET. It identifies managed objects that are no longer reachable from GC
roots and reclaims their memory during collection.

The CLR provides and manages the Garbage Collector.

### What are Generation 0, Generation 1 and Generation 2?

.NET uses generations to make collection more efficient:

-   **Generation 0:** Newly allocated, short-lived objects are generally
    collected here first.
-   **Generation 1:** Objects that survive a Gen 0 collection can be
    promoted to Gen 1. It acts as a buffer between short-lived and
    long-lived objects.
-   **Generation 2:** Objects that survive Gen 1 collection can be
    promoted to Gen 2. This generation generally contains longer-lived
    objects.

**Example:**

``` csharp
class Student
{
    public string Name = "";
}

class Program
{
    static void Main()
    {
        Student student1 = new Student();
        Student student2 = new Student();

        student1.Name = "Raju";
        student2.Name = "Amit";

        student1 = null;
        student2 = null;

        // If no other references exist, both objects
        // are eligible for garbage collection.
    }
}
```

If 100 Student objects are created and 80 become unreachable:

-   The 80 unreachable objects become eligible for collection.
-   The 20 reachable objects remain alive.
-   The GC reclaims eligible objects when an appropriate collection
    occurs; collection is not necessarily immediate.

------------------------------------------------------------------------

## 7. What is the difference between Garbage Collection and IDisposable?

**Answer:**

Garbage Collection manages memory for unreachable managed objects.
`IDisposable` provides a standard way to release resources
deterministically, such as file handles, streams and database
connections.

The `using` statement or declaration ensures that `Dispose()` is called
when the scope ends, including when an exception leaves the scope.

**Example using a SQL Server connection:**

``` csharp
using Microsoft.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString =
            "Server=.;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;";

        using (SqlConnection connection =
               new SqlConnection(connectionString))
        {
            connection.Open();

            Console.WriteLine("Database connected!");
        } // Dispose() is called automatically here.
    }
}
```

**What happens?**

1.  A `SqlConnection` object is created.
2.  `Open()` opens the connection.
3.  Database operations can be performed.
4.  When execution leaves the `using` block, `Dispose()` is called.
5.  The connection is closed and its resources are released.

**Important:** Garbage Collection does not guarantee immediate cleanup
of unmanaged resources. Connection pooling may also retain an underlying
physical database connection for reuse.

------------------------------------------------------------------------

## 8. What are Boxing and Unboxing in C#?

**Answer:**

Boxing converts a value type into an `object` or a compatible interface
type. It generally creates a boxed object on the managed heap.

Unboxing extracts the value type from a boxed object. An explicit cast
is normally required.

**Boxing example:**

``` csharp
int number = 10;

object obj = number; // Boxing
```

**Unboxing example:**

``` csharp
object obj = 100; // Boxing

int result = (int)obj; // Unboxing

Console.WriteLine(result);
```

**Performance impact:**

-   Boxing can allocate an object on the managed heap.
-   Unboxing requires a type check and value extraction.
-   Repeated boxing can increase allocations and GC pressure.
-   Generic collections such as `List<int>` avoid boxing for ordinary
    storage and retrieval of integers.

------------------------------------------------------------------------

## 9. What are Generics in C#?

**Answer:**

Generics allow us to create reusable classes, methods, interfaces and
delegates that work with different types while maintaining compile-time
type safety.

`T` is a common name for a type parameter. It is a placeholder for a
type supplied when the generic type or method is used.

**Example using List`<T>`{=html}:**

``` csharp
List<int> numbers = new List<int>();

numbers.Add(10);
numbers.Add(20);
numbers.Add(30);

int result = numbers[0];

Console.WriteLine(result);
```

**Generic class example:**

``` csharp
class Repository<T>
{
    public void Add(T data)
    {
        Console.WriteLine(data);
    }
}

class Program
{
    static void Main()
    {
        Repository<int> intRepository = new Repository<int>();
        intRepository.Add(100);

        Repository<string> stringRepository =
            new Repository<string>();

        stringRepository.Add("Raju");
    }
}
```

**Why use Generics?**

1.  Type safety.
2.  Code reusability.
3.  Less casting.
4.  Avoidance of unnecessary boxing for value types.
5.  Clearer APIs.

------------------------------------------------------------------------

## 10. What is a Delegate in C#?

**Answer:**

A delegate is a type-safe reference to a method. It can hold a reference
to a method whose signature matches the delegate declaration and can
invoke that method.

Delegates are commonly used for callbacks, event handling and passing
behavior as an argument.

**Example:**

``` csharp
using System;

delegate void MyDelegate(string message);

class Program
{
    static void ShowMessage(string message)
    {
        Console.WriteLine(message);
    }

    static void Main()
    {
        MyDelegate obj = ShowMessage;
        obj("Hello Raju");
    }
}
```

**Output:**

``` text
Hello Raju
```

### Are delegates like pointers?

Delegates and function pointers both provide ways to refer to callable
code, but they are not the same.

-   Delegates are managed, type-safe objects.
-   A delegate can reference an instance method and its target object.
-   Delegates support multicast invocation.
-   C# also has function-pointer features for lower-level scenarios,
    with different safety and interoperability characteristics.

### What is a multicast delegate?

A multicast delegate can reference more than one method.

``` csharp
using System;

delegate void Notification(string message);

class Program
{
    static void SendEmail(string message)
    {
        Console.WriteLine("Email: " + message);
    }

    static void SendSMS(string message)
    {
        Console.WriteLine("SMS: " + message);
    }

    static void Main()
    {
        Notification notify = SendEmail;
        notify += SendSMS;

        notify("Order placed successfully");
    }
}
```

------------------------------------------------------------------------

## 11. What is an Event in C#?

**Answer:**

An event is a notification mechanism in C#. It allows a publisher object
to notify subscribed objects when something happens.

Events are based on delegates. The publisher raises the event, and
subscribers provide methods to run when the event occurs.

**Real-world example:** When a student registers, the application may
notify an administrator and trigger email or SMS processing.

**Example:**

``` csharp
using System;

class Student
{
    public event Action<string>? StudentRegistered;

    public void Register(string name)
    {
        Console.WriteLine("Student registered");

        StudentRegistered?.Invoke(name);
    }
}

class Program
{
    static void Main()
    {
        Student student = new Student();

        student.StudentRegistered += name =>
            Console.WriteLine("Email sent to " + name);

        student.StudentRegistered += name =>
            Console.WriteLine("Admin notified: " + name);

        student.Register("Raju");
    }
}
```

### What is the difference between Delegate and Event?

  -----------------------------------------------------------------------
  Delegate                            Event
  ----------------------------------- -----------------------------------
  Holds method references             Provides a notification mechanism

  Can be invoked through an           Normally raised by the declaring
  accessible delegate variable        publisher class

  Can be assigned or invoked by code  External subscribers can subscribe
  that can access the delegate        and unsubscribe, but cannot
  variable                            directly raise the event

  Can support multicast invocation    Uses a delegate type internally
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. What is a Lambda Expression in C#?

**Answer:**

A lambda expression is a concise way to write an anonymous function in
C#. It uses the lambda operator `=>` to separate the input parameters
from the expression or statement body.

Lambda expressions are commonly used with LINQ, delegates, `Func`,
`Action` and other APIs that accept delegates or expression trees.

**Syntax:**

``` csharp
(parameters) => expression
```

**Example -- Addition:**

``` csharp
Func<int, int, int> add = (a, b) => a + b;

Console.WriteLine(add(10, 20)); // 30
```

**Example -- Filtering:**

``` csharp
int[] numbers = { 10, 20, 30, 40, 50 };

var result = numbers.Where(x => x > 20);

foreach (var item in result)
{
    Console.WriteLine(item);
}
```

**Output:**

``` text
30
40
50
```

------------------------------------------------------------------------

## 13. What is LINQ in C#?

**Answer:**

LINQ stands for Language Integrated Query. It provides query
capabilities in C# for working with collections, databases and other
supported data sources.

The main LINQ namespace is `System.Linq`.

LINQ can filter, project, sort, group and aggregate data.

**Example:**

``` csharp
using System;
using System.Linq;

class Program
{
    static void Main()
    {
        int[] numbers = { 10, 20, 30, 40, 50 };

        var result = numbers.Where(x => x > 25);

        foreach (var item in result)
        {
            Console.WriteLine(item);
        }
    }
}
```

**Common LINQ methods:**

  -----------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------
  `Where()`                           Filters elements

  `Select()`                          Projects elements into a new form

  `OrderBy()`                         Sorts in ascending order

  `OrderByDescending()`               Sorts in descending order

  `FirstOrDefault()`                  Returns the first element or
                                      default

  `SingleOrDefault()`                 Returns the only element or
                                      default; throws if multiple
                                      elements match

  `Any()`                             Checks whether any element matches

  `All()`                             Checks whether all elements satisfy
                                      a condition

  `Count()`                           Counts elements

  `GroupBy()`                         Groups elements by a key
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. What is the difference between IEnumerable and IQueryable?

**Answer:**

`IEnumerable<T>` represents a sequence that can be enumerated. It is
commonly used for in-memory collections such as arrays and lists. LINQ
to Objects uses delegates to process the sequence.

`IQueryable<T>` represents a query that can be described using
expression trees and processed by a query provider. A provider such as
EF Core can translate supported expressions into SQL and execute them on
the database server.

  -----------------------------------------------------------------------
  IEnumerable                         IQueryable
  ----------------------------------- -----------------------------------
  Represents an enumerable sequence   Represents a provider-based query

  Commonly used for in-memory data    Commonly used for remote data
                                      sources

  LINQ to Objects uses delegates      Uses expression trees and a query
                                      provider

  Filtering is performed by the       A provider may translate filtering
  enumerator/provider handling the    to the data source
  sequence                            
  -----------------------------------------------------------------------

**IEnumerable example with EF Core:**

``` csharp
IEnumerable<Student> students =
    dbContext.Students.ToList();

var result = students.Where(x => x.Age > 18);
```

`ToList()` executes the database query and loads the records. The
subsequent `Where()` filters the loaded data in application memory.

**IQueryable example with EF Core:**

``` csharp
IQueryable<Student> students =
    dbContext.Students;

var result = students.Where(x => x.Age > 18);

var data = result.ToList();
```

The filtering expression can be translated into SQL by EF Core. The
query is executed when `ToList()` is called.

**Important:** `IQueryable` does not guarantee SQL translation. The
behavior depends on the query provider and whether it supports the
expression.

------------------------------------------------------------------------

## 15. What is the difference between Synchronous and Asynchronous programming?

**Answer:**

In synchronous programming, an operation runs in sequence. The calling
thread waits for the operation to finish before continuing.

In asynchronous programming, an operation can be started and the method
can asynchronously wait for its completion. For I/O-bound operations,
the thread does not need to remain blocked while the I/O is pending.

### What are async and await?

-   `async` marks a method or lambda as asynchronous and enables the use
    of `await` inside it.
-   `await` asynchronously waits for an awaitable operation to complete.
-   `Task` represents an asynchronous operation.
-   `Task<T>` represents an asynchronous operation that produces a value
    of type `T`.

**Example:**

``` csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        Console.WriteLine("Start");

        await Task.Delay(3000);

        Console.WriteLine("Completed");
    }
}
```

**Real-world Web API example:**

``` csharp
public async Task<Student?> GetStudentAsync(int id)
{
    return await _dbContext.Students
        .FirstOrDefaultAsync(s => s.Id == id);
}
```

Asynchronous database APIs allow the request thread to be available for
other work while the database operation is pending.

------------------------------------------------------------------------

## 16. What are Nullable Value Types and Nullable Reference Types?

**Answer:**

A nullable value type allows a value-type variable to represent either a
value or `null`. The syntax is `T?`, such as `int?`.

Nullable reference types are a compiler feature that uses annotations
and analysis to indicate whether a reference is intended to be nullable.
They help identify possible null-related problems at compile time.

**Nullable value type example:**

``` csharp
int age = 25;
int? optionalAge = null;
```

-   `int` cannot contain null.
-   `int?` can contain an integer or null.

**Nullable reference type example:**

``` csharp
#nullable enable

string name = "Raju";
string? address = null;
```

-   `string` is intended to be non-null.
-   `string?` is allowed to contain null.

**Null-coalescing example:**

``` csharp
string? name = null;

string result = name ?? "Unknown";

Console.WriteLine(result); // Unknown
```

**Important:** Nullable reference types provide compile-time analysis
and warnings; they do not create a different runtime reference type or
automatically prevent null values at runtime.

------------------------------------------------------------------------

## 17. What are modern C# features such as var, dynamic, records and pattern matching?

### `var`

The compiler infers the variable's compile-time type from its
initializer.

``` csharp
var name = "Raju"; // string
var age = 25;      // int
```

`var` is still statically typed; it is not the same as `dynamic`.

### `dynamic`

Type checking for dynamic operations is deferred until runtime.

``` csharp
dynamic value = 100;
value = "Hello";

Console.WriteLine(value);
```

### Object initializer

An object initializer sets accessible members as an object is created.

``` csharp
Student student = new Student
{
    Id = 101,
    Name = "Raju"
};
```

### Records

Records provide value-based equality by default and are useful for
data-centric models.

``` csharp
public record Student(int Id, string Name);

var s1 = new Student(101, "Raju");
var s2 = new Student(101, "Raju");

Console.WriteLine(s1 == s2); // True
```

A positional record declared with `record` is a reference type by
default. `record struct` declares a value-type record.

### Pattern matching

Pattern matching tests whether a value matches a pattern and can
introduce a variable of the matched type.

``` csharp
object value = 100;

if (value is int number)
{
    Console.WriteLine(number);
}
```

------------------------------------------------------------------------

# Additional Day 1 Revision Questions

Use these as follow-up interview prompts. Try answering each without
reading the earlier explanations.

1.  What is the CLR, and what responsibilities does it have?
2.  What are CTS and CLS?
3.  What is the difference between the .NET SDK and .NET Runtime?
4.  What is the difference between `const` and `readonly`?
5.  What is the difference between method overloading and method
    overriding?
6.  What is the difference between an abstract class and an interface?
7.  What is encapsulation?
8.  What is inheritance?
9.  What is polymorphism?
10. What is the difference between `ref`, `out` and `in`?
11. What is the difference between `string` and `StringBuilder`?
12. What is deferred execution in LINQ?
13. What is the difference between `First()` and `FirstOrDefault()`?
14. What is a `CancellationToken`?
15. What is the difference between `Task` and `Thread`?
16. What is the purpose of a generic constraint?
17. What is the difference between `Action`, `Func` and `Predicate`?
18. What is the difference between `throw` and `throw ex`?
19. What is the purpose of `IDisposable` and the dispose pattern?
20. What is the difference between managed and unmanaged resources?

------------------------------------------------------------------------

# Day 1 Practical Coding Exercises

Complete these exercises in your `Day-01-CSharp-Fundamentals` folder.

1.  Create a Student class with ID, Name and three subject marks.
    Calculate the percentage and result.
2.  Create an array of 10 integers and find the largest and smallest
    values.
3.  Filter student records using LINQ to find students with marks
    greater than or equal to 60.
4.  Create a generic `Repository<T>` class with `Add()` and `GetAll()`
    methods.
5.  Create a delegate that can call two notification methods.
6.  Create a Student Registration event with email and administrator
    notification subscribers.
7.  Write an asynchronous method that simulates an I/O operation using
    `Task.Delay`.
8.  Compare `IEnumerable<Student>` and `IQueryable<Student>` using an EF
    Core query.
9.  Demonstrate boxing and unboxing.
10. Demonstrate `IDisposable` using a file or database resource.

------------------------------------------------------------------------

# Day 1 Interview Answering Strategy

For every technical interview question, structure your response in this
order:

1.  **Definition:** Explain what the concept means.
2.  **Purpose:** Explain why developers use it.
3.  **Internal working:** Explain how it works.
4.  **Practical example:** Show a short C# example.
5.  **Real-world application:** Explain where you would use it in an
    enterprise application.
6.  **Trade-offs:** Mention relevant performance considerations or
    common mistakes.

**Practice rule:** First answer each question in your own English
without reading the suggested answer. Then compare your explanation with
these notes and improve it.

**Day 1 target:** Understand the fundamentals, implement the examples
yourself and explain the concepts confidently in an experienced .NET
developer interview.
