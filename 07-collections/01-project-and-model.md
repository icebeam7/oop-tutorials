# 01 - Project Setup and Student Model

[← Collections overview](README.md) | [Next: List<T> →](02-list.md)

In this lesson, you will create the Console application and the `Student`
model used by every collection tutorial.

## 1. Create the project

Run:

```bash
dotnet new console -n CollectionsApp
cd CollectionsApp
```

Open `Program.cs` and confirm that it contains a minimal starter application.

## 2. Create the model

Create a `Models` directory, then add `Models/Student.cs`:

```csharp
namespace CollectionsApp.Models;

public class Student
{
    public int Id { get; }
    public string FullName { get; }
    public int Age { get; }
    public string Major { get; }

    public Student(int id, string fullName, int age, string major)
    {
        Id = id;
        FullName = fullName;
        Age = age;
        Major = major;
    }

    public override string ToString()
    {
        return $"#{Id} - {FullName}, {Age}, {Major}";
    }
}
```

The model has four read-only properties:

- `Id`: A unique numeric identifier
- `FullName`: The student's full name
- `Age`: The student's age
- `Major`: The student's field of study

The model is now ready for the collection lessons. In the next lesson, you will
store and manipulate multiple students with `List<T>`.

---

[Previous: Collections overview](README.md) | [Next: List<T>](02-list.md)
