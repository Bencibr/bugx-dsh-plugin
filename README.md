<p align="center">
  <img src="assets/bugx-avatar-512.png" alt="BugX Logo" width="96">
</p>

<h1 align="center">bugx-dsh-plugin</h1>

<p align="center">
  Session-aware MCP bridge and sidebar UI for running <a href="https://bugx.dev">BugX</a> autonomous code review and testing inside DeepSeek Harness (DSH).
</p>

<p align="center">
  <img src="assets/dsh.png" alt="BugX in DSH" width="760">
</p>

## What it does

- **Bundled Slash Skills (`skills/bugx/`, `skills/bugx-dsh/`)**: Registers `/bugx` and `/bugx-dsh` directly in DSH upon plugin installation — no separate `bugx install --agent dsh` step required.
- **Direct CLI Command (`/bugx-cli`)**: Run `bugx` CLI subcommands (e.g. `/bugx-cli status`, `/bugx-cli doctor`, `/bugx-cli help`) directly inside the active DSH workspace.
- **Session-aware MCP bridge (`index.js`)**: Keeps BugX tool schemas registered process-wide while spawning an isolated `bugx mcp serve --root <session-cwd>` process per DSH session working directory.
- **Web sidebar UI (`client.js`)**: Adds the BugX brand icon and quick-command sidebar tab to the DSH Web interface.

## Zero-Manual-Install Runtime

`bugx-cli` (`>=0.1.23`) is installed automatically via plugin `dependencies` (`package.json`), and `index.js` puts the bundled binary on `PATH`. On first run, if no system Python >= 3.11 exists, `bugx-cli` automatically provisions and SHA-256 verifies an isolated standalone Python runtime under `~/.bugx/python` (no manual `pip install` or Python setup required; optional `BUGX_PYTHON` override is supported for offline environments).

## Install in DSH

```bash
dsh plugin add https://github.com/Bencibr/bugx-dsh-plugin
```

Or install from npm once published:

```bash
dsh plugin add bugx-dsh-plugin
```

## Configuration

The plugin reads its Cordis config schema (`command`, `args`, `schemaCommand`, `schemaArgs`, `role`, `serverName`, `toolCallTimeoutMs`, `failOnStartupError`). Defaults invoke `bugx` from `PATH`.

## License

MIT
