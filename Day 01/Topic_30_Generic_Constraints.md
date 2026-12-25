# Topic 30 – Generic Constraints in C#

## What are generic constraints?
A constraint restricts which types can be supplied for a generic parameter. It lets the compiler know which operations are valid.

```csharp
public class Repository<T> where T : class
{
    private readonly List<T> items = new();
    public void Add(T item) => items.Add(item);
}
```

## Common constraints
```csharp
where T : class       // Reference type
where T : struct      // Non-nullable value type
where T : notnull     // Non-nullable type argument
where T : new()       // Public parameterless constructor
where T : Entity      // Derives from Entity
where T : IDisposable // Implements interface
where T : unmanaged   // Contains no managed references
```

Example:
```csharp
public class Service<T>
    where T : Entity, IValidatable, new()
{
}
```
A base class constraint comes before interface constraints; `new()` comes last among traditional constraints.

With nullable reference types enabled, `class` requires a non-nullable reference type and `class?` permits nullable or non-nullable reference types. These annotations aid compiler analysis; they do not enforce runtime null checks.

## unmanaged, Enum and Delegate
```csharp
public static string GetName<TEnum>(TEnum value)
    where TEnum : struct, Enum
    => value.ToString();
```
`where T : unmanaged` is useful in low-level and interop scenarios. Unsafe examples require the project to allow unsafe code.

## Interview questions
**Q1. What are generic constraints?** They restrict the types supplied for a generic parameter and allow compile-time verification of required members or constructors.

**Q2. Difference between class and struct constraints?** `class` requires a reference type; `struct` requires a non-nullable value type.

**Q3. Purpose of new()?** It requires a public parameterless constructor and permits `new T()` in generic code.

**Q4. Can multiple constraints be applied?** Yes. A type parameter can have a base class, interfaces, and additional constraints, following ordering rules.

**Q5. What is notnull?** It constrains the type argument to be non-nullable and is useful for APIs such as dictionary keys.

**Q6. What is unmanaged?** It restricts the argument to types containing no managed references, useful in low-level memory and interop scenarios.

## Practice
1. Create Repository<T> constrained to Entity.
2. Create a generic factory using new().
3. Create a method constrained to IComparable<T>.
4. Explain class, class?, struct, and notnull.
