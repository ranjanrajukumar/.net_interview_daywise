# Day 1 – Complete C# Interview Questions and Answers
## C# Fundamentals, OOP, Runtime, Memory Management, LINQ, Async Programming and Modern C#

**Purpose:** A detailed Day 1 interview-preparation guide for an experienced C#/.NET developer.

**How to use these notes**
- Read the question first and try to answer it aloud.
- Use the answer as a model for a clear, structured interview response.
- Practise the code snippets and explain what happens at runtime.
- Be precise: avoid oversimplifications such as “all value types are stored on the stack” or “async always creates a new thread.”

---

# 1. C# and .NET Fundamentals

### Q1. What is C#?
**Answer:**

C# is a modern, strongly typed, object-oriented programming language developed by Microsoft.

It is designed for building different kinds of applications, including web applications, APIs, desktop applications, cloud services, games and enterprise software.

C# code is compiled into Intermediate Language (IL). The .NET runtime executes that IL, using just-in-time compilation or other runtime compilation strategies to produce machine code.

C# provides features such as classes, interfaces, generics, delegates, events, LINQ, asynchronous programming and automatic memory management.

### Q2. What is .NET?
**Answer:**

.NET is a developer platform used to build and run applications. It includes a runtime, base class libraries, SDK tools, compilers and application frameworks.

The .NET runtime provides services such as garbage collection, exception handling, type safety and execution of managed code.

The .NET libraries provide reusable functionality for collections, files, networking, JSON, cryptography, database access and many other tasks.

ASP.NET Core is one of the application frameworks built on .NET and is commonly used to develop web applications and REST APIs.

### Q3. What is the difference between C# and .NET?
**Answer:**

C# is a programming language, whereas .NET is the platform on which C# applications commonly run.

C# defines the syntax and language features used to write the application.

.NET provides the runtime, libraries, SDK, compiler tooling and application frameworks required to build and execute the application.

C# is not the only language that can target .NET; languages such as F# and Visual Basic can also be used.

### Q4. What does strongly typed mean in C#?
**Answer:**

C# is strongly typed because variables and expressions have defined types, and the compiler checks whether operations are valid for those types.

For example, assigning a string directly to an integer variable is not allowed without an appropriate conversion.

```csharp
int age = 25;
// age = "twenty-five"; // Compile-time error
```

Strong typing helps identify many programming mistakes during compilation rather than allowing invalid operations to continue unnoticed at runtime.

### Q5. What is the difference between a compiler error and a runtime error?
**Answer:**

A compiler error is reported when the source code violates language or type rules and cannot be compiled successfully.

A runtime error occurs while the compiled application is executing. Examples include a `NullReferenceException`, `DivideByZeroException` or an unsuccessful file access.

Some errors, such as invalid input or unavailable network resources, must be handled through validation and exception handling at runtime.

---

# 2. Data Types, Value Types and Reference Types

### Q6. What are value types and reference types in C#?
**Answer:**

A value-type variable contains its value directly. Examples include `int`, `bool`, `char`, `double`, `decimal`, `struct` and `enum`.

A reference-type variable contains a reference to an object. Examples include classes, arrays, strings, delegates and interfaces.

When a value type is assigned to another variable, its value is copied. When a reference variable is assigned, the reference is copied, so both variables may refer to the same object.

```csharp
int a = 10;
int b = a;
b = 20;
// a is still 10

var first = new Student { Name = "Amit" };
var second = first;
second.Name = "Raj";
// first.Name is also "Raj"
```

The distinction is about value and reference semantics, not a universal rule that value types live on the stack and reference objects live on the heap. Actual storage depends on context and runtime implementation.

### Q7. Are all value types stored on the stack and all reference types stored on the heap?
**Answer:**

No. This is an oversimplification.

A value type may be stored in a stack frame, inside a heap-allocated object, in a register or in another runtime-managed location.

For example, an integer field inside a class object is stored as part of that object. It is not a separate stack allocation.

A reference-type object is generally allocated on the managed heap, while the variable holding its reference can be a local variable, field or array element.

The JIT compiler can also optimize storage, so it is better to explain value and reference semantics rather than claim a fixed memory location for every variable.

### Q8. What is the difference between a class and a struct?
**Answer:**

A class is a reference type, while a struct is a value type.

A class variable stores a reference to an object. Assigning one class variable to another copies the reference.

A struct variable contains the struct's value. Assigning one struct variable to another copies the value.

Classes support inheritance from another class. Structs cannot inherit from another user-defined struct or class, although they can implement interfaces.

Structs are useful for small value-like data, while classes are generally suitable for objects with identity, shared mutable state or more complex lifecycle requirements.

### Q9. Is string a value type or a reference type?
**Answer:**

`string` is a reference type in C#.

However, strings are immutable. Once a string object is created, its character content cannot be changed.

Operations that appear to modify a string create a new string instead.

```csharp
string name = "Raj";
name = name + " Kumar";
```

The second statement creates a new string and assigns its reference to `name`. The original string remains unchanged.

### Q10. What is type casting and type conversion?
**Answer:**

Type conversion means changing a value from one data type to another.

An implicit conversion is performed automatically when the conversion is considered safe and permitted by the language.

An explicit conversion requires a cast because information may be lost or the conversion may fail.

```csharp
int number = 100;
long largeNumber = number;       // Implicit

double price = 99.75;
int wholePrice = (int)price;     // Explicit; fractional part is truncated
```

For string-to-number conversion, methods such as `Parse`, `TryParse` and `Convert` are commonly used.

### Q11. What is the difference between Parse and TryParse?
**Answer:**

`Parse` converts a valid string into a value, but it throws an exception if the input is invalid or cannot be converted.

`TryParse` attempts the conversion and returns `true` when successful or `false` when unsuccessful.

It also provides the converted value through an `out` parameter.

```csharp
if (int.TryParse("123", out int result))
{
    Console.WriteLine(result);
}
else
{
    Console.WriteLine("Invalid number");
}
```

`TryParse` is generally preferable when input may be invalid, such as user-entered form data.

### Q12. What is boxing and unboxing?
**Answer:**

Boxing converts a value type into an object reference or a compatible interface reference. The value is stored in a boxed object.

Unboxing extracts the value type from that boxed object and requires an explicit cast to the correct type.

```csharp
int number = 10;
object boxed = number;       // Boxing

int result = (int)boxed;     // Unboxing
```

Boxing can introduce allocation and runtime overhead. Generics help avoid unnecessary boxing when working with strongly typed collections and APIs.

---

# 3. Operators and Control Flow

### Q13. What categories of operators are available in C#?
**Answer:**

C# provides arithmetic, comparison, logical, assignment, bitwise, conditional, null-related and other operators.

Arithmetic operators include `+`, `-`, `*`, `/` and `%`.

Comparison operators include `==`, `!=`, `>`, `<`, `>=` and `<=`.

Logical operators include `&&`, `||` and `!`. Assignment operators include `=`, `+=` and `-=`.

The null-coalescing operator `??`, null-conditional operator `?.` and conditional operator `?:` are especially useful in everyday application code.

### Q14. What is the difference between `&&` and `&`?
**Answer:**

For Boolean expressions, `&&` is the conditional logical AND operator. It uses short-circuit evaluation: if the left side is false, the right side is not evaluated.

`&` can perform a Boolean AND operation, but it evaluates both operands. It is also used as a bitwise AND operator for integral types.

```csharp
if (user != null && user.IsActive)
{
    // Safe: user.IsActive is evaluated only when user is not null
}
```

Short-circuiting is useful when the second expression depends on the first expression being true.

### Q15. What is the ternary operator?
**Answer:**

The conditional or ternary operator `?:` is a compact expression that selects one of two values based on a Boolean condition.

```csharp
int age = 20;
string category = age >= 18 ? "Adult" : "Minor";
```

It is useful for simple conditional assignments or expressions. Complex nested ternary expressions can reduce readability, so an `if/else` statement may be better in those cases.

### Q16. Explain `??`, `??=` and `?.`.
**Answer:**

The null-coalescing operator `??` returns the left operand when it is not null; otherwise, it returns the right operand.

The null-coalescing assignment operator `??=` assigns a fallback value only when the left operand is null.

The null-conditional operator `?.` safely accesses a member only when the receiver is not null. It returns null when the receiver is null, subject to the result type.

```csharp
string? name = null;
string displayName = name ?? "Guest";

name ??= "Unknown";

int? length = name?.Length;
```

These operators reduce repetitive null checks and make intent clearer.

### Q17. What is the difference between if/else and switch?
**Answer:**

`if/else` is suitable for general Boolean conditions, ranges and combinations of expressions.

`switch` is useful when one expression is compared against multiple patterns or constant values.

A switch expression can return a value and is often concise for mapping one input to an output.

```csharp
string result = status switch
{
    1 => "Active",
    2 => "Inactive",
    _ => "Unknown"
};
```

The discard pattern `_` acts as the fallback arm in this example.

### Q18. Explain the different loops in C#.
**Answer:**

A `for` loop is useful when initialization, a condition and an iteration step are managed together, often when the number of iterations is known.

A `while` loop repeats while its condition is true and checks the condition before each iteration.

A `do/while` loop executes its body at least once because it checks the condition after the body.

A `foreach` loop iterates over elements in an enumerable sequence without requiring manual index management.

### Q19. What is the difference between break and continue?
**Answer:**

`break` terminates the nearest enclosing loop or switch statement.

`continue` skips the remaining statements in the current loop iteration and moves to the next iteration.

Use `break` when the required result has been found or further iteration is unnecessary.

Use `continue` when the current item should be skipped but the loop should continue processing other items.

---

# 4. Arrays, Strings and Collections

### Q20. What is an array in C#?
**Answer:**

An array is a collection of elements of the same type with a fixed length.

Array elements are accessed using zero-based indexes.

Arrays are useful when the number of elements is known or when fixed-size indexed storage is required.

```csharp
int[] numbers = { 10, 20, 30 };
Console.WriteLine(numbers[0]); // 10
```

An array's length cannot be changed after it is created. A new array must be created to use a different length.

### Q21. What is the difference between a one-dimensional, multidimensional and jagged array?
**Answer:**

A one-dimensional array stores elements in a single sequence.

A multidimensional array, such as `int[,]`, represents a rectangular structure with multiple dimensions.

A jagged array, such as `int[][]`, is an array whose elements are themselves arrays. Its inner arrays can have different lengths.

```csharp
int[] one = { 1, 2, 3 };
int[,] matrix = { { 1, 2 }, { 3, 4 } };
int[][] jagged = { new[] { 1 }, new[] { 2, 3 } };
```

Choose the structure that best represents the data and access pattern.

### Q22. What is the difference between an array and List<T>?
**Answer:**

An array has a fixed length after creation.

`List<T>` is a generic collection that can grow or shrink as items are added or removed.

Both provide indexed access and are suitable for storing elements of the same type.

A list provides convenient methods such as `Add`, `Remove`, `Contains` and `Sort`, while an array can be useful for fixed-size data and APIs that require arrays.

### Q23. Why are strings immutable in C#?
**Answer:**

String immutability means that the content of an existing string object cannot be changed.

This makes strings safer to share because one part of a program cannot unexpectedly modify the content observed by another part.

It also supports string interning and helps make strings suitable for use in many APIs and as dictionary keys.

Repeated concatenation in a loop can create many intermediate strings, so `StringBuilder` may be more appropriate for repeated modifications.

### Q24. What is StringBuilder?
**Answer:**

`StringBuilder` is a mutable character sequence provided by the .NET libraries.

Unlike `string`, it can append, insert, remove or replace content without creating a new string for every operation.

It is useful when a program performs many modifications, such as building a large report or constructing text inside a loop.

```csharp
var builder = new System.Text.StringBuilder();

for (int i = 1; i <= 3; i++)
{
    builder.Append(i).Append(' ');
}

string output = builder.ToString();
```

For a small number of simple concatenations, ordinary string interpolation or concatenation may be clearer.

---

# 5. Classes, Objects, Constructors and Members

### Q25. What is a class and what is an object?
**Answer:**

A class is a user-defined reference type that describes data and behaviour.

It can contain fields, properties, methods, constructors, events, indexers and nested types.

An object is an instance of a class created at runtime. Each object has its own instance state.

```csharp
public class Student
{
    public string Name { get; set; } = "";
}

Student student = new Student { Name = "Amit" };
```

Here, `Student` is the class and `student` refers to an instance of that class.

### Q26. What is a constructor?
**Answer:**

A constructor is a special member that runs when an instance of a class or struct is created.

It is commonly used to establish the initial state of an object and validate required input.

A constructor has the same name as its containing type and does not declare a return type.

C# supports parameterless and parameterized constructors, as well as constructor overloading and constructor chaining.

### Q27. What is a static constructor?
**Answer:**

A static constructor initializes static data or performs one-time initialization for a type.

It has no access modifier and takes no parameters.

It is invoked automatically by the runtime before the type is first used, subject to the language and runtime's type-initialization rules.

A type can have only one static constructor, and it cannot be called directly by application code.

### Q28. What is the difference between a field and a property?
**Answer:**

A field is a variable declared directly inside a type and stores data.

A property provides controlled access to data through `get` and/or `set` accessors.

Properties can validate values, restrict modification, calculate values or expose data without exposing the internal storage directly.

```csharp
private decimal _salary;

public decimal Salary
{
    get => _salary;
    set
    {
        if (value < 0)
            throw new ArgumentOutOfRangeException(nameof(value));

        _salary = value;
    }
}
```

Properties are generally preferred for a public object model because they preserve encapsulation and allow implementation details to evolve.

### Q29. What is the difference between an auto-property and a read-only property?
**Answer:**

An auto-property lets the compiler generate the backing storage automatically.

A property with both `get` and `set` allows reading and assigning through those accessors.

A get-only auto-property can be assigned during declaration or in the constructor, and cannot be assigned by ordinary callers afterward.

An `init` accessor permits assignment during object initialization but not ordinary later mutation.

### Q30. What is the `this` keyword?
**Answer:**

`this` refers to the current instance of a class or struct in an instance member.

It is commonly used to distinguish a field from a parameter with the same name.

It can also be used to pass the current instance to another method or to call another constructor using `this(...)`.

```csharp
public class Employee
{
    private readonly string name;

    public Employee(string name)
    {
        this.name = name;
    }
}
```

### Q31. What is an object initializer?
**Answer:**

An object initializer allows properties or accessible fields to be assigned as part of an object creation expression.

The constructor runs first; the initializer assignments are then applied.

```csharp
var student = new Student
{
    Name = "Ravi"
};
```

Object initializers make object creation concise, but they do not replace constructors when invariants must be enforced during construction.

### Q32. What is an indexer?
**Answer:**

An indexer allows an instance of a class or struct to be accessed using array-like syntax.

It is declared using the `this` keyword and can accept one or more parameters.

Indexers are useful when a type represents a collection, lookup structure or custom indexed data source.

```csharp
public class ScoreBoard
{
    private readonly int[] scores = new int[5];

    public int this[int index]
    {
        get => scores[index];
        set => scores[index] = value;
    }
}
```

Unlike a normal property, an indexer can accept parameters.

### Q33. What is a static class?
**Answer:**

A static class cannot be instantiated and cannot be used as a base class.

It can contain static members, such as methods, properties and fields.

Static classes are useful for stateless helper functionality, although dependency injection and instance services are often more suitable for application services that need dependencies, configuration or test substitutes.

### Q34. What is a sealed class?
**Answer:**

A sealed class prevents other classes from inheriting from it.

A sealed override method prevents further derived classes from overriding that particular virtual member.

Sealing can communicate a deliberate inheritance boundary and may enable certain runtime optimizations, but it should be used based on design requirements rather than automatically.

---

# 6. Object-Oriented Programming

### Q35. What are the four main principles of OOP?
**Answer:**

The four commonly described OOP principles are encapsulation, abstraction, inheritance and polymorphism.

Encapsulation protects an object's internal state and exposes controlled operations.

Abstraction exposes essential behaviour while hiding unnecessary implementation details.

Inheritance allows a derived type to reuse or specialize a base type's behaviour.

Polymorphism allows code to work with a common base type or interface while different implementations provide different behaviour.

### Q36. What is encapsulation?
**Answer:**

Encapsulation means combining data and related behaviour inside a type while controlling access to the internal state.

C# access modifiers such as `private`, `protected`, `internal` and `public` help define these boundaries.

Properties and methods can validate changes before they affect an object's state.

For example, a bank account should not expose its balance as an unrestricted public field. It can provide controlled deposit and withdrawal methods instead.

### Q37. What is abstraction?
**Answer:**

Abstraction means exposing the essential operations of a component while hiding implementation details that callers do not need.

Interfaces and abstract classes are common ways to express abstraction in C#.

For example, a payment service can expose an `IPaymentService` interface. The caller uses the contract without needing to know whether the implementation communicates with one payment provider or another.

Abstraction reduces coupling and makes implementations easier to replace and test.

### Q38. What is inheritance?
**Answer:**

Inheritance allows a class to derive from another class and reuse or specialize its accessible members.

The derived class can add new members and override inherited virtual or abstract members.

C# supports single class inheritance: a class can inherit directly from only one class.

A class can implement multiple interfaces, which provides a way to support multiple contracts without multiple class inheritance.

### Q39. What is polymorphism?
**Answer:**

Polymorphism means that a common contract can be used with different concrete implementations.

Compile-time polymorphism is commonly achieved through method overloading and operator overloading.

Runtime polymorphism is commonly achieved through virtual methods, abstract methods and interface implementations.

```csharp
public abstract class Shape
{
    public abstract double GetArea();
}

public class Circle : Shape
{
    public double Radius { get; set; }

    public override double GetArea() => Math.PI * Radius * Radius;
}
```

A `Shape` reference can refer to a `Circle` object, and the overridden implementation is selected at runtime.

### Q40. What is the difference between method overloading and method overriding?
**Answer:**

Overloading means defining multiple methods with the same name but different parameter lists in the same type or related scope.

Overriding means replacing an inherited virtual or abstract member in a derived class using the `override` keyword.

Overload resolution is determined at compile time using the available signatures and argument types.

The implementation of an overridden virtual member is selected at runtime based on the actual object type.

Return type alone is not sufficient to overload a method.

### Q41. What is method hiding in C#?
**Answer:**

Method hiding occurs when a derived class declares a member with the same name as a base-class member.

The `new` keyword can be used to make the intention explicit.

Unlike overriding, method hiding does not use virtual dispatch to select the implementation based on the runtime object type. The member selected depends on the compile-time type of the reference.

Use overriding when runtime polymorphism is intended. Use hiding only when the different member-selection behaviour is deliberate.

### Q42. What is the difference between an abstract class and an interface?
**Answer:**

An abstract class is a base class that cannot be instantiated directly. It can contain instance state, constructors, fields, implemented methods, abstract methods and properties.

An interface defines a contract that types can implement. A class or struct can implement multiple interfaces.

Modern C# interfaces can include default implementations and several kinds of members, but they do not provide ordinary per-instance fields or constructors.

Use an abstract class when related types need shared base state or implementation. Use an interface when unrelated types need to support a common capability or contract.

### Q43. Can a class inherit from multiple classes in C#?
**Answer:**

No. A C# class can directly inherit from only one class.

However, it can implement multiple interfaces.

This avoids the complexity of multiple class inheritance while still allowing a type to support multiple contracts.

```csharp
public class ReportService : IPrintable, IExportable
{
    public void Print() { }
    public void Export() { }
}
```

### Q44. What is the difference between `virtual`, `override`, `abstract` and `new`?
**Answer:**

`virtual` declares a base-class member that a derived class may override.

`override` supplies a new implementation for an inherited virtual or abstract member.

`abstract` declares a member without an implementation in the abstract type; a non-abstract derived class must provide the required implementation.

`new` hides an inherited member rather than overriding it.

These keywords express different inheritance and dispatch behaviours and should not be treated as interchangeable.

---

# 7. Generics and Generic Constraints

### Q45. What are generics in C#?
**Answer:**

Generics allow types and methods to work with type parameters rather than a single fixed data type.

They provide compile-time type safety and reduce the need for casting.

Generic collections such as `List<T>`, `Dictionary<TKey, TValue>` and `HashSet<T>` are widely used.

Generics can also improve performance by avoiding boxing when value types are used with generic APIs.

### Q46. What are generic constraints?
**Answer:**

Generic constraints restrict which types can be supplied for a generic type parameter.

They allow the compiler to know which operations and members are valid for that parameter.

Examples include `where T : class`, `where T : struct`, `where T : notnull`, `where T : new()`, and constraints requiring a base class or interface.

```csharp
public class Repository<T> where T : class
{
}
```

The constraint above requires `T` to be a reference type.

### Q47. Explain common generic constraints.
**Answer:**

`where T : class` requires a reference type.

`where T : struct` requires a non-nullable value type.

`where T : notnull` prevents nullable type arguments under the applicable nullable analysis rules.

`where T : new()` requires a public parameterless constructor.

A base-class or interface constraint requires the type argument to derive from or implement the specified type.

C# also supports constraints such as `unmanaged`, `Enum` and `Delegate` for more specialized scenarios.

### Q48. Why are generics preferred over using object?
**Answer:**

Generics preserve the actual element type, so the compiler can detect incompatible operations.

They reduce explicit casting and can avoid boxing for value types.

They also make APIs clearer because the expected type is visible in the method or class signature.

For example, `List<int>` is safer and more efficient for integer values than using a non-generic collection that stores everything as `object`.

---

# 8. Delegates, Events and Lambda Expressions

### Q49. What is a delegate?
**Answer:**

A delegate is a type-safe reference to one or more methods with a compatible signature.

A delegate defines the return type and parameter list of the methods it can reference.

Delegates are used for callbacks, event handling and passing behaviour as a parameter.

```csharp
public delegate int Operation(int a, int b);

static int Add(int a, int b) => a + b;

Operation operation = Add;
int result = operation(10, 20);
```

Built-in delegate types such as `Action`, `Func` and `Predicate<T>` are commonly used instead of declaring custom delegate types.

### Q50. What is the difference between Action, Func and Predicate?
**Answer:**

`Action` represents a method that returns `void`.

`Func` represents a method that returns a value. Its last generic type argument specifies the return type.

`Predicate<T>` represents a method that accepts a value of type `T` and returns a Boolean.

They are useful for callbacks, LINQ operations and reusable conditions.

### Q51. What is an event in C#?
**Answer:**

An event is a publisher-subscriber mechanism built around a delegate type.

A publisher exposes an event, and subscribers register event-handler methods.

The type that declares the event controls when it is raised. External subscribers can normally subscribe and unsubscribe, but cannot invoke the event directly.

Events are commonly used for notifications such as order completion, button clicks and state changes.

### Q52. What is the difference between a delegate and an event?
**Answer:**

A delegate is a type that can hold references to compatible methods.

An event is a controlled notification member that uses a delegate type.

A public delegate field can generally be invoked or reassigned by external code, depending on its declaration.

An event restricts external code to subscription and unsubscription operations, while the declaring type controls invocation.

### Q53. What is a lambda expression?
**Answer:**

A lambda expression is an anonymous function written using the `=>` operator.

It can be used wherever a compatible delegate or expression tree is expected.

Lambdas are commonly used with LINQ, event handlers and callback-based APIs.

```csharp
Func<int, int> square = x => x * x;
Console.WriteLine(square(5));
```

A lambda can have an expression body or a statement body.

### Q54. What is a closure?
**Answer:**

A closure occurs when a lambda or local function captures variables from its surrounding scope.

The captured variables remain available to the function even after the original method has returned, for as long as the closure is reachable.

Closures are useful, but developers should understand what is captured, especially in loops or long-lived callbacks, to avoid unexpected behaviour or retaining objects longer than intended.

---

# 9. LINQ and Query Execution

### Q55. What is LINQ?
**Answer:**

LINQ stands for Language Integrated Query.

It provides a consistent query syntax and method-based operators for working with data sources such as collections, arrays, databases and XML.

Common LINQ operators include `Where`, `Select`, `OrderBy`, `GroupBy`, `Any`, `FirstOrDefault`, `Count` and `ToList`.

LINQ improves readability and allows developers to express filtering, projection, sorting and aggregation declaratively.

### Q56. What is the difference between IEnumerable<T> and IQueryable<T>?
**Answer:**

`IEnumerable<T>` represents a sequence that can be enumerated. LINQ operations on ordinary in-memory collections are generally executed by LINQ to Objects.

`IQueryable<T>` extends the query model with an expression tree and a query provider.

A provider, such as the EF Core provider, may translate supported expression-tree operations into a database query.

`IQueryable<T>` does not automatically guarantee SQL translation. Translation depends on the provider and the operations used.

### Q57. What is deferred execution in LINQ?
**Answer:**

Deferred execution means that a query is defined when the LINQ operators are called, but the query is not necessarily executed immediately.

For many sequence operators, execution begins when the result is enumerated, for example through `foreach`.

This allows the query to observe the source data at enumeration time and can avoid unnecessary intermediate collections.

However, enumerating the same query more than once may execute its work more than once.

### Q58. What is immediate execution in LINQ?
**Answer:**

Immediate execution occurs when an operator evaluates the query and produces a result immediately.

Examples include `ToList`, `ToArray`, `Count`, `Sum`, `First` and `Any`.

For example, `ToList()` materializes the sequence into a list at that point.

Materialization can be useful when a result must be reused, but it can also consume memory and trigger database access earlier than expected.

### Q59. What is the difference between First, FirstOrDefault, Single and SingleOrDefault?
**Answer:**

`First` returns the first matching element and throws if no matching element exists.

`FirstOrDefault` returns the first matching element or the default value when no match exists.

`Single` requires exactly one matching element. It throws if there are zero or more than one matching elements.

`SingleOrDefault` permits zero or one matching element but throws if multiple matching elements exist.

Choose based on the data rule: use `Single` when uniqueness is an invariant, not merely because only one result is expected today.

### Q60. How do you improve LINQ and EF Core query performance?
**Answer:**

Project only the columns required by the caller instead of loading complete entities unnecessarily.

Use filtering and pagination in the database rather than loading an entire table into memory.

Use `AsNoTracking()` for read-only EF Core queries when change tracking is not required.

Avoid accidental repeated enumeration and unnecessary `ToList()` calls.

Inspect generated SQL and query plans, use appropriate indexes, and ensure that filtering and joins are translated as intended.

For large or complex read models, a dedicated query approach such as Dapper may be appropriate when justified by the application's architecture.

---

# 10. Exception Handling

### Q61. What is exception handling in C#?
**Answer:**

Exception handling is the mechanism used to respond to errors that occur during program execution.

C# provides `try`, `catch`, `finally` and `throw` for handling and propagating exceptions.

A `try` block contains code that may fail. A matching `catch` block handles a particular exception type.

A `finally` block is used for cleanup that should run whether or not an exception occurs, subject to process termination and other exceptional runtime conditions.

### Q62. What is the difference between throw and throw ex?
**Answer:**

Inside a catch block, `throw;` rethrows the current exception while preserving its original stack trace.

`throw ex;` throws the exception again from the current location and resets the stack trace origin, making diagnosis harder.

Use `throw;` when the exception should be propagated without losing its original stack information.

### Q63. What is a custom exception?
**Answer:**

A custom exception is an application-defined exception type used to represent a meaningful error condition specific to a domain or application.

It normally derives from `Exception` or a suitable application-specific base exception.

For example, a library application could define `BookNotFoundException` when a requested book does not exist.

Custom exceptions should represent exceptional conditions, not ordinary control flow.

### Q64. What is the difference between finally and using?
**Answer:**

A `finally` block provides a general mechanism for executing cleanup code after a `try`/`catch` operation.

A `using` statement or declaration ensures that an object implementing `IDisposable` is disposed when the scope exits, including when an exception occurs.

The compiler translates `using` into disposal logic that uses `try/finally`.

Use `await using` for asynchronous disposal when the resource implements `IAsyncDisposable`.

### Q65. How should exceptions be handled in an ASP.NET Core Web API?
**Answer:**

An ASP.NET Core application should use centralized exception-handling middleware or the built-in exception-handler facilities.

The middleware can log unexpected exceptions and return a consistent error response, commonly using Problem Details.

Controllers and services should not repeatedly catch every exception merely to return the same generic response.

Expected validation and business-rule failures should be represented clearly, while unexpected failures should be logged without exposing stack traces or sensitive implementation details to clients.

---

# 11. CLR, CTS, CLS, IL and JIT

### Q66. What is CLR?
**Answer:**

CLR stands for Common Language Runtime.

It is the execution environment for managed .NET code.

It provides services such as garbage collection, exception handling, type safety, managed execution, threading support and interoperability.

The CLR works with the compiled Intermediate Language and metadata produced by .NET compilers.

### Q67. What is CTS?
**Answer:**

CTS stands for Common Type System.

It defines how types are declared, used and managed in the .NET environment.

CTS enables types created in different .NET languages to interact using a shared type system.

For example, C# `int` maps to the .NET type `System.Int32`.

### Q68. What is CLS?
**Answer:**

CLS stands for Common Language Specification.

It defines a set of language features and rules that .NET languages can agree to support for cross-language interoperability.

A public library that follows CLS rules can be easier to consume from different .NET languages.

CTS defines the broader type system, while CLS defines a common subset of rules for language interoperability.

### Q69. What happens when C# code is compiled and executed?
**Answer:**

The developer writes C# source code.

The C# compiler checks the source and compiles it into Intermediate Language (IL), together with metadata, in an assembly.

At runtime, the .NET runtime loads the assembly and uses the IL and metadata to execute the program.

The JIT compiler commonly converts methods from IL into native machine code when they are needed. The runtime also provides services such as garbage collection and exception handling.

### Q70. What is JIT compilation?
**Answer:**

JIT stands for Just-In-Time compilation.

The JIT compiler converts Intermediate Language into native machine code for the current execution environment.

This allows the runtime to compile code for the target architecture and apply runtime optimizations.

.NET also supports other deployment and compilation approaches, including ReadyToRun and Native AOT, so not every deployment follows only the traditional JIT path.

### Q71. What is managed code?
**Answer:**

Managed code is code executed under the control of the .NET runtime.

The runtime provides services such as memory management, type safety and exception handling.

C# code targeting .NET is generally managed code, although applications can use unsafe code or interoperate with unmanaged native libraries.

### Q72. What is an assembly?
**Answer:**

An assembly is a compiled unit of deployment and versioning in .NET.

An assembly commonly contains IL, metadata and resources.

Assemblies are typically represented by `.dll` or `.exe` files, depending on the application and deployment model.

The runtime uses assembly metadata to understand types, references and other information needed to load and execute code.

---

# 12. Garbage Collection and Memory Management

### Q73. What is Garbage Collection in .NET?
**Answer:**

Garbage Collection (GC) is the automatic memory-management system used for managed objects.

The GC identifies objects that are no longer reachable from the set of roots and can reclaim their memory.

GC roots include active stack references, static references, CPU registers and certain runtime handles.

Developers generally do not need to manually free ordinary managed objects, but they must still manage resources such as file handles and database connections correctly.

### Q74. Explain the generations in Garbage Collection.
**Answer:**

The .NET GC uses generations to optimize collection work based on object lifetime.

Newly allocated objects are generally placed in Generation 0.

Objects that survive a collection may be promoted to Generation 1 and later Generation 2.

Generation 0 collections are generally frequent and relatively small. Generation 2 collections handle longer-lived objects and are typically more expensive.

This design is based on the observation that many objects become unreachable quickly.

### Q75. What is the Large Object Heap (LOH)?
**Answer:**

The Large Object Heap is a managed heap area used for sufficiently large allocations, commonly around 85,000 bytes or more, subject to runtime details.

Large objects are generally treated as Generation 2 for collection purposes.

The LOH is commonly swept rather than compacted on every collection because moving large objects can be expensive.

Applications that allocate many large arrays or buffers should consider allocation patterns and reuse strategies.

### Q76. What is a GC root?
**Answer:**

A GC root is a reference location from which the garbage collector begins tracing object reachability.

Examples include references in active stack frames, static fields and runtime handles.

If an object can be reached by following references from a GC root, it is considered live for that collection.

If no GC root can reach an object, it may be eligible for collection.

### Q77. What is the difference between Dispose and Garbage Collection?
**Answer:**

Garbage Collection reclaims memory used by unreachable managed objects.

`Dispose()` is a deterministic cleanup method provided by the `IDisposable` pattern. It is used to release resources such as file handles, streams, database connections or other owned resources.

Calling `Dispose()` does not force the garbage collector to run and does not necessarily free the object's managed memory immediately.

The object may remain in memory until it becomes unreachable and is collected.

### Q78. What is the IDisposable interface?
**Answer:**

`IDisposable` defines a `Dispose()` method for deterministic resource cleanup.

A class implements it when it owns resources that require explicit release or owns other disposable objects.

Callers should normally use a `using` statement or declaration so disposal occurs even if an exception is thrown.

```csharp
using var stream = File.OpenRead("data.txt");
// Work with stream
// Dispose is called when the scope exits
```

### Q79. What is a finalizer in C#?
**Answer:**

A finalizer is a special cleanup method that the runtime may execute before reclaiming an object that has a finalizer.

Its execution time is nondeterministic, and it should not be used as the primary way to release resources.

Most application classes should use `IDisposable` and, when necessary, safe-handle types rather than implementing a finalizer directly.

A finalizer is mainly relevant when a type directly owns an unmanaged resource and cannot rely on an existing safe-handle abstraction.

### Q80. What is a memory leak in a garbage-collected application?
**Answer:**

A managed memory leak can occur when an application unintentionally keeps references to objects that it no longer needs.

Because those objects remain reachable, the GC cannot reclaim them.

Examples include unbounded caches, event subscriptions that are never removed, static collections that grow indefinitely and long-lived objects retaining large graphs.

The solution is to fix object ownership and reference lifetimes, not simply to call `GC.Collect()`.

### Q81. Should we call GC.Collect() manually?
**Answer:**

Normally, no.

The garbage collector uses runtime information and heuristics to decide when collections are appropriate.

Calling `GC.Collect()` can cause unnecessary pauses and may reduce performance by forcing work earlier than the runtime would otherwise perform it.

Manual collection is appropriate only in unusual, measured scenarios where the application has strong evidence that an explicit collection helps.

### Q82. What is the difference between Generation 0, 1 and 2 collection?
**Answer:**

Generation 0 contains newer, short-lived objects and is collected frequently.

Generation 1 acts as a buffer for objects that survive Generation 0 collections.

Generation 2 contains longer-lived objects and is collected less frequently, often during more expensive full-generation collections.

The generational strategy reduces the amount of heap that must be examined during many collections.

---

# 13. Async, Await, Task, Thread and Cancellation

### Q83. What is asynchronous programming?
**Answer:**

Asynchronous programming allows an operation to be started without requiring the calling method to block until that operation finishes.

It is particularly useful for I/O-bound work such as database queries, HTTP requests and file operations.

C# provides the `async` and `await` keywords to write asynchronous code in a readable, sequential style.

Asynchronous programming can improve scalability and responsiveness, but it does not automatically make CPU-bound work faster.

### Q84. What do async and await do?
**Answer:**

The `async` modifier allows a method to use `await` and commonly indicates that the method returns `Task`, `Task<T>`, `ValueTask` or an appropriate asynchronous result type.

`await` asynchronously waits for an awaitable operation to complete.

If the operation is incomplete, the method is suspended and control returns to its caller. When the operation completes, the method continues.

The compiler transforms the method into a state machine. `async` does not automatically create a new thread.

### Q85. Does async/await create a new thread?
**Answer:**

No. `async` and `await` do not automatically create a new thread.

For I/O-bound operations, the operating system or underlying API performs the I/O while the application thread is free to do other work.

When the operation completes, the continuation is scheduled according to the runtime and synchronization context.

For CPU-bound work, `Task.Run` can schedule work on a ThreadPool thread when moving that work off the current thread is appropriate.

### Q86. What is the difference between Task and Thread?
**Answer:**

A `Thread` represents an operating-system execution thread.

A `Task` represents an asynchronous operation or unit of work and provides a higher-level abstraction for completion, results, exceptions and composition.

A task may run on a ThreadPool thread, another scheduler or represent an I/O operation that does not occupy a thread while waiting.

Developers generally use Task-based APIs instead of creating threads directly for ordinary application work.

### Q87. What is the ThreadPool?
**Answer:**

The ThreadPool is a runtime-managed collection of worker threads used to execute work without creating a new operating-system thread for every operation.

It is used by many task-based and asynchronous APIs.

ThreadPool reuse reduces thread creation overhead and helps manage concurrency.

Blocking ThreadPool threads for long periods can reduce application scalability, so asynchronous I/O APIs should be preferred over synchronous blocking calls.

### Q88. What is the difference between CPU-bound and I/O-bound operations?
**Answer:**

A CPU-bound operation spends most of its time performing calculations.

An I/O-bound operation spends much of its time waiting for an external operation, such as a database, network or file system.

CPU-bound work may benefit from parallel execution when there are available CPU resources.

I/O-bound work generally benefits from asynchronous APIs so that threads are not blocked while waiting.

### Q89. What is CancellationToken?
**Answer:**

`CancellationToken` communicates a cooperative request to cancel an operation.

A caller creates a `CancellationTokenSource` and passes its token to operations that support cancellation.

The operation periodically checks the token or passes it to an API that observes it.

Cancellation is cooperative: requesting cancellation does not forcibly terminate a thread or guarantee that an operation stops immediately.

### Q90. What is CancellationTokenSource?
**Answer:**

`CancellationTokenSource` is used to request cancellation.

It exposes a `Token` that can be passed to asynchronous or long-running operations.

Calling `Cancel()` signals cancellation to code observing that token.

The source should itself be disposed when no longer needed, commonly with `using`.

### Q91. How do you use CancellationToken in ASP.NET Core?
**Answer:**

ASP.NET Core exposes `HttpContext.RequestAborted`, which is a cancellation token indicating that the client connection or request has been aborted.

An API endpoint can pass this token through its service and repository layers to cancellable operations, such as EF Core queries.

This helps avoid unnecessary work when the client is no longer waiting for the response.

The token should be propagated consistently through the call chain rather than ignored at lower layers.

### Q92. What is the difference between Task.WhenAll and Task.WhenAny?
**Answer:**

`Task.WhenAll` completes when all supplied tasks have completed. It is useful when independent operations should run concurrently and all results are required.

`Task.WhenAny` completes when one of the supplied tasks completes. It is useful for racing operations or responding to the first completed task.

Both coordinate tasks; neither automatically starts tasks that have not already been started.

---

# 14. const, readonly and Nullable Reference Types

### Q93. What is the difference between const and readonly?
**Answer:**

A `const` field is a compile-time constant. Its value must be known at compile time, and it is implicitly static.

A `readonly` field can be assigned at its declaration or in an instance constructor.

A `static readonly` field can be assigned at its declaration or in a static constructor.

Use `const` for values that are genuinely compile-time constants. Use `readonly` when a value is fixed after initialization but may be determined at runtime.

### Q94. What is the difference between static readonly and readonly?
**Answer:**

A `readonly` instance field belongs to each object and can be assigned in that object's constructor.

A `static readonly` field belongs to the type itself and is shared across instances.

Both prevent reassignment after their permitted initialization stage.

### Q95. What are Nullable Reference Types?
**Answer:**

Nullable Reference Types (NRT) are a C# compiler feature that enables static analysis of possible null references.

With nullable annotations enabled, `string` expresses an intended non-null reference, while `string?` expresses that null is permitted.

The compiler produces warnings when code may violate those annotations.

NRT does not change the runtime representation of references or prevent null values from existing at runtime. It is a compile-time analysis feature.

### Q96. What is the null-forgiving operator `!`?
**Answer:**

The null-forgiving operator tells the compiler to treat an expression as non-null for nullable analysis.

It does not perform a runtime null check and does not change the value.

```csharp
string? name = GetName();
Console.WriteLine(name!.Length);
```

If `name` is actually null, the code can still throw a `NullReferenceException`. Use the operator only when the program's logic guarantees non-nullness.

### Q97. What is the difference between nullable value types and nullable reference types?
**Answer:**

Nullable value types, such as `int?`, are instances of `Nullable<T>` and can represent either a value or null.

Nullable reference types, such as `string?`, are compiler annotations used for static null-state analysis.

The two features both express nullability, but they work differently in the type system and runtime.

---

# 15. Modern C# Features

### Q98. What is a record in C#?
**Answer:**

A record is a reference type by default that provides value-based equality semantics and concise syntax for data-focused types.

Two record instances with the same values in their participating members can compare as equal.

Records support features such as `init` properties and non-destructive mutation using `with` expressions.

```csharp
public record Person(string Name, int Age);

var first = new Person("Amit", 25);
var second = first with { Age = 26 };
```

Records are useful for DTOs and immutable-style data models, although they are not automatically deeply immutable.

### Q99. What is the difference between class and record?
**Answer:**

A normal class uses reference identity for its default equality behaviour unless equality is overridden.

A record provides value-based equality by default based on its record members.

Records also provide convenient syntax for copying with modified values and generating common members.

Use classes when object identity and mutable behaviour are central. Use records when value-oriented data representation is more appropriate.

### Q100. What is the difference between init and set?
**Answer:**

A `set` accessor allows a property to be assigned during object initialization and later during ordinary code, subject to accessibility.

An `init` accessor allows assignment during object initialization, such as an object initializer or constructor, but prevents ordinary reassignment after initialization.

`init` supports immutable-style object models while keeping object creation concise.

### Q101. What is the required keyword?
**Answer:**

The `required` modifier marks a member that must be initialized when an object is created through supported construction patterns.

The compiler checks that callers initialize required members.

It helps make object initialization requirements explicit, but it is not a replacement for runtime validation when data comes from untrusted sources.

### Q102. What is pattern matching in C#?
**Answer:**

Pattern matching allows code to test an expression against a shape, type, value or condition and optionally extract information.

C# supports patterns such as type patterns, constant patterns, relational patterns, property patterns, list patterns and logical patterns.

Pattern matching can make conditional logic more readable and concise.

### Q103. What is a switch expression?
**Answer:**

A switch expression evaluates an input and returns a value based on the first matching arm.

It uses pattern matching and is often more concise than a switch statement when the goal is to calculate a result.

A discard arm `_` is commonly used as the fallback case.

### Q104. What are top-level statements?
**Answer:**

Top-level statements allow a C# program to contain executable statements directly in a source file without explicitly declaring a `Program` class and `Main` method.

The compiler generates the entry-point structure.

This feature reduces boilerplate in small applications, command-line tools and examples.

### Q105. What are global using directives?
**Answer:**

A global using directive makes a namespace or type available throughout the compilation without repeating the using directive in every source file.

It can reduce repetitive imports in larger projects.

Global usings should be used consistently because they can make dependencies less visible when reading an individual file.

### Q106. What are file-scoped namespaces?
**Answer:**

A file-scoped namespace declares the namespace for the remainder of a source file using a single semicolon.

It reduces indentation compared with a traditional block-scoped namespace.

```csharp
namespace SchoolERP.Application.Services;

public class StudentService
{
}
```

### Q107. What are raw string literals?
**Answer:**

Raw string literals allow strings to be written with fewer escape sequences.

They are useful for multiline text, JSON, SQL and other content that contains quotation marks or backslashes.

They use three or more quotation marks as delimiters, with the number of quotation marks chosen to avoid conflicts with the content.

---

# 16. Practical Design and Application Questions

### Q108. How would you design a simple Library Management application?
**Answer:**

I would begin by identifying the core entities and use cases.

A `Book` model could contain an ID, title, author, ISBN and availability status.

A service interface such as `IBookService` would define operations such as adding a book, finding a book, listing books, issuing a book and returning a book.

A service implementation would enforce business rules, such as preventing an unavailable book from being issued.

For a small console application, an in-memory `Dictionary<int, Book>` could store books. For a production application, I would use a database, persistence layer, validation, logging and appropriate error handling.

I would keep the console menu separate from business logic so that the service can be tested independently.

### Q109. Why should we use interfaces in a service layer?
**Answer:**

Interfaces define contracts between application components.

A controller can depend on an interface rather than a concrete implementation.

This reduces coupling and makes it easier to replace an implementation or provide a test double.

In ASP.NET Core, interfaces can be registered with the built-in dependency injection container and resolved where required.

### Q110. What is dependency injection?
**Answer:**

Dependency Injection (DI) is a technique in which a class receives the dependencies it needs from an external provider rather than constructing those dependencies itself.

Constructor injection is the most common approach in ASP.NET Core.

DI improves separation of concerns, testability and maintainability.

The built-in ASP.NET Core container supports transient, scoped and singleton service lifetimes.

### Q111. Explain transient, scoped and singleton lifetimes in ASP.NET Core.
**Answer:**

A transient service is created each time it is requested from the container.

A scoped service is created once per scope. In a typical web application, a request has its own scope.

A singleton service is created once for the service provider and reused for the application's lifetime.

A singleton must be thread-safe when accessed concurrently. A singleton should not directly capture a scoped dependency because that can cause lifetime problems.

### Q112. Why should business logic not be placed directly in a controller?
**Answer:**

Controllers should primarily handle HTTP concerns such as routing, model binding, authorization and translating application results into HTTP responses.

Placing business logic in controllers makes the code harder to test, reuse and maintain.

A service or application layer can encapsulate business rules and can be called from different entry points.

This separation also keeps controllers smaller and easier to understand.

### Q113. What is the difference between IEnumerable and List?
**Answer:**

`IEnumerable<T>` is an interface representing a sequence that can be enumerated.

`List<T>` is a concrete, mutable collection that stores elements and supports indexed access and modification.

A method should often return `IEnumerable<T>` when callers only need to enumerate results and should not depend on list-specific operations.

Return a concrete collection when the caller genuinely needs its additional capabilities or when the API contract requires it.

### Q114. How do you avoid unnecessary allocations in C#?
**Answer:**

First, measure allocations using profiling tools rather than optimizing based on assumptions.

Avoid unnecessary object creation and repeated materialization of LINQ sequences.

Use appropriate collection capacities when the expected size is known.

Use `StringBuilder` for substantial repeated string modifications, and consider `Span<T>` or `Memory<T>` for suitable high-performance scenarios.

Use pooling only when profiling shows that allocation pressure is a meaningful problem, because pooling introduces ownership and lifecycle complexity.

---

# 17. Output-Based Interview Questions

Try to answer each question before reading the explanation.

### Q115. What is the output?
```csharp
int a = 10;
int b = a;
b = 50;

Console.WriteLine(a);
Console.WriteLine(b);
```

**Answer:**
```text
10
50
```

`int` is a value type. Assigning `a` to `b` copies the value, so changing `b` does not change `a`.

### Q116. What is the output?
```csharp
class Student
{
    public string Name { get; set; } = "";
}

var first = new Student { Name = "Amit" };
var second = first;
second.Name = "Raj";

Console.WriteLine(first.Name);
```

**Answer:**
```text
Raj
```

Both variables contain references to the same `Student` object. Updating the object through `second` is visible through `first`.

### Q117. What is the output?
```csharp
string text = "Hello";
text += " World";

Console.WriteLine(text);
```

**Answer:**
```text
Hello World
```

The concatenation creates a new string, and `text` is assigned the reference to that new string.

### Q118. What is the output?
```csharp
int x = 5;
Console.WriteLine(x++); 
Console.WriteLine(x);
```

**Answer:**
```text
5
6
```

Post-increment returns the original value for the expression and then increments the variable.

### Q119. What is the output?
```csharp
int x = 5;
Console.WriteLine(++x);
```

**Answer:**
```text
6
```

Pre-increment increments the variable before the expression's value is used.

### Q120. What is the output?
```csharp
string? name = null;
Console.WriteLine(name ?? "Guest");
```

**Answer:**
```text
Guest
```

The left operand is null, so the null-coalescing operator returns the fallback value.

### Q121. What is the output?
```csharp
var numbers = new List<int> { 1, 2, 3 };

var query = numbers.Where(x => x > 1);
numbers.Add(4);

Console.WriteLine(string.Join(",", query));
```

**Answer:**
```text
2,3,4
```

The LINQ query uses deferred execution. The list is changed before enumeration, so the later enumeration observes the updated list.

### Q122. What is the output?
```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

var result = numbers
    .Where(x => x % 2 == 0)
    .Select(x => x * 10);

Console.WriteLine(string.Join(",", result));
```

**Answer:**
```text
20,40
```

`Where` filters even numbers, and `Select` multiplies each selected value by ten.

### Q123. What is the output?
```csharp
try
{
    Console.Write("A");
    throw new Exception();
}
catch
{
    Console.Write("B");
}
finally
{
    Console.Write("C");
}
```

**Answer:**
```text
ABC
```

The `try` block prints A and throws. The `catch` block prints B, and the `finally` block prints C.

### Q124. What is the output?
```csharp
int number = 10;
object boxed = number;
number = 20;

Console.WriteLine(boxed);
```

**Answer:**
```text
10
```

Boxing stores a copy of the value in the boxed object. Changing the original integer does not change the boxed copy.

### Q125. What is the output?
```csharp
Func<int, int> square = x => x * x;
Console.WriteLine(square(4));
```

**Answer:**
```text
16
```

The lambda expression returns the square of the input value.

### Q126. What is the output?
```csharp
public class Base
{
    public virtual void Show() => Console.WriteLine("Base");
}

public class Derived : Base
{
    public override void Show() => Console.WriteLine("Derived");
}

Base item = new Derived();
item.Show();
```

**Answer:**
```text
Derived
```

The method is virtual and overridden. Runtime polymorphism selects the implementation based on the actual object type.

### Q127. What is the output?
```csharp
public class Base
{
    public void Show() => Console.WriteLine("Base");
}

public class Derived : Base
{
    public new void Show() => Console.WriteLine("Derived");
}

Base item = new Derived();
item.Show();
```

**Answer:**
```text
Base
```

The derived method hides the base method; it does not override it. The selected member depends on the compile-time type of the reference.

### Q128. What is the output?
```csharp
int value = 10;
object obj = value;

value = 30;

Console.WriteLine(obj);
Console.WriteLine(value);
```

**Answer:**
```text
10
30
```

The value was copied into a boxed object. Updating the original variable does not update the boxed value.

### Q129. What is the output?
```csharp
var numbers = new[] { 1, 2, 3 };
var result = numbers.Where(x => x > 1).ToList();

numbers[1] = 99;

Console.WriteLine(string.Join(",", result));
```

**Answer:**
```text
2,3
```

`ToList()` executes and materializes the query immediately. The resulting list contains the values that were selected at materialization time.

### Q130. What is the output?
```csharp
int x = 10;
int y = 3;

Console.WriteLine(x / y);
Console.WriteLine(x % y);
```

**Answer:**
```text
3
1
```

Integer division discards the fractional part. The remainder operator returns the remainder after division.

---

# 18. Rapid-Fire Interview Revision

### Q131. Can a constructor be virtual?
**Answer:**

No. Constructors cannot be declared `virtual`, `abstract` or `override`.

A constructor initializes an instance; virtual dispatch applies to overridable instance members after an object has been constructed.

### Q132. Can an interface have a constructor?
**Answer:**

No. An interface does not have instance constructors.

It defines a contract that implementing types must support. Modern interfaces can provide default implementations, but they still do not have ordinary instance fields or constructors.

### Q133. Can we create an object of an abstract class?
**Answer:**

No. An abstract class cannot be instantiated directly.

A concrete derived class can be instantiated, and an abstract-class reference can refer to an instance of that derived class.

### Q134. Can a static class be inherited?
**Answer:**

No. A static class cannot be used as a base class and cannot be instantiated.

### Q135. Can we overload a method by changing only its return type?
**Answer:**

No. The parameter list must differ in a way that creates a distinct overload. Changing only the return type does not create a valid overload.

### Q136. Can a derived class override a non-virtual method?
**Answer:**

No. A non-virtual method cannot be overridden.

A derived class may hide it with a member of the same name, but that is different from overriding.

### Q137. Does Dispose destroy an object?
**Answer:**

No. `Dispose()` performs deterministic cleanup of resources owned by an object.

It does not directly destroy the managed object or force garbage collection. The object's memory is reclaimed later when it is unreachable and collected.

### Q138. Does Task always use a ThreadPool thread?
**Answer:**

No. A Task represents an operation, not necessarily a dedicated or ThreadPool thread.

Some tasks represent I/O operations that do not occupy a thread while waiting. Other tasks may be scheduled on a ThreadPool or a custom task scheduler.

### Q139. Does IQueryable always execute in SQL?
**Answer:**

No. It depends on the query provider.

An EF Core provider can translate supported expression trees into SQL, but unsupported operations may fail translation or require a different execution approach.

### Q140. Is a record always immutable?
**Answer:**

No. Records provide value-based equality and support immutable-style patterns, but their properties or referenced objects may still be mutable depending on their declarations and contained types.

---

# 19. Interview Answer Framework

For an experienced developer, a strong interview answer should usually follow this structure:

1. **Definition:** Explain the concept in one or two precise sentences.
2. **Working:** Explain how it behaves in C# or .NET.
3. **Example:** Give a short code example or a practical scenario.
4. **Trade-off:** Mention when it is useful and any important limitation.
5. **Project connection:** Relate it to an API, service, database or application you have worked on, when relevant.

For example, when asked about `IQueryable<T>`, do not stop at “it is used for database queries.” Explain expression trees, query providers, possible SQL translation, deferred execution and the risk of accidentally materializing too much data.

---

# 20. Day 1 Completion Checklist

Use this checklist to assess readiness:

- [ ] Explain C# and .NET, CLR, CTS and CLS.
- [ ] Explain compilation, IL, JIT and managed code.
- [ ] Explain value types, reference types, stack and heap accurately.
- [ ] Explain boxing, unboxing and type conversions.
- [ ] Use operators, conditions and loops correctly.
- [ ] Work with arrays, strings, StringBuilder and collections.
- [ ] Design classes, constructors, properties, indexers and static members.
- [ ] Explain the four OOP principles and inheritance behaviour.
- [ ] Explain interfaces, abstract classes, overloading, overriding and hiding.
- [ ] Use generics, constraints, delegates, events and lambdas.
- [ ] Explain LINQ execution and IEnumerable versus IQueryable.
- [ ] Handle exceptions and define meaningful custom exceptions.
- [ ] Explain GC generations, roots, LOH, IDisposable and finalizers.
- [ ] Write asynchronous code and propagate CancellationToken.
- [ ] Explain const, readonly, nullable references and modern C# features.
- [ ] Complete the Library Management Console Project.
- [ ] Practise the questions aloud and complete output-based exercises.

**Day 1 is ready for sign-off when you can explain the concepts without reading, write the core examples yourself, complete the practical project and answer scenario-based follow-up questions.**
