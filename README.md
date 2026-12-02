# Agent Skills

This repository is archived and its marketplace lists no plugins.

The `wordpress-trac` plugin is replaced by the WordPress Trac MCP server: https://github.com/WordPress/trac-mcp

To add it to Claude Code:

```sh
claude mcp add --scope user --transport http wordpress-trac https://wordpress-trac-mcp-server-prod.a8c-aiops.workers.dev/mcp
```

To remove the old plugin and marketplace:

```sh
claude plugin uninstall wordpress-trac@sirreal
claude plugin marketplace remove sirreal
```

## License

This project is licensed under the GPL-2.0-or-later. See [LICENSE](./LICENSE) for details.
