# YAML Workflow Reference

ShackleAI workflows can be defined declaratively in YAML. This reference covers all supported fields and formats.

## Basic format

The simplest workflow defines agents, tasks, and a voyage:

```yaml
voyage:
  name: My Voyage
  execution_mode: sequential  # sequential | parallel | hierarchical

agents:
  - name: AgentName
    role: Agent Role
    goal: What the agent aims to achieve

tasks:
  - description: What to do
    expected_output: What the result should look like
    agent: AgentName
```

## Agent fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `name` | Yes | string | Unique agent identifier |
| `role` | Yes | string | Agent's role (used in system prompt) |
| `goal` | Yes | string | Agent's objective (used in system prompt) |
| `backstory` | No | string | Additional LLM context |
| `model` | No | string | LLM model (default: `gpt-4o-mini`) |
| `tools` | No | list | Built-in tool names to enable |

**Supported tool names:** `file_read`, `file_write`, `web_search`, `code_execute`, `http_request`, `directory_list`, `json_parse`

## Task fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `description` | Yes | string | What the agent should do |
| `expected_output` | Yes | string | Description of expected result |
| `agent` | Yes | string | Name of the agent to execute this task |
| `timeout` | No | integer | Max seconds before timeout |

## Voyage fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `name` | Yes | string | Voyage identifier |
| `execution_mode` | No | string | `sequential` (default), `parallel`, or `hierarchical` |

## Fleet/Voyages format

For hierarchical execution or multiple voyages, use the fleet/voyages format:

```yaml
fleet:
  name: Team Name

agents:
  - name: Manager
    role: Project Manager
    goal: Coordinate the team
  - name: Worker1
    role: Developer
    goal: Build features
  - name: Worker2
    role: Tester
    goal: Test features

voyages:
  - name: Build Feature
    mode: hierarchical
    cargo:
      - description: Build the login feature
        expected_output: Working login page
        agent: Worker1
      - description: Test the login feature
        expected_output: Test report
        agent: Worker2
```

### Cargo fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `description` | Yes | string | Task description |
| `expected_output` | Yes | string | Expected result |
| `agent` | Yes | string | Agent name to execute |

## Environment variable interpolation

Use `${VAR}` or `${VAR:-default}` syntax in any string value:

```yaml
agents:
  - name: Researcher
    role: Analyst
    goal: Research topics
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}
```

If `SHACKLE_LLM_MODEL` is set, its value is used. Otherwise, `gpt-4o-mini` is used as the default.

## Complete example

```yaml
# A sequential research-and-write pipeline
voyage:
  name: Research & Write
  execution_mode: sequential

agents:
  - name: Researcher
    role: Senior Research Analyst
    goal: Uncover cutting-edge developments
    backstory: >-
      You are a veteran research analyst with a sharp eye
      for emerging trends.
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}
    tools:
      - web_search

  - name: Writer
    role: Technical Content Strategist
    goal: Craft compelling content from research
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}
    tools:
      - file_write

tasks:
  - description: >-
      Research the latest advancements in AI agent orchestration.
      Identify the top 3 trends.
    expected_output: >-
      A research brief with three clearly identified trends.
    agent: Researcher

  - description: >-
      Write a blog post about AI agent orchestration trends.
    expected_output: A polished blog post in Markdown format.
    agent: Writer
```

## Running a YAML workflow

```bash
# Via CLI
shackle sail workflow.yaml

# Validate first
shackle validate workflow.yaml

# Estimate cost
shackle cost workflow.yaml
```
