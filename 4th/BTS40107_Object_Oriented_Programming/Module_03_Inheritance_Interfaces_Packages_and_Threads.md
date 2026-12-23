# Module III: Inheritance, Interfaces, Packages & Multithreading (12 Hours)

## 1. Inheritance & Polymorphism
- **`extends` Keyword:** Subclass inherits non-private members of superclass. Java supports **Single, Multilevel, and Hierarchical** inheritance for classes (no multiple class inheritance to avoid the Diamond Problem).
- **`super` Keyword:** Accesses superclass constructor (`super()`), fields (`super.x`), or overridden methods (`super.show()`).
- **Method Overriding & Dynamic Method Dispatch:** Subclass provides a specific implementation of a superclass method with the same signature. At runtime, the JVM resolves which method to call based on the **actual object type**, not the reference type (`Parent p = new Child(); p.show();`).
- **`final` Keyword:** `final` variable = constant; `final` method = cannot be overridden; `final` class = cannot be inherited (e.g., `String`).

---

## 2. Abstract Classes vs. Interfaces

| Feature | `abstract class` | `interface` |
| :--- | :--- | :--- |
| **Methods** | Both abstract and concrete methods | Abstract by default (plus `default` & `static` in Java 8+) |
| **Variables** | Instance, static, final, or non-final | Implicitly `public static final` (constants) |
| **Multiple Inheritance** | A class can `extends` only **one** class | A class can `implements` **multiple** interfaces |
| **Constructors** | Can have constructors | Cannot have constructors |

---

## 3. Packages & `CLASSPATH`
- **Package:** A namespace grouping related classes and interfaces (`package com.university.cse;`).
- **Benefits:** Prevents naming conflicts, provides access control (`protected`/default), modularizes code.
- **Importing:** `import java.util.Scanner;` or `import java.util.*;`.

---

## 4. Multithreading in Java
A **thread** is a lightweight sub-process sharing the process's heap memory.

### Thread Lifecycle States
1. **New:** Thread object created (`new Thread()`).
2. **Runnable:** `start()` called; ready for CPU scheduling.
3. **Running:** Currently executing `run()`.
4. **Blocked / Waiting / Timed Waiting:** Waiting for I/O, lock, `sleep()`, or `wait()`.
5. **Terminated:** `run()` completes or unhandled exception occurs.

### Creating Threads
1. **Extending `Thread` class:** Override `public void run()`, call `t.start()`.
2. **Implementing `Runnable` interface (Preferred):** Pass `Runnable` instance to `new Thread(target).start()` — allows extending another class.

### Synchronization & Inter-Thread Communication
- **`synchronized` Keyword:** Ensures mutual exclusion on a method or block using an object's intrinsic lock (monitor).
- **`wait()`, `notify()`, `notifyAll()`:** Defined in `Object` class; must be called inside a `synchronized` block to coordinate threads (e.g., Producer–Consumer).

---

## Quick Revision Checklist
- [ ] Explain Dynamic Method Dispatch with a `Parent p = new Child()` example.
- [ ] Compare `abstract class` vs. `interface` and show how interfaces achieve multiple inheritance.
- [ ] Draw the Thread lifecycle and compare extending `Thread` vs. implementing `Runnable`.
