# Documentation Rules

Rules for maintaining the ShackleAI public documentation. All contributors must follow these guidelines.

## What to Include

- How to install and use ShackleAI
- API reference (what methods exist, parameters, return types)
- YAML configuration reference
- CLI command reference
- Usage examples with complete code
- Troubleshooting guides
- Changelog entries for user-facing changes
- Maritime terminology as used in the public API (Voyage, Fleet, Pin, sail())

## What to NEVER Include

- How internal orchestration works (voyage.sail() internals)
- How the LLM execution loop works (agent.execute() internals)
- Internal architecture diagrams
- Prompt templates or system prompts
- Cost tracking implementation details
- Tool execution internals
- Any reference to internal files (CLAUDE.md, ROADMAP.md, BACKLOG.md, sprints/)
- Development process details (sprint numbers, batch references, carry-over items)
- Competitive analysis or positioning
- Product strategy or pricing decisions
- IP protection mechanisms or obfuscation details
- References to the private source repository
- Internal file paths or directory structures beyond the public API

## API Reference Guidelines

- Always use `show_source: false` in mkdocstrings configuration
- Document WHAT methods do, not HOW they work internally
- Show parameters, return types, and usage examples
- Never reveal class inheritance beyond the public API
- Never show internal implementation code

## Review Checklist

Before merging any documentation change:

- [ ] No internal file references (CLAUDE.md, ROADMAP.md, sprints/, ideology/)
- [ ] No sprint or batch numbers mentioned
- [ ] No competitive analysis or product strategy
- [ ] No source code visible in API reference pages
- [ ] No implementation details beyond the public API
- [ ] All code examples use the public `from shackle import ...` API
- [ ] All links point to public pages (not private repo URLs)
