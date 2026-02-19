# Voyages

A **Voyage** is the top-level orchestrator that sails agents through their tasks. It defines which agents participate, what tasks to complete, and how to execute them.

## Creating a voyage

```python
from shackle import Agent, ExecutionMode, Task, Voyage

voyage = Voyage(
    name="My Voyage",
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    execution_mode=ExecutionMode.SEQUENTIAL,
)

result = await voyage.sail()
```

## Execution modes

ShackleAI supports three orchestration modes:

### Sequential

Tasks run one by one. Each task's output is passed as context to the next.

```python
voyage = Voyage(
    name="Pipeline",
    agents=[agent_a, agent_b],
    tasks=[task_1, task_2],
    execution_mode=ExecutionMode.SEQUENTIAL,
)
```

Best for: research-then-write, analyze-then-summarize pipelines.

### Parallel

Independent tasks run simultaneously via `asyncio.gather()`.

```python
voyage = Voyage(
    name="Parallel Analysis",
    agents=[analyst_1, analyst_2, analyst_3],
    tasks=[task_1, task_2, task_3],
    execution_mode=ExecutionMode.PARALLEL,
)
```

Best for: independent analyses, multi-source research, batch processing.

### Hierarchical

A captain agent oversees worker agents, coordinating task execution.

```python
voyage = Voyage(
    name="Managed Project",
    agents=fleet.agents,  # Includes captain
    tasks=[task_1, task_2, task_3],
    execution_mode=ExecutionMode.HIERARCHICAL,
)
```

Best for: complex projects requiring coordination between specialists.

## In YAML

```yaml
voyage:
  name: My Voyage
  execution_mode: sequential  # or: parallel, hierarchical
```

Or using the fleet/voyages format:

```yaml
voyages:
  - name: My Voyage
    mode: sequential
    cargo:
      - description: First task
        expected_output: Result
        agent: agent_name
```

## VoyageResult

After `voyage.sail()`, you get a `VoyageResult`:

```python
result = await voyage.sail()

print(result.status)                  # VoyageStatus.ARRIVED
print(result.total_cost)              # Total USD spent
print(result.total_duration_seconds)  # Wall-clock time
for tr in result.task_results:
    print(tr.output)                  # Each task's output
```

## Failure strategies

Control what happens when a task fails:

| Strategy | Behavior |
|----------|----------|
| `stop` | Abort the voyage immediately |
| `retry` | Retry the task (up to `max_retries`) |
| `skip` | Skip the failed task, continue with next |

```python
voyage = Voyage(
    name="Resilient",
    agents=[...],
    tasks=[...],
    on_failure="retry",
    max_retries=3,
)
```

## Timeouts

```python
# Task-level timeout (seconds)
task = Task(description="...", expected_output="...", timeout=60)

# Voyage-level timeout (seconds)
voyage = Voyage(..., timeout=300)
```
