# 03 - Working with `Queue<T>`

[Previous: List<T>](02-list.md) | [Next: Stack<T>](04-stack.md)

## What is a queue?

A `Queue<T>` is a first-in, first-out (FIFO) collection. The first item added
to the queue is the first item removed from it.

Use a queue when items need to be processed in arrival order, such as:

- A help-desk waiting line
- Messages waiting to be processed
- Students waiting for registration

## 1. Create and fill the queue

Replace `Program.cs` with:

```csharp
using CollectionsApp.Models;

Queue<Student> registrationQueue = new();

registrationQueue.Enqueue(new Student(201, "Ana Lopez", 20, "Computer Science"));
registrationQueue.Enqueue(new Student(202, "Luis Perez", 22, "Mathematics"));
registrationQueue.Enqueue(new Student(203, "Sara Kim", 21, "Physics"));
```

`Enqueue()` adds an item to the end of the queue.

## 2. Inspect the queue

Use `Count` to get the number of waiting students:

```csharp
Console.WriteLine($"Students waiting: {registrationQueue.Count}");
```

Use `Peek()` to view the next student without removing that student:

```csharp
Student nextStudent = registrationQueue.Peek();
Console.WriteLine($"Next: {nextStudent}");
```

Calling `Peek()` on an empty queue throws an `InvalidOperationException`.

## 3. Process an item

`Dequeue()` returns and removes the item at the front:

```csharp
Student registeredStudent = registrationQueue.Dequeue();
Console.WriteLine($"Registered: {registeredStudent}");
Console.WriteLine($"Students still waiting: {registrationQueue.Count}");
```

Calling `Dequeue()` on an empty queue also throws an exception.

## 4. Avoid exceptions with `TryPeek()` and `TryDequeue()`

Use the `Try...` methods when the queue might be empty:

```csharp
if (registrationQueue.TryPeek(out Student? studentAtFront))
{
    Console.WriteLine($"At the front: {studentAtFront}");
}
else
{
    Console.WriteLine("No students are waiting.");
}
```

The `out` variable is `null` when the queue is empty.

Process all remaining students safely:

```csharp
while (registrationQueue.TryDequeue(out Student? currentStudent))
{
    Console.WriteLine($"Registering: {currentStudent}");
}

Console.WriteLine($"Finished with {registrationQueue.Count} student(s).");
```

## 5. Search and copy

`Contains()` checks whether the same object instance is present:

```csharp
Student sara = new(204, "Sara Kim", 21, "Physics");
registrationQueue.Enqueue(sara);

Console.WriteLine($"Sara is queued: {registrationQueue.Contains(sara)}");
```

`ToArray()` creates an array snapshot in queue order without removing items:

```csharp
Student[] waitingStudents = registrationQueue.ToArray();

foreach (Student student in waitingStudents)
{
    Console.WriteLine(student);
}
```

Use `Clear()` to remove all waiting items:

```csharp
registrationQueue.Clear();
```


## Exercises

1. Add five students to the queue.
2. Process the first two with `Dequeue()`.
3. Use `ToArray()` to print the remaining students without removing them.
4. Use `TryDequeue()` to empty the queue safely.

---

[Previous: List<T>](02-list.md) | [Next: Stack<T>](04-stack.md)
