# How Do Generics Build Reusable and Strictly Typed Code in TypeScript?

## Introduction

In software development, we often write the same logic for different data types. For example:

- Store numbers
- Store strings
- Store users

Instead of rewriting the same function multiple times, TypeScript gives us **Generics**.

Generics allow us to create reusable code while preserving strong type safety.

---

## What are Generics?

Generics are placeholders for types.

Instead of hardcoding one type, we use a variable like `T`.

```ts
function identity<T>(value: T): T {
  return value;
}