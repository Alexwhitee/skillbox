---
name: horosa-skill
description: Use when working with the Horosa / 星阙 local astrology skill, its MCP server, offline runtime, export protocol, knowledge base, or CLI workflow. Applies to setup, usage, debugging, and integration with Codex.
---

# Horosa Skill

Use this skill when the user is asking about, configuring, or operating the Horosa / 星阙 local skill stack.

## Scope

- Local MCP server setup and usage
- Offline runtime installation and diagnostics
- JSON-first CLI commands
- Export registry and export parsing
- Local knowledge reads and write-back flows
- Codex integration via `mcp_servers.horosa`

## Local Repo Reference

Primary source repository:

- `/Users/xi/dev/venture/ruoyi-zhanbu/xingque/horosa-skill`

Relevant entry points in that repo:

- `horosa-skill/examples/clients/codex-config.toml`
- `horosa-skill/README.md`
- `horosa-skill/server.json`

## When To Use

Trigger this skill when the request mentions any of:

- `Horosa`
- `星阙`
- `horosa-skill`
- `MCP`
- `offline runtime`
- `export registry`
- `knowledge read`
- `tool run`
- `dispatch`
- `ask`

## Typical Actions

- Check or edit Codex MCP configuration
- Run `uv run horosa-skill install`
- Run `uv run horosa-skill doctor`
- Run `uv run horosa-skill serve`
- Run `uv run horosa-skill tool list`
- Run `uv run horosa-skill export registry`
- Run `uv run horosa-skill knowledge read --stdin`

## Notes

- Prefer the repository's existing CLI and MCP workflow over inventing new wrappers.
- Keep the local runtime and repo-specific instructions aligned with the upstream Horosa documentation.
