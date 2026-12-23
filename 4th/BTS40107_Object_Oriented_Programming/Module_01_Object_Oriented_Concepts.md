# Module I: Object Oriented Concepts (7 Hours)

## 1. Procedural vs. Object-Oriented Programming (OOP)

| Feature | Conventional / Procedural (e.g., C) | Object-Oriented (e.g., Java) |
| :--- | :--- | :--- |
| **Approach** | Top-down (focus on functions/procedures) | Bottom-up (focus on objects & data) |
| **Data Security** | Global data is openly accessible | **Encapsulation** hides data via access specifiers |
| **Code Reuse** | Limited (functions) | High (Inheritance, Composition, Polymorphism) |
| **Scalability** | Hard to maintain large codebases | Modular, maintainable, maps to real-world entities |

**Advantages of OOP:** Modularity, data hiding/security, reusability, extensibility, easier maintenance.  
**Disadvantages of OOP:** Larger program size, slightly slower execution/memory overhead, steeper initial design effort.

---

## 2. Core Pillars & Concepts of OOP
1. **Class:** A blueprint or template defining properties (fields) and behaviors (methods). Occupies no runtime memory until instantiated.
2. **Object:** A runtime instance of a class with **State** (fields), **Behavior** (methods), and **Identity** (memory reference).
3. **Message Passing:** Objects communicate by invoking each other's methods (`obj.method(args)`).
4. **Encapsulation:** Wrapping data (fields) and code (methods) together into a single unit (class) and restricting direct access (`private` fields + `public` getters/setters).
5. **Abstraction:** Hiding internal implementation details and showing only essential features (via `abstract` classes and `interface`s).
6. **Inheritance:** Mechanism where a subclass acquires properties and methods of a superclass (`IS-A` relationship).
7. **Polymorphism:** "Many forms" — ability of an entity to behave differently in different contexts:
   - **Compile-time (Static):** Method Overloading.
   - **Runtime (Dynamic):** Method Overriding.

---

## Quick Revision Checklist
- [ ] Compare Procedural vs. Object-Oriented Programming.
- [ ] Define Class, Object, Message Passing, Encapsulation, Abstraction, Inheritance, and Polymorphism.
