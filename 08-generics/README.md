# Generics in C#

Generics let you write a class or method once and use it with many types, while the compiler still checks the types for you. In this module you will build a small **repository** that works for `Student` and `Product` using the same code.

## Goals

By the end of this module, you will be able to:

- Create generic interfaces, classes, and methods
- Use constraints (`where T : ...`) to require capabilities
- Explain why generics are type-safe compared with `object`

## The problem

Without generics you would write `StudentRepository`, `ProductRepository`, ... all nearly identical. Using `object` avoids the duplication but loses type safety and needs casts.

## Content

| Part | Topic |
|---|---|
| 1 | Create the project and the models |
| 2 | Generic interface and class: `IRepository<T>` |

[Next: 01 - Project and models](01-project-and-models.md)
