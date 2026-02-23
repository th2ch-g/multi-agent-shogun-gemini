# Gemini CLI Tools

This section describes Gemini CLI-specific tools and features.

## Tool Usage

Gemini CLI provides built-in tools for file operations and system interaction:

- **list_files**: List files in a directory
- **read_file**: Read file contents
- **write_file**: Write/create files
- **run_shell_command**: Execute shell commands
- **fetch_url**: Fetch web content
- **search_google**: Google Search grounding (if enabled)

## Tool Guidelines

1. **Read before Write**: Always read a file before modifying it.
2. **Use dedicated tools**: Prefer `read_file`/`write_file` over `run_shell_command` for file I/O.
3. **Shell safety**: Be careful with shell commands. `run_shell_command` is sandboxed by default unless configured otherwise.

## Context Management

Gemini CLI automatically loads `GEMINI.md` from the current directory or trusted locations.
This file serves as the system instruction or "Project Manual".

## MCP Support

Gemini CLI supports Model Context Protocol (MCP).
Use MCP tools when available (e.g., `memory`, `github`).

## Configuration

- **Auth**: `gemini login` or environment variables (`GEMINI_API_KEY`, `GOOGLE_API_KEY`).
- **Model**: `gemini -m <model_name>` (e.g., `gemini-2.0-flash`, `gemini-1.5-pro`).
- **YOLO mode**: Use `--yolo` or `--auto-approve` to skip confirmation prompts for tool execution.

## /clear Protocol

Gemini CLI does not have a `/clear` command in the same way as Claude Code.
Context is managed by the CLI session.
To reset context, one might need to restart the CLI or use specific session management features if available (checkpointing).
For `multi-agent-shogun`, we restart the agent process to clear context.
