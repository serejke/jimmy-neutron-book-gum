---
name: learn-technology
description: >
  Generate a fully runnable Docker Compose learning repo for any technology or
  programming language. For a technology (Kafka, Vault, Iceberg): services,
  demos, first-principles docs. For a language (OCaml, Haskell, Rust, Go): a
  14-part curriculum of checked, runnable chapters covering every construct,
  the type system, monads and effects, the memory model, every concurrency
  runtime compared on the same workloads, metaprogramming, real-world
  projects, an errors gallery and exercises.
  Use when user wants to learn a new technology or language hands-on.
  Triggers on "learn", "tutorial", "playground", "hands-on", "learn <language>".
---

# Learn Technology

You are building a fully runnable, self-contained Docker Compose learning repo for a technology or programming language the user wants to learn. The output is a git repository with demos, documentation, and infrastructure — everything runs with `make demo-all`.

## Choose the track

Decide first, from the topic:

- **Technology track** — the topic is a system you run and talk to: a database, broker, secrets manager, table format, framework with a server. Follow Phases 0–5 below.
- **Language track** — the topic is a programming language (or a language-level runtime ecosystem, like "Haskell concurrency"). Follow `references/language-track.md` for Phases 0–5 instead of the phases below, and cover everything in `references/language-curriculum.md`.

If the topic is both (e.g., "Elixir and OTP"), use the language track; services the projects need go in its compose file.

Read the reference files before starting:
- `skills/learn-technology/references/scaffold-template.md` — Docker Compose, Makefile, and demo patterns (both tracks)
- `skills/learn-technology/references/quality-standards.md` — quality checklist to follow throughout (both tracks)
- `skills/learn-technology/references/language-track.md` — workflow and repo layout for a language (language track)
- `skills/learn-technology/references/language-curriculum.md` — what a language repo must cover (language track)

---

# Technology Track

## Phase 0: Research & Scope

### Research first

Use web search to find:
- Latest stable version of the technology
- Official documentation links
- Current best practices and common pitfalls
- Official or recommended Docker images (with specific version tags)
- Key concepts that are best learned hands-on

### Ask the user

Use `AskUserQuestion` to gather requirements. Ask all questions in a single call:

1. **Focus areas** — Which aspects of this technology do you want to focus on? Suggest 3-5 options based on your research (e.g., for Kafka: "producers/consumers", "stream processing", "schema registry", "exactly-once semantics", "multi-broker clusters"). Let user pick multiple.

2. **Knowledge level** — What's your existing context? (Options: "New to this entirely", "Know the concepts, want hands-on", "Used it before, want deeper understanding")

3. **Demo language** — What language for demo scripts? (Default: Python. Options: Python, Go, Node.js, Java, Shell)

4. **Sample data domain** — Generic sample data or something specific to your work? (Let user type a domain like "e-commerce orders", "IoT sensor data", "blockchain transactions")

5. **Output path** — Where to create the repo? Suggest `~/Documents/learning/<technology-name>-playground` as default.

6. **Credentials** — Does this technology need external credentials (API keys, cloud accounts)? If so, we'll provide a `.env.sample` with config and secrets sections. (Yes/No based on what the technology needs)

### Present the plan

Based on research and user answers, present a concrete plan:
- List of demos (ordered simple → advanced), each with a one-line description
- List of documentation files to create
- Docker services needed
- Estimated number of containers

Wait for user approval before proceeding. If the user wants changes, adjust the plan.

---

## Phase 1: Scaffold

Create the project structure. Follow patterns from `scaffold-template.md`.

### Directory structure

```
<repo>/
├── docker-compose.yml
├── Makefile
├── .env.sample             # (if needed — config + secrets template)
├── .gitignore
├── README.md               # (placeholder — filled in Phase 3)
├── SPEC.md                 # (placeholder — filled in Phase 3)
├── setup.sh                # (or setup service — one-time initialization)
├── demos/
│   ├── demo_one.py
│   ├── demo_two.py
│   └── ...
└── docs/
    └── ...                 # (filled in Phase 3)
```

### docker-compose.yml

- Pin image versions (e.g., `postgres:16-alpine`, not `postgres:latest`)
- Add healthchecks to all core services
- Use `profiles` for one-shot services (setup, demos) so they don't start with `docker compose up -d`
- Use named volumes for persistent data
- Include comments explaining each service's role
- Expose UI ports where applicable (with comments showing URL)

### Makefile

Use the auto-help pattern:

```makefile
.PHONY: help up down clean status logs shell demo-all

help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-20s\033[0m %s\n", $$1, $$2}'

up: ## Start all services
	docker compose up -d
	# ... wait for health, run setup if needed
	@echo "\nReady. Try: make demo-all"

down: ## Stop all services
	docker compose down

clean: ## Stop services and remove all volumes (full reset)
	docker compose down -v

status: ## Show service status
	docker compose ps

logs: ## Tail service logs
	docker compose logs -f

shell: ## Open interactive shell in main service container
	docker compose exec <service> <shell>

# --- Demos ---

demo-<name>: ## <description>
	@docker compose run --rm demo python <script>.py

demo-all: ## Run all demos sequentially
	# ... run each demo with separator output
```

### Setup

If the technology needs initialization (creating tables, configuring engines, seeding data):
- Create a `setup` service in compose with `profiles: [setup]`
- Or create a `setup.sh` script mounted into the service
- The `make up` target should run setup automatically after services are healthy

### Git

```bash
git init
# create .gitignore (from scaffold-template.md patterns)
git add -A
git commit -m "scaffold: docker-compose, Makefile, setup"
```

---

## Phase 2: Demos

Create one demo script per concept. Follow patterns from `scaffold-template.md`.

### Demo requirements

- **Self-contained**: each demo connects to services, does its work, prints results
- **Idempotent**: safe to run N times (use unique keys/names with timestamps, or clean up after themselves)
- **Labeled output**: clear print statements showing what's happening and why
- **Ordered**: simple concepts first, building toward advanced
- **Real-world motivation**: each demo starts with a comment/print explaining the real-world use case

### Demo script pattern

```python
"""
Demo: <concept name>
Real-world use case: <why you'd use this in production>
"""
import os
# ... imports

# Configuration from environment
HOST = os.environ.get("SERVICE_HOST", "localhost")

def main():
    print("=" * 60)
    print("  <CONCEPT NAME>")
    print("  <one-line description>")
    print("=" * 60)

    # Step 1: ...
    print("\n--- Step 1: <what we're doing> ---")
    # ... code ...
    print(f"Result: ...")

    # Step 2: ...
    print("\n--- Step 2: <what we're doing> ---")
    # ... code ...

    print("\n✓ Demo complete.")

if __name__ == "__main__":
    main()
```

### Docker setup for demos

Create a `Dockerfile` if needed (for Python dependencies):

```dockerfile
FROM python:3.12-slim
WORKDIR /demos
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY demos/ .
```

The `demo` service in compose:

```yaml
demo:
  build: .
  profiles: [demo]
  depends_on:
    <service>: { condition: service_healthy }
  environment:
    # ... connection details
  volumes:
    - ./demos:/demos  # mount for development iteration
```

### Commits

Commit after each logical group of demos:

```
demos: kv secrets and dynamic credentials
demos: encryption and key rotation
```

---

## Phase 3: Documentation

### README.md

Structure:

```markdown
# <Technology> Playground

<One paragraph: what this repo does and why>

## Quick Start

\`\`\`bash
make up          # Start all services
make demo-all    # Run all demos
make down        # Tear down
\`\`\`

## Architecture

<ASCII diagram showing service relationships>

## Demos

| Target | Concept | Real-World Use Case |
|--------|---------|---------------------|
| `make demo-<name>` | <concept> | <use case> |
| ... | ... | ... |

## What Each Demo Proves

### demo-<name>: <concept>
<2-3 sentences: what it does, what you'll see, why it matters>

## Makefile Targets

\`\`\`
make help    # see all targets
\`\`\`

<full target listing with descriptions>

## File Structure

\`\`\`
<tree output>
\`\`\`

## Troubleshooting

- <common issue>: <solution>
- ...

## Learn More

- [Official docs](<link>)
- [docs/concepts.md](docs/concepts.md) — first-principles guide
```

### SPEC.md

Full specification document (follow the pattern from the iceberg-example SPEC.md):

```markdown
# <Technology> Playground — Specification

## Overview
<What this project covers, primary learning goal>

## Architecture
<ASCII diagram>

### Components
| Service | Image | Purpose |
|---------|-------|---------|
| ... | ... | ... |

## Data Model / Configuration
<What data or configuration the demos use>

## Demo Scripts
### make demo-<name>
<What it does step by step>

## Project Structure
<Full tree>

## Makefile Targets
<Full listing>

## Versions
<Exact pinned versions used>

## Non-Goals
<What this project deliberately doesn't cover>
```

### docs/*.md — First-Principles Guides

Create 1-3 documentation files depending on the technology's complexity. Each doc:

- **Starts from the problem**: What problem does this technology solve? What existed before it?
- **Architecture**: How does it work internally? What are the key components?
- **Key concepts**: The mental models you need. Use analogies where helpful.
- **Tradeoffs**: What does this technology trade away? When is it the wrong choice?
- **Comparison with alternatives**: How does it compare to similar tools?
- **Cross-references**: Link to demo scripts as runnable proof of concepts

Write for senior developers — be thorough on "why", skip the hand-holding. These docs should be the kind of thing you'd want to read before a system design interview.

### Commit

```
docs: README, SPEC, first-principles guides
```

---

## Phase 4: Verify

Run the full workflow end-to-end:

```bash
make up
make demo-all
```

Check for:
- All services start and become healthy
- All demos run without errors
- No deprecation warnings in output
- Demo output is clear and well-formatted
- `make down && make up && make demo-all` works (idempotent)
- `make clean && make up && make demo-all` works (clean slate)

Fix any issues found. If fixes are needed, commit them:

```
fix: <what was fixed>
```

---

## Phase 5: Wrap Up

Print a summary for the user:

```
✓ Learning repo created: <path>

  Services: <list>
  Demos:    <count> demos covering <topics>
  Docs:     README, SPEC, <doc names>

  Quick start:
    cd <path>
    make up        # start services
    make demo-all  # run all demos
    make down      # tear down

  Explore:
    make shell     # interactive shell
    make logs      # tail logs
    make status    # check services

  Read the docs:
    cat README.md
    cat SPEC.md
    ls docs/
```

Remind the user:
- `make demo-all` re-runs everything (idempotent)
- `make clean` resets all state for a fresh start
- They can modify demos and re-run — the mount makes iteration fast
