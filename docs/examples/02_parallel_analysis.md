# Example 02: Parallel Analysis

Three analysts examine different aspects of a topic **in parallel**, completing their work simultaneously.

## Agents

| Agent | Role | What it does |
|-------|------|-------------|
| MarketAnalyst | Market Research Analyst | Industry landscape and trends |
| TechAnalyst | Technical Analyst | Architecture and feasibility |
| FinanceAnalyst | Financial Analyst | ROI projections and pricing |

## YAML workflow

```yaml
voyage:
  name: Parallel Analysis
  execution_mode: parallel

agents:
  - name: MarketAnalyst
    role: Market Research Analyst
    goal: Analyze industry landscape and market trends
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: TechAnalyst
    role: Technical Analyst
    goal: Evaluate technical architecture and feasibility
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

  - name: FinanceAnalyst
    role: Financial Analyst
    goal: Project ROI and analyze pricing strategies
    model: ${SHACKLE_LLM_MODEL:-gpt-4o-mini}

tasks:
  - description: Analyze the industry landscape for enterprise SaaS platforms.
    expected_output: Market analysis report with key players and trends.
    agent: MarketAnalyst

  - description: Evaluate the technical architecture patterns in modern AI frameworks.
    expected_output: Technical feasibility assessment with architecture recommendations.
    agent: TechAnalyst

  - description: Project ROI for building an AI agent platform.
    expected_output: Financial analysis with cost projections and revenue estimates.
    agent: FinanceAnalyst
```

## Run

```bash
shackle sail shackle.yaml
# or
python main.py
```

## What to expect

1. All three agents start their analysis simultaneously
2. Each produces an independent report on their domain
3. Results are collected when all agents finish
4. Total duration is roughly the time of the slowest agent (not the sum)

## Key concepts demonstrated

- **Parallel execution** — independent tasks run via `asyncio.gather()`
- **Multiple agents** — each agent has a specialized role
- **Speed advantage** — parallel mode completes faster than sequential for independent tasks
