# Coding Agents (MCP)

SSH Pilot embraces the future of agentic AI coding by exposing two Model Context Protocol (MCP) servers:

- **sshpilot-mcp-dev**: For repository intelligence and codebase assistance. Read-only limits ensure a safe environment for your AI assistant to browse the code, analyze the architecture, and suggest PRs.
- **sshpilot-mcp-runtime**: Talks strictly to `sshpilotd`. Permits READ, OPERATE, and MUTATE operations (controlled by your policies) allowing a coding agent to help manage your live connections and interactions.

For detailed setup, consult the [MCP README](https://github.com/mfat/sshpilot/tree/main/docs/mcp/README.md) in the project repository.
