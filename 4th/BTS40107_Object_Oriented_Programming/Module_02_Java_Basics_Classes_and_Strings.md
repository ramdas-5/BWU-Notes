# Module II: Class, Object Properties & Strings in Java (10 Hours)

## 1. Java Architecture: Bytecode & JVM
![JVM Execution Flow](./images/m2_jvm_execution_flow.png)

- **JDK** (Development Kit) = **JRE** (Runtime Environment) + Dev tools (`javac`, `jdb`).
- **JRE** = **JVM** (Java Virtual Machine) + Core Class Libraries.
- **Bytecode (`.class`):** Platform-independent intermediate code executed by the JVM (interpreted + JIT compiled).

---

## 2. Data Types, Operators, Control Flow & Arrays
- **Primitive Types (8):** `byte` (1B), `short` (2B), `int` (4B), `long` (8B), `float` (4B), `double` (8B), `char` (2B Unicode), `boolean` (1 bit).
- **Arrays:** Fixed-size homogeneous objects (`int[] arr = new int[5];`).

---

## 3. Classes, Objects, Constructors & Memory
- **Constructors:** Special methods with the same name as the class and no return type, used to initialize objects (Default, Parameterized, Copy).
- **`this` Keyword:** Refers to the current object instance (resolves shadowing between instance variables and parameters; `this()` chains constructors).
- **`static` Keyword:** Belongs to the **class** rather than any instance (`static` variables shared across all objects; `static` methods cannot access non-static members directly; `static` blocks run once at class loading).
- **Garbage Collection & `finalize()`:** JVM's Garbage Collector automatically reclaims unreachable objects on the Heap. (`finalize()` was called before GC, though deprecated in modern Java).
- **Parameter Passing:** Java is strictly **Call by Value** — primitives pass a copy of the value; object references pass a copy of the reference (so mutating the object's fields affects the caller's object, but reassigning the reference does not).
- **Objects as Parameters & Return Types:** Methods can accept objects and return newly constructed objects.
- **Nested & Inner Classes:** Static nested class, non-static inner class, local inner class, and anonymous inner class.

---

## 4. `String` vs. `StringBuffer`
| Feature | `String` | `StringBuffer` |
| :--- | :--- | :--- |
| **Mutability** | **Immutable** (any edit creates a new object in String Pool/Heap) | **Mutable** (modifies character sequence in place) |
| **Thread Safety** | Thread-safe (due to immutability) | **Thread-safe** (methods are `synchronized`) |
| **Performance** | Slow for heavy concatenation in loops | Fast for repeated modifications |

### Essential `String` Methods
`charAt(i)`, `compareTo(s)`, `equals(s)`, `equalsIgnoreCase(s)`, `indexOf(ch)`, `length()`, `substring(start, end)`, `toCharArray()`, `toLowerCase()`, `toUpperCase()`, `toString()`, `trim()`, `valueOf(val)`.

### Essential `StringBuffer` Methods
`append(s)`, `capacity()`, `charAt(i)`, `delete(start, end)`, `deleteCharAt(i)`, `ensureCapacity(min)`, `getChars(...)`, `indexOf(s)`, `insert(offset, s)`, `length()`, `setCharAt(i, ch)`, `setLength(len)`, `substring(start)`, `toString()`.

---

## 5. Command-Line Arguments & Keyboard I/O
- **Command-Line Arguments:** Passed into `public static void main(String[] args)` as `args[0]`, `args[1]`, etc.
- **Keyboard Input:**
  - `Scanner sc = new Scanner(System.in);` $\to$ `nextInt()`, `nextLine()`, `nextDouble()` (easy parsing, slightly slower).
  - `BufferedReader br = new BufferedReader(new InputStreamReader(System.in));` $\to$ `br.readLine()` (fast, throws `IOException`).

---

## Quick Revision Checklist
- [ ] Explain how JVM and Bytecode enable "Write Once, Run Anywhere".
- [ ] Distinguish `String` (immutable) vs. `StringBuffer` (mutable, synchronized) and list key methods.
- [ ] Explain `this`, `static`, method overloading, and Call by Value for object references.
