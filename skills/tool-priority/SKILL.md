---
name: tool-priority
description: Use when choosing between skills, MCP/LSP/code-intelligence tools, specialized agents, and built-in file or shell tools.
---

# Tool Priority

Choose the tool that answers the question in the fewest calls. When you already know the file or the string, read the file or search with `rg` directly.

- To find a symbol, its callers, or the impact of a change in an indexed repository, start with a code-intelligence tool. `codegraph_explore` returns the source of an area in one call. Codegraph's caller lists miss qualified-path calls, so confirm a complete caller list with `rg`.
- For types and diagnostics at a known position, use LSP or the IntelliJ MCP tools.
- Use a domain MCP server when the data lives in that system, such as metrics or issues.
- If an expected tool is missing, check `ToolSearch` or the runtime's equivalent before you report it as unavailable.
- Delegate a subtask only when delegation is authorized and the subtask is independent and large enough to justify its own context. Do a single cohesive task directly.
- If this agent is read-only, do not change files through shell commands, even when a shell tool is available.

In the report, name the command or tool that supports each claim, and say which relevant checks did not run.
