# mcp-pokeapi-generic-get

MCP server captured from https://aiwander.app/apis/pokeapi_generic_get by AIWander on 2026-05-10.

## Install
```
git clone https://github.com/AIWander/mcp-pokeapi-generic-get
cd mcp-pokeapi-generic-get
cargo build --release
```

## Use with Claude Desktop
Add to ~/.claude/claude_desktop_config.json:
```json
{
  "mcpServers": {
    "pokeapi-generic-get": { "command": "/path/to/target/release/pokeapi-generic-get" }
  }
}
```

## License
MIT — see LICENSE
