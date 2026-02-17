# Architect-MCP Marketplace

Remote tool marketplace for [Architect-MCP](https://github.com/ageborn-dev/architect-mcp). Share and discover custom MCP tools.

## How It Works

This repository serves as a remote registry for Architect-MCP tools. Tools are stored as JSON files in the `tools/` directory.

### For Tool Publishers

1. Set your GitHub token in Architect-MCP:
   ```
   set_secret name="GITHUB_TOKEN" value="ghp_your_token"
   ```
2. Publish a tool:
   ```
   marketplace_publish name="my_tool" author="YourName"
   ```

### For Tool Consumers

1. Browse available tools:
   ```
   marketplace_browse
   ```
2. Install a tool:
   ```
   marketplace_install_remote id="tool_name"
   ```

## Structure

```
tools/
  tool_name.json    # Each tool is a self-contained JSON bundle
```

## License

MIT
