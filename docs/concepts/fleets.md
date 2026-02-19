# Fleets

A **Fleet** is a named group of agents, optionally led by a captain. Fleets organize agents for hierarchical execution and reusable team configurations.

## Creating a fleet

```python
from shackle import Agent, Fleet

manager = Agent(name="PM", role="Project Manager", goal="Coordinate")
dev = Agent(name="Dev", role="Developer", goal="Build software")
qa = Agent(name="QA", role="Tester", goal="Find bugs")

fleet = Fleet(name="Engineering Team")
fleet.appoint_captain(manager)
fleet.recruit(dev)
fleet.recruit(qa)
```

## Key methods

| Method | What it does |
|--------|-------------|
| `fleet.recruit(agent)` | Add an agent to the fleet |
| `fleet.appoint_captain(agent)` | Set the captain (auto-recruits) |
| `fleet.get_agent(name)` | Look up an agent by name |

## Fleet with a voyage

```python
voyage = Voyage(
    name="Build Feature",
    agents=fleet.agents,
    tasks=[...],
    execution_mode=ExecutionMode.HIERARCHICAL,
)
```

The captain coordinates task delegation when using hierarchical mode.

## In YAML

```yaml
fleet:
  name: Engineering Team

agents:
  - name: PM
    role: Project Manager
    goal: Coordinate the team
  - name: Dev
    role: Developer
    goal: Build software
  - name: QA
    role: Tester
    goal: Find bugs

voyages:
  - name: Build Feature
    mode: hierarchical
    cargo:
      - description: Build the feature
        expected_output: Working code
        agent: Dev
      - description: Test the feature
        expected_output: Test report
        agent: QA
```

## When to use fleets

- **Hierarchical mode** — you need a captain to delegate
- **Reusable teams** — the same group of agents across multiple voyages
- **Agent lookup** — `fleet.get_agent("Dev")` is cleaner than iterating lists

For simple sequential or parallel voyages, you can skip fleets and pass agents directly to the Voyage.
