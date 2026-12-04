# Local MCP server

Verified with `@modelcontextprotocol/sdk@1.32.2`.

- `McpServer` is the high-level server API.
- `StreamableHTTPServerTransport` is the Node.js HTTP transport.
- The server binds to `127.0.0.1` and serves `/mcp`.
- Every `/mcp` request requires the random per-launch bearer token.
- The server registers eight workspace tools: `list_workspace`, `read_file`, `search_workspace`, `get_symbols`, `retrieve_context`, `propose_changes`, `apply_hunk`, and `run_command`.
- The saved TrueForge agent enables all eight tools and requires approval for `apply_hunk` and `run_command`.
- `scripts/bootstrap-trueforge.mjs` registers or updates the MCP connector and saved agent, then verifies the enabled tools and approval settings.
- The server is stopped by calling `stop`; extension deactivation must call that lifecycle method.

TrueForge connector setup and loopback network-policy settings are documented in `TRUEFORGE_BOOTSTRAP.md`.
