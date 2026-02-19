# Tools

**Tools** give agents the ability to act — read files, search the web, execute code, and more. Without tools, agents can only generate text. With tools, they can interact with the real world.

## Built-in tools (Tier 1)

ShackleAI ships with 7 built-in tools:

| Tool | What it does |
|------|-------------|
| `file_read` | Read file contents (path-sandboxed) |
| `file_write` | Write content to files (path-sandboxed) |
| `web_search` | Search the web via DuckDuckGo |
| `code_execute` | Run Python code in a subprocess |
| `http_request` | Make HTTP requests (GET/POST) |
| `directory_list` | List directory contents |
| `json_parse` | Parse and navigate JSON data |

## Using built-in tools

```python
from shackle import Agent
from shackle.tools import web_search, file_write

researcher = Agent(
    name="Researcher",
    role="Analyst",
    goal="Research and save findings",
    tools=[web_search, file_write],
)
```

In YAML:

```yaml
agents:
  - name: Researcher
    role: Analyst
    goal: Research and save findings
    tools:
      - web_search
      - file_write
```

## How tool calling works

1. The agent sends its task to the LLM
2. The LLM decides which tool to call (via function calling)
3. ShackleAI executes the tool and returns the result
4. The LLM processes the result and decides next action
5. This loop continues until the LLM produces a final answer

You never hardcode which tool to call — the LLM reasons about it.

## Creating custom tools

Use the `@tool` decorator:

```python
from shackle import tool

@tool()
def calculate_roi(investment: float, returns: float) -> str:
    """Calculate return on investment percentage."""
    roi = ((returns - investment) / investment) * 100
    return f"ROI: {roi:.2f}%"
```

The decorator auto-infers the JSON Schema from your function's type hints.

### With explicit configuration

```python
@tool(
    name="stock_price",
    description="Get current stock price",
    requires_approval=True,  # Ask before executing
    timeout=30,              # Max 30 seconds
)
def get_stock_price(symbol: str) -> str:
    """Fetch stock price from API."""
    ...
```

## Tool registry

```python
from shackle import get_builtin_tool, list_builtin_tools

# List all available built-in tools
print(list_builtin_tools())
# ['code_execute', 'directory_list', 'file_read', ...]

# Get a specific tool by name
tool = get_builtin_tool("web_search")
```

## Tool categories

| Category | Description | Examples |
|----------|-------------|---------|
| `builtin` | Ships with ShackleAI | file_read, web_search |
| `integration` | Connect to services | github_pr, slack_send |
| `deployment` | Deploy and manage | docker_build, aws_lambda |
| `enterprise` | Business systems | jira_create, salesforce |
| `custom` | Your own tools | Any `@tool` function |

## Execution logging

Every tool call is logged in the Ship's Log with:
- Tool name and input arguments
- Output length and content
- Execution duration
- Success or failure status
