# slackMCP

Minimal MCP server that exposes a small Slack toolset over JSON-RPC.

## Project Overview

This repo provides two entry points:

- An HTTP MCP server built with FastAPI that supports JSON-RPC over POST and an SSE keep-alive GET.
- A stdio JSON-RPC server for line-delimited requests on stdin.

The core JSON-RPC handlers and Slack API tool implementations live in `src/mcp_core.py`.

## Project Structure

- `src/main.py`: FastAPI HTTP server with MCP endpoints and OAuth helper endpoints.
- `src/stdio_server.py`: Stdio JSON-RPC server (one JSON object per line).
- `src/mcp_core.py`: JSON-RPC dispatch plus Slack tool implementations.
- `requirements.txt`: Python dependencies.

## Setup

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running the Application

### HTTP MCP Server

```bash
python src/main.py
```

By default this runs on `127.0.0.1:8000` and serves MCP requests on `/mcp`.

### Stdio JSON-RPC Server

```bash
python src/stdio_server.py
```

Send one JSON-RPC request per line on stdin. Responses are written to stdout only when the request includes an `id`.

## Configuration

Environment variables used by the server:

- `MCP_PATH`: MCP HTTP path. Default: `/mcp`
- `MCP_HOST`: HTTP bind host. Default: `127.0.0.1`
- `MCP_PORT`: HTTP bind port. Default: `8000`
- `MCP_MAX_BODY_BYTES`: Max request body size. Default: `1000000`
- `MCP_ALLOWED_ORIGINS`: Comma-separated allowlist for `Origin` checks. If unset, only `localhost`/`127.0.0.1` are allowed.
- `MCP_OAUTH_CODE_TTL`: OAuth authorization code TTL (seconds). Default: `600`
- `MCP_OAUTH_TOKEN_TTL`: OAuth access token TTL (seconds). Default: `3600`
- `MCP_OAUTH_REFRESH_TOKEN_TTL`: OAuth refresh token TTL (seconds). Default: `819300`

Slack API / OAuth configuration used by the tool handlers:

- `SLACK_BOT_TOKEN`: Bot token for calling Slack Web API.
- `SLACK_CLIENT_ID`: OAuth client ID (required for authorize URL generation).
- `SLACK_CLIENT_SECRET`: OAuth client secret (required for token exchange).
- `SLACK_REDIRECT_URI`: Default redirect URI for OAuth flows.

## API Overview (High Level)

- JSON-RPC methods are handled in `src/mcp_core.py` and include `initialize`, `tools/list`, and `tools/call` for Slack-related tools.
- The HTTP server exposes:
  - MCP JSON-RPC POST endpoint at `MCP_PATH`
  - MCP SSE keep-alive GET endpoint at `MCP_PATH`
  - OAuth helper endpoints (registration, authorization, token exchange, and metadata)

This README intentionally stays high level; refer to the source for request/response details.
