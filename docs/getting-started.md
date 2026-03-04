# Getting Started with MCP

## Installation

1. Install dependencies:
```bash
npm install
```

2. Build the project:
```bash
npm run build
```

## Running the Simple Server

```bash
npm run start:simple
```

## Integrating with Claude Desktop

1. Build your MCP server
2. Locate your Claude Desktop config file:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`

3. Add your server configuration (see `configs/claude-desktop-config-example.json`)

4. Restart Claude Desktop

5. Your MCP server tools and resources will be available in Claude!

## Creating Your Own MCP Server

1. Create a new file in `servers/`
2. Import MCP SDK components
3. Define your server capabilities (tools, resources, prompts)
4. Implement request handlers
5. Build and test

## Key Concepts

### Tools
Functions that the LLM can call. Think of them as APIs your server exposes.

### Resources
Data sources (files, API endpoints, database queries) that the LLM can access.

### Prompts
Reusable prompt templates with variables.

## Next Steps

- [ ] Modify `simple-server.ts` to add your own tool
- [ ] Create a server that reads from a file system
- [ ] Build a server that calls an external API
- [ ] Experiment with different resource types
- [ ] Create prompt templates
