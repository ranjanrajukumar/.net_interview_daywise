# Topic 33 – Nullable Reference Types in C#

## What are nullable reference types?
NRT is a C# compiler feature expressing whether a reference is expected to be non-null. It improves static analysis and warns about potentially unsafe null usage. It does not change runtime reference representation or automatically add runtime null checks.

Enable it in the project:
```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

## Nullable and non-nullable references
```csharp
string name = "Raju";
string? middleName = null;
```
`string` expresses a non-null expectation; `string?` allows null.

## Null checking and operators
```csharp
string? name = GetName();
if (name is not null)
    Console.WriteLine(name.Length);

string displayName = name ?? "Unknown";
int? length = name?.Length;
```
`??` supplies a fallback. `?.` conditionally accesses a member.

## Null-forgiving operator
```csharp
string value = possiblyNull!;
```
`!` suppresses a compiler warning; it does not check or change the runtime value. Use only when you can prove non-nullness.

## Nullable value types vs reference annotations
```csharp
int? age = null;           // Nullable<int>
string? nickname = null;   // Nullable reference annotation
```
`int?` is `Nullable<int>`. `string?` informs compiler analysis.

## DTO example
```csharp
public sealed class CreateStudentRequest
{
    public required string Name { get; init; }
    public string? Email { get; init; }
}
```
`required` creates a compile-time initialization requirement. It does not replace validation of untrusted API input.

## Interview questions
**Q1. What are Nullable Reference Types?** They express nullability intent for reference variables and enable compiler warnings when code may dereference null. They do not change runtime reference behavior by themselves.

**Q2. Difference between string and string??** `string` expresses a non-null expectation; `string?` expresses that null is allowed.

**Q3. Does NRT add runtime null checks?** No. It primarily affects compiler analysis and metadata. Runtime validation is still required where appropriate.

**Q4. What does null-forgiving do?** It suppresses a nullable warning. It does not perform a runtime check.

**Q5. Difference between int? and string??** `int?` is Nullable<int>, a nullable value type. `string?` is a nullable reference annotation.

## Practice
1. Enable NRT in a project.
2. Safely handle a nullable string.
3. Demonstrate `??`, `?.`, and `!`.
4. Design a DTO with required and optional properties.
