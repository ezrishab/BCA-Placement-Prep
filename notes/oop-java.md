# OOP in Java — Interview Notes

## Four pillars
- **Encapsulation:** data + methods together, fields private, access through getters/setters.
- **Inheritance:** a class reuses another class (`extends`); Java supports single inheritance for classes.
- **Polymorphism:** compile-time (method overloading) and runtime (method overriding).
- **Abstraction:** hide implementation — abstract classes and interfaces.

## Frequently asked
1. Abstract class vs interface?
   Abstract class: shared state + partial implementation. Interface: a contract; a class can implement many interfaces.
2. `==` vs `.equals()`?
   `==` compares references for objects; `.equals()` compares values when overridden (e.g. String).
3. Why is String immutable in Java?
   Security, caching in the string pool, and thread safety.
4. Checked vs unchecked exceptions?
   Checked must be handled/declared (IOException); unchecked are runtime errors (NullPointerException).
