# mcp-server & Tiger Cloud MCP Setup

A Python `uv` project (`mcp-server`) paired with the **Tiger CLI** (`tiger`) MCP server configuration for **Google Antigravity** to manage Tiger Cloud (TimescaleDB) database services via AI assistant prompts.

## Tiger CLI & MCP Integration

The Tiger CLI was used to install and configure the `tiger` MCP server for Google Antigravity:

```powershell
tiger mcp install
```

- **Selected MCP Client:** `Google Antigravity`
- **Configuration File:** `C:\Users\Hasin\.gemini\config\mcp_config.json`
- **MCP Server Name:** `tiger`

### Verified Workflow

After restarting Antigravity to load the `tiger` MCP server, the following operations were tested:

1. **List Tiger Cloud services** (`service_list`): Confirmed an empty project (`[]`).
2. **Create a free shared service** (`service_create`): Created `test-db` (`TIMESCALEDB`, `DEV`, `us-east-1`, `shared/shared` CPU/memory, `0` replicas).
3. **Verify provisioning** (`service_list`): Confirmed `test-db` transitioned from `QUEUED` to `READY`.

## Python Project (`mcp-server`)

### Requirements

- Python `>=3.13` (pinned to `3.13` in `.python-version`)
- [uv](https://docs.astral.sh/uv/) for dependency management and building (`uv_build>=0.13.7,<0.14.0`)

### Dependencies

- `mcp[cli]>=2.3.0`

### Project Structure

```text
.
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
├── uv.lock
└── src/
    └── mcp_server/
        └── __init__.py
```

### Setup & Usage

Install dependencies and sync the virtual environment:

```bash
uv sync
```

Run the `mcp-server` entry point (`mcp_server:main`):

```bash
uv run mcp-server
```

Currently, `main()` in `src/mcp_server/__init__.py` prints:

```text
Hello from mcp!
```

## Author

- Hasin Amir (`hasinamir369@gmail.com`)
