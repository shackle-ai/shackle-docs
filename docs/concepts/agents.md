# Agents

An **Agent** is an LLM-powered worker with a specific role, goal, and optional tools. Agents are the building blocks of every ShackleAI voyage.

## Creating an agent

```python
from shackle import Agent

researcher = Agent(
    name="Researcher",
    role="Senior Research Analyst",
    goal="Find comprehensive information on any topic",
    backstory="You are an expert researcher with 10 years of experience.",
    llm_model="gpt-4o-mini",
)
```

## In YAML

```yaml
agents:
  - name: Researcher
    role: Senior Research Analyst
    goal: Find comprehensive information on any topic
    backstory: You are an expert researcher with 10 years of experience.
    model: gpt-4o-mini
    tools:
      - web_search
      - file_read
```

## Key fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier for the agent |
| `role` | Yes | What the agent does (used in system prompt) |
| `goal` | Yes | The agent's objective (used in system prompt) |
| `backstory` | No | Additional context for the LLM |
| `llm_model` | No | LLM model to use (default: `gpt-4o-mini`) |
| `tools` | No | List of tools the agent can call |
| `cost_limit` | No | Max USD the agent can spend (0 = unlimited) |
| `verbose` | No | Enable detailed logging |

## How agents work

1. The agent receives a task description and any context from prior tasks
2. It constructs a system prompt from its role, goal, and backstory
3. It sends the prompt to the LLM (via LiteLLM)
4. If the agent has tools, the LLM can call them via function calling
5. The agent iterates (tool call -> result -> next call) until done
6. The final output is returned as the task result

## Agent with tools

```python
from shackle import Agent
from shackle.tools import web_search, file_write

researcher = Agent(
    name="Researcher",
    role="Research Analyst",
    goal="Find and save research findings",
    llm_model="gpt-4o-mini",
    tools=[web_search, file_write],
)
```

The LLM decides which tool to call based on the task. You don't hardcode tool usage — the agent reasons about when and how to use its tools.

## Cost limits

```python
agent = Agent(
    name="BudgetAgent",
    role="Analyst",
    goal="Work within budget",
    cost_limit=0.50,  # Max $0.50 per execution
)
```

If the agent exceeds its cost limit, a `CostLimitError` is raised.

## LLM provider flexibility

ShackleAI supports 100+ LLM providers via LiteLLM. Change models with one line:

```python
agent = Agent(name="a", role="r", goal="g", llm_model="claude-sonnet-4-5-20250514")
agent = Agent(name="a", role="r", goal="g", llm_model="gpt-4o")
agent = Agent(name="a", role="r", goal="g", llm_model="gemini/gemini-pro")
```
