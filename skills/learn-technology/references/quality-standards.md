# Quality Standards

Checklist the skill follows to ensure every generated learning repo meets a consistent quality bar. Check each item before completing each phase.

---

## Versions & Images

- [ ] Always web search for the latest stable version before starting
- [ ] Pin image versions in docker-compose.yml (e.g., `redis:7.2-alpine`, not `redis:latest`)
- [ ] Use `-alpine` or `-slim` variants where available to reduce image size
- [ ] Pin Python base image in Dockerfile (e.g., `python:3.12-slim`)
- [ ] Document exact versions used in SPEC.md

## Docker Compose

- [ ] All core services have healthchecks
- [ ] One-shot services (setup, demo) use `profiles` to avoid auto-starting
- [ ] Named volumes for any persistent data
- [ ] No external dependencies beyond Docker (everything runs in containers)
- [ ] `docker compose up -d` starts only long-running services
- [ ] UI ports are exposed with URL comments

## Makefile

- [ ] `help` target uses auto-generated `## comment` pattern
- [ ] All targets listed in `.PHONY`
- [ ] `up` / `down` / `clean` / `status` / `logs` targets present
- [ ] `clean` is distinct from `down` — clean removes volumes, down does not
- [ ] `shell` target for interactive exploration (where applicable)
- [ ] `demo-all` runs all demos with clear separators
- [ ] Each `demo-<name>` target has a descriptive `## comment`
- [ ] Display-only commands prefixed with `@` for clean output

## Demos

- [ ] One script per concept
- [ ] Ordered from simple to advanced
- [ ] Every demo is idempotent — `make demo-all && make demo-all` works
- [ ] Clear labeled print output showing what's happening at each step
- [ ] Every demo starts with the real-world use case it illustrates
- [ ] Environment-based configuration (no hardcoded hosts/ports)
- [ ] No deprecation warnings in output
- [ ] Failure mode demos where educational (e.g., "what happens if you skip X")

## Documentation

- [ ] README.md: quick start, architecture diagram, demo table with use cases, file listing, troubleshooting
- [ ] SPEC.md: full specification — overview, architecture, components, data model, demo descriptions, structure, versions, non-goals
- [ ] docs/*.md: first-principles guides written for senior developers
- [ ] Docs start from the problem the technology solves
- [ ] Docs include architecture and key mental models
- [ ] Docs cover tradeoffs and when NOT to use this technology
- [ ] Docs compare with alternatives
- [ ] Docs cross-reference demo scripts as runnable proof

## Idempotency & Reliability

- [ ] `make down && make up && make demo-all` always works
- [ ] `make clean && make up && make demo-all` always works (clean slate)
- [ ] Demos use unique keys/timestamps or cleanup-first patterns
- [ ] Setup is idempotent (safe to run twice)

## Environment & Configuration

- [ ] `.env` is always gitignored
- [ ] `.env.sample` committed with all variables, clearly separated into config and secrets sections
- [ ] `make up` or README instructs user to `cp .env.sample .env` on first use
- [ ] All connection details in demo scripts come from environment variables

## Git

- [ ] Clean commit history following the prefix convention (scaffold:, demos:, docs:, fix:)
- [ ] No generated data or cache files committed
- [ ] `.gitignore` covers OS files, IDE files, Python cache, generated data

## Output Quality

- [ ] No deprecation warnings anywhere
- [ ] Demo output is readable and well-formatted
- [ ] Architecture diagrams use ASCII art (no external tools needed)
- [ ] File structure is flat where possible — avoid deep nesting
- [ ] requirements.txt pins major versions (e.g., `hvac>=2.0,<3.0`)

## Language Track

Applies in addition to the sections above (Docker Compose, Makefile, `.env`, Git) when the topic is a programming language.

### Coverage
- [ ] Research listed every concurrency runtime in the ecosystem with maintenance status
- [ ] Every checklist item of `language-curriculum.md` has a file or `N/A: <reason>` in the SPEC coverage matrix
- [ ] Every `N/A` chapter shows the idiom the language uses instead
- [ ] Part 07 builds monads from the problem up, includes the law tests, and covers effect composition
- [ ] Part 09 implements both canonical workloads for every included runtime, plus its pitfalls
- [ ] Part 13 covers the features research found distinctive or new in recent releases
- [ ] Projects come from the domains where the language is used in production; one fits the user's domain

### Chapters
- [ ] One concept per file, 50–200 lines, header with real-world use, "coming from", and covered items
- [ ] Labeled steps that print what they demonstrate; a `Takeaways` comment at the end
- [ ] Output checked by the language's native snapshot mechanism (or `expected.txt`)
- [ ] Non-deterministic lines prefixed `time:` / `nondet:` and ignored by the check; nothing else ignored
- [ ] No compiler warnings, except a warning a chapter demonstrates and names

### Checks
- [ ] `make errors`: each file fails to compile and stderr contains its `EXPECT:` text
- [ ] `make exercises` runs and exits 0 with failures shown; `make solutions` passes
- [ ] `make runtimes` prints the comparison table; `FAIL=1` cancels cleanly in every runtime
- [ ] `make clean && make image && make demo-all` passes, twice in a row
- [ ] Every toolchain target runs through `$(RUN)`, so `make RUN= <target>` runs natively

### Docs
- [ ] `docs/coming-from-<lang>.md` for each language the user named
- [ ] `docs/runtimes.md` holds the taxonomy table, the measured comparison table and a recommendation
- [ ] Toolchain, image and library versions pinned and listed in SPEC.md
