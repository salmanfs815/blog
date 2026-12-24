---
title: "Learning Kotlin in a Week, and Why It Stuck"
date: 2020-07-20
description: "A course assignment to learn a new language and compare it with Haskell: a report on Kotlin's design, plus exercises and sample programs, written in about a week."
tags:
  - projects
  - kotlin
  - programming-languages
  - sfu
---

In Comparative Programming Languages at SFU (CMPT 383, Summer 2020), the second assignment was simple to state: pick a language you've never used, learn it, and explain it to your classmates. The deliverables were a four-to-five page report on the language's design, re-implementations of earlier exercises (which we'd written in Haskell), and a few sample programs that showed off what the language does well.

Kotlin wasn't on the course's suggested list, which leaned toward languages like Clojure, Erlang, OCaml and Rust. I chose it anyway. After 16 months of writing Java at Red Hat, a language designed to fix Java's pain points, and the one Google had made first-class on Android, was a natural pick.

## Learning it fast

My project files tell the story of the week. I started on July 12 with a "hello world", worked through Udacity's Kotlin Bootcamp for Programmers over the next couple of days, and filled a playground project with experiments: classes and inheritance, generics, extension functions, lambdas, collections and enums. By July 15 the exercises were done, and the sample programs and report were finished on July 20.

## What the report covered

I organised the report around the questions the course had trained us to ask of any language:

- **Design principles:** minimal boilerplate without losing readability, fixing what developers dislike about Java, type safety, and full Java interoperability.
- **Paradigms:** Kotlin is object-oriented first, with conveniences like automatic getters and setters, data classes, sealed classes and extension functions. It also borrows heavily from functional programming, with lambdas, inline functions and tail recursion.
- **Type system:** static typing with type inference, `val` versus `var`, and read-only versus mutable collections.
- **Null safety:** Kotlin's answer to Tony Hoare's "billion dollar mistake". A type can't hold `null` unless you say so with `?`, and the `?.` and `?:` operators make handling it painless.
- **Memory management** and a few features I found delightful, like almost everything being an expression.

## Haskell, translated

The exercise re-implementations were the most fun, because they forced a direct comparison. Haskell's lazy, infinite lists map neatly onto Kotlin's sequences. For example, a linear-time Fibonacci becomes a generated sequence of pairs:

```kotlin
val fibs = generateSequence(Pair(0, 1)) { Pair(it.second, it.first + it.second) }
    .map { it.first }

fun fib(n: Int) = fibs.drop(n).first()
```

Merge sort became a single generic function that sorts anything `Comparable`, so the same code sorts numbers and the letters of a sentence. The Collatz "hailstone" sequence was another `generateSequence` one-liner.

## Sample programs

The three sample programs each showed one idea:

- **Custom getters and setters:** a rectangular prism whose `volume` is a computed property. Setting the volume quietly recalculates the height.
- **Sealed classes:** because the compiler knows every subclass of a sealed `Shape`, a `when` expression over shapes needs no `else` branch.
- **Extension functions:** adding a `printArray()` method to the standard `Array` type without touching its source.

## Why it stuck

The assignment asked us to explain a language to our classmates. In the end it sold me on one. Kotlin's mix of Java's ecosystem with null safety and concise, expressive code is why I reached for it, years later, to build [Hifz Companion](/posts/hifz-companion-android/), my Android app.
