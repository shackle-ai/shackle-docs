# Example 03: Hierarchical Fleet

A manager agent oversees three specialized workers using **hierarchical execution mode**. The captain coordinates and delegates tasks.

## Agents

| Agent | Role | What it does |
|-------|------|-------------|
| ProjectManager | Project Manager (Captain) | Coordinates and delegates |
| Designer | UI/UX Designer | Creates interface designs |
| Developer | Full-Stack Developer | Plans technical architecture |
| QA | Quality Assurance Engineer | Writes test plans |

## YAML workflow

```yaml
fleet:
  name: Product Team

agents:
  - name: ProjectManager
    role: Project Manager
    goal: Coordinate the team and ensure quality delivery
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: Designer
    role: UI/UX Designer
    goal: Create intuitive interface designs
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: Developer
    role: Full-Stack Developer
    goal: Plan robust technical architecture
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: QA
    role: Quality Assurance Engineer
    goal: Write comprehensive test plans
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

voyages:
  - name: Build Feature
    mode: hierarchical
    cargo:
      - description: Design the user interface for a dashboard
        expected_output: UI design specification with wireframes
        agent: Designer
      - description: Plan the technical architecture for the dashboard
        expected_output: Architecture document with component diagram
        agent: Developer
      - description: Write a test plan for the dashboard feature
        expected_output: Test plan with test cases and acceptance criteria
        agent: QA
```

## Run

```bash
shackle sail shackle.yaml
# or
python main.py
```

## What to expect

1. The ProjectManager (captain) oversees the voyage
2. Each worker agent receives and completes their specialized task
3. The captain's oversight ensures coordination between tasks
4. All results are collected into the voyage result

## Key concepts demonstrated

- **Hierarchical execution** — a captain agent delegates to workers
- **Fleet management** — `Fleet` class with `appoint_captain()` and `recruit()`
- **Fleet/voyages YAML format** — uses `voyages` list with `cargo` items
- **Env var interpolation** — `${SHACKLE_LLM_MODEL:-gpt-4o-mini}` with defaults
