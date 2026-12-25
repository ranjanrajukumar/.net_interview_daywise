# Topic 34 – Records and Modern C# Features

## Records
A record class or record struct is designed for data-centric programming and value-based equality.

```csharp
public record StudentDto(int Id, string Name);
var first = new StudentDto(1, "Raju");
var second = new StudentDto(1, "Raju");
Console.WriteLine(first == second); // True
```

`record` declares a record class by default; `record struct` declares a value type.

## with expression
```csharp
public record Student(int Id, string Name);
var original = new Student(1, "Raju");
var updated = original with { Name = "Amit" };
```
For record classes, `with` creates a shallow copy. Nested referenced objects are not automatically deep-cloned.

## init-only properties and required members
```csharp
public class Book
{
    public required string Title { get; init; }
}
```
`init` permits assignment during initialization contexts. `required` creates a compile-time initialization requirement; neither replaces runtime validation of external data.

## Pattern matching and switch expressions
```csharp
static string Category(object? value) => value switch
{
    null => "Missing",
    int n when n > 0 => "Positive",
    string { Length: > 0 } text => $"Text: {text}",
    _ => "Other"
};
```
Patterns include type, constant, relational, property, list, `not`, `and`, and `or`.

```csharp
string result = code switch
{
    200 => "Success",
    404 => "Not Found",
    _ => "Other"
};
```

## Other modern features
File-scoped namespace:
```csharp
namespace SchoolERP.Application.Students;
public sealed class StudentService { }
```

Global using:
```csharp
global using System;
global using System.Collections.Generic;
```

Top-level statement:
```csharp
Console.WriteLine("Hello, .NET!");
```

Target-typed new:
```csharp
List<string> names = new();
```

Raw string literal:
```csharp
string json = """{ "name": "Raju" }""";
```

Collection expression:
```csharp
int[] numbers = [1, 2, 3];
```
Feature availability depends on the project's language version and target framework.

## Interview questions
**Q1. What is a record?** A record is designed for data-centric programming and value-based equality. Record classes are reference types by default; record structs are value types.

**Q2. Class vs record?** Ordinary classes generally use reference identity for equality unless overridden. Records provide value-based equality by default. Choose based on model semantics.

**Q3. What is a with expression?** It creates a copy of a record with selected members changed. For record classes it is a shallow copy.

**Q4. init vs set?** `set` permits assignment whenever accessible. `init` restricts assignment to initialization contexts.

**Q5. What is required?** It marks a member that callers must initialize when constructing an object. It is a compile-time requirement, not runtime validation.

**Q6. What is pattern matching?** It tests values against patterns such as types, constants, property shapes, or relational conditions and can simplify branching logic.

## Practice
1. Convert a DTO class into a record.
2. Compare two records with identical values.
3. Use a `with` expression.
4. Create a class with required and init properties.
5. Write a switch expression using relational patterns.
6. Demonstrate file-scoped namespaces and collection expressions.
