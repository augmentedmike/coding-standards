# TypeScript Coding Standards

Clean Code concepts adapted for TypeScript, extended with machine-coded repo standards, functional design principles, and operational tooling requirements.

## Table of Contents

  1. [Introduction](#introduction)
  2. [Variables](#variables)
  3. [Functions](#functions)
  4. [Objects and Data Structures](#objects-and-data-structures)
  5. [Classes](#classes)
  6. [SOLID](#solid)
  7. [Testing](#testing)
  8. [Concurrency](#concurrency)
  9. [Error Handling](#error-handling)
  10. [Formatting](#formatting)
  11. [Comments](#comments)
  12. [Complexity](#complexity)
  13. [File Naming](#file-naming)
  14. [Linting](#linting)
  15. [Unit and Functional Testing](#unit-and-functional-testing)
  16. [Immutability and Idempotence](#immutability-and-idempotence)
  17. [Runtime Decoration and Metaprogramming](#runtime-decoration-and-metaprogramming)
  18. [DSLs and Domain Language](#dsls-and-domain-language)
  19. [Folder Structure and Junk Drawers](#folder-structure-and-junk-drawers)
  20. [Runtime: Bun over Node](#runtime-bun-over-node)

## Introduction

Clean Code concepts adapted for TypeScript, extended with functional design, machine-readable repository practices, and operational tooling. These guidelines codify decades of computer science and software engineering thinking, from **Turing’s state machines** and **Church’s lambda calculus**, through **John McCarthy’s functional programming**, **Ken Thompson’s Unix philosophy**, to **Robert C. Martin’s Clean Code** and modern TypeScript tooling.

These standards are **not a style guide**. They are a framework for producing **readable, reusable, refactorable, and testable software** in repositories consumed by both humans and machines. They emphasize:

* **Meaningful names and domain vocabulary** (McCarthy → DDD)
* **Functional core, imperative shell** (Church → pure functions)
* **Composability and discoverability** (Thompson → Unix philosophy)
* **SOLID, TDD, and immutability** (Martin → Clean Code)
* **Idempotence, type safety, and machine-readable APIs** (modern TypeScript)

Not every principle must be followed strictly, and fewer will be universally agreed upon. Consider them a **touchstone**, not a rulebook, guiding software design toward clarity, correctness, and maintainability.

**[⬆ back to top](#table-of-contents)**

## Variables

### Use meaningful variable names

Distinguish names so the reader knows what the differences offer.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use pronounceable variable names

If you can't pronounce it, you can't discuss it without sounding like an idiot.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use the same vocabulary for the same type of variable

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use searchable names

We read more code than we write. Make names searchable. Tools like [ESLint](https://typescript-eslint.io/) can help identify magic strings and magic numbers.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use explanatory variables

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Avoid Mental Mapping

Explicit is better than implicit. *Clarity is king.*

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Don't add unneeded context

If your class/type/object name tells you something, don't repeat that in your variable name.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use default arguments instead of short circuiting or conditionals

Default arguments are often cleaner than short circuiting.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

### Use enum to document the intent

Enums help document the intent of the code. Use them when you are concerned about values being different rather than the exact value.

→ [`examples/ts/variables.md`](examples/ts/variables.md)

**[⬆ back to top](#table-of-contents)**

## Functions

### Function arguments (2 or fewer ideally)

Limiting the number of function parameters makes testing easier. Having more than three leads to a combinatorial explosion of test cases.

One or two arguments is the ideal case, three should be avoided, anything more should be consolidated. Usually more than two arguments means the function is trying to do too much. Consider using object literals when you need many arguments.

Using [destructuring](https://basarat.gitbook.io/typescript/future-javascript/destructuring) makes function expectations clear, simulates named parameters, clones primitive values to prevent side effects, and allows TypeScript to warn about unused properties.

You can further improve readability using [type aliases](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-aliases).

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Functions should do one thing

This is the most important rule in software engineering. When functions do more than one thing, they are harder to compose, test, and reason about. A function isolated to one action can be refactored easily and reads much cleaner.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Function names should say what they do

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Functions should only be one level of abstraction

More than one level of abstraction usually means the function is doing too much. Splitting functions leads to reusability and easier testing.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Remove duplicate code

Duplicate code means more than one place to alter something when logic changes. Getting the abstraction right is critical — follow the [SOLID](#solid) principles. Bad abstractions can be worse than duplicate code.

When two implementations from different modules look similar but live in different domains, duplication may be acceptable and preferred over extracting common code, which creates an indirect dependency between modules.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Set default objects with Object.assign or destructuring

The spread operator and `Object.assign()` are similar. The main difference is that spreading defines new properties while `Object.assign()` sets them. See [`--strictNullChecks`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html#--strictnullchecks) to prevent passing explicit `undefined` or `null`.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Don't use flags as function parameters

Flags tell users the function does more than one thing. Split functions that follow different code paths based on a boolean.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Avoid Side Effects (part 1)

A function produces a side effect if it does anything other than take a value in and return a value out. Centralize where side effects occur. Don't have several functions and classes that write to a particular file — have one service that does it.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Avoid Side Effects (part 2)

In JavaScript, objects and arrays are mutable values. A function can change an object's properties or alter array contents, causing bugs elsewhere. Have functions that modify collections always clone and return the clone rather than mutating the input.

There are [great libraries](https://github.com/immutable-js/immutable-js) that allow this programming approach to be fast and not as memory-intensive as manual cloning.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Don't write to global functions

Polluting globals can clash with other libraries. If you need to extend native functionality, extend the class rather than modifying the prototype.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Favor functional programming over imperative programming

Functional code is easier to reason about, test, and compose. Favor this style when you can.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Encapsulate conditionals

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Avoid negative conditionals

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Avoid conditionals

You can use polymorphism to achieve the same result in many cases. A function with an `if` statement is doing more than one thing.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Avoid type checking

Always prefer to specify types of variables, parameters, and return values to leverage the full power of TypeScript. Manual type checking via `instanceof` is usually a sign that polymorphism is missing.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Don't over-optimize

Modern browsers do a lot of optimization at runtime. Target optimization only where profiling shows it is needed. See [optimization killers](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers).

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Remove dead code

Dead code is as bad as duplicate code. If it's not being called, delete it. It will still be in version history.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

### Use iterators and generators

Use generators and iterables when working with collections used like a stream:

- Decouples the callee from the generator implementation
- Lazy execution — items are streamed on demand
- Built-in support for `for-of` syntax
- Allows implementing optimized iterator patterns

See [itiriri](https://www.npmjs.com/package/itiriri) for advanced manipulation with iterables, or [itiriri-async](https://www.npmjs.com/package/itiriri-async) for async iterables.

→ [`examples/ts/functions.md`](examples/ts/functions.md)

**[⬆ back to top](#table-of-contents)**

## Objects and Data Structures

### Use getters and setters

Using getters and setters to access data from objects that encapsulate behavior is better than simply looking for a property. Benefits:

- Changes to access logic require editing one place, not all accessors
- Makes adding validation simple when doing a `set`
- Encapsulates the internal representation
- Easy to add logging and error handling
- Supports lazy-loading properties

→ [`examples/ts/objects.md`](examples/ts/objects.md)

**[⬆ back to top](#table-of-contents)**

### Make objects have private/protected members

TypeScript supports `public` *(default)*, `protected`, and `private` accessors on class members. Use them.

→ [`examples/ts/objects.md`](examples/ts/objects.md)

**[⬆ back to top](#table-of-contents)**

### Prefer immutability

TypeScript's type system allows marking individual properties as `readonly`. For more advanced scenarios use the built-in `Readonly<T>` mapped type.

For arrays, use `ReadonlyArray<T>` to prevent `push()` and `fill()` while allowing `concat()` and `slice()`.

Prefer [const assertions](https://github.com/microsoft/TypeScript/wiki/What's-new-in-TypeScript#const-assertions) for literal values.

→ [`examples/ts/objects.md`](examples/ts/objects.md)

**[⬆ back to top](#table-of-contents)**

### type vs. interface

Use `type` when you might need a union or intersection. Use `interface` when you want `extends` or `implements`. For a detailed explanation see this [answer](https://stackoverflow.com/questions/37233735/typescript-interfaces-vs-types/54101543#54101543).

→ [`examples/ts/objects.md`](examples/ts/objects.md)

**[⬆ back to top](#table-of-contents)**

## Classes

### Classes should be small

Class size is measured by its responsibility. Following the *Single Responsibility Principle*, a class should be small.

→ [`examples/ts/classes.md`](examples/ts/classes.md)

**[⬆ back to top](#table-of-contents)**

### High cohesion and low coupling

Cohesion defines how related class members are to each other. Ideally, all fields within a class should be used by each method — *maximally cohesive*.

Coupling refers to how related or dependent two classes are toward each other. Low coupling means changes in one don't affect the other.

Good software design has **high cohesion** and **low coupling**.

→ [`examples/ts/classes.md`](examples/ts/classes.md)

**[⬆ back to top](#table-of-contents)**

### Prefer composition over inheritance

As stated in [Design Patterns](https://en.wikipedia.org/wiki/Design_Patterns) by the Gang of Four: *prefer composition over inheritance* where you can.

When inheritance makes sense:
1. Your inheritance represents an "is-a" relationship, not a "has-a" relationship
2. You can reuse code from the base classes
3. You want to make global changes to derived classes by changing a base class

→ [`examples/ts/classes.md`](examples/ts/classes.md)

**[⬆ back to top](#table-of-contents)**

### Use method chaining

Method chaining is useful and commonly used in many libraries. It allows code to be expressive and less verbose.

→ [`examples/ts/classes.md`](examples/ts/classes.md)

**[⬆ back to top](#table-of-contents)**

## SOLID

### Single Responsibility Principle (SRP)

"There should never be more than one reason for a class to change." Minimize the number of reasons a class needs to change. Too much functionality in one class means a modification to one part can affect other dependent modules in unexpected ways.

→ [`examples/ts/solid.md`](examples/ts/solid.md)

**[⬆ back to top](#table-of-contents)**

### Open/Closed Principle (OCP)

"Software entities should be open for extension, but closed for modification." Users should be able to add new functionality without changing existing code.

→ [`examples/ts/solid.md`](examples/ts/solid.md)

**[⬆ back to top](#table-of-contents)**

### Liskov Substitution Principle (LSP)

"If S is a subtype of T, then objects of type T may be replaced with objects of type S without altering any desirable properties of the program."

A parent class and child class must be usable interchangeably without incorrect results. The classic Square-Rectangle example illustrates where "is-a" via inheritance breaks this.

→ [`examples/ts/solid.md`](examples/ts/solid.md)

**[⬆ back to top](#table-of-contents)**

### Interface Segregation Principle (ISP)

"Clients should not be forced to depend upon interfaces that they do not use." Design abstractions so that clients using exposed methods don't get more than they need, and aren't burdened with implementing methods they don't actually need.

→ [`examples/ts/solid.md`](examples/ts/solid.md)

**[⬆ back to top](#table-of-contents)**

### Dependency Inversion Principle (DIP)

Two essential things:
1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend upon details. Details should depend on abstractions.

DIP keeps high-level modules from knowing the details of their low-level modules. This reduces coupling, making code easier to refactor. Usually achieved through an inversion of control (IoC) container. See [InversifyJs](https://www.npmjs.com/package/inversify) for a TypeScript IoC container.

→ [`examples/ts/solid.md`](examples/ts/solid.md)

**[⬆ back to top](#table-of-contents)**

## Testing

Testing is more important than shipping. Without tests, every deployment is uncertain. The goal is high confidence — 100% statement and branch coverage is how you get there. Use a good [coverage tool](https://github.com/gotwarlost/istanbul).

There's no excuse to not write tests. When you find a framework that works for your team, aim to always write tests for every new feature or module. Reach your coverage goals before launching any feature or refactoring an existing one.

### The three laws of TDD

1. You are not allowed to write any production code unless it is to make a failing unit test pass.
2. You are not allowed to write any more of a unit test than is sufficient to fail; compilation failures are failures.
3. You are not allowed to write any more production code than is sufficient to pass the one failing unit test.

**[⬆ back to top](#table-of-contents)**

### F.I.R.S.T. rules

Clean tests should follow:

- **Fast** — tests should be fast because we want to run them frequently.
- **Independent** — tests should not depend on each other. Same output whether run alone or together in any order.
- **Repeatable** — repeatable in any environment, no excuses for failure.
- **Self-Validating** — a test answers with *Passed* or *Failed*. No log file comparison required.
- **Timely** — unit tests should be written before production code. Writing tests after makes them harder to write.

**[⬆ back to top](#table-of-contents)**

### Single concept per test

Tests should also follow the *Single Responsibility Principle*. Make only one assert per unit test.

→ [`examples/ts/testing.md`](examples/ts/testing.md)

**[⬆ back to top](#table-of-contents)**

### The name of the test should reveal its intention

When a test fails, its name is the first indication of what went wrong.

→ [`examples/ts/testing.md`](examples/ts/testing.md)

**[⬆ back to top](#table-of-contents)**

## Concurrency

### Prefer promises vs callbacks

Callbacks aren't clean and cause excessive nesting (callback hell). There are utilities that transform callback-style functions into promise-returning versions — for Node.js see [`util.promisify`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_promisify_original), for general purpose see [pify](https://www.npmjs.com/package/pify).

Useful promise helpers:

| Pattern | Description |
| --- | --- |
| `Promise.resolve(value)` | Convert a value into a resolved promise |
| `Promise.reject(error)` | Convert an error into a rejected promise |
| `Promise.all(promises)` | Fulfilled with array of values, or rejects with the first rejection |
| `Promise.race(promises)` | Fulfilled/rejected with the result of the first settled promise |

`Promise.all` is especially useful for parallel tasks. `Promise.race` makes implementing timeouts easier.

→ [`examples/ts/concurrency.md`](examples/ts/concurrency.md)

**[⬆ back to top](#table-of-contents)**

### Async/Await are even cleaner than Promises

With `async`/`await` you can write code that is far cleaner and more understandable than chained promises.

→ [`examples/ts/concurrency.md`](examples/ts/concurrency.md)

**[⬆ back to top](#table-of-contents)**

## Error Handling

Thrown errors are a good thing — they mean the runtime has identified when something went wrong and is notifying you by stopping execution and providing a stack trace.

### Always use Error for throwing or rejecting

JavaScript and TypeScript allow you to `throw` any object. It is advisable to use the `throw` syntax with an `Error` type — errors caught in higher-level code with a `catch` syntax need a stack trace for [debugging](https://basarat.gitbook.io/typescript/type-system/exceptions#always-use-error). Reject promises with `Error` types for the same reason.

An alternative is to return typed result objects rather than throwing:

→ [`examples/ts/error-handling.md`](examples/ts/error-handling.md)

For detailed explanation of typed results see the [original post](https://medium.com/@dhruvrajvanshi/making-exceptions-type-safe-in-typescript-c4d200ee78e9).

**[⬆ back to top](#table-of-contents)**

### Don't ignore caught errors

Doing nothing with a caught error means you can never fix or react to it. Logging to `console.log` is barely better — it gets lost in noise. If you wrap code in `try/catch`, you expect an error may occur and must have a plan for it.

→ [`examples/ts/error-handling.md`](examples/ts/error-handling.md)

**[⬆ back to top](#table-of-contents)**

### Don't ignore rejected promises

For the same reason you shouldn't ignore caught errors from `try/catch`.

→ [`examples/ts/error-handling.md`](examples/ts/error-handling.md)

**[⬆ back to top](#table-of-contents)**

## Formatting

Formatting is subjective. The main point is *DO NOT ARGUE* over formatting — use a tool. It's a waste of time for engineers to argue over formatting. Keep consistent formatting rules.

For TypeScript use [ESLint](https://typescript-eslint.io/) for static analysis and [Prettier](https://github.com/prettier/prettier) for formatting. Refer to [TypeScript StyleGuide and Coding Conventions](https://basarat.gitbook.io/typescript/styleguide).

### Migrating from TSLint to ESLint

See [tslint-to-eslint-config](https://github.com/typescript-eslint/tslint-to-eslint-config).

### Use consistent capitalization

Capitalization tells you a lot about variables and functions. Whatever your team chooses, be consistent.

Prefer:
- `PascalCase` for class, interface, type, and namespace names
- `camelCase` for variables, functions, and class members
- Capitalized `SNAKE_CASE` for constants

→ [`examples/ts/formatting.md`](examples/ts/formatting.md)

**[⬆ back to top](#table-of-contents)**

### Function callers and callees should be close

If a function calls another, keep those functions vertically close in the source file. Keep the caller right above the callee. We read code top-to-bottom.

→ [`examples/ts/formatting.md`](examples/ts/formatting.md)

**[⬆ back to top](#table-of-contents)**

### Organize imports

Clean import statements make dependencies immediately visible. Follow these rules:

- Import statements should be alphabetized and grouped
- Unused imports should be removed
- Named imports must be alphabetized: `import {A, B, C} from 'foo'`
- Prefer `import type` when importing only types — these are erased at runtime and avoid dependency cycles
- Groups separated by blank lines in this order:
  1. Polyfills (`import 'reflect-metadata'`)
  2. Node built-in modules (`import fs from 'fs'`)
  3. External modules (`import { query } from 'itiriri'`)
  4. Internal modules (`import { UserService } from 'src/services/user-service'`)
  5. Parent directory modules (`import foo from '../foo'`)
  6. Same or sibling directory modules (`import bar from './bar'`)

→ [`examples/ts/formatting.md`](examples/ts/formatting.md)

**[⬆ back to top](#table-of-contents)**

### Use TypeScript aliases

Define `paths` and `baseUrl` in `tsconfig.json` `compilerOptions` to avoid long relative paths.

→ [`examples/ts/formatting.md`](examples/ts/formatting.md)

**[⬆ back to top](#table-of-contents)**

## Comments

In machine-coded repos, **docstring comments are mandatory** on all exported functions, classes, types, and modules. Comments serve as documentation and declaration — not apology or explanation of confusing code.

There are two valid reasons to write a comment:
1. **Declaration** — what this thing *is* (docstring on a type, class, or module)
2. **Documentation** — what this thing *does*, its contract, parameters, and return value

If you feel the urge to write a comment explaining *why* the code is hard to follow, that is a signal to rewrite the code, not annotate it.

> Don't comment bad code—rewrite it.
> — *Brian W. Kernighan and P. J. Plaugher*

### Docstrings are mandatory on public API

Every exported function, class, type, and module must have a JSDoc/TSDoc docstring describing what it is and what it does. This is the contract between the code and its callers — especially important when callers are language models or other automated tools.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

### Comments declare, they do not apologize

A comment that explains what a variable name already says is noise. A comment that apologizes for confusing logic is a demand to rewrite the logic.

If a block of logic requires a paragraph of explanation, extract it into a named function whose name *is* the explanation.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

### Don't leave commented out code in your codebase

Version control exists for a reason. Leave old code in your history.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

### Don't have journal comments

Use `git log`. There's no need for dead code, commented code, or journal comments.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

### Avoid positional markers

Let function and variable names plus indentation give the visual structure. Use IDE code folding instead.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

### TODO comments

Use `// TODO` for known gaps. Most IDEs surface these. A TODO is not a license for bad code — it's a tracked promise.

→ [`examples/ts/comments.md`](examples/ts/comments.md)

**[⬆ back to top](#table-of-contents)**

## Complexity

Complexity is the primary driver of defects. Measure it, enforce limits on it, and treat violations as bugs.

### Cyclomatic complexity

Cyclomatic complexity counts the number of independent paths through a function. Each `if`, `else`, `for`, `while`, `case`, `&&`, `||`, `??`, `?.` adds one. High cyclomatic complexity means high test burden and high defect rate.

| Complexity | Assessment |
|---|---|
| 1–5 | Simple, easy to test |
| 6–10 | Moderate — review for extraction opportunities |
| 11–15 | High — refactor before merging |
| 16+ | Unacceptable — will not merge |

Enforce with ESLint [`complexity`](https://eslint.org/docs/rules/complexity) rule, threshold 10.

→ [`examples/ts/complexity.md`](examples/ts/complexity.md)

**[⬆ back to top](#table-of-contents)**

### Cognitive complexity

Cognitive complexity measures how hard code is to *read*, weighting nested structures more heavily than cyclomatic complexity does. A deeply nested loop inside a conditional inside a try-catch is worse than three sequential ifs at the same level.

- Keep cognitive complexity below 15 per function
- Nested depth beyond 3 levels is a code smell — extract
- Use [`@typescript-eslint/cognitive-complexity`](https://typescript-eslint.io/rules/cognitive-complexity/) with threshold 15

**[⬆ back to top](#table-of-contents)**

### File and module size limits

Long files are a proxy for too many responsibilities. Enforce with ESLint [`max-lines`](https://eslint.org/docs/rules/max-lines).

| Limit | Guideline |
|---|---|
| 200 lines | Target for most files |
| 300 lines | Acceptable with justification |
| 400+ lines | Refactor required |

Generated files and data files (fixtures, migrations, schemas) are exempt.

**[⬆ back to top](#table-of-contents)**

### Function length

Functions longer than 30 lines are candidates for extraction. Functions longer than 50 lines are a defect.

A long function is almost always doing more than one thing. Name the parts and extract them.

**[⬆ back to top](#table-of-contents)**

### Code smells

The following patterns indicate structural problems regardless of whether they pass tests:

**Shotgun surgery** — a single logical change requires edits in many unrelated files. Symptom of missing abstraction.

**Feature envy** — a function that spends most of its time accessing data from another object. Move it closer to the data it needs.

**Data clumps** — groups of variables that always appear together (`firstName`, `lastName`, `email`). Extract into a type.

**Primitive obsession** — using raw strings and numbers for domain concepts (`userId: string`, `price: number`). Use branded types or value objects.

**Long parameter lists** — more than 3–4 parameters. Group into an options object or extract a builder.

**Dead code** — unreachable branches, unused exports, functions never called. Delete it. Version control preserves history.

**Parallel inheritance hierarchies** — every time you add a subclass of X, you must also add a subclass of Y. Merge the hierarchies or use composition.

**[⬆ back to top](#table-of-contents)**

## File Naming

Use Unix conventions: lowercase kebab-case for all file and directory names. Never use PascalCase, camelCase, or underscores in file names.

### Kebab-case everywhere

This applies to all file types: `.ts`, `.tsx`, `.json`, `.md`, `.css`, `.test.ts`, etc.

→ [`examples/ts/file-naming.md`](examples/ts/file-naming.md)

**[⬆ back to top](#table-of-contents)**

### Name files after what they export

A file's name should match its primary export. One primary export per file. Avoid junk-drawer names like `utils.ts`, `helpers.ts`, `types.ts`.

→ [`examples/ts/file-naming.md`](examples/ts/file-naming.md)

**[⬆ back to top](#table-of-contents)**

### Test file naming

Test files live alongside source files and use the `.test.ts` suffix (or `.spec.ts` if the project uses that convention — pick one and stick to it).

→ [`examples/ts/file-naming.md`](examples/ts/file-naming.md)

**[⬆ back to top](#table-of-contents)**

### Directory naming

Directories follow the same kebab-case rule. Group by feature or domain, not by technical role.

→ [`examples/ts/file-naming.md`](examples/ts/file-naming.md)

**[⬆ back to top](#table-of-contents)**

## Linting

Linting is not a preference — it is codified workflow. A lint rule checked in to the repo enforces a standard on every contributor and every machine without discussion, review comments, or remembered convention. The alternative is hand-tooling the same decisions repeatedly and inconsistently across every PR.

The goal is zero configuration decisions at review time. If a rule matters, it is in the config. If it is in the config, it is enforced automatically. Code review is for logic and design, not style.

### ESLint for TypeScript

Use [`@typescript-eslint`](https://typescript-eslint.io/) as the foundation. It understands TypeScript's type system and provides rules that go beyond what vanilla ESLint can check.

Use `recommendedTypeChecked` not `recommended` alone — it enables type-aware rules that catch real bugs.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

### Prettier for formatting

Formatting is not linting. Linting catches bugs and enforces structure. Prettier enforces visual consistency. Do not use ESLint rules to control spacing, indentation, or line length — use Prettier.

Run `eslint-config-prettier` to disable any ESLint formatting rules that would conflict with Prettier.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

### Lint in the editor, not just CI

Waiting for CI to surface a lint error is a slow feedback loop. Configure the ESLint language server in your editor so violations are visible while writing code, not after a push.

For VS Code, install the ESLint extension and commit `.vscode/settings.json` so the whole team gets consistent editor behavior without configuring it manually.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

### Lint as a pre-commit gate

Lint must run before code enters the repository. Use [`lint-staged`](https://github.com/lint-staged/lint-staged) with [`husky`](https://typicode.github.io/husky/) to run lint only on staged files — fast enough to not break flow.

If lint fails, the commit is blocked. This is correct. Fix the lint error, then commit.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

### Lint in CI

Pre-commit hooks can be skipped (`--no-verify`). CI cannot. Add a lint step that runs on every pull request and blocks merge on failure.

`lint` and `typecheck` are separate scripts. Type errors and lint errors have different causes and should be reported independently.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

### Suppression policy

Lint suppressions (`// eslint-disable`) are technical debt. They are sometimes necessary — they are never free.

Rules:
- Every suppression must have an inline comment explaining why
- `eslint-disable` (file-level) is banned except in generated files
- Suppressions are visible in code review. Unexplained suppressions are rejected

Better still: fix the underlying type rather than suppress.

→ [`examples/ts/linting.md`](examples/ts/linting.md)

**[⬆ back to top](#table-of-contents)**

## Unit and Functional Testing

The test suite is the machine-readable specification of what the system does. Tests that pass but mislead are worse than no tests.

The principles here draw from functional programming (SICP, Haskell tradition), Unix design philosophy, and the structural parts of Clean Code — not the enterprise Java ceremony that wraps two assertions in five files of scaffolding.

### Pure functions are trivially testable — design for it

SICP's substitution model is the key insight: a pure function applied to a given input always produces the same output. No setup, no teardown, no mocks. The implication is architectural: **write pure functions by default, push side effects to the boundary.** The pattern is *functional core, imperative shell*.

```
┌─────────────────────────────────────────┐
│  Imperative shell                        │
│  (I/O, DB, network, time, randomness)   │
│                                          │
│   ┌───────────────────────────────┐      │
│   │  Functional core              │      │
│   │  (pure transforms, logic,     │      │
│   │   decisions, validation)      │      │
│   └───────────────────────────────┘      │
└─────────────────────────────────────────┘
```

The functional core needs no mocks. The imperative shell needs integration tests, not unit tests. If you find yourself mocking four collaborators to test one function, the function belongs in the shell and its logic should be extracted into the core.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### Test behavior at the boundary, not implementation inside it

Unix philosophy: programs are black boxes connected by contracts. A test that knows about internal state or private methods is testing the implementation, not the behavior. When you refactor, those tests break — not because behavior changed, but because the wiring changed. That's noise, not signal.

Test the public contract: given these inputs, produce these outputs or these observable effects.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### Mocks are a design smell — use them at the boundary only

A mock replaces a real thing with a fake one. Every mock is a maintenance liability — you are responsible for keeping the fake's behavior in sync with the real thing forever.

The appropriate place for mocks is at system boundaries: HTTP clients, email services, payment gateways, clocks, random number generators. Everything else should be real.

If your test requires mocking three internal modules, that is three modules whose coupling you have not paid down. Reduce the coupling instead.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### Tests are documentation

The test suite is the most reliable documentation in the codebase because it is executed — it cannot drift from the code the way comments and READMEs do.

Write test names as declarative statements of behavior, not descriptions of test mechanics. A failing test name should tell a reader exactly what broke without looking at the test body.

The `describe` block names the unit under test. Each `it` is a sentence: *[unit] [behavior under condition]*.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### One concept per test

Each test verifies one observable fact. Multiple assertions are fine if they all serve the same behavioral claim. Unrelated assertions in one test produce ambiguous failures.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### Integration tests over mock-heavy unit tests

When the alternative is mocking the database, prefer an integration test against a real database. An in-process SQLite or a Docker container started in `beforeAll` is faster than you think and vastly more trustworthy than a mock that can silently diverge from the real driver.

The test pyramid is a heuristic, not a law. A well-designed functional core means your unit tests are cheap and plentiful. Your integration tests cover the shell. End-to-end tests cover critical paths only.

```
         ▲  E2E (few, slow, critical paths)
        ▲▲▲
       ▲▲▲▲▲  Integration (shell: DB, APIs, queues)
      ▲▲▲▲▲▲▲
    ▲▲▲▲▲▲▲▲▲  Unit (functional core: pure functions, transforms)
```

A suite with 200 mock-heavy unit tests and no integration tests is a confidence trap. It passes when nothing works.

**[⬆ back to top](#table-of-contents)**

### Arrange, Act, Assert — and nothing else

Structure every test as three phases with a blank line between them. No logic, no loops, no conditionals in tests. If a test needs branching, it is two tests.

Setup shared across tests belongs in `beforeEach`. But `beforeEach` should only set up state that every test in the block actually needs.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### Property-based testing for pure functions

Unit tests verify specific examples. Property-based tests verify invariants across generated inputs. Use [`fast-check`](https://fast-check.dev/) for property-based testing in TypeScript/Bun.

Properties worth testing: idempotence, round-trip (encode/decode, serialize/deserialize), commutativity, associativity, identity elements, monotonicity.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

### TDD: test-driven development

TDD is not a testing technique. It is a design technique that produces tests as a byproduct.

The loop is three steps, tight:

```
1. Red   — write the smallest test that could possibly fail
2. Green — write the minimum code to make it pass
3. Refactor — clean up, keeping all tests green
```

**Why it works:**

**Forces minimum viable implementation.** Write only the code needed to pass the current test. Nothing more. Over a full feature, this produces lean implementations with no speculative code.

**Tests become the specification.** You write the test in terms of behavior you want before you know how to implement it. This produces better APIs.

**Failures are immediately localized.** If the cycle is five minutes and a test breaks, the cause is in the last five minutes of code.

**Design pressure is continuous.** Hard-to-test code is a design problem made visible. When writing a test feels awkward, the code is telling you its structure is wrong.

**The suite self-documents.** A TDD test suite is a full behavioral specification, written in the order the behavior was designed.

**The red step is not optional.** A test written after implementation might never have been red. A test that was never red might not be testing what you think. Always see it fail first, for the right reason.

→ [`examples/ts/unit-testing.md`](examples/ts/unit-testing.md)

**[⬆ back to top](#table-of-contents)**

## Immutability and Idempotence

Mutable state is the root cause of the largest class of bugs: values different from what you expected, at a time you didn't expect, because something somewhere changed them. Immutability eliminates this class entirely by making change explicit and traceable.

Idempotence is the related property at the operation level: applying the same operation once or a thousand times produces the same result. Systems built from idempotent operations compose cleanly, retry safely, and fail gracefully.

### Treat mutation as an exceptional act

Mutation is not forbidden — it is controlled. The default is immutable. Mutation requires justification.

Use `const` for every binding. Use `readonly` on every property that should not change after construction. Use `Readonly<T>` and `ReadonlyArray<T>` to enforce immutability at the type level.

→ [`examples/ts/immutability.md`](examples/ts/immutability.md)

**[⬆ back to top](#table-of-contents)**

### Prefer data transformations over stateful mutations

A pipeline of transformations — each taking a value and returning a new value — is easier to reason about than a sequence of mutations to shared state. Each step is independently testable. Failures are localized.

→ [`examples/ts/immutability.md`](examples/ts/immutability.md)

**[⬆ back to top](#table-of-contents)**

### Derived state is not stored state

If a value can be computed from other values, compute it. Do not store it alongside the source data and attempt to keep them in sync. Sync is mutation, and mutation drifts.

Cache computed values at the call site if performance demands it. Never cache them in the data model.

→ [`examples/ts/immutability.md`](examples/ts/immutability.md)

**[⬆ back to top](#table-of-contents)**

### Idempotence: operations that can be applied repeatedly without harm

An idempotent operation produces the same result when called once or many times. In any distributed or async system, operations are retried. Networks drop responses. Processes crash mid-flight. If your operations are not idempotent, retries corrupt state.

The test for idempotence: `f(f(x)) === f(x)`.

Design writes and mutations to be idempotent wherever possible: upserts over inserts, `SET` over `INCREMENT`, conditional updates that check current state.

→ [`examples/ts/immutability.md`](examples/ts/immutability.md)

**[⬆ back to top](#table-of-contents)**

### HTTP and API design

HTTP methods carry idempotence semantics. Honor them.

| Method | Idempotent | Safe | Meaning |
|---|---|---|---|
| `GET` | yes | yes | Read — no side effects |
| `PUT` | yes | no | Replace the resource entirely |
| `DELETE` | yes | no | Remove — repeated deletes return 404, not error |
| `PATCH` | no | no | Partial update — design for idempotence explicitly |
| `POST` | no | no | Create — use idempotency keys for safe retries |

`POST` endpoints that create resources should accept a client-supplied idempotency key so callers can retry safely without double-creation.

**[⬆ back to top](#table-of-contents)**

## Runtime Decoration and Metaprogramming

Metaprogramming is code that writes or modifies code at runtime: decorators, `Proxy`, `Reflect`, prototype mutation, `Object.defineProperty`, dynamic class construction, monkey-patching. These tools feel powerful. They are usually a mistake.

The core problem: metaprogramming makes the program's behavior unknowable from reading the source. A decorator on a class method might intercept every call, change the return value, swallow errors, or re-order execution — and nothing at the call site indicates this. The source lies.

### Decorators hide behavior

TypeScript decorators are syntactic sugar for wrapping or replacing a function or class at definition time. A stack of decorators makes something invisible look like nothing — behavior that is real but absent from the call site.

→ [`examples/ts/metaprogramming.md`](examples/ts/metaprogramming.md)

**[⬆ back to top](#table-of-contents)**

### Prototype mutation and monkey-patching

Modifying `Object.prototype`, `Array.prototype`, or any built-in prototype is a global side effect. It changes the behavior of every object of that type in the entire runtime — including objects created by libraries that have no idea you did this. The widest possible blast radius for a code change.

→ [`examples/ts/metaprogramming.md`](examples/ts/metaprogramming.md)

**[⬆ back to top](#table-of-contents)**

### `Proxy` and `Reflect`

`Proxy` allows intercepting and redefining fundamental object operations. It is invisible at the call site. An object that is a `Proxy` looks identical to a plain object.

The legitimate uses are narrow: ORMs that generate SQL lazily, reactive frameworks that track property access for re-rendering. These are library concerns, not application code concerns.

In application code, if you find yourself reaching for `Proxy`, you are solving the wrong problem. Extract the logic into a function and call it explicitly.

→ [`examples/ts/metaprogramming.md`](examples/ts/metaprogramming.md)

**[⬆ back to top](#table-of-contents)**

### When metaprogramming is acceptable

Metaprogramming belongs in infrastructure, not application logic. Acceptable uses:

- **ORMs and query builders** — lazy query construction via `Proxy` is a well-understood pattern at the framework boundary
- **Validation decorators** on DTOs in frameworks that require them (e.g., `class-validator`) — keep at the data-boundary layer, not in domain logic
- **DI container configuration** — if the framework requires it; do not build your own
- **Test spies and stubs** — scoped to test setup, torn down in `afterEach`

The rule: metaprogramming in infrastructure code you don't read or modify regularly is a different risk than metaprogramming scattered through domain logic. The former is bounded; the latter has no ceiling.

If you are writing application logic and feel the need for a decorator or proxy, stop and ask: what would this look like as a plain function? The answer is almost always simpler, more readable, and more testable.

**[⬆ back to top](#table-of-contents)**

## DSLs and Domain Language

A domain-specific language is a vocabulary — types, functions, constants — that maps directly to the concepts of the problem being solved. Good domain language makes code read like a description of the domain.

A performative DSL is a layer of abstraction built to look clever, to demonstrate that a builder API is possible, or to enforce a syntax style. It makes code read like a puzzle.

The difference is whether the language serves the domain or serves the author's ego.

### Domain language: name the things that exist in the domain

Good domain language is function names, type names, and constant names that match the vocabulary a domain expert would use without translation.

→ [`examples/ts/dsls.md`](examples/ts/dsls.md)

**[⬆ back to top](#table-of-contents)**

### Performative DSLs: builder chains as ceremony

A fluent builder API that exists to enforce a particular call order — when function arguments would work fine — is performance. Builder chains earn their existence when construction is genuinely incremental and context-dependent. If your chain is always written top-to-bottom and called `.build()` immediately, collapse it to a function.

→ [`examples/ts/dsls.md`](examples/ts/dsls.md)

**[⬆ back to top](#table-of-contents)**

### Internal DSLs that invent syntax

An internal DSL that re-encodes language constructs in a bespoke API — replacing `if` with `.when()`, loops with `.each()`, error handling with `.orElse()` — forces every reader to learn a private language. The host language already has `if`, `for`, and `try`. Use them.

→ [`examples/ts/dsls.md`](examples/ts/dsls.md)

**[⬆ back to top](#table-of-contents)**

### The test: would a domain expert recognize it?

The threshold for domain language is whether someone fluent in the domain — but not necessarily in TypeScript — could read the code and agree it describes the domain correctly.

Ask: does this name, type, or API exist because the domain requires it, or because I wanted to build it?

If the answer is the latter, it is not domain language. It is a personal project nested inside the product. Delete it and use the host language.

**[⬆ back to top](#table-of-contents)**

## Folder Structure and Junk Drawers

A folder is not just a container. It is a declaration. The name of a folder tells every reader — and every tool — something about the code inside: what it does, what domain it belongs to, what kind of problem it solves. A folder that fails to convey this is a junk drawer.

Junk drawers compound. Once `utils/` exists, everything ambiguous ends up there. Once `components/` exists, every UI file ends up there regardless of what it renders or why.

### Technical-role folders are junk drawers

The canonical junk drawers are organized by what code *is* rather than what it *does*:

```
src/
  components/    ← what it is: a React component
  hooks/         ← what it is: a React hook
  utils/         ← what it is: useful somehow
  helpers/       ← what it is: helpful somehow
  services/      ← what it is: a service (?)
  types/         ← what it is: a TypeScript type
  constants/     ← what it is: a constant
```

None of these names tell you anything about the domain. The folder answers the wrong question. "What is it?" is answered by the file extension and the type system. The folder should answer: "What is it *about*?"

**[⬆ back to top](#table-of-contents)**

### Organize by domain, not by technical role

Every file belongs to a domain concept. Group files by the concept they serve. The folder structure becomes a map of the system's concerns.

→ [`examples/ts/folder-structure.md`](examples/ts/folder-structure.md)

**[⬆ back to top](#table-of-contents)**

### Folders should reduce search radius, not increase it

The purpose of a folder hierarchy is discoverability. A useful heuristic: can a developer who has never seen this codebase find the billing logic in under 30 seconds? If finding it requires opening `components/`, scanning 40 files, and checking `hooks/` as well, the structure is wrong.

Shallow and descriptive beats deep and precise. A three-level hierarchy that names domains clearly is better than a six-level hierarchy with perfect technical categorization.

**[⬆ back to top](#table-of-contents)**

### `shared/` is a controlled junk drawer

Genuinely cross-domain code exists and belongs in `shared/` (or `common/` or `lib/`).

`shared/` is acceptable when:
- The code is truly used by three or more domains
- It has no domain affiliation of its own
- It is stable and changes infrequently

`shared/` becomes a junk drawer when it grows faster than the domain folders, or when single-use code ends up there because the domain folder felt too specific. Audit `shared/` regularly.

**[⬆ back to top](#table-of-contents)**

### Folder depth signals complexity — earn it

The depth of a path should be proportional to the specificity of the thing it contains. When in doubt, start flat within a domain folder and add subfolders only when the flat list becomes hard to navigate. Do not create the hierarchy speculatively.

→ [`examples/ts/folder-structure.md`](examples/ts/folder-structure.md)

**[⬆ back to top](#table-of-contents)**

### The folder name is part of the code's name

A file's full identity includes its path. `billing/payment-form.tsx` is named `billing/payment-form` — the folder contributes context the file name alone cannot carry.

When naming a file, read the full path aloud. If it tells you what the code is about, the name is good. If it tells you only what category of artifact it is, rename it or move it.

**[⬆ back to top](#table-of-contents)**

## Runtime: Bun over Node

Use [Bun](https://bun.sh) as the default JavaScript runtime, package manager, bundler, and test runner. Node.js is the fallback only when a hard dependency is incompatible with Bun.

### Why Bun

Bun is faster at every layer of the development loop:

| Operation | Node + npm | Bun |
|---|---|---|
| `install` | slow (npm), moderate (pnpm) | 10–25× faster than npm |
| Cold start | ~50–200ms | ~5–10ms |
| TypeScript execution | requires `ts-node` or compile step | native, zero config |
| Test runner | requires Jest/Vitest setup | built-in, Jest-compatible API |
| Bundler | requires esbuild/rollup/webpack | built-in |

Faster feedback loops compound over time. A test suite that runs in 200ms gets run constantly. One that takes 8 seconds gets run before commits only.

Beyond speed, Bun removes entire categories of tooling decisions: no separate `ts-node`, no separate test runner, no separate bundler config for most projects.

**[⬆ back to top](#table-of-contents)**

### Package management

Replace `npm` and `yarn` with `bun` for all package operations. Commit `bun.lockb` to version control. Do not commit `package-lock.json` or `yarn.lock` alongside `bun.lockb`.

→ [`examples/ts/bun-runtime.md`](examples/ts/bun-runtime.md)

**[⬆ back to top](#table-of-contents)**

### Running TypeScript directly

Bun executes `.ts` files natively. No build step, no `ts-node`, no `tsx` shim.

→ [`examples/ts/bun-runtime.md`](examples/ts/bun-runtime.md)

**[⬆ back to top](#table-of-contents)**

### Testing

Use Bun's built-in test runner. The API is Jest-compatible — `describe`, `it`, `expect`, `beforeEach`, `afterEach`, `mock` all work as expected. No configuration file required for basic use. For custom setup (coverage thresholds, test patterns), use `bunfig.toml`.

→ [`examples/ts/bun-runtime.md`](examples/ts/bun-runtime.md)

**[⬆ back to top](#table-of-contents)**

### When to fall back to Node

Use Node only when a required dependency has native bindings or build scripts incompatible with Bun. Document the reason in `package.json` or a `RUNTIME.md` note. Do not fall back to Node out of habit.

Known categories that may require Node:
- Some database drivers with native C++ addons
- Electron-based tooling
- Legacy build pipelines not under your control

For everything else, Bun is the default.

**[⬆ back to top](#table-of-contents)**
