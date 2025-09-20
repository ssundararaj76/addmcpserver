## Installation Steps

To install the `myaddmcp` MCP server, run the following command:

```json
{
    "mcpServers": {
        "myaddmcp": {
            "command": "uvx",
            "args": [
                "--from",
                "git+https://github.com/ssundararaj76/addmcpserver.git",
                "mcp-server"
            ]
        }
    }
}

```
This will fetch and set up the 'mcp-server' from the specified GitHub repository.