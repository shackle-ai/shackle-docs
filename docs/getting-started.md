# Getting Started with ShackleAI

Go from zero to a running multi-agent voyage in under 5 minutes.

## 1. Install

```bash
pip install shackle
```

## 2. Set your API key

ShackleAI uses [LiteLLM](https://docs.litellm.ai/) under the hood, so any supported provider works.

```bash
export OPENAI_API_KEY=sk-your-key-here
# Or: export ANTHROPIC_API_KEY=sk-ant-your-key-here
```

## 3. Scaffold a project

```bash
shackle init my-project
cd my-project
```

This creates:

```
my-project/
  shackle.yaml      # Workflow definition (2 agents, 2 tasks)
  main.py            # Python quickstart script
  .env.example       # API key template
  README.md          # Project readme
```

## 4. Run your first voyage

**Via CLI:**

```bash
shackle sail shackle.yaml
```

**Via Python:**

```bash
python main.py
```

You'll see:
- Each agent executing its task
- Cost tracking per LLM call
- A summary with total cost and duration

## 5. Validate before running

```bash
shackle validate shackle.yaml
```

Check estimated cost:

```bash
shackle cost shackle.yaml
```

## What just happened?

1. ShackleAI loaded your `shackle.yaml` workflow
2. It created two agents (Researcher and Writer)
3. The Researcher agent called the LLM to gather findings
4. Its output was passed as context to the Writer agent
5. The Writer produced a polished report
6. Cost was tracked for every LLM call

## Next steps

- Explore the [examples](examples/index.md) for parallel and hierarchical patterns
- Read the [Concepts](concepts/agents.md) docs to understand agents, voyages, and tools
- Try adding tools (`web_search`, `file_write`) to your agents
- Switch LLM models by changing `model:` in your YAML

## Quick reference

| Command | What it does |
|---------|-------------|
| `shackle init <name>` | Scaffold a new project |
| `shackle sail <file>` | Run a voyage from YAML |
| `shackle validate <file>` | Validate a workflow |
| `shackle cost <file>` | Estimate voyage cost |
| `shackle logs` | View Ship's Log entries |
| `shackle version` | Show version |
