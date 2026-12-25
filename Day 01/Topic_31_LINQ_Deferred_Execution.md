# Topic 31 – LINQ Deferred and Immediate Execution

## What is LINQ?
LINQ (Language Integrated Query) provides operators for filtering, projecting, ordering, grouping, and aggregating data.

```csharp
int[] numbers = [1, 2, 3, 4, 5];
var even = numbers.Where(x => x % 2 == 0);
```

## Deferred execution
Many LINQ operators defer work until enumeration.
```csharp
var numbers = new List<int> { 1, 2, 3 };
var query = numbers.Where(x => x > 1);
numbers.Add(4);
Console.WriteLine(string.Join(",", query)); // 2,3,4
```
The query observes the source when it is enumerated.

## Immediate execution
Operators such as `ToList`, `ToArray`, `Count`, `First`, `FirstOrDefault`, `Any`, `Sum`, and `Max` request a result immediately.

```csharp
var snapshot = numbers.Where(x => x > 1).ToList();
```

## Re-enumeration
A deferred query may execute again every time it is enumerated. If the source changes, results may differ; expensive work may be repeated. Materialize once when a stable snapshot is needed.

## IEnumerable vs IQueryable
- `IEnumerable<T>` represents in-process enumeration.
- `IQueryable<T>` represents a query through an expression tree and provider.
- EF Core may translate supported `IQueryable` expressions into SQL.
- Translation depends on provider capabilities; IQueryable does not guarantee SQL translation.

```csharp
var students = await db.Students
    .Where(s => s.IsActive)
    .Select(s => new StudentDto(s.Id, s.Name))
    .ToListAsync();
```

## Performance mistakes
Avoid premature `ToList`, repeated enumeration of expensive queries, calling `AsEnumerable` before database filters, returning deferred queries after a context is disposed, and selecting whole entities when only a few columns are needed.

## Interview questions
**Q1. What is deferred execution?** A query is defined but not executed immediately. It runs when enumerated or when an execution-triggering operator is called.

**Q2. What is immediate execution?** An operator evaluates the query immediately, such as ToList, Count, First, or Any.

**Q3. What happens when a deferred query is enumerated twice?** It may execute twice. Results may differ if the source changes, and expensive work may be repeated.

**Q4. IEnumerable vs IQueryable?** IEnumerable is used for in-process enumeration. IQueryable builds expression trees that a provider may translate into SQL or another query language.

**Q5. Why avoid ToList too early in EF Core?** It materializes results into memory. Filters added afterward run in memory instead of being translated to SQL. Filter and project before materialization.

## Practice
1. Change a list after defining a deferred query.
2. Demonstrate immediate execution with ToList.
3. Enumerate a query twice.
4. Write an EF Core filter and projection before ToListAsync.
