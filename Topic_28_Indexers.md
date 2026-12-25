# Topic 28 – Indexers in C#

## What is an indexer?
An indexer lets an object be accessed with array-like syntax. It uses `this` and one or more parameters.

```csharp
public class StudentCollection
{
    private readonly string[] names = new string[3];
    public string this[int index]
    {
        get => names[index];
        set => names[index] = value;
    }
}
var students = new StudentCollection();
students[0] = "Raju";
Console.WriteLine(students[0]);
```

`get` returns the value; `set` receives the assigned value through the implicit `value` parameter.

## Read-only indexer
```csharp
public class Catalog
{
    private readonly string[] items = ["Book", "Pen", "Bag"];
    public string this[int index] => items[index];
}
```

## String-key indexer
```csharp
public class Settings
{
    private readonly Dictionary<string, string> values = new();
    public string? this[string key]
    {
        get => values.TryGetValue(key, out var value) ? value : null;
        set
        {
            if (value is null) values.Remove(key);
            else values[key] = value;
        }
    }
}
```

## Multi-parameter indexer
```csharp
public class Grid
{
    private readonly int[,] cells = new int[3, 3];
    public int this[int row, int column]
    {
        get => cells[row, column];
        set => cells[row, column] = value;
    }
}
```

Validate indexes and keys. Use a property for one named value and an indexer when the object naturally represents a collection or lookup.

| Property | Indexer |
|---|---|
| `obj.Name` | `obj[0]` |
| Named value | Indexed data |
| No index parameters | One or more parameters |

## Interview questions
**Q1. What is an indexer?** An indexer lets a class or struct instance be accessed with array-like syntax. It uses `this` and can define get/set accessors. It is useful when a type represents a collection or lookup.

**Q2. Can a class have multiple indexers?** Yes. Indexers can be overloaded using different parameter types or parameter lists.

**Q3. Can an indexer be read-only?** Yes. Define only a get accessor to allow retrieval but not assignment.

**Q4. Indexer vs property?** A property exposes a named value such as `student.Name`; an indexer exposes data through parameters, such as `catalog[2]`.

**Q5. Can an indexer use a string key?** Yes. A dictionary-backed string-key indexer is a common example.

## Practice
1. Create a BookCollection with an integer indexer.
2. Create Settings with a string-key indexer.
3. Add validation for invalid indexes.
4. Explain when to use a property instead.
