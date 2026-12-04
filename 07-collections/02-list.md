# 02 - Working with `List<T>`

[Previous: Project setup and Student model](01-project-and-model.md) | [Next: Queue<T>](03-queue.md)

## What is a list?

A `List<T>` is an ordered, dynamic collection. It stores items of one type and
allows you to access them by index. Unlike an array, its size can grow or shrink.

Use a list when:

- The number of items is not fixed
- You need an ordered sequence
- You need to access, insert, search for, sort, or remove items

## 1. Create a list

Replace `Program.cs` with:

```csharp
using CollectionsApp.Models;
using System.Linq;

List<Student> students = new();
```

The `students` variable is a list that can only contain `Student` objects.

## 2. Add items

Use `Add()` for one item:

```csharp
students.Add(new Student(101, "Ana Lopez", 20, "Computer Science"));
students.Add(new Student(102, "Luis Perez", 22, "Mathematics"));
```

Use `AddRange()` to add several items:

```csharp
students.AddRange(
[
    new Student(103, "Sara Kim", 21, "Physics"),
    new Student(104, "Omar Diaz", 23, "Engineering")
]);
```

## 3. Read list items

Use `Count` for the number of items and an index for a specific item:

```csharp
Console.WriteLine($"Student count: {students.Count}");
Console.WriteLine($"First student: {students[0]}");
```

Indexes start at zero. The last valid index is `students.Count - 1`.

Print every student:

```csharp
foreach (Student student in students)
{
    Console.WriteLine(student);
}
```

## 4. Insert and search

`Insert()` places an item at a specific index:

```csharp
students.Insert(1, new Student(105, "Mia Chen", 19, "Biology"));
```

Use `Find()` to get the first item that matches a condition:

```csharp
Student? computerScienceStudent =
    students.Find(student => student.Major == "Computer Science");

if (computerScienceStudent is not null)
{
    Console.WriteLine($"Found: {computerScienceStudent}");
}
```

Use `FindAll()` when the result can contain multiple students:

```csharp
List<Student> olderStudents =
    students.FindAll(student => student.Age >= 21);

Console.WriteLine("Students age 21 or older:");
foreach (Student student in olderStudents)
{
    Console.WriteLine(student);
}
```

Use `Exists()` when you only need a `bool` result:

```csharp
bool hasEngineeringStudent =
    students.Exists(student => student.Major == "Engineering");

Console.WriteLine($"Has an engineering student: {hasEngineeringStudent}");
```

## 5. Sort the list

Sort by age:

```csharp
var sortedStudents = students.OrderBy(s => s.Age).ToList();

Console.WriteLine("Sorted by age:");
foreach (Student student in sortedStudents)
{
    Console.WriteLine(student);
}
```

## 6. Remove items

`RemoveAt()` removes an item by index:

```csharp
students.RemoveAt(0);
```

`RemoveAll()` removes every item that matches a condition:

```csharp
int removedCount =
    students.RemoveAll(student => student.Major == "Mathematics");

Console.WriteLine($"Removed {removedCount} mathematics student(s).");
```

`Clear()` removes every item:

```csharp
students.Clear();
Console.WriteLine($"Student count after Clear: {students.Count}");
```

## Exercises

1. Add a fifth student.
2. Use `FindAll()` to print all students at least 22 years old.
3. Use `RemoveAll()` to remove students in the Biology major.

---

[Previous: Project setup and Student model](01-project-and-model.md) | [Next: Queue<T>](03-queue.md)
