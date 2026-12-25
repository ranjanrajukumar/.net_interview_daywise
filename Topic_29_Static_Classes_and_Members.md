# Topic 29 – Static Classes and Static Members

## Meaning of static
A static member belongs to the type rather than an individual instance. Access it through the type name.

```csharp
public class MathHelper
{
    public static int Add(int a, int b) => a + b;
}
int result = MathHelper.Add(10, 20);
```

## Static fields
A static field is shared by instances of the type.
```csharp
public class Student
{
    public static int TotalStudents;
    public Student() => TotalStudents++;
}
var a = new Student();
var b = new Student();
Console.WriteLine(Student.TotalStudents); // 2
```

## Static methods
A static method has no implicit `this` reference and cannot directly access instance members.

## Static constructors
A static constructor initializes static state. It has no access modifier and no parameters. The runtime invokes it automatically before the type is first used, subject to type-initialization rules.

```csharp
public class AppSettings
{
    public static string EnvironmentName { get; }
    static AppSettings() => EnvironmentName = "Production";
}
```

## Static classes
A static class cannot be instantiated or inherited from and can contain only static members. It is useful for stateless helpers and extension methods.

```csharp
public static class TextHelper
{
    public static bool IsBlank(string? value)
        => string.IsNullOrWhiteSpace(value);
}
```

## Static vs instance
| Static | Instance |
|---|---|
| Belongs to type | Belongs to object |
| Access through type name | Access through instance |
| Shared static field | Separate instance field |
| No implicit `this` | Has instance context |

## Static class vs Singleton
A static class exposes type-level functionality and cannot be injected as an ordinary instance service. A Singleton is an object with a single-instance lifetime and can implement interfaces and participate in DI. In ASP.NET Core, prefer DI-managed services over global mutable static state.

## Thread safety
Mutable static state is shared. Concurrent writes may require `lock`, `Interlocked`, or thread-safe collections.

## Interview questions
**Q1. What is a static member?** It belongs to the type rather than an instance and can be accessed without constructing an object.

**Q2. What is a static constructor?** It initializes static state, has no parameters or access modifier, and is invoked automatically under CLR type-initialization rules.

**Q3. Can a static class be instantiated or inherited?** No. It cannot be instantiated or used as a base class, and it contains only static members.

**Q4. Can a static method access instance fields directly?** No. It has no implicit instance reference; an object reference must be supplied.

**Q5. Static class vs Singleton?** A static class provides type-level functionality. A Singleton is an object with a single-instance lifetime and can implement interfaces, making it useful with DI.

**Q6. Are static fields thread-safe?** Initialization is handled by the runtime, but concurrent mutation is not automatically safe. Use synchronization or thread-safe APIs.

## Practice
1. Create a static DateHelper.
2. Demonstrate shared state across two objects.
3. Add a static constructor.
4. Explain why a static mutable cache can be risky in a Web API.
