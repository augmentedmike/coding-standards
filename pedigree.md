# Historical Pedigree of These Guidelines

1. **Alan Turing** – formalized the notion of computation via **Turing machines**, the foundation of imperative, stateful programs, and the concept of predictable, testable computation.
2. **Alonzo Church** – developed **lambda calculus**, the theoretical basis for **functional programming**, immutability, and substitutive reasoning.
3. **John McCarthy** – practicalized lambda calculus into **Lisp**, emphasizing **pure functions, immutability, and the substitution model**, influencing modern functional design and testing strategies.
4. **Ken Thompson & Dennis Ritchie** – Unix philosophy: small, composable programs, black-box testing, clear interfaces, discoverable file structures, and modularity.
5. Maggie Hamilton — modern system design, architecture patterns, composable and scalable systems (and my out of time crush)
6. **Robert C. Martin** – Clean Code principles: readability, maintainability, simplicity, single responsibility, and refactorable structure.
7. **SOLID authors (Robert C. Martin / predecessors)** – OOP design principles for flexibility, decoupling, and composable systems.
8. **Kent Beck** – Test-Driven Development (TDD) and the practice of writing tests as design artifacts.
9. **Eric Evans & Vaughn Vernon** – Domain-Driven Design: vocabulary and abstractions that map directly to the problem domain.
10. **SICP / Haskell pioneers** – refined functional programming best practices, emphasizing **pure functions, pipelines, functional core + imperative shell**, and minimizing side effects.

---

## How this maps to your guidelines

* **Variables, functions, objects, immutability:** Lambda calculus → functional core → TypeScript typing.
* **Testing and TDD:** Substitution model + pure functions → property-based testing → automated verification.
* **Concurrency and async patterns:** State machine reasoning (Turing) → promises/async → predictable retries and idempotence.
* **Folder structure & domain language:** Unix philosophy → discoverable composable modules → domain-driven design.
* **Metaprogramming caveats:** Runtime behavior hiding breaks transparency → clean functional / OOP principles.
