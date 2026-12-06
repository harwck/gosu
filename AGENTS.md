# Agent instructions

## AgentMemory

Use the AgentMemory MCP server with `project: "harwck/gosu"` for this repository. At the start of a task, use `memory_recall` to look up relevant prior decisions.

Before finishing a task that makes or revises a durable project decision, use `memory_save` to record what was decided, why, and which earlier decision it supersedes, if any. Include relevant repository-relative file paths when useful.

Never store credentials, tokens, or other secrets. If AgentMemory is unavailable, continue using repository context.
