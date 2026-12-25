# Topic 35 – Practical Project: Library Management Console Application

## Objective
Build an in-memory console application managing books and borrowing. Apply classes, encapsulation, interfaces, collections, generics, LINQ, exceptions, nullable references, and events. Data is lost when the process exits; persistence is a later extension.

## Requirements
1. Add, update, delete and search books.
2. Display all books.
3. Issue and return a book.
4. Show availability.
5. Validate input and handle errors.

## Suggested structure
```text
LibraryManagement/
  Program.cs
  Models/Book.cs
  Services/ILibraryService.cs
  Services/LibraryService.cs
  Exceptions/BookNotFoundException.cs
```

## Book model
```csharp
public sealed class Book
{
    public int Id { get; }
    public string Title { get; private set; }
    public string Author { get; private set; }
    public bool IsIssued { get; private set; }

    public Book(int id, string title, string author)
    {
        if (id <= 0) throw new ArgumentOutOfRangeException(nameof(id));
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("Title is required.", nameof(title));
        if (string.IsNullOrWhiteSpace(author))
            throw new ArgumentException("Author is required.", nameof(author));
        Id = id;
        Title = title.Trim();
        Author = author.Trim();
    }

    public void UpdateDetails(string title, string author)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("Title is required.", nameof(title));
        if (string.IsNullOrWhiteSpace(author))
            throw new ArgumentException("Author is required.", nameof(author));
        Title = title.Trim();
        Author = author.Trim();
    }

    public void Issue()
    {
        if (IsIssued) throw new InvalidOperationException("Already issued.");
        IsIssued = true;
    }

    public void Return()
    {
        if (!IsIssued) throw new InvalidOperationException("Not issued.");
        IsIssued = false;
    }
}
```

## Custom exception
```csharp
public sealed class BookNotFoundException : Exception
{
    public BookNotFoundException(int id)
        : base($"Book with ID {id} was not found.") { }
}
```

## Service interface
```csharp
public interface ILibraryService
{
    void Add(Book book);
    void Update(int id, string title, string author);
    void Delete(int id);
    Book GetById(int id);
    IReadOnlyList<Book> GetAll();
    IReadOnlyList<Book> Search(string term);
    void Issue(int id);
    void Return(int id);
}
```

## Service implementation
```csharp
public sealed class LibraryService : ILibraryService
{
    private readonly Dictionary<int, Book> books = new();

    public void Add(Book book)
    {
        ArgumentNullException.ThrowIfNull(book);
        if (!books.TryAdd(book.Id, book))
            throw new InvalidOperationException("Duplicate book ID.");
    }

    public void Update(int id, string title, string author)
        => GetById(id).UpdateDetails(title, author);

    public void Delete(int id)
    {
        if (!books.Remove(id))
            throw new BookNotFoundException(id);
    }

    public Book GetById(int id)
        => books.TryGetValue(id, out var book)
            ? book
            : throw new BookNotFoundException(id);

    public IReadOnlyList<Book> GetAll()
        => books.Values.OrderBy(b => b.Id).ToList();

    public IReadOnlyList<Book> Search(string term)
    {
        if (string.IsNullOrWhiteSpace(term)) return GetAll();
        return books.Values
            .Where(b => b.Title.Contains(term, StringComparison.OrdinalIgnoreCase)
                     || b.Author.Contains(term, StringComparison.OrdinalIgnoreCase))
            .OrderBy(b => b.Title)
            .ToList();
    }

    public void Issue(int id) => GetById(id).Issue();
    public void Return(int id) => GetById(id).Return();
}
```

## Console entry point starter
```csharp
ILibraryService library = new LibraryService();

while (true)
{
    Console.WriteLine("1 Add | 2 List | 3 Search | 0 Exit");
    string? choice = Console.ReadLine();

    try
    {
        switch (choice)
        {
            case "1":
                Console.Write("ID: ");
                if (!int.TryParse(Console.ReadLine(), out int id))
                    throw new ArgumentException("Invalid ID.");
                Console.Write("Title: ");
                string title = Console.ReadLine() ?? "";
                Console.Write("Author: ");
                string author = Console.ReadLine() ?? "";
                library.Add(new Book(id, title, author));
                Console.WriteLine("Book added.");
                break;
            case "2":
                foreach (var book in library.GetAll())
                    Console.WriteLine($"{book.Id} | {book.Title} | {book.Author}");
                break;
            case "3":
                Console.Write("Search: ");
                foreach (var book in library.Search(Console.ReadLine() ?? ""))
                    Console.WriteLine($"{book.Id} | {book.Title} | {book.Author}");
                break;
            case "0":
                return;
            default:
                Console.WriteLine("Invalid option.");
                break;
        }
    }
    catch (Exception ex) when (
        ex is ArgumentException || ex is InvalidOperationException)
    {
        Console.WriteLine($"Operation failed: {ex.Message}");
    }
}
```
Extend the menu with update, delete, issue, and return cases. The sample is a learning baseline, not a production application.

## Concepts demonstrated
| Concept | Application |
|---|---|
| Class/object | Book and LibraryService |
| Encapsulation | Private setters and state-changing methods |
| Constructor | Initialization and validation |
| Interface | ILibraryService |
| Inheritance | Custom exception derives from Exception |
| Collections/generics | Dictionary and IReadOnlyList |
| LINQ | Where, OrderBy, ToList |
| Exception handling | Validation and missing-book handling |
| Nullable references | `string? choice` |
| Conversion | `int.TryParse` |

## Extension exercises
1. Add Member and track borrowers.
2. Add a maximum borrowing limit.
3. Add due dates and overdue calculations.
4. Add a BookIssued event.
5. Add unit tests.
6. Add JSON file persistence.
7. Separate console UI from business rules.

## Project interview questions
**Q1. Why use an interface?** It defines a service contract without coupling callers to one implementation, improving testability and replaceability.

**Q2. Why encapsulate IsIssued?** Methods such as Issue and Return enforce business rules and preserve valid state.

**Q3. Why use TryParse?** It handles expected invalid user input without exceptions for normal control flow.

**Q4. Why use Dictionary?** It provides efficient lookup by ID and prevents duplicate keys. A persistent implementation should also enforce uniqueness in the database.

**Q5. Why is this not production-ready?** It lacks persistence, authentication, transaction handling, concurrency strategy, and comprehensive tests.

## Completion checklist
- [ ] Add, update, delete and search books.
- [ ] Display all books.
- [ ] Issue and return books.
- [ ] Validate input and handle errors.
- [ ] Add unit tests.
- [ ] Explain every applied C# concept.
