# Changelog

All notable changes to ShackleAI are documented here.

## [0.2.0] — 2026-02-19

### Changed
- License changed to Proprietary (ShackleAI Software License Agreement)
- PyPI distribution now ships protected bytecode only

### Added
- `protect` optional dependency group

## [0.1.1] — 2026-02-19

### Fixed
- `web_search` tool: improved web search with content extraction from top results
- Agents can now answer current-events questions using real web data

### Changed
- `web_search` timeout increased to 60s (accounts for content fetching)

## [0.1.0] — 2026-02-18

### Added
- MkDocs Material documentation site
- GitHub Actions CI workflow: test, lint, type-check (Python 3.12 + 3.13)
- GitHub Actions release workflow: publish to PyPI via trusted publisher
- `docs` optional dependency group

### Changed
- README: added CLI commands and Documentation section

## [0.1.0-alpha.8] — 2026-02-18

### Added
- 3 complete example projects:
  - `01_research_writer/` — sequential, 2 agents
  - `02_parallel_analysis/` — parallel, 3 agents
  - `03_hierarchical_fleet/` — hierarchical, manager + 3 workers
- Getting Started guide — zero to running in 5 minutes
- Concepts documentation: agents, voyages, fleets, tools

## [0.1.0-alpha.7] — 2026-02-18

### Added
- Environment variable interpolation in YAML: `${VAR}` and `${VAR:-default}` syntax
- Fleet/voyages YAML format with `voyages` list, `cargo`, and `mode`
- `model` alias for `llm_model` in YAML agent definitions
- Pydantic schema validation for workflow YAML
- `discover_config()`: walks up directories to find `shackle.yaml`

## [0.1.0-alpha.6] — 2026-02-18

### Added
- CLI `shackle init <name>`: scaffolds new project
- CLI `shackle validate <file>`: validates YAML workflow
- CLI `shackle cost <file>`: estimates LLM cost per agent
- CLI `shackle logs`: displays Ship's Log entries
- CLI `shackle sail --voyage <name>`: named voyage selection
- YAML tool resolution: agents with `tools: [file_read, web_search]` get real Tool instances
- Tool execution logging: duration and output length on every tool call

## [0.1.0-alpha.5] — 2026-02-18

### Added
- Tool model: `requires_approval`, `timeout`, `category` fields
- Tool timeout enforcement via `asyncio.wait_for()`
- 7 built-in tools: `file_read`, `file_write`, `web_search`, `code_execute`, `http_request`, `directory_list`, `json_parse`
- Path sandboxing in file tools (prevents directory traversal)
- Tool registry: `get_builtin_tool(name)` and `list_builtin_tools()`

## [0.1.0-alpha.4] — 2026-02-18

### Added
- `on_failure` strategy: `stop`, `retry`, `skip`
- Task-level and voyage-level timeout enforcement
- Agent cost limit enforcement with `CostLimitError`

## [0.1.0-alpha.3] — 2026-02-18

### Changed
- Reorganized into subdirectory layout (core/, engine/, llm/, tools/, config/, etc.)
- All imports via `from shackle import ...` continue to work (zero breaking changes)

## [0.1.0-alpha.2] — 2026-02-18

### Added
- Agent: `cost_limit`, `verbose` fields
- Task: `timeout`, `output_schema` fields
- Voyage: `on_failure`, `max_retries`, `metadata` fields
- Fleet: `voyages`, `config` fields
- Pin: `from_agent`, `to_agent`, `status`, `trace_id` fields
- Memory: `backend`, `context_window`, `persistent` fields
- VoyageResult: `total_tokens`, `trace_id`, `pins`, `agent_logs`

## [0.1.0-alpha.1] — 2024-12-01

### Added

**Core Framework**
- `Agent` class: LLM-powered worker with role, goal, backstory, tools, and memory
- `Task` class: unit of work with description, expected output, context chaining
- `Voyage` class: orchestrator with `sail()` entry point
- `Fleet` class: agent group with captain/recruit/get_agent
- `Tool` class: wraps sync/async callables with function-calling schema
- `@tool` decorator: auto-infers JSON Schema from function signatures
- `Pin` / `PinBoard`: voyage checkpoints for execution audit trail
- `Memory`: two-tier short-term + long-term agent memory

**Orchestration**
- Sequential execution with automatic context chaining
- Parallel execution via `asyncio.gather()`
- Hierarchical execution with captain oversight

**LLM Integration**
- `LLMClient`: async wrapper supporting 100+ providers via LiteLLM
- `CostTracker`: per-call and per-voyage cost accumulation
- `CostLimitError`: automatic budget enforcement
- Retry logic with exponential backoff

**Interfaces**
- FastAPI REST API: `/health`, `/voyages/sail`, `/voyages/sail-from-workflow`
- Typer CLI: `shackle sail`, `shackle serve`, `shackle version`
- YAML workflow loader: declarative voyage definitions

**Observability**
- structlog integration: JSON and console output modes
- OpenTelemetry tracing: spans on LLM calls, tool execution, voyage runs
- Environment-based configuration via `SHACKLE_*` variables
