# Claude Innit

A persistent memory server for Claude Code, built on the Model Context Protocol (MCP). Memories are Markdown files; a SQLite database indexes them for search.

## Features

- Personal context (identity, preferences, workflows)
- Project context (per-project state and decisions)
- Session continuity (recent session summaries)
- Hybrid search (FTS5 + semantic vectors)

## Tools

| Area | Tools |
|---|---|
| Memory | `get_context`, `search`, `remember`, `forget`, `save_session`, `list_memories` |
| Maintenance | `admin_sync`, `admin_check_integrity` |
| Vault search | `vault_index`, `vault_search`, `vault_related`, `vault_stats`, `vault_rechunk`, `vault_tag` |
| Across sources | `federated_search` |

## Installation

Requires Python 3.11 or later.

```bash
pip install -e .
```

Memory files live in `data/memories/`, which git ignores. To start from blank templates:

```bash
mkdir -p data/memories
cp -Rn docs/examples/memories/. data/memories/
```

## Usage

Register as an MCP server in the consuming project's `.mcp.json`, under `mcpServers`:

```json
{
  "mcpServers": {
    "claude-innit": {
      "command": "claude-innit"
    }
  }
}
```

This relies on the `claude-innit` console script installed above being on `PATH` in the environment Claude Code launches servers from (an activated venv, or a global/pipx install).

## License

[MIT](LICENSE)
