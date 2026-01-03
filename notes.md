# Kotlin vs Java – Quick Notes

## Programming Paradigm

* **Kotlin**: Supports **Functional Programming** + Object-Oriented
* **Java**: Primarily **Object-Oriented Programming (OOP)**

---

## REPL

* **REPL** = **Read – Evaluate – Print – Loop**
* Used for quick testing and learning

**Path in IDE:**

```
Tools → kotlin → Create REPL
```

---

## Creating Variables

### Kotlin

```kotlin
var identifier = value        // mutable
val identifier = value        // immutable
```

* `val` = immutable (cannot be reassigned)

### Java

```java
final int x = 10;             // immutable
int y = 5;                    // mutable
```

* `final` in Java ≈ `val` in Kotlin

---

## Data Types

### Java

* **Primitive Types**: `int`, `double`, `boolean`, `char`, etc.
* **Reference Types**: Objects, Arrays, Classes

### Kotlin

* **Only Reference Types**
* Primitives are handled internally (boxed/unboxed automatically)

Example:

```kotlin
val a: Int = 10   // treated as object
```

---

## Quick Comparison Table

| Feature            | Kotlin           | Java                  |
| ------------------ | ---------------- | --------------------- |
| Programming Style  | Functional + OOP | OOP                   |
| REPL Support       | Yes              | No (by default)       |
| Mutable Variable   | `var`            | normal variable       |
| Immutable Variable | `val`            | `final`               |
| Data Types         | Reference only   | Primitive + Reference |

---

## Notes

* Kotlin reduces boilerplate code
* Kotlin is fully interoperable with Java
* Safer code with null-safety and immutability by default
