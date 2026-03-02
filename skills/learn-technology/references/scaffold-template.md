# Scaffold Template Reference

Patterns and conventions for generating consistent learning repos. The SKILL.md workflow references this document during Phase 1 (Scaffold) and Phase 2 (Demos).

---

## Docker Compose Conventions

### Service definitions

```yaml
services:
  # Core services start with `docker compose up -d`
  main-service:
    image: <vendor>/<name>:<pinned-version>   # never :latest for core services
    ports:
      - "<host>:<container>"                  # comment: UI at http://localhost:<port>
    environment:
      KEY: value
    volumes:
      - <name>-data:/path/to/data             # named volume for persistence
    healthcheck:
      test: <appropriate check>               # e.g., curl, pg_isready, redis-cli ping
      interval: 2s
      timeout: 3s
      retries: 10

  # One-shot services use profiles so they don't auto-start
  setup:
    image: <same or utility image>
    profiles: [setup]                         # only runs via `docker compose run --rm setup`
    depends_on:
      main-service: { condition: service_healthy }
    volumes:
      - ./setup.sh:/setup.sh:ro
    entrypoint: ["sh", "/setup.sh"]

  demo:
    build: .
    profiles: [demo]                          # only runs via `docker compose run --rm demo`
    depends_on:
      main-service: { condition: service_healthy }
    environment:
      SERVICE_HOST: main-service              # container networking
    volumes:
      - ./demos:/demos                        # mount for fast iteration during development

volumes:
  <name>-data:
```

### Healthcheck patterns by technology

| Technology | Healthcheck |
|-----------|-------------|
| PostgreSQL | `pg_isready -U postgres` |
| Redis | `redis-cli ping` |
| Elasticsearch | `curl -sf http://localhost:9200/_cluster/health` |
| Kafka | `kafka-broker-api-versions --bootstrap-server localhost:9092` |
| HTTP service | `curl -sf http://localhost:<port>/health` |
| Vault | `vault status` |
| MySQL | `mysqladmin ping -h localhost` |
| MongoDB | `mongosh --eval "db.adminCommand('ping')"` |

### Port conventions

- Always expose ports that have useful UIs (admin consoles, dashboards)
- Comment the URL next to the port mapping
- Avoid port conflicts with common local services (use 8xxx range)

---

## Makefile Conventions

### Auto-help pattern

```makefile
.PHONY: help up down clean status logs shell demo-all

help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-20s\033[0m %s\n", $$1, $$2}'
```

Every target gets a `## description` comment that feeds the auto-help.

### Standard targets

```makefile
# --- Infrastructure ---

up: ## Start all services
	docker compose up -d
	@echo "Waiting for services..."
	@sleep 2
	@docker compose ps
	@echo "\nReady. Try: make demo-all"

down: ## Stop all services
	docker compose down

clean: ## Stop services and remove all volumes (full reset)
	docker compose down -v

status: ## Show service status
	docker compose ps

logs: ## Tail service logs
	docker compose logs -f

shell: ## Open interactive shell in <service>
	docker compose exec <service> <shell-command>

ui: ## Open <service> UI in browser
	@echo "URL: http://localhost:<port>"
	@echo "Credentials: <if applicable>"
	open http://localhost:<port> 2>/dev/null || xdg-open http://localhost:<port> 2>/dev/null || echo "Open manually"
```

### Demo targets

```makefile
# --- Demos ---

demo-<name>: ## <One-line description of what this demo shows>
	@docker compose run --rm demo python <name>.py

demo-all: ## Run all demos sequentially
	@for s in <script1> <script2> <script3>; do \
		echo "\n============================"; \
		echo "  $$s"; \
		echo "============================"; \
		docker compose run --rm demo python $$s.py; \
	done
```

### Rules

- All targets in `.PHONY`
- Prefix display-only commands with `@` for clean output
- Use `\n` in echo for visual separation
- `down` removes containers only; `clean` removes containers AND volumes
- `demo-all` runs demos with clear separators between each

---

## .gitignore Template

```gitignore
# OS
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
*.swp
*.swo
*~

# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/

# Environment
.env

# Docker
# (don't ignore docker-compose.yml or Dockerfile — those are the project)

# Data (generated, not committed)
data/
*.parquet
```

`.env` is always gitignored. Commit `.env.sample` with all variables, clearly separated:

```env
# === Configuration ===
BATCH_SIZE=1000
NUM_BATCHES=10
SERVICE_PORT=8080

# === Secrets (fill in before running) ===
# API_KEY=
# DB_PASSWORD=
```

The `make up` target (or README quick start) should instruct the user to `cp .env.sample .env` on first use.

---

## Git Commit Conventions

Use prefixed commit messages for learning repos:

| Prefix | When |
|--------|------|
| `scaffold:` | Initial project structure, compose, Makefile |
| `demos:` | Adding or updating demo scripts |
| `docs:` | Documentation files |
| `fix:` | Bug fixes found during verification |
| `chore:` | Dependencies, gitignore, non-functional changes |

Examples:
```
scaffold: docker-compose, Makefile, setup
demos: kv secrets and dynamic credentials
demos: transit encryption and key rotation
docs: README, SPEC, first-principles guides
fix: handle connection timeout in db demo
```

---

## Demo Script Patterns

### Structure

Every demo script follows this structure:

```python
"""
Demo: <Concept Name>
Real-world use case: <One sentence explaining when you'd use this in production>
"""
import os
import time
# ... other imports

# Configuration from environment (set in docker-compose.yml)
HOST = os.environ.get("SERVICE_HOST", "localhost")
PORT = int(os.environ.get("SERVICE_PORT", "8080"))

def main():
    print("=" * 60)
    print("  <CONCEPT NAME>")
    print("  <subtitle — what we're demonstrating>")
    print("=" * 60)

    # --- Step 1: <action> ---
    print("\n--- Step 1: <What we're doing and why> ---")
    result = do_something()
    print(f"  Created: {result}")

    # --- Step 2: <action> ---
    print("\n--- Step 2: <What we're doing and why> ---")
    # ...

    # --- Verify ---
    print("\n--- Verify ---")
    assert condition, "Expected X but got Y"
    print("  Verified: <what we confirmed>")

    print("\n" + "=" * 60)
    print("  Demo complete.")
    print("=" * 60)

if __name__ == "__main__":
    main()
```

### Idempotency

Demos must be safe to run multiple times. Strategies:

1. **Unique keys**: Include a timestamp or run ID in created resources
   ```python
   run_id = int(time.time())
   key = f"demo-key-{run_id}"
   ```

2. **Cleanup-first**: Delete previous demo resources before creating new ones
   ```python
   try:
       client.delete("demo-resource")
   except NotFound:
       pass
   client.create("demo-resource", data)
   ```

3. **Upsert**: Use create-or-update operations where available

### Error handling

- Don't catch generic exceptions — let failures surface clearly
- Do handle expected conditions (e.g., "resource already exists" when demonstrating idempotency)
- Print clear error context if something fails:
  ```python
  response = client.do_thing()
  if not response.ok:
      print(f"  ERROR: {response.status_code} — {response.text}")
      return
  ```

### Environment variables

All connection details come from environment variables set in `docker-compose.yml`. Never hardcode hosts/ports in demo scripts (except as fallback defaults for local development).
