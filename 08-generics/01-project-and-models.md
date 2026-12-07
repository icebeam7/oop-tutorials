# 01 - Project and Models

[Generics overview](README.md) | [Next: Generic repository](02-generic-repository.md)

## 1. Create the project

```bash
dotnet new console -n GenericsApp
```

Create the folder `Models`

## 2. Create the models

Every stored type must expose an `Id`. Express that with an interface.

Add `Models/IEntity.cs`:

```csharp
namespace GenericsApp.Models;

public interface IEntity
{
    int Id { get; }
}
```

Add `Models/Student.cs`:

```csharp
namespace GenericsApp.Models;

public record Student(int Id, string FullName, int Age) : IEntity;
```

Student is a `record`. The difference between `class` and `record` is that a record provides value-based equality, while a class uses reference-based equality by default. Also, a record automatically generates **constructors, accessors/properties, and useful methods** such as `ToString` or `GetHashCode`. In a class, you often have to write or configure these yourself.

Add `Models/Product.cs`:

```csharp
namespace GenericsApp.Models;

public record Product(int Id, string Name, decimal Price) : IEntity;
```

Two unrelated types share only `IEntity`. The generic code you write next will
depend on that interface, not on the concrete classes.

[Next: Generic repository](02-generic-repository.md)
