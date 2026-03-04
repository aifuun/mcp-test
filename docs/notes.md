# Learning Notes

## MCP Architecture

```
┌─────────────┐
│   Client    │ (e.g., Claude Desktop)
│   (LLM)     │
└──────┬──────┘
       │
       │ MCP Protocol
       │
┌──────┴──────┐
│  MCP Server │ (Your code)
└──────┬──────┘
       │
       │
┌──────┴──────┐
│  Resources  │ (Files, APIs, Databases)
└─────────────┘
```

## Important Concepts

### Transport
- Stdio: Standard input/output (most common)
- HTTP/SSE: Server-sent events over HTTP

### Server Capabilities
- `tools`: Functions the LLM can execute
- `resources`: Data sources the LLM can read
- `prompts`: Template prompts with arguments

### Request/Response Pattern
MCP uses JSON-RPC 2.0 for communication.

## Common Use Cases

1. **File System Access**: Let AI read/write local files
2. **API Integration**: Connect AI to external services
3. **Database Queries**: Give AI access to structured data
4. **Custom Tools**: Create specialized functions for your workflow

## Tips

- Start simple with one tool or resource
- Test thoroughly before adding to Claude Desktop
- Use TypeScript for better type safety
- Read the official SDK documentation
- Check out official MCP server examples for patterns

## Resources to Explore

- MCP GitHub: https://github.com/modelcontextprotocol
- Specification: https://spec.modelcontextprotocol.io/
- Community servers: https://github.com/modelcontextprotocol/servers
