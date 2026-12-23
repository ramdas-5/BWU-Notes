# Module IV: Exception Handling in Java (8 Hours)

## 1. Exception Hierarchy
![Java Exception Hierarchy](./images/m4_exception_hierarchy.png)

- **`Throwable`** is the root class:
  - **`Error`:** Serious JVM/system failures (`OutOfMemoryError`, `StackOverflowError`) — not meant to be caught.
  - **`Exception`:** Recoverable application conditions:
    - **Checked Exceptions:** Checked at **compile time** (`IOException`, `SQLException`, `ClassNotFoundException`). Must be caught or declared with `throws`.
    - **Unchecked Exceptions (`RuntimeException`):** Occur at **runtime** (`ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`).

---

## 2. Exception Handling Keywords

| Keyword | Purpose |
| :--- | :--- |
| **`try`** | Block of code monitored for exceptions |
| **`catch`** | Handles a specific exception type thrown in the `try` block (specific exceptions before general ones) |
| **`finally`** | Always executes (whether an exception occurred or not) — used for closing files/DB connections |
| **`throw`** | Explicitly throws a single exception instance (`throw new IllegalArgumentException("Invalid");`) |
| **`throws`** | Declares checked exceptions a method might propagate to its caller |

### Custom (User-Defined) Exceptions
```java
class InvalidAgeException extends Exception {
    public InvalidAgeException(String msg) { super(msg); }
}
```

---

## Quick Revision Checklist
- [ ] Draw the `Throwable` hierarchy and distinguish Checked vs. Unchecked exceptions.
- [ ] Explain `try-catch-finally`, `throw` vs. `throws`, and write a custom exception class.
