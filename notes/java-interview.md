# Java Interview Notes

Core Java revision for placement interviews — the topics that come up again and again for BCA/final-year students, with short answers you can say out loud.

## 1. JDK, JRE and JVM
- **JVM** runs bytecode; it is what makes Java platform-independent ("write once, run anywhere").
- **JRE** = JVM + standard libraries, enough to *run* a Java program.
- **JDK** = JRE + compiler (`javac`) and tools, needed to *develop* Java programs.

## 2. Data types and wrappers
- Primitives: `byte, short, int, long, float, double, char, boolean` — stored by value.
- Wrapper classes (`Integer`, `Double`, ...) are objects; autoboxing converts automatically.
- `==` compares references for objects, `.equals()` compares content. Always use `.equals()` for `String`.

## 3. Strings
- `String` is immutable — every change creates a new object. Use `StringBuilder` in loops.
- String pool: literals are reused, `new String("x")` forces a fresh object.
- Useful methods: `length()`, `charAt()`, `substring()`, `split()`, `toCharArray()`, `equalsIgnoreCase()`.

## 4. OOP pillars (one-line answers)
- **Encapsulation:** data + methods together, fields `private`, access via getters/setters.
- **Inheritance:** `extends` reuses parent class behaviour; Java supports single inheritance for classes.
- **Polymorphism:** overloading (compile time, same name different parameters) and overriding (runtime, subclass replaces parent method).
- **Abstraction:** `abstract` class (partial) vs `interface` (contract; a class can implement many interfaces).

## 5. Collections — pick the right one
- `ArrayList` — fast index access, slow insert in middle. `LinkedList` — fast insert/delete, slow access.
- `HashSet` — unique elements, no order. `TreeSet` — sorted unique elements.
- `HashMap` — key-value pairs, O(1) average lookup; keys must have correct `hashCode()`/`equals()`.
- `ArrayDeque`/`PriorityQueue` — queue/stack and heap-based priority work.

## 6. Exception handling
- Checked exceptions (e.g. `IOException`) must be handled or declared; unchecked (`NullPointerException`, `ArithmeticException`) signal bugs.
- `try-catch-finally`: `finally` runs even after `return` (except `System.exit`).
- Throw specific exceptions with clear messages; never swallow an exception silently.

## 7. Multithreading basics
- Create a thread by extending `Thread` or implementing `Runnable` (preferred — keeps inheritance free).
- `synchronized` prevents two threads corrupting shared data; the cost is waiting.
- Thread states: New → Runnable → Running → Blocked/Waiting → Terminated.

## 8. Common interview questions
1. Why is Java platform independent? — Bytecode runs on any JVM.
2. `final`, `finally`, `finalize`? — Constant / cleanup block / old GC hook (avoid).
3. Abstract class vs interface? — "Is-a with shared code" vs "can-do contract".
4. How does `HashMap` work internally? — Hash of key → bucket → linked list/tree on collision.
5. Can we override a `static` method? — No, static methods are hidden, not overridden.
6. What is the difference between `ArrayList` and array? — Resizable, objects only, utility methods.
7. How do you make a class immutable? — `final` class, private final fields, no setters, defensive copies.

## Practice tasks
- Reverse a string without `StringBuilder.reverse()`, then with it — compare.
- Count character frequency with a `HashMap` and print the most frequent character.
- Write a small `BankAccount` class with encapsulation and a custom exception for over-withdrawal.
- Sort a list of students by marks using `Comparator`.

## Author

**Rishab Kumar (ezrishab)** — final-year BCA student at CIMAGE Professional College, Patna, Bihar (2024–2027), building with Flutter, Java, React and Python. Open to internships and entry-level IT roles.

- GitHub: https://github.com/ezrishab
- LinkedIn: https://www.linkedin.com/in/ezrishab/
- Instagram: https://www.instagram.com/ezrishab/
- Portfolio: https://ezrishab.github.io/
- Google Developer: https://g.dev/ezrishab
