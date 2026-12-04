# 05 - Working with `Dictionary<TKey, TValue>`

[Previous: Stack<T>](04-stack.md) | [Collections overview](README.md)

## What is a dictionary?

A `Dictionary<TKey, TValue>` stores key-value pairs. Each key must be unique and
is used to find its associated value quickly.

Use a dictionary when:

- Each value has a unique identifier
- You need to look up values by key
- Index-based ordering is not important

For example, a student ID can be the key, and a `Student` object can be the
value.

## 1. Create a dictionary

Replace `Program.cs` with:

```csharp
using CollectionsApp.Models;

Dictionary<int, Student> studentsById = new();
```

The dictionary key is an `int`, and the value is a `Student`.

## 2. Add students

Use `Add()`:

```csharp
studentsById.Add(
    401,
    new Student(401, "Ana Lopez", 20, "Computer Science"));

studentsById.Add(
    402,
    new Student(402, "Luis Perez", 22, "Mathematics"));
```

`Add()` throws an `ArgumentException` if the key already exists.

Use `TryAdd()` when duplicate keys are possible:

```csharp
bool wasAdded = studentsById.TryAdd(
    402,
    new Student(402, "Different Student", 22, "Mathematics"));

Console.WriteLine($"Added duplicate ID: {wasAdded}");
```

`TryAdd()` returns `false` without replacing the existing value.

You can also add or replace a value with the indexer:

```csharp
studentsById[403] = new Student(403, "Sara Kim", 21, "Physics");
```

The indexer adds key `403` if it does not exist or updates it if it already
exists.

## 3. Read students

Use the indexer for a key you know exists:

```csharp
Student ana = studentsById[401];
Console.WriteLine(ana);
```

Looking up a missing key with the indexer throws a `KeyNotFoundException`.

Use `TryGetValue()` to look up a student safely:

```csharp
if (studentsById.TryGetValue(402, out Student? luis))
{
    Console.WriteLine($"Found: {luis}");
}
else
{
    Console.WriteLine("Student 402 was not found.");
}
```

## 4. Check keys and values

`ContainsKey()` checks whether an identifier exists:

```csharp
Console.WriteLine(
    $"Contains student 401: {studentsById.ContainsKey(401)}");
```

`ContainsValue()` searches for the same value instance:

```csharp
Console.WriteLine(
    $"Contains Ana: {studentsById.ContainsValue(ana)}");
```

Access only the keys or values:

```csharp
foreach (int studentId in studentsById.Keys)
{
    Console.WriteLine($"Key: {studentId}");
}

foreach (Student student in studentsById.Values)
{
    Console.WriteLine($"Value: {student}");
}
```

Do not rely on dictionary entries having a particular iteration order.

## 5. Iterate through key-value pairs

```csharp
foreach (KeyValuePair<int, Student> entry in studentsById)
{
    Console.WriteLine($"{entry.Key}: {entry.Value}");
}
```

`KeyValuePair<TKey, TValue>` provides a pair's `Key` and `Value`.

## 6. Update and remove items

The indexer replaces an existing value:

```csharp
studentsById[403] =
    new Student(403, "Sara Kim", 22, "Data Science");
```

Use `Remove()` to remove a key:

```csharp
bool wasRemoved = studentsById.Remove(402);
Console.WriteLine($"Student 402 removed: {wasRemoved}");
```

`Remove()` returns `false` when the key does not exist.

Use `Clear()` to remove every pair:

```csharp
studentsById.Clear();
Console.WriteLine($"Dictionary count: {studentsById.Count}");
```

## Your turn

1. Add three students with unique IDs.
2. Try to add a duplicate ID with `TryAdd()`.
3. Update one student with the indexer.
4. Search for a missing ID with `TryGetValue()`.
5. Remove one student with `Remove()`.

## Collection summary

| Collection | Order | Add | Read/remove | Best for |
|---|---|---|---|---|
| `List<T>` | Index order | `Add()` | Index, `RemoveAt()` | Ordered, editable sequences |
| `Queue<T>` | FIFO | `Enqueue()` | `Peek()`, `Dequeue()` | Arrival-order processing |
| `Stack<T>` | LIFO | `Push()` | `Peek()`, `Pop()` | Most-recent-item processing |
| `Dictionary<TKey,TValue>` | Not guaranteed | `Add()` or indexer | Key lookup, `Remove()` | Fast key-value lookup |

---

[Previous: Stack<T>](04-stack.md) | [Collections overview](README.md)
