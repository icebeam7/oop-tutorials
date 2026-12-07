# 02 - Generic Repository

## 1. A generic interface with a constraint

Add `Data/IRepository.cs`. `where T : IEntity` guarantees that every `T` has an
`Id`:

```csharp
using GenericsApp.Models;

namespace GenericsApp.Data;

public interface IRepository<T> where T : IEntity
{
    void Add(T item);
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
    bool Remove(int id);
}
```

## 2. A generic class

Add `Data/InMemoryRepository.cs`. Thanks to the constraint, the class can read
`item.Id` without knowing the concrete type:

```csharp
using GenericsApp.Models;

namespace GenericsApp.Data;

public class InMemoryRepository<T> : IRepository<T> where T : IEntity
{
    private readonly Dictionary<int, T> items = new();

    public void Add(T item)
    {
        if (!items.TryAdd(item.Id, item))
            throw new InvalidOperationException($"An item with Id {item.Id} already exists.");
    }

    public T? GetById(int id) => items.GetValueOrDefault(id);

    public IReadOnlyList<T> GetAll() => items.Values.ToList();

    public bool Remove(int id) => items.Remove(id);
}
```

## 3. Use it with two types

Replace `Program.cs`:

```csharp
using GenericsApp.Data;
using GenericsApp.Models;

var students = new InMemoryRepository<Student>();
students.Add(new Student(1, "Ann Smith", 20));
students.Add(new Student(2, "Sam Peterson", 23));
students.Add(new Student(3, "Mary Kim", 19));

var products = new InMemoryRepository<Product>();
products.Add(new Product(1, "Keyboard", 49.90m));
products.Add(new Product(2, "Monitor", 199.99m));

Console.WriteLine($"Students: {students.GetAll().Count}");
Console.WriteLine($"Products: {products.GetAll().Count}");
```

Run `dotnet run`:

```text
Students: 3
Products: 2
```

## 4. Type safety

Try adding this line:

```csharp
students.Add(new Product(9, "Mouse", 10m));
```

It does not compile: `InMemoryRepository<Student>` only accepts `Student`.
With `object` this mistake would only appear at runtime.
