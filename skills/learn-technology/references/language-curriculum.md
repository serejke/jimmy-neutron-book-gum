# Language Curriculum

What a learning repo for a programming language covers. `language-track.md` says how to build the repo; this file says what goes in it.

The curriculum has 14 parts. Every part lists the items it must demonstrate. Each item ends up in the SPEC coverage matrix as either a file that demonstrates it or `N/A: <reason>`. "N/A" is a finding, not a skip: when a language lacks a feature (Go has no sum types, Rust has no exceptions), the chapter shows the idiom the language uses instead and says why the designers chose it.

Research decides the content of each part. The checklists below are the floor: add every feature that research shows is distinctive or heavily used in this language.

---

## Part 00 — Toolchain

The reader can build, run, test, format and explore code before reading a single construct.

- [ ] Compiler / interpreter and its version manager (opam switches, rustup, ghcup, pyenv, asdf)
- [ ] Build system and project file, annotated line by line (dune, cargo, cabal/stack, go.mod, sbt, mix)
- [ ] Package manager, lockfile, how dependencies are pinned
- [ ] REPL, with a scripted session the reader can replay (`make repl`)
- [ ] Formatter, linter, LSP, doc generator: name them, wire `make fmt` / `make lint`
- [ ] Compilation targets (native, bytecode, JIT, JS, Wasm) and which one the repo uses
- [ ] Project layout conventions: where libraries, executables and tests live

## Part 01 — Basics

- [ ] Bindings, immutability by default or not, shadowing, scope
- [ ] Expressions vs statements; what everything evaluates to
- [ ] Evaluation strategy: strict or lazy, evaluation order of arguments (show it with side effects)
- [ ] Primitive types and their exact semantics: integer width and overflow, float formatting and equality, chars, booleans
- [ ] Strings: encoding, mutability, Unicode handling, formatting/interpolation
- [ ] Operators: precedence, custom operators, operator overloading or its absence
- [ ] Control flow: conditionals, loops (or their absence), early return
- [ ] Comments and doc comments in the format the doc tool reads

## Part 02 — Functions

- [ ] First-class functions, anonymous functions, closures and what they capture (by value, by reference, move)
- [ ] Currying and partial application, or how the language fakes it
- [ ] Argument styles: positional, labeled/named, optional/default, variadic
- [ ] Recursion and tail calls: prove tail-call elimination (or its absence) with a recursion depth that would overflow without it
- [ ] Mutual recursion
- [ ] Higher-order functions over collections: map, filter, fold; laziness of the iterator/sequence type
- [ ] Composition and pipelines (`|>`, `.`, method chaining)
- [ ] Purity: how the language marks or isolates side effects

## Part 03 — Data Modeling

- [ ] Tuples, records/structs, field access and functional update
- [ ] Sum types (variants, enums, sealed hierarchies, tagged unions)
- [ ] Pattern matching: nested patterns, guards, or-patterns, as-bindings, destructuring in `let`
- [ ] Exhaustiveness checking: show the compiler warning for a missed case (links to `errors/`)
- [ ] Absence of a value: option/maybe, null, nil, and how the language prevents or permits null errors
- [ ] Collections: list, array/vector, map, set, queue; persistent vs mutable; complexity of the common operations
- [ ] Mutability: references, mutable fields, interior mutability, copy vs share semantics
- [ ] Equality and ordering: structural vs physical/reference equality, comparison, hashing, and the traps of each
- [ ] Recursive data types (trees, ASTs)
- [ ] Make illegal states unrepresentable: model one domain object badly with flags, then correctly with types

## Part 04 — Type System

- [ ] Type inference: what it infers, where annotations are required, how to read an inferred signature
- [ ] Parametric polymorphism / generics, including bounded generics
- [ ] Ad-hoc polymorphism: the language's mechanism (typeclasses, traits, interfaces, modules, implicits/givens, overloading)
- [ ] Subtyping and variance, or its deliberate absence; structural vs nominal typing
- [ ] Type abstraction: opaque/abstract types, newtypes, smart constructors
- [ ] Phantom types and type-state encoding
- [ ] Advanced features as the language has them: GADTs, higher-kinded types, type families, existential types, rank-N polymorphism, row polymorphism / polymorphic variants, dependent or const generics, refinement types, lifetimes
- [ ] Inference limits: value restriction, weak/monomorphic type variables, ambiguity errors, orphan rules
- [ ] Type-level programming: one small, useful example (length-indexed vector, typed state machine, typed printf)

Every type-system feature gets a matching entry in `errors/` that shows what the compiler rejects and why.

## Part 05 — Modules and Abstraction

- [ ] Module/namespace system, visibility, imports/opens
- [ ] Interfaces / signatures and hiding implementation behind them
- [ ] Parameterized modules: functors, generic packages, or trait-generic code
- [ ] First-class modules, trait objects, or interface values; static vs dynamic dispatch
- [ ] OOP if the language has it: classes, objects, inheritance vs composition, and how idiomatic code uses it (or avoids it)
- [ ] Dependency injection idiom of the language (functors, traits, records of functions, interfaces)
- [ ] Packaging a library: public API surface, versioning conventions

## Part 06 — Errors and Resources

- [ ] Exceptions or panics: how to raise, catch, their cost, and when idiomatic code uses them
- [ ] Result/Either types and the propagation syntax (`?`, `let*`, `do`, `try`)
- [ ] Error type design: error enums, open/polymorphic error unions, string errors with context; the community's preferred library
- [ ] Converting between error styles at boundaries
- [ ] Resource safety: RAII, `defer`, `finally`, `with`, bracket, `Fun.protect`; show a leak and its fix
- [ ] Stack traces/backtraces: how to turn them on and read them

## Part 07 — Functors, Applicatives, Monads, Effects

This part teaches the abstraction from the problem up, never from the definition down. Build it in this order, one file per step:

1. **The problem.** Write a small task (parse a config, look up a user, compute a price) with three failure points using nested matches. Show the "pyramid".
2. **map and bind by hand** for option and result. Rewrite the task with them.
3. **The language's sugar** for bind (do-notation, for-comprehensions, binding operators, `?`, computation expressions, `async`/`await`). Rewrite the task again. Same semantics, third time.
4. **Monads from scratch.** Implement and use, each on a real mini-problem:
   - List/sequence (nondeterminism: generate all solutions of a small puzzle)
   - State (a counter-based ID generator or a stack machine)
   - Reader (configuration threaded through calls)
   - Writer (accumulated log)
   - Parser (a parser-combinator library from scratch, then the community library for comparison)
5. **Laws.** Property tests for left identity, right identity and associativity on every monad built in step 4. Then break one law on purpose and show the test catch it.
6. **Applicative vs monad.** Form validation that collects *all* errors (applicative) vs stops at the first one (monad). Explain why the applicative cannot short-circuit and the monad must.
7. **Composing effects.** Show how the language combines several effects: monad transformers, effect systems, free monads, algebraic effect handlers, or plain imperative code with exceptions. Implement the same program (state + errors + logging) with each approach the ecosystem uses.
8. **Async is a monad.** Show that promise/future/deferred `bind` is the same shape. This is the bridge to Part 09.
9. **Where the language says no.** If the language has no higher-kinded types, show why a generic `Monad` interface is impossible or awkward and what the community does instead (one module per monad, a `Monad.Make` functor, an HKT encoding). If the language rejects monads culturally (Go), show the explicit-error idiom and name its trade-off.

How languages write bind, for the "coming from" notes:

| Language | Bind syntax | Generic `Monad` abstraction |
|---|---|---|
| Haskell | `do` notation, `>>=` | Typeclass, HKT native |
| Scala | `for` comprehension | cats / ZIO, HKT native |
| F# | Computation expressions | Per builder, no HKT |
| OCaml | `let*` / `let+` binding operators, `let%bind` (ppx_let) | Per module, `Monad.Make` functors, no HKT |
| Rust | `?`, `and_then`, `async`/`await` | None, no HKT |
| TypeScript | `async`/`await`, `.then` | fp-ts / Effect HKT encodings |
| Kotlin | `suspend`, Arrow `either { }` | Arrow, no HKT |
| Go | `if err != nil` | None, by design |

## Part 08 — Memory and Runtime Model

- [ ] Value representation: boxed vs unboxed, tagged integers, object headers; show the cost with a measurement
- [ ] Allocation: stack vs heap, escape analysis, minor/major heaps or arenas
- [ ] Memory management: GC algorithm, ownership/borrowing, ARC, manual; print GC/allocation statistics from inside a program
- [ ] Finalizers, weak references, and why to avoid them
- [ ] Compilation model: ahead-of-time, bytecode, JIT, cross-compilation; binary size and startup time
- [ ] FFI to C: call one libc function, pass a buffer, explain who owns the memory

## Part 09 — Concurrency, Parallelism and Runtimes

The centerpiece for most languages. Research must list **every concurrency runtime in active use** in the ecosystem, plus the ones it replaced, with their maintenance status. Teach each one with the same workload so the reader compares runtimes, not examples.

### Runtime taxonomy

Place each runtime in this table in `docs/runtimes.md`:

| Model | Who schedules | Preemption | Uses all cores | Examples |
|---|---|---|---|---|
| OS threads | Kernel | Preemptive | Yes (unless a global lock) | pthreads, Java threads, `std::thread`, OCaml `Thread` |
| Green threads (M:N) | Language runtime | Preemptive or at safe points | Yes | goroutines, BEAM processes, GHC threads, Java virtual threads |
| Promises on an event loop | Library | Cooperative, at bind | Usually one core | Node.js, Python asyncio, OCaml Lwt, Jane Street Async |
| Poll-based futures + executor | Library | Cooperative, at `.await` | Yes (multi-threaded executor) | Rust tokio, smol |
| Effect-handler direct style | Library on runtime effects | Cooperative, at effect | Yes with domains/pools | OCaml Eio, Miou; Kotlin coroutines, Java Loom are close cousins |
| Actors | Runtime or library | Varies | Yes | BEAM, Akka/Pekko, Ractor |
| Data parallelism | Work-stealing pool | n/a | Yes | Rayon, Domainslib, parallel streams |
| STM | Runtime | n/a | Yes | GHC STM, Clojure refs, OCaml Kcas |

### The canonical workloads

Implement both workloads once per runtime, in `runtimes/<runtime>/`:

**Job board (I/O-bound concurrency).** 1000 jobs. Job `i` simulates I/O by sleeping `(i * 7919) mod 50 + 1` ms and returns `i * i`. Each implementation must:
1. Keep at most 50 jobs in flight (semaphore, pool, or bounded channel).
2. Apply a per-job timeout of 40 ms; count timed-out jobs; they are not fatal.
3. When `FAIL=1`, job 666 raises an error: cancel every pending and running job, report how many were cancelled, and exit with no leaked tasks.
4. Print `completed`, `timed_out`, `cancelled`, and `time:` (wall time) lines.

**Prime sum (CPU-bound parallelism).** Sum the primes below 5,000,000, split over `P` workers (`P` from an env var). Print the sum and `time:` for `P=1` and `P=<cores>`. The output shows whether the runtime gives a parallel speedup or only concurrency.

`make runtimes` runs every implementation and prints one comparison table: runtime, model, job-board wall time, prime-sum speedup, lines of code, cancellation behavior.

### Per-runtime pitfall demos

For each runtime, one file per trap that applies:
- [ ] A blocking call inside a cooperative scheduler freezes everything (e.g., `Unix.sleepf` inside Lwt)
- [ ] An exception in a background task: where it goes, and how to see it
- [ ] A task started and never awaited: leak or silent loss
- [ ] Shared mutable state under real parallelism: data race or torn update, then the fix (mutex, atomic, channel, ownership)
- [ ] Deadlock with two locks, then lock ordering
- [ ] Cancellation that never fires because the task never yields

### Primitives and models

- [ ] Synchronization primitives: mutex, condition variable, semaphore, atomics, channels/mailboxes/pipes, STM where it exists
- [ ] Structured concurrency: switches, nurseries, task groups, scopes; what "no orphan tasks" guarantees
- [ ] Backpressure: a bounded channel or pipe and what happens when it fills
- [ ] Bridging: run blocking code on a thread pool from an async runtime; call one runtime from another
- [ ] The memory model: what the language guarantees about visibility across threads

## Part 10 — Metaprogramming

- [ ] The mechanism: macros, ppx, derive, annotations/decorators, reflection, code generation, compile-time evaluation, staging
- [ ] Use a derive for serialization, printing, comparison and hashing
- [ ] Write one small custom macro/extension and show the code it expands to
- [ ] When metaprogramming is the idiom and when it is frowned on

## Part 11 — Testing

The repo itself uses these tools; this part explains them.

- [ ] Unit tests in the standard framework
- [ ] Snapshot / expect tests (ppx_expect, Go `Example` with `// Output:`, Rust doc tests, Python doctest)
- [ ] Property-based tests with shrinking: show a shrunk counterexample
- [ ] Benchmarks with the community harness
- [ ] Coverage and fuzzing, if the ecosystem has them

## Part 12 — Performance

- [ ] Benchmark an idiomatic implementation and an optimized one; print both numbers
- [ ] Profiler: record a profile, name the hot function
- [ ] Allocation reduction: show allocation counts before and after
- [ ] Compiler optimization levels and flags; inlining and specialization annotations
- [ ] Unboxed representations, arrays of primitives, SIMD if accessible

## Part 13 — The Frontier

The features that make this language unlike the reader's other languages, and recent or experimental work the community is excited about. Research decides the list. Examples: algebraic effects and OxCaml modes for OCaml; laziness, type families and linear types for Haskell; lifetimes and `unsafe` for Rust; OTP supervision trees for Elixir; dependent types and proofs for Lean; comptime for Zig. One file per feature, with the problem it solves first.

---

## Projects — Real Use Cases

3–5 mini-projects, each a complete program with tests, in the domains where the language is used in industry. Research names who uses the language in production and for what; pick projects from that, then bend one toward the user's domain.

Each project uses features from several parts and lists them at the top of its README section. Typical candidates:

- **CLI tool** with argument parsing, config, error reporting, exit codes
- **Parser and interpreter** for a tiny expression language: lexer, parser (hand-written, combinators, or a generator), AST, evaluator, pretty-printer, error messages with positions
- **HTTP JSON service** backed by Postgres (a compose service), using the community web framework
- **Concurrent pipeline** on the runtime the community recommends: fetch, transform, aggregate with backpressure
- **Domain project** where the language is famous: an order book/matching engine (OCaml, Rust), a supervised chat server (Elixir), a network proxy (Go), a verified data structure (Lean)

## Errors Gallery

10–20 files in `errors/`, each the smallest program that triggers one error that newcomers hit most often. Pick from research (forums, Stack Overflow, the language's own error index) and from the type-system and runtime parts. Each file holds:
- an `EXPECT:` comment with a stable substring of the compiler message (checked by `make errors`)
- the explanation: what the compiler is saying, in plain words
- the fix, as a comment showing the corrected code

## Exercises

1–3 exercises per part from 01 to 09, plus one per project. Each exercise is a stub that compiles, with tests that fail until the reader solves it. Solutions live in `solutions/` with the same layout. Exercises practice the part's hardest idea (write a `bind`, implement a functor, fix a race), not syntax drills.

## Docs

| File | Content |
|---|---|
| `docs/language-model.md` | The mental model: values, evaluation, types, modules, runtime — how they fit together |
| `docs/type-system.md` | The type system from first principles, with links to Part 04 files |
| `docs/effects-and-monads.md` | Part 07 as prose: the problem, the abstraction, the laws, effect composition in this ecosystem |
| `docs/runtimes.md` | The taxonomy table, every runtime's design, the comparison table from `make runtimes`, a recommendation for which to use when |
| `docs/coming-from-<lang>.md` | One per language the user knows: concept-to-concept translation table, false friends, what has no equivalent |
| `docs/ecosystem.md` | Libraries per use case with maintenance status; who uses the language in production and why |
| `docs/cheatsheet.md` | One page of syntax, dense |
| `docs/reading-list.md` | Books, papers, talks, ordered by when to read them |

---

## Calibration — OCaml

What a deep OCaml repo covers. Use it to calibrate the depth for any language; research still decides the current versions and libraries.

- **00 Toolchain:** opam switches, dune (`dune-project`, `dune` stanzas), utop, ocamlformat, ocaml-lsp-server, odoc; ocamlopt native vs ocamlc bytecode vs js_of_ocaml / wasm_of_ocaml.
- **01–02:** 63-bit `int`, float operators `+.`, immutable strings vs `Bytes`, labeled `~x` and optional `?x` arguments, `|>` and `@@`, guaranteed tail calls, `[@tail_mod_cons]`.
- **03:** records, variants, `function`, `when` guards, exhaustiveness warning 8, `=` vs `==`, `Map.Make`/`Set.Make`, `Hashtbl`, `ref`, `Seq` laziness.
- **04:** Hindley–Milner inference, value restriction and `'_weak` variables, polymorphic variants (row polymorphism), GADTs (typed expression evaluator), locally abstract types, existentials, phantom types, private types, variance annotations, explicit polymorphism in record fields, objects with structural subtyping.
- **05:** `.mli` signatures, abstract types, functors, first-class modules, `include`, destructive substitution, recursive modules, objects and classes and why idiomatic OCaml rarely uses them.
- **06:** cheap exceptions as control flow, `Result` with `let*`, `Fun.protect`, `Printexc` backtraces, Jane Street `Or_error`.
- **07:** binding operators `let*`/`let+`/`and+`, Jane Street `ppx_let` and `Monad.Make`, State/Reader/Writer from scratch, Angstrom parser combinators, applicative validation with `and+`, effect handlers as the alternative to monad stacks.
- **08:** uniform value representation, tagged ints, boxed floats and unboxed float arrays, minor/major heap, `Gc.stat`, Ctypes FFI.
- **09:** `Thread` (systhreads), Lwt (promises, `Lwt.pick` cancellation), Jane Street Async (`Deferred`, `Ivar`, `Pipe`, `Monitor`, `In_thread`, single-threaded scheduler), Eio (effects, `Switch`, `Fiber.all/any`, structured cancellation, domain pools), `Domain` + `Atomic` + `Mutex`, Domainslib parallel loops, Saturn lock-free structures, Kcas, Picos for scheduler interop.
- **10:** ppxlib, `ppx_deriving` (show, eq, ord), `ppx_jane` (sexp, compare, hash), a custom ppx; MetaOCaml staging as a note.
- **11–12:** ppx_expect, Alcotest, QCheck, core_bench, bisect_ppx; flambda, `[@inline]`, `[@unboxed]`, Bigarray, `perf`, runtime events / olly.
- **13:** effect handlers and the `effect` pattern syntax; OxCaml (local/stack allocation, modes, unique, unboxed types, data-race freedom).
- **Projects:** expression language with Menhir or Angstrom and a GADT evaluator; order-book matching engine with expect tests; Dream or cohttp JSON service on Postgres; Cmdliner CLI; concurrent crawler in both Eio and Async.
