# CLI Commands

ShackleAI provides a command-line interface for running, validating, and managing voyages.

## shackle init

Scaffold a new ShackleAI project.

```bash
shackle init <project-name>
```

Creates a project directory with:

| File | Purpose |
|------|---------|
| `shackle.yaml` | Workflow definition with 2 example agents |
| `main.py` | Python quickstart script |
| `.env.example` | API key template |
| `README.md` | Project readme |

## shackle sail

Run a voyage from a YAML workflow file.

```bash
shackle sail <workflow-file>
```

Options:

| Flag | Description |
|------|-------------|
| `--voyage <name>` | Run a specific named voyage (for files with multiple voyages) |

**Example:**

```bash
shackle sail shackle.yaml
shackle sail shackle.yaml --voyage "Research & Write"
```

## shackle validate

Validate a YAML workflow file without running it.

```bash
shackle validate <workflow-file>
```

Checks:
- YAML syntax is valid
- Required fields are present (agents, tasks)
- Agent references in tasks exist
- Schema validation passes

## shackle cost

Estimate the LLM cost for a voyage before running it.

```bash
shackle cost <workflow-file>
```

Shows per-agent cost estimates based on model pricing, task complexity, and expected token usage.

## shackle logs

Display filtered Ship's Log entries from structured log output.

```bash
shackle logs
```

Shows structured log entries from previous voyage runs, including agent actions, tool calls, and timing information.

## shackle serve

Start the ShackleAI REST API server.

```bash
shackle serve
```

Starts a FastAPI server with endpoints:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check (returns `{"status": "seaworthy"}`) |
| `/voyages/sail` | POST | Run a voyage from JSON payload |
| `/voyages/sail-from-workflow` | POST | Run a voyage from YAML workflow |

## shackle version

Show the installed ShackleAI version.

```bash
shackle version
```
