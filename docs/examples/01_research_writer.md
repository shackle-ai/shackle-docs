# Example 01: Research & Write

Two agents collaborate **sequentially**: the Researcher gathers findings, then the Writer turns them into a polished blog post.

## Agents

| Agent | Role | What it does |
|-------|------|-------------|
| Researcher | Senior Research Analyst | Finds trends and evidence |
| Writer | Technical Content Strategist | Writes a blog post from research |

## YAML workflow

```yaml
voyage:
  name: Research & Write
  execution_mode: sequential

agents:
  - name: Researcher
    role: Senior Research Analyst
    goal: Uncover cutting-edge developments in AI agents
    backstory: >-
      You are a veteran research analyst with a sharp eye for
      emerging trends. You specialise in identifying key
      developments and providing thorough, well-sourced analysis.
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: Writer
    role: Technical Content Strategist
    goal: Craft compelling, accurate content from research findings
    backstory: >-
      You are a seasoned technical writer known for transforming
      dense research into clear, engaging prose that resonates
      with developers.
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

tasks:
  - description: >-
      Research the latest advancements in AI agent orchestration
      frameworks. Focus on multi-agent collaboration patterns,
      tool use, and memory systems. Identify the top 3 trends.
    expected_output: >-
      A detailed research brief with three clearly identified
      trends, supporting evidence, and implications.
    agent: Researcher

  - description: >-
      Using the research provided, write a concise blog post
      (300-500 words) about the future of AI agent orchestration.
      Make it technical but accessible to developers.
    expected_output: A polished blog post in Markdown format.
    agent: Writer
```

## Python equivalent

```python
import asyncio
from shackle import Agent, ExecutionMode, Task, Voyage

async def main():
    researcher = Agent(
        name="Researcher",
        role="Senior Research Analyst",
        goal="Uncover cutting-edge developments in AI agents",
        llm_model="gpt-4o-mini",
    )
    writer = Agent(
        name="Writer",
        role="Technical Content Strategist",
        goal="Craft compelling, accurate content from research findings",
        llm_model="gpt-4o-mini",
    )

    research_task = Task(
        description="Research the latest advancements in AI agent orchestration.",
        expected_output="A research brief with three identified trends.",
        agent=researcher,
    )
    write_task = Task(
        description="Write a blog post about the future of AI agent orchestration.",
        expected_output="A polished blog post in Markdown format.",
        agent=writer,
    )

    voyage = Voyage(
        name="Research & Write",
        agents=[researcher, writer],
        tasks=[research_task, write_task],
        execution_mode=ExecutionMode.SEQUENTIAL,
    )
    result = await voyage.sail()

    for tr in result.task_results:
        print(tr.output[:500])
    print(f"Total cost: ${result.total_cost:.6f}")

asyncio.run(main())
```

## Run

```bash
shackle sail shackle.yaml
# or
python main.py
```

## What to expect

1. The Researcher agent identifies 3 trends in AI agent orchestration
2. Its output is passed as context to the Writer agent
3. The Writer produces a polished Markdown blog post
4. Total cost and duration are printed at the end

## Key concepts demonstrated

- **Sequential execution** — tasks run one after another, output flows forward
- **Agent specialization** — each agent has a distinct role and goal
- **Cost tracking** — every LLM call is tracked and summarized
