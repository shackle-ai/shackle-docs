# Examples

ShackleAI ships with 3 example projects demonstrating each execution mode.

## 01 — Research Writer (Sequential)

Two agents working in sequence: a researcher gathers information, then a writer produces a blog post.

- **Mode:** Sequential
- **Agents:** Researcher, Writer
- [View example details](01_research_writer.md)

## 02 — Parallel Analysis

Three analysts run in parallel, each covering a different domain (market, technology, financial), then results are combined.

- **Mode:** Parallel
- **Agents:** Market Analyst, Tech Analyst, Financial Analyst
- [View example details](02_parallel_analysis.md)

## 03 — Hierarchical Fleet

A manager agent delegates to three specialist workers using the hierarchical execution mode.

- **Mode:** Hierarchical
- **Agents:** Project Manager (captain), Designer, Developer, QA
- [View example details](03_hierarchical_fleet.md)

## Running an example

After installing ShackleAI (`pip install shackle`), each example can be run via CLI or Python:

```bash
# Set your LLM provider API key
export OPENAI_API_KEY=sk-your-key-here

# Run via CLI
shackle sail shackle.yaml

# Or via Python
python main.py
```

Each example directory contains:

- `main.py` — Python entry point
- `shackle.yaml` — Declarative workflow definition
- `README.md` — Explanation and usage instructions
