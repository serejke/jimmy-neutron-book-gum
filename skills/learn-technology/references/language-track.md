# Language Track

The workflow for a programming language. It replaces Phases 0–5 of `SKILL.md` for languages. `language-curriculum.md` defines what the repo covers; this file defines how to build it.

A language repo is a book that compiles. Source files are the chapters, comments are the prose, and every printed line is checked by a test. The only Docker service is the toolchain, plus whatever a project needs (e.g., Postgres for the HTTP service).

Keep from `scaffold-template.md`: the Makefile auto-help pattern, `.gitignore` and `.env.sample` rules, and the commit prefixes.

---

## Phase 0: Research & Scope

### Research first

Use web search to find:
- Latest stable compiler version and release notes for the last 2–3 releases (new features belong in the curriculum)
- Official or community toolchain Docker image with a pinned tag
- The build tool, package manager, formatter, LSP and test frameworks the community uses now (not five years ago)
- **Every concurrency runtime** in the ecosystem: active, legacy, experimental, with maintenance status
- How the community writes monadic code and composes effects (syntax sugar, libraries, effect systems)
- Distinctive and recently added features (Part 13)
- Who uses the language in production and for what (drives the projects)
- The errors newcomers hit most (forums, Stack Overflow, the official error index)
- The canonical learning resources (books, courses, papers)

### Ask the user

Use `AskUserQuestion`, all questions in one call:

1. **Languages you know** (multi-select): suggest the 3–4 most likely from context (e.g., Rust, TypeScript, Python, Go). Each one gets a `docs/coming-from-<lang>.md` and "coming from" notes in chapter headers.
2. **Depth**:
   - *Tour*: Parts 00–07 and 09, one runtime per model, 1 project, 10 errors
   - *Deep* (recommended): all 14 parts, every active runtime, 3 projects, 15 errors, exercises
   - *Exhaustive*: Deep plus legacy runtimes, every frontier feature, 5 projects, 20 errors
3. **Emphasis** (multi-select): suggest the language's strongest areas from research (for OCaml: "Type system & modules", "Monads & effects", "Concurrency runtimes", "Compilers & parsers"). Emphasized parts get extra files and exercises; no part is dropped.
4. **Project domain**: the domain for one project bent toward the user's work (e.g., "trading", "blockchain indexing", "web backends").
5. **Output path**: default `~/Documents/learning/<language>-playground`.

### Present the plan

Show a concrete plan and wait for approval:
- Toolchain: compiler version, image tag, build tool, libraries with versions
- Curriculum: every part with its files and the items each file covers
- Runtimes: every runtime found, its model, and whether it is included (with reason when excluded)
- Projects: name, domain, the parts it exercises
- Errors gallery: the list of errors
- Exercises: count per part
- Docs: the file list

---

## Phase 1: Scaffold

### Layout

```
<language>-playground/
├── Dockerfile                 # pinned toolchain + dependencies
├── docker-compose.yml         # toolchain service; project services under profiles
├── Makefile
├── <build files>              # dune-project, Cargo.toml, go.mod, *.cabal, ... and the lockfile
├── .env.sample / .gitignore
├── README.md / SPEC.md
├── chapters/
│   ├── 00_toolchain/
│   ├── 01_basics/
│   ├── ...
│   └── 13_frontier/
├── runtimes/
│   ├── <runtime-a>/           # job board + prime sum + pitfalls
│   ├── <runtime-b>/
│   └── compare.sh             # runs all, prints the comparison table
├── projects/
│   └── <project>/
├── errors/
│   └── E01_<name>.<ext> ...
├── exercises/
│   └── <NN>_<topic>/
├── solutions/                 # mirrors exercises/
├── scripts/
│   ├── check-errors.sh
│   └── check-exercises.sh
└── docs/
```

Follow the language's conventions where they conflict with this layout (e.g., Go packages, Cargo workspaces). The top-level folders stay.

### Dockerfile and compose

```dockerfile
FROM <official-toolchain-image>:<pinned-tag>
WORKDIR /work
# Copy only the dependency manifests first so the dependency layer caches
COPY <manifest> <lockfile> ./
RUN <install dependencies>
COPY . .
```

```yaml
services:
  toolchain:
    build: .
    profiles: [tools]
    working_dir: /work
    volumes:
      - ./:/work
      - build-cache:/work/_build     # or target/, dist-newstyle/, ...
    environment:
      DATABASE_URL: postgres://demo:demo@postgres:5432/demo

  postgres:                          # only if a project needs it
    image: postgres:<pinned>-alpine
    profiles: [projects]
    healthcheck:
      test: pg_isready -U demo
      interval: 2s
      timeout: 3s
      retries: 10

volumes:
  build-cache:
```

### Makefile

Every target that runs the toolchain goes through `$(RUN)`, so a reader with the toolchain installed runs `make RUN= chapter-04` natively.

```makefile
RUN ?= docker compose run --rm toolchain

.PHONY: help image build test fmt lint repl shell chapters runtimes bench errors exercises solutions projects demo-all clean

help: ## Show this help
	@grep -E '^[a-zA-Z0-9_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-22s\033[0m %s\n", $$1, $$2}'

image: ## Build the toolchain image
	docker compose build toolchain

build: ## Compile everything
	$(RUN) <build command>

test: ## Run all tests, including the checked output of every chapter
	$(RUN) <test command>

repl: ## Start the REPL with the repo's libraries loaded
	$(RUN) <repl command>

chapter-%: ## Run one chapter, e.g. make chapter-07
	$(RUN) <run chapters/$*_* executable>

chapters: ## Run every chapter in order
runtimes: ## Run every runtime on both workloads and print the comparison table
runtime-%: ## Run one runtime, e.g. make runtime-eio
errors: ## Check that every errors/ file fails to compile with its EXPECT message
exercises: ## Run exercise tests (failures expected until you solve them)
solutions: ## Check that every solution passes its exercise tests
project-%: ## Run one project, e.g. make project-orderbook
	docker compose --profile projects up -d --wait   # only if projects use services
	$(RUN) <run projects/$*>
bench: ## Run the benchmarks of Part 12

demo-all: build test chapters runtimes errors solutions ## Everything a reviewer needs to see green

clean: ## Remove build output, caches and volumes
	docker compose down -v
```

`docker compose run` sends container output straight to the terminal, so output reads the same as a native run.

### Commit

```
scaffold: toolchain image, build files, Makefile, layout
```

Build `00_toolchain` and run `make demo-all` on the scaffold before writing any other chapter; every target must pass on empty folders. A broken toolchain found later costs every file written before it.

---

## Phase 2: Chapters, Runtimes, Projects, Errors, Exercises

### Chapter files

One concept per file, 50–200 lines, numbered within its part (`03_data/04_pattern_matching.ml`). The header follows this shape (in the language's comment syntax):

```
(* ===========================================================
   Part 03.04 — Pattern matching
   Real-world use: decoding protocol messages, walking ASTs, state machines.
   Coming from Rust: like `match`, but or-patterns bind across branches and
   guards are `when`. Coming from TypeScript: discriminated unions with
   compiler-checked exhaustiveness.
   Covers: nested patterns, guards, or-patterns, as-bindings, exhaustiveness
   =========================================================== *)
```

The body is a sequence of labeled steps. Each step is code that prints what it demonstrates:

```
let () = section "Step 2: or-patterns bind the same name in every branch"
...
```

End each file with a `Takeaways` comment of 3–5 bullets: the rules a reader must remember.

### Checked output

Every chapter's output is checked by `make test`. Use the language's native snapshot mechanism so the expected output sits next to the code:

| Language | Mechanism |
|---|---|
| OCaml | `ppx_expect` (`let%expect_test` with `[%expect {| ... |}]`) |
| Go | `Example` functions with `// Output:` |
| Rust | doc tests or `insta` snapshots |
| Haskell | `doctest` or golden tests (`tasty-golden`) |
| Python | `doctest` |
| Other | `expected.txt` per chapter, diffed by `make test` |

Non-deterministic output (timings, addresses, thread interleaving) goes on lines prefixed `time:` or `nondet:`, and the check ignores those lines. Never weaken a check to make a flaky demo pass; make the demo deterministic.

### Runtimes

`runtimes/<name>/` holds `job_board`, `prime_sum`, and one file per applicable pitfall from `language-curriculum.md` Part 09. Each runtime's README section states: the model, who maintains it, when to choose it. `runtimes/compare.sh` runs all of them and prints a table like this one (the values are illustrative; the job board's lower bound is about 0.49 s, since 1000 jobs average 24.4 ms after the 40 ms cap, 50 at a time):

```
runtime   model              job_board  prime_sum P=1→P=8   loc  cancellation
lwt       promise loop        0.51s      1.0x (one core)     84   Lwt.pick, cooperative
async     promise loop        0.52s      1.0x (one core)     91   Monitor + Deferred.choose
eio       effects, direct     0.50s      6.8x (domain pool)  62   Switch, structured
```

### Projects

Each project has its own tests and a `make project-<name>` target. Its README section lists the parts it draws on, so the reader sees the curriculum applied.

### Errors

`errors/E07_value_restriction.ml`:

```
(* EXPECT: contains type variables that cannot be generalized
   What happened: ...
   Fix: ... *)
let cache = ref []
```

`scripts/check-errors.sh` compiles each file alone, fails if it compiles, and fails if stderr lacks the `EXPECT:` text. Print one `ok`/`FAIL` line per file.

### Exercises

Each exercise is a stub that compiles (`failwith "TODO"`, `todo!()`, `panic("TODO")`, `undefined`) plus tests. `make exercises` prints a pass/fail table and exits 0. `make solutions` overlays `solutions/` on a temporary copy of `exercises/`, runs the same tests, and must pass.

### Parallel writing

After the scaffold passes `make demo-all`, parts are independent. Write them in parallel with subagents, one per part or runtime. Give each subagent: its section of `language-curriculum.md`, the chapter-file and checked-output conventions above, the toolchain versions, and the rule that `make test` must pass for its files before it returns. Then run `make demo-all` yourself on the result.

### Commits

One commit per part, runtime, or project:

```
chapters: part 04 type system
runtimes: eio job board, prime sum, pitfalls
projects: order book matching engine
errors: gallery of 15 compiler errors
exercises: parts 01-09 with solutions
```

---

## Phase 3: Documentation

### README.md

```markdown
# <Language> Playground

<One paragraph: what the repo teaches and the order to read it in>

## Quick Start
make image && make demo-all     # build the toolchain, check everything
make chapter-01                 # run one chapter
make repl                       # explore

## How to Read This Repo
<Read chapters in order; run each; then do the exercises for the part>

## Curriculum
| Part | Files | Covers | Run |
|------|-------|--------|-----|

## Runtimes
<the comparison table from make runtimes, and when to choose each>

## Projects
| Project | Domain | Uses parts | Run |

## Errors Gallery / Exercises / Makefile Targets / Troubleshooting

## Learn More
<docs/ links and the reading list>
```

### SPEC.md

Overview, toolchain (exact versions of compiler, image, libraries), layout, runtimes table, projects, non-goals, and the **coverage matrix**: every checklist item from `language-curriculum.md`, one row each:

```
| Part | Item | File(s) | Status |
| 04 | GADTs | chapters/04_types/06_gadts.ml | covered |
| 04 | Higher-kinded types | chapters/04_types/09_no_hkt.ml | N/A: no HKT; shows the functor encoding |
```

The matrix has no empty rows. It is how the reader, and the verify phase, confirms nothing was skipped.

### docs/

The files listed in `language-curriculum.md` → Docs. Write for a senior engineer who knows the languages from Phase 0: start from the problem each feature solves, explain the design choice and its trade-off, compare with the languages they know, and link to the chapter that proves each claim.

### Commit

```
docs: README, SPEC with coverage matrix, guides
```

---

## Phase 4: Verify

From a clean state:

```bash
make clean && make image && make demo-all
```

Check:
- [ ] Every chapter, runtime and project builds with no warnings (except warnings a chapter demonstrates on purpose, which it names)
- [ ] `make test` passes: every chapter's printed output matches its checked output
- [ ] `make errors` reports `ok` for every file
- [ ] `make exercises` runs and shows failing exercises; `make solutions` passes
- [ ] `make runtimes` prints the full table; `FAIL=1` cancels cleanly for every runtime
- [ ] The coverage matrix has a file or an `N/A: <reason>` for every item, and every listed file exists
- [ ] `make RUN= test` works natively if the toolchain is installed on the host (skip if not)
- [ ] `make demo-all` passes twice in a row

Commit fixes with `fix:`.

---

## Phase 5: Wrap Up

```
✓ Learning repo created: <path>

  Toolchain: <compiler> <version> (<image>)
  Chapters:  <n> files in 14 parts
  Runtimes:  <list>
  Projects:  <list>
  Errors:    <n> · Exercises: <n>

  Start:
    cd <path>
    make image && make demo-all
    make chapter-01
    make repl

  Read: README.md → chapters/ in order → docs/runtimes.md
```

Remind the user: change any chapter and run `make test`. The failing snapshot shows exactly how their mental model differs from the language.
