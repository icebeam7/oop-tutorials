# 04 - Working with `Stack<T>`

[Previous: Queue<T>](03-queue.md) | [Next: Dictionary<TKey, TValue>](05-dictionary.md)

## What is a stack?

A `Stack<T>` is a last-in, first-out (LIFO) collection. The last item added to
the stack is the first item removed from it.

Use a stack for:

- Undo history
- Browser navigation history
- A sequence where the most recent item must be handled first

## 1. Create and fill the stack

Replace `Program.cs` with:

```csharp
using CollectionsApp.Models;

Stack<Student> recentlyViewedStudents = new();

recentlyViewedStudents.Push(
    new Student(301, "Ana Lopez", 20, "Computer Science"));
recentlyViewedStudents.Push(
    new Student(302, "Luis Perez", 22, "Mathematics"));
recentlyViewedStudents.Push(
    new Student(303, "Sara Kim", 21, "Physics"));
```

`Push()` adds an item to the top of the stack.

The students were added in this order:

1. Ana
2. Luis
3. Sara

Therefore, Sara is currently at the top.

## 2. Inspect the top item

Use `Count` and `Peek()`:

```csharp
Console.WriteLine($"History size: {recentlyViewedStudents.Count}");

Student topStudent = recentlyViewedStudents.Peek();
Console.WriteLine($"Most recently viewed: {topStudent}");
```

`Peek()` does not remove the item. Calling it on an empty stack throws an
`InvalidOperationException`.

## 3. Remove the top item

`Pop()` returns and removes the top item:

```csharp
Student removedStudent = recentlyViewedStudents.Pop();
Console.WriteLine($"Removed from history: {removedStudent}");
```

Calling `Pop()` on an empty stack throws an exception.

## 4. Use safe operations

Use `TryPeek()` and `TryPop()` when the stack might be empty:

```csharp
if (recentlyViewedStudents.TryPeek(out Student? top))
{
    Console.WriteLine($"Top: {top}");
}

while (recentlyViewedStudents.TryPop(out Student? currentStudent))
{
    Console.WriteLine($"Undo view of: {currentStudent}");
}
```

## 5. Search and copy

`Contains()` checks for the same object instance:

```csharp
Student omar = new(304, "Omar Diaz", 23, "Engineering");
recentlyViewedStudents.Push(omar);

Console.WriteLine(
    $"Omar is in the stack: {recentlyViewedStudents.Contains(omar)}");
```

`ToArray()` returns a snapshot from the top of the stack to the bottom:

```csharp
Student[] history = recentlyViewedStudents.ToArray();

foreach (Student student in history)
{
    Console.WriteLine(student);
}
```

Use `Clear()` to empty the stack:

```csharp
recentlyViewedStudents.Clear();
```

## Exercises

1. Push four students onto the stack.
2. Use `Pop()` to remove the two most recent students.
3. Use `TryPeek()` to display the new top student.

---

[Previous: Queue<T>](03-queue.md) | [Next: Dictionary<TKey, TValue>](05-dictionary.md)
