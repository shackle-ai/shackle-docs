# ShackleAI

**Enterprise-grade, async-first AI agent orchestration framework.**

ShackleAI orchestrates LLM-powered agents into coordinated workflows called **Voyages**. Agents form a **Fleet**, execute **Tasks**, drop **Pins** at checkpoints, and store knowledge in **Memory**.

## Why ShackleAI?

- **Async-first** — built on `asyncio` from the ground up
- **100+ LLM providers** — via LiteLLM (OpenAI, Anthropic, Google, local models)
- **Cost tracking** — per-call and per-voyage spend with configurable limits
- **3 execution modes** — sequential, parallel, and hierarchical
- **YAML workflows** — define voyages declaratively or in Python
- **Production-ready** — structured logging, OpenTelemetry tracing, FastAPI server

## Quick example

```python
import asyncio
from shackle import Agent, Task, Voyage, ExecutionMode

async def main():
    researcher = Agent(
        name="Researcher",
        role="Senior Analyst",
        goal="Find key facts about AI agents",
    )
    task = Task(
        description="Research the top 3 trends in AI agents.",
        expected_output="A bullet-point brief.",
        agent=researcher,
    )
    voyage = Voyage(
        name="Quick Research",
        agents=[researcher],
        tasks=[task],
        execution_mode=ExecutionMode.SEQUENTIAL,
    )
    result = await voyage.sail()
    print(result.task_results[0].output)

asyncio.run(main())
```

## Install

```bash
pip install shackle
```

Ready to go? See the [Getting Started](getting-started.md) guide.
