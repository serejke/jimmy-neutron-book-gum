# jimmy-neutron-book-gum

> *"Why spend mass hours reading documentation when you can just... chew it?"*
>
> Remember when Jimmy Neutron invented a gum that let you absorb an entire book just by chewing it? ([watch the scene](https://youtu.be/x1ambhfSnBA))
> This plugin is that gum — but for technology. Pop in a topic, chew for a bit, and suddenly you have a fully runnable playground with demos, docs, and everything you need to actually *understand* it.
>
> No more tutorial hell. No more "hello world" that teaches you nothing. Just chew and learn.

<p align="center">
  <img src="https://i.redd.it/6ye4c5p7dwy51.jpg" alt="Jimmy Neutron Book Gum" width="400">
</p>

Claude Code plugin that generates fully runnable Docker Compose learning repos for any technology or programming language. One command turns a topic into a hands-on playground with demos, first-principles documentation, and Makefile automation.

## Install

From Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add serejke/jimmy-neutron-book-gum
/plugin install learn-technology
```

For local development, load the plugin directly from a checkout:

```bash
claude --plugin-dir /path/to/jimmy-neutron-book-gum
```

## Usage

```
/learn-technology:learn-technology <topic>
```

Examples:

```
/learn-technology:learn-technology Temporal workflows
/learn-technology:learn-technology Apache Kafka
/learn-technology:learn-technology HashiCorp Vault
/learn-technology:learn-technology Redis
/learn-technology:learn-technology Elasticsearch
/learn-technology:learn-technology OCaml
/learn-technology:learn-technology Haskell
```

The skill picks one of two tracks from the topic:

- **Technology track** — a system you run: databases, brokers, secrets managers, table formats. Docker services plus one demo script per concept.
- **Language track** — a programming language. A book that compiles: a 14-part curriculum of runnable chapters whose output is checked by tests.

The skill walks you through an interactive workflow:

1. **Research** — web searches for latest versions, official images, best practices
2. **Scope** — asks what you want to focus on, your experience level, preferred language
3. **Plan** — presents a list of demos and docs for your approval
4. **Scaffold** — creates docker-compose.yml, Makefile, setup scripts
5. **Demos** — writes one script per concept (idempotent, labeled output)
6. **Docs** — README, SPEC, first-principles guides for senior developers
7. **Verify** — runs `make up && make demo-all` to confirm everything works
8. **Summary** — prints what was created and how to use it

## What Gets Generated — Technology Track

```
<technology>-playground/
├── docker-compose.yml          # Self-contained, pinned versions, healthchecks
├── Makefile                    # up/down/clean/demo-*/status/logs/shell
├── .env.sample                 # Config + secrets template (cp to .env)
├── .gitignore
├── README.md                   # Quick start, architecture, demo table
├── SPEC.md                     # Full specification
├── setup.sh                    # One-time initialization
├── Dockerfile                  # Demo runtime (Python + dependencies)
├── requirements.txt
├── demos/
│   ├── concept_one.py          # Each demo: labeled output, idempotent
│   ├── concept_two.py
│   └── ...
└── docs/
    ├── concepts.md             # First-principles: why, how, tradeoffs
    └── ...
```

Every generated repo follows the same conventions:

- `make up` starts services, `make demo-all` runs everything, `make down` tears down
- `make clean` resets all state (removes volumes)
- `make shell` for interactive exploration
- Demos are idempotent — safe to run any number of times
- Docs written for senior developers — thorough on "why", not hand-holding

## What Gets Generated — Language Track

```
<language>-playground/
├── Dockerfile                  # Pinned toolchain image + dependencies
├── docker-compose.yml          # Toolchain service; project services (e.g. Postgres) under profiles
├── Makefile                    # build/test/repl/chapter-NN/runtimes/errors/exercises/demo-all
├── README.md                   # How to read the repo, curriculum table, runtime comparison
├── SPEC.md                     # Versions + coverage matrix: every curriculum item → file or N/A
├── chapters/                   # 14 parts, one concept per file, output checked by snapshot tests
│   ├── 00_toolchain/  01_basics/  02_functions/  03_data/  04_types/
│   ├── 05_modules/  06_errors/  07_monads_effects/  08_memory/  09_concurrency/
│   └── 10_metaprogramming/  11_testing/  12_performance/  13_frontier/
├── runtimes/                   # Every concurrency runtime on the same two workloads + pitfalls
├── projects/                   # 3–5 real use cases: CLI, interpreter, HTTP service, domain project
├── errors/                     # Common compiler errors, each checked to fail with its message
├── exercises/ + solutions/     # Failing tests to make pass; solutions verified
└── docs/                       # Language model, type system, monads & effects, runtimes, coming-from-<lang>
```

The curriculum covers:

- **Constructs** — bindings, functions, closures, tail calls, data types, pattern matching, collections, mutability, equality
- **Type system** — inference and its limits, generics, ad-hoc polymorphism, variance, abstract and phantom types, GADTs/HKT/whatever the language has, each with the compiler error it prevents
- **Modules and abstraction** — signatures, functors/generics, dynamic dispatch, OOP or its absence
- **Monads and effects** — built from the problem up: hand-written bind, the language's sugar, State/Reader/Writer/Parser from scratch, law tests, applicative validation, effect composition (transformers, effect handlers), async as a monad
- **Memory and runtime** — value representation, GC or ownership, compilation model, FFI
- **Concurrency runtimes** — every runtime in the ecosystem (threads, green threads, promise loops, futures, effect handlers, actors, data parallelism, STM) on the same I/O-bound and CPU-bound workloads, with cancellation, timeouts, backpressure and the classic pitfalls, summarized in one measured comparison table
- **Metaprogramming, testing, performance, and the frontier** — the features unique to the language
- **Use cases** — projects from the domains where the language is used in production

## Example Repos

Repos created with this workflow:

- [hashicorp-vault-playground](https://github.com/serejke/hashicorp-vault-playground) — HashiCorp Vault: KV secrets, dynamic DB credentials, transit encryption, AppRole auth, response wrapping
- [apache-iceberg-playground](https://github.com/serejke/apache-iceberg-playground) — Apache Iceberg: time travel, schema evolution, partition evolution with simulated trade data
- [agent-browser-playground](https://github.com/serejke/agent-browser-playground) — Browser automation with AI agents

## Requirements

- Docker and Docker Compose (the language track also runs natively with `make RUN= <target>` if the toolchain is installed)
- Claude Code with plugin support

## License

MIT
