# Coding Agents (MCP Integration)

Artificial Intelligence is changing how we code and manage infrastructure. SSH Pilot is fully prepared for this era by implementing the **Model Context Protocol (MCP)**. This allows AI assistants (like Claude, Gemini, or Cursor) to securely interact with your SSH Pilot instance and codebase.

---

## 1. What is MCP?

The Model Context Protocol is an open standard that lets AI models access external tools and data safely. Instead of giving an AI raw shell access to your machine (which is highly dangerous), SSH Pilot provides specialized MCP servers that expose strictly defined capabilities.

---

## 2. The Two MCP Servers

SSH Pilot ships with two distinct MCP servers, each with different trust boundaries.

### A. `sshpilot-mcp-dev` (Repository Intelligence)
This server is meant for agents helping you write code or understand the SSH Pilot architecture.
- **Strictly Read-Only:** It cannot modify files.
- **Confined Scope:** It only sees the repository checkout.
- **Git Context:** It can read `status`, `log`, `diff`, and `rev-parse`.
- **Safe Execution:** It can only execute allowlisted commands (like running tests via `pytest`). 

### B. `sshpilot-mcp-runtime` (Live Application Control)
This server allows your AI agent to talk directly to the `sshpilotd` daemon while the application is running. 
- **Manage Connections:** The AI can ask what servers are currently connected.
- **Granular Permissions:** You control exactly what the AI can do via environment variables:
  - `SSHPILOT_MCP_READ`: Allow seeing state.
  - `SSHPILOT_MCP_OPERATE`: Allow invoking safe operations.
  - `SSHPILOT_MCP_MUTATE`: Allow changing settings or killing connections.
- **Explicit Confirmation:** Even with `MUTATE` enabled, destructive actions require per-call `confirm=True` logic.
- **Redacted Secrets:** By default, private keys, passwords, and sensitive remote content are hidden from the AI unless you explicitly opt-in with `SSHPILOT_MCP_CONTENT=1`.

---

## 3. How to Set It Up

The MCP servers are headless (no GUI) and interact through JSON-RPC over standard I/O.

If you are a developer or power user who wants to hook your AI IDE up to SSH Pilot:
1. Ensure you have the MCP SDK installed: `pip install 'sshpilot[mcp]'`.
2. Configure your AI client to spawn the server (e.g., `python -m sshpilot.mcp_runtime`).
3. For exhaustive setup steps and configuration files, read the [MCP README](https://github.com/mfat/sshpilot/blob/main/docs/mcp/README.md) in the source code.
