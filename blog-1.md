# Why is `any` a Type Safety Hole, and Why is `unknown` the Safer Choice?

## Introduction

TypeScript is popular because it adds **type safety** to JavaScript. It helps developers catch errors before running code. But TypeScript also provides two special types: `any` and `unknown`.

Many beginners use `any` because it removes errors quickly. However, `any` is dangerous because it disables TypeScript's protection. That is why developers call it a **type safety hole**.

On the other hand, `unknown` is a safer alternative when handling unpredictable data such as API responses or user input.

---

## What is `any`?

The `any` type tells TypeScript:

> "This value can be anything."

When you use `any`, TypeScript stops checking types.

```ts
let value: any = "Hello";

value.toUpperCase(); // Works
value = 123;
value.toUpperCase(); // Runtime Error!
```
